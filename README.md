# Portal Administrasi & Supervisi Sekolah (Vercel Redirect)

Project statis ini mengarahkan pengunjung dari domain Vercel ke Google Apps Script Web App menggunakan redirect sementara (`307` via `vercel.json`) agar dapat dibuka dari akun Google/email dan browser mana saja tanpa kendala pemblokiran `<iframe>` atau third-party cookie.

## Cara Kerja

- `vercel.json` mengarahkan seluruh path (`/(.*)`) ke URL `/exec` Google Apps Script dengan `"permanent": false` (HTTP `307`) agar pembaruan URL `/exec` di masa depan tidak tersimpan permanen di cache browser.
- `index.html` menyediakan fallback meta refresh dan tautan manual.

## Mengubah URL Tujuan

Jika Anda membuat deployment baru di Google Apps Script dan mendapatkan URL `/exec` baru, perbarui URL tersebut di `vercel.json` dan `index.html`, lalu commit ke branch `main` agar Vercel otomatis melakukan redeploy.
