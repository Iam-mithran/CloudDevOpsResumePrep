# ☁️ Cloud & DevOps Resume Cheat Sheet

> **Your one-stop reference for crafting powerful, ATS-friendly resume bullet points across AWS, Azure, GCP, and 10 essential DevOps tools.**

Built for the **Indian job market** — every point is written to sound like a practitioner, not a textbook. Copy, customize with your own numbers/metrics, and plug directly into your resume.

---

## 📖 Table of Contents

- [How to Use This Guide](#-how-to-use-this-guide)
- [AWS Resume Points](#-aws-amazon-web-services)
  - [Working Professional (Service-Wise)](#aws--working-professional-service-wise)
  - [Fresher](#aws--fresher-7-points)
- [Azure Resume Points](#-microsoft-azure)
  - [Working Professional (Service-Wise)](#azure--working-professional-service-wise)
  - [Fresher](#azure--fresher-7-points)
- [GCP Resume Points](#-google-cloud-platform-gcp)
  - [Working Professional (Service-Wise)](#gcp--working-professional-service-wise)
  - [Fresher](#gcp--fresher-7-points)
- [DevOps Resume Points](#-devops-tools--practices)
  - [Working Professional](#devops--working-professional-7-points)
  - [Fresher](#devops--fresher-7-points)
- [DevOps Tools Deep Dive (10 Points Each)](#-devops-tools-deep-dive)
  - [Git](#-git-10-points)
  - [Jenkins](#-jenkins-10-points)
  - [Terraform](#-terraform-10-points)
  - [Prometheus](#-prometheus-10-points)
  - [Grafana](#-grafana-10-points)
  - [Splunk](#-splunk-10-points)
  - [Docker](#-docker-10-points)
  - [Kubernetes](#-kubernetes-10-points)
  - [ArgoCD](#-argocd-10-points)
  - [Helm](#-helm-10-points)
- [Pro Tips for Resume Writing](#-pro-tips-for-resume-writing)
- [Contributing](#-contributing)

---

## 📌 How to Use This Guide

1. **Pick your experience level** — Working Professional or Fresher
2. **Select the cloud/tool** relevant to your target role
3. **Copy the bullet points** and customize them with your own metrics (replace the placeholder numbers with real data)
4. **Mix & match** — pick 3-5 most relevant points per service; don't dump everything
5. **Use action verbs** at the start — every point here begins with a strong verb

> **🔑 Golden Rule:** Replace generic numbers with YOUR real metrics. "Reduced deployment time by 40%" is powerful only if it's YOUR 40%.

> **🎯 For Freshers:** Your points are based on academic projects, lab work, and certifications. Frame them confidently — project experience IS real experience.

---

## ☁️ AWS (Amazon Web Services)

### AWS — Working Professional (Service-Wise)

---

#### 🖥️ EC2 (Elastic Compute Cloud)

1. Provisioned and managed 50+ EC2 instances across multiple AZs using launch templates, instance profiles, and placement groups for high-availability production workloads

2. Optimized EC2 costs by right-sizing instances using CloudWatch metrics and Compute Optimizer, migrating from On-Demand to Reserved/Spot Instances saving 40% monthly

3. Configured EC2 user data scripts and golden AMIs using Packer for standardized, pre-hardened machine images deployed across dev, staging, and production environments

4. Managed EC2 instance lifecycle including scheduled start/stop for non-production environments using Lambda + EventBridge, reducing compute spend by 35% on dev/QA workloads

5. Troubleshot EC2 issues including instance health check failures, EBS volume attachment errors, network connectivity problems, and status check failures using Systems Manager

---

#### 🪣 S3 (Simple Storage Service)

1. Managed S3 buckets with lifecycle policies for transitioning objects across storage classes (Standard → IA → Glacier), reducing storage costs by 50% for infrequently accessed data

2. Configured S3 bucket policies, ACLs, and Block Public Access settings to enforce least-privilege access, enabling cross-account access for shared data lake architecture

3. Implemented S3 event notifications integrated with Lambda and SQS for automated file processing pipelines handling 10K+ daily object uploads

4. Enabled S3 versioning, MFA delete, and cross-region replication (CRR) for disaster recovery compliance, ensuring RPO of under 15 minutes for critical business data

5. Hosted static websites on S3 with CloudFront distribution, Origin Access Control (OAC), and custom error pages, serving content with sub-100ms latency globally

---

#### 🔐 IAM (Identity and Access Management)

1. Designed and enforced IAM policies using least-privilege principle with policy conditions, permission boundaries, and SCPs across a multi-account AWS Organization structure

2. Implemented IAM roles for EC2 instance profiles, Lambda execution roles, and cross-account access, eliminating long-lived access keys and reducing credential-related incidents by 90%

3. Configured IAM Identity Center (SSO) with SAML federation for enterprise Active Directory integration, enabling single sign-on across 15+ AWS accounts for 200+ users

4. Automated IAM access reviews using Access Analyzer to identify unused roles, overly permissive policies, and external resource sharing, remediating 100+ findings per quarter

5. Created custom IAM policies with resource-level permissions, tag-based conditions, and MFA enforcement for sensitive operations like S3 deletion and EC2 termination

---

#### 🌐 VPC (Virtual Private Cloud)

1. Designed multi-AZ VPC architectures with public/private subnets, NAT Gateways, Internet Gateways, and route tables supporting 100+ workloads with network isolation

2. Configured VPC peering and Transit Gateway for inter-VPC connectivity across 10+ accounts, enabling centralized shared-services architecture with non-overlapping CIDR management

3. Implemented VPC security using Security Groups for instance-level filtering and NACLs for subnet-level protection, following zero-trust network segmentation principles

4. Set up VPC Flow Logs shipped to CloudWatch/S3 for network traffic analysis, troubleshooting connectivity issues, and detecting anomalous traffic patterns in production

5. Configured VPC endpoints (Gateway and Interface) for private connectivity to S3, DynamoDB, ECR, and other AWS services without routing traffic through the public internet

---

#### 🗄️ RDS (Relational Database Service)

1. Deployed and managed RDS Multi-AZ instances (MySQL, PostgreSQL) with automated failover, achieving 99.95% database availability for production applications

2. Configured RDS automated backups, manual snapshots, and cross-region read replicas for disaster recovery with RPO < 5 minutes and RTO < 30 minutes

3. Optimized RDS performance using Performance Insights, slow query analysis, parameter group tuning, and right-sizing instance classes based on CloudWatch metrics

4. Implemented RDS security with encryption at rest (KMS), encryption in transit (SSL/TLS), IAM database authentication, and subnet groups restricted to private subnets

5. Managed RDS maintenance windows, major/minor version upgrades with blue-green deployments, and automated patching schedules to minimize downtime during updates

---

#### ⚡ Lambda

1. Developed and deployed 30+ Lambda functions for event-driven processing triggered by S3 uploads, API Gateway requests, SQS messages, and DynamoDB Streams

2. Optimized Lambda performance with provisioned concurrency for latency-sensitive APIs, memory tuning for cost-performance balance, and Lambda layers for shared dependencies

3. Configured Lambda destinations, dead-letter queues (DLQ), and retry policies for reliable asynchronous processing with error handling across distributed workflows

4. Integrated Lambda with Step Functions for complex multi-step orchestration including parallel execution, error branching, and wait states for approval-based workflows

5. Monitored Lambda using CloudWatch Logs Insights and X-Ray tracing for identifying cold start bottlenecks, execution errors, and downstream latency issues

---

#### 📊 CloudWatch

1. Configured CloudWatch dashboards with custom widgets for real-time monitoring of application health, infrastructure metrics, and business KPIs across 50+ AWS resources

2. Created CloudWatch Alarms with composite alarm logic for CPU, memory, disk, and custom application metrics, triggering SNS notifications and Auto Scaling actions

3. Built CloudWatch Logs Insights queries for structured log analysis, error pattern detection, and latency percentile calculations across distributed microservices

4. Implemented CloudWatch custom metrics using PutMetricData API and CloudWatch Agent for OS-level metrics (memory, disk) not available by default on EC2 instances

5. Configured CloudWatch Synthetics canaries for endpoint availability monitoring and CloudWatch RUM for real-user performance tracking on customer-facing applications

---

#### 🐳 ECS & Fargate

1. Deployed containerized microservices on ECS Fargate with task definitions, service auto-scaling, and ALB target groups, eliminating EC2 instance management overhead

2. Configured ECS services with rolling deployment, circuit breaker, and blue-green deployment via CodeDeploy for zero-downtime releases across 15+ production services

3. Managed ECS task definitions with container health checks, log driver configuration (awslogs), environment variables, and secrets from Secrets Manager/Parameter Store

4. Implemented ECS service discovery using Cloud Map for internal service-to-service communication without hardcoded endpoints across private namespaces

5. Optimized Fargate costs using Fargate Spot for non-critical workloads and right-sized CPU/memory configurations based on Container Insights utilization data

---

#### 🌍 Route 53

1. Managed Route 53 hosted zones with routing policies (weighted, latency-based, failover, geolocation) for multi-region application deployments and traffic management

2. Configured Route 53 health checks with failover routing for automatic DNS-level disaster recovery, switching traffic to standby regions within 60 seconds of primary failure

3. Implemented Route 53 alias records for integration with CloudFront, ALBs, S3 websites, and API Gateway custom domains without TTL limitations

4. Managed domain registration, DNSSEC signing, and DNS query logging in Route 53 for 20+ domains across production and staging environments

5. Set up Route 53 private hosted zones for internal DNS resolution within VPCs, enabling service discovery using friendly hostnames across private infrastructure

---

#### 🚀 CloudFront

1. Configured CloudFront distributions with custom origins (S3, ALB, EC2), cache behaviors, and TTL policies to serve content with sub-50ms latency across global edge locations

2. Implemented CloudFront Functions and Lambda@Edge for URL rewriting, header manipulation, A/B testing, and authentication at the edge without hitting origin servers

3. Secured CloudFront with Origin Access Control (OAC) for S3, AWS WAF integration for DDoS protection, and geo-restriction for content access control by country

4. Optimized CloudFront cache hit ratio from 65% to 92% by tuning cache key policies, query string forwarding, and compressing objects with Gzip/Brotli encoding

5. Configured CloudFront real-time logs shipped to Kinesis Data Streams and standard access logs to S3 for CDN performance analysis and troubleshooting

---

#### ⚖️ ALB / ELB (Elastic Load Balancing)

1. Configured Application Load Balancers with host-based and path-based routing rules to distribute traffic across 20+ target groups supporting microservices architecture

2. Implemented ALB with WAF integration, HTTPS listeners with ACM certificates, and sticky sessions for stateful applications handling 10K+ concurrent connections

3. Set up ALB target group health checks with custom thresholds, configured connection draining for graceful instance deregistration during rolling deployments

4. Configured Network Load Balancer (NLB) for TCP/UDP workloads requiring ultra-low latency with static IPs and PrivateLink endpoint service exposure

5. Monitored ALB performance using access logs shipped to S3, CloudWatch metrics for 5xx error rates, and target response time analysis for capacity planning

---

#### 📈 Auto Scaling

1. Configured Auto Scaling Groups with target tracking policies (CPU, ALB request count), launch templates, and warm pools for predictable scaling of production workloads

2. Implemented scheduled scaling for known traffic patterns combined with dynamic scaling for unexpected load, optimizing cost-performance balance across environments

3. Configured mixed instance policies with On-Demand base capacity and Spot Instances for burst scaling, achieving 50% cost reduction with capacity-optimized allocation

4. Set up Auto Scaling lifecycle hooks for pre-launch configuration and pre-terminate cleanup including connection draining and service discovery deregistration

5. Tuned Auto Scaling cooldown periods, health check grace periods, and instance warmup times to prevent scaling thrashing and ensure stability during deployments

---

#### 📨 SNS & SQS

1. Designed decoupled event-driven architectures using SNS fan-out pattern to SQS queues, enabling parallel processing across multiple consumer services with independent scaling

2. Configured SQS queues with visibility timeout tuning, dead-letter queues (DLQ) with redrive policies, and long polling for cost-efficient consumption at 100K+ messages/day

3. Implemented SNS topic subscriptions with filter policies for attribute-based message routing to Slack, email, Lambda, and HTTP endpoints

4. Set up SQS FIFO queues with message deduplication and message group IDs for strictly ordered processing in payment and transaction-critical workflows

5. Monitored SQS queue depth and age-of-oldest-message metrics with CloudWatch Alarms to trigger Auto Scaling and alert on processing backlogs

---

#### 📝 CloudFormation

1. Authored CloudFormation templates (YAML) for provisioning complete application stacks including VPC, EC2, RDS, ALB, and IAM with parameterized inputs per environment

2. Implemented CloudFormation nested stacks and cross-stack references for modular infrastructure management with reusable network, compute, and database components

3. Managed CloudFormation stack updates using change sets for preview, drift detection for compliance, and stack policies to prevent accidental deletion of critical resources

4. Configured CloudFormation custom resources with Lambda-backed handlers for provisioning non-natively-supported resources and post-deployment configuration tasks

5. Integrated CloudFormation with CodePipeline for automated infrastructure deployments with approval gates, rollback triggers, and multi-account stack set deployments

---

#### 🔄 CodePipeline & CodeBuild

1. Built CodePipeline CI/CD workflows integrating GitHub source, CodeBuild for compilation/testing, ECR for image push, and CodeDeploy/ECS for automated production deployments

2. Configured CodeBuild projects with custom buildspec.yml, Docker-based build environments, dependency caching, and parallel build actions for faster pipeline execution

3. Implemented CodeDeploy with blue-green and rolling strategies for EC2 and ECS, configured traffic shifting with rollback triggers on CloudWatch alarm failures

4. Managed CodePipeline artifacts in S3 with KMS encryption, cross-region pipelines for multi-region deployments, and manual approval stages for production gates

5. Set up pipeline notifications via SNS and Slack for state changes, build failures, and deployment completions to keep development teams informed in real-time

---

#### 🗃️ DynamoDB

1. Designed DynamoDB tables with optimized partition key strategies, GSIs/LSIs, and on-demand/provisioned capacity modes serving 50K+ read/write operations per second

2. Implemented DynamoDB Streams with Lambda triggers for real-time CDC, powering downstream analytics, cache invalidation, and cross-region replication

3. Configured DynamoDB Auto Scaling, DAX caching for microsecond read latency, and TTL for automatic expiration of session and temporary data

4. Implemented point-in-time recovery (PITR) and on-demand backups for data protection, with global tables for multi-region active-active architectures

5. Optimized DynamoDB costs by analyzing consumed capacity metrics, switching hot tables to on-demand mode, and archiving cold data to S3 using export feature

---

#### 🛡️ CloudTrail & KMS

1. Configured CloudTrail organization-level trails logging management and data events across all AWS accounts to a centralized S3 bucket with log file integrity validation

2. Implemented KMS customer-managed keys with key rotation policies for encrypting data at rest across S3, RDS, EBS, DynamoDB, and Secrets Manager

3. Created KMS key policies with granular access controls separating key administrators from users, enabling cross-account key sharing for centralized encryption

4. Integrated CloudTrail logs with CloudWatch Logs and Athena for querying API activity, investigating security incidents, and generating compliance audit reports

5. Set up CloudTrail Insights for automated detection of unusual API activity patterns, alerting on anomalous events indicating potential security breaches

---

#### 📦 ECR (Elastic Container Registry)

1. Managed ECR repositories with lifecycle policies for automated image cleanup, retaining last 10 tagged images and deleting untagged images older than 7 days

2. Configured ECR image scanning on push using Amazon Inspector for CVE detection, blocking deployment of images with critical/high vulnerabilities via pipeline gates

3. Implemented ECR cross-region and cross-account replication for multi-region ECS/EKS deployments, reducing image pull latency and ensuring DR readiness

4. Secured ECR with repository policies for cross-account access, IAM authentication, and immutable image tags to prevent production image overwrites

5. Integrated ECR with CI/CD pipelines using Docker BuildKit caching, enabling sub-2-minute image builds with layer caching from previously pushed images

---

### AWS — Fresher (7 Points)

1. Deployed a three-tier web application on AWS using EC2 instances across multiple Availability Zones, configured Application Load Balancer for traffic distribution, and set up Auto Scaling Groups to handle variable load during academic project demos

2. Built a serverless REST API using AWS Lambda, API Gateway, and DynamoDB as part of a capstone project, implementing CRUD operations with proper IAM role-based access control and achieving sub-200ms response times

3. Configured a Virtual Private Cloud (VPC) with public and private subnets, Internet Gateway, NAT Gateway, route tables, and Security Groups, demonstrating network isolation and secure architecture design in a lab environment

4. Implemented static website hosting on Amazon S3 with CloudFront CDN distribution, Route 53 DNS management, and ACM SSL certificate, reducing page load time by 70% compared to direct S3 access

5. Set up CloudWatch dashboards and alarms for monitoring EC2 instance metrics (CPU, memory, disk), configured SNS email notifications for threshold breaches, and created custom metrics for application-level monitoring

6. Completed AWS Certified Cloud Practitioner / Solutions Architect Associate certification, demonstrating hands-on knowledge of 40+ AWS services including compute, storage, networking, databases, and security best practices

7. Automated AWS infrastructure provisioning using CloudFormation templates to deploy a complete LAMP stack environment with EC2, RDS MySQL, S3, and IAM roles, reducing manual setup time from 2 hours to 10 minutes

---

## 🔷 Microsoft Azure

### Azure — Working Professional (Service-Wise)

---

#### 🖥️ Azure Virtual Machines

1. Provisioned and managed 40+ Azure VMs across Availability Zones using VM Scale Sets with custom images, accelerated networking, and proximity placement groups

2. Optimized VM costs using Azure Advisor, Reserved Instances for predictable workloads, and Spot VMs for batch processing, reducing compute spend by 45%

3. Configured VM extensions for monitoring (Azure Monitor Agent), patching (Update Management), and configuration (Custom Script Extension) across Windows and Linux fleets

4. Managed VM disk configurations including Premium SSD for production, Standard SSD for dev/test, and Ultra Disks for IO-intensive databases with disk encryption

5. Implemented Azure Bastion and Just-In-Time (JIT) VM access for secure RDP/SSH connectivity, eliminating public IP exposure on production virtual machines

---

#### 🌐 Azure Virtual Network (VNet)

1. Designed hub-spoke VNet architecture with VNet peering, Azure Firewall in hub, and UDR-based traffic routing for centralized security across 10+ spoke subscriptions

2. Configured VNets with subnets, NSGs, ASGs, and service endpoints for secure access to Azure SQL, Storage, and Key Vault from private networks

3. Implemented Azure Private Link and Private Endpoints for PaaS services, ensuring database and storage traffic remains on the Microsoft backbone network

4. Set up Site-to-Site VPN Gateway and ExpressRoute for hybrid connectivity with on-premises data centers, supporting 1Gbps+ throughput for migration workloads

5. Configured VNet Flow Logs with Traffic Analytics for network visibility, identifying top talkers, blocked traffic, and unused NSG rules across production environments

---

#### 🔐 Azure Entra ID (Azure Active Directory)

1. Managed Entra ID for 500+ users with Conditional Access policies enforcing MFA, compliant device requirements, and location-based access restrictions

2. Configured App Registrations and Service Principals for application authentication, managed secret/certificate rotation, and implemented managed identities for Azure resources

3. Implemented Entra ID RBAC with custom roles, PIM for just-in-time admin access, and access reviews for quarterly permission auditing across the organization

4. Set up Entra ID B2B for external partner access and B2C for customer-facing authentication with custom sign-in/sign-up flows and social identity providers

5. Configured diagnostic and sign-in logs shipped to Log Analytics for monitoring failed authentication attempts, risky sign-ins, and compromised credential detection

---

#### 🗄️ Azure SQL Database

1. Deployed Azure SQL databases with geo-replication across paired regions, auto-failover groups, and zone-redundant configurations achieving 99.995% availability SLA

2. Optimized Azure SQL performance using Intelligent Insights, automatic tuning (index recommendations, query plan corrections), and elastic pools for multi-tenant optimization

3. Implemented security with Transparent Data Encryption (TDE), Always Encrypted for sensitive columns, Advanced Threat Protection, and auditing to Log Analytics

4. Managed Azure SQL scaling using serverless compute tier with auto-pause for intermittent workloads, and Hyperscale tier for databases requiring 100TB+ storage

5. Configured backup with long-term retention policies (LTR), point-in-time restore, and cross-region backup redundancy for disaster recovery compliance

---

#### 🌐 Azure App Service

1. Deployed web applications on App Service with deployment slots for staging/production swap, custom domains, and managed SSL certificates for 15+ applications

2. Configured App Service auto-scaling rules based on HTTP queue length, CPU percentage, and custom metrics, handling traffic from 100 to 5000 concurrent users

3. Implemented App Service VNet integration for secure backend connectivity, private endpoints for inbound restriction, and hybrid connections for on-premises access

4. Set up CI/CD using deployment center integrated with GitHub Actions/Azure DevOps, enabling automated builds and slot-based blue-green deployments

5. Configured diagnostic logging, Application Insights for APM (request tracing, dependency tracking, failure analysis), and health check endpoints for automatic replacement

---

#### ⚡ Azure Functions

1. Developed 20+ Azure Functions with HTTP, Timer, Blob, Queue, and Event Grid triggers for event-driven processing, handling 500K+ daily invocations on Consumption plan

2. Configured Functions Premium plan with pre-warmed instances for latency-sensitive APIs, VNet integration for private resource access, and CORS policies for frontend integration

3. Implemented Durable Functions for complex orchestration — fan-out/fan-in, function chaining, human interaction workflows — managing long-running business processes

4. Managed Functions deployment using ZIP deploy, Docker containers on Premium, and Terraform provisioning for repeatable environment setup across dev/staging/production

5. Integrated Functions with Application Insights for distributed tracing, live metrics streaming, and custom telemetry for business-level monitoring and alerting

---

#### 📊 Azure Monitor & Log Analytics

1. Configured Azure Monitor with Log Analytics workspace ingesting logs from 100+ resources, creating KQL queries for real-time troubleshooting and performance analysis

2. Built alert rules with action groups for metric-based and log-based alerts, routing notifications to email, Slack, PagerDuty, and auto-remediation runbooks

3. Deployed Azure Monitor Agent with Data Collection Rules (DCRs) for custom log collection, performance counters, and syslog forwarding from VMs to Log Analytics

4. Created Azure Workbooks for interactive visual reports combining metrics, logs, and Resource Graph queries for executive-level infrastructure health dashboards

5. Implemented Application Insights for APM across .NET/Java/Node.js with distributed tracing, live metrics, availability tests, and smart detection for anomaly alerting

---

#### 🐳 Azure Kubernetes Service (AKS)

1. Deployed production AKS clusters with node pool auto-scaling, availability zone distribution, and Azure CNI networking supporting 30+ microservices

2. Configured AKS with Entra ID integration for RBAC, Azure Policy for pod security enforcement, and Microsoft Defender for Containers for runtime threat detection

3. Implemented AKS workload identity with managed identities for pod-level Azure resource access, eliminating stored credentials for Key Vault, Storage, and SQL connections

4. Set up AKS monitoring using Container Insights with Prometheus metrics, Log Analytics for container logs, and alerts for node/pod resource pressure

5. Managed AKS upgrades across control plane and node pools, configured PDBs for safe rollouts, and used Velero for cluster state backups and disaster recovery

---

#### 🔄 Azure DevOps

1. Built YAML-based multi-stage Azure DevOps pipelines for CI/CD across 10+ teams, with template reuse, variable groups, and environment-specific approval gates

2. Managed Azure Repos with branch policies (PR reviewers, build validation, linked work items), branch protection rules, and Git LFS for large file handling

3. Configured Azure Artifacts feeds for NuGet, npm, Maven, and Python packages with upstream source caching and retention policies for team-wide dependency management

4. Set up Azure Test Plans for manual and automated test management, integrating Selenium/Playwright results into pipelines for quality gate enforcement

5. Implemented Azure Boards for Agile project management with sprint planning, backlog grooming, custom dashboards, and work item linking to commits and PRs

---

#### 📦 Azure Blob Storage

1. Managed Blob Storage with lifecycle management policies for tiering (Hot → Cool → Archive), reducing storage costs by 55% for compliance data retention

2. Configured Blob Storage with immutable policies (WORM), soft delete, versioning, and legal hold for regulatory compliance in financial and healthcare data

3. Implemented Data Lake Storage Gen2 (hierarchical namespace) on Blob for big data analytics integrated with Databricks, Synapse, and HDInsight

4. Secured Blob with SAS tokens, Entra ID RBAC, private endpoints, and firewall rules restricting access to specific VNets and IP addresses

5. Configured Blob event triggers with Event Grid for automated processing, AzCopy for bulk migration, and geo-redundant replication (RA-GRS) for DR

---

#### 🔥 Azure Firewall & NSG

1. Deployed Azure Firewall Premium in hub VNet with application rules (FQDN filtering), network rules, threat intelligence, and IDPS for centralized traffic control

2. Configured NSG rules with priority-based allow/deny, ASG-based grouping for application-tier segmentation, and flow logs for network audit trails

3. Implemented Azure Firewall Manager with firewall policies for consistent rule enforcement across hub-spoke deployments in multiple regions and subscriptions

4. Set up Azure DDoS Protection Standard integrated with Application Gateway WAF for layer 3-7 attack mitigation on public-facing production applications

5. Configured Firewall diagnostic logs and NSG Flow Logs shipped to Log Analytics and Traffic Analytics for security posture assessment and compliance reporting

---

#### ⚖️ Azure Application Gateway

1. Configured Application Gateway with WAF v2 for layer-7 load balancing, SSL termination, and OWASP rule-based protection across 10+ web application backends

2. Implemented URL path-based and multi-site routing for microservices API routing and multi-tenant application hosting on shared infrastructure

3. Configured auto-scaling with min/max instance counts, health probes with custom intervals, and connection draining for graceful backend maintenance

4. Integrated Application Gateway with Key Vault for automated SSL certificate management, enabling auto-renewal without manual certificate replacement

5. Set up diagnostic logs and metrics for monitoring backend health, WAF blocked requests, and throughput analysis for capacity planning decisions

---

#### 🔑 Azure Key Vault

1. Managed Key Vault for centralized secrets, keys, and certificate management across 20+ applications with access policies and Entra ID RBAC for least-privilege

2. Integrated Key Vault with AKS (CSI driver), App Service, Functions, and CI/CD pipelines for runtime secret injection without hardcoded credentials in code

3. Configured soft-delete, purge protection for recovery of accidentally deleted secrets, and diagnostic logging for audit trail of all access operations

4. Automated SSL/TLS certificate lifecycle with Key Vault integrated with DigiCert/GlobalSign CA for auto-issuance, renewal, and rotation of certificates

5. Implemented Key Vault private endpoints and firewall rules to restrict access from specific VNets and trusted Azure services, eliminating public exposure

---

#### 📦 Azure Container Registry (ACR)

1. Managed ACR Premium tier with geo-replication across regions, reducing image pull latency for AKS clusters and ensuring registry availability during regional outages

2. Configured ACR Tasks for automated image builds triggered by Git commits, base image updates, and scheduled builds with multi-step task workflows

3. Implemented ACR security with content trust (image signing), vulnerability scanning using Microsoft Defender, and quarantine policies for unscanned images

4. Set up ACR with private endpoints, dedicated data endpoints, and firewall rules restricting image operations from authorized VNets and CI/CD agents only

5. Managed ACR lifecycle with retention policies for untagged manifests, repository-scoped token-based access, and webhook notifications for image push events

---

#### 📨 Azure Service Bus

1. Implemented Service Bus queues and topics for reliable message-based decoupling between microservices, handling 1M+ messages daily with guaranteed delivery and ordering

2. Configured topics with subscription filters (SQL/correlation), dead-letter queues, and sessions for ordered message processing in transaction-heavy workflows

3. Implemented Service Bus Premium with private endpoint connectivity, customer-managed encryption keys, and availability zone redundancy for production messaging

4. Set up auto-forwarding for message routing chains, duplicate detection for idempotent processing, and scheduled message delivery for deferred task execution

5. Monitored Service Bus using Azure Monitor metrics (active messages, dead-letter count, throttled requests) with alerts for queue depth and consumer lag

---

#### 🌍 Azure Cosmos DB

1. Deployed Cosmos DB with multi-region writes and automatic failover for globally distributed applications requiring single-digit millisecond read/write latency

2. Configured Cosmos DB autoscale RU/s provisioning, optimized partition key design, and analyzed consumed RU patterns to balance performance and cost

3. Implemented Cosmos DB Change Feed with Azure Functions for real-time event processing, cache invalidation, and downstream analytics pipelines

4. Managed Cosmos DB security with Entra ID RBAC, VNet service endpoints, private endpoints, and customer-managed keys for encryption at rest and in transit

5. Optimized Cosmos DB queries using indexing policies, composite indexes for ORDER BY operations, and integrated cache for reducing RU consumption on reads

---

### Azure — Fresher (7 Points)

1. Deployed a multi-tier web application using Azure App Service for frontend, Azure SQL Database for backend storage, and Azure Blob Storage for static assets, configuring custom domains and SSL certificates as part of a college project

2. Created CI/CD pipelines in Azure DevOps with build triggers, unit test integration, and automated deployment to Azure App Service, reducing manual deployment steps from 12 to a single pipeline execution

3. Configured Azure Virtual Networks with subnets, Network Security Groups (NSGs), and Application Gateway to demonstrate secure network segmentation and traffic routing in a lab environment

4. Set up Azure Monitor dashboards with Log Analytics workspace, configured diagnostic settings for Azure resources, and created alert rules for CPU utilization and HTTP error rate thresholds

5. Implemented Infrastructure as Code using Azure Resource Manager (ARM) templates to provision a complete development environment including Virtual Machines, Storage Accounts, and Virtual Networks in a repeatable manner

6. Completed Microsoft Azure Fundamentals (AZ-900) / Azure Administrator (AZ-104) certification, demonstrating practical understanding of Azure compute, networking, storage, identity, and governance services

7. Built a serverless application using Azure Functions with HTTP triggers, integrated with Azure Cosmos DB for NoSQL data storage and Azure API Management for endpoint security, handling 1000+ requests during load testing

---

## 🟡 Google Cloud Platform (GCP)

### GCP — Working Professional (Service-Wise)

---

#### 🖥️ Compute Engine

1. Provisioned Compute Engine VMs with managed instance groups (MIGs), auto-scaling policies, and preemptible/spot VMs for cost-optimized production workloads

2. Created custom machine types and golden images using Packer, deployed via instance templates with startup scripts for automated bootstrap across environments

3. Configured sole-tenant nodes for compliance workloads, live migration for maintenance events, and committed use discounts (CUDs) for 40% compute cost savings

4. Managed OS patch compliance using VM Manager, OS inventory reports, and guest policies for fleet-wide configuration management across 50+ instances

5. Implemented Shielded VMs, Confidential Computing, IAP for SSH access, and OS Login for centralized IAM-based authentication on Compute Engine instances

---

#### 🪣 Cloud Storage

1. Managed Cloud Storage buckets with lifecycle rules for automatic class transitions (Standard → Nearline → Coldline → Archive), reducing storage costs by 50%

2. Configured uniform bucket-level access (IAM), signed URLs for time-limited access, and VPC Service Controls for data exfiltration prevention across projects

3. Implemented Cloud Storage event notifications via Pub/Sub for automated processing pipelines triggered by object creation, deletion, and metadata updates

4. Set up Cloud Storage Transfer Service for scheduled migration from AWS S3, Azure Blob, and on-premises sources, migrating 10TB+ datasets with integrity checks

5. Configured dual-region and multi-region redundancy, object versioning, retention policies, and Object Lock for regulatory compliance and disaster recovery

---

#### 🔐 Cloud IAM

1. Designed IAM policies with custom roles, conditional role bindings (resource attributes, time-based), and organization policy constraints across a multi-project hierarchy

2. Implemented Workload Identity Federation for keyless authentication from GitHub Actions, AWS, and Azure, eliminating service account key management overhead

3. Configured IAM Recommender and Policy Analyzer to identify overly permissive bindings and unused service accounts, remediating 100+ findings quarterly

4. Managed service account lifecycle including key rotation, short-lived credentials via impersonation, and domain-wide delegation scoping for Workspace integrations

5. Set up VPC Service Controls perimeters with access levels and ingress/egress policies to prevent data exfiltration from BigQuery, Cloud Storage, and other services

---

#### 🌐 VPC Network

1. Designed Shared VPC architecture with host and service projects, custom subnets per environment, and centralized firewall rule management across 10+ teams

2. Configured VPC firewall rules with priority-based allow/deny, service account targets, and firewall rule logging for traffic auditing and security compliance

3. Implemented Private Google Access and Private Service Connect for secure connectivity to GCP APIs from VMs without public IPs in private subnets

4. Set up Cloud NAT for outbound internet access, Cloud Router for dynamic BGP routing, and Cloud Interconnect/VPN for hybrid on-premises connectivity

5. Configured VPC Flow Logs shipped to BigQuery and Cloud Logging for network traffic analysis, bandwidth reporting, and anomalous traffic detection

---

#### 🗄️ Cloud SQL

1. Deployed Cloud SQL instances (MySQL, PostgreSQL) with high availability, automated failover replicas, and cross-region read replicas for production databases

2. Configured automated backups with point-in-time recovery (PITR), on-demand backups before maintenance, and retention policies for compliance requirements

3. Implemented Cloud SQL Auth Proxy for secure database connections from GKE pods and Compute Engine without exposing instances to public networks

4. Optimized Cloud SQL performance using Query Insights for slow query analysis, flag tuning for database parameters, and right-sizing based on monitoring metrics

5. Managed Cloud SQL security with private IP connectivity, CMEK encryption, IAM database authentication, and SSL enforcement for in-transit encryption

---

#### ⚡ Cloud Functions

1. Developed Cloud Functions (2nd gen) with HTTP, Pub/Sub, Cloud Storage, and Eventarc triggers for event-driven processing, handling 200K+ daily invocations

2. Configured Cloud Functions with VPC connector for private resource access, min/max instance settings, and concurrency tuning for throughput optimization

3. Integrated Cloud Functions with Secret Manager for runtime secrets, Cloud Logging for structured analysis, and Cloud Trace for distributed request tracing

4. Implemented deployment using Terraform with source from Cloud Source Repositories/GitHub, environment variables, and IAM invoker bindings per environment

5. Built multi-step workflows using Cloud Functions orchestrated by Workflows, handling error retries, parallel execution, and conditional branching for ETL pipelines

---

#### 📊 Cloud Monitoring & Logging

1. Configured Cloud Monitoring dashboards with custom MQL queries, SLO monitoring for target services, and uptime checks for endpoint availability across production

2. Created alert policies with multi-condition triggers, notification channels (Slack, PagerDuty, email, webhooks), and snooze policies for maintenance windows

3. Built advanced Cloud Logging queries for error analysis, shipped logs to BigQuery for long-term retention analytics, and configured log-based metrics for alerting

4. Deployed Ops Agent on Compute Engine VMs for combined metrics and application log collection into Cloud Monitoring and Cloud Logging workspaces

5. Implemented log sinks with inclusion/exclusion filters routing logs to Cloud Storage for archival, BigQuery for analytics, and Pub/Sub for real-time SIEM integration

---

#### 🐳 Google Kubernetes Engine (GKE)

1. Managed GKE Autopilot and Standard clusters running 40+ microservices with node auto-provisioning, Workload Identity, and Binary Authorization for secure deployments

2. Configured GKE networking with VPC-native clusters, internal/external Ingress, Network Policies (Calico), and Gateway API for advanced traffic routing

3. Implemented GKE security with Workload Identity for pod-level IAM, Pod Security Admission, GKE Sandbox (gVisor), and Config Connector for GCP resource management

4. Set up monitoring using managed Prometheus, Cloud Logging with GKE-specific filters, and custom dashboards for SLI tracking across cluster workloads

5. Managed GKE release channels (Rapid/Regular/Stable), surge upgrades, maintenance windows, and backup/restore using Velero with Cloud Storage backend

---

#### 🏃 Cloud Run

1. Deployed containerized microservices on Cloud Run with auto-scaling from zero to 100+ instances, custom domains, and VPC connector for private backend connectivity

2. Configured Cloud Run with concurrency settings, timeout tuning, min/max instance bounds, and CPU allocation (always-on vs request-scoped) per environment

3. Implemented traffic splitting for canary deployments with gradual rollouts (10% → 50% → 100%), automatic rollback based on error rate monitoring

4. Integrated Cloud Run with Pub/Sub push subscriptions and Eventarc triggers for event-driven asynchronous processing without managing queue consumers

5. Secured Cloud Run with IAM invoker authentication, Ingress settings (internal/internal-and-cloud-load-balancing), and Secret Manager integration for credentials

---

#### ⚖️ Cloud Load Balancing

1. Configured Global HTTP(S) Load Balancer with URL maps, backend services, health checks, and Cloud CDN integration for multi-region GKE traffic distribution

2. Implemented Internal TCP/UDP Load Balancer for private traffic distribution across backend Compute Engine instance groups and GKE internal services

3. Configured Cloud Armor security policies for DDoS protection, IP allow/deny lists, geo-based access control, and WAF rules (OWASP Top 10) for web applications

4. Set up SSL policies with custom TLS versions, managed certificates via Certificate Manager, and QUIC negotiation for improved connection performance

5. Configured Load Balancer logging and monitoring with Cloud Logging for access logs, Cloud Monitoring for backend latency/error metrics, and custom dashboards

---

#### 🔗 Pub/Sub

1. Designed event-driven architectures using Pub/Sub as the central messaging backbone, handling 5M+ messages daily across 20+ topics with exactly-once delivery

2. Configured subscriptions with push and pull delivery, dead-letter topics, retry policies, and message filtering for subscription-level routing and reliable processing

3. Implemented message ordering using ordering keys for sequential processing, schema validation (Avro/Protocol Buffers) for data quality enforcement on ingestion

4. Set up Pub/Sub Lite for high-throughput cost-sensitive streaming with zonal availability, partition-based scaling, and reservation-based capacity management

5. Monitored Pub/Sub health using Cloud Monitoring metrics (oldest unacked message age, publish/pull latency, backlog size) with alerting for consumer lag

---

#### 📊 BigQuery

1. Managed BigQuery datasets for enterprise data warehouse serving 50+ analysts, implementing partitioning, clustering, and materialized views for query optimization

2. Configured access controls with dataset-level IAM, column-level security using policy tags (Data Catalog), and row-level security for multi-tenant data isolation

3. Optimized BigQuery costs with on-demand to flat-rate pricing analysis, slot reservations for predictable workloads, and query optimization reducing scanned bytes by 60%

4. Built scheduled queries and external data connections (Cloud SQL, Sheets, Cloud Storage) for automated ETL pipelines feeding Looker Studio dashboards

5. Implemented BigQuery ML for in-database model training, BI Engine for sub-second dashboard queries, and streaming inserts for real-time analytics ingestion

---

#### 🔨 Cloud Build

1. Configured Cloud Build triggers with cloudbuild.yaml for CI/CD pipelines triggered by GitHub/Cloud Source commits, building and deploying to GKE/Cloud Run

2. Implemented multi-step pipelines with parallel steps, conditional execution, and custom builder images for compilation, testing, container builds, and Terraform deployments

3. Integrated Cloud Build with Artifact Registry for image management, Binary Authorization for attestation, and Cloud Deploy for managed release pipelines

4. Configured private pools with VPC connectivity for builds requiring private resource access, custom machine types, and build caching for compute-intensive builds

5. Set up notifications via Pub/Sub and Slack for build status updates, failure alerting, and maintained build logs in Cloud Logging for debugging and auditing

---

#### 📦 Artifact Registry

1. Managed Artifact Registry repositories for Docker images, Maven, npm, and Python packages with IAM-based access control per repository and project

2. Configured vulnerability scanning for container images on push, integrated scan results with Binary Authorization for blocking vulnerable images from GKE deployment

3. Implemented cleanup policies for automated deletion of old image versions, tag immutability for release images, and remote repositories for upstream proxy caching

4. Set up Artifact Registry with VPC Service Controls, CMEK encryption, and cross-region replication for secure artifact storage and multi-region deployment availability

5. Integrated with Cloud Build for automated image push, GKE for authenticated pull using Workload Identity, and Cloud Deploy for promotion workflows across environments

---

### GCP — Fresher (7 Points)

1. Deployed a scalable web application on GCP using Compute Engine instances behind a Cloud Load Balancer with managed instance groups, configuring health checks and auto-scaling policies based on CPU utilization thresholds

2. Built a data analytics project using BigQuery for querying large public datasets (1M+ rows), created scheduled queries for data transformation, and visualized results using Looker Studio (Data Studio) dashboards

3. Containerized a Python/Node.js application and deployed it on Google Kubernetes Engine (GKE) with a 3-node cluster, configuring Deployments, Services, Ingress, and Horizontal Pod Autoscaler for automatic scaling

4. Implemented a serverless API using Cloud Functions with HTTP triggers, integrated with Firestore for real-time NoSQL data storage and Cloud Storage for file uploads, demonstrating event-driven architecture patterns

5. Configured VPC networking with custom subnets across multiple regions, firewall rules for ingress/egress traffic control, Cloud NAT for private instance internet access, and IAP (Identity-Aware Proxy) for secure SSH access

6. Completed Google Cloud Associate Cloud Engineer / Cloud Digital Leader certification, demonstrating hands-on proficiency in GCP compute, storage, networking, IAM, and managed services

7. Automated GCP infrastructure provisioning using Deployment Manager / Terraform to create reproducible environments with Compute Engine, Cloud SQL, VPC, and IAM bindings, reducing environment setup time from hours to minutes

---

## 🔧 DevOps (Practices & Culture)

### DevOps — Working Professional (7 Points)

1. Led DevOps transformation for a team of 25+ developers by implementing CI/CD pipelines, Infrastructure as Code, automated testing, and containerization, reducing release cycles from monthly to daily deployments with 99.5% success rate

2. Designed and maintained end-to-end CI/CD workflows using Jenkins/GitLab CI, Docker, Kubernetes, ArgoCD, and Helm, enabling automated build, test, scan, and deployment across 20+ microservices in production

3. Implemented GitOps-based deployment strategy using ArgoCD and Helm charts on Kubernetes, ensuring declarative infrastructure management, version-controlled deployments, and automated rollback capabilities

4. Built comprehensive observability stack using Prometheus for metrics collection, Grafana for visualization, ELK/Splunk for log aggregation, and PagerDuty for alerting, reducing Mean Time to Resolution (MTTR) from 2 hours to 20 minutes

5. Managed Infrastructure as Code using Terraform with remote state management in S3/Azure Blob, state locking via DynamoDB, modular architecture, and Sentinel/OPA policies for governance across multi-cloud environments

6. Implemented shift-left security practices by integrating SonarQube for code quality, Trivy/Aqua for container image scanning, OWASP ZAP for DAST, and HashiCorp Vault for secrets management within the CI/CD pipeline

7. Established SLA/SLO/SLI framework defining Service Level Indicators (latency, error rate, throughput), Service Level Objectives (99.9% availability), and monitoring dashboards to track compliance and trigger incident response workflows

---

### DevOps — Fresher (7 Points)

1. Built an end-to-end CI/CD pipeline using Jenkins, Docker, and Kubernetes for a sample microservices application, automating the entire workflow from code commit to production deployment with automated unit and integration testing

2. Containerized multi-service applications using Docker with optimized multi-stage Dockerfiles, Docker Compose for local development orchestration, and pushed images to Docker Hub/ECR with proper tagging strategies

3. Provisioned cloud infrastructure using Terraform, writing modular and reusable configurations for VPCs, EC2 instances, S3 buckets, and RDS databases with remote state management and variable-driven parameterization

4. Set up a monitoring and alerting stack using Prometheus for metrics scraping, Grafana for dashboard visualization, and Alertmanager for notifications, monitoring application health, resource utilization, and custom business metrics

5. Implemented GitOps workflow using ArgoCD on a Kubernetes cluster, configuring automatic synchronization from Git repository to cluster state, demonstrating declarative deployments and self-healing capabilities

6. Managed source code using Git with feature branching strategy (Git Flow / Trunk-Based Development), pull request reviews, merge conflict resolution, and tagging for release management across collaborative team projects

7. Completed hands-on DevOps projects covering the complete toolchain — Git for version control, Jenkins for CI/CD, Docker for containerization, Kubernetes for orchestration, Terraform for IaC, and Prometheus+Grafana for monitoring

---

## 🛠️ DevOps Tools Deep Dive

> Each tool below has **10 resume-ready bullet points**. These are written at a practitioner level — pick the ones that match your actual experience and customize the metrics.

---

### 📌 Git (10 Points)

1. Managed source code for 15+ microservices using Git with branching strategies (Git Flow / Trunk-Based Development), enforcing branch protection rules and PR approval workflows

2. Implemented Git branching with feature, develop, release, and hotfix branches, establishing naming conventions, merge policies, and automated branch cleanup for repo hygiene

3. Resolved complex merge conflicts, performed interactive rebasing (`git rebase -i`) for commit cleanup, and used cherry-pick for selective hotfix propagation across release branches

4. Configured Git hooks (pre-commit, pre-push) for automated linting, code formatting, commit message validation (Conventional Commits), and secret scanning to prevent credential leaks

5. Set up `.gitignore` templates per stack, managed `.gitattributes` for line-ending normalization, and configured Git LFS for handling binary assets exceeding repository size limits

6. Implemented Git tagging using Semantic Versioning (SemVer — v1.2.3), automated changelog generation from commit messages, and maintained clean release history with annotated tags

7. Administered GitHub/GitLab organization settings including repository permissions, team-based RBAC, SSH key management, deploy keys for CI/CD, and SAML SSO configuration

8. Performed repository maintenance using `git gc`, `git reflog` for lost commit recovery, `git bisect` for regression identification, and `git stash` for work-in-progress management

9. Migrated legacy version control (SVN/TFS) to Git using `git svn` bridge tools, preserving full commit history, author mappings, and branch structures while training teams

10. Integrated Git with CI/CD pipelines via webhooks for automated build triggers on push/merge events, pipeline-as-code files, and status checks as quality gates before merge

---

### 📌 Jenkins (10 Points)

1. Designed Jenkins CI/CD pipelines using Declarative and Scripted syntax (Jenkinsfile), supporting 20+ microservices with multi-branch configurations and parallel stages

2. Configured Jenkins master-agent architecture with 10+ agents, label-based routing, Docker ephemeral agents, and Kubernetes plugin for dynamic on-demand provisioning

3. Implemented multi-stage pipelines with checkout, build, unit tests, SonarQube analysis, Docker build, Trivy scanning, and automated Kubernetes deployment

4. Created Shared Libraries for reusable pipeline code — Slack notifications, artifact publishing, environment promotion, and deployment approval functions in a central repo

5. Integrated Jenkins with GitHub/GitLab, SonarQube, Nexus/Artifactory, Docker Hub/ECR, and Slack/Teams for seamless build-test-deploy-notify workflows

6. Managed credentials using Credentials Plugin with folder-level scoping, HashiCorp Vault integration, and environment variable injection for secure secret handling

7. Configured triggers including SCM polling, webhook-based triggers, cron scheduled builds, upstream/downstream dependencies, and parameterized builds per environment

8. Optimized build performance with parallel test execution, Docker layer caching, artifact caching, and workspace cleanup, reducing build time from 25 to 8 minutes

9. Set up Blue Ocean for pipeline visualization, build dashboards for metrics, and history retention policies for disk space management on the Jenkins master

10. Managed upgrades, plugin updates, ThinBackup for backup/restore, Configuration as Code (JCasC) for Jenkins-as-Code, and documented disaster recovery runbooks

---

### 📌 Terraform (10 Points)

1. Provisioned multi-cloud infrastructure (AWS/Azure/GCP) using Terraform with modular architecture, remote state in S3/Azure Blob, and DynamoDB state locking for concurrency

2. Developed reusable modules for VPCs, compute, databases, load balancers, and IAM, published to private registry with versioning for controlled rollouts across teams

3. Implemented workspace strategy for multi-environment management using separate state files, `.tfvars` per environment, and conditional resource creation with count/for_each

4. Integrated Terraform into CI/CD with automated `terraform plan` on PRs, `terraform apply` on merge with approval gates, and `terraform destroy` for ephemeral teardown

5. Managed state operations including backend migration, resource imports via `terraform import`, state manipulation with `terraform state mv/rm`, and drift remediation

6. Wrote configurations with variable validation, outputs for inter-module communication, locals for computed values, dynamic blocks, and data sources for existing resource lookups

7. Implemented policy-as-code using Sentinel/OPA to enforce compliance — allowed instance types, mandatory tagging, encryption requirements, and network security guardrails

8. Provisioned Kubernetes clusters (EKS/AKS/GKE) with node pools, RBAC bindings, add-on management, and networking setup (VPC-CNI, Calico) across environments

9. Managed provider configurations for multi-region and multi-account deployments, used aliases for cross-account provisioning, and maintained version constraints for stability

10. Performed quality checks using `terraform fmt`, `terraform validate`, `tflint`, `checkov`/`tfsec` for security scanning, and generated documentation with `terraform-docs`

---

### 📌 Prometheus (10 Points)

1. Deployed Prometheus in production Kubernetes using Prometheus Operator and kube-prometheus-stack Helm chart, scraping metrics from 50+ targets including pods and nodes

2. Configured service discovery using Kubernetes SD (ServiceMonitor, PodMonitor), file-based SD, and static targets for automatic monitoring of newly deployed services

3. Wrote custom PromQL using `rate()`, `irate()`, `histogram_quantile()`, `sum()`, and `avg()` for real-time performance analysis and capacity planning across application tiers

4. Defined alerting rules for critical metrics (CPU, memory, pod restarts, P99 latency, error rate spikes), integrated with Alertmanager for notification routing and escalation

5. Configured Alertmanager routing trees, receivers (Slack, PagerDuty, email, Teams), inhibition rules, maintenance silences, and grouping policies for alert aggregation

6. Instrumented application code with Prometheus client libraries (Python, Java, Go, Node.js) exposing custom business metrics — histograms, gauges, and counters via `/metrics`

7. Implemented federation for multi-cluster monitoring, configured remote-write to Thanos/Cortex/VictoriaMetrics for long-term storage beyond local retention periods

8. Configured recording rules to pre-compute complex PromQL expressions, reducing Grafana dashboard query latency and improving responsiveness during incident response

9. Managed Prometheus resource optimization — retention configuration, storage capacity planning, TSDB compaction tuning, and WAL management for data integrity

10. Deployed exporters — Node Exporter, Blackbox Exporter, cAdvisor, MySQL/PostgreSQL Exporter, Redis Exporter — for comprehensive infrastructure observability coverage

---

### 📌 Grafana (10 Points)

1. Designed 30+ production dashboards for application performance, infrastructure health, and business KPIs, providing real-time visibility to dev, ops, and leadership teams

2. Configured data sources — Prometheus, Elasticsearch, CloudWatch, Azure Monitor, Loki, InfluxDB, PostgreSQL — for unified multi-cloud observability from a single platform

3. Created custom panels using time series, heatmaps, stat panels, gauges, tables, and bar charts with template variables for filtering by environment, namespace, and service

4. Implemented alerting with alert rules, notification policies, contact points (Slack, PagerDuty, email, webhooks), and multi-condition expressions for incident detection

5. Built dashboard templates with JSON provisioning and YAML files for Infrastructure as Code dashboard management with Git version control and CI/CD deployment

6. Configured RBAC with organization roles (Admin, Editor, Viewer), folder-based permissions, LDAP/SAML/OAuth SSO integration, and API key management for automation

7. Created Loki dashboards for centralized log visualization correlated with Prometheus metrics, enabling seamless metrics-to-logs switching during root cause analysis

8. Designed SLA/SLO dashboards displaying availability, latency P50/P95/P99, and error budget burn rate for tracking compliance against Service Level Objectives

9. Optimized dashboard performance with query caching, time range defaults, recording rules for complex queries, and drill-down link hierarchies (overview → detail)

10. Managed Grafana administration — upgrades, plugin installation, SQLite to PostgreSQL migration for HA, and backup/restore procedures for dashboards and configuration

---

### 📌 Splunk (10 Points)

1. Deployed Splunk Enterprise for centralized log management, ingesting 500GB+ daily from 200+ servers, applications, and network devices across production and DR environments

2. Created advanced SPL queries using `stats`, `eval`, `transaction`, `timechart`, `rex`, `lookup`, and `subsearch` for real-time log analysis and incident investigation

3. Built dashboards with interactive visualizations — time charts, single-value panels, tables, geographic maps — for NOC, security, and application support teams

4. Configured Universal and Heavy Forwarders across Linux/Windows for log collection, data routing, and forwarder-level filtering to optimize indexing and reduce license costs

5. Designed indexes with retention policies, data model acceleration, and summary indexing, reducing average query execution time from minutes to under 10 seconds

6. Implemented alerting with scheduled searches, real-time alerts, and throttling integrated with ServiceNow, PagerDuty, and Slack for automated incident ticket creation

7. Built knowledge objects — field extractions (regex/delimiter), event types, tags, macros, calculated fields — for enriching raw logs and consistent search patterns

8. Managed RBAC with role-based access control, index-level permissions, search restrictions, and capability assignments for data segregation between security and DevOps

9. Integrated Splunk with CI/CD and cloud platforms using HTTP Event Collector (HEC), AWS/Azure/GCP add-ons, and Splunk Connect for Docker/Kubernetes logging

10. Developed Splunk apps for custom use cases, created CIM-compliant data models for security analytics, and documented onboarding procedures for new data sources

---

### 📌 Docker (10 Points)

1. Containerized 20+ microservices with multi-stage Dockerfiles, reducing image sizes by 60-80% while maintaining all runtime dependencies and security posture

2. Enforced image standards — Alpine/Distroless bases, non-root execution, `.dockerignore` optimization, and layer caching strategies for faster CI/CD build cycles

3. Managed private registries (ECR/ACR/Docker Hub) with tagging strategies (git-sha, semver), lifecycle policies for cleanup, and vulnerability scanning on push

4. Orchestrated local development using Docker Compose with service dependencies, health checks, named volumes, custom bridge networks, and environment override files

5. Implemented container security — read-only root filesystems, dropped capabilities, resource limits, Seccomp/AppArmor profiles, and Trivy/Snyk scanning in CI pipelines

6. Configured Docker networking (bridge, host, overlay, macvlan), custom networks for inter-container communication, and service discovery for Compose environments

7. Optimized builds using BuildKit with cache mounts, parallel multi-stage builds, registry caching, and `COPY --link` for layer independence, cutting build time by 50%

8. Managed volumes and storage — bind mounts for dev hot-reload, named volumes for database persistence, and tmpfs for sensitive runtime data handling

9. Debugged containers using `docker logs`, `docker exec`, `docker inspect`, `docker stats`, and health checks — troubleshooting OOM kills, DNS failures, and permission errors

10. Implemented Docker-based CI/CD agents with pre-built toolchain images, ensuring environment consistency across developer machines and CI servers for reproducible builds

---

### 📌 Kubernetes (10 Points)

1. Managed production clusters (EKS/AKS/GKE) running 50+ microservices with rolling updates, pod autoscaling (HPA/VPA), and cluster autoscaling for cost-optimized operations

2. Authored manifests and Helm charts for Deployments, StatefulSets, DaemonSets, Services, Ingress controllers, ConfigMaps, and Secrets across multiple namespaces

3. Implemented RBAC with ClusterRoles, Roles, RoleBindings, ServiceAccounts, Pod Security Standards, and Network Policies for access control and traffic isolation

4. Configured resource management — requests/limits, LimitRanges, ResourceQuotas, and PriorityClasses for critical workload scheduling and namespace capacity controls

5. Deployed Ingress with TLS via cert-manager for Let's Encrypt auto-provisioning, path/host-based routing, rate limiting, and IP whitelisting at the Ingress level

6. Implemented observability with Prometheus Operator, Grafana dashboards, Loki for centralized logs, and Jaeger/OpenTelemetry for distributed tracing across services

7. Managed stateful workloads using StatefulSets with PVCs, StorageClasses, volume expansion, Velero backups, and database operators for MySQL/PostgreSQL/MongoDB

8. Troubleshot CrashLoopBackOff, OOMKilled, ImagePullBackOff, pending pods, DNS failures, and network issues using `kubectl describe`, `kubectl logs`, and event analysis

9. Implemented deployment strategies — Rolling Updates, Blue-Green via service label switching, Canary releases with Argo Rollouts and progressive traffic shifting

10. Managed cluster operations — version upgrades, etcd backup/restore, node drain/cordon for maintenance, and DR planning with Infrastructure as Code provisioning

---

### 📌 ArgoCD (10 Points)

1. Deployed ArgoCD as the GitOps CD platform for production Kubernetes, managing 30+ applications with Git-based configuration and automated synchronization

2. Implemented GitOps with Git as single source of truth, ArgoCD monitoring drift between desired state and cluster state, triggering automatic or manual sync

3. Configured Application and ApplicationSet resources for multi-environment deployments using directory structure and branch-based targeting per environment

4. Integrated ArgoCD with CI pipelines — CI handles build, test, image push; updates GitOps repo with new tags triggering ArgoCD auto-sync for delivery

5. Implemented RBAC with SSO integration (OIDC/LDAP/SAML), project-level restrictions, and AppProject definitions isolating teams by namespace and cluster

6. Configured sync policies — auto-sync, self-heal for drift correction, auto-prune for orphaned resources, sync waves/hooks for ordered deployments, and retry strategies

7. Set up notifications via Slack, Teams, PagerDuty for sync status, deployment success/failure alerts, and health degradation events for real-time awareness

8. Managed health checks with custom CRD assessments, resource tracking methods, and hooks (PreSync, PostSync, SyncFail) for migrations and smoke tests

9. Implemented multi-cluster management — registering external clusters, deploying from centralized ArgoCD, and using ApplicationSets with cluster generators for fleet deployments

10. Administered ArgoCD — version upgrades, Redis cache management, repo-server optimization, RBAC auditing, and DR with configuration backup and restore procedures

---

### 📌 Helm (10 Points)

1. Developed 15+ custom Helm charts for microservices, parameterizing configs via `values.yaml` for environment-specific replicas, resources, ingress, and image tags

2. Structured charts with templates for Deployments, Services, Ingress, ConfigMaps, Secrets, HPA, PDB, ServiceAccounts, and `_helpers.tpl` for reusable functions

3. Managed chart versioning with SemVer, maintained changelogs, and published to private repositories (ChartMuseum/Harbor/OCI registries) for team-wide consumption

4. Implemented chart testing — `helm lint` for validation, `helm template` for local rendering, `helm test` with test hooks, and CI pipeline integration for quality checks

5. Utilized advanced templating — conditionals (`{{- if }}`), range loops, named templates with define/include, `tpl` for nested rendering, and `lookup` for cluster data

6. Managed releases with `helm upgrade --install` using atomic/wait flags, configured `helm rollback` for failed deployments, and maintained release history for auditing

7. Created umbrella charts for complex stacks, managing sub-chart dependencies in `Chart.yaml`, overriding sub-chart values, and coordinating deployment order

8. Implemented Helm with ArgoCD — storing value files in GitOps repos, configuring ArgoCD Applications with environment-specific overrides managed via Git commits

9. Secured deployments using `helm secrets` with SOPS/KMS encryption, provenance verification with GPG signatures, and OPA/Kyverno policy validation on rendered manifests

10. Migrated legacy YAML manifests and Kustomize overlays to Helm charts, reducing config duplication by 70% and standardizing patterns across 10+ application teams

---

## 💡 Pro Tips for Resume Writing

### Action Verb Bank for DevOps/Cloud Resumes

| Category | Verbs |
|----------|-------|
| **Building** | Architected, Built, Designed, Developed, Engineered, Created, Implemented |
| **Operations** | Deployed, Managed, Administered, Configured, Maintained, Orchestrated |
| **Optimization** | Optimized, Improved, Reduced, Enhanced, Streamlined, Accelerated |
| **Leadership** | Led, Spearheaded, Mentored, Drove, Established, Championed |
| **Problem-Solving** | Resolved, Troubleshot, Debugged, Diagnosed, Migrated, Remediated |
| **Automation** | Automated, Scripted, Integrated, Standardized, Templated, Provisioned |

### Metrics to Include (Customize with Your Numbers)

| Metric Type | Examples |
|-------------|----------|
| **Scale** | 50+ microservices, 200+ servers, 1M+ requests/day, 15+ teams |
| **Improvement** | Reduced by 40%, Improved by 60%, Saved ₹25L annually |
| **Time** | Reduced from 2 hours to 20 minutes, 99.95% uptime |
| **Efficiency** | Zero-downtime deployments, 50% faster build times |

### Keyword Tips for Naukri & ATS

- Always include **both the full term and abbreviation**: "Continuous Integration / Continuous Deployment (CI/CD)"
- Use the **exact terms** from job descriptions in your domain
- Place the most important keywords in your **Skills section** AND organically within **experience bullet points**
- Don't stuff keywords — modern ATS uses semantic matching and detects unnatural repetition

---

## 🤝 Contributing

Found a better way to phrase a bullet point? Want to add more tools? Contributions are welcome!

1. Fork this repository
2. Create a feature branch (`git checkout -b add-ansible-points`)
3. Commit your changes (`git commit -m 'Add Ansible resume points'`)
4. Push to the branch (`git push origin add-ansible-points`)
5. Open a Pull Request

---

## 📜 License

This project is open-source and available for educational purposes. Feel free to use, modify, and share.

---

> **Built with ❤️ for the DevOps & Cloud community | Learn With Mithran**
