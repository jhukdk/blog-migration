# .github/workflows — CI/CD

## `deploy.yml`
On push to `main` that touches `site/**` (or via manual `workflow_dispatch`):

1. Checkout, set up Go (Congo is a Hugo Module) and Hugo extended.
2. `hugo --minify --gc` in `/site` (builds with the production `https://jhuk.tech/`
   baseURL from the committed config).
3. Authenticate to AWS via **GitHub OIDC** — assumes the deploy role; no stored keys.
4. `aws s3 sync ./site/public s3://<bucket> --delete`.
5. `aws cloudfront create-invalidation --paths "/*"` on the distribution.

### Required repository variables (Settings → Secrets and variables → Actions → Variables)
| Variable | Value | Source |
|---|---|---|
| `DEPLOY_ROLE_ARN` | OIDC deploy role ARN | `terraform output deploy_role_arn` |
| `CONTENT_BUCKET` | content bucket name | `terraform output content_bucket_name` |
| `DISTRIBUTION_ID` | CloudFront distribution ID | `terraform output cloudfront_distribution_id` |

These are non-secret **Variables** (not Secrets). The role's trust policy already
restricts assumption to this repo's `main` branch, so no AWS keys are ever stored.

## GitHub Pages migration

`pages.yml` builds pull requests and deploys from `main`. In **Settings → Pages**,
use **GitHub Actions** as the source. After the workflow reaches `main`, check
the GitHub Pages URL before changing DNS. Verify the post list, a dated article
and its assets, search, and the custom 404. The Pages artifact uses an HTML
redirect at the homepage because Pages does not support custom HTTP redirects.

For production, verify `jhuk.tech` in the GitHub account's Pages settings,
then add it as the repository's custom domain before changing public DNS.
The maintainer updates only the website records at Namecheap. Use GitHub's
[custom domain instructions](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)
for the apex records and point `www` to `jhukdk.github.io` with a CNAME. Leave mail
and verification records in place. When HTTPS is available, enable enforcement
and rerun the Pages workflow to rebuild with the custom-domain base URL. Verify
HTTPS, the `www` redirect, and existing post URLs before retiring AWS hosting.

The AWS workflow runs during the migration so the existing host stays current.
If cutover fails, restore the previous website DNS records. Once Pages has been
verified on the custom domain, disable the AWS workflow and have the maintainer
review any separate AWS cleanup.
