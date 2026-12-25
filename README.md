# sunum.medyaren.com

Proje sunumları. Her proje kendi klasöründe, her danışman kendi linkinde.

- `public/yasamkent/` → https://sunum.medyaren.com/yasamkent/
  - Danışman linki: `https://sunum.medyaren.com/yasamkent/<ad-soyad>`
  - Danışman eklemek: `public/yasamkent/index.html` içindeki `DANISMANLAR` listesine bir satır ekle, fotoğrafı `public/yasamkent/img/danisman/<ad-soyad>.jpg` olarak koy.

Cloudflare Workers: build komutu yok; `npx wrangler deploy`, statik dosyalar `public/` klasöründe (wrangler.jsonc).
