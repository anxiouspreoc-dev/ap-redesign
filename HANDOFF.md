# Handoff: Black Friday wrap-up and Imagery Flip

Written Wed 2 Dec 2026 (Manila time). Theme: `ap-redesign-2`, branch `laptop-and-tablet-launch`.
Theme edits auto-commit and push to the LIVE Shopify storefront. Fetch and fast-forward before editing.

Tracker (source of truth for task detail): https://claude.ai/artifact/RnaXfDiWgrp3mQyt89RgZj
- `t46`: Black Friday UK/IE sale prices and revert
- `t56`: Imagery Flip (collection and product images)

## 1. Where we are

The Black Friday sale has ended and everything was reverted. The Imagery Flip (swapping in Vena's new collection and product images) is on hold. Nikki decided nothing changes on the site until all the new imagery is ready, then it all goes live in one go. Allen emailed Nikki, Vena, El and Keith at 8:56 AM Wed 2 Dec with cropped versions and a list of replacements needed.

## 2. Done

### Sale revert (t46)
- Sale ended Mon 30 Nov 23:59 Irish time (Tue 1 Dec 7:59 AM Manila).
- Live check on 1 Dec and again on 2 Dec: UK and IE both show no sale pricing (0 of 86 products with a was-price above the price).
  - UK normal prices: Barrel neon pink/yellow/beige/black £125, lilac/silver/gold £120. Micro neon pink/yellow/black £115, gold/lilac/silver £110.
  - IE normal prices: Barrel neons/beige/black €130, lilac/silver/gold €125. Micro neons/black €120, gold/lilac/silver €115.
- Homepage hero in `templates/index.json`, section `image_banner_w36JiD`, switched back to the originals (`Home_Page_Desktop_Option_2_3.webp` and `Home_Page_Mobile_Banner_after_Zipped_Mid.jpg`). Auto-committed as `d694ff7`, live page confirmed serving the originals.
- Compare-at `0.00` leftovers cleared on 19 of 20 products in the base (Euro) prices via the Shopify bulk editor.
- Vena asked (Tue 1 Dec evening) to confirm UK and Euro both reverted. Reply drafted in chat; confirm with Allen whether it was sent.

### Imagery Flip prep (t56)
- Downloaded Vena's two Drive folders (collection images, product lifestyle images).
- Staged 11 collection images in Shopify Files as `xmas26-collection-<name>.jpg`. They are NOT attached to any collection or page, so nothing is live.
- Cropped everything to the existing site sizes (same dimensions across all images, Allen's rule):
  - Collection banners 2400x900 desktop, 600x500 mobile (600x400 for Clutch and Micro).
  - Product images portrait 2:3 (cropped at native 1467x2201, not upscaled).
  - Heads kept whole, subject centred.
- Built four review sheets, attached to the email sent to Nikki, Vena, El and Keith.
- Replied to Nikki (sale prices and homepage banner reverted, cropping this week) and to Keith on WhatsApp (work done, dimensions given, asked him to review the sheets).

## 3. Pending

1. **Nikki's decision** on the 5 "your call" product images and on whether Vena's new Home Page image goes in with the rest.
2. **Vena's replacements (8):**
   - 5 collection banners, 2400x900: Barrel, Convertible, Half Moon, Oversized Tote, Zipped Mid. The product is cut at the bottom when the head is kept in. Also asked for a little headroom, because very wide monitors trim the top and bottom (theme banner height is "medium", about 650px tall at 1440px wide, capped at 736px).
   - 3 product images, portrait 2:3: Mid "Gold & Silver" (loses the silver bag), Clutch Gold 3 (model lying down), Organizer Orange (a third of the bag cut).
3. **"Your call" crops (5):** Long Wallet "All colour", Oversized Tote "Beige & Black", Zipped Mid "Silver & Gold" (two files), Clutch Beige. They work as crops but lose a little. Crop files for the first four are NOT generated yet; make them if Nikki approves.
4. **One-go live swap** when everything is ready:
   - Attach collection banners via the collection metafields `custom.image_banner_desktop` and `custom.image_banner_mobile` (the collection template reads these).
   - Replace the lifestyle image on each product page, one product per colour (86 products, 2 to 31 images each; only 11 have a "Summer26" file name, so the current lifestyle image is found visually).
   - Then tell Nikki.
5. **Compare-at leftovers (housekeeping, not customer-visible):** UK market still has an empty `0.00` was-price on 16 products (Half Moon x4, Convertible x4, Barrel and Micro neons, Oversized Bum Bags x4); IE has one left (Oversized Bum Bag Silver, Extended strap variant). The Sale collection (rule: compare-at is set) still lists 7 products until these clear. Do NOT touch the Black Square Wallet, Purple Interior: it has a real 55.00 was-price against 49.50.
6. **Held UK price lines** (Barrel Black, Barrel Lilac, Micro Black) never got jobs and are at normal prices, so nothing to revert. Vena's answer on sheet price vs extra 5% is moot now.
7. **Bum bags** are El's job (she uploads the collection and product images herself once Nikki gives the go-ahead). Card holder images are still pending from Vena. Neither is in scope for Allen's swap.
8. Older open items in the tracker: Trustpilot plan question, "handmade" wording, Contact address and phone, Convertible measurements, barcodes, Semrush baseline, VoiceOver test, and do not delete the Private Access collection.

## 4. Decisions

- **No uploads until everything is ready** (Nikki, 1:55 AM 2 Dec): one swap, not piecemeal. Current site images stay as they are meanwhile.
- **Same dimensions everywhere** (Allen): no taller banners, and no landscape originals on product pages even though the product gallery setting is `image_aspect_ratio: "adapt"`. Consistency wins.
- **Allen does the cropping**, but anything that cannot be cropped well gets replaced by Vena rather than forced.
- **Product first, heads whole:** where both cannot fit, heads stay whole and the shot is flagged for a replacement.
- **Bum bags are El's;** nothing for Allen to swap.

## 5. Gotchas

- **Shopify connector is not authenticated.** Admin work goes through Chrome (the Anxious Preoccupied admin) or other means.
- **Claude in Chrome can land in the wrong profile.** The tab group once reopened in a different company's profile with no access to this store. Do not switch accounts; ask Allen to bring the Anxious Preoccupied admin window forward.
- **Bulk editor quirks:**
  - Pressing Delete on a compare-at cell sets `0.00` instead of blank. Edit each cell (Return, select all, Backspace, Return) to store a blank.
  - The bulk editor changes base prices only. UK market prices live in the price list (the NA Bulk Price Editor app wrote the UK layered jobs).
- **File uploads to Shopify Files** go one file per call through the browser file input (the batch tool sums sizes against a limit of about 10 MB).
- **Scheduled 8:17 AM cron job** that restored the banner was session-only; it is finished and nothing is scheduled now.

## 6. Where the files are

- Working folder: `~/Documents/AP-imagery-flip` (originals, staged files, crops, scripts).
  - `crop.py` with `crop_cfg.json` makes the collection banners.
  - `pdp_crop.py` with `pdp_cfg.json` makes the product crops.
  - Run from inside the folder; edit the config files to nudge a crop.
  - `pdp_map.csv` lists every product file with its parsed colours.
- Review sheets in `~/Downloads`: `collection_crops_review_v2.jpg`, `pdp_crops_review.jpg`, `issue_photos_1.jpg`, `issue_photos_2.jpg`.
- Google Sheet "UK BF Pricing" holds Vena's UK sale prices (reference only now).
