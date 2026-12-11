# Railway'ga joylash

Loyiha Railway uchun tayyor: `railway.json` (ishga tushirish: `python main.py`, xato bo'lsa qayta ishga tushadi), `Procfile` (`worker: python main.py`), `.python-version` (Python 3.12), `requirements.txt`.

## 1. GitHub
Loyiha fayllarini GitHub repo'ga yuklang (zip'ni emas, ichidagi fayllarni). `main.py`, `railway.json`, `requirements.txt`, `.python-version` va `tests/` papkasi repo'ning bosh sahifasida turishi kerak.

## 2. Railway loyiha
1. railway.com → **New Project** → **Deploy from GitHub repo** → repo'ni tanlang.
2. Shu loyihada **+ Create** (yoki **New**) → **Database** → **Add PostgreSQL**.

## 3. Variables (bot servisi → Variables)
| Nomi | Qiymati |
|---|---|
| `BOT_TOKEN` | BotFather bergan token |
| `ADMIN_LOGIN` | admin |
| `ADMIN_PASSWORD` | kuchli parol (standart parol bilan bot ishga tushmaydi) |
| `DATABASE_URL` | `${{Postgres.DATABASE_URL}}` |
| `TIMEZONE` | Asia/Tashkent |

`DATABASE_URL` ni qo'lda yozmang: Variables → **Add Reference** → Postgres → `DATABASE_URL` ni tanlang (yoki aynan `${{Postgres.DATABASE_URL}}` deb yozing).

## 4. Tekshirish
Deployments → **View logs** ichida `Olimpiada bot ishga tushdi. Versiya: ...` chiqishi kerak. Telegram'da botga `/versiya` yozing.

## Muhim
- Bitta token bilan bot faqat bitta joyda ishlashi kerak. Render'dagi servisni o'chiring (Suspend yoki Delete), aks holda ikkalasi to'qnashadi ("Conflict: terminated by other getUpdates request").
- Railway'ga Public Domain shart emas: bot polling rejimida ishlaydi.
- Railway bepul sinov (trial) krediti tugasa deploylar to'xtaydi ("Limited Access"). Doimiy ishlashi uchun Hobby tarif (oyiga ~5$) kerak.
