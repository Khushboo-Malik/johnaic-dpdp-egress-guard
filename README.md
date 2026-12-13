# Sovereign Inference Concurrency & DPDP Egress Guard

> **Live Demo:** https://khushboo-malik.github.io/johnaic-dpdp-egress-guard/

> **Unofficial concept by Khushboo Malik for JohnAIC.** Built with synthetic sample data only (no real PII or live credentials).

> I was checking out JohnAIC's Titan on prem inference stack and realized compliance teams need live visibility into PII redaction and local GPU queue limits as traffic scales. So I built a quick prototype adding a DPDP egress filter and concurrency guard inside the Titan console on sample data. Would love your thoughts!

## What It Demonstrates
- **Direct enhancement inside the Titan local inference console:** Monitors concurrent local GPU KV-cache utilization and inspects prompt/response payloads for DPDP & RBI compliance before leaving the air-gapped node.
- **Interactive egress simulation:** Trigger a synthetic PII/external webhook payload (`Aadhaar`, `PAN`, or outbound URL) to see the guard redact sensitive identifiers and block non-local egress in real time.
- **Before / With Enhancement toggle:** Compare unguarded inference queues against policy-enforced sovereign routing on two sample workloads (`Bank KYC Extraction` and `Clinical Triage Summary`).

## Run Locally
Open `index.html` directly in any browser (zero build steps or external dependencies).
