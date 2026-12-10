# HEX4D415A | Local AI Orchestrator

**Private evaluation preview — v0.1.0-preview**

Offline, durable orchestration for structured local content QA tasks.

| Product information | Status |
| --- | --- |
| Availability | Not available for purchase |
| Planned pricing | USD 199 / workstation / specified major version |
| Commercial integration | Private |
| Runtime | Python 3.12; SQLite; no third-party runtime packages |
| Evidence | Local synthetic demonstration and 9 integration tests |

## Verified preview capabilities

- Explicit task-kind allowlist, durable queue and bounded retries.
- Transactional claims, fixed leases and stale completion rejection.
- Batch processing and local CLI.
- Storyboard metadata validation, transcript difference screening, media delivery planning, and digest manifest comparison.

## Demonstration

The actual synthetic demonstration is recorded in [demo-results.json](demo-results.json). Four valid jobs finished; one deliberately invalid job failed after two attempts. The transcript fixture contained a number change; the manifest fixture contained a digest mismatch. Neither constitutes human approval. The demonstration performed no external actions.

## Open-source foundations

The following components are independently available under Apache-2.0:

- [Lease Queue](https://github.com/coachabuzaid-spec/hex4d415a-lease-queue)
- [Storyboard Guard](https://github.com/coachabuzaid-spec/hex4d415a-storyboard-guard)
- [Arabic Transcript QA](https://github.com/coachabuzaid-spec/hex4d415a-arabic-transcript-qa)
- [Media Delivery Guard](https://github.com/coachabuzaid-spec/hex4d415a-media-delivery-guard)

## Before commercial availability

Production qualification, actual model/engine integrations, installer and deployment validation, independent security review, final commercial terms, support scope and verified payment/delivery channel remain pending. The preview is not a GPU scheduler, arbitrary command runner, distributed platform or model engine. No models, credentials, client data or proprietary implementation are published in this showcase.

The price is planned, not a current checkout offer. No purchase or payment is accepted here. Public issues, if enabled, are for non-confidential questions about this showcase only.