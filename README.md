# Crystal Clean Services website

Static site for GitHub Pages. No build step.

Live address: https://dmbennison.github.io/Crystal-Clean/

1. Upload everything in this folder to the root of the `main` branch of the `Crystal-Clean` repo
   (include the hidden `.nojekyll` file).
2. Repo Settings > Pages > Deploy from branch > `main` / root.
3. Add the site to Google Search Console (URL prefix) and Bing Webmaster Tools, then submit
   https://dmbennison.github.io/Crystal-Clean/sitemap.xml
4. When you buy a domain: add a `CNAME` file containing the domain, point DNS at GitHub Pages,
   and replace `https://dmbennison.github.io/Crystal-Clean` with the new address in
   index.html, robots.txt, sitemap.xml, llms.txt and every page in `areas/` (each has its address in the canonical link,
   the social-sharing tags and the structured data; a find-and-replace across the whole folder does it).

## Enquiry form (sends encrypted enquiries into the Round Book app)

The form in the "Send us an enquiry" section stays hidden until it is set up, so the site works as before until then.
Each enquiry is encrypted in the visitor's browser with a public key, and only the Round Book app can read it.

The form asks for: name, phone and/or email, the services wanted, their **postcode** (a full UK postcode, tidied to capitals with the usual
space), the **type of property** (Detached, Semi-detached, Terraced, Bungalow, Flat, Business, Other), the **number of bedrooms** (Studio, 1 to 5,
6 or more) and whether they have a **conservatory** (Yes / No), then an optional message and up to 4 photos. Postcode, property type,
bedrooms and conservatory are required, so every enquiry has what is needed to price it. In Round Book they show on the enquiry, and
"Add as customer" / "Make a quote" fill in the property type and the Conservatory add-on (postcode and bedrooms go in the notes). It
needs Round Book 1.390 or later to show them; the worker needs no change. The old "Your area" choice is gone: arriving from an area
page still tells Round Book which area page the visitor came from.

1. **Update the Cloudflare worker** with the newest `worker.js` (it gains the enquiry inbox) and Deploy.
2. **Turnstile (stops bots, free):** Cloudflare dashboard > Turnstile > Add widget. Hostname `dmbennison.github.io`
   (add your own domain too when you buy one). Copy the **Site key** and the **Secret key**.
   - Worker > Settings > Variables and Secrets > add a **Secret** called `TURNSTILE_SECRET` with the secret key.
   - The site key goes in `enquiry-config.js` (step 4).
3. **Round Book:** Sales > Enquiries > Set up website enquiries, then **Copy settings for the website**.
4. **GitHub:** open `enquiry-config.js` in this folder, replace everything with what you copied, put the Turnstile site key
   between the quotes after `turnstileSiteKey:`, and commit. The form appears on the site a minute or so later.
5. If the worker has `ALLOWED_ORIGIN` set, it must include this website's address (and your domain later), separated by commas.

When you buy a domain, also add it to the Turnstile widget's hostnames and to `ALLOWED_ORIGIN`.

**Important:** `enquiry-config.js` holds your own settings (the inbox and the public key from Round Book, and the Turnstile site
key). It is left out of the zips of website updates so that uploading an update can't overwrite it. If the enquiry form ever
disappears from the site, that file has been replaced by the empty one: copy the settings again from Round Book (Sales >
Enquiries > the cog > Website settings > Copy settings for the website), paste them over everything in the file, and put the
Turnstile site key back between the quotes.

## Photos with a quote request

The enquiry form has an optional **Photos** box: a visitor can add up to 4 photos of the windows, gutters or fascias. Each photo is shrunk
in their browser (a long side of 1280 pixels, which also removes anything hidden in the original such as where it was taken) and then
**encrypted with the rest of the enquiry**, so neither Cloudflare nor GitHub can see them. In Round Book the enquiry shows a camera
count; open it to see the photos, and "Add as customer" or "Make a quote" keeps them with the customer or the quote.

- It needs the newest `worker.js` on Cloudflare **before** this version of the website goes live (the old worker would refuse a request that has photos).
- A request with no photos is exactly as before.
- Nothing to set up: no change to `enquiry-config.js`.

## Header buttons

Every page's fixed header has **Get a free quote** next to the phone number. It goes to the enquiry form (with the area or service already
chosen on the area and service pages: the service ticked, the area passed on), or to the contact box if the form is not set up. On the narrowest phones it shortens to "Free quote"
and then drops the word "Call", so the phone number always stays visible. The header comes from `gen_data.py` / `gen_services.py` and
`area_src.css` (the home page has its own copy in `index.html`).

## Recent work (photos posted from Round Book)

The "Recent work" section on the home page stays hidden until you post a photo, so the site works as before until then.
You post from the Round Book app: **Marketing > Website photos > Add a photo**, write a caption and tap **Publish on website**
(or open any customer's photo, tap the menu and choose **Put on my website...**). The same screen lets you change a caption or
remove a photo. The newest 24 are kept; adding one more removes the oldest. A change can take a minute or two to show.

- It needs the newest `worker.js` on Cloudflare and the website enquiries set up in Round Book (the photos use the same inbox).
  No change to `enquiry-config.js` and nothing to change on GitHub when you post a photo: the photos are kept by the worker, not here.
- The home page shows the six newest, with a "Show more photos" button for the rest.
- Everyone can see these photos, so avoid house numbers, number plates, people's faces and customers' names or addresses in the photo
  or caption, and ask the customer if in doubt. Round Book saves each photo smaller and removes anything hidden in it, such as where it
  was taken.

## Area pages

Every area has its own page, linked from the "Areas" section of the home page and listed in `sitemap.xml` and `llms.txt`:

| Page | Postcodes covered |
|---|---|
| `areas/south-tyneside/` | NE31, NE32, NE34, NE35, NE36, SR6 |
| `areas/south-shields/` | NE34 |
| `areas/jarrow/` | NE32 |
| `areas/hebburn/` | NE31 |
| `areas/cleadon/` | SR6 (Cleadon is SR6 7; Cleadon Park is NE34 and is on the South Shields page) |
| `areas/boldon/` | NE35, NE36 |
| `areas/washington/` | NE37, NE38 |
| `areas/newcastle/` | NE7 |
| `areas/sunderland/` | SR2, SR6 |
| `areas/seaham/` | SR7 |
| `areas/murton/` | SR7 (Murton is SR7 9) |
| `areas/east-durham/` | DH6 |

- Each page shows its postcodes in the heading area, the page title and a table of the places in each postcode district. The
  districts and places come from Royal Mail postcode district listings. Gutter and fascia jobs outside these postcodes are
  "considered on request", and the pages and the home page say so.
- Each page is self-contained: its styling and its small script are inside the page itself, so there is nothing else to download
  but the photo, which keeps the pages quick to load. The fonts load in the background so they never hold up the page.
- The special offer banner (set from Round Book) shows on the area pages too, and the "Get a free quote" buttons take the visitor
  to the home page's enquiry form (the area page they came from is passed on to Round Book). Both use `enquiry-config.js` in the main folder, so there is
  nothing extra to set up. Without it, the buttons go to the contact box on the page.
- East Durham is one of the areas (an area page and an area Round Book knows). The home page's enquiry form no longer has an area list: it asks for a postcode.
- The photo at the top of each page is a real photo of your work, or a before/after pair, from the `Images/` folder
  (`on-the-job-jacket.webp` is the one on the home page, `work-*.webp` are the area page photos; `work-gutter-vacuum.webp` is on the East Durham and Murton pages). The photos have been resized and
  compressed for the web and carry no location data. Only photos of real jobs are used. Don't add stock or AI-generated images next to
  "Real jobs, real results".
- Changing which postcodes a page covers means editing its postcode badges, its table, its page title and description, and its
  mentions in `sitemap.xml`, `llms.txt` and the home page tiles.

## Service pages

Each service has its own page, linked from the service cards on the home page, from the "What we clean" cards on every area page,
and from each other. They are in the sitemap and `llms.txt`.

| Page | From |
|---|---|
| `services/window-cleaning/` | £10 |
| `services/gutter-cleaning/` | £80 |
| `services/fascia-soffit-cleaning/` | £70 |

- Each has what the service is, how it works, signs you need it, a price, before and after photos where there are some, links to
  all the area pages, a FAQ and a quote box. The wording only says what the home page already says, plus general advice. If you
  change a price or a claim on the home page, change it on these pages too.
- The "Get a free quote" buttons open the home page's enquiry form with that service already ticked (and, on the area pages, the
  area page is passed on as a hint).

## Where enquiries come from (lead tracking)

Every page remembers, for that visit only, three short things: the **page the visitor landed on**, a rough **where they came from**
(`google`, `bing`, `facebook`, `instagram`, `nextdoor`, `yell`, `search`, `other` or `direct`), and a **tag** if the link had
`?utm_source=something` on the end. If the visitor sends an enquiry, those three values go inside the encrypted enquiry, and Round Book
shows them and counts them in Reports > Lead sources. Nothing else is recorded: no cookies, no address, no full link, and nothing is sent
unless the visitor submits the form.

**Use tagged links** wherever you put your website address, so you can tell the sources apart. For example, on Google Business Profile
use `https://your-address/?utm_source=gbp`, on Facebook `?utm_source=facebook`, on Yell `?utm_source=yell`, on Nextdoor
`?utm_source=nextdoor`, on a flyer or van `?utm_source=flyer` or `?utm_source=van`. Letters, numbers, `-` and `_` only. (The directory
checklist has the right link for each.) Google search visits are recognised automatically.

## Security

What is already in place: enquiries are **encrypted in the visitor's browser** with your public key, so Cloudflare and the website host cannot read them; the enquiry form uses a Turnstile check and per-visitor and daily limits; the special offer banner shows its text as plain text (it cannot run code); the lead tracking keeps three short values for the visit only and nothing else; photos sent with an enquiry are encrypted in the visitor's browser the same way; the pages load no third-party scripts except Turnstile (the bot check), plus Google Fonts for the lettering.

What is up to you (this is where real attacks usually happen):
- **Two-step sign-in (2FA or a passkey)** on your GitHub account (anyone who gets in can change your website), your Cloudflare account (the worker and its secrets), your domain registrar (it controls where the domain points) and your email (it resets all of them). Use a password manager and a different strong password for each.
- Set **`ALLOWED_ORIGIN`** on the worker to your website's address(es), and set **`TURNSTILE_SECRET`**, so only your site can use the enquiry form and bots are blocked.
- Turn on **auto-renew and the transfer lock** on your domain once you have one.
- Do not put anything private in the special offer banner or the Recent work photos and captions: visitors can read them.

Known limits: GitHub Pages cannot send extra security headers (such as a Content-Security-Policy), and the pages use Google Fonts, which means visitors' addresses reach Google. Hosting the fonts yourself, or putting Cloudflare in front of the site, would address both; ask if you want that.

## Change log

- **2026-12-17** The enquiry form now asks for a postcode (instead of choosing an area), the type of property, the number of bedrooms and whether there is a conservatory. Needs Round Book 1.390 to show them. No change to the worker.
- **2026-12-10** The three round service pictures (`Images/service-window.webp`, `service-gutter.webp`, `service-fascia.webp`, cut from the flyer and colour-corrected) now appear on the home page and area pages' service cards and above the heading on each service page. They are decorative (no alt text needed: the service name is next to them).
- **2026-12-09** The fixed header now has a **Get a free quote** button beside the phone number on every page. The enquiry form has an optional Photos box (up to 4, encrypted in the visitor's browser). The area and service pages were regenerated from `gen_data.py` / `gen_services.py`, which also brings the area pages up to date with the lead tracking and the links to the service pages. Needs the newest `worker.js` first.
- **2026-12-08** Added a "Recent work" section to the home page (between "Real jobs, real results" and the reviews). It shows photos and captions posted from Round Book (Marketing > Website photos) and stays hidden until there is at least one. Needs the newest `worker.js`. Nothing else on the site changed.
- **2026-12-05** The home page's main picture is now the photo of you in the blue Crystal Clean jacket (`Images/on-the-job-jacket.webp`). The old photo file has been removed.
- **2026-12-05** Added a Security section above (what is in place and what to do on your accounts). No change to the pages themselves.
- **2026-12-03** Added three service pages (window, gutter, fascia and soffit cleaning) linked from the home page, the area pages and each other. Added lead tracking: each enquiry now carries the page the visitor landed on, a rough source and an optional `?utm_source=` tag (see above), for Round Book's new Lead sources report. The quote buttons on the service pages open the enquiry form with that service ticked. Sitemap and `llms.txt` list the new pages.
- **2026-11-28** Coverage corrected to where you actually work: Newcastle NE7 only, South Shields NE34 only, Sunderland SR2 and
  SR6 only (South Tyneside's page and tiles follow). Added an East Durham page (DH6), a tile and a form option for it. Your
  photo is now the home page's main picture, and each area page has its own photo from your jobs (the gutter vacuum photo is on East Durham and Murton). Areas outside the list are
  described as "gutter and fascia jobs considered on request" across the home page, the area pages, the FAQ and `llms.txt`.
  Speed: each area page now carries its own styling and script (no separate files to wait for), fonts no longer block the first
  paint, and the photos are small, compressed web files. The old shared `areas/area.css` and `areas/area.js` are gone.
- **2026-11-27** Added a page for each area (11 in all) with its postcodes, and added the postcodes to the area tiles on the home
  page (the tiles now link to the pages). Sitemap and `llms.txt` list the new pages. The enquiry form can now start with an
  area already chosen (`?area=Jarrow`), which the area pages' quote buttons use.
