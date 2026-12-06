# C2Q Group — Website (c2q.in)

This is a static website: plain HTML, CSS and JavaScript, with no build step. It is meant to be hosted free on **Cloudflare Pages**.

## Structure

```
C2Q_App/
├── index.html          Home
├── c2q-labs.html       Brands → C2Q Labs        (served at /c2q-labs)
├── laddu-pattu.html    Brands → Laddu Pattu     (served at /laddu-pattu)
├── contact.html        Contact Us               (served at /contact)
├── 404.html            Not-found page
├── assets/
│   ├── css/styles.css  All styles (brand colours are at the top, in :root)
│   ├── js/main.js      Menu, dropdown, scroll animations, copy-email
│   └── img/            Logo and favicons
├── _headers            Cloudflare security and cache headers
├── robots.txt, sitemap.xml, site.webmanifest
```

To preview it locally, double-click `index.html`.

The four pages share one header and footer. If you change a menu item, change it in all five `.html` files.

## Deploy free on Cloudflare Pages

### 1. Move the domain's DNS to Cloudflare
1. Sign up at https://dash.cloudflare.com, choose **Add a domain**, enter `c2q.in` and pick the **Free** plan.
2. Cloudflare will show you two nameservers (for example `xxx.ns.cloudflare.com`).
3. In GoDaddy, go to **My Products → c2q.in → DNS → Nameservers → Change → "I'll use my own nameservers"** and enter the two Cloudflare nameservers.
4. Wait until Cloudflare shows the domain as **Active**. This usually takes minutes, but can take up to 24 hours.

### 2. Create the Pages project
**Option A: direct upload (simplest)**
1. In Cloudflare, go to **Workers & Pages → Create → Pages → Upload assets**.
2. Name the project `c2q`, then drag in the **contents** of this `C2Q_App` folder.
3. Choose **Deploy**. The site will be live at `https://c2q.pages.dev`.

**Option B: from GitHub (redeploys every time you push)**
1. Push this folder to a GitHub repository.
2. Go to **Workers & Pages → Create → Pages → Connect to Git** and select the repository.
3. Set the framework preset to **None**, leave the build command empty, and set the output directory to `/`.

### 3. Attach the domain
In the Pages project, go to **Custom domains → Set up a custom domain** and add `c2q.in`. Then add `www.c2q.in` as well.
To send `www` visitors to `c2q.in`, go to **Rules → Redirect Rules** and use the template "Redirect from WWW to root".

### 4. Set up the email addresses (free)
The site links to `labs@c2q.in` and `laddupattu@c2q.in`. These addresses do not work until you set them up:
1. In Cloudflare, go to **c2q.in → Email → Email Routing → Get started**.
2. Create the address `labs` and forward it to your personal inbox. Do the same for `laddupattu`.
3. Let Cloudflare add the MX and TXT DNS records it asks for.

Email Routing only **receives** mail. To **reply** from these addresses, set up "Send mail as" in Gmail through an SMTP provider, or use a paid mailbox such as Google Workspace or Zoho Mail.

## Editing tips
- **Colours** are in the `:root` block at the top of `assets/css/styles.css`. They were taken from the logo: orange, green and blue.
- **Font:** Plus Jakarta Sans, loaded from Google Fonts.
- **Logo:** `assets/img/c2q-logo.png`. To change it, replace that file with one of the same name.
