# AWS Infrastructure Deployment Using Terraform

**Terraform · AWS EC2 · VPC · Security Groups**

Terraform configuration that provisions a complete AWS network: a VPC, public and private subnets across two availability zones, an internet gateway, route tables, a security group and an EC2 web server. The whole stack is created with one command and removed with one command.

## Architecture

```
                         Internet
                            │
                   ┌────────┴────────┐
                   │ Internet Gateway│
                   └────────┬────────┘
┌───────────────────────────┼──────────────────────────────┐
│ VPC 10.0.0.0/16           │                              │
│                  ┌────────┴────────┐                     │
│                  │ Public route    │ 0.0.0.0/0 → IGW     │
│                  │ table           │                     │
│                  └───┬─────────┬───┘                     │
│  ┌───────────────────┴──┐  ┌───┴──────────────────┐      │
│  │ Public subnet 1      │  │ Public subnet 2      │      │
│  │ 10.0.1.0/24 (AZ a)   │  │ 10.0.2.0/24 (AZ b)   │      │
│  │  ┌────────────────┐  │  │                      │      │
│  │  │ EC2 (nginx)    │  │  │                      │      │
│  │  │ + Security Grp │  │  │                      │      │
│  │  └────────────────┘  │  │                      │      │
│  └──────────────────────┘  └──────────────────────┘      │
│  ┌──────────────────────┐  ┌──────────────────────┐      │
│  │ Private subnet 1     │  │ Private subnet 2     │      │
│  │ 10.0.101.0/24 (AZ a) │  │ 10.0.102.0/24 (AZ b) │      │
│  └──────────┬───────────┘  └───────────┬──────────┘      │
│             └──── Private route table ─┘ (VPC-local only)│
└──────────────────────────────────────────────────────────┘
```

## Resources created

| Resource | Purpose |
|---|---|
| `aws_vpc` | Isolated network with DNS support enabled |
| `aws_internet_gateway` | Internet access for the public subnets |
| `aws_subnet` (public ×2) | Auto-assign public IPs; spread across two AZs |
| `aws_subnet` (private ×2) | No direct internet access |
| `aws_route_table` (public) | Default route `0.0.0.0/0` → internet gateway |
| `aws_route_table` (private) | Local VPC routing only |
| `aws_route_table_association` | Links each subnet to its route table |
| `aws_security_group` | HTTP (80) from anywhere, optional SSH (22) from one trusted CIDR |
| `aws_instance` | Amazon Linux 2023 server running nginx, bootstrapped by `user_data` |

## Project structure

```
.
├── providers.tf              # Terraform + AWS provider versions, default tags
├── variables.tf              # Input variables with defaults
├── main.tf                   # VPC, subnets, IGW, route tables, SG, EC2
├── outputs.tf                # IDs, public IP and website URL
├── terraform.tfvars.example  # Sample variable values
└── .gitignore
```

## Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/install) 1.5 or later
- An AWS account and credentials configured (`aws configure`, environment variables or an SSO profile)

## Usage

```bash
# 1. Download the AWS provider
terraform init

# 2. (Optional) customise values
cp terraform.tfvars.example terraform.tfvars

# 3. Preview the changes
terraform plan

# 4. Deploy everything
terraform apply

# 5. Tear everything down
terraform destroy
```

After `apply`, open the `website_url` output in a browser to see the page served by the EC2 instance. It can take a minute or two for nginx to finish installing.

## Inputs

| Name | Description | Default |
|---|---|---|
| `aws_region` | AWS region | `us-east-1` |
| `project_name` | Name prefix for all resources | `tf-aws-infra` |
| `vpc_cidr` | VPC CIDR block | `10.0.0.0/16` |
| `public_subnet_cidrs` | Public subnet CIDRs | `["10.0.1.0/24", "10.0.2.0/24"]` |
| `private_subnet_cidrs` | Private subnet CIDRs | `["10.0.101.0/24", "10.0.102.0/24"]` |
| `instance_type` | EC2 instance type | `t3.micro` |
| `key_name` | Existing key pair for SSH | `null` |
| `allowed_ssh_cidr` | CIDR allowed to SSH (null disables SSH) | `null` |

## Outputs

| Name | Description |
|---|---|
| `vpc_id` | VPC ID |
| `public_subnet_ids` | Public subnet IDs |
| `private_subnet_ids` | Private subnet IDs |
| `security_group_id` | Web security group ID |
| `instance_id` | EC2 instance ID |
| `instance_public_ip` | EC2 public IP |
| `website_url` | URL of the demo web page |

## Design notes

- **Two availability zones** so the network layout is ready for highly available workloads.
- **No NAT gateway** keeps the stack within the AWS free tier; private subnets can reach other resources inside the VPC but not the internet.
- **SSH closed by default.** Set `allowed_ssh_cidr` to your own IP (`x.x.x.x/32`) and `key_name` to enable it.
- **Default tags** (`Project`, `ManagedBy`) are applied to every resource through the provider block.
- **Latest Amazon Linux 2023 AMI** is looked up at plan time, so no hard-coded AMI IDs.

## Cost

With the defaults, the only billable resource is the `t3.micro` instance (free-tier eligible) and its public IPv4 address. Run `terraform destroy` when you're done to avoid charges.
