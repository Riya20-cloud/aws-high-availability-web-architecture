AWS Highly Available and Scalable Web Application Architecture

**Project Overview**

Designed and implemented a highly available web application architecture on Amazon Web Services (AWS) using a custom VPC, multiple Availability Zones, private EC2 instances, and an internet-facing Application Load Balancer.

The architecture distributes incoming HTTP traffic across two web servers deployed in separate Availability Zones, improving availability and demonstrating core AWS networking concepts.

## Architecture

[AWS Architecture Diagram](architecture.png)

**AWS Region:** US East (N. Virginia) – `us-east-1`

### Network Design

| Component | Configuration |
|---|---|
| VPC | `10.0.0.0/16` |
| Public Subnet A | `10.0.1.0/24` – us-east-1a |
| Private Subnet A | `10.0.2.0/24` – us-east-1a |
| Public Subnet B | `10.0.3.0/24` – us-east-1b |
| Private Subnet B | `10.0.4.0/24` – us-east-1b |

### AWS Services Used

- Amazon VPC – Custom virtual network.
- Public and Private Subnets – Network segmentation across two Availability Zones.
- Internet Gateway – Internet connectivity for public-facing resources.
- Route Tables – Routing traffic between network components.
- Security Groups – Instance-level and load balancer traffic control.
- Amazon EC2 – Two private web server instances.
- Application Load Balancer – Distributes incoming HTTP requests.
- Target Group – Registers and performs health checks on EC2 instances.
- S3 Gateway Endpoint – Provides private connectivity to Amazon S3.
- EC2 Instance Connect Endpoint – Enables secure access to private EC2 instances.

## Architecture Traffic Flow

1. Users send HTTP requests over the internet.
2. Traffic reaches the internet-facing Application Load Balancer.
3. The ALB forwards requests to the registered target group.
4. The target group distributes requests to the two private EC2 web servers.
5. Both web servers host separate Apache HTTP Server webpages.

## Implementation Steps

1. Created a custom VPC with CIDR `10.0.0.0/16`.
2. Created four subnets across two Availability Zones.
3. Attached an Internet Gateway to the VPC.
4. Configured public and private route tables.
5. Created and configured Security Groups.
6. Launched two Amazon Linux EC2 instances in private subnets.
7. Configured an S3 Gateway Endpoint to access Amazon Linux package repositories without a NAT Gateway.
8. Installed and configured Apache HTTP Server on both EC2 instances.
9. Created an Application Load Balancer in the public subnets.
10. Created a target group and registered both EC2 instances.
11. Configured HTTP health checks and verified target health.
12. Tested application accessibility through the ALB DNS endpoint.

## Security Configuration

- ALB Security Group: Allows inbound HTTP traffic on TCP port 80.
- EC2 Security Group: Allows inbound HTTP traffic on TCP port 80 only from the ALB Security Group.
- EC2 instances deployed without public IP addresses.
- Private EC2 access enabled through EC2 Instance Connect Endpoint.

## Testing and Validation

- Verified Apache service status on both EC2 instances.
- Tested local web server responses using `curl http://localhost`.
- Verified target group health checks.
- Confirmed both EC2 instances reached Healthy status.
- Accessed the application using the ALB DNS name.
- Verified that requests could reach both Web Server A and Web Server B.

**Final Target Group Health:** 2/2 Healthy

## Troubleshooting and Learnings

During implementation, Apache installation initially failed because private EC2 instances did not have general outbound internet connectivity.

Instead of deploying a NAT Gateway, configured an S3 Gateway Endpoint and associated it with the private route table. This enabled access to the Amazon Linux package repository hosted on S3.

Learned to troubleshoot:
- Private subnet routing and connectivity.
- Security Group traffic restrictions.
- Apache service installation and management.
- Application Load Balancer target health checks.
- HTTP response codes and application accessibility.

## Key Learning Outcomes

- AWS VPC networking and subnet design.
- Public and private network architecture.
- Routing and Internet Gateway configuration.
- Security Group design and traffic filtering.
- EC2 deployment and Linux administration.
- Application Load Balancer and target group configuration.
- High availability across multiple Availability Zones.
- S3 Gateway Endpoint and private connectivity.

## Future Enhancements

- Implement Auto Scaling Groups.
- Configure HTTPS using AWS Certificate Manager.
- Integrate Amazon CloudWatch monitoring.
- Automate infrastructure deployment using Terraform.

---

**Project Status:** Core implementation and load balancing tests completed.

**Note:** NAT Gateway was intentionally excluded to avoid additional hourly costs. This project demonstrates multi-AZ deployment and load balancing; automatic scaling has not yet been implemented.
