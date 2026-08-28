# ECR setup for the CD workflow

One-time AWS and GitHub configuration that [`.github/workflows/cd.yml`](../.github/workflows/cd.yml)
depends on. The workflow itself creates nothing — if any of this is missing it fails at the
`Configure AWS credentials` or `Build and push` step.

Run these with a profile that has IAM and ECR admin. Substitute your own values:

```bash
export AWS_ACCOUNT_ID=123456789012
export AWS_REGION=ap-south-1
export GH_REPO=Aakarsh183/IntelliDQ
```

---

## 1. Create the two ECR repositories

```bash
for repo in intellidq-backend intellidq-frontend; do
  aws ecr create-repository \
    --repository-name "$repo" \
    --region "$AWS_REGION" \
    --image-scanning-configuration scanOnPush=true \
    --image-tag-mutability MUTABLE
done
```

`scanOnPush` gets you free Basic vulnerability scanning on every push — worth having on a
backend image carrying torch, pyspark and a JRE.

Tag mutability has to stay `MUTABLE` because the workflow pushes a moving `latest` tag
alongside the immutable SHA tag. If you drop `latest` from `cd.yml`, switch these to
`IMMUTABLE` — it makes a SHA tag impossible to overwrite, which is strictly better for
traceability.

## 2. Add a lifecycle policy

Without this, ECR keeps every image forever and the backend is 2.5–3 GB a copy. Storage is
billed per GB-month, so this is the single line that keeps the bill flat.

```bash
cat > /tmp/lifecycle.json <<'JSON'
{
  "rules": [
    {
      "rulePriority": 1,
      "description": "Keep the 15 most recent images; expire the rest",
      "selection": {
        "tagStatus": "any",
        "countType": "imageCountMoreThan",
        "countNumber": 15
      },
      "action": { "type": "expire" }
    }
  ]
}
JSON

for repo in intellidq-backend intellidq-frontend; do
  aws ecr put-lifecycle-policy \
    --repository-name "$repo" \
    --region "$AWS_REGION" \
    --lifecycle-policy-text file:///tmp/lifecycle.json
done
```

`tagStatus: any` deliberately includes tagged images. A rule limited to `untagged` would
never fire here, because every image this workflow pushes carries a SHA tag.

> Before raising `countNumber`, remember that whatever is currently deployed must still
> exist in ECR. If ECS needs to replace a task and the image has been expired, the service
> cannot scale or recover.

## 3. Register GitHub as an OIDC provider

One per AWS account — skip if another repo already set this up (`aws iam
list-open-id-connect-providers` will show it).

```bash
aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com \
  --thumbprint-list 6938fd4d98bab03faadb97b34396831e3780aea1
```

This is what replaces a long-lived `AWS_SECRET_ACCESS_KEY` in GitHub secrets. The runner
presents a signed token proving which repo, branch and workflow it is, and STS exchanges
that for credentials valid for the length of the job.

## 4. Create the role the workflow assumes

The `sub` condition is the security boundary. Scoping it to `ref:refs/heads/main` means a
pull request from a fork — which runs with a different `sub` — cannot assume this role even
though the workflow file is visible to everyone.

```bash
cat > /tmp/trust.json <<JSON
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::${AWS_ACCOUNT_ID}:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:${GH_REPO}:ref:refs/heads/main"
        }
      }
    }
  ]
}
JSON

aws iam create-role \
  --role-name github-actions-intellidq \
  --assume-role-policy-document file:///tmp/trust.json
```

Use `StringEquals`, not `StringLike` with a wildcard. A trust policy of
`repo:${GH_REPO}:*` would let any branch in the repo push to ECR, which defeats the point
of pushing only from `main`.

## 5. Attach a least-privilege push policy

```bash
cat > /tmp/policy.json <<JSON
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "GetAuthToken",
      "Effect": "Allow",
      "Action": "ecr:GetAuthorizationToken",
      "Resource": "*"
    },
    {
      "Sid": "PushToIntelliDQRepos",
      "Effect": "Allow",
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:InitiateLayerUpload",
        "ecr:UploadLayerPart",
        "ecr:CompleteLayerUpload",
        "ecr:PutImage",
        "ecr:BatchGetImage",
        "ecr:GetDownloadUrlForLayer"
      ],
      "Resource": [
        "arn:aws:ecr:${AWS_REGION}:${AWS_ACCOUNT_ID}:repository/intellidq-backend",
        "arn:aws:ecr:${AWS_REGION}:${AWS_ACCOUNT_ID}:repository/intellidq-frontend"
      ]
    }
  ]
}
JSON

aws iam put-role-policy \
  --role-name github-actions-intellidq \
  --policy-name ecr-push \
  --policy-document file:///tmp/policy.json
```

Two statements because `ecr:GetAuthorizationToken` is account-level and does not accept a
repository ARN — putting it in the scoped statement silently denies the login. Everything
else is pinned to these two repositories, so this role cannot touch any other ECR repo in
the account.

`BatchGetImage` and `GetDownloadUrlForLayer` are read actions, included so a push can reuse
layers already present in the registry instead of re-uploading them.

## 6. Configure the GitHub repository

**Settings → Secrets and variables → Actions**

Secret:

| Name | Value |
| --- | --- |
| `AWS_ROLE_ARN` | `arn:aws:iam::<AWS_ACCOUNT_ID>:role/github-actions-intellidq` |

Variables (tab next to Secrets — these are not sensitive and showing them in logs helps
debugging):

| Name | Value |
| --- | --- |
| `AWS_REGION` | e.g. `ap-south-1` |
| `ECR_BACKEND_REPOSITORY` | `intellidq-backend` |
| `ECR_FRONTEND_REPOSITORY` | `intellidq-frontend` |

The role ARN is a secret only by convention — it embeds the account ID, and nothing can be
done with it without a matching OIDC token. Storing it as a secret keeps the account ID out
of public logs.

## 7. Verify

Trigger the workflow manually from the Actions tab (**CD → Run workflow**) rather than
waiting for a merge. Then confirm both images landed:

```bash
for repo in intellidq-backend intellidq-frontend; do
  aws ecr describe-images \
    --repository-name "$repo" \
    --region "$AWS_REGION" \
    --query 'sort_by(imageDetails,&imagePushedAt)[-1].{tags:imageTags,pushed:imagePushedAt,mb:imageSizeInBytes}'
done
```

To pull one locally:

```bash
aws ecr get-login-password --region "$AWS_REGION" \
  | docker login --username AWS --password-stdin "$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com"

docker pull "$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/intellidq-backend:latest"
```

---

## Troubleshooting

**`Not authorized to perform sts:AssumeRoleWithWebIdentity`** — the `sub` in the trust
policy does not match the run. A `workflow_dispatch` run on a branch other than `main` has
`sub` = `repo:.../ref:refs/heads/<that-branch>` and is correctly refused. Check the exact
claim in the run's `Configure AWS credentials` log.

**`Credentials could not be loaded`** — the job is missing `permissions: id-token: write`,
so no OIDC token was minted.

**`name unknown: The repository ... does not exist`** — step 1 was skipped, the variable
holds a typo, or the repo exists in a different region than `AWS_REGION`.

**`image manifest ... not supported`** when a deploy target pulls the image — something
re-enabled buildx provenance. `provenance: false` in `cd.yml` exists to prevent it.

**Push is slow (~10-15 min for the backend)** — expected on the first run. Actions caches
are readable only from the same ref or the default branch, and `ci.yml` never runs on
`main`, so the first CD build cannot reuse a PR's cache. Subsequent runs hit the cache the
previous CD run wrote.
