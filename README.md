# Serj Sambros

Senior Salesforce developer in Phoenix, AZ. Since 2021 the in-house developer behind a heavily customized Salesforce org (Sales Cloud, Experience Cloud portals, Certinia, twenty-plus connected systems), and its solution architect and technical lead in all but title. Salesforce Platform Developer II.

I build integrations that keep working at 2 a.m., Apex that is bulk-safe and tested, flows where flows hold up, and the DevOps around both. Most recently: the org's first Agentforce agent, in production since October 2026.

## Salesforce projects

Patterns generalized from production work, rebuilt from scratch in November 2026 with tests and CI so they can be read, run, and judged. No employer code; every claim in a README was checked in a Developer Edition or scratch org before it was written down.

| Repository | What it does for an org | Proof |
|---|---|---|
| [sandbox-data-mask](https://github.com/s3rj/sandbox-data-mask) | Replaces personal data in sandboxes with deterministic fakes driven by custom metadata: a Lightning setup screen where choosing fields is ticking boxes, a rehearsal that tries the fakes against the org's own validation rules and flows and rolls back, a post-refresh hook, and a coverage audit against the schema | 71 Apex tests, 96% coverage; the screen, the rehearsal, and full runs exercised live in a scratch org |
| [integration-log-retry](https://github.com/s3rj/integration-log-retry) | Outbound callouts that log first, retry with backoff, recover stranded work, and give admins a Retry button and a Flow action instead of a re-run script | 52 tests; live calls through the Flow action and the Retry path |
| [hmac-webhook-receiver](https://github.com/s3rj/hmac-webhook-receiver) | Inbound webhooks verified with HMAC and a replay window, deduplicated on the sender's event id, routed to handlers configured in metadata, with zero-downtime secret rotation and a Reprocess button | 42 tests; live rotation check |
| [flow-hardcoded-id-scanner](https://github.com/s3rj/flow-hardcoded-id-scanner) | Node CLI and GitHub Action that finds record Ids hard-coded in Flow and other metadata, with checksum-verified confidence, as a CI gate and a refactor list | 29 tests on Node 22, 24, and 26; no dependencies |

## How I work

- **Bulk-safe by default.** Partial-success DML, callouts before DML, Finalizers for the failures a try/catch cannot catch, dedup keys so a trigger that fires twice sends once.
- **Access modes said out loud.** Since API 67.0 Apex runs in user mode unless told otherwise. Framework records are written in named system mode, business data in user mode, and the tests run both ways to prove it.
- **Configuration where admins can reach it.** Rules, routing, and retry policy live in custom metadata, deploy with the code, and show up in version control.
- **Tests that drive the real entry points**: the REST shell, the batch, the queueable, the Flow action. CI runs PMD on every push.
- **The README leads with the org's problem**, then the design, then the limits. If a feature cannot be explained in terms of what an admin or a compliance team gets, it probably should not be built.

## Background

- **TheBest Claims Solutions**, Phoenix, 2021 to present: Salesforce developer with solution-architect and technical-lead responsibilities. Integrations with Avalara, Coupa (cXML), DISA, GryphonHR, Digital Chalk, NIPR, and AWS Lambda; Experience Cloud portals rebuilt in LWC; release readiness and the Gearset CI/CD pipeline; security reviews; the Agentforce pilot through production.
- Earlier Salesforce developer roles at VincentBenjamin (Meritage Homes), Progress Residential, and Infosys (Aetna), after Revature's Salesforce program.
- **Certifications:** Platform Developer II, Platform Developer I, Platform App Builder, Administrator.
- **Education:** B.S.A. Mathematics, The University of Texas at Austin; UT Austin Full-Stack Web Development Certificate.

## Elsewhere

[s3rj.com](https://s3rj.com) · [Trailblazer profile](https://trailblazer.me/id/sambros)

The older repositories here are from the 2018 UT Austin full-stack program and 2019 Salesforce training (JavaScript, Node, MERN, early SFDX); they stay as history. The pinned repositories are the current work.
