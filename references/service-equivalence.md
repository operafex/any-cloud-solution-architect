# Cloud Service Equivalence Reference

Approximate mappings between Azure, AWS, GCP, and OCI. These are **starting points for translation, not guaranteed 1:1 equivalents** — always verify exact capabilities, quotas, and current names against official docs before committing to specifics. Service names change; this table can go stale.

## Compute

| Category | Azure | AWS | GCP | OCI |
|---|---|---|---|---|
| VMs | Virtual Machines | EC2 | Compute Engine | OCI Compute (VM & Bare Metal) |
| PaaS web/app hosting | App Service | Elastic Beanstalk (closest) | App Engine | No direct PaaS equiv — use Container Instances/OKE |
| Serverless functions | Azure Functions | Lambda | Cloud Functions / Cloud Run functions | OCI Functions (Fn Project-based) |
| Managed Kubernetes | AKS | EKS | GKE | OKE |
| Serverless containers | Container Apps | App Runner / Fargate (ECS) | Cloud Run | OCI Container Instances |
| Simple container run | Container Instances | Fargate (ECS) | Cloud Run | OCI Container Instances |
| Batch/HPC | Azure Batch, CycleCloud, HPC VMs | AWS Batch, ParallelCluster | Batch, Cluster Toolkit | OCI Compute + Cluster Networking, HPC shapes |

## Storage

| Category | Azure | AWS | GCP | OCI |
|---|---|---|---|---|
| Object storage | Blob Storage | S3 | Cloud Storage | Object Storage |
| File shares (SMB/NFS) | Azure Files | EFS / FSx | Filestore | File Storage |
| Block storage | Managed Disks | EBS | Persistent Disk | Block Volume |
| Queue storage | Queue Storage | SQS | Cloud Tasks / Pub/Sub | Queue |
| Data lake | Data Lake Storage Gen2 | S3 + Lake Formation | Cloud Storage + BigLake | Object Storage + Data Lake |

## Database

| Category | Azure | AWS | GCP | OCI |
|---|---|---|---|---|
| Managed relational (SQL Server) | Azure SQL Database | RDS for SQL Server | Cloud SQL for SQL Server | Base Database Service |
| Managed PostgreSQL | Azure Database for PostgreSQL | RDS / Aurora PostgreSQL | Cloud SQL / AlloyDB for PostgreSQL | OCI Database with PostgreSQL |
| Managed MySQL | Azure Database for MySQL | RDS / Aurora MySQL | Cloud SQL for MySQL | MySQL HeatWave on OCI |
| Oracle Database (native strength) | — (via VM) | RDS for Oracle | — (via Compute) | **Autonomous Database**, Base Database Service — OCI's home turf |
| Document/NoSQL, global distribution | Cosmos DB | DynamoDB | Firestore / Bigtable | NoSQL Database Service, Autonomous JSON Database |
| Data warehouse | Synapse Analytics | Redshift | BigQuery | Autonomous Data Warehouse |

## Messaging

| Category | Azure | AWS | GCP | OCI |
|---|---|---|---|---|
| Enterprise queue/topic messaging | Service Bus | SQS + SNS | Pub/Sub | OCI Queue + Notifications |
| High-throughput event streaming | Event Hubs | Kinesis Data Streams | Pub/Sub | OCI Streaming (Kafka-compatible) |
| Event routing (reactive) | Event Grid | EventBridge | Eventarc | OCI Events |

## Networking

| Category | Azure | AWS | GCP | OCI |
|---|---|---|---|---|
| Virtual network | VNet | VPC | VPC | VCN (Virtual Cloud Network) |
| Global HTTP LB + CDN + WAF | Front Door | CloudFront + Global Accelerator + WAF | Cloud CDN + external HTTP(S) LB + Cloud Armor | Web Application Firewall + Load Balancer |
| Regional HTTP(S) LB | Application Gateway | Application Load Balancer (ALB) | Regional HTTP(S) Load Balancing | OCI Load Balancer |
| Layer 4 LB | Azure Load Balancer | Network Load Balancer (NLB) | Network Load Balancing | OCI Network Load Balancer |
| DNS-based traffic routing | Traffic Manager | Route 53 | Cloud DNS | OCI DNS Traffic Management Steering |
| Private connectivity to services | Private Link | PrivateLink | Private Service Connect | OCI Private Endpoint |

## AI / ML

| Category | Azure | AWS | GCP | OCI |
|---|---|---|---|---|
| LLM / generative AI | Azure OpenAI | Amazon Bedrock | Vertex AI (Gemini) | OCI Generative AI |
| Pre-built AI (vision/speech/language) | Azure AI Services | Rekognition, Comprehend, Transcribe, etc. | Vertex AI pre-built APIs | OCI AI Services (Vision, Language, Speech) |
| Custom ML training/MLOps | Azure Machine Learning | SageMaker | Vertex AI Platform | OCI Data Science |

## Identity & Security

| Category | Azure | AWS | GCP | OCI |
|---|---|---|---|---|
| Identity provider | Microsoft Entra ID | IAM + IAM Identity Center | Cloud Identity / Identity Platform | OCI IAM (Identity Domains) |
| Credential-free workload identity | Managed Identity | IAM Roles (instance profile) | Service Accounts | Instance Principals / Resource Principals |
| Secrets & key management | Key Vault | KMS + Secrets Manager | Cloud KMS + Secret Manager | OCI Vault |

## Availability Concepts

| Concept | Azure | AWS | GCP | OCI |
|---|---|---|---|---|
| Region | Region | Region | Region | Region |
| Zone-level redundancy | Availability Zones | Availability Zones (AZs) | Zones | Availability Domains |
| Extra fault-isolation layer within a zone | — (no direct equivalent) | — | — | **Fault Domains** (OCI-specific, no clean Azure/AWS/GCP equivalent) |

---

## Usage Notes

- This table is for **initial translation only**. Before finalizing a design or writing Terraform, verify current service names, regional availability, and quotas via official docs:
  - Azure: learn.microsoft.com/azure
  - AWS: docs.aws.amazon.com
  - GCP: cloud.google.com/docs
  - OCI: docs.oracle.com/iaas
- Some mappings are inexact by design (e.g. no clean Azure/AWS/GCP equivalent to OCI Fault Domains; no clean OCI/AWS/GCP PaaS equivalent to Azure App Service). Say so explicitly rather than forcing a 1:1 match.
- For Terraform, the resource schema differs per provider even when the underlying concept matches — always check `registry.terraform.io/providers/<org>/<provider>` for exact resource/argument names.
