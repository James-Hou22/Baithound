# Baithound — Product Requirements Document

## Problem Statement

YouTube's title and thumbnail system incentivises creators to use misleading, exaggerated, or outright false framing to maximise clicks. Users have no way to evaluate whether a video's actual content matches what the title promises — without watching it first. This leads to wasted time and erodes trust in the platform. There is no native YouTube tool to address this, and no lightweight browser extension that combines transcript analysis with AI to surface this signal at the point of browsing.

## Solution

Baithound is a Chrome extension that adds an "Analyze" button to YouTube video pages, positioned next to the like/dislike action bar. When clicked, it extracts the video's transcript directly from the page, sends it along with the title and description to a Cloudflare Worker backend, which calls GPT-4o mini to produce a clickbait score (1–10), a one-line explanation, and a plain-language summary of what the video actually covers. The result is displayed inline on the page in an unobtrusive accordion panel. Results are cached per video so the same analysis is never repeated. The service is free, fully anonymous, and requires no login.

## User Stories

1. As a YouTube viewer, I want a button to appear on video pages so that I can request an analysis without leaving the page.
2. As a YouTube viewer, I want the button to only appear when a transcript is available so that I am never shown an option that cannot deliver a result.
3. As a YouTube viewer, I want to click the Analyze button and see a loading state so that I know the request is being processed.
4. As a YouTube viewer, I want to see a clickbait score out of 10 so that I can quickly gauge how misleading the title is.
5. As a YouTube viewer, I want to see a one-line explanation of the score so that I understand what specifically is misleading.
6. As a YouTube viewer, I want to see a plain-language summary of what the video actually covers so that I can decide whether to watch it.
7. As a YouTube viewer, I want the result panel to appear inline on the page so that I do not lose my place or have to navigate away.
8. As a YouTube viewer, I want a close button on the result panel so that I can dismiss it when I am done.
9. As a YouTube viewer, I want closing the result to prompt a simple "Useful / Not useful" question so that I can give feedback with minimal effort.
10. As a YouTube viewer, I want to see a brief "Thanks!" confirmation after submitting feedback so that I know my response was received.
11. As a YouTube viewer, I want previously analyzed videos to load their results instantly so that I do not wait for repeat analyses.
12. As a YouTube viewer, I want the cache to be scoped to my browser so that my analysis history is private.
13. As a YouTube viewer, I want stale cached results to be automatically cleared after 30 days so that I can get a fresh analysis on older results.
14. As a YouTube viewer, I want a clear error message if the analysis fails so that I know something went wrong and can try again.
15. As a YouTube viewer, I want a retry button when an analysis fails so that I do not have to reload the page.
16. As a YouTube viewer, I want a distinct message when I have hit the rate limit so that I understand why the button is not working.
17. As a YouTube viewer, I want the extension to work on any YouTube video page without configuration so that setup is zero-friction.
18. As a YouTube viewer, I want to install Baithound from the Chrome Web Store so that installation is safe and one-click.
19. As a YouTube viewer, I want the extension to automatically update so that I always have the latest version without manual action.
20. As a product owner, I want user feedback (useful/not useful) logged on the backend so that I can evaluate analysis quality over time.
21. As a product owner, I want IP-based rate limiting enforced on the backend so that no single user can abuse the free service.
22. As a product owner, I want rate limit state to persist across requests so that limits cannot be bypassed by restarting the browser.
23. As a product owner, I want the AI prompt to sample the transcript (beginning, middle, end) rather than truncating so that long videos are analyzed accurately within a fixed token budget.
24. As a product owner, I want all AI calls to use GPT-4o mini so that cost per analysis remains predictable and low.
25. As a product owner, I want the extension to request only the minimum necessary Chrome permissions so that Chrome Web Store review is straightforward.

## Implementation Decisions

### Chrome Extension

- **Manifest V3** with vanilla JavaScript (no bundler required for v1).
- Permissions: `storage`, plus `host_permissions` for `*.youtube.com` and the Cloudflare Worker URL.
- A content script runs on `*.youtube.com/watch*` pages.

#### TranscriptExtractor
- Reads the `ytInitialPlayerResponse` global object injected into the YouTube page DOM.
- Detects whether a transcript (caption track) is present; if absent, signals that the button should not be rendered.
- Samples the transcript in three chunks — beginning, middle, and end — to stay within a ~6,000 token budget. Chunk boundaries are calculated by dividing the total cue count into thirds and taking a fixed window from each.
- Returns a plain-text string (not timestamped) suitable for inclusion in an AI prompt.

#### CacheManager
- Uses `chrome.storage.local` as the backing store.
- Cache key: YouTube video ID (extracted from the URL query string).
- Cache value: `{ summary, score, explanation, cachedAt }` where `cachedAt` is a Unix timestamp.
- On every read, entries older than 30 days are deleted.
- Exposes a simple get/set interface; callers do not interact with `chrome.storage` directly.

#### ApiClient
- Sends a single POST request to the Cloudflare Worker endpoint with JSON body: `{ videoId, title, description, transcript }`.
- Implements a 10-second timeout; any request exceeding this is treated as a failure.
- Parses the Worker response and maps HTTP status codes to typed result states: `success`, `error`, `rate_limited`.
- Does not retry automatically; retry is user-initiated via the UI.

#### ButtonInjector
- Waits for the YouTube action bar element to appear in the DOM (YouTube is a SPA and elements mount asynchronously).
- Uses a `MutationObserver` to detect navigation between video pages without full page reloads.
- Injects the Baithound button adjacent to the like/dislike controls.
- Checks the cache on injection; if a cached result exists, renders the button in a "cached" state (result available immediately on click).
- Manages button lifecycle across SPA navigations, removing and re-injecting on page change.

#### ResultPanel
- Renders the analysis result as an inline accordion panel below the action bar.
- Displays: score badge (e.g. "7/10"), one-line explanation, summary paragraph.
- Includes a close button. Clicking close collapses the result and reveals a two-button feedback row ("Useful" / "Not useful").
- On feedback selection, fires the feedback event via ApiClient and replaces the feedback row with a "Thanks!" message that auto-dismisses after 1.5 seconds, fully collapsing the panel.
- Renders distinct UI states: loading spinner, success (result), error (message + retry button), rate limited (message, no retry).

### Cloudflare Worker

- Single Worker handling two routes: `POST /analyze` and `POST /feedback`.
- Every request is validated against two checks before routing: `Origin` header must match the extension's `chrome-extension://` URI, and `X-Baithound-Key` header must match the Worker secret. Fails with 403 if either check fails.
- Deployed with a Cloudflare KV namespace bound for rate limit state.
- OpenAI API key stored as a Worker secret (environment variable), never exposed to the client.

#### RateLimiter
- Implements a sliding window algorithm using Cloudflare KV.
- Key: client IP address (from `CF-Connecting-IP` header).
- Value: `{ count, windowStart }` — a JSON object stored with a TTL of 1 hour.
- Allows 10 requests per IP per rolling hour. Returns a typed result indicating allowed or denied.
- Encapsulates all KV interaction; the route handler only calls `checkLimit(ip)`.

#### AiAnalyzer
- Constructs a system prompt instructing GPT-4o mini to return a JSON object with fields: `score` (integer 1–10), `explanation` (string, one sentence), `summary` (string, 2–4 sentences).
- Passes video title, description, and sampled transcript as the user message.
- Calls the OpenAI Chat Completions API with `response_format: { type: "json_object" }` to guarantee parseable output.
- Validates the parsed response shape before returning; throws on invalid structure so the route handler can return a clean error.

#### FeedbackHandler
- Accepts `{ videoId, feedback }` where `feedback` is `"useful"` or `"not_useful"`.
- Logs the payload via `console.log` (visible in Cloudflare live log tail).
- Always returns 200; feedback is best-effort and never blocks the user.

### API Contract

**POST /analyze**
```
Headers:  Origin: chrome-extension://<extension-id>
          X-Baithound-Key: <shared-secret>
Request:  { videoId: string, title: string, description: string, transcript: string }
Response 200: { score: number, explanation: string, summary: string }
Response 403: { error: "forbidden" }
Response 429: { error: "rate_limited" }
Response 500: { error: "analysis_failed" }
```

**POST /feedback**
```
Headers:  Origin: chrome-extension://<extension-id>
          X-Baithound-Key: <shared-secret>
Request:  { videoId: string, feedback: "useful" | "not_useful" }
Response 200: {}
Response 403: { error: "forbidden" }
```

## Testing Decisions

A good test validates observable external behaviour — inputs and outputs — without asserting on internal implementation details like private variables, intermediate state, or specific function call sequences. Tests should remain valid through refactors as long as the module's contract does not change.

### TranscriptExtractor
- Test that a valid `ytInitialPlayerResponse` with captions returns a non-empty string.
- Test that a response with no caption tracks returns a signal indicating absence (null or a typed absence value).
- Test that the sampling correctly produces three chunks: verify that content from the beginning, middle, and end of a long transcript all appear in the output.
- Test that the total output stays within the token budget for transcripts of varying lengths.

### CacheManager
- Test that storing a result and retrieving it by video ID returns the correct value.
- Test that retrieving a video ID not in the cache returns null.
- Test that an entry with a `cachedAt` timestamp older than 30 days is not returned and is deleted from storage.
- Test that a fresh entry (within 30 days) is returned correctly.
- Test that storing multiple entries and reading one does not affect the others.

### RateLimiter
- Test that the first request from a new IP is allowed.
- Test that 10 requests from the same IP within an hour are all allowed.
- Test that the 11th request from the same IP within an hour is denied.
- Test that after the sliding window expires, the same IP is allowed again.
- Test that requests from different IPs do not share rate limit state.

### AiAnalyzer
- Test that a valid OpenAI response is parsed into the correct `{ score, explanation, summary }` shape.
- Test that a response with a missing field throws or returns a typed error.
- Test that a response where `score` is outside 1–10 is handled gracefully.
- Test with a mocked OpenAI client to avoid live API calls in CI.

## Out of Scope

- **Feed card support** — the button will not appear on video thumbnails in the home feed, search results, or sidebar recommendations. Deferred to v2.
- **Thumbnail analysis** — no image understanding; analysis is based on title, description, and transcript only.
- **User accounts and authentication** — the service is fully anonymous. No login, no OAuth, no persistent user identity.
- **Non-English transcripts** — no translation layer; analysis quality on non-English content is undefined and not guaranteed.
- **Firefox or other browsers** — Chrome only for v1.
- **Mobile browsers** — Chrome extensions do not run on mobile Chrome.
- **Transcript chunking strategies beyond sampling** — no summarisation chains, no embeddings-based retrieval.
- **Analytics dashboards** — feedback is logged but not aggregated or visualised in v1.
- **Monetisation or usage tiers** — the service is free with no premium features.

## Further Notes

- The Cloudflare Worker validates every inbound request using two checks in combination: (1) the `Origin` header must match `chrome-extension://<extension-id>`, and (2) a shared secret header `X-Baithound-Key` must match a value stored as a Worker secret. Requests failing either check receive a 403 with no body. The shared secret is baked into the extension at build time and rotatable via a new extension release.
- YouTube is a single-page application. The content script must handle navigation events (via `MutationObserver` or the `yt-navigate-finish` custom event) to re-inject the button when the user moves between video pages without a full page reload.
- `chrome.storage.local` has a default quota of 5MB. At roughly 1–2KB per cached result, this supports 2,500–5,000 cached analyses — more than sufficient for personal use, but worth monitoring if usage grows.
- The extension should be reviewed against the Chrome Web Store Developer Program Policies before submission, particularly around remote code execution (not used) and data collection disclosure (feedback logging should be disclosed in the Store listing privacy section).
