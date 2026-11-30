AWS Secure VPC Architecture

A hands-on project building a segmented network in AWS (Ireland, eu-west-1) that keeps sensitive resources off the internet. Built and documented as part of my transition into AWS cloud security.

Status: Core network built and verified. Load balancer and NAT Gateway are designed but intentionally not deployed, to avoid hourly charges.

# aws-secure-vpc-architecture
Segmented AWS VPC built in eu-west-1: public/private subnets, route tables, Internet Gateway, least-privilege Security Group chaining, and a free S3 gateway endpoint. Documents the security reasoning behind each design choice.
