# Securing network traffic using NACL

## Objective
This project shows how a Network Access Control List (NACL) controls traffic at the subnet level, separate from the instance-level firewall. I built a VPC with a public subnet, connected it to the internet, and ran a web server on an EC2 instance. I then placed a custom NACL on the subnet and used it to block and allow HTTP traffic. Subnet-level controls add a second layer of defense on top of Security Groups.

## Skills Learned
- Building a VPC, a public subnet, and an internet gateway in AWS
- Creating a route table that sends internet traffic to the gateway
- Launching an EC2 instance and installing a web server on it
- Creating a custom NACL and associating it with a subnet
- Writing numbered inbound and outbound NACL rules with ALLOW and DENY actions
- Explaining why NACLs are stateless while Security Groups are stateful

## Tools Used
- AWS Management Console
- Amazon VPC (Virtual Private Cloud), including subnets, internet gateway, route tables, and network ACLs
- Amazon EC2 with Amazon Linux 2023
- Apache HTTP Server (httpd)
- EC2 Instance Connect, used to open a terminal in the browser

## Steps

### Part 1: Building the Network (VPC and Subnet)
I signed in to the AWS Management Console and confirmed the region, US East (N. Virginia). I opened the VPC dashboard from the search bar. I created a VPC named Lab6-VPC with the IPv4 CIDR block 10.0.0.0/16. I then created a subnet named Lab6-Public-Subnet with the CIDR block 10.0.1.0/24 and turned on auto-assign public IPv4 addresses for it.

![Ref 1: Console home in N. Virginia](images/ref1.png)
*Ref 1: Console home page in the US East (N. Virginia) region, signed in as the IAM user.*

![Ref 2: VPC dashboard](images/ref2.png)
*Ref 2: VPC dashboard with the VPC count and the Create VPC button.*

![Ref 3: Create VPC form](images/ref3.png)
*Ref 3: Create VPC form with the name Lab6-VPC and the IPv4 CIDR 10.0.0.0/16.*

![Ref 4: VPC created](images/ref4.png)
*Ref 4: Confirmation that Lab6-VPC was created and is available.*

![Ref 5: Subnet list](images/ref5.png)
*Ref 5: Subnets page with the existing subnets listed before the new one was created.*

![Ref 6: Create subnet form](images/ref6.png)
*Ref 6: Create subnet form, with the VPC set to Lab6-VPC and the subnet name Lab6-Public-Subnet.*

![Ref 7: Subnet CIDR block](images/ref7.png)
*Ref 7: Subnet settings with the availability zone us-east-1a and the IPv4 CIDR block 10.0.1.0/24.*

![Ref 8: Subnet created](images/ref8.png)
*Ref 8: Confirmation that Lab6-Public-Subnet was created.*

![Ref 9: Edit subnet settings](images/ref9.png)
*Ref 9: Edit subnet settings page with the Enable auto-assign public IPv4 address option.*

![Ref 10: Auto-assign public IP enabled](images/ref10.png)
*Ref 10: Confirmation that auto-assign public IPv4 address was enabled for the subnet.*

### Part 2: Connecting the Network to the Internet
I created an internet gateway named Lab6-IGW. I then attached it to Lab6-VPC, which gives the VPC a path to the internet. Next I created a route table named Lab6-public-rt in the same VPC. I added a route that sends 0.0.0.0/0 traffic to the internet gateway and kept the local route for traffic inside the VPC. Finally I associated the route table with Lab6-Public-Subnet, which makes the subnet public.

![Ref 11: Create internet gateway](images/ref11.png)
*Ref 11: Create internet gateway form with the name tag Lab6-IGW.*

![Ref 12: Internet gateway created](images/ref12.png)
*Ref 12: Internet gateway igw-0a7ba5c976e7b8d35 created in the detached state.*

![Ref 13: Attach internet gateway to the VPC](images/ref13.png)
*Ref 13: Attach to VPC form with Lab6-VPC selected.*

![Ref 14: Internet gateway attached](images/ref14.png)
*Ref 14: Confirmation that the internet gateway is attached to Lab6-VPC.*

![Ref 15: Route tables list](images/ref15.png)
*Ref 15: Route tables page listing the existing route tables before the new one was created.*

![Ref 16: Create route table form](images/ref16.png)
*Ref 16: Create route table form with the name Lab6-public-rt and the VPC Lab6-VPC.*

![Ref 17: Route table created](images/ref17.png)
*Ref 17: Route table Lab6-public-rt created with only the local route.*

![Ref 18: Edit routes](images/ref18.png)
*Ref 18: Edit routes page with destination 0.0.0.0/0 and the internet gateway as the target.*

![Ref 19: Route table with internet route](images/ref19.png)
*Ref 19: Route table showing two active routes, 0.0.0.0/0 to the internet gateway and 10.0.0.0/16 local.*

![Ref 20: Edit subnet associations](images/ref20.png)
*Ref 20: Edit subnet associations page with Lab6-Public-Subnet selected.*

![Ref 21: Subnet association saved](images/ref21.png)
*Ref 21: Confirmation that the subnet association for Lab6-public-rt was updated.*

### Part 3: Security Group and EC2 Instance
I created a security group named Lab6-Web-SG with the description Allow SSH and HTTP in the Lab6-VPC. It has two inbound rules, SSH on port 22 and HTTP on port 80, both from 0.0.0.0/0. Then I launched an EC2 instance named Lab6-Web-Server. I used the Amazon Linux 2023 AMI, the t3.micro instance type, and the lab6-key key pair. For network settings, I placed the instance in Lab6-VPC and Lab6-Public-Subnet, enabled auto-assign public IP, and attached Lab6-Web-SG. The instance started and passed its status checks.

![Ref 22: Create security group form](images/ref22.png)
*Ref 22: Create security group form for Lab6-Web-SG, with SSH and HTTP inbound rules.*

![Ref 23: Security group created](images/ref23.png)
*Ref 23: Confirmation that Lab6-Web-SG was created with two inbound rules.*

![Ref 24: Launch instance name and AMI](images/ref24.png)
*Ref 24: Launch an instance page with the name Lab6-Web-Server and the Amazon Linux 2023 AMI selected.*

![Ref 25: Instance type and key pair](images/ref25.png)
*Ref 25: Instance type t3.micro and the key pair lab6-key selected.*

![Ref 26: Network settings for the instance](images/ref26.png)
*Ref 26: Network settings with Lab6-VPC, Lab6-Public-Subnet, auto-assign public IP enabled, and Lab6-Web-SG selected.*

![Ref 27: Instance running with checks passed](images/ref27.png)
*Ref 27: Lab6-Web-Server listed as running, with 3 of 3 status checks passed.*

### Part 4: Installing the Web Server
I connected to the instance with EC2 Instance Connect and ran a system update. I installed the httpd package and started the service. I wrote a test page named "IT481 Lab 6 - NACL Test Page" to /var/www/html/index.html and enabled httpd to start on boot. The status output showed the service active and listening on port 80.

![Ref 28: Terminal commands for install and test page](images/ref28.png)
*Ref 28: Terminal session with the system update, httpd install, and the command that writes the test page.*

![Ref 29: Apache service running](images/ref29.png)
*Ref 29: Output of systemctl status httpd showing the service active and running on port 80.*

![Ref 30: Test page in the browser](images/ref30.png)
*Ref 30: Test page "IT481 Lab 6 - NACL Test Page" loaded in the browser through the instance's public IP.*

### Part 5: Creating and Associating the Network ACL
I created a custom network ACL named Lab6-NACL in Lab6-VPC. A custom NACL starts with a deny-all rule, which is why the page stopped loading once I associated the NACL with the subnet. The NACL was associated with Lab6-Public-Subnet, so all traffic in and out of that subnet passes through it.

![Ref 31: Create network ACL form](images/ref31.png)
*Ref 31: Create network ACL form with the name Lab6-NACL.*

![Ref 32: Network ACL created](images/ref32.png)
*Ref 32: Confirmation that the network ACL Lab6-NACL was created.*

![Ref 33: Subnet association for the NACL](images/ref33.png)
*Ref 33: Network ACL list showing Lab6-NACL associated with Lab6-Public-Subnet.*

![Ref 34: Page blocked after the NACL was associated](images/ref34.png)
*Ref 34: Browser showing the test page could not be reached after the NACL was attached.*

### Part 6: Testing DENY and ALLOW
I added inbound rule 100 to deny HTTP (port 80) from 0.0.0.0/0. The test page remained blocked, which showed the NACL was stopping HTTP before it reached the instance. I then changed rule 100 to allow HTTP. I also set an outbound rule to allow TCP ports 1024 to 65535 to 0.0.0.0/0, because NACLs are stateless and reply traffic must be allowed explicitly. After these changes, the test page loaded again.

![Ref 35: Inbound DENY rule for HTTP](images/ref35.png)
*Ref 35: Inbound rule 100 set to HTTP (80), source 0.0.0.0/0, and action Deny.*

![Ref 36: Inbound rule saved as DENY](images/ref36.png)
*Ref 36: Confirmation that the inbound rules for Lab6-NACL were updated.*

![Ref 37: Page blocked by the DENY rule](images/ref37.png)
*Ref 37: Browser message showing the test page could not be reached with the DENY rule in place.*

![Ref 38: Inbound rule changed to ALLOW](images/ref38.png)
*Ref 38: Inbound rule 100 changed to HTTP (80), source 0.0.0.0/0, and action Allow.*

![Ref 39: Inbound rule saved as ALLOW](images/ref39.png)
*Ref 39: Confirmation that the updated inbound rules were saved.*

![Ref 40: Outbound ephemeral port rule](images/ref40.png)
*Ref 40: Outbound rule 100 set to custom TCP, ports 1024 to 65535, destination 0.0.0.0/0, and action Allow.*

![Ref 41: Outbound rule saved](images/ref41.png)
*Ref 41: Confirmation that the outbound rules for Lab6-NACL were updated.*

![Ref 42: Page loads after the ALLOW rules](images/ref42.png)
*Ref 42: Test page loading again in the browser after the inbound ALLOW and outbound ephemeral rules were added.*
