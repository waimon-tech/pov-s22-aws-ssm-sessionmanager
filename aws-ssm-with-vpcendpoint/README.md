
# AWS Systems Manager Session Manager Lab (With VPC Endpoint)

## 1. Overview

This lab demonstrates how to securely connect to private EC2 instances using AWS Systems Manager Session Manager through VPC Interface Endpoints without requiring NAT Gateway or Internet Gateway.

## 2. Architecture
![AWS Lab Architecture](docs/architecture.png)

- One VPC with 3 public subnets and 3 private subnets across 3 Availability Zones.
- Three Ubuntu 24.04 EC2 instances deployed in private subnets.
- IAM Instance Profile with `AmazonSSMManagedInstanceCore` policy.
- Three Interface VPC Endpoints:
  - `ssm`
  - `ssmmessages`
  - `ec2messages`
- Private DNS enabled for all VPC Endpoints.
- Dedicated Security Groups for EC2 instances and VPC Endpoints.
- No NAT Gateway or Internet Gateway is configured.

## 3. SSM Connection Flow

```text
Private EC2 Instances
        |
        v
     SSM Agent
        |
        | HTTPS (TCP 443)
        v
  VPC Interface Endpoints
        |
        +---- ssm
        |
        +---- ssmmessages
        |
        +---- ec2messages
        |
        v
AWS Systems Manager
```

**Connection Flow:**

1. SSM Agent starts an outbound HTTPS connection (TCP 443).
2. Private DNS resolves the Systems Manager endpoint hostname to private IP addresses of the VPC Endpoint network interfaces.
3. Traffic travels through the private VPC network to the Interface VPC Endpoints.
4. VPC Endpoints forward the requests to AWS Systems Manager.
5. Session Manager enables secure access to the private EC2 instances.

### Important Notes

- VPC Endpoints provide private connectivity to AWS Systems Manager without requiring internet access.
- Private DNS must be enabled for the Interface VPC Endpoints.
- VPC DNS resolution and DNS hostnames must be enabled.
- EC2 instances require the `AmazonSSMManagedInstanceCore` IAM policy.
- SSM Agent must be installed and running.
- Security Groups must allow HTTPS traffic (TCP 443) between EC2 instances and VPC Endpoints.
- The Session Manager CLI requires the AWS CLI Session Manager plugin.
- VPC Interface Endpoints incur hourly and data processing charges.

## 4. Key Components

| Component | Purpose |
|---|---|
| SSM Agent | Communicates with AWS Systems Manager |
| IAM Instance Profile | Grants EC2 permission to access SSM |
| AmazonSSMManagedInstanceCore | AWS managed IAM policy for SSM |
| Interface VPC Endpoint | Provides private connectivity to AWS services |
| Private DNS | Resolves AWS service names to private endpoint IPs |
| EC2 Security Group | Allows outbound HTTPS to VPC Endpoint SG |
| VPC Endpoint Security Group | Allows inbound HTTPS from the VPC |

## 5. Security Group Configuration

**EC2 Security Group (`session_manager_sg`)**

- Outbound HTTPS (TCP 443).
- Destination: VPC Endpoint Security Group.

**VPC Endpoint Security Group (`vpc_endpoint_sg`)**

- Inbound HTTPS (TCP 443) from the VPC CIDR.
- Outbound traffic allowed.

No inbound SSH (Port 22) is required.

## 6. Terraform Commands

Run these commands from the Terraform project root directory.

### Check AWS Credentials

```bash
aws sts get-caller-identity
aws configure list
```

### Initialize Terraform

```bash
terraform init
```

### Format Terraform Files

```bash
terraform fmt -recursive
```

### Validate Configuration

```bash
terraform validate
```

### Review Infrastructure Changes

```bash
terraform plan
```

### Deploy Infrastructure

```bash
terraform apply
```

Review the execution plan and type `yes` to confirm.

### Check Terraform Resources

```bash
terraform state list
```

### Check EC2 Instances

```bash
aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=*-private-instance*" \
            "Name=instance-state-name,Values=running" \
  --query "Reservations[].Instances[].[InstanceId,PrivateIpAddress,State.Name,Placement.AvailabilityZone]" \
  --output table
```

## 7. Verify Session Manager

Set your AWS Region and EC2 Instance ID:

```bash
export AWS_REGION="<your-aws-region>"
export INSTANCE_ID="<your-instance-id>"
```

### Check SSM Managed Instances

```bash
aws ssm describe-instance-information \
  --region "$AWS_REGION" \
  --filters "Key=InstanceIds,Values=$INSTANCE_ID" \
  --output table
```

### Start Session Manager Session

```bash
aws ssm start-session \
  --region "$AWS_REGION" \
  --target "$INSTANCE_ID"
```

Alternatively, connect through:

AWS Console → Systems Manager → Session Manager → Start session.

### Verify SSM Agent

Run inside the EC2 session:

```bash
sudo systemctl status amazon-ssm-agent
```

### Verify Private DNS Resolution

```bash
getent hosts "ssm.${AWS_REGION}.amazonaws.com"
getent hosts "ssmmessages.${AWS_REGION}.amazonaws.com"
```

The endpoint names should resolve to private IP addresses.

## Clean Up

```bash
terraform destroy
```

## Lab Documentation

**[View Full Lab Documentation on Notion] ( https://app.notion.com/p/Session-22-Nov-22-AWS-ssm-sessionmanager-deep-dive-with-vpc-endpoint-4266800ec41c805091c8c67baebcce23 )**
