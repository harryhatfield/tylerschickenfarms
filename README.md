# tylerschickenfarms.co.uk

Static website for Tyler's Chicken Farms Ltd (company no. 17640924), the group that owns Berkshire Broilers Ltd (no. 16516187) and Surrey Broilers Limited (no. 17641036). Both farms are franchisees of The Zero Miles Meat Company.

## Structure

```
index.html     The whole site, one page: header, hero, our farms (3 cards + next farm),
               Tyler's story, how every farm works, ZMMC network, who runs Tyler's,
               contact, footer
img/hen.svg    Hen mark, used as a CSS mask so it takes any colour
img/*.jpg/png  Photos and the Back British Farming badge
img/tylers-mark-email.png  Hen mark as PNG for the email signature (Gmail won't show SVG)
email-signature.html       Email signature: open it on the live site, select all, copy,
                           paste into Gmail > Settings > Signature
```

No build step. Plain HTML and CSS, with one Google Fonts stylesheet (Roboto Slab). Open `index.html` in a browser to preview.

## Links on the page

- Berkshire Broilers: https://berkshirebroilers.co.uk
- Surrey Broilers: https://surreybroilers.co.uk
- Tyler's Farm Parties: https://tylersfarmparties.co.uk
- The Zero Miles Meat Company: https://thezeromilesmeatcompany.co.uk
- SUDC UK: https://www.sudc.org.uk

## Brand

- Group colour: deep teal-black `#1E3B3A` (hover `#142827`) with ZMMC gold `#D1BD82`, from the Tyler's Chicken Farms design system
- Cream `#FBF2E2`, cream dark `#F3E6CC`, ink `#2B2118`
- ZMMC charcoal `#161E1E`, used on the network band and badge
- Each farm card uses its own colour: Berkshire rust red `#A63D2A`, Surrey bottle green `#006A4E`, Farm Parties gold `#B8862B`
- Headings in Roboto Slab, body text in the system sans, matching the Berkshire and Surrey Broilers sites
- Dark mode is built in

## Wording to keep

- The chicken is sold locally to households and to local food businesses (butchers, farm shops, restaurants)
- Maciej Rudz is listed as Technical Director only

## Open items before launch

- [ ] Confirm the info@tylerschickenfarms.co.uk mailbox exists (earlier test emails bounced)
- [ ] Confirm the registered office (currently 24 Burford Court, Rances Lane, Wokingham RG40 2LJ, the same as Surrey Broilers)
- [ ] Confirm harry@tylerschickenfarms.co.uk works before using the email signature
- [x] Favicon (`favicon.svg`, `favicon.ico`, `apple-touch-icon.png`)
- [ ] Add an Open Graph image (`icon-512.png` can stand in)
- [ ] Add privacy policy and terms pages
- [ ] Update the "next farm" line once the 2028 site is confirmed

## Deploy

Hosted on GitHub Pages from the `main` branch (root folder). Every push to `main` goes live.

- `CNAME` holds the custom domain `tylerschickenfarms.co.uk`
- `.nojekyll` tells Pages to serve the files as they are
- DNS is on Cloudflare: apex `A` records to GitHub Pages (185.199.108.153, .109.153, .110.153, .111.153) and `www` as a `CNAME` to `harryhatfield.github.io`
- Cloudflare SSL/TLS mode should be **Full** so Cloudflare and GitHub's certificate work together
