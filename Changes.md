# Investigation Notes

## Manual endpoint observations

The API started successfully on `http://localhost:3001` and reported that it loaded 1,000 movie quotes. All three required endpoints returned successfully during the baseline check.

- `GET /api/quotes/unpaginated` returned HTTP 200 in **0.003222 seconds** and downloaded **140,537 bytes**.
- `GET /api/quotes?page=1&limit=20` returned HTTP 200 in **0.001866 seconds** and downloaded **2,851 bytes**.
- `POST /api/favorites` with `{"quoteId":42}` returned HTTP 200 in **0.058642 seconds** and downloaded **47 bytes**.

The unpaginated response was approximately 49.3 times larger than the paginated response in this run. The POST request consistently included an approximately 50 ms delay, which is consistent with the synchronous busy-wait in the starter server.

## Intentional starter issues observed in source

The starter server includes five intentionally injected issues. They were left unchanged for this challenge so the load test measures the supplied implementation rather than a repaired version.

1. CORS middleware is not enabled, so browser clients hosted on another origin may be blocked.
2. The unpaginated endpoint forces chunked transfer encoding instead of providing a content length.
3. `totalPages` is calculated as 51 for 1,000 quotes with a limit of 20; the correct value is 50. The live response confirmed `currentPage: 1`, `totalPages: 51`, and `total: 1000`.
4. `POST /api/favorites` blocks the Node.js event loop synchronously for approximately 50 ms per request.
5. The favorites endpoint does not validate `quoteId` before storing it.

The baseline values above are single-user measurements from the same local machine used for the Artillery runs. An additional invalid-payload probe, `POST /api/favorites` with `{}`, returned HTTP 200 and the same success message, confirming that malformed input is accepted. The timing and throughput values in `LOAD_TEST.md` are expected to differ from the assignment's illustrative examples because they depend on the local environment and the supplied implementation.
