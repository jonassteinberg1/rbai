# RBAI: Static Website on S3 + CloudFront

## Gas Town Orchestration Rules

**CRITICAL: The Mayor must NOT write code directly.** The Mayor is a coordinator. Follow this workflow:

1. Break this prompt into discrete beads (issues) -- e.g., "build site HTML/CSS", "write Terraform infra", "write deploy.sh", "write e2e.sh", "create .gitignore".
2. Create a convoy grouping all beads.
3. Sling each bead to a Polecat worker agent. Let the Polecats do all development work.
4. Monitor Polecat progress via convoy status. Intervene only to unblock or reassign stuck work.
5. When all Polecats report completion, wait for the refinery to merge ALL MRs and confirm the merge queue is empty.
6. **CRITICAL -- PUSH TO REMOTE**: After the refinery has merged all MRs and the queue is empty, the Mayor MUST run `git push origin main` from the refinery rig directory (`~/gt/rbai_app/refinery/rig/`) to push all merged code to the remote GitHub repository. **The pipeline cannot proceed until the code is on the remote.** Verify the push succeeded before reporting done.
7. Verify the artifact contract (all required files exist and are valid on remote main), then report done.

The Mayor's job is to plan, delegate, track, verify, and **ensure code is pushed to remote** -- never to write application code, Terraform, or shell scripts directly.

## Overview

Build a production-quality static website hosted on AWS S3 with CloudFront CDN distribution. This is a simple, clean marketing-style landing page for a fictional product called "Bolt Analytics" -- a data analytics dashboard SaaS.

## Requirements

### Application

- Single-page static website (HTML, CSS, JS -- no framework needed)
- Clean, modern design with responsive layout
- Content: hero section, features grid (3-4 features), pricing cards, footer
- Use a professional color scheme (dark navy + electric blue accent)
- No external CDN dependencies -- all CSS/JS must be local/inline
- Must work without JavaScript (progressive enhancement)

### Infrastructure (Terraform)

**All Terraform must be in the `infra/` directory and fully parameterized.**

Required Terraform variables (in `infra/variables.tf`):
- `account_id` -- AWS account ID (no default)
- `region` -- AWS region (default: us-east-1)
- `project_name` -- project identifier (default: rbai-demo)

**CRITICAL -- S3 bucket naming**: S3 bucket names are globally unique. To avoid collisions between pipeline runs, **every bucket name MUST include the `account_id` variable** -- e.g., `"${var.project_name}-site-${var.account_id}"`. Never use just `project_name` alone for bucket names.

Required resources:
- S3 bucket for static hosting (bucket name MUST include account_id for global uniqueness)
- S3 logging bucket (bucket name MUST include account_id)
- S3 bucket policy for CloudFront OAI access
- CloudFront distribution with S3 origin
- CloudFront Origin Access Identity
- Outputs: `website_url` (must be a full HTTPS URL, e.g. `"https://${aws_cloudfront_distribution.site.domain_name}"` -- NOT just the bare domain), `bucket_name`, `distribution_id`

**CRITICAL**: Do NOT hardcode any account-specific values. Do NOT commit `terraform.tfvars`. Add `terraform.tfvars` to `.gitignore`.

### Scripts

#### `scripts/deploy.sh`
- Must be executable (`chmod +x`)
- Must pass `shellcheck` with zero errors
- Steps: `terraform init`, `terraform apply -auto-approve`, sync site files to S3, invalidate CloudFront cache
- Must use `set -euo pipefail`
- Must read tfvars from `infra/terraform.tfvars` (CI generates this)

#### `scripts/e2e.sh`
- Must be executable (`chmod +x`)
- Must pass `shellcheck` with zero errors
- Must use `set -euo pipefail`
- Must output results to `basis/e2e-results.json` in format: `{"passed": N, "failed": N, "tests": [...]}`
- Must exit non-zero if any test fails
- Tests to implement:
  1. CloudFront distribution returns HTTP 200
  2. Response contains expected page title
  3. Response headers include proper cache-control
  4. S3 bucket is not publicly accessible (only via CloudFront)
  5. HTTPS redirect works (CloudFront should enforce HTTPS)

### Directory Structure

```
rbai-static-site/
├── .gitignore              # Must exclude terraform.tfvars, .terraform/, *.tfstate*
├── infra/
│   ├── main.tf             # S3 bucket, CloudFront, OAI
│   ├── variables.tf        # account_id, region, project_name
│   ├── outputs.tf          # website_url, bucket_name, distribution_id
│   └── provider.tf         # AWS provider config using var.region
├── scripts/
│   ├── deploy.sh           # Build + deploy (shellcheck clean)
│   └── e2e.sh              # End-to-end tests (shellcheck clean)
├── site/
│   ├── index.html          # Landing page
│   ├── styles.css          # Stylesheet
│   └── app.js              # Minimal JS (progressive enhancement)
└── basis/                  # Created by pipeline, not committed
    ├── manifest.json
    ├── outputs.json
    ├── e2e-results.json
    └── security-audit.json
```

### Security Standards (Checkov-Compliant)

All Terraform **must pass `checkov -d infra/` with zero failed checks**. This is enforced by the CI pipeline. The following specific Checkov rules MUST be satisfied:

**S3 buckets (both site and logs buckets):**
- `CKV2_AWS_62`: S3 event notifications must be enabled -- add `aws_s3_bucket_notification` for each bucket (can be empty notification config)
- `CKV2_AWS_61`: S3 lifecycle configuration must exist on the site bucket -- add `aws_s3_bucket_lifecycle_configuration` with at least a noncurrent version expiration rule. **IMPORTANT**: every lifecycle rule MUST have a `filter {}` block (even if empty) or Terraform will error.
- `CKV_AWS_144`: S3 cross-region replication must be configured -- add `aws_s3_bucket_replication_configuration` with a destination bucket, OR add a checkov skip comment `#checkov:skip=CKV_AWS_144:Single-region demo` on the bucket resource
- `CKV_AWS_300`: S3 logging bucket must have lifecycle configuration (already required above for logs bucket)
- Block all public access (BlockPublicAcls, BlockPublicPolicy, IgnorePublicAcls, RestrictPublicBuckets)
- Enable versioning
- Enable server-side encryption with KMS using `aws:kms` algorithm (do NOT create a custom KMS key -- use the default `aws/s3` managed key to avoid KMS key policy complexity)
- **Do NOT use `aws_s3_bucket_acl` resources** -- ACLs are disabled by default on new S3 buckets and will fail. Use bucket policies instead for access control.

**CloudFront distribution:**
- `CKV_AWS_174`: CloudFront must use minimum TLS 1.2 -- set `minimum_protocol_version = "TLSv1.2_2021"` in `viewer_certificate`
- `CKV_AWS_68`: CloudFront must have WAF associated -- add `web_acl_id` referencing an `aws_wafv2_web_acl` resource
- `CKV_AWS_310`: CloudFront must have origin failover configured -- add an `origin_group` with failover criteria
- `CKV_AWS_374`: CloudFront must have `response_headers_policy_id` set -- create an `aws_cloudfront_response_headers_policy` with security headers (Strict-Transport-Security, X-Content-Type-Options, X-Frame-Options, etc.) and reference it in the default cache behavior
- `CKV2_AWS_42`: CloudFront must have `default_root_object` set (already required)
- `CKV2_AWS_32`: CloudFront must have a response headers policy (same as CKV_AWS_374)
- `CKV2_AWS_47`: CloudFront must have logging enabled -- include `logging_config` block. **IMPORTANT**: The logs bucket for CloudFront logging MUST have `aws_s3_bucket_ownership_controls` with `object_ownership = "BucketOwnerPreferred"` because CloudFront writes logs via ACLs. Set this BEFORE any public access block. Do NOT create `aws_s3_bucket_acl` resources -- the ownership control is sufficient.
- Enforce HTTPS (redirect HTTP to HTTPS via `viewer_protocol_policy`)

**WAF logging:**
- If creating a CloudWatch log group for WAF, do NOT use a custom KMS key for encryption. Either leave encryption unset or use the default. Custom KMS keys require complex key policies for `logs.amazonaws.com` that are error-prone.
- WAF log group name MUST start with `aws-waf-logs-` (AWS requirement).

**General:**
- Do NOT create custom `aws_kms_key` resources. Use the default AWS-managed keys (`aws/s3`) for S3 encryption. Custom KMS keys require complex IAM policies that are fragile in ephemeral sandbox accounts.
- Do NOT use `aws_s3_bucket_acl` resources anywhere. ACLs are deprecated on new buckets.
- No secrets or credentials in any committed files
- All resources must use `aws_s3_bucket_public_access_block`
- Use OAI for CloudFront-to-S3 access (no public bucket policies)

### Quality Standards

- HTML must be valid and semantic
- CSS must be clean and use custom properties (CSS variables)
- All scripts must use `set -euo pipefail` and pass shellcheck
- Terraform must pass `terraform validate` and `terraform fmt -check`
