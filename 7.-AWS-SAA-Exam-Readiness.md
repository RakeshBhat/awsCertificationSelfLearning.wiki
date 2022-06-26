### #####################################
### AWS SAA - Exam Readiness
### #####################################

### 

### Keywords
- SAN / DAS / NAS
- Message Brokers
- FAQs
    - EC2
    - S3
    - ELB
    - EFS
    - CloudFront
    - CloudWatch
    - EC2 Auto Scaling


- SPOF (Single Point of Failure)
- Infrastructure-as-Code
    - Terraform
    - CloudFormation
- [AWS Well Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Database Caching](https://aws.amazon.com/caching/database-caching/)
- CDN --> Content Delivery Network

### AWS Storage Portfolio
- Object
    - S3 | Internet Accessible unlimited Storage
        - Storage classes
        - versioning
        - life-cycle policies
        - Cross-Region Replication
        - S3 Glacier
            - Retrieval Request
                - Expedited (1-5 minutes) $$$
                - Standard (3-5 Hours) $$
                - Bulk (upto 12 hours) $
        - S3 Access Control
            - ACLs
            - Bucket Policies
            - IAM Policies

- Block
    - EBS | Persistent Block Storage | SAN
        - SSD Based
        - HDD Based
    - Instance Store | Ephemeral Block Storage | DAS
- File/Network
    - EFS | Linux workloads | NFS 4.0, 4.1
    - FSx | Windows workloads | CIFS/NTFS, SMB

### Decoupling on AWS
- ELB
    - ALB
    - NLB
    - GLB
- SNS (Notifications)
    - Emails
    - Chat
    - SMS
- Message Brokers
    - SQS
    - Amazon MQ

### Infrastructure as Code on AWS
- CloudFormation
    - Templates
        - YAML
        - JSON
    - Stacks (Collection of Resources created using CloudFormation)
    - Stacksets
    - Change Sets
    - Drift Detection

- AWS CDK
- 

### Compute on AWS 
- Virtual Machines
    - EC2 instances
- Containers
    - ECS
    - EKS
    - ECR 
- Serverless
    - Lambda

### Databases on AWS
- Relational
    - RDS
      - DB Engines
          - Mariadb
          - MySQL
          - MSSQL
          - Oracle
          - PostgreSQL
          - Amazon Aurora
      - Features
          - Read Replicas
          - Multi-AZ
          - Snapshots
          - Automated Backups

- Non-relational
    - DynamoDB
    - DocumentDB (MongoDB compatible)
- Purpose Built databases
    - QLDB
    - Neptune
    - Timestream

https://aws.amazon.com/products/databases/

### Caching on AWS
- Web content Caching
    - CloudFront (Content Delivery Network)(https://aws.amazon.com/caching/cdn/)
- Database Caching
    - [ElastiCache](https://aws.amazon.com/elasticache/)
        - ElastiCache Engines
          - [Redis](https://aws.amazon.com/elasticache/redis/)
          - [Memcached](https://aws.amazon.com/elasticache/memcached/)


### Monitoring on AWS
- CloudWatch
- CloudTrail
- VPC FLow logs
- 

### Security on AWS

- Shared Responsibility Model
- Authentication and Authorization on AWS
    - IAM
        - Users
        - Groups
        - Policies
        - Roles
    - Congnito


### Networking on AWS
- [VPC](https://aws.amazon.com/vpc/)
  **Routing**
    - Subnets(https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html)
        - Public and private
    - Route Tables
    - Internet Gateway
    - NAT Gateway(https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
    - ENI (Elastic Network Interface)
    - Elastic IPs
  **Security**
    - Security Groups
    - NACLs

- [Hybrid Connectivity](https://aws.amazon.com/products/networking/hybrid-connectivity/)
    - [Hybrid Cloud](https://aws.amazon.com/hybrid/)
    - [Transit Gateway](https://aws.amazon.com/transit-gateway/)
    - VPC Endpoints
      - [Gateway Endpoints]
      - [Interface Endpoints]
      - [VPC Peering](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html)
      - [AWS PrivateLink]
    - Direct Connect
    - AWS Outpost
    - Route 53 resolver

### References

- https://aws.amazon.com/certification/
- https://aws.amazon.com/certification/certified-solutions-architect-associate/?ch=tile&tile=getstarted
- https://d1.awsstatic.com/training-and-certification/docs-sa-assoc/AWS-Certified-Solutions-Architect-Associate_Exam-Guide.pdf
- https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-volume-types.html
- https://aws.amazon.com/s3/storage-classes/
- https://aws.amazon.com/architecture/well-architected/
- https://docs.aws.amazon.com/wellarchitected/latest/framework/wellarchitected-framework.pdf#welcome
- https://aws.amazon.com/products/databases/
- https://d0.awsstatic.com/whitepapers/Security/AWS_Security_Whitepaper.pdf
- https://docs.aws.amazon.com/whitepapers/latest/how-aws-pricing-works/how-aws-pricing-works.pdf
- https://d1.awsstatic.com/training-and-certification/ramp-up_guides/Ramp-Up_Guide_Architect.pdf
- https://docs.aws.amazon.com/whitepapers/latest/introduction-aws-security/introduction-aws-security.pdf

### Blogs
- https://aws.amazon.com/blogs/architecture/choosing-your-vpc-endpoint-strategy-for-amazon-s3/

### Medium
- https://medium.com/aws-serverless-microservices-with-patterns-best/aws-lambda-best-practices-and-event-driven-architecture-d6b897d9c96e



