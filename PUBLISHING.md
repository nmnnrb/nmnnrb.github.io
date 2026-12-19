# Portfolio and AdMob verification · Website deployment

[**nmnnrb/nmnnrb.github.io**](https://github.com/nmnnrb/nmnnrb.github.io) · Reviewed main at `6332c0c` on 19 December 2026. This is a source and configuration review. Build, device, provider and account checks still need to be run for your release.

[Hosting](#hosting-this-project)

Project references — [README.md](README.md)

This checkout is a web project. Browser deployment uses the hosting steps below. Play Console app bundles and native AdMob identifiers apply to a separate Android product.

## Hosting this project

**Prepare the website files first.** The repository contains `portfolio.zip`, `app-ads.txt` and a `CNAME` but no root HTML page. The ZIP includes a nested Git directory and dependencies. Never serve the whole archive as the site.

1. Extract privately. Create a new `site/` folder in the checkout. Copy only the reviewed website files from the inner `portfolio/` directory into it, keeping `index.html`, `script.js`, `style.css`, `dist/output.css`, `img/` and `youtube.svg` at their correct relative paths. Check linked downloads, spelling and capitalization. Exclude `.git`, `node_modules`, editor files, archives, private files and credentials.
2. Review your existing `app-ads.txt` against AdMob → Apps → View all apps → app-ads.txt. Keep legitimate seller lines, copy it into `site/app-ads.txt` and add the final privacy policy pages and support links. Commit only the reviewed site assets to the deployment branch. This guide does not extract or publish them.
3. The tracked `CNAME` resembles a DNS instruction. A GitHub Pages CNAME file accepts just one custom hostname, e.g. `www.example.com`. Check current Pages and DNS settings before changing anything. Keep the file outside the Render publish directory. Choose one canonical host.

| Render field | Enter |
| --- | --- |
| New service | Static Site |
| Name | `developer-portfolio` or another available name |
| Git branch | `main` once the required source or export is there |
| Root Directory | `site` |
| Build Command | `test -f index.html && test -f app-ads.txt` |
| Publish Directory | `.` |
| Environment | None |
| Start, port, disk and server region | Leave unset for the static site |
| Auto-deploy | Off during verification, then optionally on after pushes |

Open the site, click every navigation link, check the CSS and images, then request `/app-ads.txt` signed out. It should return the text file over HTTPS. Set the same developer site under each corresponding Play listing, wait for crawling and request verification in AdMob. A seller file alone does not integrate ads. For future updates change the source, rebuild CSS if needed, replace only reviewed files, deploy and recheck all public policy URLs.

### Hosting, DNS and launch checks

1. **Choose the host before buying anything.** [Render](https://dashboard.render.com/) supplies an HTTPS `onrender.com` address. A static site serves exported files. A Web Service runs a process. A Background Worker runs jobs without a public URL. Choose the recipe above, including its release restrictions. Use [pricing](https://render.com/pricing) to total monthly compute for each service, storage, databases, traffic, backups and build minutes. Set billing alerts. [Free compute](https://render.com/docs/free) can sleep and local writes can disappear. Keep customer records and uploads on backed-up persistent storage.
2. **Connect GitHub**. Sign in, enable two-factor authentication, create or select a workspace and optionally a project. Choose New → the service type above → Git Provider → GitHub → Configure. Grant access to this repository, including private access if needed. Choose the owner/repository shown at the top. Choose a unique service name and the tested branch. Leave root blank for the repo root. Paths and commands are relative to the selected root. Use a nearby permitted region for compute and its database.
3. **Fill the form**. Use the runtime and commands in the recipe. Static sites need a publish directory containing `index.html` and no start command. A Docker service uses its Dockerfile and context, with Docker Command left blank to run CMD unless specified. A Node web process must listen on `0.0.0.0` and the service port. Set the instance type, one instance initially, health path if supplied, and any required persistent disk **before** the first data write.
4. **Environment → Add variable**. Enter each key and its value separately without shell `export`, wrapping quotes or copied equals signs. Use Secret Files for required private files. Omit optional keys until configured. Browser bundles, public prefixes and static assets are readable by visitors. Use separate test and production credentials. Leave advanced filters, pre-deploy command and Docker command blank unless required above. Turn automatic deploys and previews off for the first review, especially for private apps.
5. **Deploy and verify**. Select Create or Deploy. Follow Events and Logs through clone, install, build and ready. Open the generated URL in a signed-out browser. For a private pilot, restrict access before any public ingress or customer data. A random URL alone offers no access control. Check reloads on nested routes, mobile layout, blocked unauthorized actions, persistence after restart and logs for accidental data exposure.
6. **Optional domain**. At a registrar such as [Porkbun](https://porkbun.com/) or [Cloudflare Registrar](https://www.cloudflare.com/products/registrar/), search the desired name, compare renewal cost and TLD restrictions, purchase under an account you control, verify contact email, enable two-factor authentication and auto-renew. A separate shared-hosting package is unnecessary. Keep existing mail and verification records.
7. **Render → service → Settings → Custom Domains → Add**. Enter just the hostname. At the authoritative DNS provider add the record Render shows. For `www` or `app` this is commonly a CNAME pointing to the assigned service hostname without `https://` or a path. For the apex `@` follow the displayed ALIAS, flattened CNAME or A instructions. Remove only conflicting web records after recording their old values. For a VM use its own DNS and TLS instructions instead. Select Verify and wait for HTTPS. Check the canonical redirect, update OAuth origins, callbacks, allowed hosts and API URLs, then rebuild any client with baked-in URLs.
8. **When updating**. Back up persistent data and test restoration. Use staging with isolated credentials, check migrations and keep older clients compatible. Merge reviewed code into the deployment branch and choose Manual Deploy → Deploy latest commit, or use automatic deploy after validation. Confirm the commit in Events and retest. For a failure redeploy the last good build if compatible with the database. Reverting code does not reverse migrations or restore files. Use versioned assets and check cached clients after a web update.

| Symptom | First check |
| --- | --- |
| Repository missing | Correct GitHub owner, installation access and branch |
| Build fails | Root path, case-sensitive names, runtime and lockfile, missing build-time environment |
| No open port or 502 | Start command, public bind address, port, health path and crash logs |
| Blank site or 404 | Publish folder, index file and asset base paths. Add a rewrite only if the app actually uses client-side routing. |
| Login or API fails | HTTPS hostname, callback path, trusted origins, cookies and server credentials |
| Content vanishes on deploy | Disk mount, database URL, backups and number of writers |

[Static sites](https://render.com/docs/static-sites) · [Web services](https://render.com/docs/web-services) · [Domains](https://render.com/docs/custom-domains) · [Deploys](https://render.com/docs/deploys)

## Keep a release record

| Date | Source commit | Version or deployment ID | Tested by | Result and recovery plan |
| --- | --- | --- | --- | --- |
| Fill at release | | | | |
