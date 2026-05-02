<!-- markdownlint-disable MD041 MD060 MD033 MD040 MD028 -->

# 🔧 Prerequisites

[[Home]] > Prerequisites

> Everything you need before running `terraform apply` for the first time. Once these five steps are done, this is a one-time setup, you won't need to repeat them on subsequent deploys.

| At a glance |  |
|--|--|
| **Setup time** | ~15-30 min on a fresh AWS account |
| **One-time vs per-deploy** | All steps on this page are one-time per AWS account |
| **Already have an account + CLI configured + SSH key + Marketplace subscription?** | Skip to **[[Deploy|03-Deploy]]** |

---

## • Checklist

- [ ] AWS account (a dedicated throwaway is strongly recommended)
- [ ] AWS CLI installed and configured
- [ ] Terraform >= 1.0 installed
- [ ] Your public IP recorded
- [ ] Repository cloned
- [ ] SSH key pair created in AWS EC2
- [ ] Kali Linux AMI subscribed in AWS Marketplace

---

## • Step 1: Clone the Repository and Install Tools

```bash
git clone https://github.com/BaddKharma/redStack.git
cd redStack
```

> [!NOTE]
> Run all subsequent commands from inside the `redStack/` directory. The SSH key created in Step 4 will land here.

**Install AWS CLI:**

| Platform | Command |
| --- | --- |
| macOS | `brew install awscli` |
| Linux (Ubuntu/Debian) | `sudo apt install awscli` |
| Linux (any) | `curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip" && unzip awscliv2.zip && sudo ./aws/install` |
| Windows | Download and run the MSI from <https://aws.amazon.com/cli/> |

**Install Terraform:**

| Platform | Command |
| --- | --- |
| macOS | `brew install terraform` |
| Linux (Ubuntu/Debian) | See <https://developer.hashicorp.com/terraform/install> |
| Windows | `choco install terraform` or download from <https://developer.hashicorp.com/terraform/install> |

**Checkpoint:** Repository cloned, AWS CLI and Terraform installed.

---

## • Step 2: AWS IAM Permissions

redStack provisions EC2, VPC, security group, Elastic IP, network interface, and key pair resources. Your AWS credentials need permissions for all of these.

> [!TIP]
> **Use a dedicated AWS account.** This is the cleanest model. Create a free new AWS account solely for this lab. Five-minute signup, billing isolated, no risk to your other workloads if a credential leaks.

### - Option A: AdministratorAccess (recommended for dedicated accounts)

This is the right choice for the vast majority of redStack users.

If you followed the dedicated-account recommendation, `AdministratorAccess` is the practical default. There are no other workloads, billing resources, or sensitive data in the account to protect. On an empty account, admin access carries the same real-world risk as a scoped policy. If the credentials are compromised, the attacker can only touch the lab infrastructure you already plan to tear down.

<details>
<summary>How to create the IAM user and attach AdministratorAccess (click to expand)</summary>

```yaml
Step 1: IAM Console > Users > Create user
Step 2: Username - redS-operator
Step 3: Permissions > Attach policies directly > search "AdministratorAccess"
Step 4: Check AdministratorAccess > Next > Create user
Step 5: Open the new user > Security credentials > Create access key
Step 6: Select - Command Line Interface (CLI) > acknowledge > Next
Step 7: Copy the Access Key ID and Secret Access Key (the secret is shown only once)
```

</details>

### - Option B: Least Privilege (only for shared / production accounts)

Use this option only if the AWS account also contains other workloads, active resources, or anything you can't afford to lose. The policy below grants `ec2:*` for all Terraform operations, `sts:GetCallerIdentity` for credential verification, and four read-only IAM actions scoped to your own user.

<details>
<summary>How to create the IAM user and attach the least-privilege policy (click to expand)</summary>

```yaml
Step 1:  IAM Console > Users > Create user
Step 2:  Username - redS-operator
Step 3:  Permissions > Attach policies directly > Create policy
Step 4:  Select the JSON tab and paste the policy shown below
Step 5:  Name the policy - redStack-least-privilege > Create policy
Step 6:  Back on the user creation screen, search for and attach redStack-least-privilege
Step 7:  Next > Create user
Step 8:  Open the new user > Security credentials > Create access key
Step 9:  Select - Command Line Interface (CLI) > acknowledge > Next
Step 10: Copy the Access Key ID and Secret Access Key (the secret is shown only once)
```

</details>

**Minimum IAM Policy:**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:*",
        "sts:GetCallerIdentity"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "iam:GetUser",
        "iam:GetUserPolicy",
        "iam:ListUserPolicies",
        "iam:ListAttachedUserPolicies"
      ],
      "Resource": "arn:aws:iam::*:user/${aws:username}"
    }
  ]
}
```

> [!NOTE]
> **Why these permissions:** `ec2:*` covers every Terraform-managed resource (instances, VPCs, subnets, SGs, ENIs, EIPs, peering). `sts:GetCallerIdentity` lets Terraform verify credentials at init. The four `iam:*` read actions are scoped to your own user so you can debug access-denied errors. No write access to anything outside EC2.

### - Configure AWS CLI

```bash
aws configure
```

<details>
<summary>What each prompt is asking for (click to expand)</summary>

- **AWS Access Key ID**: From IAM > your user > Security credentials. Identifies who is making requests.
- **AWS Secret Access Key**: Shown once at key creation time. Pairs with the Access Key ID. If you didn't save it, delete and recreate.
- **Default region name**: Where redStack deploys. Use `us-east-1` unless you have a reason to pick another. Must match `aws_region` in `terraform.tfvars`.
- **Default output format**: Use `json`. Terraform doesn't use this but it makes CLI output readable when troubleshooting.

</details>

**Checkpoint:** IAM user created and AWS CLI configured with the new credentials.

---

## • Step 3: Verification Commands

```bash
# Check AWS access
aws sts get-caller-identity

# Check Terraform
terraform --version

# Get your public IP
curl -s ifconfig.me
```

**Expected results:**

- AWS CLI returns your account details (Account, Arn, UserId)
- Terraform version 1.0 or higher
- Public IP address displayed

**Checkpoint:** AWS CLI and Terraform working, public IP noted.

---

## • Step 4: Create AWS SSH Key Pair

> [!IMPORTANT]
> Terraform does NOT create the SSH key pair. You create it manually first; Terraform references it by name.

<details>
<summary>Windows (PowerShell)</summary>

```powershell
aws ec2 create-key-pair --key-name rs-rsa-key --query 'KeyMaterial' --output text | Out-File -Encoding ascii rs-rsa-key.pem
icacls "rs-rsa-key.pem" /inheritance:r /grant:r "$($env:USERNAME):R"
```

</details>

<details>
<summary>Linux / macOS (bash)</summary>

```bash
aws ec2 create-key-pair --key-name rs-rsa-key --query 'KeyMaterial' --output text > ./rs-rsa-key.pem
chmod 400 ./rs-rsa-key.pem
```

</details>

**Verify the key exists:**

```bash
aws ec2 describe-key-pairs --key-names rs-rsa-key
```

> [!NOTE]
> You can also create the key in the AWS Console under **EC2 > Key Pairs > Create key pair**. Use RSA and `.pem` format. Download the file into your `redStack/` directory and fix permissions with the platform-appropriate command above.

**Checkpoint:** SSH key pair created and `.pem` file saved in the project folder.

---

## • Step 5: Subscribe to the Kali Linux AMI

redStack provisions an official Kali Linux operator workstation alongside the C2 lab. Kali AMIs are publicly shared by the Kali project on AWS Marketplace at no charge, but AWS requires a one-time EULA acceptance per account.

> [!CAUTION]
> First-time `terraform apply` will fail with `OptInRequired` if this is skipped.

1. Visit <https://aws.amazon.com/marketplace/pp/prodview-fznsw3f7mq7to> while signed in to the same AWS account you configured the AWS CLI with.
2. Click **Continue to Subscribe**.
3. Click **Accept Terms**. The page will show "Subscribed" within ~30 seconds.

You don't need to launch anything from the Marketplace UI, Terraform picks up the AMI automatically. Acceptance is permanent for the life of the account.

> [!NOTE]
> If `terraform apply` failed with `OptInRequired` before you got here, complete the subscription above and re-run `terraform apply`. No state cleanup needed, Terraform retries the failed instance.

**Checkpoint:** Kali Linux AMI subscribed.

---

## • You're Ready to Deploy

Continue to **[[Deploy|03-Deploy]]** for the `terraform apply` walkthrough, or jump to **[[Quick Start|01-Quick-Start]]** if you want the abbreviated path.

---

## • See Also

- **[[Deployment Modes|07-Deployment-Modes]]**, open vs closed environment decision point (affects which tfvars you set in [[Deploy|03-Deploy]])
- **[[Lab Architecture|05-Lab-Architecture]]**, what gets created in your account
- **[[Cost Management|17-Cost-Management]]**, billing expectations

---

**Next:** [[Deploy|03-Deploy]] →
