<!-- markdownlint-disable MD041 MD060 MD033 MD040 MD028 -->

# 💰 Cost Management

[[Home]] > Cost Management

> AWS billing for redStack, three scenarios, full breakdown. The recommended `terraform destroy` between sessions costs **~$5-9/mo** for typical 5-10 hr/wk study. The other extreme, leaving the lab running 24/7, is **~$172/mo**.

| At a glance |  |
|--|--|
| **Hourly compute** | ~$0.21/hour while running |
| **Cheapest pattern** | `terraform destroy` after each session |
| **State-preserving pattern** | Stop instances; ~$21/mo idle EBS + EIPs |
| **24/7 reference** | ~$172/mo if everything runs continuously |
| **Region assumed** | `us-east-1` on-demand pricing |
| **Default instance mix** | 2x Linux t3.medium · 3x Linux t3.small · 1x Windows t3.medium · 1x Linux t3.medium (Kali) |

> [!CAUTION]
> Forgetting a deployed lab is the **#1 cause of unexpected AWS bills** for redStack users. Set a CloudWatch billing alarm in the [AWS Billing Console](https://console.aws.amazon.com/billing/home) before your first `terraform apply`. It's the best safeguard against runaway cost from a forgotten deployment.

---

## • Recommended: Destroy Between Sessions

For 5-10 hr/wk study, the cheapest pattern is `terraform destroy` after each session and `terraform apply` next time. You pay only for hours the lab actually runs. No idle EBS, no idle Elastic IPs, no licensed Windows volume sitting around.

### - Hourly compute mix

| Instance | Rate | Count | Subtotal |
| --- | --- | --- | --- |
| Linux `t3.medium` (Mythic, Havoc, Kali headless) | $0.0416/hr | 3 | $0.1248 |
| Linux `t3.small` (Guacamole, Sliver, Redirector) | $0.0208/hr | 3 | $0.0624 |
| Windows `t3.medium` (windows, license included) | $0.0608/hr | 1 | $0.0608 |
| **Total** | | | **~$0.25/hr** |

> [!NOTE]
> Older redStack docs cite $0.21/hr for the 6-instance mix (pre-Kali). The Kali operator at t3.medium adds ~$0.04/hr. If you set `kali_deployment_mode = "gui"`, Kali bumps to t3.large which adds ~$0.08/hr instead.

### - Monthly cost at this cadence

| Hours/week | Hours/month | Compute | EBS + EIPs (no idle) | **Total** |
| --- | --- | --- | --- | --- |
| 5 hrs/wk | ~22 hrs | ~$5.50 | $0 | **~$5-6/mo** |
| 10 hrs/wk | ~43 hrs | ~$11 | $0 | **~$10-11/mo** |

### - Tradeoffs

- **First-time setup per redeploy is ~30-45 min** before the lab is ready: `terraform apply` (~10 min) + cloud-init (~5-10 min) + Windows initialization (up to ~15 min) + Havoc compile (~15-25 min, only on first deploy or full destroy/redeploy).
- **DNS A records change** each redeploy in open mode, the redirector EIP is new each time. Update your registrar after every `apply`. Short TTL → minutes to propagate.
- **Let's Encrypt rate limit** is 5 duplicate certs per week per registered domain. 2-3 sessions per week is fine. More frequent? Switch to a staging cert during testing, or use closed-environment self-signed.
- **In-progress C2 state is destroyed** with the lab. Mythic callbacks, Sliver implants, Havoc demons, custom listeners, all gone. For training that's usually the point. For longer engagements, use the stop pattern below.

---

## • Alternative: Stop Between Sessions

Faster to resume (~5-10 min boot vs ~30-45 min redeploy) and preserves all C2 state, at the cost of ~$21/mo of always-on storage and Elastic IPs.

| Hours/week | Compute | EBS + EIPs (always on) | **Total** |
| --- | --- | --- | --- |
| 5 hrs/wk | ~$5.50 | $21 | **~$27/mo** |
| 10 hrs/wk | ~$11 | $21 | **~$32/mo** |

The fixed $21/mo is roughly:

- **$14 EBS gp3** (~175 GB total across 7 volumes at $0.08/GB-mo)
- **$7 for the 2 Elastic IPs** (Guacamole + redirector, billed 24/7 since the 2024 AWS pricing change)

---

## • Reference: Always On

| Item | Calculation | Cost |
| --- | --- | --- |
| Compute, all instances 24/7 | 730 hrs × $0.25/hr | ~$182/mo |
| EBS gp3 storage | 175 GB × $0.08/GB-mo | ~$14/mo |
| Elastic IPs | 2 × $0.005/hr × 730 hrs | ~$7/mo |
| **Total** | | **~$203/mo** |

Data transfer is excluded from all three scenarios, the first 100 GB/mo of outbound is free and light study use stays well under that.

> [!IMPORTANT]
> **EBS volumes and Elastic IPs bill 24/7 even when instances are stopped.** Stopping pauses compute charges only. The only way to eliminate all charges is `terraform destroy`.

---

## • How to Run Each Pattern

### - Destroy after each session (recommended)

```bash
terraform destroy
# Type 'yes' to confirm

# Verify removal
aws ec2 describe-instances --filters "Name=tag:Project,Values=redStack"
```

Should show all instances `terminated`. Then next session:

```bash
terraform apply
```

For open mode: update DNS A records to the new redirector EIP and re-run Certbot. See [[Redirector|09-Redirector]].

### - Stop instances (preserves state)

In the AWS Console: **EC2 > Instances**, select all redStack instances, **Instance State > Stop**.

Or via CLI (get IDs from `aws ec2 describe-instances`):

```bash
aws ec2 stop-instances --instance-ids i-xxxxx i-yyyyy i-zzzzz
```

To resume: `aws ec2 start-instances --instance-ids ...` or via Console. Instances boot in ~5-10 min with all state intact. Public IPs may change unless they have an EIP attached (Guacamole and redirector keep theirs; the rest get new private IPs).

---

## • Reducing Costs Further

In priority order:

1. **Default: `terraform destroy` after each session:** Cheapest by far.
2. **Smaller instance types for short demos:** Mythic and Havoc can run on t3.small for low-load testing (memory pressure, but feasible).
3. **Skip Kali if not using AD work:** Add `count = 0` lifecycle to `kali.tf` (advanced, not officially supported but trivial).
4. **Set a CloudWatch billing alarm** in the AWS Billing Console. Triggers an email if monthly charges exceed a threshold. Best safeguard against forgotten resources.

---

## • See Also

- **[[Deploy|03-Deploy]]**, `terraform apply` walkthrough
- **[[Lab Inventory|06-Lab-Inventory]]**, what gets created (and billed)
- **[[Deployment Modes|07-Deployment-Modes]]**, open vs closed (closed mode skips Let's Encrypt cert volume churn)
