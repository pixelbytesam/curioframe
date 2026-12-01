# CurioFrame Official Website

Standalone public website and Google OAuth / YouTube API compliance documentation for **CurioFrame**, hosted as plain static HTML and CSS.

- **Target Repository:** `https://github.com/pixelbytesam/curioframe`
- **Proposed Website URL:** `https://pixelbytesam.github.io/curioframe/`
- **Proposed OAuth URLs (after deployment & domain resolution):**
  - Homepage: `https://pixelbytesam.github.io/curioframe/`
  - Privacy Policy: `https://pixelbytesam.github.io/curioframe/privacy.html`
  - Terms of Service: `https://pixelbytesam.github.io/curioframe/terms.html`

> **Important:** All target URLs above are **proposed** until the repository is pushed and GitHub Pages deployment is verified. Deploying this static website does **not** by itself guarantee Google OAuth verification or YouTube API Services compliance audit approval.

---

## Pre-Deployment Checklist (Required Before Pushing)

Before committing and pushing to GitHub, replace the two placeholder strings across all HTML files:

1. `[INSERT ACTUAL CHANNEL URL]` — Replace with your official CurioFrame YouTube channel URL (for example, `https://www.youtube.com/@CurioFrame`).
2. `[INSERT PUBLIC EMAIL]` — Replace with your public contact email address (also used for OAuth User Support / Developer Contact).

Quick PowerShell check to locate all placeholders from `D:\curioframe`:

```powershell
Select-String -Path *.html -Pattern "INSERT ACTUAL CHANNEL URL|INSERT PUBLIC EMAIL"
```

---

## Local Preview

Open `index.html` directly in a browser, or run a local static HTTP server from `D:\curioframe`:

```powershell
python -m http.server 8080
```

Then visit `http://localhost:8080/`.

---

## GitHub Pages Deployment Commands

Run these commands inside `D:\curioframe` only after reviewing the files and replacing the placeholders above:

```powershell
git init -b main
git add .
git commit -m "Initial CurioFrame official website and compliance pages"
git remote add origin https://github.com/pixelbytesam/curioframe.git
git push -u origin main
```

### Enable GitHub Pages

1. Open `https://github.com/pixelbytesam/curioframe` on GitHub.
2. Go to **Settings** -> **Pages**.
3. Under **Build and deployment** -> **Source**, choose **Deploy from a branch**.
4. Select branch **`main`** and folder **`/ (root)`**, then click **Save**.
5. Wait for the GitHub Pages workflow to finish, then verify `https://pixelbytesam.github.io/curioframe/` and `https://pixelbytesam.github.io/curioframe/privacy.html` return HTTP `200 OK` publicly.

---

## Google OAuth & YouTube API Compliance Notes

### 1. Critical GitHub Pages Limitation for Google OAuth External Production Mode

Google Cloud's OAuth consent screen requires every domain in **Authorized domains** (including domains used in the App Home Page URI, Privacy Policy URI, and Terms of Service URI) to be a **Top Private Domain** verified by you in **Google Search Console**.

- Because `github.io` is on the Public Suffix List (a shared hosting suffix), **Google Cloud Console rejects `pixelbytesam.github.io` in Authorized domains** when configuring External Production Mode brand verification.
- The same Public Suffix List restriction generally applies to other free shared subdomains such as `*.pages.dev`, `*.netlify.app`, and `*.vercel.app`.

### 2. Practical Paths & Legitimate Free / Low-Cost Options

1. **Stay in Google OAuth `Testing` Mode (Free, No Domain Verification Required):**
   - Because `CurioFrame Automation` is a private, single-owner **Desktop app** (loopback `127.0.0.1` + PKCE), keeping the Google Cloud OAuth consent screen in **Testing** mode with your channel Google account added under **Test users** requires **no Authorized Domain verification** and **no brand/scope review**.
   - Limitation: In Testing mode, OAuth refresh tokens expire every **7 days**, requiring periodic re-authorization.
2. **Use a Personally Owned Custom Domain on GitHub Pages (Required for External Production Mode):**
   - To publish an External app to **In production** and complete Google OAuth Brand Verification + Sensitive Scope Verification (`youtube.upload`, `youtube.force-ssl`), attach a custom domain that you control via DNS (for example, `curioframe.example` or `www.curioframe.example`).
   - **Legitimate free/low-cost sources:**
     - **GitHub Student Developer Pack** (if eligible as a student): includes free 1-year domain offers from participating registrar partners.
     - **At-cost domain registration** (e.g., Cloudflare Registrar, Porkbun, or Namecheap) pointed to GitHub Pages via DNS `A`/`CNAME` records.
   - Verify the custom domain as a **Domain property** (DNS TXT record) in **Google Search Console** using the exact same Google Account that holds **Owner** or **Editor** permissions on the Google Cloud project.

### 3. Google OAuth Branding & Verification Checklist (When Using a Verified Custom Domain)

1. In **Google Cloud Console -> APIs & Services -> OAuth consent screen**:
   - Ensure the **App name** matches `CurioFrame` as shown on the homepage.
   - Set **User support email** and **Developer contact information** to your public contact email.
   - Set **Application home page**, **Privacy policy**, and **Terms of service** URLs using your verified custom domain.
   - Add the custom Top Private Domain under **Authorized domains**.
2. Submit **Brand Verification** (automated or Trust & Safety manual review).
3. Submit **Sensitive Scope Verification** for `youtube.upload` and `youtube.force-ssl` (or `youtube.readonly` if captions are disabled), including a concise scope justification and an unlisted/public YouTube demonstration video showing the OAuth grant flow and upload usage.

### 4. YouTube Data API v3 Policy & Audit Notes

- **Official Policies:** Usage must comply with the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy) (including **Limited Use**), the [YouTube API Services Terms of Service](https://developers.google.com/youtube/terms/api-services-terms-of-service), and the [YouTube API Services Developer Policies](https://developers.google.com/youtube/terms/developer-policies).
- **Default Quotas & Audits:** Default YouTube Data API v3 quotas include 10,000 units/day general quota (`videos.insert` also operates with its own upload bucket; `captions.insert` costs 400 units). Requesting a quota increase above default limits requires submitting the **YouTube API Services — Audit and Quota Extension Form**.
- **Public Video Restriction Update:** According to the official YouTube Data API v3 Revision History (November 2, 2026), the earlier July 28, 2020 rule restricting `videos.insert` uploads from unverified API projects to private viewing mode was reversed. However, Google OAuth sensitive-scope verification rules and YouTube API compliance audit / quota rules still apply independently.
