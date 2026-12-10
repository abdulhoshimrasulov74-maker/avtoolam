PREMIER AUTO — VERCEL UCHUN TAYYOR LOYIHA

LOYIHA ICHIDA:
- index.html       — saytning bosh sahifasi
- api/photos.js    — Wikimedia Commons fotosurat qidiruvi uchun Vercel API
- vercel.json      — Vercel sozlamasi

VERCEL'GA JOYLASH:
1. ZIP faylni kompyuterga yuklab oling va alohida papkaga chiqaring.
2. Vercel hisobingizga kiring: https://vercel.com/
3. Add New -> Project ni tanlang.
4. GitHub orqali joylamoqchi bo‘lsangiz, ushbu papkani GitHub repository'ga yuklang va Vercel'da o‘sha repository'ni Import qiling.
5. Framework Preset: Other bo‘lsin.
6. Root Directory: loyiha papkasi (ichida index.html ko‘rinib turishi kerak).
7. Build Command va Output Directory maydonlarini bo‘sh qoldiring.
8. Deploy tugmasini bosing.

VERCEL CLI ORQALI:
1. Node.js o‘rnatilgan kompyuterda terminalni shu papkada oching.
2. `npm install -g vercel`
3. `vercel`
4. Ishlab chiqarish uchun `vercel --prod`

MUHIM:
- ZIP ichidagi fayllarni to‘g‘ridan-to‘g‘ri Vercel'ga fayl sifatida emas, ZIP'dan chiqarilgan loyiha papkasi/repository sifatida joylang.
- Rasm qidirish uchun internet kerak. Har bir model uchun Wikimedia Commons'da mos foto bo‘lmasa, sayt buni ko‘rsatadi.
- Buyurtma/test-drayv formasi demo ko‘rinishida: ma’lumot serverga yoki emailga yuborilmaydi.
