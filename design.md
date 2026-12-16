# Design System & Blueprint — Editorial Dark Portfolio (`design.md`)

Dokumen ini berisi spesifikasi desain (*design system*, token visual, tipografi, struktur layout, dan komponen) berdasarkan referensi desain portofolio bergaya **Editorial Dark Monochrome + Metallic Silver**.

---

## 1. Konsep & Arahan Visual

- **Gaya Utama:** Editorial Dark Luxury, Modern Minimalist, High-Contrast Typography.
- **Kesan Pertama:** Profesional, tegas, matang secara visual, dan berfokus pada karya (*work-first*).
- **Motif Visual:**
  - Permukaan gelap berlapis (*layered obsidian surfaces*) dengan border garis tipis (*hairline borders*).
  - Aksen cahaya metalik (*brushed silver gradient*) pada tombol utama dan banner CTA.
  - Elemen dekoratif halus berupa garis lengkung orbital (`1px`) dan ikon bintang 4-sudut (`✦`) yang dipakai secukupnya sebagai pemanis visual.

---

## 2. Design Tokens (Warna & Permukaan)

### Palet Warna
| Token | Nilai | Penggunaan |
| :--- | :--- | :--- |
| `--bg-base` | `#0C0E12` | Latar belakang utama halaman |
| `--bg-surface` | `#15181E` | Latar belakang kartu, panel stats, dan section box |
| `--bg-surface-elevated` | `#1B1F27` | Hover state kartu atau badge tool |
| `--bg-radial-glow` | `radial-gradient(circle, rgba(255,255,255,0.06) 0%, transparent 70%)` | Pencahayaan lembut di belakang foto hero & CTA |
| `--border-subtle` | `rgba(255, 255, 255, 0.08)` | Border default kartu dan garis pemisah (*divider*) |
| `--border-hover` | `rgba(255, 255, 255, 0.22)` | Border saat hover pada kartu interaktif |
| `--text-primary` | `#F4F4F5` | Judul display, angka metrik, dan teks utama |
| `--text-secondary` | `#A1A1AA` | Deskripsi paragraf dan teks pendukung |
| `--text-muted` | `#71717A` | Label kategori, caption uppercase, dan footer |
| `--accent-metallic` | `linear-gradient(135deg, #F8FAFC 0%, #CBD5E1 48%, #94A3B8 100%)` | Tombol CTA utama (*Let's Talk*, *View My Work*, *Let's Work Together*) |
| `--accent-text-on-light` | `#0C0E12` | Teks di dalam tombol metalik terang |

### Border Radius & Shadow
- `--radius-sm`: `8px` (badge/tile tool kecil)
- `--radius-md`: `14px` (kartu proyek & panel bagian dalam)
- `--radius-lg`: `20px` (panel stats bar, process bar, & banner CTA)
- `--radius-pill`: `9999px` (tombol kapsul & tombol panah lingkaran `↗`)

---

## 3. Tipografi

| Peran | Rekomendasi Font | Ukuran & Gaya |
| :--- | :--- | :--- |
| **Monogram Brand** | `Playfair Display` / `Cormorant Garamond` | `24px–28px`, Serif, kontras tinggi (contoh: `OS`) |
| **Hero Display Title** | `Oswald` / `Anton` / `Bebas Neue` | `clamp(3.2rem, 8vw, 6.5rem)`, Uppercase, `font-weight: 700`, `line-height: 0.92`, `letter-spacing: -0.02em` |
| **Section Title / Eyebrow** | `Inter` / `Plus Jakarta Sans` | `12px–14px`, Uppercase, `letter-spacing: 0.12em`, `font-weight: 600`, warna `--text-muted` |
| **Card Title** | `Plus Jakarta Sans` / `Inter` | `20px–24px`, `font-weight: 600`, `line-height: 1.2` |
| **Metric Number** | `Plus Jakarta Sans` | `36px–44px`, `font-weight: 700`, `letter-spacing: -0.03em` |
| **Body & Deskripsi** | `Inter` | `14px–15px`, `line-height: 1.6`, warna `--text-secondary` |

---

## 4. Layout Grid & Spacing

- **Container Maksimal:** `1160px` (`margin: 0 auto`, `padding: 0 24px`).
- **Jarak Antar Section:** `80px–100px` di desktop, `56px` di mobile.
- **Gap Grid Standar:** `20px–24px`.

---

## 5. Struktur & Spesifikasi Tiap Section

### A. Navbar (Sticky Top)
- **Struktur 3 Bagian (Flexbox `space-between`):**
  1. **Kiri:** Logo monogram serif (misal `OS`).
  2. **Tengah/Kanan:** Menu teks uppercase (`WORK`, `CAPABILITIES`, `ABOUT`, `CONTACT`) berukuran `12px`, `letter-spacing: 0.1em`.
  3. **Paling Kanan:** Tombol pill metalik `LET'S TALK ↗`.

### B. Hero Section (Editorial Split + Portrait Overlap)
- **Grid:** 2 kolom asimetris (`1.15fr 0.85fr`).
- **Kolom Kiri:**
  - *Eyebrow text* uppercase (`DIGITAL EXPERIENCES THAT INSPIRE`).
  - Judul raksasa 2 baris (*condensed bold uppercase*, contoh: `DIGITAL` / `DESIGNER`).
  - Deskripsi singkat maksimal 2 baris.
  - 2 aksi sejajar: tombol utama persegi/pill metalik (`VIEW MY WORK ↗`) + tombol sekunder teks/ikon (`DOWNLOAD RESUME ↓`).
- **Kolom Kanan:**
  - Foto portrait bernuansa editorial/monokrom yang menyatu dengan background gelap (*subtle vignette/fade* di tepi bawah).
  - Garis lengkung orbital tipis + ikon `✦` di sisi kanan foto.
  - Label status ketersediaan di pojok kanan bawah hero (`AVAILABLE FOR` / `FREELANCE` / `PROJECTS ↗`).

### C. Metrics / Social Proof Bar (4 Kolom)
- Satu panel `--bg-surface` dengan `border-radius: 20px` dan `border: 1px solid var(--border-subtle)`.
- Dibagi menjadi 4 kolom sejajar dengan pemisah vertikal `1px solid var(--border-subtle)`.
- Isi per kolom (rata tengah):
  1. Ikon outline kecil (`18px`)
  2. Angka besar (`6+`, `40+`, `18+`, `12` — atau disesuaikan untuk fresh graduate seperti jumlah proyek, sertifikat, studi kasus, dan tools)
  3. Label uppercase kecil di bawah angka

### D. Featured Work (Grid 3 Kartu Visual)
- **Header Section:** Kiri judul `FEATURED WORK`, kanan tautan `EXPLORE ALL PROJECTS →`.
- **Grid:** `repeat(3, 1fr)` di desktop.
- **Struktur Kartu Proyek:**
  - Rasio kartu mendekati `1:1` atau `4:4.2` dengan background mockup/preview visual karya.
  - Overlay gelap dari bawah ke atas (`linear-gradient(to top, rgba(12,14,18,0.92), transparent 65%)`) agar teks terbaca jelas.
  - **Pojok kiri bawah:** Judul proyek (2 baris) + tag kategori uppercase kecil di bawahnya.
  - **Pojok kanan bawah:** Tombol lingkaran outline (`40px × 40px`) berisi ikon panah `↗`.
  - **Hover:** Border lebih terang + ikon `↗` bergeser halus `2px–3px`.

### E. Capabilities, Tools & Education (Bento 2 Kolom)
- **Kolom Kiri (~55%) — `CORE CAPABILITIES`:**
  - Grid `2 × 3` tanpa box berat (bersih di atas canvas gelap).
  - Tiap item berisi: ikon outline di kiri, judul uppercase (`UI/UX DESIGN`, `WEB DESIGN`, `BRANDING`, `INTERACTION DESIGN`, `DESIGN SYSTEMS`, `PROTOTYPING`), serta deskripsi singkat 2–3 baris.
- **Kolom Kanan (~45%) — 2 Kartu Bertumpuk:**
  1. **`TOOLS & TECHNOLOGIES`:** Grid `3 × 3` berisi tile ikon + nama tool (`Figma`, `HTML/CSS`, `JavaScript`, dll.).
  2. **`CERTIFICATIONS & EDUCATION`:** Daftar vertikal dengan garis pemisah tipis; tiap baris menampilkan badge ikon, nama sertifikasi/gelar, serta institusi & tahun.

### F. My Design Process (Stepper 5 Langkah)
- Satu panel horizontal penuh (`--bg-surface`, `border-radius: 20px`).
- Grid 5 kolom (`01 DISCOVER` → `02 DEFINE` → `03 DESIGN` → `04 DEVELOP` → `05 DELIVER`) dengan garis panah tipis antar langkah.
- Tiap kolom berisi: nomor & judul langkah, deskripsi 2 baris, dan ikon outline di bagian bawah.

### G. Bottom CTA Banner (`LET'S CREATE SOMETHING EXTRAORDINARY`)
- Panel penuh dengan efek sorotan cahaya diagonal lembut di sisi kiri.
- **Layout 3 Kolom di dalam Banner:**
  1. **Kiri:** Headline condensed uppercase besar (`LET'S CREATE SOMETHING EXTRAORDINARY`) + aksen `✦`.
  2. **Tengah:** Kalimat ajakan singkat + tombol metalik `LET'S WORK TOGETHER ↗`.
  3. **Kanan:** Daftar info kontak berikon (Email, WhatsApp/Telepon, Lokasi, Website/LinkedIn).

### H. Footer
- Baris tunggal sejajar (`space-between`):
  - **Kiri:** Teks hak cipta (`© 2026 Oktarina Safira. All Rights Reserved.`).
  - **Kanan:** Label `LET'S CONNECT` diikuti deretan ikon sosial media berukuran kecil.

---

## 6. Aturan Responsif

| Breakpoint | Penyesuaian Layout |
| :--- | :--- |
| **Desktop (`>= 1024px`)** | Semua grid multi-kolom aktif penuh (Hero 2 kolom, Stats 4 kolom, Projects 3 kolom, Capabilities+Tools 2 kolom, Process 5 kolom). |
| **Tablet (`768px – 1023px`)** | Stats bar menjadi `2 × 2`, Featured Work menjadi `2` kolom, Capabilities & Tools bertumpuk vertikal (`1` kolom), Process menjadi `2–3` kolom wrap. |
| **Mobile (`< 768px`)** | Semua section menjadi **1 kolom**. Foto hero diposisikan rapi di atas atau di bawah judul tanpa overlap berlebihan, navbar diringkas, dan ukuran judul display diturunkan menggunakan `clamp()`. |

---

## 7. Catatan Adaptasi untuk Portofolio Oktarina Safira

Jika desain ini diterapkan ke landing page CV **Oktarina Safira**, elemen dari referensi dapat dipetakan menjadi:
- **Monogram:** `OS`
- **Hero Headline:** `UI/UX` / `DESIGNER` (atau `FRONTEND &` / `UI/UX`)
- **Tagline:** *"Mengubah ide menjadi pengalaman digital yang menarik, interaktif, dan mudah digunakan."*
- **Stats Bar:** Jumlah Proyek Desain, Studi Kasus UI/UX, Tools Dikuasai, dan Status Kelulusan/Sertifikasi.
- **Featured Work:** Kartu pertama menampilkan preview **D'O Coffee – Coffee Shop Website Design** dengan tombol `↗` menuju prototipe Figma.
- **Contact CTA:** Mengarahkan langsung ke tombol WhatsApp dan tautan LinkedIn `oktarina-safira-156294456`.
