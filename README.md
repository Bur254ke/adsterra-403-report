# Adsterra display-unit 403 report

Public copy of the exact ad-tag installation code and the HTTP 403 evidence for
publisher sites **foxyalexx.xyz** and **maitwerking.xyz**.

Everything is in [`public/`](public/):

| File | What it is |
| --- | --- |
| `adsterra-installation.md` | How each Adsterra unit is installed on each site |
| `foxyalexx-banner-300x250.html` | foxyalexx.xyz footer display unit, exact tag |
| `foxyalexx-native-infeed.html` | foxyalexx.xyz native banner, in-feed placement |
| `foxyalexx-native-app-webview.html` | Same native unit as served inside the Android WebView app |
| `maitwerking-banner-300x250.html` | maitwerking.xyz footer display unit, exact tag |
| `maitwerking-socialbar-popunder-smartlink.html` | Social Bar + popunder + Direct Link tags |
| `adsterra-403-evidence.txt` | Captured 403/200 responses showing the intermittent, account-wide failure |
| `adsterra-reply.txt` | Summary written for Adsterra support |

Short version: the display/banner `invoke.js` requests intermittently return
**HTTP 403 with an empty body** straight from `throbexhaust.com`, across multiple
zones on both domains at once, while the Direct Link / smartlink on the same
account keeps returning 200. No VPN, no proxy, no AntiAdblock.
