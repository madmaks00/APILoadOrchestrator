# API Load Orchestrator

**A browser-based workbench for HTTP load experiments and request diagnostics.** Configure a request, choose a traffic shape, and inspect the individual requests behind the throughput and latency charts.

![The API Load Orchestrator dashboard, live metrics and request traces](docs/media/demo.gif)

*Dashboard walkthrough using a local demo endpoint. The displayed timings describe that fixture.*

## What you can explore

| Area | What it shows |
| --- | --- |
| Test Orchestrator | Request method, URL, query parameters, headers, body, authentication, timeouts, and traffic settings |
| Fleet Infrastructure | Health probes for configured endpoints and process telemetry when the target exposes a compatible metrics endpoint |
| Request Traces | Per-request timing, HTTP status, and response details for investigating failures |
| SLA Assertions | Configured performance thresholds evaluated against the recorded results |
| System Output | Execution and diagnostic events for the current session |

## Try a local run

Install Node.js 24, then run the Vite app.

```bash
npm ci
npm run dev
```

Open the URL printed by Vite. Enter a local HTTP endpoint that permits the frontend origin through CORS. Start with one virtual user, a short duration, and a small request limit. Select **Trigger**, then open **Request Traces** to verify the expected status and response. Use a service you own or have permission to test.

Use `npm run build` for a production build and `npm run lint` for the configured ESLint checks. The [deployment workflow](.github/workflows/deploy.yml) installs dependencies and builds the static app.

## How it works

The React UI handles configuration and result views. [The load engine](src/hooks/useLoadEngine.ts) uses browser `fetch`, schedules constant, ramp, or spike traffic, and records elapsed time and status per request. [Statistics helpers](src/utils/stats.ts) calculate percentiles and evaluate assertions. [The fleet hook](src/hooks/useServerFleet.ts) keeps health and optional process metrics separate from request results.

Browser timings include client scheduling, connection behavior, network, and response handling. Background tab throttling and CORS can materially affect results. For controlled database experiments and native workers, see [BenchForge](https://github.com/madmaks00/BenchForge).

[License](LICENSE)
