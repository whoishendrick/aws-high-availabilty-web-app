# Architecture Design Notes

## Project
Highly Available AWS Web Application

## Business Requirement
Build a web application infrastructure that can distribute
incoming traffic and recover from individual EC2 instance failures.

## AWS Region
US East (N. Virginia) - us-east-1

## Planned Architecture

- One custom Amazon VPC.
- Multiple Availability Zones.
- Public subnets for internet-facing load balancing.
- Application subnets for EC2 web servers.
- Internet Gateway for public connectivity.
- Application Load Balancer for traffic distribution.
- EC2 Auto Scaling Group for compute availability.
- IAM roles for controlled AWS permissions.
- Security Groups for network access control.
- CloudWatch for monitoring.

## Security Principles

- Apply least-privilege access.
- Avoid hardcoded AWS credentials.
- Restrict inbound network traffic.
- Avoid unnecessary public access.
- Use monitoring to detect failures.

## Cost Management

- Avoid NAT Gateways in the initial implementation.
- Deploy only the resources required for each stage.
- Monitor AWS billing.
- Delete resources after testing when appropriate.



## VPC Implementation

VPC Name: clouddesk-project-vpc

Region: us-east-1

IPv4 CIDR: 10.0.0.0/16

Tenancy: Default

DNS Resolution: Enabled

DNS Hostnames: Enabled

Status: Created and verified.

## Networking Design Rationale

The VPC uses a private IPv4 address range of 10.0.0.0/16.

The network is divided into four /24 subnets across two
Availability Zones to support application availability
and separation of public-facing and private resources.

Public and private route tables will be configured
separately.

## Subnet Implementation

VPC: clouddesk-project-vpc

Region: us-east-1

### Public Subnets

| Name | CIDR | Availability Zone |
|---|---|---|
| clouddesk-public-subnet-a | 10.0.1.0/24 | us-east-1a |
| clouddesk-public-subnet-b | 10.0.2.0/24 | us-east-1b |

### Private Subnets

| Name | CIDR | Availability Zone |
|---|---|---|
| clouddesk-private-subnet-a | 10.0.11.0/24 | us-east-1a |
| clouddesk-private-subnet-b | 10.0.12.0/24 | us-east-1b |

### Design Decisions

Two Availability Zones are used to support
application availability across separate zones.

Public subnets are reserved for internet-facing
infrastructure such as the Application Load Balancer.

Private subnets are reserved for application
compute resources.

Automatic public IPv4 assignment is enabled
for public subnets and disabled for private subnets.

### Status

Four subnets created. Route table configuration
and Internet Gateway routing are pending.