# Squid Forward Proxy for Kiro

A CloudFormation template that deploys a Squid forward proxy on Amazon EC2, so Kiro IDE and Kiro CLI in your offices can reach the Kiro service reliably.

```
Office PC (HK / Shanghai) ──► Squid on EC2, ap-southeast-1 (port 3128) ──► Kiro service (port 443)
```

- **Not a VPN.** Only Kiro traffic goes through the proxy. Other traffic on the PC is not affected.
- **Encrypted end to end.** Kiro opens a TLS connection to the Kiro service through the proxy (HTTP CONNECT). The proxy sees only the destination hostname, not code, prompts or tokens.
- **Locked down.** The security group accepts connections only from your office IPs. Squid forwards only to the domains Kiro needs and denies everything else.
- **No SSH.** Shell access is through AWS Systems Manager Session Manager. Port 22 is not open.

> **Important.** This proxy improves network connectivity only. It does not change which Kiro features or AI models your organization is eligible to use. You remain responsible for complying with the AWS Service Terms and the terms of each model provider, including any regional or ownership restrictions.

## What gets created

| Resource | Notes |
|---|---|
| VPC, public subnet, internet gateway, route table | Dedicated VPC, `10.0.0.0/24`, single AZ |
| Security group | Inbound: port 3128 from the two office IPs only. Outbound: port 443 only |
| EC2 instance | Amazon Linux 2023, Graviton (ARM64), default `t4g.micro` |
| Elastic IP | Static public IP, survives stop/start |
| IAM role + instance profile | `AmazonSSMManagedInstanceCore` only, for Session Manager |
| VPC Block Public Access exclusion | Only if `CreateBPAExclusion=true`. Applies to this VPC only |

**Estimated cost:** about USD 10 to 12 per month in ap-southeast-1 (t4g.micro, public IPv4 address, 8 GB EBS), plus data transfer out. Check the [AWS Pricing Calculator](https://calculator.aws/) for current prices.

## Prerequisites

1. An AWS account in the global AWS regions (not AWS China), with permissions for CloudFormation, EC2, VPC and IAM.
2. The fixed public egress IP of each office. From a PC in each office, open https://checkip.amazonaws.com.
3. Kiro users set up in a Kiro profile. See [Set up Kiro users with IAM Identity Center](#set-up-kiro-users-with-iam-identity-center) below.

## Step 1. Check VPC Block Public Access

Some accounts block internet gateway traffic with [VPC Block Public Access](https://docs.aws.amazon.com/vpc/latest/userguide/security-vpc-bpa.html). In AWS CloudShell (region ap-southeast-1), run:

```bash
aws ec2 describe-vpc-block-public-access-options --region ap-southeast-1 \
  --query VpcBlockPublicAccessOptions.InternetGatewayBlockMode --output text
```

- `off`: use `CreateBPAExclusion=false` in step 2.
- `block-bidirectional` or `block-ingress`: use `CreateBPAExclusion=true`. This creates an exclusion for the proxy VPC only. Other VPCs stay protected. Confirm with your security team first.

## Step 2. Deploy

**Option A: AWS CloudShell or AWS CLI**

Upload `squid-proxy.yaml` to CloudShell (Actions → Upload file), then run. Replace the two IPs with your office egress IPs.

```bash
aws cloudformation deploy \
  --template-file squid-proxy.yaml \
  --stack-name kiro-proxy \
  --parameter-overrides \
      OfficeIPHK=203.0.113.10/32 \
      OfficeIPShanghai=198.51.100.20/32 \
      CreateBPAExclusion=false \
  --capabilities CAPABILITY_IAM \
  --region ap-southeast-1
```

**Option B: AWS console**

CloudFormation console (region ap-southeast-1) → Create stack → With new resources → Upload a template file → choose `squid-proxy.yaml` → fill in the parameters → acknowledge IAM resource creation → Submit.

The stack takes about 5 minutes. It reports `CREATE_COMPLETE` only after Squid is installed and listening.

## Step 3. Get the proxy URL

```bash
aws cloudformation describe-stacks --stack-name kiro-proxy --region ap-southeast-1 \
  --query 'Stacks[0].Outputs' --output table
```

The `ProxyURL` output looks like `http://<EIP>:3128`.

## Step 4. Test from each office

On a PC in each office (macOS or Linux terminal, or Windows PowerShell using `curl.exe`):

```bash
curl -s -o /dev/null -w "kiro: %{http_code}\n"   -x http://<EIP>:3128 https://app.kiro.dev
curl -s -o /dev/null -w "google: %{http_code}\n" -x http://<EIP>:3128 https://www.google.com
```

| Result | Meaning |
|---|---|
| `kiro: 200` | The proxy works. |
| `google: 000` | Correct. Domains Kiro does not need are blocked. |
| `kiro: 000` | This PC cannot reach the proxy. See Troubleshooting. |

## Step 5. Configure Kiro

**Kiro IDE:** Settings → search `proxy` → set **Http: Proxy** to `http://<EIP>:3128` → fully quit and restart Kiro.

**Kiro CLI**, or to apply to Kiro IDE through the environment:

```bash
# macOS / Linux (add to ~/.zshrc or ~/.bashrc to keep it)
export HTTPS_PROXY=http://<EIP>:3128

# Windows PowerShell (persists for the current user)
setx HTTPS_PROXY http://<EIP>:3128
```

**Sign-in.** Kiro sign-in opens your default web browser, and browser traffic does not use the Kiro proxy setting ([Kiro firewall documentation](https://kiro.dev/docs/privacy-and-security/firewalls/)). The browser must be able to reach the sign-in pages directly, for example `app.kiro.dev` and your IAM Identity Center portal (`<your-directory>.awsapps.com`). Test sign-in from each office before rolling out.

## Set up Kiro users with IAM Identity Center

Do this once, in the AWS account that will own your Kiro subscriptions. It can be the same account as the proxy. Sources: [Kiro Enterprise onboarding](https://kiro.dev/docs/enterprise/getting-started/), [Subscribe your team](https://kiro.dev/docs/enterprise/subscribe/), [Supported Regions](https://kiro.dev/docs/enterprise/supported-regions/).

### Choose the Regions

| Item | Recommended | Notes |
|---|---|---|
| IAM Identity Center instance | `ap-southeast-1` (Singapore) or `us-east-1` | Must be a Region Kiro supports for identities. **Asia Pacific (Hong Kong) `ap-east-1` is not supported.** |
| Kiro profile | `us-east-1` (N. Virginia) or `eu-central-1` (Frankfurt) | Only these two commercial Regions. Your Kiro data is stored and inference runs here. |

### Steps

1. **Enable IAM Identity Center.** AWS console → IAM Identity Center → **Enable**, in the Region you chose above. Use an **organization instance** (AWS Organizations) if possible. An account instance cannot be upgraded to an organization instance later; it must be deleted and recreated.
2. **Add users and groups.** Either:
   - Create them in IAM Identity Center (Users → Add user). Each user receives an email invitation to set a password. Create a group such as `kiro-users` and add the users to it, or
   - Connect your existing identity provider (Microsoft Entra ID or Okta) as the identity source and sync users with SCIM. If you do, add its sign-in domain to the Squid allowlist (see [Operations](#operations)).
3. Note the **AWS access portal URL** (IAM Identity Center → Settings, for example `https://d-xxxxxxxxxx.awsapps.com/start`) and the Identity Center Region. Users need both to sign in.
4. **Create the Kiro profile.** AWS console → search **Kiro** → switch to `us-east-1` or `eu-central-1` → **Sign up for Kiro** → review → **Enable**.
5. **Add users to Kiro.** In the Kiro console, open **Pool and Access Management > Credit sharing**. For a prepaid pool, choose **Add seat** and buy the number of seats you need. Then choose **Add group** (or **Add user**) and select `kiro-users`. See [Credit pooling](https://kiro.dev/docs/enterprise/credit-pooling/).
6. **Sign in from Kiro.** On each PC:
   1. Configure the proxy (step 5 above) and restart Kiro.
   2. Choose the organization sign-in option (IAM Identity Center).
   3. Enter the AWS access portal URL and the Identity Center Region.
   4. Complete sign-in in the browser window that opens, then return to Kiro.

## Billing

Kiro charges appear on your AWS bill: Billing and Cost Management → Charges by service → **Kiro**. Sources: [Credit pooling](https://kiro.dev/docs/enterprise/credit-pooling/), [Billing](https://kiro.dev/docs/enterprise/billing/), [Kiro pricing](https://kiro.dev/pricing/).

New Kiro profiles use **credit pooling** by default:

| Item | How it works |
|---|---|
| Seat | USD 20 per seat per month. Each seat adds 500 credits per month to one shared pool. |
| Shared pool | All seated users draw from the same pool. Credits one user does not use stay available to others. |
| Monthly credits | Renew each billing cycle. Unused monthly credits expire at the end of the cycle. |
| Additional credits | One-time purchase when the pool needs more. Valid for one year. Used after monthly credits run out. |
| Usage limits | Optional caps per user, per group, or for the whole profile. |
| No overages | The pool is the spending limit. |
| Proration | Seats bought mid-month are prorated for the first month. |
| Prepaid or postpaid | Set by your AWS account. Shown in the purchase summary and on the Credits tab. |

Credits are consumed per request, in fractions. Short prompts and simple edits use fewer credits than long, complex tasks. Some models use a credit multiplier.

**Example:** 10 users with 10 seats cost USD 200 per month and share 5,000 credits.

**Total monthly cost** = Kiro seats + proxy (about USD 10 to 12, plus data transfer). IAM Identity Center has no additional charge.

## Operations

**Shell on the instance** (no SSH key needed). Use the `SSMConnect` command from the stack outputs:

```bash
aws ssm start-session --target <instance-id> --region ap-southeast-1
```

**View proxy logs** (on the instance):

```bash
sudo tail -f /var/log/squid/access.log
```

`TCP_TUNNEL/200` means a request was forwarded. `TCP_DENIED/403` means the destination domain is not allowed.

**Change an office IP:** update the stack with the new parameter value.

```bash
aws cloudformation deploy --template-file squid-proxy.yaml --stack-name kiro-proxy \
  --parameter-overrides OfficeIPHK=<NEW_IP>/32 OfficeIPShanghai=<SH_IP>/32 CreateBPAExclusion=false \
  --capabilities CAPABILITY_IAM --region ap-southeast-1
```

**Allow another domain** (for example your external IdP): edit `/etc/squid/squid.conf` on the instance, add the domain to a `kiro_domains` line, then run `sudo systemctl reload squid`. To keep the change for future deployments, add it to the same section in `squid-proxy.yaml`.

## Allowed domains

Based on the [Kiro firewall documentation](https://kiro.dev/docs/privacy-and-security/firewalls/), plus domains seen while testing Kiro IDE:

| Domain | Purpose |
|---|---|
| `.kiro.dev`, `.kiro.aws.dev` | Kiro sign-in, service, management, telemetry, updates |
| `.amazonaws.com`, `.amazonwebservices.com` | Kiro service (`q.<region>.amazonaws.com`), OIDC, SSO, Cognito, IDE toolkit files |
| `.signin.aws`, `.awsapps.com` | IAM Identity Center sign-in |
| `.awswaf.com`, `.shortbread.aws.dev` | CAPTCHA for GitHub sign-in, cookie consent |
| `.stripe.com` | Billing for individual plans (not needed with IAM Identity Center) |
| `open-vsx.org`, `openvsx.eclipsecontent.org` | Extensions |
| `github.com`, `api.github.com`, `raw.githubusercontent.com` | Powers / MCP |
| `ide-toolkits.app-composer.aws.dev` | AWS Toolkit extension |

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `kiro: 000`, or Kiro shows `requestTimeout` / no models | The PC's public IP is not allowed (working from home, mobile hotspot, or the office IP changed) | Check https://checkip.amazonaws.com on that PC and update the office IP parameter |
| All connections time out, even from the office | VPC Block Public Access is on | Redeploy with `CreateBPAExclusion=true` (step 1) |
| Stack fails on `SquidInstance` with a timeout | The instance cannot reach the internet to install Squid | Usually VPC Block Public Access. See step 1 |
| A Kiro feature fails but chat works | A domain is blocked | Look for `TCP_DENIED` in the access log and add the domain |
| The sign-in page does not open | The browser cannot reach sign-in pages directly | See the Sign-in note in step 5 |

## Clean up

```bash
aws cloudformation delete-stack --stack-name kiro-proxy --region ap-southeast-1
```

This deletes every resource the stack created, including the Elastic IP and the VPC Block Public Access exclusion.

## Credits

Based on [heichow/kiro-proxy-squid](https://github.com/heichow/kiro-proxy-squid). Changes in this version: separate parameters for two office IPs, a domain allowlist in Squid, an optional VPC Block Public Access exclusion, and a creation signal so the stack completes only after Squid is ready.
