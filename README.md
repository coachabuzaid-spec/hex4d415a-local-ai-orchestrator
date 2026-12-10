# HEX4D415A | Local AI Orchestrator

**Private portable evaluation preview — v0.2.3-preview**

Offline, durable orchestration for structured local content QA tasks.

| Product information | Status |
| --- | --- |
| Availability | Request a scoped commercial quotation by email |
| Planned pricing | USD 199 / workstation / specified major version |
| Commercial integration | Private |
| Runtime | Python 3.12; SQLite; no third-party runtime packages |
| Evidence | 23 local tests; isolated portable package smoke test |

## Verified preview capabilities

- Explicit task-kind allowlist, durable queue and bounded retries.
- Transactional claims, fixed leases and stale completion rejection.
- Batch processing and local CLI.
- Storyboard metadata validation, transcript difference screening, media delivery planning and digest manifest comparison.
- Actual bounded local file integrity audit: detects a modified or missing file against an expected SHA-256 manifest.

## Portable evaluation

A private Python zipapp was built and run in a separate directory using isolated interpreter mode. It requires Python 3.12 but no pip packages or administrator access. The release asset was downloaded again and its SHA-256 matched the original.

[Qualification results](qualification.json) | [Original synthetic demo results](demo-results.json)

The actual file audit used synthetic bytes, not customer or production data. The original demo completed four valid jobs and rejected one deliberately invalid job. No model or external platform was called. A matching digest is not proof of authenticity or permission. Human review remains required.

## Open-source foundations

- [Lease Queue](https://github.com/coachabuzaid-spec/hex4d415a-lease-queue)
- [Storyboard Guard](https://github.com/coachabuzaid-spec/hex4d415a-storyboard-guard)
- [Arabic Transcript QA](https://github.com/coachabuzaid-spec/hex4d415a-arabic-transcript-qa)
- [Media Delivery Guard](https://github.com/coachabuzaid-spec/hex4d415a-media-delivery-guard)

## Before commercial availability

External AI/model integrations, production and cross-platform qualification, independent security review, final commercial terms, support scope and verified payment/delivery remain pending. This is not a GPU scheduler, distributed platform or model engine. No models, credentials, private media or proprietary implementation are published in this showcase.

Indicative price: USD 199 for a scoped workstation license, subject to written quotation. No checkout. Public issues are for non-confidential product questions only.
## v0.2.1 internal use
Real release artifact names exposed an overly restrictive filename validator. Corrected and regression-tested. Two actual downloaded release packages matched their GitHub SHA-256 digests in a local audit. No customer data or production changes. See qualification.json.

## v0.2.2 qualification
A worker-kind scope defect found during isolated stress testing was corrected upstream and propagated to the private portable preview. 23 local tests, isolated demo and downloaded package integrity verification passed. The application-level check is not database authentication. No commercial release.

## Reproducible package qualification
Repeated portable builds from identical source bytes and the same toolchain now produce identical SHA-256 hashes. Fixed archive metadata and sorted allowlisted files; existing output cannot be overwritten. 23 unit tests and isolated Python 3.12/3.15 smoke tests passed. Downloaded release package verified and used to audit three existing internal artifacts. No cross-toolchain reproducibility or commercial approval claimed.

## Licensing inquiries - email first

[Request a licensing quotation or evaluation](mailto:hex4d415a@gmail.com?subject=Licensing%20inquiry%20-%20Local%20AI%20Orchestrator&body=Hello%20HEX4D415A%2C%0D%0A%0D%0AI%20am%20interested%20in%20Local%20AI%20Orchestrator.%0D%0AOrganization%3A%0D%0ACountry%3A%0D%0AOperating%20system%3A%0D%0AIntended%20use%3A%0D%0A%0D%0APlease%20confirm%20evaluation%20availability%20and%20licensing%20terms.) - **hex4d415a@gmail.com**.

Email is the official inquiry and quotation channel. Availability, scope, price and license are confirmed individually. After a product is approved for sale and the terms accepted, private bank-transfer instructions may be provided by email, subject to account eligibility. No checkout, card payment, public banking details or advance payment for unavailable previews. Approved delivery is arranged privately after actual settlement is confirmed. Current evaluation status and limitations above remain unchanged.

## Scoped commercial quotation
Email requests are open for the tested local Windows artifact-integrity and metadata QA workflow. The portable package and product-specific terms have been staged and tested in a separate receiver folder. The exact license, supported scope and delivery are agreed individually by email; no GPU scheduler, hosted service, external execution or independent security certification is included. Existing preview artifacts retain their original terms until a named commercial grant is agreed. Bank transfer and settlement are handled privately by the owner. No public source delivery or payment portal.
