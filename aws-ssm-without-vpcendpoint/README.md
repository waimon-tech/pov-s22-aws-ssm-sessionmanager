# AWS Systems Manager Session Manager Lab (Without VPC Endpoint)

## Overview

This lab connects private EC2 instances to AWS Systems Manager **without
creating VPC endpoints**. The SSM Agent reaches the Systems Manager
public endpoints through a NAT Gateway.

## Architecture
![AWS Lab Architecture](docs/architecture.png)

-   One VPC with public and private subnets across Availability Zones.
-   An Internet Gateway attached to the VPC.
-   One NAT Gateway in `frontend_public_subnet01`, with an Elastic IP.
-   Private route tables route `0.0.0.0/0` to the NAT Gateway.
-   Two active private EC2 instances (`frontend_private_instance01` and
    `frontend_private_instance02`).
-   Each EC2 instance uses the `session_manager_profile` IAM instance
    profile and `session_manager_sg` security group.
-   No VPC endpoints are created.

## SSM Connection Flow

``` text
Private EC2 (SSM Agent)
        |
        | Outbound HTTPS (TCP 443)
        v
    NAT Gateway
        |
        v
 Internet Gateway
        |
        v
AWS Systems Manager public endpoints
(ssm, ssmmessages, ec2messages)
```

The SSM Agent initiates the outbound connection. The NAT Gateway and
Internet Gateway provide the network path to the public endpoints.

## Main Configuration

1.  **IAM:** Attach the `AmazonSSMManagedInstanceCore` policy to the IAM
    role used by `session_manager_profile`.
2.  **Security Group:** Allow outbound HTTPS traffic (TCP 443). No
    inbound SSH rule is required for Session Manager.
3.  **Routing:** Associate each private subnet with its private route
    table, which has a default route (`0.0.0.0/0`) to the NAT Gateway.

## Verify Session Manager Connect to an Instance

Set AWS Region and target instance ID before running the commands.
Replace the placeholders with actual values.

``` bash
export AWS_REGION="<aws-region>"
export INSTANCE_ID="<instance-id>"
```

Check that the instance is registered as a Systems Manager managed node:

``` bash
aws ssm describe-instance-information \
  --region "$AWS_REGION" \
  --filters "Key=InstanceIds,Values=$INSTANCE_ID" \
  --output table
```

Start a Session Manager session from your terminal:

``` bash
aws ssm start-session --region "$AWS_REGION"  --target "$INSTANCE_ID"
```

## Checks Inside the EC2 Session

After connecting, 
Check the agent version:

``` bash
hostname
```

check ssm agent status :

``` bash
sudo systemctl status amazon-ssm-agent
```

Check the agent version:

``` bash
amazon-ssm-agent -version
```

Check DNS resolution for the regional Systems Manager endpoint:

``` bash
getent hosts "ssm.${AWS_REGION}.amazonaws.com"
```
## Clean Up

```bash
terraform destroy
```

## Lab Documentation

**[View Full Lab Documentation on Notion] ( https://app.notion.com/p/Session-22-Nov-22-AWS-ssm-sessionmanager-without-vpc-endpoint-42b6800ec41c805cb3dddc2d39c471c2 )**

