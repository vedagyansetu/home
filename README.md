# VedaGyanSetu Research Solutions — Website

A responsive, static website for VedaGyanSetu Research Solutions. It uses vanilla HTML/CSS/JavaScript and JSON content files, is deployable on Vercel, and stores images in the GitHub repository.

## 1. What's included

- Premium navy, white and royal-blue visual system; responsive desktop/tablet/mobile layout.
- Content files in `data/` for company, settings, services, projects, team, testimonials and FAQ.
- Global section visibility flags in `data/settings.json` and item-level `visible` flags in content JSON.
- Actual and demonstration project distinction. Current examples are labelled demonstration; no client engagements are claimed.
- Team section enabled, with no fabricated staff profiles. Add confirmed profiles to `data/team.json`.
- Contact form for Indian and international enquiries.
- Google Apps Script backend in `apps-script/Code.gs` for Google Sheets storage, business email notification and automatic acknowledgement.
- SEO title, description, canonical, Open Graph, Twitter card, JSON-LD Organization/WebSite/WebPage, robots.txt and sitemap.
- Privacy policy starter page. Review and customize it for your legal requirements before launch.

## 2. Run locally

No build step or package installation is required.

1. Open the folder in VS Code.
2. Start a local static server (for example, VS Code Live Server).
3. Visit the local URL shown by the server.

Do not open `index.html` directly with `file://`; the browser needs HTTP to load the JSON files.

## 3. GitHub and Vercel deployment

1. Create a GitHub repository, e.g. `vedagyansetu-website`.
2. Upload/push the contents of this folder to the repository root.
3. In Vercel, import the GitHub repository.
4. Select **Other** as the framework preset if asked.
5. Leave Build Command empty and set Output Directory to `.` (root static files).
6. Deploy. Every commit to the production branch will trigger a new deployment.
7. Add your custom domain in Vercel when you have purchased/configured it.

### Replace the domain placeholder

Before launch, replace every `https://YOUR-DOMAIN.example` in:
- `index.html` (canonical and social URLs)
- `data/settings.json` (`siteUrl`)
- `public/robots.txt`
- `public/sitemap.xml`
- `privacy-policy.html` (canonical)

Use the exact canonical hostname, either with or without `www`, consistently. Update `data/settings.json` `siteUrl` to the same origin.

## 4. Content maintenance

Edit JSON files in GitHub and commit the changes. Vercel deploys them automatically. This is not a live CMS: a commit and deployment are required for public changes.

### Hide or show whole sections

Edit `data/settings.json`:

```json
"sections": {
  "hero": true,
  "about": true,
  "services": true,
  "whyChooseUs": true,
  "projects": true,
  "team": true,
  "stats": false,
  "testimonials": false,
  "process": true,
  "faq": true,
  "contact": true
}
```

`true` displays a section; `false` hides it and its navigation link where applicable. Content remains in JSON.

### Hide an individual item

Set its `visible` property to `false` in `services.json`, `projects.json`, `team.json`, `testimonials.json` or `faq.json`. This hides only that item.

### Add a project

Add an object to `data/projects.json` `items` array. Required fields: `id`, `title`, `category`, `type` (`actual` or `demonstration`), `visible`, `description`, `technologies`, `image`. For actual projects, publish only with client permission and accurate information. Keep demonstration projects clearly labelled.

### Add a team member

Add an object to `data/team.json` `items` array with `id`, `name`, `role`, `bio`, `image`, and `visible`. Only publish confirmed people and approved biographies/photos.

### Add images

Upload optimized SVG, WebP or AVIF images into `public/images/...`. Reference them in JSON with root-relative paths such as `/images/projects/new-project.webp`. Use descriptive file names and meaningful alt text where the template supports it. Keep photos compressed; don't commit huge originals.

## 5. Google Sheets + Apps Script form setup

### A. Create the spreadsheet

1. Sign in to the Google account that will own the business enquiry data and automation. Prefer the official business Google account.
2. Create a spreadsheet named `VedaGyanSetu – Client Enquiry Management`.
3. Copy the spreadsheet ID from its URL. It is the part between `/d/` and `/edit`.

The Apps Script initialization function creates these tabs and headers:
- `Enquiries`
- `Settings`
- `Activity Log`

### B. Create Apps Script

1. In the spreadsheet, select **Extensions → Apps Script**.
2. Replace the editor contents with `apps-script/Code.gs`.
3. Open **Project Settings → Script Properties** and add:

| Property | Value |
|---|---|
| `SPREADSHEET_ID` | The spreadsheet ID copied above |
| `NOTIFICATION_EMAIL` | `vedagyanseturesearchsolutions@gmail.com` |
| `ALLOWED_ORIGIN` | Your exact website origin, e.g. `https://www.yourdomain.com` (no trailing slash) |
| `ACK_ENABLED` | `true` |

4. Save. Select `setupVedaGyanSetu` in the function dropdown and Run it. Authorize access to the spreadsheet and email when Google prompts you.
5. Check that the three tabs were created.

### C. Deploy the web app

1. Select **Deploy → New deployment**.
2. Select type **Web app**.
3. Description: `VedaGyanSetu enquiry endpoint`.
4. Execute as: **Me**.
5. Who has access: **Anyone** (the public website must be able to submit without Google login).
6. Deploy and complete authorization if prompted.
7. Copy the Web app URL ending in `/exec`.
8. Paste it into `data/settings.json` as `contact.appsScriptEndpoint`, commit and deploy the website.

Do not use a `/dev` test URL in production. If you edit Apps Script after deployment, create a new version and update the deployment as required.

### D. Verify the website origin

`ALLOWED_ORIGIN` must exactly match the production website origin, including `https://` and `www` if used. The script returns a browser message only to that origin. For Vercel preview deployments, either use a separate test deployment/configuration or temporarily configure the preview origin for testing; restore the production origin before launch.

### E. Test end to end

1. Submit a real test enquiry with an email address you control.
2. Confirm a new row appears in `Enquiries` with a `VGS-YYYY-0001` style reference.
3. Confirm the business notification reaches `vedagyanseturesearchsolutions@gmail.com`.
4. Confirm the submitter receives the acknowledgement.
5. Check `Activity Log` and email status columns if anything fails.
6. Test invalid email, missing required fields, honeypot and repeated submissions.

The Apps Script form endpoint uses a hidden iframe and a postMessage response to avoid relying on a cross-origin fetch response. Test it on the actual deployed domain and browsers before advertising the form.

## 6. Email and quota notes

- Notification and acknowledgement messages are sent by the Google account that owns/executes the Apps Script, subject to Google Apps Script/MailApp quotas.
- `NOTIFICATION_EMAIL` is the destination for business notifications; it does not automatically change the sender identity.
- If you need a different From address, configure and verify a Gmail send-as alias and adapt the script only after testing it.
- The current basic rate limiter limits repeated submissions by email address using Apps Script cache. It is not a full anti-bot/WAF solution. For higher traffic, add a dedicated anti-abuse service or move the endpoint to a serverless backend with stronger rate limiting.
- The public endpoint is intentionally public. Never put passwords, API keys, OAuth tokens or private credentials in website JSON or frontend JavaScript.

## 7. SEO launch checklist

- Replace domain placeholders and confirm canonical host.
- Verify all content is accurate; remove any unverified claims and placeholders.
- Add genuine company social URLs and business contact details when confirmed.
- Add Google Search Console property and submit `/sitemap.xml`.
- Test JSON-LD with Google's Rich Results Test and Schema Markup Validator.
- Test mobile performance with PageSpeed Insights.
- Use original helpful service/project content; metadata alone does not guarantee rankings.
- Keep sitemap entries limited to canonical, public, indexable pages.

## 8. Important before going live

- Confirm company legal details and business address if you intend to publish them.
- Add a real phone/WhatsApp number only if you want it public.
- Replace the generated abstract illustrations with approved company/project/team images as they become available.
- Review the privacy policy for applicable Indian and international privacy requirements. The supplied page is a starter, not legal advice.
- Do not publish fake testimonials, invented team members, fabricated statistics or demonstration projects as actual client work.
