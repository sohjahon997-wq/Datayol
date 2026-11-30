# DataYo’l: 156 kunlik data muhandislik platformasi

Python, SQL va data engineering bo’yicha 1-dekabr 2026 dan 5-may 2027 gacha reja. Telefon va kompyuterda ishlaydi, internetsiz ham ochiladi (PWA).

## Imkoniyatlar
- Har kun uchun tushuntirilgan reja: dars, Python mashq, isbot, fokus taymeri
- 10 ballik kunlik tizim: dars 1, Python mashq 2, 3 ta ilg’or savol (har biri 1 ball), isbot 2, fokus taymeri 2
- 156 kun uchun 468 ta ilg’or kod savoli (Python, SQL, pandas: kodni ko’z bilan hisoblash, xato turini topish). Javoblari kod ishga tushirilib hisoblangan. Qo’shimcha 92 ta nazariya savoli, xatolar daftari, mavzu bo’yicha mashq
- GitHub isbotini avtomatik tekshirish: havola GitHub API orqali tekshiriladi (repo/commit mavjudligi va sanasi shu kunga mosligi). Faqat GitHub Pages’dagi nusxada ishlaydi
- Kuzatuv: mavzular bo’yicha o’zlashtirish, reja bo’yicha holat va prognoz, qoldirilgan kunlar, haftalik aniqlik va fokus
- Har kuni: kun rejasi, tipik xatolar, o’zingizga savol, «tayyor» mezoni
- Yutuqlar (badge) va portfolio generatori: isbot havolalaringiz bitta faylga yig’iladi
- Haftalik testlar (shu hafta + takrorlash) va bosqich imtihonlari (xato savollar qayta so’raladi)
- Nazorat bo’limi: umumiy ball, daraja, ogohlantirishlar, 14 kunlik grafik, haftalik jadval
- Har kun uchun rasmiy manbalarga havolalar (CS50P, CS50 SQL, pandas, Open-Meteo, NASA POWER, GitHub Docs, Telegram Bot API, OpenStreetMap)
- Telefon kalendari uchun .ics eksport (kunlik eslatmalar)
- Progress brauzerda saqlanadi, zaxira nusxa olish mumkin

## GitHub Pages’da nashr qilish
1. github.com’da yangi repo oching (masalan `datayol`).
2. Shu papkadagi barcha fayllarni (shu jumladan `.github` va `.nojekyll`) repoga yuklang.
3. Settings → Pages → Source: **GitHub Actions** ni tanlang.
4. `main` branch’ga push qiling. Sayt `https://<username>.github.io/datayol/` manzilida ochiladi.

## Telefonga o’rnatish
Saytni telefon brauzerida oching, menyudan «Bosh ekranga qo’shish» (Add to Home Screen) ni tanlang.

## Fayllar
`index.html` (ilova), `manifest.json`, `sw.js` (oflayn), `icon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `.github/workflows/pages.yml`, `.nojekyll`.

## Yangilash
Rejani `index.html` ichidagi `W` massivida o’zgartiring. `sw.js` dagi `CACHE` versiyasini oshiring.
