# AWS Cloud Developer Guide

The goal of this repo is to help everyone learn the breadth and the depth of AWS cloud infrastructure, architecture, systems troubleshooting, networking, storage, security, compute, databases, and big data/analytics concepts — all framed with real-world problem-solving and leadership-style scenarios

---

<details> <summary><strong> 0. System Design & Architecture</strong></summary>

**Acronyms**:  
- CDN – Content Delivery Network  
- CI/CD – Continous Integration / Continous Development & Deployment  

## A. What is System Design?
System design is the process of defining the architecture, components, modules, interfaces, and data for a system to satisfy specified requirements. It involves both high-level design (system architecture) and low-level design (detailed design).

---

## B. Core Principles of System Design
- **Scalability**: Handle increasing load by scaling vertically or horizontally
- **Availability**: System is operational and accessible
- **Reliability**: System behaves correctly and consistently
- **Maintainability**: Easy to update, debug, and improve
- **Performance**: Low latency and high throughput
- **Cost-effectiveness**: Efficient use of resources

---

## C. Types of System Architectures
- **Monolithic Architecture**
  - Single, unified codebase
  - Easy to deploy initially but difficult to scale and maintain
- **Microservices Architecture**
  - Modular services that communicate via APIs
  - Independent deployment and scalability
- **Serverless Architecture**
  - Uses cloud functions (e.g., AWS Lambda) to handle requests
  - Scales automatically and reduces server management

---

## D. Key Components of Modern System Design
- **Load Balancer**: Distributes traffic across multiple servers
- **Application Servers**: Run the core application logic
- **Database**: Stores data (SQL/NoSQL)
- **Cache**: Improves performance by storing frequently accessed data (Redis, Memcached)
- **CDN**: Delivers static content quickly from edge servers (e.g., CloudFront)
- **Queue**: Decouples systems and handles asynchronous tasks (e.g., SQS, Kafka)
- **Object Storage**: Used for large binary files (e.g., S3)

---

## E. Designing for Scale
- Use horizontal scaling (add more servers)
- Implement database sharding and partitioning
- Use caching at multiple levels (client-side, CDN, app-level)
- Choose async processing when possible
- Use rate limiting and backpressure

---

## F. Common Design Patterns
- **Client-Server**: Standard model with client requests and server responses
- **Peer-to-Peer**: Decentralized communication between nodes
- **Publish-Subscribe**: One-to-many message delivery (e.g., SNS)
- **CQRS**: Command Query Responsibility Segregation
- **Event Sourcing**: State changes are captured as a sequence of events

---

## G. Example: URL Shortener Design
- **API Layer**: Accepts POST and GET requests
- **Hashing Service**: Generates unique short URLs
- **Database**: Stores mappings (short URL -> long URL)
- **Cache**: Caches popular short URLs for fast lookup
- **Analytics**: Tracks number of hits, location, etc.

---

## H. Example: High-Throughput Messaging System
- Use **Kafka** or **Amazon Kinesis** for message ingestion
- **Producers** publish messages to topics
- **Consumers** process messages (parallel and fault-tolerant)
- Use **backpressure** and **dead-letter queues** for error handling

---

## I. Tools and Technologies
- **AWS/GCP/Azure**: Infrastructure and managed services
- **Docker & Kubernetes**: Containerization and orchestration
- **Terraform/CloudFormation**: Infrastructure as code
- **Prometheus + Grafana**: Monitoring and alerting
- **OpenTelemetry/X-Ray**: Tracing

---

## J. Interview Tips
- Clarify requirements (scale, availability, latency)
- Sketch a high-level architecture first
- Justify design choices with trade-offs
- Talk through data flow and failure points
- Discuss deployment, monitoring, and alerts

---

</details>

---
<details> <summary><strong> 1. Networking</strong></summary>
  
**Acronyms**:  
- VPC – Virtual Private Cloud  
- AZ – Availability Zone  
- NAT – Network Address Translation  
- NACL – Network Access Control List
- CIDR - Classless Inter-Domain Routing
- DNS - Domain Name System
- IPv4/IPv6 - Internet Protocol version 4 / version 6
  
**Load Blancing & Traffic Routing**
- OSI - Open Systems Interconnection (Model)
- L4 - Layer 4 (Transport Layer in OSI Model)
- L7 - Layer 7 (Application Layer in OSI Model)
- ALB - Application Load Balancer
- NLB - Network Load Balancer
- CDN - Content Delivery Network
- NGINX - Engine X (pronounced 'Engine X', reverse proxy server)

## A. Introduction to Networking
Networking refers to the practice of connecting computers and devices together to share resources and communicate. In cloud computing, networking is foundational for designing scalable, secure, and high-performance systems.

---

## B. Key Concepts
- **IP Addressing**: Uniquely identifies a device on a network
- **Subnetting**: Divides a network into smaller logical segments
- **CIDR (Classless Inter-Domain Routing)**: Notation for defining IP ranges (e.g., 192.168.1.0/24)
- **Public vs. Private IPs**: Public IPs are routable over the internet; private IPs are for internal networks
- **DNS (Domain Name System)**: Translates human-readable domain names into IP addresses

---

## C. OSI Model (7 Layers)
1. **Physical**: Hardware (cables, switches)
2. **Data Link**: MAC addressing, Ethernet
3. **Network**: IP addressing and routing
4. **Transport**: TCP/UDP and port management
5. **Session**: Establish, manage, and terminate sessions
6. **Presentation**: Data formatting and encryption
7. **Application**: Interfaces used by applications (HTTP, DNS, FTP)

---

## D. Protocols
- **TCP (Transmission Control Protocol)**: Reliable, ordered, error-checked delivery
- **UDP (User Datagram Protocol)**: Faster, no guarantee of delivery
- **HTTP/HTTPS**: Protocol for web traffic (secure and insecure)
- **SSH**: Secure remote shell access
- **ICMP**: Used for diagnostics (e.g., ping)

---

## E. Routing and Switching
- **Router**: Connects different networks and routes packets
- **Switch**: Connects devices within the same network
- **NAT (Network Address Translation)**: Maps private IPs to public IPs
- **Static vs. Dynamic Routing**: Manual vs. automated route management

---

## F. Firewalls and Security
- **Security Groups**: Act like virtual firewalls for EC2 instances
- **NACLs (Network Access Control Lists)**: Stateless filters at the subnet level
- **VPNs (Virtual Private Networks)**: Secure communication over public networks
- **TLS/SSL**: Encryption protocols for securing data in transit

---

## G. Load Balancing
- **Elastic Load Balancer (ELB)**: Distributes incoming traffic across multiple targets
- **Application Load Balancer (ALB)**: Works at the HTTP/HTTPS level
- **Network Load Balancer (NLB)**: Operates at the transport layer (TCP)

---

## H. DNS Services
- **Route 53 (AWS)**: Managed DNS service with routing policies (e.g., latency-based, geolocation)
- **Hosted Zones**: A container for DNS records
- **Alias Records**: AWS-specific records to point to AWS resources

---

## I. VPC Design (Virtual Private Cloud)
- **Subnets**: Public and private
- **Route Tables**: Control traffic routing
- **Internet Gateway (IGW)**: Enables access to the internet
- **NAT Gateway**: Allows private subnets to access the internet
- **Peering and Transit Gateway**: Connects multiple VPCs

---

## J. Interview Tips
- Be ready to draw and explain a VPC architecture
- Know how public/private IPs, routing, and security layers interact
- Practice explaining packet flow between services
- Know basic TCP/IP model alongside OSI

---

## K. Troubleshooting Tools
- ping - Packet Internet Groper
- nslookup - Name Server Lookup
- dig - Domain Information Groper
- tcpdump - TCP Packet Dump
- netstat - Network Statistics
- ss - Socket Statistics


</details>

---

<details> <summary><strong> 2. Storage & Content Delivery</strong></summary>

  
  **Acronyms**:  
- S3 – Simple Storage Service  
- EBS – Elastic Block Store  
- EFS – Elastic File System  
- CDN – Content Delivery Network
- SAN - Storage Area Network
- NAS - Network Attached Storage
- DAS - Direct Attached Storage
- RAID - Redundant Array of Independent Disks
- TTL - Time to Live (used in caching and DNS)

## A. Introduction
Storage and content delivery are essential cloud services that enable efficient data access, file storage, and distribution to users globally.

---

## B. Key Storage Types
- **Object Storage**: Stores data as objects (e.g., Amazon S3)
- **Block Storage**: Treats data as blocks (e.g., Amazon EBS)
- **File Storage**: Shared file systems (e.g., Amazon EFS)

---

## C. Object Storage (Amazon S3)
- Highly durable and available
- Data stored as objects in buckets
- Lifecycle policies for transition and deletion
- Storage classes: Standard, IA, One Zone-IA, Glacier, Glacier Deep Archive
- Versioning and replication support
- S3 Transfer Acceleration for faster uploads

---

## D. Block Storage (Amazon EBS)
- Used for boot volumes and databases
- SSD-backed (gp2/gp3/io1) or HDD-backed (st1/sc1)
- Snapshots for backups and disaster recovery
- Attached to EC2 instances

---

## E. File Storage (Amazon EFS)
- NFS-based scalable file system
- Shared access across multiple instances
- Bursting throughput and elastic capacity
- Ideal for CMS, development environments

---

## F. Storage Management Features
- **Lifecycle Policies**: Move data between storage classes
- **Replication**: Cross-region or same-region replication
- **Encryption**: At rest (KMS) and in transit (SSL/TLS)
- **Monitoring**: S3 Storage Lens, CloudWatch, CloudTrail

---

## G. Content Delivery Network (CDN)
- **Amazon CloudFront**
  - Global distribution of static and dynamic content
  - Integrated with S3, EC2, Lambda@Edge
  - Supports HTTPS, signed URLs, geo-restriction
  - Reduces latency and increases speed

---

## H. Edge Locations and Regional Caches
- Edge locations serve cached copies to reduce latency
- Regional edge caches act as mid-tier caches
- Improve content availability and performance

---

## I. Use Cases
- Hosting static websites
- Software delivery (e.g., game updates, patches)
- Streaming media and videos
- Large file uploads and backups
- Secure document access

---

## J. RAID (Redundant Array of Independent Disks)
  - Common RAID levels:
  -   RAID 0 - Striping, no redundancy, high speed
  -   RAID 1 - Mirrorning, high redundancy, low capacity
  -   RAID 5 - Striping with parity, balance of speed + redundancy
  -   RAID 10 - Mirroring + striping, high performance and redundancy


---
## K. Interview Tips
- Compare S3 vs. EBS vs. EFS
- Know storage class trade-offs and pricing
- Be prepared to draw CDN flows with CloudFront
- Understand data durability and availability SLAs

---

</details>

---

<details> <summary><strong> 3. Compute (Linux, Windows, Serverless, VMs, Containers) </strong></summary>

**Acronyms**:  
- EC2 – Elastic Compute Cloud  
- ASG – Auto Scaling Group  
- ECS – Elastic Container Service
- VM - Virtual Machine
- K8s - Kubernetes
- CPU - Central Processing Unit
- OOM - Out Of Memory (error)
- /proc - Process Information Virtual Filesystem in Linux
- AWS - Amazon Web Services
- EBS - Elastic Block Storage
- AMI - Amazon Machine Image
- EKS - Elastic Kubernetes Service
- Fargate - AWS serverless container compute engine
- Lambda - AWS serverless compute service
- TTL - Time to Live
- VPC - Virtual Private Cloud
- GC - Garbage Collection
- SAR - System Activity Report (Linux tool)
  
## A. Introduction to Compute
Compute services in cloud computing allow you to run applications, containers, and functions without needing to manage physical servers. You can choose from various options based on scalability, pricing, and control requirements.

---

## B. Virtual Machines (Amazon EC2)
- Elastic Compute Cloud (EC2) provides resizable compute capacity
- Instance types: General-purpose, compute-optimized, memory-optimized
- Use cases: Web servers, applications, batch processing
- Features: AMIs, EBS volumes, security groups, key pairs

---

## C. Containers and Orchestration
- **Amazon ECS**: Fully managed container orchestration
- **Amazon EKS**: Kubernetes managed service
- **AWS Fargate**: Serverless container engine (no EC2 provisioning)
- Use cases: Microservices, portability, CI/CD pipelines

---

## D. Serverless Compute
- **AWS Lambda**: Run code in response to events without provisioning or managing servers
- Event-driven architecture
- Pay only for compute time used
- Integrated with API Gateway, S3, DynamoDB

---

## E. Auto Scaling
- Automatically adjusts capacity to maintain performance and reduce costs
- **Auto Scaling Groups (ASGs)**: Scale EC2 instances based on demand
- Works with target tracking, step scaling, and scheduled scaling

---

## F. Pricing Models
- **On-Demand Instances**: Pay per use
- **Reserved Instances (RIs)**: Commit to 1-3 years for discounts
- **Spot Instances**: Bid on unused capacity, up to 90% savings
- **Savings Plans**: Flexible commitment-based savings

---

## G. Compute Design Patterns
- Scale-out (horizontal) vs. scale-up (vertical)
- Stateless services
- Containerization for consistency and portability
- Event-driven workloads using Lambda or Step Functions

---

## H. Monitoring and Logging
- **Amazon CloudWatch**: Metrics, logs, dashboards, alarms
- **AWS X-Ray**: Traces user requests through services
- **CloudTrail**: Logs API calls for auditing

---

## I. Use Cases
- High-traffic websites
- Video processing
- API backends
- Machine learning training and inference
- Real-time stream processing

---

## J. Interview Tips
- Compare EC2 vs. Lambda vs. Fargate
- Explain scaling strategies and pricing models
- Sketch compute workflows in a system design interview
- Understand isolation, elasticity, and provisioning time

---
</details>


---

<details> <summary><strong> 4. Databases & Caching</strong></summary>

## **Acronyms**:  
- RDS – Relational Database Service  
- NoSQL – Not Only SQL
- RDBMS - Relational Database Management System
- SQL - Structured Query Language
- ACID - Atomicity, Consistency, Isolation, Durability
- BASE - Basically Available, Soft State, Eventually Consistent
- CAP - Consistency, Availability, Partition Tolerance
- OLAP - Online Analytical Processing
- OLTP - Online Transaction Processing
- HA - High Availability
- DR - Disaster Recovery
- RPO - Recovery Point Objective
- RTO - Recovery Time Objective
- ETL - Extract, Transform, Load
- CDC - Change Data Capture
- SQL Hints - Optimization suggestions provided in SQL statements
- PID - Process Identifier

## A. Introduction
Databases and caching are critical components for storing, retrieving, and accelerating access to data in cloud applications. Choosing the right type and design can greatly impact performance, scalability, and cost.

---

## B. Relational Databases (SQL)
- Structured data, relationships, and ACID compliance
- Amazon RDS supports MySQL, PostgreSQL, MariaDB, Oracle, and SQL Server
- Supports backups, multi-AZ, read replicas, and automated failover
- Best for structured data with transactional requirements

---

## C. Non-Relational Databases (NoSQL)
- Schema-less, distributed, horizontally scalable
- Amazon DynamoDB is a key-value and document store
- Supports single-digit millisecond latency
- Ideal for high-velocity and high-volume workloads

---

## D. Amazon Aurora
- High-performance relational database
- Compatible with MySQL and PostgreSQL
- Up to 5x faster than standard MySQL
- Auto-scaling storage, failover, and serverless mode

---

## E. Data Warehousing (Amazon Redshift)
- Columnar storage optimized for analytics and reporting
- Can process petabytes of data
- Supports SQL queries and integration with BI tools
- Use cases: dashboards, business analytics, data lakes

---

## F. Caching (Amazon ElastiCache)
- In-memory caching layer to reduce load on databases
- Supports Redis and Memcached
- Use cases: session storage, leaderboards, frequently accessed queries
- Improves performance and reduces latency

---

## G. Caching Patterns
- Read-through cache
- Write-through cache
- Cache-aside pattern (lazy loading)
- Time-to-live (TTL) management

---

## H. High Availability and Backup
- Multi-AZ deployments
- Automated snapshots and backups
- Point-in-time recovery
- Cross-region replication (Aurora, DynamoDB global tables)

---

## I. Use Cases
- RDS: Traditional web apps and enterprise systems
- DynamoDB: IoT, mobile backends, e-commerce carts
- Redshift: Analytics workloads and big data
- ElastiCache: Realtime gaming, API response caching

---

## J. Interview Tips
- Compare RDS vs. DynamoDB vs. Redshift
- Know when to cache and which pattern to use
- Understand ACID vs. BASE, consistency models
- Draw read/write paths in system design scenarios


</details>

---

<details> <summary><strong>5. DevOps & CI/CD </strong></summary>
**Acronyms**:  
- CI/CD – Continuous Integration/Continuous Deployment  

## A. Introduction
CI/CD and DevOps practices are essential for modern software development and deployment. They automate workflows, increase development velocity, and enhance reliability through continuous integration, testing, and delivery.

---

## B. DevOps Overview
- DevOps combines software development (Dev) and IT operations (Ops)
- Emphasizes collaboration, automation, and monitoring
- Key goals: shorter development cycles, increased deployment frequency, more dependable releases

---

## C. Continuous Integration (CI)
- Automatically builds and tests code on every commit
- Tools: GitHub Actions, AWS CodeBuild, Jenkins
- Benefits: fast feedback loop, integration assurance, early bug detection

---

## D. Continuous Delivery (CD)
- Automates delivery of applications to environments (e.g., staging, prod)
- Enables consistent deployments through pipelines
- Tools: AWS CodeDeploy, GitLab CI, Spinnaker

---

## E. Infrastructure as Code (IaC)
- Declaratively defines infrastructure using code
- Tools: AWS CloudFormation, Terraform, Pulumi
- Version control, repeatability, audit trails

---

## F. Deployment Strategies
- Rolling deployment
- Blue/green deployment
- Canary releases
- Feature flags and toggles

---

## G. Monitoring and Observability
- Metrics: CloudWatch, Prometheus
- Logs: CloudWatch Logs, ELK Stack
- Tracing: AWS X-Ray, OpenTelemetry
- Alerting: SNS, PagerDuty, Slack integration

---

## H. Security and Compliance
- Secrets management: AWS Secrets Manager, HashiCorp Vault
- IAM policies and least-privilege access
- Automated compliance checks: AWS Config, Security Hub

---

## I. Use Cases
- CI/CD for serverless apps using GitHub Actions + Lambda
- DevOps pipeline with ECS + Terraform + CloudWatch
- Canary deployment for high-traffic web apps

---

## J. Interview Tips
- Compare CI vs. CD, and discuss pipeline design
- Explain a rollback scenario and how to mitigate failure
- Know IaC tool differences and use cases
- Discuss monitoring setup and error alerting practices

</details>


---

<details> <summary><strong> 6. ETL (Extract, Transform, Load) </strong></summary>

## **Acronyms**:  
- ETL – Extract, Transform, Load  
- DMS – Database Migration Service
- YAML - YAML Ain't Markup Language
- IaC - Infrastructure as Code
- VCS - Version Control System

## A. Introduction
ETL refers to the data integration process where data is extracted from source systems, transformed into the required format, and loaded into a target system such as a data warehouse or lake.

---

## B. Extract
- Pull data from various sources: databases, APIs, flat files, logs
- Can be batch or real-time extraction
- AWS services: AWS Glue, AWS Data Pipeline, Amazon Kinesis (for streams)

---

## C. Transform
- Clean, enrich, and apply business rules to the data
- Tools: AWS Glue (PySpark), Lambda, EMR (Spark), Step Functions
- Operations: filtering, joining, mapping, aggregation

---

## D. Load
- Move processed data to target systems: S3, Redshift, RDS, DynamoDB
- Choose batch or stream-based loading
- Optimize for performance and cost (e.g., parallel loads)

---

## E. Orchestration
- Scheduling and chaining of ETL jobs
- AWS Glue Workflows, Step Functions, Apache Airflow (MWAA)
- Supports retries, logging, and notifications

---

## F. Schema and Metadata Management
- Use AWS Glue Data Catalog to store metadata
- Schema evolution and version control
- Enables discovery and reuse of datasets

---

## G. Monitoring and Logging
- Monitor jobs with AWS Glue console and CloudWatch
- Error handling, retries, and alerting via SNS or EventBridge
- Logging with CloudWatch Logs or S3

---

## H. Security and Access Control
- IAM roles and policies for ETL services
- Encryption at rest (KMS) and in transit (TLS)
- Fine-grained access control using Lake Formation

---

## I. Use Cases
- Data lake ingestion from transactional systems
- Daily batch loads into Redshift for reporting
- Streaming clickstream data into S3 and Athena
- Consolidating data from multiple sources into a single store

---

## J. Interview Tips
- Describe ETL vs. ELT and when to use each
- Draw a real-world ETL pipeline (e.g., Glue + S3 + Redshift)
- Explain orchestration and failure handling
- Understand trade-offs between batch and stream processing

---

</details>

---

<details> <summary><strong> 7. Big Data & Analytics </strong></summary>


## **Acronyms**:  
- EMR – Elastic MapReduce  
- KDA – Kinesis Data Analytics
- HDFS - Hadoop Distributed File System
- YARN - Yet Another Resource Negotiator (resource manager in Hadoop)
- Hive - Data warehouse infrastructure built on Hadoop
- Impala - Massively parallel processing SQL engine for Hadoop
- ELK Stack - Elasticsearch, Logstash, Kibana
- BI - Business Intelligence
- DWH - Data Warehouse
- ML - Machine Learning
- Spark - Apache Spark (big data processing framework)
- Kinesis - AWS streaming data platform
- Kafka - Distributed event streaming platform
  
## A. Introduction
Big data and analytics involve collecting, processing, analyzing, and visualizing massive volumes of structured and unstructured data to derive insights and support decision-making.

---

## B. Big Data Characteristics (The 5 Vs)
- **Volume**: Large amounts of data
- **Velocity**: Fast data generation and processing
- **Variety**: Structured, semi-structured, unstructured
- **Veracity**: Uncertainty and quality of data
- **Value**: Extracting meaningful information

---

## C. Data Lake vs. Data Warehouse
- **Data Lake**: Stores raw data in native format (e.g., Amazon S3)
- **Data Warehouse**: Structured, optimized for queries (e.g., Redshift)
- Combine both in a modern data architecture

---

## D. Data Ingestion
- Real-time: Amazon Kinesis, Kafka
- Batch: AWS Glue, Data Pipeline
- APIs, IoT, logs, and external data sources

---

## E. Data Processing and ETL
- AWS Glue, EMR (Hadoop/Spark), Lambda
- PySpark/Scala for big data transformations
- Streaming with Kinesis Data Analytics or Flink

---

## F. Analytics and Query Services
- **Amazon Athena**: Serverless querying over S3
- **Amazon Redshift**: Petabyte-scale data warehouse
- **QuickSight**: Business intelligence dashboards
- **OpenSearch**: Full-text search and analytics

---

## G. Machine Learning Integration
- Amazon SageMaker for training and inference
- Redshift ML for SQL-based model execution
- Integrate with data pipelines for real-time ML

---

## H. Security and Governance
- AWS Lake Formation for access control
- IAM, KMS for permissions and encryption
- Data classification and auditing with Macie and CloudTrail

---

## I. Use Cases
- Customer behavior analysis
- Real-time fraud detection
- IoT telemetry analytics
- Marketing campaign performance
- Operational analytics for applications

---

## J. Interview Tips
- Describe data lake vs. warehouse trade-offs
- Explain real-time vs. batch pipelines
- Discuss analytics stack (Athena, Redshift, QuickSight)
- Talk through a use case and sketch data flow architecture

---


</details>


---

<details> <summary><strong> 8. Security & Administration </strong></summary>

 ## **Acronyms**:  
- IAM – Identity and Access Management  
- KMS – Key Management Service
- SG - Security Group - Stateful firewall for EC2, Lambda, RDS
- NACL - Network ACL - Stateless, subnet-level firewall
- WAF - Web Application Firewall - Protects HTTP apps from common exploits (SQLi, XSS)
- TLS/SSL - Transport Layer Security / Secure Socket Layer
- SSO - Single Sign-On
- SAML - Security Assertion Markup Language
- OIDC - OpenID Connect
- KMS - Key Management Service
- HSM - Hardware Security Module
- STS - Security Token Service
- WAF - Web Application Firewall
- DDOS - Distributed Denial of Service
- SIEM - Security Information and Event Management
- CMK - Customer Master Key
- FIPS - Federal Information Processing Standards

## A. Introduction
Security and administration in the cloud focus on protecting data, managing user access, and ensuring compliance through identity, monitoring, and governance practices.

---

## B. Identity and Access Management (IAM)
- Centralized control of AWS accounts
- Users, groups, roles, and policies
- Use least-privilege access and MFA (multi-factor authentication)
- IAM roles for cross-service access and EC2 instance profiles

---

## C. Encryption
- **At rest**: AWS KMS, SSE-S3, SSE-KMS, client-side encryption
- **In transit**: TLS/SSL for encrypted communication
- Use envelope encryption for layered security
- Key rotation and access control policies

---

## D. Networking Security
- VPC security groups (stateful) and NACLs (stateless)
- VPN, Direct Connect, PrivateLink
- Subnet design and route table restrictions
- VPC endpoints for secure S3/DynamoDB access

---

## E. Data Protection
- Backup and snapshot policies (e.g., EBS, RDS)
- Versioning and MFA delete in S3
- Cross-region replication for disaster recovery
- Object Lock for write-once-read-many (WORM)

---

## F. Monitoring and Auditing
- AWS CloudTrail: logs API calls and account activity
- Amazon CloudWatch: collects logs and metrics
- AWS Config: tracks configuration changes
- GuardDuty: intelligent threat detection

---

## G. Compliance and Governance
- AWS Artifact for audit reports and certifications
- AWS Organizations and SCPs (Service Control Policies)
- Config Rules and Conformance Packs
- Control Tower for landing zone setup

---

## H. Secrets and Credentials Management
- AWS Secrets Manager: rotates, manages, and retrieves secrets
- AWS Systems Manager Parameter Store
- Avoid hardcoding credentials in code or containers

---

## I. Use Cases
- Enforcing least privilege for cross-account access
- Securing data pipelines and storage with encryption
- Auditing changes for compliance reporting
- Managing secrets for Lambda and ECS workloads

---

## J. Interview Tips
- Explain IAM concepts and policy evaluation logic
- Describe how to secure VPC endpoints and S3 buckets
- Discuss centralized logging and compliance tools
- Walk through access control for a multi-service architecture

---


</details>


---

<details> <summary><strong> 9. Monitoring & Troubleshooting</strong></summary>

**Acronyms**:  
- SNS – Simple Notification Service  
- X-Ray – AWS distributed tracing tool
- SQS - Simple Queue Service
- SIEM - Security Information and Event Management
- VPC - Virtual Private Cloud

## A. Introduction
Monitoring and troubleshooting ensure the health, availability, and performance of cloud infrastructure and applications. Effective observability helps teams detect, diagnose, and resolve issues quickly.

---

## B. Metrics and Logs
- **Amazon CloudWatch Metrics**: Tracks performance (CPU, memory, latency, etc.)
- **CloudWatch Logs**: Captures logs from AWS services and custom applications
- **Custom Metrics**: Push app-specific metrics via CloudWatch agent or SDK

---

## C. Dashboards and Alarms
- CloudWatch Dashboards for real-time visual insights
- Alarms for threshold breaches (e.g., CPU > 80%)
- Integration with SNS for alerts via email, SMS, or Lambda

---

## D. Tracing and Observability
- **AWS X-Ray**: Distributed tracing across microservices
- **OpenTelemetry**: Open standard for instrumentation
- Helps identify bottlenecks and latency issues in complex flows

---

## E. Log Aggregation and Analysis
- Centralized logging with CloudWatch Logs or ELK Stack
- Search and analyze logs using Log Insights or Kibana
- Set retention policies and export to S3 for long-term storage

---

## F. Monitoring Best Practices
- Monitor all three pillars: metrics, logs, traces
- Tag resources for filtered views and cost allocation
- Use anomaly detection for dynamic thresholds

---

## G. Cost and Usage Monitoring
- AWS Cost Explorer and Budgets for spend tracking
- CloudWatch Contributor Insights to identify high-traffic sources
- Set alarms for usage spikes to prevent cost overruns

---

## H. Health Checks and Auto Recovery
- EC2 Status Checks (system and instance)
- ELB Health Checks for traffic routing
- Auto Recovery for failed instances and services

---

## I. Use Cases
- Debugging memory leaks in Lambda functions
- Monitoring API latency spikes with CloudWatch and X-Ray
- Proactive alerting for database connection errors
- Anomaly detection for sudden traffic surges

---

## J. Interview Tips
- Describe how to set up monitoring for a serverless app
- Discuss trade-offs in log storage and retention
- Explain metrics vs. traces vs. logs
- Sketch a monitoring and alerting architecture

---

</details>

 
---

<details> <summary><strong> 10. Cost Optimization & FinOps </strong></summary>

##  **Acronyms**:  
- RI – Reserved Instance  
- CUR – Cost and Usage Report
- FinOps - Financial Operations
- SCP - Service Control Policy
- ASG - Auto Scaling Group
- GPU - Graphics Processing Unit

## A. Introduction
FinOps (Financial Operations) and cost optimization help organizations manage cloud spend effectively while maintaining performance, scalability, and flexibility.

---

## B. Cost Visibility and Monitoring
- **AWS Cost Explorer**: Visualize usage patterns and trends
- **AWS Budgets**: Set custom alerts for cost and usage
- **Cost and Usage Reports (CUR)**: Detailed billing data
- Tag resources for cost allocation and analysis

---

## C. Pricing Models
- **On-Demand**: Pay for compute by the second/hour
- **Reserved Instances (RIs)**: Commit to 1–3 years for discounts
- **Savings Plans**: Flexible, usage-based discounts
- **Spot Instances**: Bid for unused capacity with up to 90% savings

---

## D. Rightsizing and Scaling
- Identify underutilized resources (e.g., EC2, RDS)
- Use Compute Optimizer or Trusted Advisor for recommendations
- Auto Scaling and serverless architectures help match supply to demand

---

## E. Storage Optimization
- Use S3 lifecycle policies to transition data to cheaper tiers
- Enable Intelligent-Tiering or Glacier for infrequently accessed data
- Archive logs and backups with cost-effective retention policies

---

## F. Reserved Capacity and Commitments
- Purchase RIs and Savings Plans for steady-state usage
- Use Convertible RIs for flexibility
- Monitor utilization to adjust commitments over time

---

## G. Cost Allocation and Chargeback
- Implement cost allocation tags (e.g., environment, team, project)
- Use AWS Organizations for consolidated billing and budgeting
- Generate chargeback/showback reports for internal accountability

---

## H. Governance and Automation
- Set Service Control Policies (SCPs) to enforce spending limits
- Use automation for start/stop of dev/test instances
- Integrate FinOps into CI/CD workflows

---

## I. Use Cases
- Automatically shut down idle dev instances overnight
- Use Spot Instances for large-scale batch jobs
- Configure budget alerts and dashboards for business units
- Optimize S3 storage class transitions based on access patterns

---

## J. Interview Tips
- Explain how to reduce cloud bills without sacrificing performance
- Compare RIs, Spot, and Savings Plans
- Describe tagging strategies for cost tracking
- Share examples of cost-optimization wins

---


</details>

---

## Capstone-style project documentation

See the [capstone dossier](docs/capstone/README.md) for the project question, evidence, requirements, architecture diagram, ethical and sustainability considerations, illustrative code, evaluation plan and reflection. This is a documentation framework; it does not imply course approval or validated deployment.
