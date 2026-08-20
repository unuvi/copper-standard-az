# Copper Standard Plumbing — website

A single-page site. No frameworks, no build step, no npm.

```
index.html          the whole site — structure, styling and behaviour
images/             logo and photos
README.md           this file
```

Everything factual on the site came from what you sent: the name, Troy's phone number
and email, the ROC number, his own words in the story section, and his three reviews.
Nothing is invented except where it's marked ⚠️ below.

---

## 1. Things marked ⚠️ — search `index.html` for the symbol

**1. Hours.** Deliberately left off the site for now rather than shown as an empty
placeholder. When Troy has them, they belong in three places: a new FAQ entry, the box
beside the quote form, and an `openingHoursSpecification` block in the structured data.
Send them over and I'll add all three.

**2. Service area.** Casa Grande and Eloy are certain. The other ten towns — Arizona
City, Coolidge, Florence, Maricopa, Toltec, Stanfield, Picacho, Red Rock, Sacaton,
Robson Ranch — are nearby Pinal County communities I assumed. **Delete any Troy won't
drive to.** Listing a town he won't serve wastes his time and annoys the caller.

**3. Pricing.** There's a spot to publish typical ranges if he's willing — "most water
heater swaps run $X–$Y". Sites that show a range get noticeably more calls than sites
that don't. Optional, but it's the single highest-leverage addition left.

Everything else is live: the email form goes to `copperstandardplumbing@gmail.com`, every
phone number is a real `tel:` link, and the text buttons use `sms:`.

---

## 2. The logo

**The logo is now vector.** I redrew it as SVG and inlined it in `index.html` — every
shape is a path, so it's razor sharp at any size, on any screen, and adds no download at
all. Search the file for `id="cs-logo"` to find it; it's used twice, in the header and
the footer, via `<use href="#cs-logo">`.

The colours in it are the real ones sampled off the card, white-balanced first because
the card photo had a cold cast that made the cream bars read faintly blue.

`images/logo.png` still exists — it's a 900px render of the same vector, used for the
favicon, the social-share image and the structured data, which all need a raster file.

**It is a redraw, not the original artwork.** It reads as the same badge and it's clean,
but a designer comparing side by side would spot differences in the wrench and in the
exact letterforms. If Troy wants it exact, one text message fixes it: ask whoever made
the business card or lettered the truck for the source file (`.ai`, `.eps` or `.svg`).
Send it to me and I'll swap the vector out.

---

## 3. Photos

| File | What it is |
|---|---|
| `logo.png` | A raster render of the vector logo, for the favicon and social sharing |
| `hero-truck.jpg` | The service truck — hero background. Cropped to a wide band so the door logo, phone number and ROC number all survive |
| `troy.jpg` | Troy and his daughter — the story section |
| `job-copper.jpg` | Copper hose bib and shut-off |
| `job-tankless.jpg` | Navien tankless install |
| `job-softener.jpg` | Softener and brine tank, closet install |
| `job-softener2.jpg` | Softener with copper bypass manifold |
| `job-disposal.jpg` | Garbage disposal and trap |
| `band-copper.jpg` | Copper pipework — the full-width band |

All of them are Troy's own photographs. What I did was crop, straighten, colour-correct
and sharpen — the tankless shot is cropped above the mulch bags and bucket, the softener
shots past the door frame and the chest freezer. Nothing was generated or substituted.

### Why there are no AI-generated job photos

You asked whether generated photos would be better than these. They'd look glossier, and
they'd be a lie — customers would be deciding to call Troy based on work that never
happened. Beyond the ethics, it's a real risk to a one-man business built on referrals:
one person recognising a fake install does more damage than a slightly cluttered photo
ever could.

The good news is the real ones hold up. That copper hose-bib assembly is genuinely nice
work — clean joints, properly strapped, everything square — and it's the single best
argument on the page for the name Copper Standard.

### Getting better photos, cheaply

Troy doesn't need a photographer. He needs to do three things on the next few jobs:

1. **Shoot the finished work before packing up**, not mid-job. Move the bucket.
2. **Get square to it.** Phone level, straight on, one step back.
3. **Turn a light on.** Most of these are in dark closets and garages — a work light or
   even the phone torch bounced off a wall makes an enormous difference.

One more that's worth more than all of the above: **a photo of Troy in a work shirt
beside the truck.** Two minutes. It would go straight into the story section.

---

## 4. Reviews

Leo, B. and D. A. are in, five stars each.

Leo's review referred to the business as "Copper **State** Plumbing" twice. Printed
as-is, a visitor would think they were reading about a different company, so it's shown
as "Copper [Standard] Plumbing" — square brackets are the normal way to mark a
correction inside a quote, and it's honest about the edit. His review was also trimmed
for length; the strongest parts are kept word for word.

Leo's claim about the LG facility in Phoenix is deliberately **not** on the site as a
company claim. It's Troy's business to make that claim, not a review's — if it's
accurate and he wants it up, it belongs in the story section in his own words.

**There is no review markup in the structured data, on purpose.** Google has ignored
review snippets a business publishes about itself since 2019, and marking them up anyway
risks a manual action. Star ratings in search results come from the Google Business
Profile. If Troy hasn't claimed his, that's worth more than anything else on this list —
for a local trade it usually out-performs the website for lead volume.

---

## 5. Colours

Sampled from the logo, defined once at the top of the `<style>` block:

```css
--flame:     #F25B1E   /* the signature orange */
--flame-txt: #C4400C   /* darkened so it passes contrast as text on white */
--ember:     #A71F17   /* deep red from the sunburst — buttons, headings */
--amber:     #B87516   /* review stars */
--steel:     #3E4A52   /* the pipe-wrench grey, the one cool accent */
--paper:     #FFFFFF
--paper-2:   #F8F6F3   /* alternating warm off-white sections */
--paper-3:   #EFEAE4   /* the recent-work section */
--dark:      #1B2124   /* footer, contact box, hero */
```

Every text-on-background pair has been checked for WCAG AA contrast.

---

## 6. Adding the hero video later

The hero currently uses `hero-truck.jpg`. When Troy's footage arrives, encode it and swap
the `<img>` for a `<video>`:

```bash
# trim the best few seconds, then mirror it so the loop has no visible jump
ffmpeg -ss 4 -t 4 -i CLIP.mp4 -an -vf "scale=1280:-2" -c:v libx264 -crf 30 seg.mp4
ffmpeg -i seg.mp4 -filter_complex "[0:v]split[a][b];[b]reverse[r];[a][r]concat=n=2:v=1" \
  -an -c:v libx264 -crf 30 -movflags +faststart images/hero.mp4
ffmpeg -i seg.mp4 -filter_complex "[0:v]split[a][b];[b]reverse[r];[a][r]concat=n=2:v=1" \
  -an -c:v libvpx-vp9 -crf 42 -b:v 0 images/hero.webm
```

Then in `index.html`, replace the hero `<img>` with:

```html
<video autoplay muted loop playsinline poster="images/hero-truck.jpg">
  <source src="images/hero.webm" type="video/webm">
  <source src="images/hero.mp4" type="video/mp4">
</video>
```

Keep the two files under about 2MB total or the page gets slow on phones. Landscape
footage looks far better here than portrait.

---

## 7. Putting it online

**Netlify Drop** is easiest: go to <https://app.netlify.com/drop> and drag the whole
`copper-site` folder onto the page. Live in ten seconds, free, and you can point a real
domain at it from Site settings.

For GitHub Pages, use the **single-file version** I sent alongside this — every photo is
baked inside one `index.html`, so there's no `images` folder to lose in the upload.

### Once it's live

- Replace `https://copperstandardplumbing.com/` with the real domain everywhere it
  appears in `index.html` — the canonical tag, the social tags and the two
  structured-data blocks. One search-and-replace does it.
- Claim the **Google Business Profile**. Name, phone and hours must match this site
  exactly, punctuation included — Google reads "(520) 705-2556" and "520-705-2556" as a
  mismatch.
- Run the live URL through <https://search.google.com/test/rich-results> to confirm the
  business and FAQ markup is being read.

---

## 8. What's already handled

- Mobile-first, tested down to 390px; the two hero buttons land above the fold on a phone
- Sticky call/text bar on mobile
- ROC 365801 shown in the trust strip, the FAQ, the contact box, the footer and the
  structured data — it's the strongest credential a plumber has and it's required in
  Arizona advertising
- `Plumber` and `FAQPage` structured data
- Scroll-reveal animation that runs once and switches off for reduced-motion visitors
- Open Graph tags so the link previews properly in a text message or on Facebook
- Visible focus outlines, labelled form controls, alt text on every image
