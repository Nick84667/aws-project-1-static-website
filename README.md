# AWS Project 1 — Static Website Hosting (Amazon S3 + CloudFront)

## Overview
This project hosts a static portfolio website on Amazon S3 and delivers it globally via Amazon CloudFront.
It demonstrates core AWS web fundamentals: static hosting, CDN caching, secure origin access, and HTTPS readiness.

## Architecture
High-level flow:
User → CloudFront (CDN) → S3 (origin)

## What I built
- An S3 bucket containing website assets (`index.html` and optional static files).
- A CloudFront distribution configured to serve the site globally with caching.
- Validation steps to confirm the site works end-to-end through CloudFront.

## Repository structure
- `src/` — website source (HTML/CSS/JS)
- `docs/` — architecture diagram + screenshots (evidence)
- `infra/` — placeholder for future IaC (Terraform/CDK)
- `scripts/` — optional automation scripts (upload/invalidate)

## Validation checklist
1. Open the CloudFront domain: `https://<distribution-domain>`
2. Confirm the homepage loads correctly.
3. Optional: verify caching behavior by checking response headers across refreshes.

## Evidence
Store screenshots in: `docs/screenshots/`

## Costs
This project is free-tier friendly for low traffic usage.
Optional hardening (e.g., AWS WAF) is not enabled by default due to additional costs.

## Roadmap (next iteration)
- Rebuild the same architecture using Infrastructure as Code (Terraform/CDK).
- Add automated deployment (CI/CD) and observability (metrics/logs).


