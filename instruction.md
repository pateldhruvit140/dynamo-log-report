There is an Apache-style access log at /app/access.log. Parse it and write a
summary to /app/report.json.

The file must be a JSON object with exactly these three keys:

  total_requests  – integer, total number of log lines
  unique_ips      – integer, count of distinct client IP addresses
  top_path        – string, the URL path that appears most often in GET/POST
                    (or equivalent) request lines

Success criteria:

1. /app/report.json exists and contains valid JSON (a top-level object).
2. total_requests equals the exact number of request lines in the log.
3. unique_ips equals the exact number of distinct IP addresses in the log.
4. top_path is the single most-requested URL path in the log.
