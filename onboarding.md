# Signing your SCNs in with `scn-admin`

For your admins: how they make their keys, sign your SCNs in, and sign every later change.

Your rules for your SCNs (who your admins are, how many must sign, who approves transactions) live in a **trust
config** your admins sign. Each SCN also gets a **membership certificate** for its own identity key, signed by the same
admins. RoxCustody drafts these documents, stores them and delivers them, but can't change a signed one: every SCN
checks the signatures itself and refuses anything your admins didn't sign.

Until an SCN has joined, and whenever it has no valid certificate, it stays connected but creates no keys and signs
nothing (`NOT_READY`).

## How every change works

Every change is an **operation** in the dashboard, and every operation follows the same four steps:

1. **Create** it in the dashboard. Its page shows the exact documents to sign, decoded, and who has to sign each.
   That page is the preview: if something is wrong, cancel it and create a new one.
2. **Download** its signing request (`scn-operation-<id>.json`) and give it to each admin.
3. **Each admin signs** it with `scn-admin sign` and pastes the lines it prints into the operation's page.
4. **Delivery** is automatic once the operation is ready: each SCN gets exactly the documents it is missing.

One operation is open at a time. An open operation expires after 7 days, and its signatures go with it.

| Operation | What it drafts | Who signs |
| --- | --- | --- |
| Onboard | Version 1 of the rules, plus a certificate for each SCN you choose | v1: every admin it lists; certificates: the threshold of v1's admins |
| Certify | A certificate for each SCN added later | The threshold of the current admins |
| Update | The next version of the rules, plus new certificates for every SCN the change would leave without enough valid signatures | The threshold of the current admins; if the admins change, also the threshold of the new admins and every added admin |
| Revocation | The next version, revoking or unrevoking SCNs; a new certificate for each unrevoked SCN | The threshold of the current admins |

## 1. Admin keys (each admin)

**Get `scn-admin`** from the dashboard's download button, for your computer. Before the first run:

1. Check the file. This command must print the SHA-256 shown next to the button:
   - Mac: `shasum -a 256 <file>`;
   - Linux: `sha256sum <file>`;
   - Windows: `certutil -hashfile <file> SHA256`.
2. Make it runnable:
   - Mac: `chmod +x <file>`, then `xattr -c <file>` (macOS blocks a program from the internet that isn't signed by
     Apple);
   - Linux: `chmod +x <file>`;
   - Windows: nothing. Run it from PowerShell or Command Prompt, where the passphrase stays hidden.

`scn-admin version` says which version you have. On Windows, keep `admin.key` inside your user folder: only your
account can read that folder.

```sh
scn-admin keys generate --out admin.key --label "Alice"
```

It writes `admin.key` (it never leaves your machine) and `admin.pub`, and prints your key ID and the public key. The
passphrase comes from `SCN_ADMIN_PASSPHRASE` or is typed.

Each admin has their own dashboard account, with a role allowed to change SCN rules, and pastes the public key under
**My signing key** in it. A key belongs to that account forever: another account can't register it, and signature
lines are accepted only from the account their key is registered to. A new key replaces the current one for the next
operations; it enters the rules only through an Update.

Admin keys are files (P-256, encrypted with a passphrase), in every environment. Keep each one offline, with its
passphrase known only to its admin.

## 2. Onboard

In the dashboard, create an **Onboard** operation with:

- the admins, picked by account (their label in the rules is their account name), and the threshold (how many admins
  must sign later changes). In prod the threshold is at least 2, so no single admin can change the rules alone. Use at
  least one admin more than the threshold (2 of 3, for example): with 2 of 2, one lost key blocks every later change;
- who approves transactions: RoxCustody, or your own webhook with its approver keys;
- the SCNs to certify. A Tier 1 or 2 SCN reports its own KMS key, which you check when signing (step 3). You can
  also certify SCNs later.

Version 1 is valid only with the signature of **every** admin it lists. The certificates need the threshold.

If an admin hasn't registered a key yet, or the drafter asked them for a new one, the operation **waits for keys** and
emails them. Once the last key is in, RoxCustody prepares the documents (retried on the SCNs' health checks if
something doesn't answer; the page says why) and emails the admins to sign. An operation can't be edited:
cancel it and start again.

**Compare every admin's key ID before anyone signs version 1.** RoxCustody drafts it, and could list its own keys under
your admins' names. `scn-admin` refuses to sign when your own key isn't listed, but it can't know the others: read the
key IDs to each other by phone or in person, the same way for any admin added later. Labels prove nothing.

## 3. Sign (each admin, for every operation)

```sh
scn-admin sign --key admin.key scn-operation-1.json
```

`scn-admin` checks the request before showing anything:

- it verifies the chain in the request with the admins' own rules, so what it shows as the current rules is what
  the admins signed, not what RoxCustody says;
- for a new version, it shows what changes against that verified head, then the full rules the SCN will apply;
- for a certificate, it shows the SCN, its tier, its KMS key and the identity key ID it certifies;
- RoxCustody's one-line description is shown as "not verified": review the documents, not the description;
- it refuses documents dated more than an hour ahead of your clock.

**Let it compare for you.** Agree on the values with the other admins, on a call, and each keep them in a file:

```text
corporate: prod.42.your-company                        # environment, corporate, subdomain
admin:     <key ID>                                    # one line per admin, read aloud by each
threshold: 2
approvals: https://approvals.your-company.com/verify   # or: roxcustody
approver:  <key ID>                                    # from the webhook team
scn:       17 tier 2                                   # one line per SCN
kms:       arn:aws:kms:...                             # Tier 1 and 2
pcr0:      <PCR0>                                      # Tier 2, one line per approved release
revoked:   <key ID>                                    # one line per revoked SCN, if any
```

```sh
scn-admin sign --key admin.key --expect expected.txt scn-operation-1.json
```

It refuses a request that differs in anything, and says what differs. When you sign version 1 it adds the genesis, and
from then on refuses any other chain; an admin who joins later gets that line from the others. Edit the file when you
agree on a change, never to make a refusal go away. It doesn't replace two checks: the identity key of a Tier 0 or 1 SCN
against its boot log, and where these values came from.

It asks before signing. It remembers what you signed, per corporate and version: if you are asked to sign a
different config for a version you already signed, it says so and signs only if you type `replace`.

It then prints one line per document, starting with `scn-signature-v1`. Paste them into the operation's page. Each
line is checked on its own: refused lines show why, and the others still count. The operation is **ready** when every
document has the signatures it needs.

**Check each certified identity key.** An SCN reports its identity key through RoxCustody, which could swap it.
Before signing a certificate, compare the key ID `scn-admin` shows with the SCN's boot log, which your DevOps reads
outside RoxCustody:

```text
SCN identity key <keyId> <spki>
```

**Tier 2 SCNs are certified from their attestation.** For a Tier 2 SCN, RoxCustody asks the SCN for an attestation
signed by AWS while it drafts the operation, so the SCN must be online then. `scn-admin` checks it before showing
anything: it is genuine, at most 7 days old, not from a debug-mode enclave, and made for this SCN and the identity key
being certified. You don't compare a boot log; the review shows instead:

```text
identity key <keyId>: attested by AWS in an aws-nitro enclave on <time>
enclave image (PCR0) <pcr0>: must equal kms:RecipientAttestation:ImageSha384 in your KMS key policy
```

Sign it only if that PCR0 is the one your KMS key policy approves: each release (its `install-scn.sh`, from RoxCustody)
names its PCR0 (`pcr0=`), and `scn-aws.sh` writes it into the key policy. Upgrading to a new release needs no new
certificate ([Upgrade](README.md#upgrade)).

**Check the KMS key.** The host chooses the KMS key at the SCN's first boot, so the review shows it on its own line,
and flags one you have never certified:

```text
KMS key <key id> in AWS account <account>, region <region>: it must be a KMS key in your own AWS account
You have never certified this KMS key: check in your AWS account that it is yours before signing
```

Sign only if the account is yours. A key in someone else's account would let them open the SCN's secrets.

**Check the genesis hash every time.** It identifies your own chain. `scn-admin` prints it when you sign version 1: keep
it. The same hash must appear in:

- every later request, where `scn-admin` prints it before you sign. Another hash means the chain isn't yours: don't
  sign, even if the request only re-issues a certificate;
- each SCN's own log once it has joined (`Joined corporate … (genesis <hash>)`, then every `Trust status` line). An SCN
  accepts the first valid join it receives, so someone who reaches it first could join it to their own chain. If the
  hash differs, stop using that SCN and replace it with a new one: it can't be joined again.

Compare with the hash you kept or an SCN's own log, never only with the dashboard's, which comes from RoxCustody.

## 4. Delivery and check

There is nothing to press. RoxCustody delivers to each SCN what it is missing on the SCN's own health check, so every
connected SCN has a ready operation's documents within about 30 seconds, and an SCN that was down gets them as soon as
it is back. When an SCN doesn't take them, it is tried again every 2 minutes; its own log says why.

The dashboard shows each SCN's status:

| Status | Meaning | What to do |
| --- | --- | --- |
| Certified | Joined, at the current version | Nothing |
| Joining | Certified, not joined yet | Wait for its next health check; if it stays, read the SCN's log |
| Catching up | Joined, missing later versions (or its certificate) | The same |
| Ready to certify | No certificate | Certify it |
| Pending certification | The open operation will certify it | Finish signing the operation |
| Revoked | Its identity key is revoked | Unrevoke it, or replace it |
| Other root | Joined another corporate's chain | Replace it with a new SCN |
| Trust conflict | Its version doesn't match the corporate's chain | Contact RoxCustody |

**Check each SCN's own log after every change.** The dashboard's answer comes from RoxCustody; the SCN's log, which your
DevOps reads outside RoxCustody, is the independent check. Each SCN logs its trust status on every change and every
hour:

```text
Trust status: corporate 42 (your-company, prod), version 3, genesis <hash>, config <hash>
Trust status: admins 2 of 3: <keyId> Alice, <keyId> Bob, <keyId> Dan
Trust status: approval client-webhook https://approvals.example/verify, approvers: <keyId>; revoked peers: none
Trust status: certificate for SCN 17, level 200, identity key <keyId>, KMS key arn:aws:kms:..., issued under version 3
```

The version, admins and genesis must match what you signed. If a connected SCN still shows an older version after a few
minutes, RoxCustody is not delivering it: stop your SCNs (or, in Tier 1, disable their KMS key) and contact RoxCustody.

### Infrastructure policy warnings (Tier 2)

Every hour a Tier 2 SCN checks that its KMS key policy keeps the key
inside its enclave. Anything missing shows in the dashboard and in the SCN's log as
`Warning: infrastructure policy: …`. When it's fixed, the log shows `Infrastructure policy check passed`, within an
hour or right away on a restart. The SCN keeps running either way.

| Warning | Fix in the KMS key policy |
| --- | --- |
| `lets this host decrypt the SCN's root without an attestation` | Deny `kms:Decrypt` and `kms:GenerateDataKey` for every principal (`"Principal": "*"`) when `kms:RecipientAttestation:ImageSha384` is null |
| `doesn't name this enclave's image (PCR0 …)` | Allow those actions only with `kms:RecipientAttestation:ImageSha384` listing your approved PCR0s |
| `can't read the KMS key policy` | KMS failed to answer: it is checked again within the hour |

The second check needs `kms:GetKeyPolicy` for the instance role, which AWS allows only for a key in the same account.
Without it that check is skipped with no warning: your KMS admin checks the approved PCR0s instead.

The check can't see an extra broad Allow next to a pinned one, or a KMS grant: keep the policy to the reviewed
template, and list grants with `aws kms list-grants`. Each check leaves one refused `Decrypt` in CloudTrail; that one
is expected.

## 5. Later changes

- **New SCN:** a Certify operation; it joins on its next health check.
- **Approvals:** an Update with the new approver (RoxCustody, or your webhook and its approver keys). It applies from
  the next approval, with no restart.
- **Admins:** an Update with the full new list of admins and the threshold; to rotate an admin's key, ask them for a
  new one in the same Update. The admins it adds must sign it too, so a mistyped or swapped key can't become an admin.
  If the change leaves some certificates without enough signatures of the new admins (an admin removed, a higher
  threshold), the same operation re-issues them, so no SCN drops out.
- **A compromised SCN:** a Revocation. Its certificate stops being valid, so it stops signing and its peers refuse it.
  The operation lists the vaults that use it: each loses its spare SCN, so check each vault's threshold first. A
  tampered SCN can't hide its revocation: its peers check its certificate at every keygen and signing. An SCN must be
  revoked before it is deleted.
- **Bring an SCN back:** a Revocation that unrevokes it. It gets a new certificate in the same operation.
- **The subdomain** can't be changed: SCNs refuse an update that changes it.

## What the SCN guarantees

- Approvals go only where the signed config says: no setting on the server changes it.
- Trust files are written once. A restart verifies the whole chain from version 1; a tampered, rolled-back or deleted
  chain stops the SCN.
- The trust config holds no secrets: anyone may read it.
