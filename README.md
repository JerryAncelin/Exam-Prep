# AWS Certification Practice Terminal

A local, offline-capable practice exam app covering four AWS certifications. Originally built for SAP-C02 study; expanded into a multi-mode practice terminal with sudden-death runs and concept-cluster deep-dives. Extensible via JSON.

## What's in this build

### Three practice modes

**Standard exam modes** (per-exam):
- **Timed Exam**: full-length simulation with weighted domain sampling, no feedback until end
- **Drill Mode**: immediate feedback after each question with explanation, decision pattern, and references
- **Review Incorrect**: filtered to questions you got wrong in past sessions

**Gauntlet Mode** (sudden-death):
- Pick an exam, pick a tier: **Sprint** (25Q · 3♥), **Marathon** (50Q · 4♥), **Ironman** (90Q · 5♥)
- Wrong answer = lose a heart. Zero hearts ends the run with a game-over screen.
- Per-exam, per-tier personal best tracking (longest streak)
- Pixel-flame banner aesthetic; Zelda-style heart shatter animation; low-HP audio bip
- Review every question after the run with full explanations

**Service Expert Mode** (drill, no lives):
- 20 concept clusters covering AWS service categories (not single services — clusters of related services that solve a common problem together)
- 20 expert-tier questions per cluster = 400 questions total when all clusters are populated
- Mix of standard 4-choice and SAP-style **select-2-of-5** multi-select questions
- Drill format: no hearts, no streaks, just %-correct at end with full review
- Click any question post-drill to see explanation + AWS doc reference
- Per-cluster last-score tracking

### Question banks

**Gauntlet exam banks** (90 questions each, expert-tier scenario questions):
- **CLF-C02** — Cloud Practitioner
- **AIF-C01** — AI Practitioner
- **MLA-C01** — Machine Learning Engineer Associate
- **SAP-C02** — Solutions Architect Professional

Each gauntlet question includes:
- Original scenario-based question
- Four answer choices with plausible distractors (real AWS services with invented-but-plausible feature claims)
- Explanation of the correct answer AND why the distractors are wrong
- A "decision pattern" — the generalizable insight behind the question
- Reference links (AWS doc + whitepaper/blog/prescriptive guidance) for learning more
- Domain-weighted to roughly match official exam blueprints

**Service Expert cluster banks** (20 questions each, expert-tier deep-dives):

| # | Cluster | Services covered |
|---|---------|------------------|
| 01 | Organizational Complexity | Organizations, Control Tower, SCPs/RCPs, CloudTrail Org, Service Catalog, RAM |
| 02 | Centralized Security Posture | Security Hub, GuardDuty, Macie, Detective, Inspector, Config aggregator |
| 03 | Identity & Access at Scale | IAM Identity Center, IAM, permission boundaries, Cognito, Directory Service |
| 04 | Hybrid Networking | Transit Gateway, Cloud WAN, Direct Connect, VPN, Resolver |
| 05 | Service-to-Service Connectivity | VPC Lattice, PrivateLink, App Mesh, App Runner, internal ALB |
| 06 | Edge Security | CloudFront, WAF, Shield, Firewall Manager, Network Firewall |
| 07 | Encryption & Key Management | KMS, CloudHSM, ACM, Secrets Manager, Parameter Store |
| 08 | Data Lake & Analytics | S3, Glue, Lake Formation, Athena, EMR, DataZone |
| 09 | Data Warehousing & Streaming | Redshift, Kinesis, MSK, OpenSearch |
| 10 | Relational Databases | RDS, Aurora, Babelfish, RDS Proxy, DMS+SCT |
| 11 | NoSQL & Caching | DynamoDB, ElastiCache, MemoryDB, DAX |
| 12 | Compute Modernization | EC2, ECS/Fargate, EKS, Lambda, App Runner, Batch |
| 13 | Serverless Orchestration | Step Functions, EventBridge, SQS/SNS, Lambda destinations, AppFlow |
| 14 | Resilience & DR | Multi-AZ, Multi-Region, Backup, Resilience Hub, FIS, Route 53 health |
| 15 | Observability | CloudWatch, X-Ray, ADOT/OTel, Application Signals, Container Insights |
| 16 | Migration & Modernization | MGN, DMS+SCT, DataSync, Snow, App2Container, Migration Hub |
| 17 | Cost Governance | Cost Explorer, Budgets, Anomaly Detection, CUR, Compute Optimizer, Savings Plans |
| 18 | ML/AI Foundations | SageMaker Studio, Pipelines, Feature Store, JumpStart, Model Registry |
| 19 | GenAI in Production | Bedrock Knowledge Bases, Agents, Guardrails, Provisioned Throughput, RAG |
| 20 | Compliance & Governance | Audit Manager, Config conformance, Artifact, Macie, Model Cards |

Service Expert clusters populate incrementally — clusters without banks show "Coming soon".

### Other features

- Confidence calibration (1–4 per question on standard modes) with overconfident-wrong / underconfident-right flagging
- Keyboard shortcuts, navigator grid, flag for review, export results as JSON
- All data stays in your browser (localStorage for session history, gauntlet PBs, cluster scores) — no telemetry

## Running it

**Important:** You cannot just double-click `index.html` to open it. Modern browsers block JavaScript's `fetch()` from loading local files (CORS / `file://` restrictions), and the app loads questions from external JSON files.

You need a local HTTP server. Pick one:

### Python 3 (probably already installed)
```bash
cd exam-prep
python3 -m http.server 8000
```
Then open `http://localhost:8000` in your browser.

### Node
```bash
cd exam-prep
npx http-server -p 8000
```

### Any other static file server
Any tool that serves files from a directory over HTTP. Even `caddy file-server` works.

If you see "⚠ ...json could not load — serve via local HTTP server" on the exam-select screen, you opened it directly instead of through a server.

## Files

```
exam-prep/
├── index.html                  The app (single file)
├── gauntlet-bg.svg             Pixel-flame banner background
│
├── clf-c02-gauntlet.json       Cloud Practitioner gauntlet bank (90 Q)
├── aif-c01-gauntlet.json       AI Practitioner gauntlet bank (90 Q)
├── mla-c01-gauntlet.json       ML Engineer Associate gauntlet bank (90 Q)
├── sap-c02-gauntlet.json       Solutions Architect Professional gauntlet bank (90 Q)
│
├── se-org-complexity.json      Service Expert: Organizational Complexity (20 Q)
├── se-security-posture.json    Service Expert: Centralized Security Posture (20 Q)
├── se-identity-access.json     Service Expert: Identity & Access at Scale (20 Q)
├── se-hybrid-network.json      Service Expert: Hybrid Networking (20 Q)
├── se-*.json                   (additional clusters land here as they're built)
│
└── README.md                   This file
```

## Extending the question banks

### Gauntlet / standard exam schema

```json
{
  "id": "sapg041",
  "domain": "D1",
  "scenario": "Context paragraph(s) describing the scenario. \\n separates paragraphs.",
  "question": "The actual question being asked.",
  "choices": [
    "Option A text",
    "Option B text",
    "Option C text",
    "Option D text"
  ],
  "correct": 2,
  "explanation": "Why the correct answer is correct, and why each distractor is wrong.",
  "pattern": "The generalizable decision pattern — the lesson that transfers.",
  "note": "Optional — for service-deprecation warnings or other caveats.",
  "references": [
    { "type": "doc", "title": "Service docs", "url": "https://docs.aws.amazon.com/..." },
    { "type": "whitepaper", "title": "Whitepaper", "url": "https://docs.aws.amazon.com/whitepapers/..." }
  ]
}
```

Field rules:
- `id`: unique string
- `domain`: `"D1"` through `"D5"` (varies by exam) — determines weighting
- `correct`: zero-indexed into `choices` (so 2 = option C)
- `references[].type`: one of `doc`, `whitepaper`, `blog`, `video`
- `note` is optional; everything else required

### Service Expert cluster schema

Service Expert banks live in their own JSON files (one per cluster) with this schema:

```json
{
  "meta": {
    "cluster": "Organizational Complexity",
    "id": "org-complexity",
    "difficulty": "expert",
    "description": "AWS Organizations, Control Tower, SCPs, RCPs, ..."
  },
  "questions": [
    {
      "id": "orgc001",
      "scenario": "...",
      "question": "...",
      "choices": ["A", "B", "C", "D"],
      "correct": 2,
      "explanation": "...",
      "pattern": "...",
      "references": [
        { "type": "doc", "title": "...", "url": "https://docs.aws.amazon.com/..." }
      ]
    },
    {
      "id": "orgc002",
      "scenario": "...",
      "question": "Select TWO that apply.",
      "choices": ["A", "B", "C", "D", "E"],
      "correctMulti": [1, 3],
      "explanation": "...",
      "pattern": "...",
      "references": [
        { "type": "doc", "title": "...", "url": "https://docs.aws.amazon.com/..." }
      ]
    }
  ]
}
```

Service Expert specifics:
- **Single-choice questions**: use `correct: <index>` (4 choices)
- **Multi-select questions**: use `correctMulti: [<idx>, <idx>]` (5 choices, all-or-nothing scoring)
- The drill engine auto-detects multi-select via the `correctMulti` array
- 1 reference URL per question, linked to the correct answer's concept
- Adding a new cluster: place `se-<cluster-id>.json` matching the registered ID in `index.html`'s `SE_CLUSTERS` array

## Caveat on reference links

The reference URLs use stable root patterns (`docs.aws.amazon.com`, `aws.amazon.com/whitepapers`, AWS blog roots) that rarely break. However:

- AWS occasionally restructures deep links to specific documentation sections
- Some blog posts move to `/archive/` URLs over time
- Whitepaper redirect URLs sometimes change

If a link 404s, search the link title. Canonical service root pages (e.g., `docs.aws.amazon.com/sagemaker/`) are the most durable.

## Caveats on the questions themselves

- **Not endorsed by AWS.** Original questions. Any resemblance to actual exam content is coincidence.
- **Some questions cite services that are being deprecated or changed.** Where known, `note` fields call this out (e.g., AWS App Mesh deprecation). The AWS service portfolio shifts frequently.
- **Quality bar (gauntlet banks):** all 4 banks have been quality-fixed for letter distribution (no single letter dominating) and length parity (correct answer not noticeably longer than distractors — ratio ~1.2x-2x across all banks).
- **Service Expert banks** are designed expert-tier from question 1 — no warm-up curve. Distractors are real AWS services with plausible-but-wrong feature claims. If you're not getting at least 80% on a cluster, you're probably not yet expert-level on that concept area.
- **Questions target the decision patterns most worth drilling** — multi-account governance, hybrid networking, DR tier selection, migration strategy, ML deployment options, GenAI productionization. For deeper preparation, combine with official AWS practice (Skill Builder) and an established provider (Tutorials Dojo, Stephane Maarek practice exams, etc.).

## Confidence calibration — how to read the results

During questions in standard modes, click 1 (guessing) through 4 (confident) before moving on. On the results screen, the "Confidence calibration" section flags two patterns:

- **Overconfident and wrong** (high confidence 3–4, wrong answer): your mental model of this topic is actively misleading you. Highest-leverage to review.
- **Underconfident but right** (low confidence 1–2, right answer): you probably know this but don't trust your gut. Not a study priority — just build confidence.

Review the overconfident-wrong set carefully. These are the questions where studying yields the biggest score gains.

## Gauntlet mode strategy

The gauntlet is sudden-death — wrong answer costs a heart, zero hearts ends the run. Strategy notes:

- **Sprint (25Q · 3♥)** is achievable for most prepared candidates; the goal is consistency.
- **Marathon (50Q · 4♥)** demands sustained focus and good time management.
- **Ironman (90Q · 5♥)** is a stamina test — full-exam-length without any safety net beyond the 5 hearts.
- The lower-hp audio bip-bip starts when you reach 1 heart. It is intentionally annoying.
- Personal bests track longest correct-streak per (exam, mode) — even if you fail, beating your previous streak is progress.

## Service Expert mode strategy

Service Expert is for **building genuine expertise**, not exam practice. Each cluster's 20 questions deliberately cover the edge cases and decision patterns where AWS architects fail:

- **Use the review screen.** After every drill, click each wrong answer and read the explanation + AWS doc reference. The questions are calibrated so a 70% first-pass means you have a working understanding; 90%+ means you actually know the cluster.
- **Multi-select (select 2 of 5) questions** are scored all-or-nothing — pick both correct OR get it wrong. Watch for traps where one of your 2 is right and one is wrong.
- **Don't grind clusters in order.** If a cluster's services are unfamiliar, read the AWS docs first, then come back. The point is to know the material, not to memorize this question bank.

## License

MIT. Do what you want with it.
