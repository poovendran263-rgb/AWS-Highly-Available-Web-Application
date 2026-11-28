# Highly Available Web Application Using AWS

## Project Overview

This project shows how to deploy an available web application using Amazon Web Services (AWS).

The application uses a Classic Load Balancer to spread traffic across multiple EC2 instances. Auto Scaling automatically. Replaces instances based on scaling policies and health checks that I set up.

## Architecture

Internet

Classic Load Balancer

|

EC2 Instance 1    EC2 Instance 2

|

Auto Scaling Group

|

CloudWatch Monitoring

|

SNS Email Notifications

## AWS Services Used

| AWS Service | Purpose |

|---|---|

| EC2 Host the web application |

| Classic Load Balancer | Distribute incoming traffic |

| Auto Scaling Group | Automatically manage EC2 instances |

| AMI | Create server images |

| Launch Template | Configure EC2 instance launching |

| CloudWatch | Monitor CPU utilization |

| SNS | Send email notifications |

## Project Implementation

1. Launched an Amazon Linux 2 EC2 instance.

2. Connected to EC2 using SSH.

3. Installed and configured Apache HTTP Server.

4. Hosted a website on the EC2 instance.

5. Created an Amazon Machine Image (AMI).

6. Created an EC2 Launch Template.

7. Configured a Classic Load Balancer.

8. Created an Auto Scaling Group.

9. Configured CloudWatch. Alarms.

10. Created an SNS topic and email subscription.

11. Tested application availability through the Load Balancer.

## High Availability Testing

I terminated one EC2 instance by hand to test fault tolerance.

Auto Scaling spotted the terminated instance and launched a replacement instance.

The Load Balancer registered the replacement instance after it passed health checks.

The application stayed accessible through the Load Balancer, which showed availability in action.

## Learning Outcomes

- AWS EC2 Instance Management

- Apache Web Server Configuration

- Amazon Machine Image Creation

- Launch Template Configuration

- Classic Load Balancer

- Auto Scaling Group

- CloudWatch Monitoring

- SNS Email Notifications

- High Availability Implementation

## Author

Your Name

## Project Type

AWS Cloud Computing Project
