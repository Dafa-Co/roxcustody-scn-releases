# Install your SCN

<!-- The dashboard links to this page, #upgrade, onboarding.md and security.md: keep these names -->

You created an SCN in the dashboard and copied its verify key. Three steps are left:

1. **Install it** where it will run: this page. The dashboard then shows it as connected.
2. **Sign it in:** your admins approve it, each on their own computer: [Sign your SCNs in](onboarding.md). Until then it
   creates no wallet and signs nothing.
3. **Create a vault** with two or more SCNs. A vault of 3 or 4 keeps signing when one SCN is down; a vault of 2 doesn't.

**The verify key** is shown once and works once. Unused, it stops working after 1 day. Lost it? Request a new one in the
dashboard.

The SCN holds your share of every wallet's key. It only connects out (to RoxCustody, S3 and KMS): it has no inbound
port. [How your keys are protected](security.md).

## Where will it run?

| Where | Download from the dashboard | Follow |
| --- | --- | --- |
| **Your AWS account, created for you (recommended)**: Tier 2, KMS and an enclave | scn-aws, on your computer | [In your AWS account](#in-your-aws-account) |
| **A server of your own**: Tier 0, Tier 1 on EC2, or Tier 2 on a Nitro instance | SCN (`install-scn.sh`), on the server, never on your computer | [On a server of your own](#on-a-server-of-your-own) |

**Check every download:** `shasum -a 256 <file>` (Linux: `sha256sum`) must print the SHA-256 shown next to its button.

## In your AWS account

You need:

- a Mac or Linux computer with Terraform 1.10 or later, the AWS CLI and curl;
- to be signed in to the account and region (`AWS_PROFILE`, `AWS_REGION`) as the role that will administer the SCN's
  key, not the account root;
- an IAM role kept for emergencies, made once, which may also administer the key if the first one is lost: a plain IAM
  role, not a single sign-on one, whose ARN can change.

The first time, unpack scn-aws and run it: it installs itself in `~/.roxcustody/scn-aws/`, then runs from there.

```text
$ tar -xzf scn-aws-<n>.tar.gz && cd scn-aws-<n> && ./scn-aws.sh
Installing scn-aws <n> in ~/.roxcustody/scn-aws: from now on, run ~/.roxcustody/scn-aws/scn-aws.sh
Who runs this? 1 one team, 2 security (the KMS key only), 3 DevOps (the rest) [1]:
Your subdomain (<subdomain>.roxcustody.com): your-company
Verify key from the dashboard (hidden):
How many instances, each in its own zone? 1 (with three SCNs), 2 (with two SCNs), 3 [1]:
Their network, with no public IP: 1 a new private one (a NAT gateway, about $40/month per zone, varies by region), 2 your own private subnets [1]:
Emergency key admin: a second IAM role's ARN: arn:aws:iam::111122223333:role/scn-key-emergency
(Terraform's plan: everything it will create)
roxcustody-scn: SCN release 3.1.0
The key will open for:
  4f1c…  release 3.1.0, NEW
  9a07…  the release it replaces, NEW
Its admins: the role you are signed in as, and arn:aws:iam::111122223333:role/scn-key-emergency
WARNING: before you accept, ask your RoxCustody contact (a call or a message, not GitHub) for the PCR0s of release 3.1.0, and compare every NEW one above. If one differs, answer n.
Apply this? [y/N]: y
```

The first release, 3.0.0, replaces none: it shows only its own PCR0, and its `previous_pcr0=` is empty.

It ends when every instance's SCN is ready, and fails if one isn't. Run it again after a failure: your answers are kept.

**How many SCNs and instances.** Both setups keep signing when one server is down:

| Setup | Cost in us-east-1, about | A whole SCN or zone is down |
| --- | --- | --- |
| **3 SCNs, 1 instance each (recommended)** | $495/month | Signing goes on; new wallets wait |
| 2 SCNs, 2 instances each | $660/month | One zone: both go on. One SCN: signing stops |

Each SCN of an account starts in another zone by itself. Give each a name: `scn-aws.sh roxcustody-scn-2`.

- **The network:** the instances never get a public IP, and none can be reached from outside. 1 creates a VPC of the
  SCN's own: a private subnet in each instance's zone, a free S3 endpoint, and one regional NAT gateway as the only
  other way out (in us-east-1, about $37/month per instance plus $0.045/GB). 2 asks for one subnet per instance, each in
  its own zone, with outbound HTTPS (a NAT, or a firewall that allows it). Give SCNs with one instance subnets in
  different zones.
- **More than 5 instances** with networks of their own need more Elastic IPs than AWS allows by default (5 per region):
  ask AWS for a higher quota first (Service Quotas, EC2).
- **Two teams:** security answers 2 and sends DevOps the KMS key ARN it prints; DevOps answers 3 and pastes it. If the
  SCN runs in another account than the key, security gives that account's ID. Later runs ask only which team it is.
- **Any computer:** your answers and Terraform's state are in your bucket `roxcustody-tfstate-<account>`, made the first
  time. Another admin, or a new computer, only needs scn-aws and the same AWS role. Two people can't change the same SCN
  at once.
- **"Error acquiring the state lock":** someone else is changing this SCN: wait, then run it again. If nobody is (a
  computer stopped halfway), delete the SCN's `.tflock` file in that bucket first.
- **Changing a setting**, or the verify key: `scn-aws.sh --reset` asks them again; Enter keeps the current one. If
  the instances must be replaced, it's one at a time; the SCN's keys stay in its bucket and KMS key.
- **An instance's log:** in the EC2 console, select the instance, then Connect > Session Manager, and run
  `sudo docker logs scn`.

## On a server of your own

Any Linux x86_64 host with Docker for Tier 0, an EC2 instance with an IAM role for Tier 1, or for Tier 2 an EC2
instance with an IAM role and Nitro Enclaves on (on Amazon Linux 2023 the script prepares it). Download the release's
`install-scn.sh` on the server (its link is next to the dashboard's button), check it, and run it: it asks the tier and
its settings, then the verify key. Run it again with `--reset` to change the settings, or `--remove` to remove the SCN.
Tier 0 and 1: keep the identity key it prints after `Ready.`: your admins compare it when they sign.

- **Tier 0** needs an S3 bucket with versioning, which the server reaches through an AWS role or S3 keys. The installer
  makes the secret that protects your shares, `SECURE_STORE_SECRET`: copy it from `/etc/scn.env` into a password vault
  at once. Without it, this SCN's shares are lost.
- **Tier 1** needs a KMS key, a bucket and a role made as in [tier1.md](tier1.md).
- **Tier 2** needs a key that opens for this release: run `scn-aws.sh <the server's IAM role name>` and answer 2
  (the role name must be 2 to 24 lowercase letters, digits and dashes, starting with a letter and ending with a letter
  or digit, with no path).
  Make a bucket with versioning and `~/.roxcustody/scn-aws/terraform/policies/s3-bucket-policy.json`, and give the role
  the first three statements of `iam-scn-role-policy.json` beside it (each `${…}` replaced). Upgrade the key the same
  way, with `--release <the server's new version>`, before the server.

## Upgrade

**On a server of your own:** download the new release's `install-scn.sh` on the server, check it and run it. It asks
nothing.

**In your AWS account:** run `~/.roxcustody/scn-aws/scn-aws.sh` again: it takes the latest SCN release (`--release
<version>` for another), shows what changes and the PCR0s the key will open for and stop opening for, and asks once to
apply it. Before you accept, compare every PCR0 marked `NEW` with the one your RoxCustody contact gives you: whatever
runs with an approved PCR0 can open your SCN's secret. Sign in to AWS as the same role as the first time: the key lets
only that role (and the emergency role) change it. With two teams, security first.

Instances are replaced one at a time, an old one only once its replacement is ready, so signing goes on. If a new one
fails, the old release comes back and the command fails; the reason is at the end of the failed instance's system log
(EC2 console, Actions > Monitor and troubleshoot).

The key opens for the new release and the one it replaces until the next upgrade. A release that fixes a security issue
(titled "security fix", with an empty `previous_pcr0=` in its `install-scn.sh`) drops the old one at once. To go back to
an older release, run `scn-aws.sh --release <version>`, but never to one before a security fix: it would approve the
vulnerable release again.

**A newer scn-aws:** when a release needs one, `scn-aws.sh` says so and changes nothing. Download it from the
dashboard, check it, read what changed in its release notes, then unpack it and run its `./scn-aws.sh`: it asks before
replacing the installed one.
