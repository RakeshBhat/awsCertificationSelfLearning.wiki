For AWS Certified Solutions Architect - Associate Certification, the following topics are mentioned:
The Solutions Architect – Associate Learning Path focuses on 4 different domains, each carrying a percentage weighting in the exam:
1. Design Resilient Architectures (30%)
2. Design High-Performing Architectures (28%)
3. Design Secure Applications and Architectures (24%)
4. Design Cost-Optimized Architectures (18%)

# Domain 1: Design Secure Architectures
## Task Statement 1: Design secure access to AWS resources.
### Knowledge of:
1. Access controls and management across multiple accounts
2. AWS federated access and identity services, for example: 
   - AWS Identity and Access Management [IAM]
   - AWS Single Sign-On [AWS SSO]
3. AWS global infrastructure for example, 
   - Availability Zones
   - AWS Regions
4. AWS security best practices, for example
   - the principle of least privilege
5. The AWS shared responsibility model
### Skills in:
1. Applying AWS security best practices to IAM users and root users (for example, multi-factorauthentication [MFA])
2. Designing a flexible authorization model that includes IAM users, groups, roles, and policies
3. Designing a role-based access control strategy (for example, AWS Security Token Service [AWSSTS], role switching, cross-account access)
4 Designing a security strategy for multiple AWS accounts (for example, AWS Control Tower,service control policies [SCPs])
5. Determining the appropriate use of resource policies for AWS services
6. Determining when to federate a directory service with IAM roles
## Task Statement 2: Design secure workloads and applications.
### Knowledge of:
1. Application configuration and credentials security
2. AWS service endpoints
3. Control ports, protocols, and network traffic on AWS
4. Secure application access
5. Security services with appropriate use cases (for example, Amazon Cognito, Amazon GuardDuty, Amazon Macie)
6. Threat vectors external to AWS (for example, DDoS, SQL injection)
### Skills in:
1. Designing VPC architectures with security components (for example, security groups, routetables, network ACLs, NAT gateways)
2. Determining network segmentation strategies (for example, using public subnets and privatesubnets)
3. Integrating AWS services to secure applications (for example, AWS Shield, AWS WAF, AWSSSO, AWS Secrets Manager)
4. Securing external network connections to and from the AWS Cloud (for example, VPN, AWSDirect Connect)
## Task Statement 3: Determine appropriate data security controls.
### Knowledge of:
* Data access and governance
* Data recovery
* Data retention and classification
* Encryption and appropriate key management
### Skills in:
* Aligning AWS technologies to meet compliance requirements
* Encrypting data at rest (for example, AWS Key Management Service [AWS KMS])
* Encrypting data in transit (for example, AWS Certificate Manager [ACM] using TLS)
* Implementing access policies for encryption keys
* Implementing data backups and replications
* Implementing policies for data access, lifecycle, and protection
* Rotating encryption keys and renewing certificates

***
# Domain 2: Design Resilient Architectures
## Task Statement 1: Design scalable and loosely coupled architectures.
### Knowledge of:
* API creation and management (for example, Amazon API Gateway, REST API)
* AWS managed services with appropriate use cases (for example, AWS Transfer Family, AmazonSimple Queue Service [Amazon SQS], Secrets Manager)
 &check; Caching strategies
 &check; Design principles for microservices (for example, stateless workloads compared with stateful workloads)
 &check; Event-driven architectures
- [] Horizontal scaling and vertical scaling
- [] How to appropriately use edge accelerators (for example, content delivery network [CDN])
- [] How to migrate applications into containers
- [] Load balancing concepts (for example, Application Load Balancer)
- [] Multi-tier architectures
- [] Queuing and messaging concepts (for example, publish/subscribe)
- [] Serverless technologies and patterns (for example, AWS Fargate, AWS Lambda)
- [] Storage types with associated characteristics (for example, object, file, block)
- [] The orchestration of containers (for example, Amazon Elastic Container Service [Amazon ECS],
Amazon Elastic Kubernetes Service [Amazon EKS])
- [] When to use read replicas
- [] Workflow orchestration (for example, AWS Step Functions)
### Skills in:
- [] Designing event-driven, microservice, and/or multi-tier architectures based on requirements
- [] Determining scaling strategies for components used in an architecture design
- [] Determining the AWS services required to achieve loose coupling based on requirements
- [] Determining when to use containers
- [] Determining when to use serverless technologies and patterns
- [] Recommending appropriate compute, storage, networking, and database technologies based on requirements
- [] Using purpose-built AWS services for workloads
Task Statement 2: Design highly available and/or fault-tolerant architectures.
### Knowledge of:
- [] AWS global infrastructure (for example, Availability Zones, AWS Regions, Amazon Route 53)
- [] AWS managed services with appropriate use cases (for example, Amazon Comprehend,Amazon Polly)
- [] Basic networking concepts (for example, route tables)
- [] Disaster recovery (DR) strategies (for example, backup and restore, pilot light, warm standby, active-active failover, recovery point objective [RPO], recovery time objective [RTO])
- [] Distributed design patterns
- [] Failover strategies
- [] Immutable infrastructure
- [] Load balancing concepts (for example, Application Load Balancer)
- [] Proxy concepts (for example, Amazon RDS Proxy)
- [] Service quotas and throttling (for example, how to configure the service quotas for a workload in a standby environment)
- [] Storage options and characteristics (for example, durability, replication)
- [] Workload visibility (for example, AWS X-Ray)
### Skills in:
- [x] Determining automation strategies to ensure infrastructure integrity
- [x] Determining the AWS services required to provide a highly available and/or fault-tolerant architecture across AWS Regions or Availability Zones
- [x] Identifying metrics based on business requirements to deliver a highly available solution
- [x] Implementing designs to mitigate single points of failure
- [x] Implementing strategies to ensure the durability and availability of data (for example, backups)
- [] Selecting an appropriate DR strategy to meet business requirements
- [] Using AWS services that improve the reliability of legacy applications and applications not built for the cloud (for example, when application changes are not possible)
- [] Using purpose-built AWS services for workloads


