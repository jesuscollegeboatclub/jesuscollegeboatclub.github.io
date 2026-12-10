# JCBC website: project memory

Read this before editing anything in this repo. It records how the site is built,
how it is published, how the shop works, and the house rules for content.
Humans: the same information, step by step, is in `docs/` (see the index at the end).

---

## 1. What this is

- The Jesus College Boat Club website: **plain HTML + CSS + JavaScript, no build step,
  no framework.** Every page is a standalone `.html` file in the repo root.
- Hosted on **GitHub Pages** from repo `jesuscollegeboatclub/jesuscollegeboatclub.github.io`,
  branch **`main`**, folder `/` (root).
- Live at **https://www.jesusboatclub.co.uk** (moved off Wix in October 2026).
- Local copy on the webmaster's Mac:
  `~/Desktop/Persons/Amanda/Rowing/webmaster/jcbc_website`.
- The git remote uses an SSH host alias: `git@github.com-jcbc:jesuscollegeboatclub/jesuscollegeboatclub.github.io.git`.

## 2. Publishing a change

```bash
cd ~/Desktop/Persons/Amanda/Rowing/webmaster/jcbc_website
rm -f .git/index.lock .git/HEAD.lock      # only needed if git complains about a lock
git add -A
git commit -m "Short summary of what changed"
git push
```

- GitHub Pages rebuilds about a minute after the push.
- **Claude cannot push** from its sandbox (outbound SSH is blocked). Claude edits the
  files; the human runs the commands above. Claude also cannot delete files in this
  folder without first asking for delete permission.
- If a change "doesn't show", it is almost always browser caching: hard refresh
  (Cmd+Shift+R) or a private window. See section 5 for cache-busting.

## 3. Domain, DNS and HTTPS

- `CNAME` file contains `www.jesusboatclub.co.uk`; `.nojekyll` disables Jekyll so files
  are served exactly as they are.
- The domain is **registered at Wix**, and Wix does not allow changing nameservers, so DNS is edited in
  Wix: *Domains → ⋯ → Manage DNS records*. Correct records:

  | Type  | Host                      | Value                              |
  |-------|---------------------------|------------------------------------|
  | A     | jesusboatclub.co.uk (@)   | 185.199.108.153                    |
  | A     | jesusboatclub.co.uk (@)   | 185.199.109.153                    |
  | A     | jesusboatclub.co.uk (@)   | 185.199.110.153                    |
  | A     | jesusboatclub.co.uk (@)   | 185.199.111.153                    |
  | CNAME | www                       | jesuscollegeboatclub.github.io     |

  These four IPs are GitHub Pages' published addresses. Leave the other CNAMEs
  (`fairbairns.`, `www.fairbairns.`, `m.`) alone; they still point at Wix (the old
  standalone Fairbairns site).
- Keep the Wix **domain** subscription on auto-renew; hosting itself is free on GitHub.
- HTTPS: repo **Settings → Pages** → custom domain `www.jesusboatclub.co.uk` → tick
  **Enforce HTTPS** once the certificate exists. `NET::ERR_CERT_COMMON_NAME_INVALID`
  means the certificate has not been issued yet. Wait, or clear and re-enter the custom domain.
- GitHub Pages serves `/foo` from `foo.html`. Old Wix URLs that are printed in race
  documents rely on this. **`/coxes-notes` must keep working** (it is in the Fairbairn
  rules). Never rename `coxes-notes.html`.

## 4. Pages

| File | Page | Menu location |
|------|------|---------------|
| `index.html` | Home | Home |
| `committee.html` | Committee | Club ▾ |
| `fleet.html` | Facilities & Fleet (incl. coaches) | Club ▾ |
| `sponsorship.html` | Sponsorship | Club ▾ |
| `trust.html` | The Trust + trustees | Club ▾ |
| `documents.html` | Governance & Documents | Club ▾ |
| `history.html` | History + timeline | Club ▾ |
| `fairbairns.html` | Fairbairn Cup overview | Fairbairn Cup ▾ Overview |
| `coxes-notes.html` | Coxes' Notes + redrawn maps | Fairbairn Cup ▾ |
| `fairbairn-archives.html` | Results archive | Fairbairn Cup ▾ |
| `fairbairn-history.html` | Fairbairn Cup history | Fairbairn Cup ▾ |
| `bicentenary.html` | 200 years (2026–27 events, books) | Bicentenary |
| `news.html` | News + Instagram feed | News |
| `join.html` | Row for Jesus (sign-up form, brochures) | Row for Jesus |
| `merch.html` | Shop (+ Bicentenary Books) | Shop |
| `contact.html` | Contact (role emails) | Contact |
| `credits.html` | Credits | footer only |

**The header (nav) and footer are copied into every page.** There is no include
system. Any menu or footer change must be applied to *all* `.html` files, and the
safest way to do it is a small script. On each page the current item carries
`class="active"` (and its dropdown trigger `ddtrigger active`). To add a page, copy an
existing page, replace the content between `</header>` and `<footer>`, fix `<title>`
and the active states, then add the link to every page's nav/footer.

## 5. Styling, scripts and cache-busting

- `assets/css/jcbc.css`: whole site. Brand variables at the top (`--crimson:#8A1218`,
  `--ink`, `--paper`, `--line` …). `assets/css/shop.css`: shop only.
- `assets/js/jcbc.js`: mobile menu, scroll-reveal, **shop switch** (section 7).
  `assets/js/shop.js`: basket and checkout.
- Every page links them with a version query, e.g. `jcbc.css?v=15`, `jcbc.js?v=10`,
  `shop.css?v=17`, `shop.js?v=16`. **After editing a CSS/JS file, bump its `?v=` on every
  page**, otherwise returning visitors keep the old file.
- Section background classes: `bg-paper`, `bg-paper2` (light), `bg-ink`, `bg-crimson`
  (dark). Reusable bits: `.card`, `.panel`, `.dl` (download/link card with `.ic`
  badge), `.btn btn-primary|btn-dark|btn-light|btn-ghost|btn-outline`, `.dtable`,
  `.timeline`, `details.doc` (collapsible document text), `.sec-head`, `.eyebrow`.

**Pitfalls already hit, so don't repeat them:**
- A CSS `url()` inside a custom property resolves relative to the *stylesheet*, so page
  hero backgrounds are set **inline** on the section
  (`style="background:url('images/x.jpg') center/cover no-repeat"`).
- White cards on dark sections inherit white text. Cards set `color:var(--ink)`
  explicitly. Check text colour whenever a section's background changes.
- The mobile menu dropdowns must use `visibility:inherit` (not `visible`), or the
  invisible closed menu captures taps.
- On phones a tap triggers `.dd:hover`/`.dd:focus-within`; the mobile media query resets their
  `transform` (and visibility) or the sub-links jump half off-screen under the finger (fixed 2 Nov 2026, css v15).
- Never hot-link files from the old Wix host (`jesusboatclub.co.uk/_files/…`,
  `static.wixstatic.com`): store them in the repo and link relatively.

## 6. Images

- `images/`: page photos (already resized: max 1800 px wide, JPEG ~q80), crest
  `jesus_crest.png`, coaches `headcoach.jpg` / `assistantcoach.jpg`, books `book-*.jpg`.
- `images/committee/`: committee portraits, **named by role** (`president.jpg`,
  `captainwomen.jpg`, `lowerboatcaptainmen1.jpg` …; full table in `docs/PHOTO-GUIDE.md`).
  Replacing a photo = overwrite the file with the same name; no HTML change needed.
- `images/trustees/`: trustee photos. `images/fairbairns/`: redrawn course maps.
- Keep the site fast: never commit camera-size images. Convert new portraits to a
  700×700 square JPEG (crop biased toward the top for faces):
  ```python
  from PIL import Image, ImageOps
  im = ImageOps.exif_transpose(Image.open(SRC)).convert("RGB"); w, h = im.size
  im = im.crop((0, int((h-w)*0.18), w, int((h-w)*0.18)+w)) if h >= w else im.crop(((w-h)//2, 0, (w-h)//2+h, h))
  im.resize((700, 700), Image.LANCZOS).save(DST, "JPEG", quality=84, optimize=True, progressive=True)
  ```
- All `<img>` tags use `loading="lazy" decoding="async"`.

## 7. The shop

**Two switches, two different jobs:**

1. **`SHOP_LIVE`** at the top of `assets/js/jcbc.js` (currently `true`, shop live since 13 Oct 2026).
   - `false`: on `merch.html` the basket button and every product section are hidden
     and a "The shop is being restocked" notice is inserted. The **Shop link stays in
     the menu**, and any section with class **`shop-keep`** (the Bicentenary Books)
     stays visible above the notice.
   - `true`: full shop. Flip it only when there is real stash to sell.
2. **`SHOP_CONFIG`** at the top of `assets/js/shop.js`:
   - `closeDate`: order deadline. Currently `""` = **no deadline** (since 16 Nov 2026, webmaster's choice:
     the shop stays open until she asks to close it). With `""`: no countdown boxes, the banner reads "Shop is open ·
     all orders are picked up from the boathouse", and orders send `payBy: { none: true }`, so the receipt says
     "please pay straight away" and the subject "(please pay now)". Earlier deadlines: 25 Oct (jackets), 6 Nov 2026
     20:00 (novice T-shirt, members only). With a date set: After it the shop shows a "shop is closed" banner and every
     `.product` gets `.soldout`: greyed out, a crimson "Sold out" stamp on the photo, controls
     disabled and the button reads "Sold out" (`applyClosed()` in `shop.js`). The "Shop is open · orders close …" banner only appears
     while `SHOP_LIVE` is true (`window.JCBC_SHOP_LIVE`).
   - The jacket section has a crimson **deadline countdown** (`[data-countdown]` in
     `merch.html`, driven by `closeDate` via `countdown()` in `shop.js`; pulses in the last
     3 days, removed once closed). The banner turns crimson with "Last call" in the last
     14 days. Change the date text in the countdown block when `closeDate` changes.
   - `orderEndpoint`: URL of the deployed Google Apps Script web app (already set).
     If blank, "Place order" falls back to opening an email to the treasurer.
   - `treasurerEmail`: `jcbc-treasurer@jcsu.jesus.cam.ac.uk`.
   - `bank`: Jesus College Boat Club, sort code 30-91-56, account 00538948 (entered
     13 Oct 2026, confirmed by the webmaster). If these are ever blanked or set back to
     zeros, checkout falls back to **pay-later mode** (`payLater()` in `shop.js`): no bank
     box, and the treasurer emails the bank details.

**Current range (16 Nov 2026):**
- **Unisuit** (`merch.html#unisuit`, first after the hero, `data-members-only`): **£30, current members only,
  subsidised by the boat club** (webmaster's facts; usual price not stated, so none is shown). Black Stitch unisuit
  with 4-inch red side stripes and the crest embroidered on the left chest. Sizes Men's XS–XL and Women's XS–XL
  (values "Men's M", "Women's S"). No stock limit, no size guide. Photos `images/shop/unisuit-front.jpg` (front
  and back, from the supplier mock-up `unisuit.png`) and `unisuit-embroidery.jpg` (photo of the embroidered crest);
  flip button "View embroidery". Highlighted by a `.mo-warn` box and the member pop-up.
- **Fairbairns Top** (`merch.html#fairbairns-top`, added 7 Dec 2026, open to everyone): **£25, usually £45,
  subsidised by the club** (webmaster's facts). Black long-sleeved top, red stripes down the arms, crest on the chest;
  about 45% cotton, so a highlighted `.mo-warn` box says it is not for outings or sport (holds sweat, cools you
  down), wear it as a thin layer before/after outings. Leftover stock only, in `STOCK`: XS 11, S 8, M 18, XL 1,
  XXL 5 (no L, so no L option). Item names "Fairbairns Top · Black (<size>)" (briefly listed as Navy on 7 Dec; `STOCK_ALIASES`/`stockName()` in the script count any "Navy" orders as Black). Photos `images/shop/fairbairns-top-crew.jpg`
  (close crop) and `-photo.jpg` (whole print), cut from the webmaster's phone photo of a printed crew photo
  (IMG_9950.HEIC, decoded by hand: no HEIC decoder in the sandboxes). The "£45" strike-through sits outside
  `.pprice`, so the basket reads £25. Section order: unisuit (paper2), Fairbairns top (paper), novice T-shirt
  (paper2), books (paper).
- **Novice T-shirt** (`#novice`): **open to everyone since 16 Nov 2026, £13** (was £6, members only, closed
  6 Nov). Pick-up from the boathouse only. Same item name, so the `STOCK` limits in the Apps Script keep counting
  every earlier order. Hero chips, "How it works", "Good to know" and the CTA band cover both items.

**Novice T-shirt, first run (4–6 Nov 2026, members only, £6; now open to everyone, see above):** section
`merch.html#novice` (`.shop-grid.one`), sold through the basket. **Novice T-shirt**, Black only, **£6.00**,
unisex sizes S, M, L, XL, 2XL (size values stored as "S" … "2XL"); Gildan Heavy Cotton (GD05) from
Talking T's, crest printed on the left chest (about 6 x 10.5 cm), JCBC in red on the back (about 26 x 11 cm),
from the supplier artwork PDF (T3353). Photos `images/shop/novice-tshirt-black-front.jpg`/`-back.jpg`
(cut from that PDF). No size guide. Deadline = `closeDate` **Friday 6 November 2026, 20:00**, with a bare
`[data-countdown]` box. **Members only:** the section carries `data-members-only`; `shop.js` (v17+) stores
`members: true` on basket items from such a section, and checkout then offers only "Current member" as the
connection (crew box shown) with a crimson "members-only items" note. Since shop.js v18, "Add to basket" on such an item adds it and
then opens a pop-up (`askMember()` in `shop.js`, in `#bkModal`): "Are you a current JCBC member?" Yes opens the
basket and is remembered until the page is reloaded; No (or closing the pop-up) takes that one item back out and
explains that only current members can buy it, with a link to join.html.

**Limited stock (4 Nov 2026, shop.js v19, Apps Script with `doGet`):** stock lives only in `STOCK` at the top
of `docs/orders-backend.gs` (keys = item names as sent, e.g. "Novice T-shirt · Black (M)"; novice T-shirt
S 30, M 30, L 26, XL 5, 2XL 0). Every row in the Orders tab counts against it unless its Status contains
CANCEL, DROP, REFUND or SOLD OUT, so setting a row to e.g. "CANCELLED" or "DROPPED" frees its shirts.
`doGet` returns `{ok, remaining}`; `shop.js` fetches it on load (`loadStock()`), labels sizes "only N left"
(5 or fewer) or "sold out" (disabled), greys a card out when every size is gone, caps basket quantities, and
re-checks just before "Place order". `doPost` checks again under a script lock: an order asking for more than is
left is written with Status "SOLD OUT - not ordered" and the buyer gets a "could not be placed, do not pay"
email (`sendSoldOut`, CC Will, BCC treasurer) instead of the receipt. To change stock, edit `STOCK` in the live
script and the repo copy, then deploy a new version. If the endpoint cannot be reached the shop sells without limits. A `.mo-warn` box on the page says so too.
Hero chip, "How it works", "Good to know" and the CTA band point at `#novice`.

**Godfrey splash jacket removed (4 Nov 2026):** its section, CSS (except `.mo-warn`) and inline countdown
script were deleted from `merch.html` after it closed on 3 Nov. The photo `images/shop/godfrey-splash-g2.jpg`
is still in the repo but unlinked. It was ordered on godfrey.co.uk (code CLUBSHIP, £60 for members).

**Jackets and trackies hidden (29 Oct 2026):** the `#range` and `#trackies` sections carry the
`hidden` attribute (`#range` also has `data-close="2026-10-25T23:59:59"` so the jackets stay closed while `closeDate` is later; `body > section[hidden]{display:none!important}` in the inline `<style>` of
`merch.html`). To bring a range back, remove `hidden` and restore the hero chips and the
"How it works" text. While `closeDate` is past, the inline style also hides the closed banner and
the basket button (`body.shop-closed .shop-banner, body.shop-closed #basketBtn`); both return
automatically once `closeDate` is moved to a future date.

**Previous range (Michaelmas 2026, now hidden):** two Musto jackets in `merch.html#range`
(`.shop-grid.two`): **Sardinia** (£157.86, Black or Platinum; light mesh lining) and
**Corsica** (£165.06, Black only; brushed fleece lining, three zipped pockets). Both are
waterproof seam-sealed Ocean Tech with a hood that packs into the collar (verified on
musto.com, Oct 2026). Each card links the Musto men's/women's product pages (`.mlinks`;
SKUs 82617/82619 Sardinia, 82615/82618 Corsica). Prices are the supplier's per-unit cost
incl. VAT from the order spreadsheet. Photos in `images/shop/` (front + back, cut from the
supplier artwork PDF); the "View back"/"View front" button or a tap on the photo toggles `.shot.photo.back` (no hover swap: it fought with the button). There is **no Sardinia Black
artwork**, so both Sardinia colours show the Platinum images and the badge (`[data-cnote]`)
reads "Black · artwork shown in Platinum". If a black image arrives, save it as
`images/shop/sardinia-black-front/back.jpg` and point the Black option's `data-front`/
`data-back` at it. Each card has a `select.colour` (options may carry `data-front`,
`data-back`, `data-note` to swap the photos/badge) and a `select.size` with two
`optgroup`s: men's/unisex (XS S M L XL XXL 3XL; the supplier does not do MB/LB, removed 13 Oct) and women's (UK 8–18 with letter
size). The basket item is "<h3> · <colour>" with size e.g. "Men's L" or "Women's 12 (M)".
Every `[data-size-guide]` element opens the `<dialog id="sizeGuide">` (tabs: men's/women's ×
cm/inches; data copied from the supplier's charts). Shop photos deliberately have no
`loading="lazy"`/`decoding="async"`.

**Canterbury trackies (added 19 Oct 2026):** section `merch.html#trackies` (`.shop-grid.one`),
one card **Canterbury Stadium Pants**, **Black only** (supplier, 19 Oct; the mock-up artwork looks navy), **£42.00** (£35.00 + VAT, supplier's price),
standard **31" inside leg** on every size (supplier). Red embroidery on the left thigh: crossed
oars, cockerel and JCBC, 91 x 56 mm (supplier approval sheet `JCBC_oars_2 90mm`); Canterbury logo
on the right thigh. Photos: `images/shop/stadium-pants-black.jpg` (supplier mock-up) and
`stadium-pants-embroidery.jpg` (cut from the approval sheet PDF); the flip button reads
"View embroidery"/"View trackies" (`data-flip-alt` sets the second label). Sizes follow the
supplier's Canterbury chart: men's/unisex XS–6XL (Canterbury writes 2XL, not XXL) and
women's UK 6–22. Own size guide `<dialog id="sizeGuidePants">`, opened by
`data-size-guide="sizeGuidePants"` (a bare `data-size-guide` opens the jacket guide `#sizeGuide`).
**Own, earlier deadline: Thursday 22 October 2026, midnight.**

**Per-range deadlines:** a section with `data-close="YYYY-MM-DDTHH:MM:SS"` closes its own
products before the shop-wide `closeDate` (`closeOf()`/`past()` in `shop.js`): add-to-basket is
blocked, the cards get the "Sold out" state, basket items carry their `close` and are pruned
once it passes, and `data-close-label="trackies"` adds "· trackies close Thursday 22 October"
to the banner until then. A `[data-countdown="<date>"]` box counts down to that date (a bare
`data-countdown` uses `closeDate`). Each order sends `payBy` = the earliest deadline among its
items, and the receipt uses it.

**Hand-over columns in the Orders tab (16 Nov 2026):** from column O, one pair per item line of an order:
"Item n" (e.g. "1 x Unisuit · Black (Women's M)") and "Given n" (tick box) for the stash officers to tick when
the item is handed over; the item cell turns green when ticked (conditional formatting, 5 pairs set up). K-N
(Date Paid, Paid, an unlabelled notes column, Stash received) stay hand-kept and untouched. `appendToSheet`
writes the pairs for every new order (`writeHandover`, wrapped in try/catch so it can never block a receipt;
not for "SOLD OUT" rows); `setupHandover()` (run from the editor, safe to re-run) fills in the orders already
there and sets the formatting: once every item in a row is ticked, the whole row (A to the last "Given" column)
turns grey with grey, crossed-out text (rule listed first, covers the first 5 item pairs). Rows whose College/Crew (E)
contains "Alumni" or "Fan / supporter" are tinted light orange (#ffe0b2; rule listed last, so grey and the green item ticks win).
A line "2 x ..." has one tick box for both. **Paid (L)** is a tick box (`PAID_COL`): every new order
gets one in `appendToSheet`; `setupHandover` adds them to older rows (blank -> unticked, "y"/"yes"/"x"/"paid" ->
ticked, other text left alone). Only that cell is coloured: yellow (#fff2cc) while unticked on an order row,
green (#b7e1cd) once ticked; these two rules come first, so payment shows even on grey or orange rows. Don't
delete or move columns: the script finds Items (G), Status (J), Paid (L) and the hand-over pairs (from O) by
position, so hide unused columns (e.g. Delivery, Stash received) instead. Columns A-E and G-H have **warning-only protection**
(set by `setupHandover`, description "Order data from the website: click OK to edit anyway"): editing them
shows a pop-up anyone can click through; the script is unaffected. Remove via Data > Protect sheets and ranges.

**Collection only:** there is no delivery option. Checkout shows a fixed
"Pick up from the boathouse" field and sends `delivery: "Pick up from the boathouse"`.

**How an order works:** product buttons (`.product .padd`) add to a basket stored in
`localStorage` (`jcbc_basket_v1`). The item name comes from the card's `<h3>`, the price
from `.pprice`, the colour from an optional `<select class="colour">` (appended to the
name) and the size from an optional `<select class="size">`; items can't be added until
every present select has a value. Checkout collects name/email, a required "Connection to JCBC" dropdown (Current member / Alumni / Fan / supporter / Other; current members get an optional crew box, stored as e.g. "Current member (W2)" in the sheet's College/Crew column) and notes (collection is fixed to the boathouse), then
shows the bank details and a reference `JCBC-<initials>-<4 chars>`. "Place order" POSTs
JSON to the Apps Script (`docs/orders-backend.gs`), which appends a row to the orders
Google Sheet (timestamp, reference, name, email, crew, delivery, items, total, notes,
"payment received?") and emails the customer a receipt BCC'd to the treasurer. Full
setup: `docs/SHOP-SETUP.md`.
The receipt (HTML + plain text) includes the bank details and a highlighted box: pay by the
deadline or the order is dropped, no chasing, contact the treasurer with concerns. Its
deadline text and bank details are constants at the top of `orders-backend.gs`
(`DEADLINE_TEXT`, `DEADLINE_SHORT`, `BANK`; repo copy set to Friday 6 November 2026 (20:00) on 4 Nov, live copy not redeployed since shop.js always sends `payBy`); since 19 Oct 2026 the repo script prefers `order.payBy`
(sent by shop.js v16+) over the constants, and its wording says "stash"/"your order" rather than "jacket".
Live: the stock version (`STOCK`, `doGet`, `sendSoldOut`) (deployed 4 Nov 2026) plus the no-deadline receipt wording (`payBy.none`, deployed 16 Nov 2026), each as a new version of the same deployment (previously version 7, 19 Oct 2026); live code identical to the repo copy at that date. **Editing the .gs file in the repo does not
change the live emails**: paste it into the Apps Script editor and redeploy via
*Deploy → Manage deployments → ✏️ Edit → Version: New version → Deploy* (keeps the same URL).
The live script is the Apps Script project **"sync orders"**, bound to the Google Sheet
**"Merch Orders"** (tab "Orders"; open it via Extensions → Apps Script). Deployment ID
`AKfycbwMM7VF…` = the `orderEndpoint` in `shop.js`. Version 7 (19 Oct 2026) is live; version 6 (13 Oct 2026) introduced: deadline warning
box (payment questions to the treasurer), "Questions about the jackets? Just reply to this
email." and the sign-off "Boatie love, your stash officers Amanda & Will". The script runs as
the webmaster's account (aas208@cam.ac.uk), so receipts are sent from that address and buyer
replies land there; the other stash officer (Will, wsg22@cam.ac.uk, `STASH_CC`) is in visible CC and
the treasurer gets a BCC of every receipt. No replyTo is set (deliberate:
product questions come back as replies, never to the webmaster role address).
If the browser pane is hidden/covered, the editor can still be driven by DOM events via the
JS tool (Save button `[aria-label="Save project to Drive"]`; menuitem
`[aria-label="Manage deployments option"]`; Edit; Version combobox → "New version"; Deploy). Claude can update it itself through the built-in browser, where the
webmaster's Google account is signed in: replace the editor contents, Cmd+S, then redeploy
as above.

**Adding or editing a product:** copy an `<article class="product">` block in
`merch.html#range`, change the `<h3>`, `.pdesc`, `.pprice`, the images, and keep or
remove the colour/size `<select>`s. The basket
reads everything from the HTML, so no JS change is needed.

## 8. Committee page

- **Edit `committee.html` directly.** (An old generator script existed during the
  rebuild but the page has been hand-edited since; regenerating would lose edits.)
- Card = `<article class="cm">` with `.pic` (image + optional email button) and `.ci`
  (role `.crole`, name `<h3>`, one or more `<p class="cbio">` paragraphs).
- **Email buttons (`.mailbtn`) only for the 8 role accounts that exist:**
  `jcbc-president@`, `jcbc-mcaptain@` (men's captain + men's vice-captain),
  `jcbc-wcaptain@` (women's captain + women's vice-captain), `jcbc-cox-captain@`,
  `jcbc-lbcaptains@` (all LBCs), `jcbc-fbsecretary@`, `jcbc-webmaster@` (all
  `@jcsu.jesus.cam.ac.uk`) and `boatman@jesus.cam.ac.uk` (coaches). **No personal
  `@cam.ac.uk` addresses anywhere on the site.** No invented addresses either.
- Photo disclaimer sticker: add `noted` to the `.cm` article and a
  `<div class="photonote"><span>…</span></div>` inside `.pic` (used for Ingrid).
- The President 2026–27 also appears on the home page (`index.html`, `.pres-card`).

## 9. Fairbairn Cup

- `fairbairns.html` anchors: `#info` (intro, provisional times), `#course` (finish
  table), `#maps` (map cards), `#raceday`, `#rules` (rules, safety plan, coxes' notes as
  `details.doc` summaries + PDF downloads). Dates and times are for a specific year
  and **must be updated each autumn**.
- 2026 start order: FINAL since 1 Dec 2026, Google Sheet `18D5Qan2HCG18lNwwyPrnowx5CnYO42t47V84JQ9j4Nk`
  (replaced the provisional sheet `1xs39DHVZfXXJOEOrMZLyabf2m5da0KzSsv9Gj987Z3A`; the times panel is now headed
  "Division Times"), linked from the hero ("Start Order" -> `#raceday`), a
  button under the provisional times in `#info`, and the first card in `#raceday` (eyebrow "Race day · 2026").
  Results card = 2026 results sheet `1q5a_mgcUB0SxxzUMjHc6_6cLVO_bycxc47kAP4MqsOg` (Fairbairns Secretary, provisional,
  filled in division by division; just the link, no results on the page). Race Photos card = 2026 photos folder
  `1jpLxoRNJatClWEEEqEHQADBT_E0hZP5A` (Fairbairns Secretary, shared by link; added 10 Dec 2026, replaced 2025).
- `coxes-notes.html` (updated 30 Nov 2026 from the Secretary's 2026 coxes' notes, briefing slides and maps):
  steering advice, five redrawn maps in `#maps` (`images/fairbairns/*.svg` + PNG downloads) grouped "At the
  start" (`start-marshalling` = all divisions except Friday Div 3, positions 1-55; `start-marshalling-fri-div3` =
  IVs 1-45 downstream / Alumni VIIIs 46-70 upstream of a point below Victoria Ave bridge) and "At the finish"
  (`finish-long-reach` = Thursday, spin beyond Grassy Corner, pull in on Plough Reach; `finish-little-bridge` =
  Friday Divs 1-2, spin at the sign before Baits Bite Lock, double/triple park on the towpath side;
  `finish-red-grind-fri-div3` = Friday Div 3, finish at the Red Grind Post, spin at Baits Bite Lock, pull in from
  Grassy Corner along First Post Reach), plus `#briefing` ("Points from the briefing", from the 2026 coxes'
  briefing slides). In the Fairbairn Cup dropdown.
- `maps/`: the Secretary's original map files, linked as cards from `fairbairns.html#maps`: Friday course map PDF,
  Thursday and Friday marshals/first-aid maps (`marshalling_map_thu.png`, `marshalling_map_fri.png`), start
  marshalling (`start_marshalling.png`, both layouts), finish maps (`finish_marshalling_thu.png`,
  `finish_marshalling_fri_div12.png`, `finish_marshalling_fri_div3.png`), two editable PPTX.
- Redrawn maps: regenerate with `python3 docs/fairbairn-maps/make_maps.py` (river
  geometry in `river-centrelines.json`; all label/marker coordinates are at the bottom
  of the script; map 1 = original start PNG / 1.2, map 3 = original Friday Div 1-2 finish PNG / 0.875,
  map 2 = Thursday finish PNG (y + 14) / 0.578; map 4 reuses map 2's river). Then re-export PNGs at ~2x:
  `rsvg-convert -z 2.083 -b white -o X.png X.svg` (or `convert -density 200 -background white -flatten X.svg X.png`).
- Race PDFs live in `documents/`: 2026 rules and coxes' notes
  (`fairbairn-rules-and-regulations-2026.pdf`, `fairbairn-coxes-notes-2026.pdf`, made from the
  Fairbairns Secretary's .docx with LibreOffice; rules replaced 1 Nov 2026 by the Secretary's own PDF) and the
  2026 safety plan (`fairbairn-safety-plan-2026.pdf`, the Secretary's PDF, replaced 2 Dec 2026 by his updated version: Div 3 cap 70, separate finish patterns per day/division; old 2025 rules/notes/safety PDFs kept but unlinked).
- 2026 categories: "Open" (not "Men's") for VIIIs and prizes; Friday 14:15 division is "Senior IVs & Alumni VIIIs"
  (finish at the Red Grind Post); Student divisions open to Cambridge, Oxford and Durham colleges, Alumni VIIIs to their
  alumni. Bumps Top Finish is named after Green Dragon Bridge in the 2026 rules. When new versions
  arrive, either overwrite with the same filename or update the links in
  `fairbairns.html` and `coxes-notes.html`, and refresh the on-page summaries.
- **2026 race dates: Novice VIIIs Thursday 3 December, Senior VIIIs and IVs Friday 4 December.**
  Shown as explicit dates (not "Wk9") in the fairbairns.html hero, tile, `.fb-dates` box,
  times and prizes headings, on coxes-notes.html and in the index.html Fairbairn block. Update
  all of these each year.
- **2026 entry form** (Google Form, open 18:00 Mon 2 Nov to 18:00 GMT Thu 19 Nov 2026):
  `https://docs.google.com/forms/d/e/1FAIpQLScAWSZb-uvUCWFavMuOWon91EOt9jIjHWLLgW0_WT77UqXQag/viewform`. Linked as "Enter Now" in the fairbairns.html hero, an intro paragraph + button in `#info`,
  the rules summary (rule 7) and the index.html Fairbairn block. After 19 Nov, replace these with "Entries closed".
- Fairbairns Secretary for 2026 is Vova Chub (sign-off on the coxes' notes summary).
- Novice definition: no rower has rowed / no cox has coxed **before September** of the
  current year.

## 10. Other moving parts

- `join.html`: embedded Google Form (**JCBC Interest Form 2026**, id
  `1FAIpQLSdzTbKoRR1p0JruOTqflOAJJrekzTbYYXiEdlEkOO-ZIEr4PQ`, embed with
  `?embedded=true`), plus the medical-screening-form signpost and the two brochures.
- `news.html`: Instagram feed via Behold widget, `feed-id="isNXzkbczxjjM04jU1Ug"`;
  news cards newest first.
- `bicentenary.html`: four headline events copied from
  jesus.cam.ac.uk/events/jcbc-bicentenary-events-2026-2027, plus links to booking and
  the mailing list. Update when the College publishes new details.
- `documents/`: every PDF the site links (constitution, codes of conduct, safety plan,
  medical form, brochures, trust forms, Fairbairn PDFs). Governance pages show a
  plain-language summary **and** a PDF download.

## 11. Content house rules (from the webmaster)

- Committee bios: keep the member's submitted wording; fix only typos and grammar;
  always **first person**.
- **No em dashes anywhere on the site** (all removed 1 Nov 2026, bios included as punctuation-only
  edits). Use commas, colons, semicolons or full stops.
- Say **"men's and open side"**, not "men's side".
- Keep the **Shop** in the menu at all times; `SHOP_LIVE` only hides the products.
- Don't publish anything obsolete just because it was on the old Wix site; the
  current page structure wins.
- Verify facts (people, dates, Olympic results etc.) before adding them; flag any
  assumption rather than guessing.

- **Cross-linking (audit 1 Nov 2026):** every page ends with a way onward. Fairbairn pages link each other
  (breadcrumbs link to `fairbairns.html`; footer "Racing" lists Coxes' Notes); Fairbairns, home, history,
  news and shop link `bicentenary.html`; documents.html ends with an "Other documents" grid (Fairbairn
  docs, brochures, sponsorship, Trust forms); trust.html ends with a support CTA; fleet links the Trust;
  contact links committee/sponsorship/Trust; "Meet the Captains" goes to committee.html. Keep this
  when adding pages.
- Role label is "Fairbairns Secretary" (as in the constitution and rules); contact card "Men's & Open Rowing".

## 12. Docs index

- `docs/PHOTO-GUIDE.md`: committee photo filenames and roles, email table.
- `docs/SHOP-SETUP.md`: shop flow and Apps Script backend setup.
- `docs/orders-backend.gs`: the Apps Script code.
- `docs/MIGRATION.md`: the Wix → GitHub Pages move.
- `docs/fairbairn-maps/`: map generator.
- `docs/download-assets.sh`, `docs/download-images.sh`: one-off Wix migration scripts
  (only work while the old Wix files exist).
