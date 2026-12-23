---
name: any-cloud-solution-architect
description: Use when designing non-Azure cloud arch via live docs.
---

# Any Cloud Solution Architect

## Overview

Extends `cloud-solution-architect` (Azure-centric Well-Architected Framework, 10 design principles, 6 architecture styles, 44 cloud design patterns, antipatterns) to **any cloud provider** (AWS, GCP, OCI, IBM Cloud, Alibaba Cloud, etc.) by:

1. Reusing the vendor-agnostic architectural reasoning already captured in `cloud-solution-architect` — design principles, architecture styles, patterns, and WAF pillars are universal cloud-architecture concepts; only the service names and APIs differ per vendor.
2. Translating Azure service names into the target provider's real services via `references/service-equivalence.md`.
3. Verifying anything specific (exact service/API names, quotas, current product names, Terraform resource types) against **official, current documentation** before stating it — never guessing from training data, since cloud providers rename, retire, and reshape services constantly.

## When to Use

- User asks to design or review architecture on AWS, GCP, OCI, or any non-Azure provider.
- User asks "how would I do X on Oracle Cloud / AWS / GCP" where X was designed using Azure terms (e.g. from `cloud-solution-architect`).
- User wants a Terraform module for a non-Azure provider following WAF-style best practices.

## Workflow

1. **Identify the target cloud provider.** If unclear, ask.
2. **Load `cloud-solution-architect`** for the universal architecture reasoning: design principles, architecture styles, the 44 design patterns, performance antipatterns, and the architecture review workflow. These transfer directly — every major cloud has an equivalent Well-Architected Framework (see `references/well-architected-frameworks.md`).
3. **Translate service names** using `references/service-equivalence.md` (compute, storage, databases, messaging, networking, containers, AI, identity across Azure/AWS/GCP/OCI).
4. **Verify against official docs before committing to specifics.** Before stating an exact service name, API, quota, pricing model, or Terraform resource type for the target cloud:
   - `web_search` for the official docs page (e.g. `site:docs.oracle.com/iaas`, `site:docs.aws.amazon.com`, `site:cloud.google.com/docs`)
   - `web_extract` the page and confirm the current name/behavior
   - Cite the source in the answer
5. **For Terraform**, cross-check the exact resource name and arguments against the provider's Terraform Registry (`registry.terraform.io/providers/<org>/<provider>`). Don't reuse an AWS/Azure resource shape for another provider — each provider's schema is different. Apply `terraform-style-guide` / `terraform-test` conventions on top, adapted to that provider's real resource types.
6. **Map WAF pillars** to the target provider's naming using the table in `references/well-architected-frameworks.md` — conceptually the same 5-6 pillars, named differently per vendor.
7. **Present the design entirely in the target provider's terminology.** Never leave Azure service names in an OCI/AWS/GCP answer.

## Example

User: "Projete uma arquitetura de 3 camadas resiliente na OCI equivalente ao que fizemos pra Azure."

1. Load `cloud-solution-architect` → N-tier style, "make all things redundant" principle, Circuit Breaker / Retry / Health Endpoint Monitoring patterns, Reliability pillar.
2. Translate via the equivalence table: App Service → OCI Container Instances / OKE; Azure SQL → OCI Base Database Service or Autonomous Database; Azure Load Balancer → OCI Load Balancer; VNet → OCI VCN; Availability Zones → OCI Availability Domains + Fault Domains (note: OCI's Fault Domain layer has no Azure equivalent — call it out, don't force a false 1:1).
3. Confirm current service names/limits on docs.oracle.com/iaas before finalizing.
4. If generating Terraform, check `registry.terraform.io/providers/oracle/oci` for exact resource names (`oci_core_vcn`, `oci_load_balancer_load_balancer`, etc.) — never invent resource names.
5. Present the design in OCI terms, using OCI's own Well-Architected Framework pillar names.

## Key Discipline

- **Never fabricate provider-specific facts from memory.** Verify service names, quotas, and Terraform resource schemas against official docs whenever the user could act on the answer.
- **Flag what doesn't map 1:1.** Not every Azure concept has a clean equivalent (OCI Fault Domains, GCP's regional vs zonal resources, AWS Availability Zones vs Local Zones vs Wavelength). Call these gaps out explicitly instead of forcing a false equivalence.
- **Pair with `terraform-style-guide` / `terraform-test`** when the deliverable includes Terraform code, adapted to the target provider's real resource types — do not copy Azure/AWS HCL shapes onto another provider.

## References

- `references/service-equivalence.md` — Azure ↔ AWS ↔ GCP ↔ OCI service mapping by category
- `references/well-architected-frameworks.md` — WAF pillar names and official framework docs per provider

---

*Built on top of `cloud-solution-architect` (Azure Architecture Center content). Provider-specific sections must be verified against live official docs — cloud services rename and change faster than any static reference can track.*
