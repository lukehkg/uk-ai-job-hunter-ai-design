# UK source research - 2026-11-29

Live probe of candidate keyless sources for the daily collection
pipeline. Verdicts: READY = healthy and worth integrating next.

| Source | Status | Listings seen | UK-relevant hits | Latency | Verdict |
|---|---|---|---|---|---|
| NHS Jobs (XML feed) | 200 | 0 | 115 | 0.34s | CHECK (200) |
| DWP Find a Job (RSS) | 200 | 0 | 6 | 0.39s | CHECK (200) |
| Civil Service Jobs | 200 | 0 | 3 | 0.9s | CHECK (200) |
| Remotive | 200 | 16 | 16 | 0.08s | READY |
| RemoteOK | 200 | 101 | 101 | 0.48s | READY |
| Jobicy | 200 | 100 | 79 | 0.06s | READY |
| The Muse | 404 | 0 | 0 | 0.21s | CHECK (404) |

**Verdict: 3/7 sources READY.**
Integration order (volume x UK-density): NHS XML -> DWP RSS ->
Civil Service -> Remotive/RemoteOK/Jobicy (remote slice) -> The Muse.