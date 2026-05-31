# ☁️ AWS Engineering Lab

A comprehensive, hands-on knowledge base for mastering AWS services and configurations. This directory provides dual-method instruction for every topic: **AWS Console** walkthroughs for architectural understanding and **AWS CLI** commands for production automation.

---

## 🎯 Learning Philosophy

Every lab follows a consistent, three-step methodology:

1. **Console Path** - Visual step-by-step walkthroughs for understanding AWS architecture and UI navigation
2. **CLI Path** - Command-line automation snippets and scripts for production-grade implementation
3. **Verification** - Confirmation steps to validate your configuration is correct

This approach ensures you understand both the "what" (console UI) and the "how" (automation).

---

## 📚 Available Labs & Documentation

All labs are organized by complexity level and AWS service. Each lab includes both console and CLI instructions.

### 🟢 **Level 1: Foundations**
*Master core AWS resource management and security basics.*

| Service | Topics Covered | Documentation Files |
|:---|:---|:---|
| **EC2** | Keypairs, Security Groups, GP3 Volumes, Instance Types, Lifecycle, AMIs, Snapshots | `Create Key Pair`, `Create Security Group`, `Create EBS volume`, `EC2 configuration` |
| **IAM** | Users, Groups, Roles, Access Control Policies, Principal of Least Privilege | `IAM configuration` |
| **S3** | Buckets, Versioning, Access Control, Public/Private Configuration | `S3 configuration` |
| **VPC** | VPC Creation, Subnets, Elastic IPs, CIDR Blocks, IPv6, Route Tables | `VPC configuration`, `Create Subnet`, `Allocate Elastic IP` |
| **RDS** | Database Instances, Snapshots, Multi-AZ, Engine Upgrades, Delete Protection | `RDS configuration` |

### 🟡 **Level 2: Networking & Intermediate Configuration**
*Secure connectivity patterns and instance optimization.*

| Service | Topics Covered | Documentation Files |
|:---|:---|:---|
| **VPC Networking** | VPC Peering, NAT Gateways, NAT Instances, Network ACLs, Audit Logging | `Centralized Audit Logging with VPC Peering`, `Configure NAT Gateway for Internet Access in a Private VPC`, `Enable Internet Access for Private EC2 using NAT Instance` |
| **Load Balancing** | Application Load Balancer (ALB), Target Groups, Rules, Health Checks | `Load Balancing EC2 Instances with Application Load Balancer` |
| **Lambda** | Functions, IAM Roles, API Gateway Integration | `Create a Lambda Function` |
| **Storage Expansion** | EBS Volume Management, Storage Scaling | `Expanding EC2 Instance Storage for Development Needs` |

### 🟠 **Level 3: Orchestration & Infrastructure-as-Code**
*Container orchestration and programmatic infrastructure management.*

| Service | Topics Covered | Documentation Files |
|:---|:---|:---|
| **Containers** | ECS Task Definitions, Fargate, ECR Repositories, Image Management | `Deploying Containerized Applications with Amazon ECS` |
| **IaC** | CloudFormation, Stack Automation, Template Management | `Automating Infrastructure Deployment with AWS CloudFormation` |
| **Security** | KMS Encryption, Encryption at Rest/Transit, Data Protection | `Securing Data with AWS KMS` |
| **NoSQL** | DynamoDB Tables, Indexes, Query Operations | `Building and Managing NoSQL Databases with AWS DynamoDB` |
| **Kubernetes** | EKS Clusters, Node Groups, Scaling | `Scaling and Managing Kubernetes Clusters with Amazon EKS` |
| **Static Hosting** | S3 Static Websites, CloudFront CDN, Custom Domains | `Hosting a Static Website on AWS S3` |
| **IAM Access** | Role-based S3 Access from EC2 | `Managing EC2 Access with S3 Role-based Permissions` |

### 🔴 **Level 4: Automation & Distributed Systems**
*CI/CD pipelines, high availability, and event-driven architectures.*

| Service | Topics Covered | Documentation Files |
|:---|:---|:---|
| **Auto Scaling** | ASG, Scaling Policies, High Availability | `Implementing Auto Scaling for High Availability in AWS` |
| **Messaging** | SQS Queues, SNS Topics, Dead Letter Queues, Fan-Out Patterns | `Integrating AWS SQS and SNS for Reliable Messaging` |
| **Event-Driven** | S3 Events, Lambda Triggers, Event Processing | `Event-Driven Processing with Amazon S3 and Lambda` |
| **Logging & Monitoring** | CloudWatch, VPC Flow Logs, Centralized Audit Logging | `Centralized Audit Logging with VPC Peering` |

---

## 📋 Quick Task Reference

### Level 1 Tasks (Foundations)
```
✓ Create a keypair in AWS
✓ Create a Security Group
✓ Create a GP3 Volume
✓ Create a Subnet
✓ Allocate Elastic IP
✓ Launch EC2 instance & configure protection/networking
✓ Create IAM Users, Groups, Roles, and Policies
✓ Create & manage S3 buckets (public/private)
✓ Create & manage RDS instances
✓ Create & configure VPCs
```

### Level 2 Tasks (Networking & Intermediate)
```
✓ EC2 Instance with Elastic IP for Application Hosting
✓ Expand EC2 Instance Storage
✓ Create EC2 Instances from Custom AMIs
✓ Configure Secure SSH Access
✓ Setup Application Load Balancer
✓ EC2 Instance with CloudWatch Alarms
✓ Nginx Web Server Configuration
✓ S3 Data Migration Using AWS CLI
✓ Private RDS Instance for Development
✓ Public VPC with EC2 Internet Access
✓ VPC Peering for Secure Communication
✓ Private VPC with Isolated EC2
✓ Lambda Functions (Console & CLI)
✓ Private ECR Repository
✓ NAT Gateway Configuration
```

### Level 3 Tasks (Orchestration & IaC)
```
✓ Application Deployment & Management
✓ ALB with Multiple EC2 Instances
✓ EC2 Access Control via S3 Roles
✓ ECS Containerized Applications
✓ CloudFormation Infrastructure Automation
✓ S3 Static Website Hosting
✓ NAT Instance Setup
✓ KMS Data Encryption
✓ DynamoDB NoSQL Databases
✓ EKS Kubernetes Cluster Management
```

### Level 4 Tasks (Automation & Distribution)
```
✓ Auto Scaling for High Availability
✓ SQS & SNS Messaging Integration
✓ Event-Driven Lambda Processing
✓ Centralized Audit Logging
✓ CodePipeline CI/CD Automation
```

---

## 🚀 Quick Start

### Prerequisites
```bash
# Install AWS CLI v2
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip && sudo ./aws/install

# Verify installation
aws --version

# Install optional tools
# Terraform for IaC labs
wget https://releases.hashicorp.com/terraform/1.6.0/terraform_1.6.0_linux_amd64.zip
unzip terraform_1.6.0_linux_amd64.zip && sudo mv terraform /usr/local/bin/
```

### Configuration
```bash
# Configure AWS credentials
aws configure

# Verify your setup
aws sts get-caller-identity

# Set default region
export AWS_DEFAULT_REGION=us-east-1
```

### Running Your First Lab
```bash
# 1. Read a Level 1 documentation file
cat "Create Key Pair"
cat "Create Security Group"

# 2. Follow the Console Path first for UI understanding
# 3. Then execute the CLI Path commands shown in the file
# 4. Verify success using provided verification commands
```

---

## ✅ Core AWS Services Quick Reference

### EC2
```bash
# List all instances
aws ec2 describe-instances --query 'Reservations[*].Instances[*].[InstanceId,State.Name,InstanceType]' --output table

# Launch an instance
aws ec2 run-instances --image-id ami-xxxxxxxxx --count 1 --instance-type t2.micro --key-name my-key

# Stop instance
aws ec2 stop-instances --instance-ids i-xxxxxxxxx

# Create security group
aws ec2 create-security-group --group-name my-sg --description "My security group"

# Authorize inbound SSH
aws ec2 authorize-security-group-ingress --group-id sg-xxx --protocol tcp --port 22 --cidr 0.0.0.0/0
```

### IAM
```bash
# List users
aws iam list-users --output table

# Create user
aws iam create-user --user-name myuser

# Attach policy to user
aws iam attach-user-policy --user-name myuser --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess

# Create access key
aws iam create-access-key --user-name myuser

# Create role with trust policy
aws iam create-role --role-name my-role --assume-role-policy-document file://trust-policy.json
```

### S3
```bash
# List all buckets
aws s3 ls

# Create a bucket
aws s3 mb s3://my-bucket-name --region us-east-1

# Upload file
aws s3 cp myfile.txt s3://my-bucket/

# Sync local folder to S3
aws s3 sync ./local-folder s3://my-bucket/remote-folder

# Enable versioning
aws s3api put-bucket-versioning --bucket my-bucket --versioning-configuration Status=Enabled
```

### VPC
```bash
# List VPCs
aws ec2 describe-vpcs --query 'Vpcs[*].[VpcId,CidrBlock,IsDefault]' --output table

# Create a VPC
aws ec2 create-vpc --cidr-block 10.0.0.0/16

# Create a subnet
aws ec2 create-subnet --vpc-id vpc-xxx --cidr-block 10.0.1.0/24 --availability-zone us-east-1a

# Create Elastic IP
aws ec2 allocate-address --domain vpc
```

### RDS
```bash
# List RDS instances
aws rds describe-db-instances --query 'DBInstances[*].[DBInstanceIdentifier,DBInstanceStatus,Engine]' --output table

# Create RDS instance
aws rds create-db-instance --db-instance-identifier mydb --db-instance-class db.t3.micro --engine mysql --allocated-storage 20

# Create snapshot
aws rds create-db-snapshot --db-instance-identifier mydb --db-snapshot-identifier mydb-snapshot

# Delete instance
aws rds delete-db-instance --db-instance-identifier mydb --skip-final-snapshot
```

---

## 🔍 Troubleshooting Common Issues

### "UnauthorizedOperation" Error
```bash
# Verify your IAM credentials
aws sts get-caller-identity

# Check your active profile
echo $AWS_PROFILE

# Switch to correct profile
export AWS_PROFILE=myprofile

# Verify IAM permissions
aws iam get-user
```

### EC2 Instance Connection Issues
```bash
# Verify security group allows SSH
aws ec2 describe-security-groups --group-ids sg-xxx

# Check instance public IP
aws ec2 describe-instances --instance-ids i-xxx \
  --query 'Reservations[0].Instances[0].PublicIpAddress'

# Test SSH connectivity (after security group is configured)
ssh -i /path/to/key.pem ec2-user@your-instance-ip

# Verify key pair permissions
ls -la /path/to/key.pem
chmod 400 /path/to/key.pem
```

### VPC/Subnet Connectivity
```bash
# Check route tables
aws ec2 describe-route-tables --filters "Name=vpc-id,Values=vpc-xxx"

# Verify subnet configuration
aws ec2 describe-subnets --subnet-ids subnet-xxx

# Check Network ACLs
aws ec2 describe-network-acls --filters "Name=association.subnet-id,Values=subnet-xxx"

# Check VPC peering (if applicable)
aws ec2 describe-vpc-peering-connections
```

### IAM Policy Issues
```bash
# Get user policies
aws iam list-user-policies --user-name myuser

# Get attached policies
aws iam list-attached-user-policies --user-name myuser

# Get policy details
aws iam get-policy --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess

# Simulate policy (policy simulator)
aws iam simulate-principal-policy --policy-source-arn arn:aws:iam::123456789012:user/myuser \
  --action-names ec2:DescribeInstances --resource-arns "*"
```

---

## 💰 Cost Optimization Tips

✅ **Best Practices**:
- Use **AWS Free Tier** instances (t2.micro, t3.micro) for learning
- **Stop** EC2 instances when not in use (don't terminate unless needed)
- Set up **CloudWatch Alarms** for unexpected spending
- Use **Reserved Instances** or **Savings Plans** for long-running resources
- Enable **S3 Lifecycle Policies** to archive/delete old data
- Use **NAT Instance** instead of NAT Gateway for dev environments (save ~40%)
- **Delete unused EBS volumes, snapshots, and Elastic IPs**
- Use **Auto Scaling** to match capacity to demand

⚠️ **Cost Watch**:
- EC2 on-demand costs are highest (most expensive resource type)
- Data transfer charges can add up quickly (especially cross-region)
- RDS multi-AZ deployments cost 2x more
- NAT Gateway charges per GB processed (~$0.045/GB)
- EBS snapshots cost per GB stored

```bash
# Get current month's cost estimate
aws ce get-cost-and-usage \
  --time-period Start=2026-05-01,End=2026-05-31 \
  --granularity MONTHLY \
  --metrics BlendedCost \
  --group-by Type=DIMENSION,Key=SERVICE
```

---

## 📖 Environment Variables & Configuration

### Essential AWS CLI Environment Variables
```bash
# Set default region
export AWS_DEFAULT_REGION=us-east-1

# Set specific profile
export AWS_PROFILE=my-profile

# Set output format (json, table, text, yaml)
export AWS_DEFAULT_OUTPUT=table

# Enable debug logging
export AWS_DEBUG=true

# Set custom endpoint (for LocalStack/local testing)
export AWS_ENDPOINT_URL=http://localhost:4566
```

### AWS Credentials File (~/.aws/credentials)
```ini
[default]
aws_access_key_id = AKIA...
aws_secret_access_key = ...

[production]
aws_access_key_id = AKIA...
aws_secret_access_key = ...

[staging]
aws_access_key_id = AKIA...
aws_secret_access_key = ...
```

### AWS Config File (~/.aws/config)
```ini
[default]
region = us-east-1
output = table

[profile production]
region = us-west-2
output = json

[profile staging]
region = eu-west-1
output = yaml
```

---

## 🔒 Security Best Practices

✅ **Always**:
- Use **IAM Users** instead of root account for daily operations
- Enable **MFA** on all accounts
- Follow **Principle of Least Privilege** (PoLP) - grant minimal permissions
- Rotate **Access Keys** every 90 days
- Use **VPC Security Groups** to restrict traffic
- Enable **VPC Flow Logs** for network monitoring and auditing
- Encrypt **data at rest** (KMS) and **in transit** (HTTPS/TLS)
- Use **AWS Secrets Manager** for sensitive values (API keys, passwords)
- Enable **CloudTrail** logging for all API calls
- Use **IAM Policy Simulator** to test policies before deployment

❌ **Never**:
- Hardcode AWS credentials in code or configuration files
- Commit `.aws/credentials` to version control
- Use root account for daily tasks (except account setup)
- Leave default security groups unrestricted (0.0.0.0/0)
- Store plaintext passwords in RDS or environment variables
- Disable CloudTrail logging or delete logs
- Create overly permissive IAM policies (e.g., "*" actions on "*" resources)
- Use public S3 buckets unless absolutely necessary
- Disable encryption on data at rest

---

## 📚 Additional Resources

- **AWS Official Documentation**: [docs.aws.amazon.com](https://docs.aws.amazon.com)
- **AWS Free Tier**: [aws.amazon.com/free](https://aws.amazon.com/free)
- **AWS Well-Architected Framework**: [AWS Best Practices](https://aws.amazon.com/architecture/well-architected/)
- **AWS CLI Reference**: [docs.aws.amazon.com/cli/latest/reference/](https://docs.aws.amazon.com/cli/latest/reference/)
- **AWS CloudFormation Templates**: [aws.amazon.com/cloudformation/resources/templates/](https://aws.amazon.com/cloudformation/resources/templates/)
- **AWS Pricing Calculator**: [calculator.aws](https://calculator.aws)
- **AWS Solutions Library**: [aws.amazon.com/solutions](https://aws.amazon.com/solutions)

---

## 📖 File Organization

### Configuration Files
These files contain detailed console and CLI instructions:
- `EC2 configuration` - EC2 instance lifecycle management
- `VPC configuration` - VPC creation and management
- `IAM configuration` - User, group, and role management
- `S3 configuration` - Bucket and access control configuration
- `RDS configuration` - Database instance management

### Specialized Labs
These are focused, task-specific guides:
- `Create Key Pair` - AWS key pair generation
- `Create Security Group` - Security group creation and rules
- `Create EBS volume` - EBS volume lifecycle
- `Create Subnet` - Subnet creation and configuration
- `Allocate Elastic IP` - Elastic IP allocation and association
- `Create a Lambda Function` - Serverless function creation
- Plus 20+ additional specialized guides

### Task Reference
- `tasks` - Complete listing of all available labs organized by skill level

---

## 🤝 Contributing

Found an issue or have improvements? Feel free to:
1. Create a pull request with better explanations or commands
2. Report bugs or unclear steps as issues
3. Share your own AWS learnings and experiments
4. Suggest new labs or topics to cover

---

**Last Updated**: 2026-05-31 | **Status**: 🟢 Active | **Principle**: ⚠️ Always follow **Principle of Least Privilege** | **Cost**: 💰 Use **Free Tier** for practice
