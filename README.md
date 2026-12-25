# sunum.medyaren.com

Proje sunumları. Her proje kendi klasöründe, her danışman kendi linkinde.

- `public/yasamkent/` → https://sunum.medyaren.com/yasamkent/
  - Danışman linki: `https://sunum.medyaren.com/yasamkent/<ad-soyad>`
  - Danışman eklemek: `public/yasamkent/index.html` içindeki `DANISMANLAR` listesine bir satır ekle, fotoğrafı `public/yasamkent/img/danisman/<ad-soyad>.jpg` olarak koy.

Cloudflare Workers: build komutu yok; `npx wrangler deploy`, statik dosyalar `public/` klasöründe (wrangler.jsonc).


## İnsova Port
- Genel (ofis): https://sunum.medyaren.com/insova
- Danışman: https://sunum.medyaren.com/insova/<ad-soyad>  (ör. /insova/leyla-alecakir)
- Danışman listesi `public/insova/index.html` içindeki `DANISMANLAR` bölümünde; fotoğraflar `public/insova/img/danisman/`.
- Yeni danışman eklenirken iki sunumdaki (yasamkent ve insova) listeye de eklenmeli.
