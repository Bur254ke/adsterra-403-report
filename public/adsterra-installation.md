# Adsterra installation — foxyalexx.xyz & maitwerking.xyz

Both sites are Next.js (App Router) React apps. All Adsterra code below is the
unmodified snippet from the Adsterra panel; the only wrapper is how React
injects it into the page (explained per unit).

---

## 1. foxyalexx.xyz

### 1a. Display Banner 300x250 — footer (key `76f80e9ea53751f535403da20dccc095`)

Rendered inside a same-origin `srcDoc` iframe, because `invoke.js` renders via
`document.write()`, which only works while a document is still parsing. The
iframe document contains exactly:

```html
<!doctype html><html><head><base target="_blank"></head><body>
<script type="text/javascript">
  atOptions = {
    'key' : '76f80e9ea53751f535403da20dccc095',
    'format' : 'iframe',
    'height' : 250,
    'width' : 300,
    'params' : {}
  };
</script>
<script type="text/javascript" src="https://throbexhaust.com/76f80e9ea53751f535403da20dccc095/invoke.js"></script>
</body></html>
```

Container is 300x259 (9px slack so the 300x250 creative never clips);
`atOptions` stays 300x250. Slot is fixed to the bottom of the viewport with a
plain × that dismisses it for the session (no forced tab, no auto-return).

This same unit is also served through a daily rotation (`RotatingFooterAd`),
which alternates the footer slot between this Adsterra 300x250 and another
network by UTC day. Code is identical when Adsterra's day is active.

### 1b. Native Banner — in-feed (container `59aef4d7af0bd23c2eb801a481c43eef`)

```html
<script async="async" data-cfasync="false"
        src="https://throbexhaust.com/59aef4d7af0bd23c2eb801a481c43eef/invoke.js"></script>
<div id="container-59aef4d7af0bd23c2eb801a481c43eef"></div>
```

Also placed in a per-instance `srcDoc` iframe: `invoke.js` targets the
hardcoded container id, and the feed shows multiple in-feed cards, so each card
gets its own document to avoid duplicate-id collisions. Served to desktop and
mobile (Adsterra picks the 4:1 / 1:4 layout by viewport).

### 1c. Native Banner — Android app WebView (container `9880d208b7a1f63420aac41b9161fc15`)

Hosted at `https://foxyalexx.xyz/app-ads/native` so the unit loads on the
registered domain. Injected on mount:

```js
slot.innerHTML = '<div id="container-9880d208b7a1f63420aac41b9161fc15"></div>';
const s = document.createElement("script");
s.async = true;
s.setAttribute("data-cfasync", "false");
s.src = "https://throbexhaust.com/9880d208b7a1f63420aac41b9161fc15/invoke.js";
document.body.appendChild(s);
```

---

## 2. maitwerking.xyz

### 2a. Display Banner 300x250 — footer (key `7a8fa713047d4a97a7ef91af3b415ca9`)

Same `srcDoc` iframe technique as 1a:

```html
<script type="text/javascript">
  atOptions = {
    'key' : '7a8fa713047d4a97a7ef91af3b415ca9',
    'format' : 'iframe',
    'height' : 250,
    'width' : 300,
    'params' : {}
  };
</script>
<script type="text/javascript" src="https://throbexhaust.com/7a8fa713047d4a97a7ef91af3b415ca9/invoke.js"></script>
```

Positioned 64px above the bottom edge so it does not overlap the Social Bar.
Same honest × dismiss.

### 2b. Social Bar

```html
<script type='text/javascript'
        src='//throbexhaust.com/61/14/26/611426a3a8e2d572a91b618d007dd646.js'></script>
```

Appended to `document.body` on mount, guarded by an element id so a client-side
re-render can't inject it twice. The script builds its own fixed DOM, so no
`document.write` workaround is needed.

### 2c. Popunder

```html
<script type='text/javascript'
        src='//throbexhaust.com/59/c6/0b/59c60bce2bc8aca97103aac87061d225.js'></script>
```

Appended to `document.body` on mount (id-guarded, same as above). Mounted from
the feed page rather than the root layout so it loads on client-side navigation
into the feed. It attaches its own click listener and fires on the next
qualifying user gesture — no synthetic clicks or forced triggers from our side.

### 2d. Direct Link / Smartlink

`https://throbexhaust.com/zcy20yx5?key=c28a8f6bad518928879ad76ad060c0fb`

Opened via `window.open(url, "_blank", "noopener,noreferrer")` from a real user
tap only (category-chip switches, and a position gate at video #1 and every 5th
video). Never on page load and never without a user gesture.

---

## Notes for verification

- Ad domain used throughout: `throbexhaust.com` (as issued in the panel).
- No ad script is proxied, minified, bundled, or altered — the src URLs and
  `atOptions` values are exactly as supplied.
- The iframe wrapping on display/native units is only to give `document.write`
  a parsing document and to isolate duplicate container ids; it is same-origin
  `srcDoc`, not a cross-domain reframe.
- Script delivery is currently healthy. Checked 2026-07-25 with a browser user
  agent and a referer from each site — every unit returns HTTP 200 with its
  full script body:

  | Unit | Domain | Result |
  |---|---|---|
  | Banner `76f80e9e…` | foxyalexx.xyz | 200, 51 KB |
  | Native `59aef4d7…` | foxyalexx.xyz | 200, 48 KB |
  | Native `9880d208…` | foxyalexx.xyz | 200, 48 KB |
  | Banner `7a8fa713…` | maitwerking.xyz | 200, 51 KB |
  | Social Bar `611426a3…` | maitwerking.xyz | 200, 97 KB |
  | Popunder `59c60bce…` | maitwerking.xyz | 200, 69 KB |

  (Requests without a browser user agent get an empty 200 — that is Adsterra
  filtering non-browser clients, not a fault.)

  Earlier in the week these same units were returning 403. If slots are still
  rendering empty in a real browser, the problem is downstream of script
  delivery — fill/targeting rather than the tags — which is what we would like
  help checking.

- Standalone reproduction pages for each unit are attached — plain static HTML
  with the panel snippet and no framework around it, so the units can be
  verified in isolation.
