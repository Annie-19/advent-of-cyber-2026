# Day 12 – Race Conditions

## Overview
Day 12 of Advent of Cyber 2026 introduced race conditions and how timing vulnerabilities can affect web applications.

The challenge involved investigating the Wareville Incident Review Portal, where multiple requests could interact with the same report before its state was updated.

## What I learned
- How race conditions occur when concurrent requests access shared resources.
- The difference between sequential and concurrent HTTP requests.
- How HTTP POST requests interact with backend endpoints.
- How Python's `concurrent.futures` can be used to send concurrent requests.
- Why backend validation must account for simultaneous operations.
- How atomic operations, database transactions, locking and idempotency help prevent race conditions.

## Practical skills
- Python scripting
- HTTP request handling
- API endpoint analysis
- Concurrent request testing
- Web application security testing

## Key takeaway
A security check that works for sequential requests may fail when multiple requests arrive simultaneously.

Backend systems must enforce security rules consistently, regardless of request timing.

**Day 12 completed! 🎄**
