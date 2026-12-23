# Well-Architected Frameworks by Provider

Every major cloud publishes an equivalent of Azure's Well-Architected Framework (WAF). The pillar concepts map closely across vendors, but names and exact groupings differ — verify the current pillar list on the official page, since vendors periodically add/rename pillars (e.g. Sustainability was added later by several vendors).

## Azure Well-Architected Framework

Official: https://learn.microsoft.com/en-us/azure/well-architected/

Pillars: Reliability, Security, Cost Optimization, Operational Excellence, Performance Efficiency.

## AWS Well-Architected Framework

Official: https://aws.amazon.com/architecture/well-architected/

Pillars (6): Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability.

## Google Cloud Architecture Framework

Official: https://cloud.google.com/architecture/framework

Pillars: System Design, Operational Excellence, Security/Privacy/Compliance, Reliability, Cost Optimization, Performance Optimization (Google has also layered in an AI/ML-specific lens in recent revisions — check the current page).

## OCI Well-Architected Framework

Official: https://docs.oracle.com/en/solutions/oci-best-practices/ (Oracle Architecture Center: https://docs.oracle.com/en/cloud-infrastructure-architecture-center.html)

Pillars commonly covered: Reliability & Resilience, Performance, Security, Cost Optimization, Sustainability, Operational Efficiency — confirm current naming/grouping on the official Architecture Center page, Oracle has revised this framework over time.

## IBM Cloud Framework for Financial Services / Well-Architected

Official: https://www.ibm.com/cloud/architecture/architecture/practices/

## Pillar Mapping (approximate)

| Concept | Azure | AWS | GCP | OCI |
|---|---|---|---|---|
| Reliability/resilience | Reliability | Reliability | Reliability | Reliability & Resilience |
| Security | Security | Security | Security, Privacy & Compliance | Security |
| Cost | Cost Optimization | Cost Optimization | Cost Optimization | Cost Optimization |
| Operations | Operational Excellence | Operational Excellence | Operational Excellence | Operational Efficiency |
| Performance | Performance Efficiency | Performance Efficiency | Performance Optimization | Performance |
| Sustainability | (not a standalone pillar) | Sustainability | (folded into other pillars, varies) | Sustainability |

## How to Use This Mapping

1. Design using the vendor-agnostic principles/patterns from `cloud-solution-architect` (which uses Azure's 5-pillar framing).
2. When presenting to a user targeting AWS/GCP/OCI, relabel the pillar being addressed using this table so the language matches what that provider's own docs and internal reviewers expect.
3. If the target provider's current framework differs from what's listed here (frameworks get revised), verify via `web_search`/`web_extract` on the official link above before citing pillar names as authoritative.
