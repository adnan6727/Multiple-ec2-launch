# Launch EC2 Instances Using AWS CLI

A beginner-friendly guide to launching Amazon EC2 instances from the AWS CLI, understanding each parameter, checking existing network resources, configuring the timezone, and using EC2 User Data for first-boot setup.

> **Important:** Replace every `****` placeholder with a real value from your AWS account before running a command. The values shown are intentionally blank placeholders.

## Repository structure

```text
ec2-launch-cli-guide/
├── README.md
├── userdata.sh
├── .gitignore
└── screenshots/
    └── .gitkeep
```

## 1. Prerequisites

You need:

- An AWS account with permission to describe EC2 resources and launch instances.
- AWS CLI installed on the machine where you will run the commands.
- AWS credentials configured.
- An EC2 key pair in the same AWS Region as the instance.
- An AMI and a subnet/security group in the Region you are using.

Check the AWS CLI installation:

```bash
aws --version
```

Configure credentials if you have not already done so:

```bash
aws configure
```

Check which AWS identity and Region the CLI is using:

```bash
aws sts get-caller-identity
aws configure get region
```

The AMI, key pair, security group, and subnet must be available in the Region selected by your CLI.

## 2. What each EC2 launch parameter means

| Parameter | What it means | What you enter |
|---|---|---|
| `--image-id` | AMI: the machine image / operating-system template | `****` |
| `--instance-type` | The virtual machine size and processor family | e.g. `t3.micro` |
| `--key-name` | Name of the EC2 key pair used for SSH authentication | `****` |
| `--security-group-ids` | The virtual firewall rules applied to the instance's network interface | `****` |
| `--subnet-id` | The subnet in which the instance's network interface is created | `****` |
| `--count` | Number of instances to request | e.g. `1` |

### AMI and architecture compatibility

The AMI architecture must match the architecture supported by the selected instance type.

- `x86_64`: 64-bit Intel/AMD architecture. For example, `t3` instance types use x86-based processors.
- `arm64`: 64-bit Arm architecture. For example, `t4g` instance types use AWS Graviton processors.

If AWS reports that `x86_64` and `arm64` do not match, choose a compatible AMI or instance type.

Check an AMI:

```bash
aws ec2 describe-images \
  --image-ids **** \
  --query 'Images[0].[ImageId,Name,Architecture]' \
  --output table
```

Find recent Canonical Ubuntu 24.04 LTS x86_64 images in the configured Region:

```bash
aws ec2 describe-images \
  --owners 099720109477 \
  --filters \
    "Name=name,Values=ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*" \
    "Name=architecture,Values=x86_64" \
    "Name=state,Values=available" \
  --query 'Images | sort_by(@,&CreationDate)[-1].[ImageId,Name,Architecture]' \
  --output table
```

Review the returned AMI and use its ImageId. AMI IDs differ by Region.

## 3. Find existing key pairs, security groups, and subnets

These commands are read-only: they list resources and do not create or change them.

### List key pairs

```bash
aws ec2 describe-key-pairs \
  --query 'KeyPairs[*].[KeyName,KeyPairId]' \
  --output table
```

The value for `--key-name` is the exact **KeyName**, not the `.pem` filename.

If no suitable key pair exists, create one:

```bash
aws ec2 create-key-pair \
  --key-name **** \
  --query 'KeyMaterial' \
  --output text > ****.pem
```

Protect the private key:

```bash
chmod 400 ****.pem
```

**Keep the `.pem` file private. Never commit it to GitHub or send it to anyone.** If you create the key on an EC2 instance, the private key is stored on that instance. Consider using a secure key-management approach rather than leaving private keys on a server.

Key pairs are Region-specific. A key pair in one Region is not automatically available in another.

### List security groups

```bash
aws ec2 describe-security-groups \
  --query 'SecurityGroups[*].[GroupId,GroupName,VpcId]' \
  --output table
```

### List subnets

```bash
aws ec2 describe-subnets \
  --query 'Subnets[*].[SubnetId,VpcId,AvailabilityZone,AvailableIpAddressCount]' \
  --output table
```

### Check that the security group and subnet belong to the same VPC

```bash
aws ec2 describe-security-groups \
  --group-ids **** \
  --query 'SecurityGroups[0].[GroupId,VpcId]' \
  --output table
```

```bash
aws ec2 describe-subnets \
  --subnet-ids **** \
  --query 'Subnets[0].[SubnetId,VpcId,AvailableIpAddressCount]' \
  --output table
```

The VpcId values must match.

## 4. Security group and subnet basics

### Security group

A security group acts as a virtual firewall for an EC2 instance's network interface. It controls inbound and outbound traffic.

Common inbound rules for a basic Linux web-server lab:

| Type | Port | Typical purpose |
|---|---:|---|
| SSH | 22 | Remote terminal access |
| HTTP | 80 | Web traffic |
| HTTPS | 443 | Encrypted web traffic |

Only open the ports you need. For SSH, restrict the source to your own public IP address (for example, `YOUR_PUBLIC_IP/32`) rather than allowing access from everywhere (`0.0.0.0/0`).

### Subnet

A subnet is a range of IP addresses inside a VPC. The subnet determines the network in which the EC2 instance is placed.

A public subnet generally has a route to an Internet Gateway, and the instance also needs a public IPv4 address (or another suitable public connectivity arrangement) to be reachable directly from the internet. A subnet is not public merely because it is named “public”.

A private subnet does not provide direct inbound internet access. Private instances commonly use a NAT Gateway for outbound internet access, or other private connectivity options.

**Reuse existing resources only after checking** that the subnet and security group are in the same VPC, the subnet has enough available IP addresses, the route table and public-IP settings meet your needs, and the security group allows only the traffic required.

## 5. Launch one EC2 instance

Replace each `****` with your own value. The instance type below is an example; choose one that is available in your Region and compatible with the AMI architecture.

```bash
aws ec2 run-instances \
  --image-id **** \
  --instance-type t3.micro \
  --key-name **** \
  --security-group-ids **** \
  --subnet-id **** \
  --count 1
```

The command requests one EC2 instance. AWS may reject the request if your account quota, subnet IP capacity, Availability Zone capacity, permissions, or other launch requirements are not satisfied.

### Launch multiple instances

The `--count` parameter controls how many instances are requested. For example:

```bash
--count 2
```

requests two instances, and:

```bash
--count 5
```

requests five instances.

Do not experiment with large counts such as 100 or 1,000 without checking quotas, costs, subnet IP capacity, and service capacity first. A large request can create significant charges. For learning, start with one or two instances and verify the result.

## 6. Set the timezone

The EC2 launch command does not have a timezone parameter. Many Linux images use UTC by default.

After connecting to an Ubuntu instance, check its timezone:

```bash
timedatectl
```

Set it to Saudi Arabia time:

```bash
sudo timedatectl set-timezone Asia/Riyadh
```

Verify:

```bash
timedatectl
```

Changing the Linux timezone affects how local time is displayed by the operating system. It does not change the AWS Region or the physical location of the instance.

## 7. Configure the timezone automatically with EC2 User Data

Instead of logging in and changing the timezone manually on every new instance, you can use EC2 User Data to run a first-boot setup script.

This repository includes `userdata.sh`:

```bash
#!/bin/bash
timedatectl set-timezone Asia/Riyadh
```

Pass it to the launch command using:

```bash
--user-data file://userdata.sh
```

Full launch example:

```bash
aws ec2 run-instances \
  --image-id **** \
  --instance-type t3.micro \
  --key-name **** \
  --security-group-ids **** \
  --subnet-id **** \
  --count 1 \
  --user-data file://userdata.sh
```

For Amazon Linux and Ubuntu cloud images, User Data scripts are generally run during the instance's first boot through cloud-init. Check the selected AMI's documentation and cloud-init logs if setup does not run as expected. User Data is not a substitute for secure configuration management, and it should not contain passwords, private keys, or other secrets.

## 8. Check the launched instance

List instance IDs, states, and public IP addresses:

```bash
aws ec2 describe-instances \
  --query 'Reservations[*].Instances[*].[InstanceId,State.Name,PublicIpAddress]' \
  --output table
```

For a specific instance:

```bash
aws ec2 describe-instances \
  --instance-ids **** \
  --query 'Reservations[0].Instances[0].[InstanceId,State.Name,PublicIpAddress,PrivateIpAddress,Placement.AvailabilityZone]' \
  --output table
```

The instance may take a little time to reach the `running` state. A running instance is not necessarily ready for SSH immediately.

## 9. Connect to the instance

From a machine that has the private key file and network access to the instance:

```bash
ssh -i ****.pem ubuntu@****
```

Replace the final `****` with the instance's reachable public IPv4 address or DNS name. The default username for many Ubuntu AMIs is `ubuntu`; other AMIs use different usernames.

If you launched the new instance from another EC2 instance, remember that the private key must be available securely on the machine from which you run SSH. Also ensure the new instance's security group allows SSH from the source you are actually connecting from. Do not copy private keys around casually; consider AWS Systems Manager Session Manager where it is suitable and configured.

## 10. Common errors

### `InvalidKeyPair.NotFound`

The named key pair does not exist in the CLI's current Region, or the spelling/capitalisation is wrong.

Check:

```bash
aws configure get region
aws ec2 describe-key-pairs --output table
```

### `InvalidParameterValue` — architecture mismatch

The AMI and instance type architectures do not match. Check the AMI's `Architecture` and choose a compatible instance type.

### Subnet and security group VPC mismatch

The subnet and security group must belong to the same VPC for this launch configuration. Compare their VpcId values using the commands in Section 3.

### Insufficient instance capacity or quota

The Availability Zone may not have capacity, or your account may have reached an EC2 quota. Check the error details and your EC2 service quotas. Request a quota increase if required.

## 11. Screenshots

Save your own screenshots in this folder to document your lab:

- `01-aws-cli-config.png` — AWS CLI identity and Region (hide account-sensitive details).
- `02-ami-selection.png` — selected AMI and architecture.
- `03-key-pairs.png` — key pair name (never show or upload private key material).
- `04-security-group.png` — security group rules (hide any sensitive details).
- `05-subnet.png` — subnet and VPC details.
- `06-instance-running.png` — instance state and instance ID.
- `07-timezone.png` — `timedatectl` showing the configured timezone.

Do not include AWS access keys, secret keys, session tokens, `.pem` private keys, passwords, or other credentials in screenshots or commits.

## 12. Important cost and cleanup reminder

EC2 instances can incur charges while running, depending on the instance type, Region, operating system, storage, and other resources. Check current AWS pricing and Free Tier eligibility for your account before launching.

When you finish the lab, stop or terminate instances you no longer need. Termination is destructive: it permanently removes the instance, and attached storage may also be deleted depending on its settings. Review the instance and volume settings before cleanup.

---

## Learning summary

- **AMI:** The operating-system and software image used to create the instance.
- **Instance type:** The compute size and processor architecture.
- **Key pair:** SSH authentication material.
- **Security group:** Instance network firewall.
- **Subnet:** The network range where the instance is placed.
- **Count:** Number of instances requested.
- **Timezone:** Linux operating-system setting; configure after launch or with User Data.
- **User Data:** First-boot commands used to bootstrap an instance.

## Official AWS documentation

- [AWS CLI `run-instances`](https://docs.aws.amazon.com/cli/latest/reference/ec2/run-instances.html)
- [EC2 key pairs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html)
- [VPC subnets](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html)
- [Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- [EC2 User Data](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html)
- [EC2 service quotas](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-resource-limits.html)
