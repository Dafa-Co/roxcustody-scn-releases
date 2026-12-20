# How your keys are protected

For your security team and management. To install an SCN, see [Install your SCN](README.md).

**No full private key ever exists in one place.** Each wallet's key is split into shares, and each of your SCNs holds
one. To sign, the SCNs work together without ever putting the key back together. One share alone can't sign anything.

```text
              YOUR SIDE                                        ROXCUSTODY

 your admins ── sign the rules ─────┐
 your approval webhook ── signs ────┤
 each approval                      ▼
                     ┌───────┬───────┬───────┐
                     │ SCN 1 │ SCN 2 │ SCN 3 │ ── connect ──►  prepares transactions and
                     │ share │ share │ share │    out only     carries messages between
                     └───────┴───────┴───────┘                 your SCNs
```

## Who can do what

| If this is broken into | Read your shares? | Move your funds? |
| --- | --- | --- |
| RoxCustody's services | No | No, with your own approval webhook |
| One of your servers, at Tier 2 | No, even with full control of it | No. It can only stop that SCN |
| One of your servers, at Tier 0 or 1 | That SCN's only | Not with one SCN: every vault needs at least two |
| One of your admins | No | No, if your rules need more than one admin to sign |

**The strongest setup is Tier 2 with your own approval webhook:** then neither RoxCustody nor someone who controls your
servers can sign a transaction you didn't approve.

Your rules (who your admins are, how many must sign, who approves transactions) are signed by your admins, and every SCN
checks the signatures itself. RoxCustody delivers the rules but can't change them.

## The tiers

| Tier | Where the SCN's master secret is | Protects against | Best for |
| --- | --- | --- | --- |
| 0 | On your server | Anyone outside your server | Tests |
| 1 | Sealed by a KMS key in your AWS account | Also stolen files, disks and backups | When an enclave isn't possible |
| **2 (recommended)** | Sealed by a KMS key that opens only for the approved SCN code, inside an AWS Nitro enclave | Also someone with full control of the server | Real funds |

## You stay in control

- **Only approved code opens your key.** At Tier 2 the KMS key opens only for the releases your key admin accepted,
  named by their PCR0 (the fingerprint of the enclave's code). Compare each new one with the one your RoxCustody contact
  gives you.
- **Only you hold your shares:** RoxCustody has no copy. Protect each SCN's bucket and KMS key (Tier 0: its
  `SECURE_STORE_SECRET`): its shares can't be read without them.
- **Use 3 or 4 SCNs per vault.** Your wallets then survive losing one: move their funds at once. A vault of 2 needs
  both.

## What `scn-aws.sh` creates (Tier 2)

Tier 2's master secret is sealed by a KMS key in your account that opens only for the released enclave image (its
PCR0): not for RoxCustody's services, not for the instance's administrators, not for any other code. The PCR0 proves
the SCN runs exactly this release's code.

| What Terraform creates | Protection |
| --- | --- |
| KMS key | Opens only for the approved enclaves (below). Its admins are who created it and the emergency role; the account root is refused. Can't be deleted by Terraform |
| Bucket | Versioned, never public, TLS only. Objects under `immutable/` (the sealed master secret, the shares, your trust chain) can't be overwritten or deleted. Can't be deleted by Terraform |
| Role | The bucket and the key only (the key still requires the enclave), Session Manager, and reporting its first boot |
| Network (unless you give your subnets) | Private subnets only, one per instance's zone; the only way out is a regional NAT gateway |
| Security group | No inbound rule; outbound HTTPS only |
| Instances | No public IP, Nitro Enclaves on, IMDSv2 only (from the host itself), encrypted disk, Amazon Linux 2023. A lost one is replaced by itself |

The policies are the files in `terraform/policies/`. The key policy:

| Sid | What it guarantees |
| --- | --- |
| `KeyAdministration` | Only the two key admins administer the key. With no unconstrained account-root statement, no IAM policy in the account can grant anything to other principals |
| `TheSCNUsesTheKeyFromApprovedCode` | The SCN's role gets `GenerateDataKey` and `Decrypt` only with a Nitro attestation of an approved PCR0. Whoever can act as the role still gets nothing without the enclave |
| `TheSCNReadsTheKey` | `DescribeKey`, and `GetKeyPolicy` for the SCN's hourly check of this policy (same account only) |
| `DenyUnattested` | Nobody gets `GenerateDataKey` or `Decrypt` without an attestation, whatever else allows it |
| `DenyUnapprovedCode` | Nobody gets them with another image's attestation, a debug enclave's included |
| `DenyPlaintextFreeOps` | No `Encrypt` (a host can't make a master secret it chose), no `ReEncrypt`, no grants, no data keys without plaintext or data-key pairs |
| `OnlyTheKeyAdminsChangeTheKey` | Changing the policy, disabling the key and scheduling its deletion are denied to everyone else |

To stop the SCN at once, a key admin disables the key and the instances are stopped (a running SCN has already opened
its secret). Deleting the key or the bucket makes the shares unreadable for good: keep a copy of the bucket outside the
account if your policy asks for one.
