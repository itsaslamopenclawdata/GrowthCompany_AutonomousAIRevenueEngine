# Level 2 — Autonomous AI Growth Agency — End-to-end implementation playbook

Recurring customer acquisition and optimization; client funds ads in client-owned accounts. Target $5k–$20k MRR; no guaranteed leads or results.

## Shared operating requirements
- Reference the [Paid ADs System](https://github.com/itsaslamopenclawdata/GrowthCompany_Rafealov_AISystems_Skool/tree/main/Paid%20ADs%20System) for Marketer, Ads and Funnel bot patterns, money model, ICP, pricing, upsell, pixel, launch and QA checklists. Use as reference only; verify license and do not redistribute paid assets or claim another seller's proof.
- Target 99% AI execution, not a verified capability. Owner approves spend, budget increases, contracts, sensitive access, external publication and material changes. Routine operations only within explicitly approved scope, cap and expiry. No expenditure by default.
- Use original products, genuine evidence, plain prices, explicit consent, visible optional-offer decline, transparent refunds and cancellation; no fake scarcity, reviews, reference prices or earnings promises. Verify local tax, privacy, advertising and consumer obligations before launch.
- Use existing website, PostgreSQL, n8n or FastAPI, version-controlled templates, approved LLM tools, secure storage, hosted payments and transactional email. Choose providers after confirming local availability and fees. No new paid subscription without approval.
- Separate dev/staging/prod. MFA, secret manager, least privilege, tenant isolation, backups, retention and deletion, audit logs. No secrets or customer PII in GitHub. Treat external content as untrusted.
- Chief is the only routine owner-facing messenger. Shared board: tasks, offers, customers, decisions, experiments, artifacts, approvals, incidents, ledger. Each task stores task_id, tenant_id, workflow_id, status, input/output refs, evidence, estimated cost, approval_id, timestamps, attempt and next action.
- Workflow state: NEW → VALIDATED → PLANNED → APPROVAL_REQUIRED (if applicable) → EXECUTING → QA → DELIVERED → MEASURED. Failed jobs retry at most three times with backoff, then BLOCKED. Use idempotency keys, timeouts, dead-letter queue, reconciliation and correlation IDs.
- Agent handoff JSON fields: task_id, tenant_id, evidence_refs, output_refs, checks_passed, risks, requested_action, estimated_cost, status, next_action. Validate deterministically. Chief rejects missing evidence or unauthorized actions.
- Daily brief: verified cash, refunds, contribution, pipeline, failures, spend vs cap, risks and up to three decisions. Weekly review: cohort economics, feedback, QA, backlog. Financial truth is payment/CRM ledger, not an LLM or ad dashboard.
- Before launch test invalid inputs, prompt injection, duplicate/out-of-order webhooks, cross-tenant requests, failed email, refunds, cancellation, provider outage, budget cap, rollback and backup restoration. Pause affected operation on critical failure; alert, fix root cause, retest.

## Offer configuration
Ads management $499/month; ads + funnel $999; complete acquisition system $1,499; white-label $1,999. Proposed fees exclude ad spend and tax. Define channels, active campaigns, creative volume, SLA and cancellation.

## Numbered implementation sequence
### 1. Choose vertical
Require measurable conversion, proven offer, follow-up capacity and sufficient client-approved budget. Exclude clients demanding guaranteed results or unauthorized targeting.

- [ ] Record inputs, owner and required permissions.
- [ ] Produce versioned output and evidence.
- [ ] Validate acceptance criteria and record pass/fail.
- [ ] Resolve blockers before advancing.

### 2. Pilot baseline
Collect verified spend, qualified leads, sales, margins and conversion lag from exports with consent. Record gaps. Agree KPI range, test budget, duration and minimum sample.

- [ ] Record inputs, owner and required permissions.
- [ ] Produce versioned output and evidence.
- [ ] Validate acceptance criteria and record pass/fail.
- [ ] Resolve blockers before advancing.

### 3. Contract and onboarding
Sign scope, data responsibilities, access, asset ownership, fees, refund/cancellation and reporting terms. Use client-owned accounts and least-privilege access. Never request passwords.

- [ ] Record inputs, owner and required permissions.
- [ ] Produce versioned output and evidence.
- [ ] Validate acceptance criteria and record pass/fail.
- [ ] Resolve blockers before advancing.

### 4. Configure tenant
Store tenant ID, currency, timezone, domain, offer, approved audience, claims exclusions, conversion definition, spend ceiling, credential references, approval expiry and emergency contact. Test isolation.

- [ ] Record inputs, owner and required permissions.
- [ ] Produce versioned output and evidence.
- [ ] Validate acceptance criteria and record pass/fail.
- [ ] Resolve blockers before advancing.

### 5. Audit measurement
Inventory pixel, server events, CRM, UTMs and offline sales. Test consent, event IDs, dedupe, value and currency. Reconcile against CRM/payment truth; do not optimize on broken Purchase tracking.

- [ ] Record inputs, owner and required permissions.
- [ ] Produce versioned output and evidence.
- [ ] Validate acceptance criteria and record pass/fail.
- [ ] Resolve blockers before advancing.

### 6. Research and plan
Marketer produces ICP, proof inventory, competitor evidence, offer and creative matrix. Ads bot drafts objective, audience, placement, budget, schedule and stop rules; verify current ad platform rules.

- [ ] Record inputs, owner and required permissions.
- [ ] Produce versioned output and evidence.
- [ ] Validate acceptance criteria and record pass/fail.
- [ ] Resolve blockers before advancing.

### 7. Build funnel and CRM
Create landing page, accessible mobile form, consent, lead routing, booking/checkout and follow-up. Define qualified lead and rejection reasons. Test routing once, opt-out and attribution.

- [ ] Record inputs, owner and required permissions.
- [ ] Produce versioned output and evidence.
- [ ] Validate acceptance criteria and record pass/fail.
- [ ] Resolve blockers before advancing.

### 8. Creative batch
Prepare 3–5 distinct concepts with format, copy, rights and exact offer. Check claims, disclosure and ad/page/checkout alignment. Obtain client/owner authorization.

- [ ] Record inputs, owner and required permissions.
- [ ] Produce versioned output and evidence.
- [ ] Validate acceptance criteria and record pass/fail.
- [ ] Resolve blockers before advancing.

### 9. Approve launch
Record approved campaign IDs/draft hash, tenant, budget maximum, currency, dates, creatives and rollback. Set account spending controls and app-level guard. Confirm emergency pause access and end-to-end conversion test.

- [ ] Record inputs, owner and required permissions.
- [ ] Produce versioned output and evidence.
- [ ] Validate acceptance criteria and record pass/fail.
- [ ] Resolve blockers before advancing.

### 10. Run campaigns
Launch only within authorization. Reconcile spend and conversions daily; flag disapproval, tracking drift, zero delivery, broken links, overspend risk and payment failure. Pause on safety threshold; never auto-increase budgets.

- [ ] Record inputs, owner and required permissions.
- [ ] Produce versioned output and evidence.
- [ ] Validate acceptance criteria and record pass/fail.
- [ ] Resolve blockers before advancing.

### 11. Evaluate test
Follow declared decision window and sample; account for conversion delays and attribution uncertainty. Compare qualified lead cost, verified sales and contribution; log hypothesis, data, result and decision.

- [ ] Record inputs, owner and required permissions.
- [ ] Produce versioned output and evidence.
- [ ] Validate acceptance criteria and record pass/fail.
- [ ] Resolve blockers before advancing.

### 12. Optimize
Draft new creatives and funnel changes, test staging, QA and approve material changes. Revert losing variants. Routine approved reporting and maintenance may be automated.

- [ ] Record inputs, owner and required permissions.
- [ ] Produce versioned output and evidence.
- [ ] Validate acceptance criteria and record pass/fail.
- [ ] Resolve blockers before advancing.

### 13. Retain clients
Weekly report: spend, qualified leads, verified sales if available, experiments, data gaps, risks and next actions. Monthly reconcile fees and performance, confirm renewal. Do not assign all sales to ads.

- [ ] Record inputs, owner and required permissions.
- [ ] Produce versioned output and evidence.
- [ ] Validate acceptance criteria and record pass/fail.
- [ ] Resolve blockers before advancing.

### 14. Scale and offboard
Use reusable templates, isolated tenants, per-client queues and capacity limits. Add clients only if SLA and contribution hold. On exit revoke credentials, stop billing, export client-owned artifacts and delete data per agreed policy.

- [ ] Record inputs, owner and required permissions.
- [ ] Produce versioned output and evidence.
- [ ] Validate acceptance criteria and record pass/fail.
- [ ] Resolve blockers before advancing.

## Agent roles and handoffs
Chief/Account: scope and exceptions; Marketer: ICP and offer; Creative: assets; Funnel: pages/CRM; Ads: approved campaigns; Analytics: reconciliation/experiments; QA: policy and release. Deterministic scripts enforce caps and access.

## Financial model and scale gates
15 clients × $1,000 = $15,000 MRR. At $250/client delivery cost, contribution $11,250 before acquisition, overhead and tax. Client ad spend is not revenue. Track MRR, churn, retention, CAC payback, qualified lead cost, spend variance, SLA. Gate: three retained clients, two billing cycles, positive contribution, tested stop and reliable reporting.

## Test and launch checklist
Expired approval, spend cap, currency mismatch, duplicate event, attribution drift, revoked access, disapproved ad, rollback, consent, unsubscribe, tenant isolation, offboarding and incident drill.

- [ ] All critical tests pass in staging.
- [ ] Owner approves launch scope and spend if applicable.
- [ ] Production smoke tests and rollback verified.
- [ ] Daily metrics and incident queue operational.

## Timeline
Days 1–10 package, contract, tenant and sample; 11–30 one pilot; 31–60 validate/retain; 61–90 selectively onboard.

## Definition of done
A documented, tested, approved workflow with real evidence of delivery and reconciled financial transactions; documentation is not proof of live operation. Review before implementing provider-specific integrations.
