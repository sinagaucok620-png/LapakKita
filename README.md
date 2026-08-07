# Po Hai Delivery — GitHub Ready

Static GitHub Pages build. Upload all files in this folder to the repository root and enable GitHub Pages from `main` / `root`.

It works immediately with the local CSV files in `/data`.

## Main files
- `index.html` — site
- `css/app.css` — Modern Khmer Heritage UI
- `js/app.js` — catalog/cart/language/open-close/checkout logic
- `js/config.js` — optional external data endpoints; can stay empty
- `data/*.csv` — local catalog/settings/translations/buildings
- `assets/` — logo placeholder and product placeholders

## Test store status
Edit `data/settings.csv`:
- `store_mode,OPEN` = always open
- `store_mode,CLOSED` = always closed
- `store_mode,AUTO` = use `open_time`, `close_time`, and Cambodia timezone

No backend secrets belong in this public repository.
