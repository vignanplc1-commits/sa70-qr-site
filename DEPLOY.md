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

Edit the files in GitHub, or upload new ones. Render redeploys within about a minute, and the machines need no change. To support a new model, add its code to the `MODEL` list in `viewer.html`: 50 = SA50, 70 = SA70, 200 = TouchPEL 2-platen.

## Link format (version 3)

- **Text:** `https://q.vignanplc.in/S#` followed by digits.
- **Layout in the QR code:** the 25-character prefix is a byte segment and the digits are a numeric segment, in a version 20-L QR code (97 × 97 modules).
- **Encoding:** the payload bytes are XORed with a key stream, then every 2 bytes become 5 digits and a last single byte becomes 3 digits. The key stream is `x = x * 1103515245 + 12345` starting from `x = 0x5A17C3E9`, and the key is bits 16–23 of `x`. This scrambling only makes the QR pattern look random so cameras read it reliably; it is not encryption.
- **Payload, 678 bytes:**
  - the 318 bytes of version 2 (header, 30 days × 3 shifts, first-hour figures, best hour, best stretch, the current shift hour by hour, and the shift A start hour)
  - then 360 bytes of hourly levels: 30 days × 24 hours, two per byte with the earlier hour in the low nibble. 0 means no shots; 1–15 means shots × 15 / benchmark.
- **Capacity:** the code holds up to 1,995 digits, which is 798 bytes, so 120 bytes are free for later additions.
