# GitHub Pages cutover for jhuk.tech

The GitHub Pages workflow is merged, and GitHub reported a successful deployment
from `main`. The custom-domain cutover is pending. AWS remains the production
host until Namecheap DNS is switched. [Deployment run](https://github.com/jhukdk/blog-migration/actions/runs/47985423966)

## Before changing DNS

- [ ] Open the [GitHub Pages site](https://jhukdk.github.io/blog-migration/).
  Confirm the homepage opens the posts list, a dated article renders with its
  images and styles, search works, and a missing path shows the custom 404.
- [ ] In Namecheap, record the current website DNS records and their TTLs for
  `@` and `www`. Keep these values for rollback. Leave the AWS distribution
  and its deployment workflow active.
- [ ] Verify `jhuk.tech` in the GitHub account's Pages settings. Add the TXT
  record GitHub supplies at Namecheap and retain it after verification.
  [GitHub domain verification](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages)

## Connect the domain

- [ ] In the repository's [Pages settings](https://github.com/jhukdk/blog-migration/settings/pages),
  set the custom domain to `jhuk.tech`.
- [ ] The maintainer updates the website records in Namecheap. Set the apex
  `@` records to GitHub Pages' documented values and set `www` to a CNAME
  targeting `jhukdk.github.io`. Remove conflicting old website records for
  those names, including any old IPv6 records. Preserve mail and verification
  records. [GitHub DNS instructions](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)
- [ ] When GitHub reports that the certificate is ready, enable **Enforce
  HTTPS**. Then run **Build and deploy GitHub Pages** from `main` so Hugo
  generates links and canonical URLs for `https://jhuk.tech/`.
  [Pages workflow](https://github.com/jhukdk/blog-migration/actions/workflows/pages.yml)

## Verify production

- [ ] Open `https://jhuk.tech/` and confirm it lands on `/posts/`. GitHub
  Pages serves an HTML redirect at the homepage.
- [ ] Open `https://www.jhuk.tech/` and a dated article on the `www` host.
  Confirm both redirect to the matching paths on the HTTPS apex.
- [ ] Check a dated article, its images and styles, search, and a missing URL
  on `jhuk.tech`. Confirm the missing URL returns HTTP 404 and a dated
  article's canonical URL uses `https://jhuk.tech/`.

If production checks fail and the issue cannot be fixed promptly, restore the
saved website DNS records at Namecheap so traffic returns to CloudFront.
Recheck HTTPS and a dated article after DNS caches expire.

## Retire AWS after verification

- [ ] Confirm the production checks pass after DNS caches have expired.
- [ ] Disable the AWS deployment workflow when the maintainer is ready to
  close the rollback window.
- [ ] Have the maintainer review a separate Terraform cleanup plan for the
  old AWS hosting resources, including any shared resources and retention
  requirements.
