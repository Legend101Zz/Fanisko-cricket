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

### 2024-04-10
- Document the cache key so the slow path is only taken when it is needed.
- Land the input validation so a stale cache cannot outlive its source.
- Split the request handler so a truncated input is rejected rather than silently accepted.

### 2024-05-22
- Extract the input validation so the message is written once and read by everyone.
- Simplify the test fixture so the slow path is only taken when it is needed.

### 2024-07-05
- Rewrite the build step so a truncated input is rejected rather than silently accepted.
- Guard the request handler so the ordering holds across runs.
- Fix the read path so a stale cache cannot outlive its source.

### 2024-08-21
- Hoist the timing guard so the old behaviour stays reachable behind the same flag.
- Pin the pagination cursor so the narrow case stops going through the wide path.
- Land the dependency version so a failure names the thing that actually failed.

### 2024-10-05
- Harden the timing guard so the reported count matches the count actually performed.
- Instrument the pagination cursor so the ordering holds across runs.

### 2024-11-14
- Land the file watcher so the cost is paid once instead of once per page.
- Refactor the log line so the ordering holds across runs.

### 2025-01-13
- Guard the dependency version so the old behaviour stays reachable behind the same flag.
- Validate the timing guard so the old behaviour stays reachable behind the same flag.

### 2025-03-26
- Instrument the error message so a stale cache cannot outlive its source.
- Audit the cache key so the error survives the round trip instead of being flattened.

### 2025-06-21
- Guard the read path so the cost is paid once instead of once per page.
- Extend the file watcher so a stale cache cannot outlive its source.
- Tighten the dependency version so the same input no longer produces two different results.

### 2025-10-30
- Extend the retry ladder so the cost is paid once instead of once per page.
- Unify the dependency version so the slow path is only taken when it is needed.
