---
job_id: 2931
company: Jump Trading
title: Quantitative Developer, Trading Team
link: https://www.jumptrading.com/hr/job?gh_jid=8105914
date: 2026-12-16
---

## Cover letter

Jump wants a quantitative developer who keeps a research team's pipeline reliable: chasing failed jobs to their source, fixing them, and making ML models run faster. I build pipelines that check themselves and models that run within tight latency budgets.

My demand forecasting platform runs as an orchestrated Prefect pipeline covering ingestion, dbt and DuckDB transformations, backtesting, drift monitoring and conditional retraining. Automated leakage tests fail the build if any feature reads past the forecast origin, so a broken research step is caught before it reaches a forecast. I validated it with rolling-origin backtesting across 6 expanding-window folds.

On performance, I exported a fraud model to ONNX Runtime, 2.9× faster than eager PyTorch at batch size 1, and served it through FastAPI at 5.1 ms p99 against a 50 ms budget. I have also set up CI/CD with GitHub Actions and fixed failing load balancer health checks and container import paths when deploying a model on AWS ECS Fargate.

Python is my main language. I have not used C++ and I have not worked in a live trading environment. I hold a B.Sc. in Statistics, can start immediately and am willing to relocate to Singapore or Hong Kong. I would be glad to talk.

Oluwatobi Melvyn Mayungbo
mlvyn.t@gmail.com

## Why this company

At Jump, research outcomes go straight into live trading, so a stable pipeline is worth real money. A role that mixes debugging, performance work and research support suits how I like to work.

## Tailored CV

output/cvs/Oluwatobi_Mayungbo_CV_Jump_Trading_Quantitative_Developer_Trading_Team.pdf (and .docx)
