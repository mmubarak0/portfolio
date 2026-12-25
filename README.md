# Mohammed Mubarak — Portfolio Website

A responsive static portfolio built with HTML, CSS, and vanilla JavaScript. Designed for GitHub Pages.

## Before publishing
1. Confirm the exact `.me` domain you own at Namecheap.
2. Replace the contact email/social URLs if any have changed.
3. Add a real project screenshot and a public HTM repository/demo if you can share them.
4. Review the wording of the IEEEXtreme result and graduation status before publishing.

## Publish using GitHub Pages
1. Create a new public repository on GitHub, suggested name: `portfolio`.
2. Upload the contents of this folder (not the enclosing folder) to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site.

## Connect your Namecheap domain
Do not change DNS until you have confirmed the exact domain and added it in GitHub Pages.

1. In GitHub, open **Settings → Pages → Custom domain** and enter your exact domain, e.g. `mohammedmubarak.me` (use your actual domain, not this example). Save.
2. In Namecheap, open **Domain List → Manage → Advanced DNS**.
3. If the domain uses Namecheap BasicDNS/PremiumDNS/FreeDNS, add these records:

| Type | Host | Value |
|---|---|---|
| A Record | @ | 185.199.108.153 |
| A Record | @ | 185.199.109.153 |
| A Record | @ | 185.199.110.153 |
| A Record | @ | 185.199.111.153 |
| CNAME Record | www | mmubarak0.github.io |

4. Remove conflicting parking/redirect A or CNAME records for `@` and `www`, but do not delete unrelated mail records (MX, TXT, SPF, DKIM).
5. Add a file named `CNAME` in the repository root containing only your exact apex domain, e.g. `mohammedmubarak.me`. GitHub may create this file when you save the custom domain in Pages settings.
6. After DNS resolves, return to GitHub Pages and enable **Enforce HTTPS**.

DNS changes may take up to 24 hours to propagate. HTTPS certificate provisioning may take additional time.

Official guides:
- https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site
- https://www.namecheap.com/support/knowledgebase/article.aspx/9645/2208/how-do-i-link-my-domain-to-github-pages/

## Important
This site is static and does not require a Node build step. It can be hosted directly from the repository root.
