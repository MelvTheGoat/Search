---
job_id: 15344
company: Higgsfield
title: Backend Software Engineer, Trust & Safety (Anti-Fraud)
link: https://jobs.ashbyhq.com/higgsfieldai/b79ca21f-5dba-47fa-8908-43d5174a62e4
date: 2026-12-17
---

## Cover letter

Higgsfield wants a backend engineer to turn existing ML scores and risk signals into enforcement services, operator tools and audit trails, with retries, duplicate events and concurrent requests handled correctly. Those are the problems I have built backends to solve.

My double-entry ledger API enforces correctness in the database: every mutating endpoint needs an Idempotency-Key, so a replayed request returns the original response and creates nothing, and events go out through a transactional outbox. Its headline test fires simultaneous transfers and checks that exactly half succeed and no balance goes negative, one of 138 tests run against real PostgreSQL and Redis. I benchmarked pessimistic against optimistic locking and found where each one breaks under load.

On the risk side, my web3-risk-mcp server turns findings into a score through a public rule table, and one failing data source never breaks an investigation: missing data lowers confidence instead of the score. My fraud model runs behind FastAPI at 5.1 ms p99 with append-only audit logs for every decision. For operators, Reckon gives reviewers a screen with match confidence, audit trails and suggested actions.

I have not used Go or Stripe. I hold a B.Sc. in Statistics, can start immediately and am willing to relocate to Almaty. I would be glad to talk.

Oluwatobi Melvyn Mayungbo
mlvyn.t@gmail.com

## Why this company

Higgsfield's ML and analytics teams already find the fraud, and this role makes sure the protections actually hold in production. I like work where the backend has to be correct under retries and concurrency, because a control that fails quietly is worse than none.

## Tailored CV

output/cvs/Oluwatobi_Mayungbo_CV_Higgsfield_Backend_Software_Engineer_Trust_Safety_A.pdf (and .docx)
