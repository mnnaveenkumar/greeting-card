# New Year 2027 Animated Digital Greeting Card (WhatsApp Trigger Edition)

A colorful, interactive **Happy New Year 2027** greeting card with fireworks, confetti, live countdown, celebration chime, personalization, and a built-in **WhatsApp Message Trigger Studio** featuring a dedicated **Call-to-Action (CTA) preview image** (`whatsapp-cta.jpg`, `1200×675`, 165 KB).

## Files
- **`index.html`** — The complete animated New Year 2027 greeting card + built-in WhatsApp Message Trigger Studio (zero build step, zero frameworks required).
- **`whatsapp-cta.jpg`** — Optimized `1200×675` (`165.2 KB`) Call-to-Action trigger image designed for WhatsApp Open Graph previews and direct image sharing.

## Preview Locally
Double-click `index.html` to open it in any browser, or run a quick local static server inside this folder.

You can also test personalization URL parameters directly:
- `?to=Priya&from=Naveen&theme=neon`
- `?to=Family&from=Naveen&theme=gold&msg=Wishing%20everyone%20a%20bright%202027!`
- `?mode=share` — opens directly on the WhatsApp Trigger Studio.
- `?open=1` — skips the envelope screen and launches straight into the fireworks card.

## Two Ways to Send via WhatsApp (Showing the CTA Image)

### Option 1: Instant Share (No Hosting Needed)
1. Click **WhatsApp** in the top bar (or **Send via WhatsApp** on the card).
2. Enter **To**, **From**, choose a **Color Theme** and **Message** (or write your own).
3. On mobile, tap **Share Image + Text** to send `whatsapp-cta.jpg` and your message together directly into WhatsApp.
4. On desktop, tap **Download CTA Image** (automatically stamped with `For [Name]` / `From [Sender]` when served over HTTP/HTTPS, or original `whatsapp-cta.jpg` when opened locally), then click **Trigger & Send via WhatsApp** (`wa.me`) and attach the image to the pre-filled message.

### Option 2: Automatic Clickable CTA Link Preview in WhatsApp
WhatsApp only scrapes Open Graph (`og:image`) preview cards from **public `https://` URLs**.
1. Drag and drop this entire folder (`index.html` + `whatsapp-cta.jpg`) onto **Netlify Drop** (`https://app.netlify.com/drop`), **Vercel**, **Cloudflare Pages**, or **GitHub Pages**.
2. Once deployed, update the two `og:image` / `twitter:image` tags in `index.html` to your full absolute HTTPS URL:
   ```html
   <meta property="og:image" content="https://YOUR-SITE.netlify.app/whatsapp-cta.jpg" />
   <meta property="og:image:secure_url" content="https://YOUR-SITE.netlify.app/whatsapp-cta.jpg" />
   <meta name="twitter:image" content="https://YOUR-SITE.netlify.app/whatsapp-cta.jpg" />
   ```
   *(Most WhatsApp crawlers strongly prefer full `https://` absolute URLs over relative `./` paths.)*
3. Paste your live `https://` URL into the **Hosted Card Link** field in the WhatsApp Trigger Studio and click **Trigger & Send via WhatsApp**. WhatsApp will automatically display the rich `TAP TO OPEN CARD` image preview right above the clickable link!
