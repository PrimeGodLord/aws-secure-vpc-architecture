# AWS Secure VPC Architecture

A hands-on project building a segmented network in AWS (Ireland, `eu-west-1`) that keeps sensitive resources off the internet. Built and documented as part of my transition into AWS cloud security.

**Status:** Core network built and verified. Load balancer and NAT Gateway are designed but intentionally not deployed, to avoid hourly charges.

## Architecture

```mermaid
flowchart TB
    Internet((Internet)) --> IGW[Internet Gateway: lab-igw]
    subgraph VPC["lab-vpc 10.0.0.0/16 (eu-west-1)"]
        subgraph PUB["public-subnet-1 10.0.1.0/24<br/>Route: 0.0.0.0/0 to IGW"]
            WEB["Web tier (designed, not deployed)<br/>web-sg: 80/443 from internet"]
        end
        subgraph PRIV["private-subnet-1 10.0.2.0/24<br/>Routes: local + S3 endpoint only"]
            DB["Database tier (designed, not deployed)<br/>db-sg: 5432 from web-sg only"]
        end
        EP[S3 Gateway Endpoint]
    end
    IGW --> WEB
    WEB -->|port 5432| DB
    DB --> EP --> S3[(Amazon S3)]
```

## AWS Services Used
VPC, subnets, Internet Gateway, route tables, Security Groups, Network ACLs (reviewed), S3 gateway endpoint.

## Security Controls
- Network segmentation with public and private subnets
- No internet route for the private subnet
- Least-privilege Security Group chaining (`db-sg` accepts traffic only from `web-sg`)
- Private S3 access through a gateway endpoint, with no NAT Gateway
- Single Region, billing budget alert, and root MFA

## Risks Addressed
Exposed databases, lateral movement after a web-tier compromise, data exfiltration through open internet paths, and stray resources in unused Regions.

## Build Steps
(Add your steps here, with screenshots.)

## Lessons Learned
(Write 3 to 5 points in your own words.)

## Next Improvements
Endpoint policy, VPC Flow Logs, and a Terraform version.
