# Performance & Load Non-Functional Requirements (JMeter)

| NFR ID | Category | Related US | Non-Functional Requirement |
|--------|----------|------------|----------------------------|
| PERF-1 | Load | US-001, US-002 | The system shall successfully process 50 concurrent user registration requests (email or phone) with an average response time under 2 seconds and an error rate below 1%. |
| PERF-2 | Load | US-003 | The system shall return the event list to 100 concurrent users with an average response time under 3 seconds and an error rate below 1%. |
| PERF-3 | Load | US-004 | The system shall return filtered event results to 100 concurrent users with an average response time under 2 seconds and an error rate below 1%. |
| PERF-4 | Load | US-005 | The system shall process 50 concurrent reservation cancellation requests with an average response time under 2 seconds, an error rate below 1%, and no data corruption or race conditions. |
| PERF-5 | Load | US-007, US-008, US-009 | The system shall process 20 concurrent admin requests (event creation, edit, or cancellation) with an average response time under 3 seconds and an error rate below 1%. |
| PERF-6 | Stress | US-003 | The system shall degrade gracefully under stress conditions, returning meaningful error responses rather than crashing when the number of concurrent users exceeds 200. |
| PERF-7 | Stress | US-001 | The system shall maintain data integrity with no duplicate accounts or corrupted records when 100 concurrent registration requests are submitted simultaneously. |
| PERF-8 | Throughput | US-003 | The system shall sustain a throughput of at least 50 requests per second on the event listing endpoint under normal load conditions. |
| PERF-9 | Throughput | US-001, US-002 | The system shall sustain a throughput of at least 20 registration requests per second under normal load conditions. |
| PERF-10 | Response Time | US-003, US-004 | The 95th percentile response time for all event browsing and filtering requests shall not exceed 4 seconds under a load of 100 concurrent users. |
| PERF-11 | Response Time | US-001, US-002 | The 95th percentile response time for all registration requests shall not exceed 3 seconds under a load of 50 concurrent users. |
| PERF-12 | Ramp-Up | ALL | The system shall handle a gradual ramp-up from 0 to 100 concurrent users over 60 seconds without exceeding a 2% error rate on any endpoint. |
```
