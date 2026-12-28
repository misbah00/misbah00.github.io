# misbah00.github.io

Portofolio pribadi Muhammad Misbah Aulawy — HTML + CSS polos, di-hosting di GitHub Pages.

- `index.html` — halaman utama (Bahasa Indonesia)
- `en/index.html` — halaman utama (Bahasa Inggris)
- `styles.css` — gaya (light/dark otomatis lewat `prefers-color-scheme`)
- `photo.jpg` — foto profil (480×480, dipotong persegi dari foto asli)
- `cv.pdf` — CV Bahasa Indonesia untuk diunduh (dibuat dari `cv.html`)
- `cv.html` — sumber CV Bahasa Indonesia
- `cv-en.pdf` — CV Bahasa Inggris untuk diunduh (dibuat dari `cv-en.html`)
- `cv-en.html` — sumber CV Bahasa Inggris

Regenerate PDF (keduanya 1 halaman A4, foto diambil dari `photo.jpg`):

```bash
chromium --headless --no-sandbox --no-pdf-header-footer --print-to-pdf=cv.pdf    file://$PWD/cv.html
chromium --headless --no-sandbox --no-pdf-header-footer --print-to-pdf=cv-en.pdf file://$PWD/cv-en.html
```

Konten diambil dari `Draft_CV_ATS_Muhammad_Misbah_Aulawy.docx`.
