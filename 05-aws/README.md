# Amazon Web Services (AWS)

Full AWS notes in my own words, in the order of the [GeeksforGeeks AWS tutorial](https://www.geeksforgeeks.org/devops/aws-tutorial/). Facts were checked against the AWS documentation in December 2026.

> **How far these are tested:** CLI commands were checked offline for valid commands, options and parameters. Nothing was run in a real AWS account. Many labs create **billable** resources, so always do the clean-up step.

Short on time? Read [`notes.md`](notes.md), the whole of AWS on one page.

## Deep dives

| Topic | File | In one line |
|---|---|---|
| ECS | [`ecs.md`](ecs.md) | Run and scale Docker containers without managing Kubernetes |
| RDS | [`rds.md`](rds.md) | Managed relational databases: backups, failover and patching done by AWS |

The two examples join up: the ECS app connects to the RDS database.

## Sections

| # | Section | What you learn | Quick view |
|---|---|---|---|
| 01 | [Getting started with AWS](01-getting-started/README.md) | Accounts, the free plan, the console and the CLI | [notes](01-getting-started/notes.md) |
| 02 | [IAM: securing your account](02-iam/README.md) | Who may do what, without long-term keys | [notes](02-iam/notes.md) |
| 03 | [Amazon EC2](03-ec2/README.md) | Virtual servers, prices and images | [notes](03-ec2/notes.md) |
| 04 | [AWS Elastic Beanstalk](04-elastic-beanstalk/README.md) | Hand over code, get a running app | [notes](04-elastic-beanstalk/notes.md) |
| 05 | [Lambda and containers](05-lambda-and-containers/README.md) | Functions, and containers with ECS, EKS and ECR | [notes](05-lambda-and-containers/notes.md) |
| 06 | [Amazon S3](06-s3/README.md) | Object storage, classes, lifecycle, security | [notes](06-s3/notes.md) |
| 07 | [AWS storage and content delivery](07-storage-and-delivery/README.md) | Disks, shared folders, archives, disaster recovery, CDN | [notes](07-storage-and-delivery/notes.md) |
| 08 | [Application services](08-application-services/README.md) | Queues, topics, events, APIs, streams, workflows | [notes](08-application-services/notes.md) |
| 09 | [Databases](09-databases/README.md) | DynamoDB, Aurora, RDS, Redshift, ElastiCache | [notes](09-databases/notes.md) |
| 10 | [VPC and networking](10-vpc-and-networking/README.md) | VPC, Auto Scaling, load balancers, DNS, CloudFormation | [notes](10-vpc-and-networking/notes.md) |
| 11 | [AWS billing and management](11-billing/README.md) | See, limit and cut the bill | [notes](11-billing/notes.md) |
| 12 | [Machine learning and IoT](12-machine-learning-and-iot/README.md) | SageMaker AI, Bedrock and IoT Core | [notes](12-machine-learning-and-iot/notes.md) |
| 13 | [Monitoring](13-monitoring/README.md) | Metrics, logs, audit trail and Bash scripts | [notes](13-monitoring/notes.md) |
| 14 | [AWS interview questions and certification](14-interview-and-certification/README.md) | 50 questions, 12 scenarios and the exam path | [notes](14-interview-and-certification/notes.md) |

## All topics

### 01. Getting started with AWS

- [Cloud and AWS basics (my addition)](01-getting-started/01-cloud-and-aws-basics.md)
- [Setting up a Free Tier account](01-getting-started/02-free-tier-account.md)
- [Setting up an AWS account for a business](01-getting-started/03-business-account.md)
- [AWS Management Console](01-getting-started/04-management-console.md)
- [AWS Command Line Interface (CLI)](01-getting-started/05-aws-cli.md)

### 02. IAM: securing your account

- [IAM: users, groups, roles and policies](02-iam/01-iam.md)
- [SAML federation and IAM Identity Center](02-iam/02-saml-and-identity-center.md)
- [IAM roles for EC2](02-iam/03-iam-roles-for-ec2.md)
- [Denying access to EC2 and EBS with policies](02-iam/04-deny-access-ec2-ebs.md)
- [MFA: multi-factor authentication](02-iam/05-mfa.md)

### 03. Amazon EC2

- [What is EC2?](03-ec2/01-what-is-ec2.md)
- [Creating and managing an EC2 instance](03-ec2/02-create-and-manage-an-instance.md)
- [EC2 instance types](03-ec2/03-instance-types.md)
- [EC2 pricing](03-ec2/04-pricing.md)
- [EC2 Spot Instances](03-ec2/05-spot-instances.md)
- [Connecting to Linux and Windows instances](03-ec2/06-connect-to-instances.md)
- [Amazon Machine Images (AMI)](03-ec2/07-amazon-machine-images.md)
- [Creating and managing your own AMIs](03-ec2/08-create-and-manage-amis.md)

### 04. AWS Elastic Beanstalk

- [What is Elastic Beanstalk?](04-elastic-beanstalk/01-what-is-elastic-beanstalk.md)
- [Launching an application on Elastic Beanstalk](04-elastic-beanstalk/02-launch-an-application.md)
- [Health, and replacing unhealthy instances](04-elastic-beanstalk/03-health-and-replacing-instances.md)
- [Adding a security group (.ebextensions and option settings)](04-elastic-beanstalk/04-security-groups-and-configuration.md)

### 05. Lambda and containers

- [AWS Lambda](05-lambda-and-containers/01-aws-lambda.md)
- [Create a Lambda function](05-lambda-and-containers/02-create-a-lambda-function.md)
- [Insert data into DynamoDB from Lambda](05-lambda-and-containers/03-insert-data-into-dynamodb.md)
- [Amazon ECS in brief](05-lambda-and-containers/04-amazon-ecs.md)
- [Amazon EKS](05-lambda-and-containers/05-amazon-eks.md)
- [Amazon ECR](05-lambda-and-containers/06-amazon-ecr.md)

### 06. Amazon S3

- [What is Amazon S3?](06-s3/01-what-is-s3.md)
- [Create a bucket and work with it](06-s3/02-create-and-use-a-bucket.md)
- [S3 storage classes](06-s3/03-storage-classes.md)
- [S3 lifecycle management](06-s3/04-lifecycle-management.md)
- [S3 security and common errors (my addition)](06-s3/05-s3-security-and-common-errors.md)

### 07. AWS storage and content delivery

- [Amazon EBS](07-storage-and-delivery/01-ebs.md)
- [Attach an EBS volume to EC2](07-storage-and-delivery/02-attach-ebs-volume.md)
- [EBS snapshots](07-storage-and-delivery/03-ebs-snapshots.md)
- [Amazon EFS](07-storage-and-delivery/04-efs.md)
- [EBS vs EFS, S3 vs EBS (with instance store and FSx)](07-storage-and-delivery/05-choosing-storage.md)
- [S3 Glacier](07-storage-and-delivery/06-s3-glacier.md)
- [Disaster recovery strategies](07-storage-and-delivery/07-disaster-recovery.md)
- [Amazon CloudFront](07-storage-and-delivery/08-cloudfront.md)
- [CloudFront distribution for a private S3 bucket](07-storage-and-delivery/09-cloudfront-for-private-s3.md)
- [Snowball and the Snow family (closed)](07-storage-and-delivery/10-snow-family.md)
- [Storage Gateway](07-storage-and-delivery/11-storage-gateway.md)

### 08. Application services

- [Amazon SQS](08-application-services/01-sqs.md)
- [Amazon SNS](08-application-services/02-sns.md)
- [SNS with the AWS CLI](08-application-services/03-sns-with-the-cli.md)
- [S3 event notifications to SNS](08-application-services/04-s3-notifications-to-sns.md)
- [Amazon SWF](08-application-services/05-swf.md)
- [Elastic Transcoder and MediaConvert](08-application-services/06-elastic-transcoder.md)
- [API Gateway](08-application-services/07-api-gateway.md)
- [Amazon Kinesis](08-application-services/08-kinesis.md)
- [EventBridge (my addition)](08-application-services/09-eventbridge.md)
- [Step Functions (my addition)](08-application-services/10-step-functions.md)

### 09. Databases

- [Relational and non-relational databases on AWS](09-databases/01-relational-vs-non-relational.md)
- [DynamoDB introduction](09-databases/02-dynamodb-introduction.md)
- [Working with DynamoDB tables](09-databases/03-working-with-dynamodb-tables.md)
- [NoSQL Workbench](09-databases/04-nosql-workbench.md)
- [DynamoDB backups](09-databases/05-dynamodb-backups.md)
- [Amazon Aurora](09-databases/06-amazon-aurora.md)
- [RDS overview and creating an instance](09-databases/07-rds-overview-and-creating-an-instance.md)
- [RDS backups](09-databases/08-rds-backups.md)
- [RDS vs Aurora](09-databases/09-rds-vs-aurora.md)
- [Amazon Redshift](09-databases/10-amazon-redshift.md)
- [Amazon ElastiCache (my addition)](09-databases/11-amazon-elasticache.md)

### 10. VPC and networking

- [What is a VPC, and CIDR basics](10-vpc-and-networking/01-what-is-a-vpc.md)
- [Creating a custom VPC](10-vpc-and-networking/02-create-a-custom-vpc.md)
- [VPC networking components: ENI, Elastic IP, endpoints, flow logs](10-vpc-and-networking/03-vpc-components.md)
- [Security in a VPC, security group vs network ACL](10-vpc-and-networking/04-security-in-a-vpc.md)
- [VPC peering and Transit Gateway](10-vpc-and-networking/05-vpc-peering-and-transit-gateway.md)
- [Bastion hosts and reaching a private EC2 instance](10-vpc-and-networking/06-bastion-and-private-access.md)
- [Scaling EC2: how Auto Scaling works](10-vpc-and-networking/07-ec2-auto-scaling.md)
- [Creating an Auto Scaling group](10-vpc-and-networking/08-create-an-auto-scaling-group.md)
- [Amazon Lightsail](10-vpc-and-networking/09-lightsail.md)
- [AWS CloudFormation](10-vpc-and-networking/10-cloudformation.md)
- [DNS basics](10-vpc-and-networking/11-dns-basics.md)
- [Amazon Route 53](10-vpc-and-networking/12-route-53.md)
- [Load balancers: ALB, NLB, GWLB](10-vpc-and-networking/13-load-balancers.md)
- [Creating an Application Load Balancer with HTTPS](10-vpc-and-networking/14-create-an-alb.md)

### 11. AWS billing and management

- [Cost Explorer and cost management](11-billing/01-cost-explorer.md)
- [AWS Budgets](11-billing/02-aws-budgets.md)
- [Cost and usage reports: Data Exports and CUR 2.0](11-billing/03-cost-and-usage-reports.md)
- [Cost-saving checklist (my addition)](11-billing/04-cost-saving-checklist.md)

### 12. Machine learning and IoT

- [Amazon SageMaker AI](12-machine-learning-and-iot/01-sagemaker-ai.md)
- [Custom UI with SageMaker](12-machine-learning-and-iot/02-custom-ui-with-sagemaker.md)
- [AWS IoT services](12-machine-learning-and-iot/03-iot-services.md)
- [Amazon Bedrock: a short orientation (my addition)](12-machine-learning-and-iot/04-amazon-bedrock.md)

### 13. Monitoring

- [CloudWatch: metrics, alarms and dashboards](13-monitoring/01-cloudwatch-metrics-alarms-dashboards.md)
- [CloudWatch Logs and the agent](13-monitoring/02-cloudwatch-logs-and-agent.md)
- [CloudWatch Synthetics](13-monitoring/03-cloudwatch-synthetics.md)
- [CloudWatch vs CloudTrail](13-monitoring/04-cloudwatch-vs-cloudtrail.md)
- [Bash scripting for operations](13-monitoring/05-bash-scripting.md)

### 14. AWS interview questions and certification

- [50 AWS interview questions with answers](14-interview-and-certification/01-interview-questions.md)
- [Scenario questions](14-interview-and-certification/02-scenario-questions.md)
- [AWS certification path](14-interview-and-certification/03-certification-path.md)
- [Career notes](14-interview-and-certification/04-career-notes.md)
