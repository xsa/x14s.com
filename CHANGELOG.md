# Changelog

Author: Xavier Santolaria

## 2.6.1 (2026-12-21)

- Team, Full CV, Swiss Hockey Federation: added the U21 Girls indoor role for this winter (December 2026 to January 2027).
- Team, Full CV, Swiss Hockey Federation: the single "Youth coaching, U14 to U16" line is now one line per team: U14 (2023-2025), U16 Boys (2025-2026) and U16 Girls (2026-2027). The Swiss Hockey lines show years only, without months.

## 2.6.0 (2026-12-21)

- Media: added the Swiss Hockey article announcing my appointment as head coach of the Swiss women's national team (20 December 2026).
- Team, Full CV, Swiss Hockey Federation: new role, Head Coach, Women's National Team, starting in January 2027. The CV PDF picks it up on the next build.

## 2.5.2 (2026-12-08)

- Media: added the Swiss Hockey article on the national team coaches' meeting in Ittigen (14 November 2026), where I presented how the U16 boys agreed on five values and wrote their own team manifesto.

## 2.5.1 (2026-12-02)

- Team, Full CV, Education: added the Swiss Jeunesse+Sport certification, Moniteur J+S (2026), with a link to the official J+S page. The CV PDF picks it up on the next build.

## 2.5.0 (2026-11-24)

- Coach's picks, Readings: new collapsed block "More books I loved" under the list, so the card stays short while the bookshelf can grow. Started with The Five Dysfunctions of a Team, Pep Confidential, The Talent Code and What Got You Here Won't Get You There (affiliate links, sorted by title). Add a book with one more list line inside the `<details>` block in `content/recommended.md`.
- Coach's picks, Readings: old `amzn.to` links replaced by the current `link.amazon` links for 7 Keys To Being A Great Coach, The Champion's Mind, Hidden Potential, The Manager and Small-Sided Games (same links as in the Notion library).

## 2.4.0 (2026-11-02)

- Coach's picks, Training gear: added the Eartec UltraLITE-HD Wireless headsets (affiliate link, photo in `images/products/`).
- Coach's picks, Training gear: added MyVA (MyVideoAnalyser), the analysis software I use. It is a plain link, not an affiliate link. Clicks are counted as `click-myva`.
- Coach's picks: product photos for the Crazy Catch Wild Child Rebound Net and the Katchet Training Aid ramp (`images/products/`), and "Katchet" in bold like the other brands. Add `{: .thumb }` after an image inside a list entry to get the same layout for other products.
- Services: new "Drills on LEAD" card with buttons to request a LEAD demo and explore the platform (`{: .button .secondary }` makes an outlined button). Clicks on LEAD links are counted as `click-lead`.
- Click tracking: clicks on the Instagram, Amazon, The Change, WHOOP, NordVPN and CV PDF links are counted as GoatCounter events (`click-whoop` and so on), set in `CLICK_EVENTS` in `build.py`.
- Coach's picks: WHOOP has its own card with the logo and a button for the referral link, next to The Change, which also gets a button. Cards with a button have an accent line on top. A lone last card now spans the full row. On wide screens Recovery spans both columns under Training gear and Readings (this relies on the card order in `content/recommended.md`). `join.whoop.com` is marked as sponsored.
- About: "Follow @x14santo on Instagram" button under the headline. Any link can become a button with `{: .button }` after it.
- Partners: added Fastplay (`images/partners/fastplay.png`, and `fastplay-dark.png` with a lighter tagline for dark mode, both with transparent backgrounds).
- Media: entries are now cards (date, title, source, photos, preview). The year headings are gone. The newest 3 are shown, the rest sit in a collapsed "Older coverage" block, in two cards per row so titles and previews are not cut. `RECENT_COUNT` in `build.py` sets how many are shown. `content/media.md` is unchanged.

## 2.3.0 (2026-10-30)

- Career in numbers: "20+ Years coaching" replaces "40+ Years in hockey", new tiles for titles and medals (5 as coach, 4 titles as player).
- Hockey Belgium: new badge logo (`images/hockey-belgium-logo.svg`, badge only, black stripe shown in white for the dark tile). `images/logo-arbh_kbhb.gif` is no longer used.
- Clubs worked with: added Royal Uccle Sport (`images/uccle-sport-logo.png`).
- Coach's picks, Recovery: added the BLACKROLL Recovery Pillow, and a softer emoji for the section.
- Team: link to the CV as a PDF. README brought up to date.
- "Career in numbers" tiles at the end of the top section, edited in `content/numbers.md` (one list item per tile, the bold number becomes the big figure). A `Played` or `Coached` tag can be added with `<span class="tag played">Played</span>` or `<span class="tag coached">Coached</span>`, with a flag emoji after the word for the country.
- CV as a PDF, built on every deploy from `content/team.md` (`/Xavier-Santolaria-CV.pdf`). The GitHub workflow now installs Playwright for it.
- Readings: added Extreme Ownership, Grit and It's Not How Good You Are, It's How Good You Want to Be. List sorted by title. `link.amazon` links are marked as sponsored.
- Partners: added The Wall, Vincent Vanasch Academy (`images/partners/the-wall-academy.png`). Use `{: .tall }` after an image for near-square logos.
- Cards with a soft shadow for the groups in Services and Coach's picks, and for the profile and CV blocks in Team. Two columns on desktop, one on phones. Add more cards by adding a `###` heading in the markdown file. A `---` line ends the cards, the text after it stays outside.
- New Services section: coaching and clinics, 1:1 player sessions, video and performance analysis, remote support. No prices, contact through Instagram.

## 2.2.1 (2026-10-29)

- GoatCounter visit counts (`GOATCOUNTER` in `build.py`, account `x14s`). Cookie free, with a short note in the footer.
- Coach's picks: added The Change (Swiss supplement brand) with the 15% discount link.

## 2.2.0 (2026-10-28)

- New logo: X, a green ball carrying the 14 that dissolves into pixels, and S (Black Ops One lettering). Follows light and dark mode.
- Favicon (SVG, ICO), Apple touch icon, and a 1200x630 link preview image (`images/og-image.png`).
- Header logo comes as two fixed-colour files (`x14s-logo-light.svg`, `x14s-logo-dark.svg`) chosen by a `<picture>` element, so phones show the right colours. `x14s-logo.svg` stays as the master.
- Header logo is now an SVG. The old `images/x14s-logo-1.png` is no longer used and can be deleted.
- Section "Recommended" renamed "Coach's picks" (the `#recommended` link keeps working).
- Hidden author tag now reads "X14S".

## 2.1.0 (2026-10-28)

- Layout: wider page, alternating section bands, uppercase accent section titles, centered Partners section.
- Media: photos always visible, previews shown as italic quotes (collapsed for recent entries, open under "Earlier coverage").
- CV: Experience grouped per club or federation with flags and indented timelines, newest first. Honours, Education and Languages updated, White Star honours dated.
- Flags now display as icons (Twemoji, CC BY 4.0) so they also render on Windows.
- Removed Twitter link and preview tag. Footer reads "X14S".

## 2.0.0 (2026-10-28)

- Replaced MkDocs Material with a one-page site built from markdown by `build.py`.
- Merged Home, Team and Media pages into sections of a single page.
- Media entries now collapse their previews, older coverage is folded away.
- Removed Google Analytics and the cookie banner.
- Affiliate links marked `rel="sponsored"`, with a disclosure line.
- Added social preview tags, sitemap and robots.txt.
- Old `/media/` and `/team/xs/` addresses forward to the new page.
