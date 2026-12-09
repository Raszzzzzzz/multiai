# MultiAI — GitHub Pages

Template frontend AI workspace dengan desain **Dark Glassmorphism + Bento Grid**, responsive layout, sidebar interaktif, pemilih model, prompt library, compare view, dan export chat.

## Jalankan lokal
Buka `index.html` di browser, atau gunakan ekstensi Live Server.

## Deploy ke GitHub Pages
1. Buat repository baru di GitHub, misalnya `multiai`.
2. Upload semua file di folder ini (`index.html`, `styles.css`, `app.js`, `README.md`) ke root repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
6. Tunggu proses selesai. Website akan tersedia di `https://USERNAME.github.io/multiai/`.

## Status integrasi AI
Versi ini adalah frontend statis yang bisa di-host di GitHub Pages. Balasan chat dan hasil Compare masih berupa **demo lokal**, bukan jawaban dari GPT, Claude, atau Gemini sungguhan.

Untuk menghubungkan model AI sungguhan:
- Buat backend/API proxy terpisah (misalnya serverless function).
- Simpan API key di environment variable backend, bukan di `app.js` atau repository publik.
- Backend menerima `model`, `messages`, lalu meneruskan request ke provider yang sesuai.
- Ganti fungsi `demoReply()` dan handler Compare di `app.js` dengan `fetch()` ke endpoint backend milikmu.
- Tambahkan autentikasi, rate limit, validasi input, dan batas penggunaan sebelum dipublikasikan.

**Penting:** Jangan pernah menaruh API key rahasia di frontend GitHub Pages. Semua kode frontend dapat dilihat pengunjung.

## Struktur
```text
multiai/
├── index.html
├── styles.css
├── app.js
└── README.md
```
