# Vignan PLC QR viewer: deploying on Render

The QR code on the controller's page 49 opens:

    https://q.vignanplc.in/S#<about 1,700 digits>

Render serves the viewer page for `/S`. The digits after `#` stay on the phone and are never sent to the server. The site is static, so there is no database, no login and no running cost on Render's free static hosting.

## What's in this pack

| File | Purpose |
|---|---|
| `render.yaml` | Render Blueprint: static site, the `/S` route to the viewer, security headers, the domains `q.vignanplc.in` and `www.vignanplc.in` |
| `public/viewer.html` | The statistics viewer. It reads the new digit links (version 3, hour by hour) and the older base64 links (version 2). It loads nothing from other sites. |
| `public/index.html` | A simple Vignan PLC page for `www.vignanplc.in` and `q.vignanplc.in/` |
| `public/404.html`, `public/favicon.svg` | Page-not-found page and icon |

## 1. GitHub (about 10 minutes)

1. On github.com, create a new repository, for example `vignanplc-site`. It can be private.
2. Click **Add file → Upload files**. Drag in `render.yaml` and the `public` folder, keeping the folder structure. Commit.

## 2. Render (about 5 minutes)

1. On dashboard.render.com, click **New → Blueprint**.
2. Connect GitHub and pick the repository. Render reads `render.yaml` and creates the static site `vignanplc-q`.
3. Click **Apply**.
4. When the deploy finishes, open the `….onrender.com` address and add `/S` to it. You should see the viewer with sample data.

If you create the site with **New → Static Site** instead of a Blueprint, set these by hand:

| Setting | Value |
|---|---|
| Publish directory | `public` |
| Build command | `echo static` |
| Redirects/Rewrites | Rewrite `/S` → `/viewer.html` |
| Custom domains | `q.vignanplc.in`, `www.vignanplc.in` |

## 3. DNS at your domain registrar (about 5 minutes)

In Render, open the site, then **Settings → Custom Domains**. Render lists the exact records to add. Normally these are:

| Type | Host / Name | Value |
|---|---|---|
| CNAME | `q` | `vignanplc-q.onrender.com` (use the exact address Render shows) |
| CNAME | `www` | the same `….onrender.com` address |
| A | `@` (root `vignanplc.in`) | the IP address Render shows, if you want the root domain too |

Remove any old A, AAAA or CNAME records for the same names first. Then click **Verify** in Render. The HTTPS certificate is issued automatically once DNS checks out, usually within 10–30 minutes.

## 4. Check

1. Load the new BIN and Build 8 firmware.
2. Open page 49 on the controller and scan the QR code with a phone camera.
3. The viewer should open on `https://q.vignanplc.in/S#…` and show the machine's model and serial number.
4. Try both an iPhone and an Android phone.

## Updating later

Edit the files in GitHub, or upload new ones. Render redeploys within about a minute, and the machines need no change. To support a new model, add its code to the `MODEL` list in `viewer.html`: 50 = SA50, 70 = SA70, 200 = 2-Platen.

## What the viewer does

- **Summary card on top:** shots in 30 days, capacity used, this week's trend and the current shift. Every other section is folded under a tap-to-open heading.
- **Share report:**
  - send on WhatsApp: the report as a PDF file through the phone's share sheet (pick WhatsApp there); no link or report data goes in the message. Where a browser can't share files (most computers) the PDF is saved instead, to attach by hand
  - share the summary as a 1080 × 1080 image (phone share sheet, or a download where sharing isn't supported)
  - save as PDF: the same PDF file (A4, made on the phone; the print function is the fallback)
  - share or copy the link
- **History on this phone:**
  - every scanned report is saved in the browser (localStorage key `vignanplc.history.v2`), one entry per machine: model + CPU ID, or model + serial for links older than version 4
  - overlapping days are merged, so a scan every few weeks builds months of history
  - shows month-by-month shots per day and kWh per 1,000 shots, and this month against last month
  - "Forget this machine" deletes one machine's history
  - **Changing the storage format:** bump `HV` and `SK` in `viewer.html`, add the old key to `OLDK`, and add an upgrade step `UPG[old version]`. On the first visit the old data is upgraded and copied to the new key, and old backup files are upgraded on restore. The v1 → v2 step is already in place.
- **My machines:**
  - `/S` with no link data lists the machines saved on the phone; `/S#sample` always opens the sample report
  - "Back up history" saves the history as a JSON file (share or download); "Restore backup" merges it back in
  - on iPhone, Safari clears saved data if the site isn't opened for 7 days of use, so the page suggests scanning weekly or keeping a backup
- **Nothing leaves the phone.** The site's security headers (CSP) stop the page from contacting any server.

## Link format (version 5)

- **Text:** `https://q.vignanplc.in/S#` followed by digits.
- **Layout in the QR code:** the 25-character prefix is a byte segment and the digits are a numeric segment, in a version 20-L QR code (97 × 97 modules).
- **Encoding:** the payload bytes are XORed with a key stream, then every 2 bytes become 5 digits and a last single byte becomes 3 digits. The key stream is `x = x * 1103515245 + 12345` starting from `x = 0x5A17C3E9`, and the key is bits 16–23 of `x`. This scrambling only makes the QR pattern look random so cameras read it reliably; it is not encryption.
- **Byte order:** u16 values are little endian.
- **Payload** (n = shifts per day, 2 or 3; L = 24 / n hours per shift):

| Bytes | Content |
|---|---|
| 13 | Header: version 5, model (u16: 50 SA50, 70 SA70, 200 2-Platen), serial number digits (u16), production day (yy, mm, dd), current shift (0 = A), benchmark shots per hour (u16), n, shift A start hour |
| 30 × (3n + 2) | For each day: shots per shift (n × u16), productive hours per shift (n × byte), kWh (u16) |
| 4n | For each shift: first-hour average (u16) and average of hours 2, 3 and 5 (u16), counted on days with shots in hour 3 |
| 4 | Best hour: shots (u16), day (0–29), hour (0–23 from shift A) |
| 4 | Best stretch of productive hours: length (u16), start hour index (u16) |
| 2L | Current shift, shots in each hour (L × u16) |
| 360 | Hourly levels, 30 days × 24 hours, two per byte with the earlier hour in the low nibble. 0 means no shots; 1–15 means shots × 15 / benchmark. |
| 28 | Identity: CPU ID (4 bytes, little endian: CRC-32, polynomial 0x04C11DB7, start 0xFFFFFFFF, MSB first, no final XOR, of the chip's unique ID words; 0 if it can't be read), then the serial number (set by Vignan), machine name (set by the user) and mould / program name, 8 characters each |

- **Total:** 767 bytes with 3 shifts and 681 bytes with 2. The code holds up to 798 bytes.
- **Older links:** the viewer still reads versions 2, 3 and 4, which always have 3 shifts and kWh as one byte in steps of 2 kWh.
- **Machine key:** model + CPU ID.
- **SA70 (STM32F103):** the chip ID is the 3 words at `0x1FFFF7E8`, fed to the same CRC.
