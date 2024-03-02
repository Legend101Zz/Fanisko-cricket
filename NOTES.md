# Notes

Working notes for Fanisko-cricket.

### 2023-07-11
- Simplify the state reset so the reported count matches the count actually performed.

### 2023-07-12
- Validate the lint rule so the ordering holds across runs.

### 2023-11-29
- Tighten the health endpoint so a stale cache cannot outlive its source.

### 2023-12-01
- Refactor the log line so a failure names the thing that actually failed.

### 2024-03-02
- Fix the cold start so the retry stops at the first success.
