# AWS Cloud Engineering Guide

This guide covers the 10 major areas of AWS Cloud Engineering with expanded acronyms, deep summaries, and real-world use cases.

---

## 0. System Design & Architecture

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

---

## 1. Networking

**Acronyms**:  
- VPC – Virtual Private Cloud  
- AZ – Availability Zone  
- NAT – Network Address Translation  
- NACL – Network Access Control List  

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


---

## 2. Storage & Content Delivery

**Acronyms**:  
- S3 – Simple Storage Service  
- EBS – Elastic Block Store  
- EFS – Elastic File System  
- CDN – Content Delivery Network  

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

## J. Interview Tips
- Compare S3 vs. EBS vs. EFS
- Know storage class trade-offs and pricing
- Be prepared to draw CDN flows with CloudFront
- Understand data durability and availability SLAs

---

## 3. Compute

**Acronyms**:  
- EC2 – Elastic Compute Cloud  
- ASG – Auto Scaling Group  
- ECS – Elastic Container Service  

**Summary**:  
AWS compute services include EC2 for VMs, Lambda for serverless functions, and ECS for containers. Auto Scaling and load balancers ensure performance and resilience. Choose based on workload needs: EC2 for flexibility, Lambda for event-driven, and ECS for containers.

**Use Case**:  
Host a microservices API using Lambda and API Gateway with automatic scaling and no server management.

---

## 4. Databases & Caching

**Acronyms**:  
- RDS – Relational Database Service  
- NoSQL – Not Only SQL  

**Summary**:  
AWS provides relational databases (RDS, Aurora) and NoSQL options (DynamoDB). Use ElastiCache (Redis, Memcached) for fast data access. Aurora offers performance close to commercial DBs with open-source compatibility.

**Use Case**:  
Use DynamoDB for a serverless backend with ElastiCache to reduce read latency.

---

## 5. DevOps & CI/CD

**Acronyms**:  
- CI/CD – Continuous Integration/Continuous Deployment  

**Summary**:  
DevOps in AWS uses services like CodePipeline, CodeBuild, and third-party tools like GitHub Actions and Terraform. Implement blue/green or canary deployments to reduce risk.

**Use Case**:  
Automate app deployment from GitHub using CodePipeline and monitor each stage.

---

## 6. ETL (Extract, Transform, Load)

**Acronyms**:  
- ETL – Extract, Transform, Load  
- DMS – Database Migration Service  

**Summary**:  
AWS Glue and Data Pipeline allow for serverless ETL workflows. Use Glue Jobs, Crawlers, and Catalog to organize and transform data for analytics or ML.

**Use Case**:  
Nightly load employee data from Workday into Redshift via Glue with transformation logic.

---

## 7. Big Data & Analytics

**Acronyms**:  
- EMR – Elastic MapReduce  
- KDA – Kinesis Data Analytics  

**Summary**:  
Use Athena for ad hoc queries on S3, Redshift for warehouses, EMR for Hadoop/Spark clusters, and Kinesis for real-time streams. Combine with QuickSight for dashboards.

**Use Case**:  
Real-time sales dashboard using Kinesis + Lambda + QuickSight.

---

## 8. Security & Administration

**Acronyms**:  
- IAM – Identity and Access Management  
- KMS – Key Management Service  

**Summary**:  
IAM allows for granular control over AWS resources through users, groups, roles, and policies. KMS enables encryption for data security. AWS Config, GuardDuty, and CloudTrail provide governance, compliance, and threat detection.

**Use Case**:  
Secure serverless APIs with IAM roles and audit access using CloudTrail.

---

## 9. Monitoring & Troubleshooting

**Acronyms**:  
- SNS – Simple Notification Service  
- X-Ray – AWS distributed tracing tool  

**Summary**:  
Monitor infrastructure with CloudWatch metrics, logs, and alarms. Use X-Ray for debugging distributed applications. Combine with SNS for alerting. CloudWatch Logs Insights helps query logs in real time.

**Use Case**:  
Detect and alert on memory spikes in EC2 instances using CloudWatch and SNS.

---


## 10. Cost Optimization & FinOps

**Acronyms**:  
- RI – Reserved Instance  
- CUR – Cost and Usage Report  

**Summary**:  
Use tools like Cost Explorer and Budgets to manage and forecast spend. Save with RIs, Savings Plans, or Spot Instances. Tagging and CUR help attribute costs.

**Use Case**:  
Use Spot Instances for batch jobs and receive alerts if spending exceeds thresholds.
