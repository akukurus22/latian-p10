# DEBUG_LOG — Katalog Karya (Latihan P10)

> DRAFT: hipotesis dan bukti di bawah sudah direproduksi di Chromium, tetapi tulis ulang dengan kata-kata Anda sendiri
> setelah mengulang langkahnya di DevTools Anda (dosen memeriksa keaslian log).

Cara kerja tiap bug: reproduksi → hipotesis → bukti alat → perbaikan (berkas:baris) → uji ulang.

---

## BUG-01 (G1) — Logo navbar tidak tampil
- **Reproduksi:** buka `index.html`; di navbar muncul ikon gambar rusak.
- **Hipotesis:**
  1. Berkas SVG-nya rusak/tidak valid → **gugur**: `assets/logo.svg` dibuka langsung di tab baru, logo tampil normal.
  2. Path `src` salah → **terbukti**.
- **Bukti (Network):** permintaan `img/logo.svg` berstatus **404** (di file:// tampil *failed*). Folder `img/` tidak ada; berkasnya ada di `assets/`.
- **Perbaikan:** `index.html:13` — `src="img/logo.svg"` → `src="assets/logo.svg"`. Commit `17d7623`.
- **Uji ulang:** Network `assets/logo.svg` = 200, logo tampil.

## BUG-02 (G2) — Kartu satu kolom di layar lebar
- **Reproduksi:** buka di laptop (> 992 px); kartu menumpuk ke bawah.
- **Hipotesis:**
  1. Class kolom `col-lg-4` salah ketik → **gugur**: Elements menunjukkan `col-12 col-sm-6 col-lg-4` benar pada tiap kartu.
  2. Induk kolom bukan `.row` → **terbukti**.
- **Bukti (Elements → Computed):** `#galeri` hanya `class="g-3"`, `display: block`, tidak `flex`. Kolom Bootstrap hanya bekerja di dalam `.row` (flex-wrap).
- **Perbaikan:** `index.html:34` — `class="g-3"` → `class="row g-3"`. Commit `a4fce37`.
- **Uji ulang:** `#galeri` menjadi `display: flex`, 3 kolom di lebar > 992 px.

## BUG-03 (G3) — Filter kategori tidak berfungsi, TypeError di Console
- **Reproduksi:** pilih "Video" pada filter; daftar tetap 6 kartu.
- **Hipotesis:**
  1. Logika `saring()` salah (mis. `===` vs `||`) → **gugur**: breakpoint di `saring()` tidak pernah tercapai saat opsi diganti, jadi bukan di sini.
  2. Listener `change` tidak terpasang karena elemen tidak ditemukan → **terbukti**.
- **Bukti (Console):** `TypeError: Cannot read properties of null (reading 'addEventListener')` di `main.js:54`. `document.querySelector('#filter-kategori')` di Console mengembalikan `null`; id di HTML adalah `filterKategori` (Elements).
- **Perbaikan:** `main.js:54` — `'#filter-kategori'` → `'#filterKategori'`. Commit `dbbe972`.
- **Uji ulang:** pilih Video → 2 kartu; Console bersih.

## BUG-04 (G4) — Teks "Menampilkan … karya" tidak berubah
- **Reproduksi:** ketik "Video" di kotak cari; kartu tersaring jadi 2 tetapi teks tetap "6 dari 6".
- **Hipotesis:**
  1. `tampil()` tidak terpanggil saat mengetik → **gugur**: kartu ikut berkurang, jadi event `input` jalan.
  2. Teks memakai angka yang salah → **terbukti**.
- **Bukti (breakpoint di `main.js:38`):** pada panel Scope, `hasil.length` = 2 tetapi templat memakai `KARYA.length` = 6.
- **Perbaikan:** `main.js:38` — `${KARYA.length}` pertama → `${hasil.length}`. Commit `9cdde4c`.
- **Uji ulang:** ketik "Video" → "Menampilkan 2 dari 6 karya".

## BUG-05 (G5) — Tombol Detail mati setelah pencarian
- **Reproduksi:** buka halaman, klik Detail (berfungsi). Ketik "Animasi", klik Detail → tidak ada reaksi.
- **Hipotesis:**
  1. `Number(tombol.dataset.id)` gagal cocok dengan `id` → **gugur**: sebelum mencari, tombol yang sama berfungsi.
  2. Tombol baru tidak punya listener karena `tampil()` membuat ulang kartu dengan `replaceChildren`, sedangkan `pasangDetail()` hanya dipanggil sekali → **terbukti**.
- **Bukti (Elements → Event Listeners):** tombol Detail saat halaman baru dibuka punya listener `click`; setelah mengetik, tombol baru tidak punya. Breakpoint di `main.js:52` (`pasangDetail()`) hanya tercapai sekali.
- **Perbaikan:** `main.js:41-52` — hapus `pasangDetail()`, ganti dengan satu listener delegasi di `#galeri` (`closest('button[data-id]')`) sekaligus fungsi `tampilDetail(id)`. Commit `3cf53c3`.
- **Uji ulang:** cari "Animasi" → Detail → panel info tampil; ulangi setelah beberapa kali ganti pencarian, tetap jalan.

## BUG-06 (G6) — Pencarian peka huruf kapital
- **Reproduksi:** ketik "animasi" → 0 kartu (padahal ada "Animasi Logo Himpunan").
- **Hipotesis:**
  1. `trim()` membuang karakter penting → **gugur**: "animasi" tidak memiliki spasi.
  2. `String.includes` membedakan huruf besar/kecil → **terbukti**.
- **Bukti (Console):** `'Animasi Logo Himpunan'.includes('animasi')` → `false`; `.toLowerCase().includes('animasi')` → `true`.
- **Perbaikan:** `main.js:10` dan `main.js:14` — kata dan judul sama-sama di-`toLowerCase()`. Commit `65e49ab`.
- **Uji ulang:** "animasi" → 2 kartu; "ANIMASI" → 2 kartu.

---

## Rapikan aset
- Nama berkas aset sudah huruf kecil-tanda-hubung (`assets/logo.svg`).
- Chrome meminta `/favicon.ico` (404 di server) → ditambah `<link rel="icon" href="assets/logo.svg">`. Commit `chore(aset)` `114cde4`, terpisah dari commit `fix:`.
- Tab Network: semua permintaan 200, tanpa 404.
