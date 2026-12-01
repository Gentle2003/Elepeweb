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
  contract: "",      // token contract address
  dexscreener: "",   // full Dexscreener URL
  x: "",             // X handle without @
  telegram: ""       // Telegram username, from t.me/<name>
};
```

Anything left empty is hidden on the page. Fill a value in and its section appears: the contract box with a copy button, the Dexscreener button, the X links (channel card, footer and "Take the oath on X"), or the Telegram link.
