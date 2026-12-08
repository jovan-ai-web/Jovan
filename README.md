# Jovan
Jovan AI × J.MUSE (jovan.ai.id) — Ideas into Experiences Jovan AI × J.MUSE adalah ekosistem digital yang didirikan dan dipimpin oleh JCM (Founder, Creative Director &amp; Executive Coach) di Indonesia. situs resmi ini terhubung langsung dengan kanal terverifikasi milik Jovanly Clieve Musu di Instagram dan Threads (@jovanlyclieve_), TikTok (@opan_111)

## Struktur repositori

| Path | Isi |
| --- | --- |
| `index.html` | Halaman depan statis jovan.ai.id (Bento Grid v6, HTML + CSS tanpa build) |
| `functions/api/kontak.js` | Cloudflare Pages Function untuk formulir kontak (`POST /api/kontak`), meneruskan data ke webhook n8n |
| `data/code-c-neon-district.json` | Data karakter semesta NEON DISTRICT (Code C) |

Formulir kontak membutuhkan environment variable `N8N_WEBHOOK_URL` dan `N8N_WEBHOOK_SECRET` di dashboard Cloudflare Pages. Jangan pernah menyimpan nilai rahasia di repositori ini.
