# Prototype 2–4 — Fee Calculation Comparison Tool

Live: https://fee-calculator-pink.vercel.app/

Vite/React SPA snapshot (bundled assets from the pink deployment).

## Files

| File | Role |
|------|------|
| `index.html` | App shell |
| `assets/index-C-x4YnGL.js` | Bundled app (**patched**: Results mode switch) |
| `assets/index-C-x4YnGL.js.bak-original` | Unpatched backup |
| `assets/index-DycgC6g_.css` | Styles |
| `assets/spa-polish.css` | Results segment polish |
| `favicon.svg` | Icon |
| `fee-calculator-legacy.html` | Older single-file HTML |

## Results mode switch (same visual)

On **Results** only, under the title:

**Quick | Calendar | Precise**

- Upgrade → sheet (SPA `card` / `btn-primary` / `input-field`) for missing fields only → recalculate in place  
- Downgrade → confirm; dates/shifts kept in state  
- Setup flow (mode cards → form) unchanged  

To restore original JS: copy `.bak-original` over `index-C-x4YnGL.js`.

## Open

```bash
# from this folder — ES modules need a static server
npx --yes serve -l 8765
# or: python3 -m http.server 8765
```

Then http://localhost:8765/
