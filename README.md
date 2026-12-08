# Apps Script Wrapper untuk Vercel

Project statis ini membungkus Google Apps Script Web App ke dalam `<iframe>` layar penuh sehingga dapat diakses melalui domain Vercel (`*.vercel.app` atau custom domain) tanpa mengubah backend `google.script.run`.

## Cara Deploy ke Vercel via GitHub

1. Buat repository baru di GitHub (misalnya `apps-script-web`).
2. Upload atau push seluruh isi folder ini ke repository GitHub tersebut:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Apps Script Vercel wrapper"
   git branch -M main
   git remote add origin https://github.com/<username>/<repo>.git
   git push -u origin main
   ```
3. Buka [Vercel Dashboard](https://vercel.com/new) dan login.
4. Klik **Add New... -> Project**, lalu pilih repository GitHub Anda.
5. Pada bagian **Framework Preset**, biarkan **Other** (karena ini static HTML).
6. Klik **Deploy**.

## Cara Alternatif via Vercel CLI

Jika Anda ingin deploy langsung dari komputer tanpa GitHub:
```bash
npx vercel login
npx vercel --prod
```

## Catatan Penting

- Pastikan deployment Google Apps Script di sisi Google diatur ke **Who has access: Anyone** dan `HtmlService` mengizinkan embedding (`XFrameOptionsMode.ALLOWALL`) agar halaman tetap tampil di dalam iframe.
- Jika suatu saat Anda membuat deployment baru di Google Apps Script (URL `/exec` berubah), cukup perbarui atribut `src` pada tag `<iframe>` di `index.html`.
