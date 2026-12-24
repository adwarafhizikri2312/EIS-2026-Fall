\# Assignment 2: Incident Postmortem (Simulated Outage)



\- \*\*Author:\*\* Adwa Rafhi Zikri (@adwarafhizikri2312)

\- \*\*NIM:\*\* 12550312510

\- \*\*Program:\*\* Information Systems, UIN Sultan Syarif Kasim Riau

\- \*\*Course:\*\* English for Information Systems (Fall 2026)

\- \*\*Incident Date (Simulated):\*\* December 22, 2026

\- \*\*Severity:\*\* Medium (portal remained reachable, but API and login responses degraded sharply)

\- \*\*Status:\*\* Resolved



\## Summary



During a simulated peak enrollment window, the campus academic portal experienced elevated latency and intermittent 504 gateway timeouts for 35 minutes (09:00–09:35 WIB). No student records were lost or corrupted, and service recovered after adding a missing database index and restoring connection pool limits.



\## Timeline (Simulated)



\- \*\*09:00 WIB:\*\* Course registration opens; concurrent login and API requests spike.

\- \*\*09:08 WIB:\*\* Monitoring alerts report p95 latency crossing 6 seconds on authentication endpoints.

\- \*\*09:15 WIB:\*\* On-call team inspects logs and observes exhausted database connection pools.

\- \*\*09:22 WIB:\*\* Investigation identifies unindexed session lookups causing full table scans and slow queries.

\- \*\*09:29 WIB:\*\* Index applied to `session\_token`, stale connections recycled, and API timeout thresholds tuned.

\- \*\*09:35 WIB:\*\* Error rate returns to baseline and dashboards remain green for 15 minutes.



\## Root Cause



A recent deployment removed a composite index on the active sessions table while the upstream API gateway retained aggressive retry defaults. Under burst traffic, slow queries held connections open longer, triggering retry storms that amplified load on the database.



\## Impact



\- Roughly 18% of login attempts during the window required a retry or timed out.

\- No unauthorized access, data loss, or billing/grade discrepancies occurred.



\## Action Items



1\. \*\*Pre-release schema checks:\*\* Add automated migration checks to block drops of indexes used by hot queries.

2\. \*\*Load testing:\*\* Run a staged registration traffic simulation at least 5 days before peak enrollment.

3\. \*\*Alerting \& retries:\*\* Add jittered backoff on client retries and alert when p95 latency exceeds 2.5 seconds.

