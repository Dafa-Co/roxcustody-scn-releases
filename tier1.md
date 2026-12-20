# Running an SCN at Tier 1 (AWS KMS)

At Tier 1 the SCN's master secret is protected by a KMS key in your own AWS account. A copy of the bucket, a disk image
or the `.env` file is not enough to read the shares: that also takes KMS access, and every use of the key shows up in
your CloudTrail.

Tier 1 is for **new** SCNs, on a new backup storage. A legacy SCN (the old release, on RoxCustody's share key) is not
moved: its funds are sent to wallets of a new SCN.

## Environment

Run the release's `install-scn.sh` on the host and choose tier 1: it asks for these values and writes them to
`/etc/scn.env`.

```
SCN_PLATFORM=aws-kms
KMS_KEY_ARN=arn:aws:kms:<region>:<account>:key/<key-id>
HANDLER=amazonS3
BUCKETNAME=<bucket>
BUCKETREGION=<bucket region>
API_KEY=<the SCN's verify key>
CORPORATE_SUBDOMAIN=<subdomain>
```

- `KMS_KEY_ARN` must be the key's ARN, not an alias. The first handshake writes it into the root file, and
  the SCN refuses to start if it later changes.
- `SECURE_STORE_SECRET` must not be set.
- **Prod:** AWS access comes only from the role of the machine or container (EC2 instance profile, ECS task
  role, EKS Pod Identity or IRSA). The SCN refuses to start with `BUCKETKEY`, `BUCKETSECRET`,
  `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` or `AWS_ENDPOINT`, or with credentials
  from a profile, SSO or assume-role.
- **Outside prod** (for testing): any credentials work, for example an IAM user's keys in
  `BUCKETKEY`/`BUCKETSECRET`, or `AWS_PROFILE`. The same credentials are used for S3 and KMS.
- **The SCN creates no keys and signs nothing until your admins sign it in:** [onboarding.md](onboarding.md).

## KMS key policy

The SCN may only create and open the data key that protects its master secret, and only with its own
encryption context. Key administration stays with another principal: a key-admin role, not the account root. A
`root` statement would let any IAM administrator of the account grant themselves the key.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "KeyAdministration",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::<account>:role/<key-admin-role>" },
      "Action": [
        "kms:Describe*", "kms:Get*", "kms:List*", "kms:PutKeyPolicy", "kms:UpdateKeyDescription",
        "kms:TagResource", "kms:UntagResource", "kms:CreateAlias", "kms:UpdateAlias", "kms:DeleteAlias",
        "kms:EnableKeyRotation", "kms:DisableKeyRotation", "kms:EnableKey", "kms:DisableKey",
        "kms:ScheduleKeyDeletion", "kms:CancelKeyDeletion"
      ],
      "Resource": "*"
    },
    {
      "Sid": "SCNMasterKEK",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::<account>:role/<scn-role>" },
      "Action": ["kms:GenerateDataKey", "kms:Decrypt"],
      "Resource": "*",
      "Condition": {
        "StringEquals": { "kms:EncryptionContext:scn:purpose": "root-wrap" }
      }
    },
    {
      "Sid": "SCNNothingElse",
      "Effect": "Deny",
      "Principal": { "AWS": "arn:aws:iam::<account>:role/<scn-role>" },
      "Action": ["kms:Encrypt", "kms:ReEncrypt*", "kms:CreateGrant", "kms:GenerateDataKeyWithoutPlaintext"],
      "Resource": "*"
    }
  ]
}
```

Whoever can act as `<scn-role>` can open every root this key seals: at Tier 1 the host is trusted. SCNs that must not
fall together (two parties of one vault, for example) each get their own role and key.

## IAM policy of the SCN role

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": [
        "arn:aws:s3:::<bucket>/immutable/prod/*",
        "arn:aws:s3:::<bucket>/mutable/prod/*",
        "arn:aws:s3:::<bucket>/prod/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::<bucket>"
    }
  ]
}
```

The three resources are the prod SCNs' write-once objects (`immutable/`), the objects they rewrite (`mutable/`) and the
files at the top of each SCN's prefix (lock, health check), the same for every SCN. `s3:ListBucket` is needed so that S3
answers "not found" (404) for an object that doesn't exist instead of "access denied" (403): the SCN checks for its root
file that way. The KMS permissions come from the key policy above.

## Bucket protection (required)

The root files are the only copies of the SCN's master secret, which every key derives from (identity key, secure
store, shares). If they are deleted, every share of the SCN is unreadable for good, whatever happens to the KMS
key. The SCN itself never overwrites or deletes anything under `immutable/` (roots, shares, trust files, identity
key), but anyone with write access to the bucket can, so:

- enable bucket **versioning**, and **Object Lock** (or the deny statements below) for `immutable/*`;
- keep a **backup** of all of `immutable/<prefix>/` outside the bucket, and test restoring it: the roots alone don't
  bring back the identity key, the rules or the shares.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "NoDeletingImmutableObjects",
      "Effect": "Deny",
      "Principal": "*",
      "Action": ["s3:DeleteObject", "s3:DeleteObjectVersion"],
      "Resource": "arn:aws:s3:::<bucket>/immutable/*"
    },
    {
      "Sid": "ImmutableObjectsAreCreateOnly",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::<bucket>/immutable/*",
      "Condition": { "Null": { "s3:if-none-match": "true" } }
    }
  ]
}
```

Everything the SCN rewrites (secure store, certificate) is under `mutable/`, so a lifecycle rule
on that prefix can expire its old versions without touching `immutable/`.

## What to expect in CloudTrail

- **Boot of a new SCN:** one `GenerateDataKey` (a check that the key and the role work; nothing is written).
  A wrong key policy or role stops the SCN here, before its first handshake.
- **First handshake:** another `GenerateDataKey`, and `immutable/<prefix>/root/v0.json` with `"level": 200`,
  `"setup": "aws-kms"`, `encryptedMasterKEK.provider = "aws-kms"` and `keyRef` = the key ARN.
- **Every later boot:** one `Decrypt`.
- **Join and every trust update:** one `Decrypt` of the current root and one `GenerateDataKey` for
  `root/v<n>.json`, with `scn:trustVersion = n` and `scn:genesis` = the corporate's genesis hash.
- **Every call** shows the encryption context `scn:id`, `scn:genesis`, `scn:trustVersion` and
  `scn:purpose` = `root-wrap`.

## Limits

- Tier 1 protects against leaked files and copies, not against someone with root access to the running host:
  while the SCN runs, the master secret is in its memory. That is what Tier 2 (an enclave) adds.
- Tier 1 protects against RoxCustody's services, and trusts the SCN's code. Install only the `install-scn.sh` of a
  release from RoxCustody: it runs the image by its digest, which RoxCustody checks is rebuilt from the release's source
  before publishing it. Tier 2 also fixes which code may open the master secret: KMS opens it only for code whose PCR0
  your key policy allows.
- A new SCN takes its key from `KMS_KEY_ARN`: your admins check it's yours before they sign the SCN in.
