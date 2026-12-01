# ELEPE

Static landing page for ELEPE, the teal frog guardian of the habitat.

No build step. Serve the folder as-is (GitHub Pages, Vercel, Netlify or any static host); `index.html` is the entry point and all media lives in `media/`.

Preview locally:

```bash
python3 -m http.server 8000
```

## Launch details

The contract address and Dexscreener link are set at the top of the `<script>` block in `index.html`:

```js
var ELEPE = {
  contract: "",      // e.g. "0x1234...abcd"
  dexscreener: ""    // e.g. "https://dexscreener.com/hyperliquid/0x..."
};
```

While they're empty the page shows "Announced at launch" and "Dexscreener · soon". Fill them in and the copy button and Dexscreener button switch on.
