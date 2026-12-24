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


## Internet Gateway and Route Tables

### Internet Gateway

Name: clouddesk-project-igw

Attached VPC: clouddesk-project-vpc

Purpose:
Provides internet connectivity to resources in public
subnets through appropriate routing and security controls.

### Public Route Table

Name: clouddesk-public-rt

Routes:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | Internet Gateway |

Associated Subnets:
- clouddesk-public-subnet-a
- clouddesk-public-subnet-b

### Private Route Table

Name: clouddesk-private-rt

Routes:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |

Associated Subnets:
- clouddesk-private-subnet-a
- clouddesk-private-subnet-b

No NAT Gateway has been deployed.

### Design Decision

The public and private subnets use separate route tables.

Only public subnets have a direct route to the Internet Gateway.
Private subnets retain internal VPC connectivity without
direct internet routing.

## Security Group Design

### ALB Security Group
Name: clouddesk-alb-sg

Inbound:
- HTTP (TCP 80) from 0.0.0.0/0

Purpose:
Allows public web traffic to reach the Application Load Balancer.

### Application Security Group
Name: clouddesk-app-sg

Inbound:
- HTTP (TCP 80) from clouddesk-alb-sg

Purpose:
Restricts application server access to traffic originating
from the Application Load Balancer security group.

### Security Decisions
- Application servers will not accept direct public HTTP traffic.
- SSH access will not be exposed to the internet.
- Security group rules follow the principle of least privilege.

## EC2 IAM Role

Role name: clouddesk-ec2-ssm-role

Attached policy:
- AmazonSSMManagedInstanceCore

Purpose:
Allows EC2 instances to communicate with AWS Systems Manager.

Security decisions:
- No long-term AWS access keys stored on EC2.
- Use IAM roles for temporary credentials.
- Avoid exposing SSH port 22 to the internet.