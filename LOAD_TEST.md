# Load Test Report: Movie Quote API

## Test Configuration

- Tool: Artillery 2.0.33
- Total duration per endpoint run: 60 seconds, consisting of 10 seconds warm-up, 30 seconds ramp-up, and 20 seconds at the peak arrival rate.
- Peak arrival rate: 50 new virtual users per second during the sustain phase.
- Target URL: `http://localhost:3001`
- Scenarios in the committed `load-test.yml`: unpaginated GET, paginated GET, and `POST /api/favorites`.
- Measurement date: 2026-08-21
- Comparison method: each endpoint was run separately with the same 60-second phase profile so that the endpoint metrics were not mixed together. Each isolated run generated 1,800 requests.

## Baseline: Single-User curl Results

The following outputs were captured before running Artillery:

```text
### GET /api/quotes/unpaginated
HTTP status: 200
Time: 0.003222s
Size: 140537 bytes

### GET /api/quotes?page=1&limit=20
HTTP status: 200
Time: 0.001866s
Size: 2851 bytes

### POST /api/favorites
HTTP status: 200
Time: 0.058642s
Size: 47 bytes
```

The unpaginated response was **140,537 bytes**, while the paginated response was **2,851 bytes**. The unpaginated payload was therefore approximately **49.3 times larger** in this run. The favorites request took approximately **58.6 ms**, which is consistent with the server's intentional synchronous 50 ms delay.

## Load Test Results: Unpaginated Endpoint

- Requests sent: 1,800
- Responses received: 1,800
- HTTP 200 responses: 1,800
- Median response time: **2 ms**
- p95 response time: **3 ms**
- Throughput: **30.00 responses per second**
- Error rate: **0.00%**

## Load Test Results: Paginated Endpoint

- Requests sent: 1,800
- Responses received: 1,800
- HTTP 200 responses: 1,800
- Median response time: **1 ms**
- p95 response time: **2 ms**
- Throughput: **30.00 responses per second**
- Error rate: **0.00%**

## Load Test Results: POST /favorites

- Requests sent: 1,800
- Responses received: 563
- HTTP 200 responses: 563
- Socket timeouts: 1,237
- Median response time for completed responses: **1,556.5 ms**
- p95 response time for completed responses: **7,260.8 ms**
- Throughput of completed responses: **9.38 responses per second**
- Error rate, counting timed-out requests: **68.72%**

## Comparison and Analysis

The paginated endpoint returned only 2,851 bytes in the single-user baseline, compared with 140,537 bytes for the unpaginated endpoint. That is a 49.3x reduction in response size. Pagination also reduced the measured median latency from 2 ms to 1 ms and p95 latency from 3 ms to 2 ms during the isolated localhost run. Both GET tests completed all 1,800 requests successfully, and both measured 30 responses per second because the configured arrival profile, rather than server saturation, capped the observed throughput in this environment.

The modest latency gap in this local run should not obscure the architectural improvement. Returning 20 quote records requires less JSON serialization, less memory movement, and less network transfer than returning all 1,000 records. The payload-size difference is already visible from the baseline measurements, and the paginated contract gives the service substantially more headroom as response data or traffic grows. A remote test or a more aggressive arrival profile would be more likely to expose the large-payload cost in response time and throughput.

The write path was materially less reliable than either GET path. Although 563 favorites requests completed with HTTP 200, 1,237 requests timed out. The completed requests had a median of 1,556.5 ms and a p95 of 7,260.8 ms. The synchronous busy-wait blocks Node.js's event loop for about 50 ms per request, so concurrent writes queue behind one another and eventually exceed the client timeout. This is the clearest failure exposed by the supplied implementation.

## What p95 Means and Why It Matters

The p95 response time is the latency value at or below which 95% of measured requests completed. The remaining 5% were slower than that value. It is more informative than an average when a small group of users experiences a long delay, because those slow requests can represent real timeouts, abandoned actions, or support incidents.

For the GET tests, 95% of unpaginated requests completed within 3 ms and 95% of paginated requests completed within 2 ms in this localhost run. For completed favorites responses, the p95 was 7,260.8 ms, showing that the slow tail was severe even though some writes completed quickly. The favorites timeout rate provides important additional context: the p95 describes completed responses, while the 68.72% error rate shows that many requests did not complete at all.

## Discovered Issues

The starter server was intentionally left unchanged, and the investigation confirmed or identified the following issues:

- CORS middleware is missing, so a browser client on another origin may be blocked.
- The unpaginated endpoint explicitly uses chunked transfer encoding.
- With 1,000 quotes and `limit=20`, the pagination response reports `totalPages: 51`; the correct value is 50.
- The favorites endpoint uses a synchronous approximately 50 ms busy-wait, blocking the Node.js event loop.
- The favorites endpoint accepts an invalid body. A probe with `{}` returned HTTP 200 and the success message instead of a validation error.
- The favorites endpoint returns HTTP 200 for a successful write, whereas the challenge's illustrative configuration shows 201; the committed test intentionally expects the actual starter behavior, HTTP 200.

## Reproduction

From this directory, install the server dependencies, start the API, and run the committed configuration:

```bash
cd server
npm install
npm start
```

In a second terminal:

```bash
npm install --global artillery
artillery run load-test.yml --output report.json
```

For clean endpoint comparisons, temporarily run one scenario at a time with the same phases shown in `load-test.yml`, as was done for the measurements in this report. The raw JSON reports used for this report are not committed because they are machine-specific run artifacts; the measured values and methodology are recorded above.
