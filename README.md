#Highly Available Web Hosting on AWS

## Project Overview

Designed and deployed a highly available, secure web hosting architecture across two Availability Zones in the AWS Mumbai region (ap-south-1).

The project demonstrates AWS networking, load balancing, automated instance management, private subnet deployment, DNS management, SSL/TLS encryption and automated website deployment using Bash scripting.

## Project Status

- **Deployment:** Successfully completed and validated.
- **Website URL:** `https://www.web-info.xyz` (Previously hosted)
- **Current Status:** AWS resources decommissioned to avoid recurring costs.

Architecture diagrams, deployment scripts, configuration
screenshots and testing evidence are available in this repository.

## Architecture Diagram

![AWS Architecture](Architecture/aws-architecture.png)

## Application Load Balancer

An internet-facing Application Load Balancer is deployed across two Availability Zones to distribute incoming web traffic to EC2 instances running in private subnets.

**Load Balancer Name:** Neon-Application-Load-Balancer

**Configuration:**
- Scheme: Internet-facing
- Status: Active
- Target Group: Neon-Target-Group

- HTTP Listener: Port 80 — Redirects incoming HTTP requests to HTTPS on port 443.
- HTTPS Listener: Port 443 — Forwards requests to `Neon-Target-Group`.
- SSL/TLS Certificate: AWS ACM certificate for `web-info.xyz` and `www.web-info.xyz`.

The ALB forwards incoming requests to registered targets in the Auto Scaling Group through the Target Group.

## Target Group Configuration

**Target Group Name:** Neon-Target-Group

- Target Type: Instances
- Protocol: HTTP
- Port: 80
- Registered Targets: 2
- Healthy Targets: 2
- Unhealthy Targets: 0

The Target Group is associated with the Application Load Balancer and performs health checks on registered EC2 instances.

Both EC2 instances are healthy and successfully registered with the Target Group.

## Auto Scaling Group Configuration

Auto Scaling Group Name: Neon-Auto-Scaling-group
Configuration:
Minimum Capacity: 2
Desired Capacity: 2
Maximum Capacity: 2
Availability Zones: ap-south-1a and ap-south-1b
EC2 Instances: 2
Instance Placement: Private Subnets
Target Group: Neon-Target-Group

The Auto Scaling Group maintains two EC2 instances across two Availability Zones to improve application availability.
Both EC2 instances are registered with the Neon-Target-Group and are currently passing health checks.
If an EC2 instance becomes unhealthy or terminates unexpectedly, the Auto Scaling Group automatically launches a replacement instance to maintain the desired capacity.
The Auto Scaling Group uses an EC2 Launch Template to define instance configuration and User Data for automated web server installation and website deployment.

## NAT Gateway Configuration

Two NAT Gateways are deployed across separate Availability Zones to provide outbound internet connectivity for EC2 instances running in private subnets.

**NAT Gateway 1:**
- Name: NAT Gateway 1
- State: Available
- Availability Zone: ap-south-1a
- Subnet: Public Subnet 1 (172.20.1.0/24)

**NAT Gateway 2:**
- Name: NAT Gateway 2
- State: Available
- Availability Zone: ap-south-1b
- Subnet: Public Subnet 2 (172.20.2.0/24)

**Purpose:**

- Allows private EC2 instances to access the internet for software updates and package downloads.
- Prevents private EC2 instances from requiring public IPv4 addresses.
- Provides AZ-level redundancy for outbound internet connectivity.
- Each NAT Gateway is deployed in a public subnet in its respective Availability Zone.

## Network Configuration

VPC CIDR: 172.20.0.0/16

Public Subnet 1:
CIDR: 172.20.1.0/24
Availability Zone: ap-south-1a

Public Subnet 2:
CIDR: 172.20.2.0/24
Availability Zone: ap-south-1b

Private Subnet 1:
CIDR: 172.20.3.0/24
Availability Zone: ap-south-1a

Private Subnet 2:
CIDR: 172.20.4.0/24
Availability Zone: ap-south-1b

## Route Table Configuration

The VPC uses three route tables to manage traffic between public and private subnets.

**1. Public Route Table**

Name: Neon Public Route table

Associated Subnets:
- Public Subnet 1: 172.20.1.0/24 (ap-south-1a)
- Public Subnet 2: 172.20.2.0/24 (ap-south-1b)

Routes:
- Local VPC traffic: 172.20.0.0/16
- Internet traffic: 0.0.0.0/0 → Internet Gateway

**2. Private Route Table 1**

Associated Subnet:
- Private Subnet 1: 172.20.3.0/24 (ap-south-1a)

Routes:
- Local VPC traffic: 172.20.0.0/16
- Outbound internet traffic: 0.0.0.0/0 → NAT Gateway 1

**3. Private Route Table 2**

Associated Subnet:
- Private Subnet 2: 172.20.4.0/24 (ap-south-1b)

Routes:
- Local VPC traffic: 172.20.0.0/16
- Outbound internet traffic: 0.0.0.0/0 → NAT Gateway 2

**Routing Design:**

The public route table provides internet connectivity through the Internet Gateway.

Each private subnet uses a separate route table and its corresponding NAT Gateway in the same Availability Zone. This design improves availability and avoids cross-AZ NAT Gateway traffic.

## SSL/TLS Certificate Configuration

AWS Certificate Manager (ACM) is used to provide SSL/TLS encryption for secure HTTPS communication.

**Certificate Configuration:**
- Certificate Authority: Amazon
- Service: AWS Certificate Manager (ACM)
- Region: ap-south-1 (Mumbai)
- Primary Domain: `web-info.xyz`
- Additional Domain: `www.web-info.xyz`
- Certificate Status: Issued

The certificate covers both the root domain and the www subdomain, enabling HTTPS encryption when associated with the Application Load Balancer's HTTPS listener.

The ACM certificate is attached to the HTTPS listener of `Neon-Application-Load-Balancer`.

All incoming HTTP requests are automatically redirected to HTTPS. The Application Load Balancer terminates TLS encryption and forwards requests to the registered 
EC2 instances through `Neon-Target-Group` using HTTP on port 80.


## Security Group Configuration

Separate security groups are configured for the Application Load Balancer and EC2 instances to improve network security and restrict unnecessary access.

**1. Application Load Balancer Security Group**

**Name:** `NEON_ALB_SG`

**Inbound Rules:**
- HTTP: TCP Port 80 — Source: 0.0.0.0/0
- HTTPS: TCP Port 443 — Source: 0.0.0.0/0

**Outbound Rules:**
- All traffic — Destination: 0.0.0.0/0

The ALB security group allows incoming HTTP and HTTPS requests from the internet.

**2. EC2 Security Group**

**Name:** `Neon Application Security group`

**Inbound Rules:**
- HTTP: TCP Port 80 — Source: `NEON_ALB_SG`

**Outbound Rules:**
- All traffic — Destination: 0.0.0.0/0

**Security Design:**
- Separate security groups for the ALB and EC2 instances.
- Public web traffic is received through the internet-facing ALB.
- EC2 instances accept incoming HTTP traffic only from the ALB security group.
- EC2 instances are deployed in private subnets.
- Security group referencing follows the principle of least privilege for inbound application traffic.

## Launch Template Configuration

**Launch Template Name:** `Neon_App_Server_Template`

**Configuration:**
- Launch Template Version: 2
- AMI: Amazon Linux 2023
- Instance Type: t2.micro
- Key Pair Name: Webkey
- Security Group: `Neon Application Security group`
- IAM Instance Profile: Not configured
- Storage Size: 8 GiB
- Storage Type: gp3

The Launch Template is associated with `Neon-Auto-Scaling-group` to ensure consistent EC2 instance configuration and automated application deployment.

The Launch Template includes a User Data script that automatically installs the required software packages, configures the Apache web server and deploys the Neon Carbon website during instance initialization.

Whenever the Auto Scaling Group launches a replacement EC2 instance, the same configuration and deployment process is applied automatically.

## Automated Application Deployment (User Data)

A Bash script is configured in `Neon_App_Server_Template` to automate web server installation and website deployment during EC2 instance initialization.

**Script Location:** [userdata.sh](Scripts/userdata.sh)

**Deployment Process:**

1. Checks for the availability of the yum package manager.
2. Selects the appropriate package manager and Apache service based on the conditional check.
3. Installs the required packages: Apache, wget and unzip.
4. Starts and enables the Apache web server.
5. Creates a temporary directory for application deployment.
6. Downloads the Neon Carbon website template from Tooplate.
7. Extracts the downloaded ZIP archive.
8. Copies the website files to `/var/www/html/`.
9. Restarts the Apache web server.
10. Removes temporary deployment files.
11. Displays the web server status and deployed website files.

**Automation Benefits:**
- Eliminates manual web server installation.
- Ensures consistent application deployment across EC2 instances.
- Supports automated instance replacement through the Auto Scaling Group.
- Enables newly launched instances to serve the website without manual intervention.

The script uses the yum-based deployment branch on Amazon Linux 2023. Outbound internet connectivity required for package installation and website downloads is provided through the NAT Gateways.

**Website Template:** Neon Carbon by Tooplate.

## Domain and DNS Configuration

**Domain:** web-info.xyz

**Domain Registrar:** GoDaddy

**DNS Service:** Amazon Route 53

**Configuration:**
- Public Hosted Zone: web-info.xyz
- Root Domain: A Alias record pointing to the ALB
- WWW Subdomain: A Alias record pointing to the ALB
- GoDaddy nameservers updated to match Route 53 nameservers.

Both domain names resolve to the 
Neon-Application-Load-Balancer.

## Project Testing and Validation

### Auto Scaling Group Instance Replacement Test

**Objective:** Verify the automatic instance replacement capability of `Neon-Auto-Scaling-group`.

**Testing Procedure:**
1. Verified that both EC2 instances were running and healthy.
2. Manually terminated one EC2 instance managed by the Auto Scaling Group.
3. Monitored the Auto Scaling Group activity history.
4. Verified that the Auto Scaling Group launched a replacement instance.
5. Accessed the website through the custom domain after instance replacement.

**Test Results:**
- Automatic EC2 instance replacement: Successful.
- Website accessibility after instance replacement: Successful.
- Auto Scaling Group desired capacity recovery: Successful.

The test demonstrates automated instance recovery and the ability of the architecture to restore its desired compute capacity without manual EC2 provisioning.

## Challenges and Troubleshooting

### 1. EC2 Instances Not Registering with the Target Group

**Issue:** EC2 instances launched by the Auto Scaling Group were not appearing in `Neon-Target-Group`.

**Troubleshooting:**
- Verified the Auto Scaling Group and Target Group association.
- Reviewed VPC, subnet and Launch Template configurations.
- Avoided specifying a fixed subnet in the Launch Template, allowing the Auto Scaling Group to manage instance placement across private subnets.
- Refreshed the Target Group console to verify the latest registration status.

**Outcome:** Both EC2 instances successfully registered with the Target Group.

### 2. Target Group Health Check Failures

**Issue:** Registered EC2 instances were failing health checks, affecting application availability.

**Troubleshooting:**
- Verified Apache web server configuration and User Data execution.
- Reviewed health check settings and grace period.
- Configured the `Neon Application Security group` to accept HTTP traffic on port 80 from `NEON_ALB_SG`.

**Outcome:** Both registered EC2 instances achieved healthy status.

### 3. NAT Gateway and Private Subnet Connectivity

**Issue:** After the NAT Gateway was deleted, newly launched EC2 instances in private subnets could not access the internet to download software packages and website files.

**Solution:**
- Recreated the NAT Gateway.
- Verified private subnet routing.
- Implemented two NAT Gateways across separate Availability Zones.
- Configured each private subnet to use its corresponding NAT Gateway.

**Outcome:** Outbound internet connectivity was restored, enabling successful automated website deployment.

### 4. HTTPS Listener Reachability Issue

**Issue:** After configuring the HTTPS listener on port 443, the Application Load Balancer displayed a reachability warning.

**Root Cause:** The ALB security group did not allow inbound HTTPS traffic on port 443.

**Solution:**
- Added an inbound HTTPS rule on TCP port 443 to `NEON_ALB_SG`.
- Configured the source as `0.0.0.0/0`.
- Verified the ACM certificate attachment and HTTPS listener configuration.

**Outcome:** The website became accessible securely through HTTPS.

### 5. Security Group Optimization

**Issue:** The Application Load Balancer and EC2 instances initially shared the same security group.

**Solution:**
- Created separate security groups for the ALB and EC2 instances.
- Restricted direct inbound application access to the EC2 instances.
- Updated the Launch Template to use the dedicated EC2 security group.

**Outcome:** Improved network security while maintaining application availability and healthy targets.

## Learning Outcomes

Through this project, I gained practical hands-on experience in:

- Designing a highly available AWS architecture across multiple Availability Zones.
- Configuring VPCs, public and private subnets, route tables, Internet Gateways and NAT Gateways.
- Deploying EC2 instances in private subnets with restricted network access.
- Configuring Application Load Balancers, listeners, Target Groups and health checks.
- Implementing automated instance provisioning and recovery using Auto Scaling Groups and Launch Templates.
- Automating web server installation and website deployment using Bash scripting and EC2 User Data.
- Managing custom domain names and DNS records using GoDaddy and Amazon Route 53.
- Configuring SSL/TLS certificates using AWS Certificate Manager and HTTP-to-HTTPS redirection.
- Implementing network security through security group referencing.
- Troubleshooting application connectivity, unhealthy targets and instance registration issues.
- Validating automatic instance replacement and infrastructure recovery.

## Resource Cleanup and Cost Management

To avoid unnecessary AWS charges when the project is no longer required, the deployed resources should be removed in the appropriate dependency order.

Resources requiring cleanup include:

- Auto Scaling Group and associated EC2 instances.
- Application Load Balancer and Target Group.
- NAT Gateways and associated Elastic IP addresses.
- Unused EBS volumes and snapshots.
- Route 53 hosted zone, if no longer required.

The project demonstrates awareness of AWS resource lifecycle management and cloud infrastructure costs.

## Project Screenshots

### Infrastructure and Networking

- [VPC Overview](Screenshots/VPC.png)
- [EC2 Instances](Screenshots/EC2.png)
- [Internet Gateway](Screenshots/Internet%20Gateway.png)
- [NAT Gateways](Screenshots/NAT%20Gateway.png)

### Load Balancing and Auto Scaling

- [Application Load Balancer](Screenshots/Application%20Load%20Balancer.png)
- [ALB Listeners](Screenshots/Application%20Load%20Balancer%20Listeners.png)
- [Target Group Health](Screenshots/Target%20group.png)
- [Auto Scaling Group](Screenshots/Auto%20Scaling%20Group.png)
- [Launch Template](Screenshots/Launch%20template.png)

### DNS and HTTPS

- [Route 53 Records](Screenshots/Hosted%20zone%20all%205%20records.png)
- [GoDaddy Nameservers](Screenshots/Nameservers%20added%20in%20Go%20Daddy.png)
- [ACM Certificate](Screenshots/Certificate%20issued.png)

### Instance Recovery Test

- [Terminated Instance](Screenshots/Instance%201%20terminated.png)
- [ASG Activity History](Screenshots/Auto%20Scaling%20Group%20Activity%20log.png)
- [Replacement Instance](Screenshots/Auto%20Scaling%20Group%20replacement%20instance.png)

### Working Website

![Website running over HTTPS](Screenshots/Working%20site%20with%20https.png)
