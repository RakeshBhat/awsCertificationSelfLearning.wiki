For AWS Certified Solutions Architect - Associate Certification, the following topics are mentioned:
The Solutions Architect – Associate Learning Path focuses on 4 different domains, each carrying a percentage weighting in the exam:
1. Design Resilient Architectures (30%)
2. Design High-Performing Architectures (28%)
3. Design Secure Applications and Architectures (24%)
4. Design Cost-Optimized Architectures (18%)

# Domain 1: Design Secure Architectures
## Task Statement 1: Design secure access to AWS resources.
### Knowledge of:
1. - [ ] Access controls and management across multiple accounts
2. - [ ] AWS federated access and identity services, for example: 
   - AWS Identity and Access Management [IAM]
   - AWS Single Sign-On [AWS SSO]
3. - [ ] AWS global infrastructure for example, 
   - Availability Zones
   - AWS Regions
4. - [ ] AWS security best practices, for example
   - the principle of least privilege
5. - [ ] The AWS shared responsibility model
### Skills in:
1. - [ ] Applying AWS security best practices to IAM users and root users (for example, multi-factorauthentication [MFA])
2. - [ ] Designing a flexible authorization model that includes IAM users, groups, roles, and policies
3. - [ ] Designing a role-based access control strategy (for example, AWS Security Token Service [AWSSTS], role switching, cross-account access)
4. - [ ] Designing a security strategy for multiple AWS accounts (for example, AWS Control Tower,service control policies [SCPs])
5. - [ ] Determining the appropriate use of resource policies for AWS services
6. - [ ] Determining when to federate a directory service with IAM roles
## Task Statement 2: Design secure workloads and applications.
### Knowledge of:
1. - [ ] Application configuration and credentials security
2. - [ ] AWS service endpoints
3. - [ ] Control ports, protocols, and network traffic on AWS
4. - [ ] Secure application access
5. - [ ] Security services with appropriate use cases (for example, Amazon Cognito, Amazon GuardDuty, Amazon Macie)
6. - [ ] Threat vectors external to AWS (for example, DDoS, SQL injection)
### Skills in:
1. - [ ] Designing VPC architectures with security components (for example, security groups, routetables, network ACLs, NAT gateways)
2. - [ ] Determining network segmentation strategies (for example, using public subnets and privatesubnets)
3. - [ ] Integrating AWS services to secure applications (for example, AWS Shield, AWS WAF, AWSSSO, AWS Secrets Manager)
4. - [ ] Securing external network connections to and from the AWS Cloud (for example, VPN, AWSDirect Connect)
## Task Statement 3: Determine appropriate data security controls.
### Knowledge of:
1. - [ ] Data access and governance
2. - [ ] Data recovery
3. - [ ] Data retention and classification
4. - [ ] Encryption and appropriate key management
### Skills in:
1. - [ ] Aligning AWS technologies to meet compliance requirements
2. - [ ] Encrypting data at rest (for example, AWS Key Management Service [AWS KMS])
3. - [ ] Encrypting data in transit (for example, AWS Certificate Manager [ACM] using TLS)
4. - [ ] Implementing access policies for encryption keys
5. - [ ] Implementing data backups and replications
6. - [ ] Implementing policies for data access, lifecycle, and protection
7. - [ ] Rotating encryption keys and renewing certificates

***
# Domain 2: Design Resilient Architectures
## Task Statement 1: Design scalable and loosely coupled architectures.
### Knowledge of:
1. - [ ] API creation and management (for example, Amazon API Gateway, REST API)
2. - [ ] AWS managed services with appropriate use cases (for example, AWS Transfer Family, AmazonSimple Queue Service [Amazon SQS], Secrets Manager)
3. - [ ] Caching strategies
4. - [ ] Design principles for microservices (for example, stateless workloads compared with stateful workloads)
5. - [ ] Event-driven architectures
6. - [ ] Horizontal scaling and vertical scaling
7. - [ ] How to appropriately use edge accelerators (for example, content delivery network [CDN])
8. - [ ] How to migrate applications into containers
9. - [ ] Load balancing concepts (for example, Application Load Balancer)
10. - [ ] Multi-tier architectures
11. - [ ] Queuing and messaging concepts (for example, publish/subscribe)
12. - [ ] Serverless technologies and patterns (for example, AWS Fargate, AWS Lambda)
13. - [ ] Storage types with associated characteristics (for example, object, file, block)
14. - [ ] The orchestration of containers for example:
    - Amazon Elastic Container Service [Amazon ECS]
    - Amazon Elastic Kubernetes Service [Amazon EKS]
15. - [ ] When to use read replicas
16. - [ ] Workflow orchestration (for example, AWS Step Functions)
### Skills in:
1. - [ ] Designing event-driven, microservice, and/or multi-tier architectures based on requirements
2. - [ ] Determining scaling strategies for components used in an architecture design
3. - [ ] Determining the AWS services required to achieve loose coupling based on requirements
4. - [ ] Determining when to use containers
5. - [ ] Determining when to use serverless technologies and patterns
6. - [ ] Recommending appropriate compute, storage, networking, and database technologies based on requirements
7. - [ ] Using purpose-built AWS services for workloads
Task Statement 2: Design highly available and/or fault-tolerant architectures.
### Knowledge of:
1. - [ ] AWS global infrastructure (for example, Availability Zones, AWS Regions, Amazon Route 53)
2. - [ ] AWS managed services with appropriate use cases (for example, Amazon Comprehend,Amazon Polly)
3. - [ ] Basic networking concepts (for example, route tables)
4. - [ ] Disaster recovery (DR) strategies for example:
         - backup and restore
         - pilot light
         - warm standby
         - active-active failover
         - recovery point objective [RPO]
         - recovery time objective [RTO])
5. - [ ] Distributed design patterns
6. - [ ] Failover strategies
7. - [ ] Immutable infrastructure
8. - [ ] Load balancing concepts, for example:
         - Application Load Balancer
9. - [ ] Proxy concepts, for example: 
         - Amazon RDS Proxy
10. - [ ] Service quotas and throttling (for example, how to configure the service quotas for a workload in a standby environment)
11. - [ ] Storage options and characteristics (for example, durability, replication)
12. - [ ] Workload visibility (for example, AWS X-Ray)
### Skills in:
1. - [ ] Determining automation strategies to ensure infrastructure integrity
2. - [ ] Determining the AWS services required to provide a highly available and/or fault-tolerant architecture across AWS Regions or Availability Zones
3. - [ ] Identifying metrics based on business requirements to deliver a highly available solution
4. - [ ] Implementing designs to mitigate single points of failure
5. - [ ] Implementing strategies to ensure the durability and availability of data (for example, backups)
6. - [ ] Selecting an appropriate DR strategy to meet business requirements
7. - [ ] Using AWS services that improve the reliability of legacy applications and applications not built for the cloud (for example, when application changes are not possible)
8. - [ ] Using purpose-built AWS services for workloads

***
# Domain 3: Design High-Performing Architectures
## Task Statement 1: Determine high-performing and/or scalable storage solutions.
### Knowledge of:
1. - [ ] Hybrid storage solutions to meet business requirements
2. - [ ] Storage services with appropriate use cases, for example:
         - Amazon S3
         - Amazon Elastic File System [Amazon EFS]
         - Amazon Elastic Block Store [Amazon EBS])
3. - [ ] Storage types with associated characteristics (for example, object, file, block)
### Skills in:
1. - [ ] Determining storage services and configurations that meet performance demands
2. - [ ] Determining storage services that can scale to accommodate future needs
## Task Statement 2: Design high-performing and elastic compute solutions.
### Knowledge of:
1. - [ ] AWS compute services with appropriate use cases, for example:
         - AWS Batch
         - Amazon EMR
         - Fargate
2. - [ ] Distributed computing concepts supported by AWS global infrastructure and edge services
3. - [ ] Queuing and messaging concepts (for example, publish/subscribe)
4. - [ ] Scalability capabilities with appropriate use cases, for example:
         - Amazon EC2 Auto Scaling
         - AWS Auto Scaling
5. - [ ] Serverless technologies and patterns (for example, Lambda, Fargate)
6. - [ ] The orchestration of containers, for example:
         - Amazon ECS
         - Amazon EKS
### Skills in:
1. - [ ] Decoupling workloads so that components can scale independently
2. - [ ] Identifying metrics and conditions to perform scaling actions
3. - [ ] Selecting the appropriate compute options and features (for example, EC2 instance types) to meet business requirements
4. - [ ] Selecting the appropriate resource type and size (for example, the amount of Lambda memory) to meet business requirements
## Task Statement 3: Determine high-performing database solutions.
### Knowledge of:
1. - [ ] AWS global infrastructure (for example, Availability Zones, AWS Regions)
2. - [ ] Caching strategies and services (for example, Amazon ElastiCache)
3. - [ ] Data access patterns (for example, read-intensive compared with write-intensive)
4. - [ ] Database capacity planning (for example, capacity units, instance types, Provisioned IOPS)
5. - [ ] Database connections and proxies
6. - [ ] Database engines with appropriate use cases (for example, heterogeneous migrations, homogeneous migrations)
7. - [ ] Database replication (for example, read replicas)
8. - [ ] Database types and services (for example, serverless, relational compared with non-relational,in-memory)
### Skills in:
1. - [ ] Configuring read replicas to meet business requirements
2. - [ ] Designing database architectures
3. - [ ] Determining an appropriate database engine (for example, MySQL compared with PostgreSQL)
4. - [ ] Determining an appropriate database type (for example, Amazon Aurora, Amazon DynamoDB)
5. - [ ] Integrating caching to meet business requirements
## Task Statement 4: Determine high-performing and/or scalable network architectures.
### Knowledge of:
1. - [ ] Edge networking services with appropriate use cases (for example, Amazon CloudFront, AWS Global Accelerator)
2. - [ ] How to design network architecture (for example, subnet tiers, routing, IP addressing)
3. - [ ] Load balancing concepts (for example, Application Load Balancer)
4. - [ ] Network connection options (for example, AWS VPN, Direct Connect, AWS PrivateLink)
### Skills in:
1. - [ ] Creating a network topology for various architectures (for example, global, hybrid, multi-tier)
2. - [ ] Determining network configurations that can scale to accommodate future needs
3. - [ ] Determining the appropriate placement of resources to meet business requirements
4. - [ ] Selecting the appropriate load balancing strategy
## Task Statement 5: Determine high-performing data ingestion and transformation solutions.
### Knowledge of:
1. - [ ] Data analytics and visualization services with appropriate use cases (for example, Amazon Athena, AWS Lake Formation, Amazon QuickSight)
2. - [ ] Data ingestion patterns (for example, frequency)
3. - [ ] Data transfer services with appropriate use cases (for example, AWS DataSync, AWS Storage Gateway)
4. - [ ] Data transformation services with appropriate use cases (for example, AWS Glue)
5. - [ ] Secure access to ingestion access points
6. - [ ] Sizes and speeds needed to meet business requirements
7. - [ ] Streaming data services with appropriate use cases (for example, Amazon Kinesis)
### Skills in:
1. - [ ] Building and securing data lakes
2. - [ ] Designing data streaming architectures
3. - [ ] Designing data transfer solutions
4. - [ ] Implementing visualization strategies
5. - [ ] Selecting appropriate compute options for data processing (for example, Amazon EMR)
6. - [ ] Selecting appropriate configurations for ingestion
7. - [ ] Transforming data between formats (for example, .csv to .parquet)

