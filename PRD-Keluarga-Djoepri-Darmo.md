# PRD — Aplikasi Silsilah Keluarga Besar Djoepri Darmo Prajitno

**Versi:** 2.0  
**Tanggal:** 13 April 2026  
**Penulis:** Ivan (Muhammad Arifin Dzikran)  
**Pengembang IT:** Yogi Satrianto  
**Status:** Siap Handoff ke IT  
**Referensi Mockup:** `keluarga-djoepri-darmo-v7_1.htm`

> **Catatan v2.0:** Dokumen ini menggabungkan PRD v1.0 (spesifikasi fitur & keputusan bisnis) dengan Buku Panduan Logic (flow, pseudocode, algoritma, edge case). Tidak perlu membaca dua dokumen terpisah lagi.

---

## 1. RINGKASAN PRODUK

### 1.1 Apa Ini?
Aplikasi web (mobile-first, responsive) untuk menampilkan silsilah keluarga besar Djoepri Darmo Prajitno. Berfungsi sebagai direktori keluarga digital — anggota bisa melihat pohon keluarga, mengenali saudara dari cabang lain, mengetahui kontak, dan mengelola event keluarga.

### 1.2 Masalah yang Dipecahkan
- Data silsilah hanya ada di ingatan generasi 2 (usia 60-70 tahun), rawan hilang
- Generasi 3 ke bawah sudah mulai tidak saling kenal antar cabang
- Tidak ada direktori kontak terpusat untuk keluarga besar
- Koordinasi event keluarga masih tersebar di berbagai grup WA

### 1.3 Target Pengguna
- ~100+ anggota keluarga, 5 generasi (Gen 0–4)
- Mayoritas akses dari HP (mobile-first)
- Gen 2 (60-70 tahun) sebagai member pasif; Gen 3-4 sebagai pengguna aktif
- Gen 2 yang gaptek bisa dibantu input oleh Gen 3/4

### 1.4 Tim
| Peran | Nama | Tanggung Jawab |
|-------|------|----------------|
| Product Owner | Ivan (Muhammad Arifin Dzikran) | Konsep, PRD, design, admin/developer pertama |
| Supervisor | Yogi Satrianto (kakak ipar Ivan) | Review, arahan, supervisi project |
| IT Developer | Khoirul | Backend, database, deployment |

---

## 2. SISTEM LOGIN & AUTENTIKASI

### 2.1 Metode: Password 3-Tier
Login menggunakan nomor telepon + password. Nomor telepon menentukan SIAPA (profil), password menentukan ROLE (level akses).

**Format nomor telepon:**
- Input format: internasional tanpa `+` dan tanpa leading `0`
- Contoh: `6281310479196` (bukan `081310479196` atau `+6281310479196`)
- Validasi: harus diawali `62`, total 10–15 digit angka

**Password tetap (di-set oleh developer):**
| Level | Password | Akses |
|-------|----------|-------|
| Member | `keluargabesar` | Lihat tree, edit profil sendiri, RSVP, buat event |
| Admin | `AdminDjoepri2026` | Semua member + edit profil siapa saja, tambah/hapus anggota, kelola struktur |
| Developer | `D3v!Djoepri#2026` | Semua admin + balas feedback, promote developer, statistik |

**Catatan untuk IT:**
- Di production, ganti ke WhatsApp OTP (Fonnte/Wablas, ~Rp 50-150/pesan)
- Password di atas hanya untuk mockup/MVP. OTP lebih aman untuk jangka panjang
- Variabel `SESSION_ROLE` menyimpan role per sesi, bukan per user di database

### 2.2 Flow Login
```
[Halaman Login]
    │
    ▼
User ketik nomor telepon (format 628xxx, tanpa + dan tanpa 0 di depan)
    │
    ▼
User ketik password
    │
    ▼ (tombol "Masuk" disabled sampai kedua field terisi)
    │
    ▼
Sistem cek: apakah ada member D[x].ph === input nomor?
    │
    ├── YA → cek password
    │       ├── match PW_MEMBER → SESSION_ROLE = 'member'
    │       ├── match PW_ADMIN  → SESSION_ROLE = 'admin'
    │       ├── match PW_DEV    → SESSION_ROLE = 'developer'
    │       └── tidak match     → error "Password salah"
    │       │
    │       ▼
    │   Set CUR = member ID
    │   Catat ke LOGIN_LOG: { ph, role, timestamp }
    │   Redirect ke halaman Silsilah (home)
    │   Auto-scroll tree ke posisi user
    │
    └── TIDAK → arahkan ke flow registrasi
```

**Aturan:**
- `SESSION_ROLE` itu per-sesi, bukan tersimpan permanen di user. Orang yang tahu password admin bisa login sebagai admin meskipun di database role-nya member. Ini by design untuk mockup.
- Di production dengan OTP: role disimpan di database per user (`D[x].role`), bukan per sesi.

**Edge Case:**
- User ketik nomor format `08xxx` → sistem harus convert: strip leading `0`, prepend `62`
- User ketik nomor dengan `+628xxx` → strip `+`
- Nomor terlalu pendek/panjang → error "Format nomor tidak valid"
- Tombol "Masuk" disabled sampai nomor + password keduanya terisi

### 2.3 Flow Registrasi (Nomor Baru)
```
[Login gagal — nomor tidak ada di database]
    │
    ▼
Tampilkan form registrasi:
  - Nama Lengkap (wajib)
  - Nama Panggilan (wajib)
  - Tanggal Lahir
  - Jenis Kelamin (wajib)
  - Alamat
  - Instagram
  - Orang Tua (wajib — dropdown dari anggota keturunan)
    │
    ▼
Validasi:
  - Field wajib harus terisi → jika kosong, highlight merah + "Wajib diisi"
  - Orang tua harus dipilih
    │
    ▼
Buat member baru:
  - Generate ID unik (format: 'u_' + timestamp)
  - gen = gen orang tua + 1
  - isL = true (keturunan langsung)
  - role = 'member'
  - ph = nomor yang diinput di halaman login
    │
    ▼
Hubungkan ke family unit:
  - Cari F[] dimana f.l === orang_tua_id
  - Jika ada → f.ch.push(newMemberID)
  - Jika tidak ada → buat family unit baru: { l: orang_tua_id, s: null, ch: [newMemberID] }
    │
    ▼
recalcTree() — hitung ulang layout tree
Login otomatis (CUR = new member ID)
```

**Edge Case:**
- Orang tua belum ada di tree → user harus pilih kakek/nenek, admin sambungkan nanti. **BELUM ADA di mockup.** IT buat: opsi "Orang tua saya belum ada" → input manual nama orang tua + pilih kakek/nenek
- Nomor sudah terdaftar di member lain → tolak registrasi: "Nomor sudah digunakan"
- Registrasi sebagai mantu (bukan keturunan langsung) → **BELUM ADA.** IT buat: pilihan "Saya keturunan langsung" vs "Saya mantu/pasangan". Jika mantu: pilih pasangan alih-alih orang tua

---

## 3. SISTEM ROLE (3 LEVEL)

### 3.1 Hierarki
```
Member → Admin → Developer
```

### 3.2 Matriks Hak Akses

| Fitur | Member | Admin | Developer |
|-------|--------|-------|-----------|
| Lihat tree (read-only) | ✅ | ✅ | ✅ |
| Cari anggota | ✅ | ✅ | ✅ |
| Lihat detail profil orang lain | ✅ | ✅ | ✅ |
| Edit profil diri sendiri | ✅ | ✅ | ✅ |
| Upload foto diri sendiri | ✅ | ✅ | ✅ |
| RSVP hadir event | ✅ | ✅ | ✅ |
| Buat event | ✅ | ✅ | ✅ |
| Edit/hapus event sendiri | ✅ | ✅ | ✅ |
| Komentar di event | ✅ | ✅ | ✅ |
| Post feedback | ✅ | ✅ | ✅ |
| Upvote feedback | ✅ | ✅ | ✅ |
| Edit profil siapa saja | ❌ | ✅ | ✅ |
| Upload foto siapa saja | ❌ | ✅ | ✅ |
| Tambah anggota baru | ❌ | ✅ | ✅ |
| Hapus anggota | ❌ | ✅ | ✅ |
| Edit struktur keluarga | ❌ | ✅ | ✅ |
| Hapus/edit event orang lain | ❌ | ✅ | ✅ |
| Promote/demote member ↔ admin | ❌ | ✅ | ✅ |
| Lihat activity log | ❌ | ✅ | ✅ |
| Balas feedback (badge Developer) | ❌ | ❌ | ✅ |
| Promote/demote admin ↔ developer | ❌ | ❌ | ✅ |
| Lihat statistik & login log | ❌ | ❌ | ✅ |
| Tab Admin di bottom nav | ❌ | ✅ | ✅ |

### 3.3 Aturan Penting
- Tidak ada URL admin terpisah — semua login di halaman yang sama, UI yang berbeda
- Admin tidak bisa demote diri sendiri
- Admin tidak bisa mempromosikan ke level developer
- Hanya developer yang bisa mengangkat developer baru
- Developer pertama: Ivan (`6281310479196`). Developer kedua (rencana): Yogi (`62817456910`)

---

## 4. NAVIGASI (BOTTOM NAV)

### 4.1 Layout
| Kondisi | Tab yang Muncul |
|---------|----------------|
| Member | Silsilah — Cari — Event — Profil (4 tab) |
| Admin / Developer | Silsilah — Cari — Event — Profil — Admin (5 tab) |

### 4.2 Perilaku
- Tab aktif: opacity 1, non-aktif: opacity 0.45
- Klik tab = reset semua sub-state (sel, edt, ed, sub, dll)
- Tab "Admin" pakai ikon gear/settings
- Saat sedang edit profil → bottom nav tetap muncul, tapi klik tab lain akan trigger **form dirty warning** jika ada perubahan yang belum disimpan
- Responsive: di desktop (≥768px), ikon dan font diperbesar

---

## 5. HALAMAN SILSILAH (HOME / TREE)

### 5.1 Visualisasi Tree
- **Format:** SVG nodes di dalam `<div>` container, CSS transform untuk zoom/pan
- **Layout:** Horizontal per generasi, vertikal antar generasi
- **Band generasi:** Background bergantian (transparan) dengan label "Gen 0", "Gen 1", dst
- **Node:** Rounded rectangle (120×88px), berisi foto/avatar + nama panggilan
- **Garis:**
  - Solid = kandung / nikah
  - Dashed = anak tiri / angkat
  - Dashed merah (`stroke: #E8836B`) = perceraian
  - Horizontal = pasangan (suami-istri)
  - Vertikal = orang tua ke anak

### 5.2 Badge K/M di Node
- **K** (biru) = Keturunan langsung Djoepri Darmo
- **M** (oranye) = Mantu (pasangan dari luar keluarga)
- Ditampilkan di pojok kanan atas setiap node

### 5.3 Warna Node
| Kondisi | Background | Border |
|---------|-----------|--------|
| Laki-laki hidup | `#E3F0F9` | `#7BAFD4` |
| Perempuan hidup | `#F9E8F2` | `#D4A0B9` |
| Almarhum/ah | `#ECEFF1` | `#B0BEC5` |

### 5.4 Highlight
- **Current user:** border amber dashed `stroke-dasharray="5,3"`
- **Hasil search/jump:** border putih tebal dengan glow, berbeda dari current user

### 5.5 Zoom System (Google Maps Style)
**Pendekatan teknis:** CSS `transform: translate(X,Y) scale(Z)` pada `.tree-canvas` — BUKAN resize container.

```
Container (.tw) = viewport tetap (100% layar)
Tree canvas (.tc) = div yang bisa di-transform
Transform: translate(camX, camY) scale(zoom)
```

**Zoom via Scroll Wheel / Trackpad:**
```
1. Tangkap event 'wheel' pada container .tw
2. Hitung posisi cursor relatif terhadap tree canvas:
   mx = (e.clientX - rect.left - camX) / zoom
   my = (e.clientY - rect.top  - camY) / zoom
3. Update zoom:
   newZoom = clamp(zoom * (1 + delta), minZoom, maxZoom)
4. Adjust camera agar titik di bawah cursor TETAP di bawah cursor:
   camX = e.clientX - rect.left - mx * newZoom
   camY = e.clientY - rect.top  - my * newZoom
5. Apply: transform = translate(camX, camY) scale(newZoom)
```

**Zoom via Pinch (Touch):**
```
1. Tangkap touchstart (2 jari) → catat jarak awal + titik tengah
2. Tangkap touchmove (2 jari):
   a. Hitung jarak baru antara 2 jari
   b. Ratio = jarak_baru / jarak_awal
   c. Titik tengah = midpoint antara 2 jari
   d. Update zoom relatif terhadap titik tengah (rumus sama seperti wheel)
   e. Sekaligus pan (translate) mengikuti pergerakan midpoint
3. touchend → selesai
```

**Zoom via Tombol +/-:**
```
1. Hitung titik tengah viewport:
   cx = containerWidth / 2
   cy = containerHeight / 2
2. Hitung posisi tengah di tree coordinates:
   mx = (cx - camX) / zoom
   my = (cy - camY) / zoom
3. Update zoom:
   newZoom = zoom * 1.3  (tombol +)
   newZoom = zoom / 1.3  (tombol -)
4. Adjust camera agar titik tengah tetap di tengah:
   camX = cx - mx * newZoom
   camY = cy - my * newZoom
```

**Pan (Drag):**
```
1. pointerdown di .tw (bukan di node) → mulai drag
2. pointermove → update camX, camY berdasarkan delta mouse
3. pointerup → catat velocity → momentum animation via RAF
4. Momentum: velocity *= friction (0.92) setiap frame sampai < 0.5px
```

**Batas Zoom:**
```
minZoom = Math.min(containerWidth / TW, containerHeight / TH) * 0.9
  → seluruh tree fit di layar
maxZoom = containerWidth / (NW * 3)
  → ~3 node terlihat selayar (zoom in maksimal)
```

**Batas Pan (Clamp):**
```
Padding 80px dari tepi tree
camX: min = containerWidth  - TW * zoom - 80,  max = 80
camY: min = containerHeight - TH * zoom - 80,  max = 80
```

| Input | Perilaku |
|-------|----------|
| Pinch (HP) | Zoom ke titik tengah antara dua jari |
| Scroll wheel (desktop) | Zoom ke posisi cursor mouse |
| Tombol +/- | Zoom ke titik tengah viewport yang sedang terlihat |
| Drag/swipe | Pan ke segala arah, momentum physics (friction 0.92, RAF-throttled) |

### 5.6 Mini-map
- Canvas kecil (120×70px) di pojok kanan bawah
- Menampilkan overview seluruh tree sebagai dot/rectangle kecil
- Rectangle semi-transparan menunjukkan viewport saat ini
- Bisa di-drag untuk navigasi cepat

### 5.7 Search di Silsilah
```
[User ketik di search box "Cari di silsilah..."]
    │
    ▼
oninput: filter D{} by nama/panggilan → render hasil di #tsr (dropdown)
  - Hasil max 8 item
  - Setiap item: avatar + nama + gen
    │
    ▼
[User klik salah satu hasil]
    │
    ▼
jumpTo(id):
  1. Tutup dropdown
  2. Hitung posisi node di tree (dari layout cache)
  3. Adjust camX/camY agar node di tengah viewport
  4. Set highlighted = id (border putih glow)
  5. S.sel = id → popup detail muncul
  6. render()
```

**Aturan UX:**
- Keyboard TETAP terbuka saat mengetik — `renderSearchResults()` hanya update `#tsr` div, bukan re-render seluruh halaman
- `onblur`: delay 500ms sebelum tutup dropdown agar user bisa klik result
- `onmousedown` pada result item: mencegah blur sebelum klik tercapai

### 5.8 Landing Position
- Saat pertama masuk, tree auto-scroll ke posisi current user
- Zoom level default menampilkan user + 1 gen di atas + 1 gen di bawah

### 5.9 Klik Node
- Klik node → buka bottom sheet popup detail (lihat Section 7)
- Popup: slide up dari bawah, overlay gelap, scrollable
- Drag handle di atas untuk dismiss (atau klik overlay)

### 5.10 Algoritma Tree Layout

Setiap **Family Unit** = 1 pasangan + anak-anak mereka:
```
┌──────┐   ┌──────┐
│ L(K) │───│ S(M) │    ← L = lineage (keturunan), S = spouse (mantu)
└──────┘   └──────┘
     │
  ┌──┼──┐
  │  │  │               ← Anak-anak, dari junction line horizontal
  A  B  C
```

**Step 1 — Hitung lebar subtree `sw(pid)` (rekursif, bawah ke atas):**
- Leaf node (tidak punya anak) = 1 × NW (lebar node)
- Node punya anak = jumlah lebar semua anak + spacing
- Node punya pasangan = minimal 2 × NW + CG (couple gap)
- Cache di `wC{}` untuk performa

**Step 2 — Layout posisi `lay(pid, startX, genY)` (rekursif, atas ke bawah):**
- Tempatkan pasangan di titik tengah subtree mereka
- L (lineage) di kiri, S (spouse) di kanan
- Garis horizontal antara L dan S
- Garis vertikal dari tengah pasangan ke junction line
- Junction line horizontal menghubungkan semua anak
- Garis vertikal dari junction ke masing-masing anak

**Step 3 — Garis:**
- Solid = nikah / kandung
- Dashed biasa (`stroke-dasharray="6,3"`) = anak tiri / angkat
- Dashed merah (`stroke-dasharray="6,3"`, `stroke: #E8836B`) = perceraian
- Marriage line lebih tebal (2.5px) dari parent-child line (1.5px)

**Kapan `recalcTree()` dipanggil:**
- Setelah tambah anggota baru
- Setelah hapus anggota
- Setelah ubah struktur keluarga (pindah anak, ubah pasangan, toggle status cerai)
- Setelah registrasi user baru
- **TIDAK** setelah edit profil biasa (nama, alamat, dll)

**Aturan penting implementasi:**
- `let TW, TH` harus `let` (bukan `const`) karena di-reassign setelah recalcTree
- Node tanpa foto: tampilkan inisial huruf pertama nama panggilan
- Node dengan foto: SVG `<image>` dengan `clipPath` rounded rectangle + `preserveAspectRatio="xMidYMid slice"`

---

## 6. HALAMAN CARI

### 6.1 Fitur
- Search by: nama lengkap, nama panggilan, kota/alamat
- Default sort: by gen (ascending), then nama (alphabetical)
- Tampilkan: avatar, nama (dengan prefix Alm./Almh.), badge K/M, alamat, generasi
- Klik → buka popup detail (sama seperti klik node di tree)

---

## 7. POPUP DETAIL PROFIL (BOTTOM SHEET)

### 7.1 Konten
1. **Header:** Foto/avatar, nama lengkap, nama panggilan, badge K/M, generasi, tahun lahir-wafat
2. **Completeness bar:** Persentase kelengkapan profil (7 field: nama, panggilan, tanggal lahir, alamat, WA, IG, foto)
3. **Info kontak:** Tanggal lahir, alamat + link Maps, WhatsApp (link langsung), Instagram (link langsung)
4. **Untuk yang wafat:** Kontak WA/IG disembunyikan. Tampilkan alamat pemakaman + link Maps
5. **Hubungan keluarga:** Kakek/nenek, orang tua, saudara kandung, saudara tiri, anak, cucu — semua clickable (chips yang bisa diklik → loncat ke node)
6. **Pernikahan:** List pasangan, status nikah/cerai, daftar anak per pasangan
7. **Anak angkat:** Badge kuning "Anak angkat" jika status adopted = true
8. **Tombol aksi:**
   - "Tambah Pasangan" + "Tambah Anak" (hanya muncul untuk admin+)
   - "Edit Profil" (muncul untuk admin+ atau diri sendiri)

### 7.2 Algoritma Relasi — `getRel(id)`
```
PARENTS:
  Cari F[] dimana f.ch contains id → return f.l dan f.s

GRANDPARENTS:
  Untuk setiap parent di PARENTS → cari F[] dimana f.ch contains parent.id → return f.l dan f.s

SIBLINGS:
  f.ch (dari family unit yang sama dengan id) minus diri sendiri

STEP-SIBLINGS:
  Cari F[] lain dimana f.l === parent.l atau f.s === parent.s → anak-anak di family unit lain

CHILDREN:
  Cari F[] dimana f.l === id atau f.s === id → return f.ch

GRANDCHILDREN:
  Untuk setiap child → cari F[] dimana f.l === child.id atau f.s === child.id → return f.ch
```

Semua orang di chips CLICKABLE → `goPerson(id)`

**ATURAN — Definisi Ipar:** Ipar = saudara kandung dari pasangan (spouse's siblings only). BUKAN pasangan dari saudara kandung kita. Ini penting untuk `getRel()` — relasi ini belum diimplementasikan di mockup (lihat Logic Gap 16.1 item 4).

### 7.3 Buka & Tutup Bottom Sheet
**Trigger buka:**
- Klik node di tree
- Klik nama di search result
- Klik nama di hubungan keluarga (chips)
- Klik penyelenggara event
- Klik komentator event
- Klik nama di feedback
- Klik nama di activity log

**Mekanisme:**
```
S.sel = member_id
render() → renderDetail() appended ke content
Overlay gelap muncul (onclick: tutup)
Popup slide up dari bawah
```

**Tutup:**
- Klik overlay gelap
- Klik drag handle (di mockup: onclick. IT bisa upgrade ke swipe-down gesture)

### 7.4 Navigasi Lintas Tab — `goPerson(id)`
```
goPerson(id):
  1. Reset state: S.tab = 'home', S.ed = null, S.fb = false, S.notif = false
  2. Set S.sel = null (sementara)
  3. render() → tampilkan tree
  4. setTimeout 200ms:
     a. Set highlighted = id → tree re-render dengan highlight node
     b. Adjust camX/camY agar node di tengah viewport
     c. S.sel = id → popup detail muncul
     d. render()
```

Digunakan dari: popup detail → klik relasi, event → klik penyelenggara/komentator, feedback → klik nama, activity log → klik nama.

---

## 8. EDIT PROFIL

### 8.1 Form Fields

| Field | Tipe Input | Wajib? | Validasi |
|-------|-----------|--------|----------|
| Nama Lengkap | text | Ya | Non-empty |
| Nama Panggilan | text | Ya | Non-empty |
| Tanggal Lahir | date picker (native `<input type="date">`) | Tidak | Format ISO |
| Jenis Kelamin | dropdown (Laki-laki / Perempuan) | Ya | - |
| Status | dropdown (Hidup / Sudah Wafat) | Tidak | - |
| Tahun Wafat | number (1800-3000, hanya digit) | Tidak* | *Wajib jika status Wafat |
| Alamat Pemakaman | text | Tidak | Muncul jika status Wafat |
| Alamat Rumah | text | Tidak | Label berubah jadi "Alamat Terakhir" jika wafat |
| Link Google Maps | text | Tidak | Validasi URL (opsional) |
| Nomor Telepon (WA) | text | Tidak | Format 628xxx |
| Instagram | text | Tidak | Tanpa `@`, sistem yang menambahkan |
| Anak Angkat | checkbox | Tidak | Boolean |
| Orang Tua | dropdown (pilih dari anggota keturunan) | Tidak* | *Muncul hanya untuk keturunan langsung |

### 8.2 Flow Edit Profil
```
[Klik "Edit Profil" di popup/profil]
    │
    ▼
Cek akses:
  ├── Diri sendiri (S.edt === CUR) → BOLEH
  ├── Admin/Developer → BOLEH edit siapa saja
  └── Member edit orang lain → TOLAK: "Tidak memiliki akses"
    │
    ▼
Tampilkan form (pre-filled dengan data existing)
    │
formDirty = true (otomatis saat input/select berubah)
    │
[User klik Simpan]
    │
    ▼
Validasi:
  ├── Nama Lengkap kosong → highlight merah
  ├── Nama Panggilan kosong → highlight merah
  └── Scroll ke field pertama yang error
    │
    ▼ (semua valid)
    │
Update D[id] dengan nilai dari form:
  D[id].n      = pf_name.value
  D[id].nk     = pf_nick.value
  D[id].bd     = pf_bd.value
  D[id].g      = pf_gender (M/F)
  D[id].dy     = pf_dy.value (jika wafat)
  D[id].burial = pf_burial.value
  D[id].addr   = pf_addr.value
  D[id].gm     = pf_gm.value
  D[id].ph     = strip semua non-digit, strip leading '+' dan '0', pastikan dimulai '62'
  D[id].ig     = strip '@' di depan jika ada
  D[id].au     = nowStr()
    │
    ▼
Jika status cerai berubah:
  - Cari family unit dari dropdown data-fam-id
  - f.st = 'cerai' atau 'married'
  - recalcTree() (garis berubah)
    │
    ▼
pushLog('memperbarui profil', D[id].nk)
formDirty = false
toast('Profil berhasil diperbarui!')
Kembali ke halaman sebelumnya
```

**Aturan tambahan:**
- Status wafat → field tambahan muncul (tahun wafat, alamat pemakaman)
- Label alamat berubah: "Alamat Rumah" → "Alamat Terakhir" saat status wafat
- Prefix nama: otomatis "Alm." (laki-laki) atau "Almh." (perempuan) jika `dy` terisi

**Edge Case:**
- User klik Back tanpa simpan → popup "Perubahan belum disimpan. Yakin mau keluar?"
- User klik tab bottom nav tanpa simpan → popup yang sama
- User klik "Tambah Pasangan" / "Tambah Anak" tanpa simpan → popup yang sama
- Double-click tombol Simpan → `isModalOpen` flag mencegah duplikasi (lihat Section 19)

### 8.3 Hubungan Keluarga (di bawah form profil)
- Daftar pasangan dengan status pernikahan (dropdown: Masih Menikah / Cerai)
- Ubah status cerai → garis di tree berubah dari solid ke dashed
- Tombol "Tambah Pasangan" dan "Tambah Anak" (admin+)

### 8.4 Form Dirty Warning

**Mekanisme:**
```javascript
// Global listener: setiap perubahan input → formDirty = true
document.addEventListener('input', ...) → pada semua .inp, select, textarea

function checkDirty(callback) {
  if (!formDirty) {
    callback();
    return;
  }
  confirm2('Perubahan belum disimpan. Yakin mau keluar?', () => {
    formDirty = false;
    callback();
  });
}
```

**Dipasang di:**
- Tombol Back (←) di Edit Profil
- Tombol Back (←) di Buat Event
- Tombol Back (←) di Admin sub-pages
- Tombol Back (←) di Tambah Anggota
- Tombol "Tambah Pasangan" dan "Tambah Anak" di Edit Profil
- Semua tab di bottom nav
- **TIDAK** di tombol Simpan (karena simpan = commit, bukan navigasi)

### 8.5 Foto Profil — Interactive Crop

**Flow:**
```
[Klik "Ganti Foto"]
    │
    ▼
<input type="file" accept="image/*"> → file picker terbuka
    │
    ▼
FileReader → readAsDataURL → dapat base64 string
    │
    ▼
showCropDialog(base64src, memberID):
  1. Buat Image object, tunggu onload
  2. Hitung dimensi display (max width = layar - 32px atau 360px)
  3. Kotak crop persegi, ukuran = sisi terpendek gambar
  4. Posisi awal crop: tengah gambar
  5. User drag kotak crop ke posisi yang diinginkan
    │
    ▼
[User klik "Simpan"]
    │
    ▼
Canvas 200×200px:
  drawImage(img, cropX, cropY, cropSize, cropSize, 0, 0, 200, 200)
  toDataURL('image/jpeg', 0.85)
    │
    ▼
D[memberID].photo = dataURL
pushLog('mengunggah foto profil', D[memberID].nk)
toast('Foto berhasil disimpan!')
render() → foto muncul di semua tempat (tree, popup, profil, search, RSVP)
```

**SVG tree node (foto di-clip):**
```svg
<defs>
  <clipPath id="cp_{id}">
    <rect x="{x}" y="{y}" width="{AV}" height="{AV}" rx="{AV*0.32}"/>
  </clipPath>
</defs>
<image href="{photo}" x="{x}" y="{y}" width="{AV}" height="{AV}"
       clip-path="url(#cp_{id})" preserveAspectRatio="xMidYMid slice"/>
```

**LOGIC GAP — Perlu dikembangkan IT:**
- Crop hanya bisa drag, belum bisa resize kotak crop. IT perlu tambahkan resize handle di corner
- Poster event juga perlu crop UI yang sama
- Storage foto: di production, simpan ke object storage (S3/Cloudflare R2), bukan base64

---

## 9. EVENT

### 9.1 Siapa Bisa Apa

| Aksi | Member | Admin | Developer |
|------|--------|-------|-----------|
| Lihat semua event | ✅ | ✅ | ✅ |
| Buat event | ✅ | ✅ | ✅ |
| Edit event sendiri | ✅ | ✅ | ✅ |
| Hapus event sendiri | ✅ | ✅ | ✅ |
| Edit/hapus event orang lain | ❌ | ✅ | ✅ |
| RSVP hadir | ✅ | ✅ | ✅ |
| Komentar | ✅ | ✅ | ✅ |

### 9.2 Data Event

| Field | Tipe | Wajib? |
|-------|------|--------|
| Nama Acara | text | Ya |
| Tanggal | date picker | Ya |
| Waktu Mulai | time picker | Ya |
| Waktu Selesai | time picker | Tidak |
| Tempat | text | Ya |
| Link Google Maps | text | Tidak |
| Penyelenggara | dropdown (otomatis = current user) | Ya |
| Deskripsi | textarea | Tidak |
| Poster | file upload (image) | Tidak |

### 9.3 Buat Event
```
[User klik "Buat Event" dari tab Event atau dari Profil]
    │
    ▼
Form: Nama Acara*, Tanggal*, Waktu Mulai*, Waktu Selesai, Tempat*, Link Maps, Deskripsi, Poster
    │
    ▼
Validasi field wajib
    │
    ▼
EV.push({
  id: 'ev_' + timestamp,
  title,
  dt:    new Date(tanggal + waktu_mulai),
  dtEnd: new Date(tanggal + waktu_selesai),
  org:   CUR,
  rsvp:  {},
  comments: [],
  ...
})
    │
    ▼
pushLog('membuat event', title)
toast('Event berhasil dibuat!')
```

### 9.4 Status Event (Auto-categorize)
```javascript
function evStatus(ev) {
  const now = new Date();
  if (ev.dtEnd && now > ev.dtEnd) return 'done';    // Selesai
  if (now >= ev.dt)               return 'ongoing'; // Sedang berlangsung
  return 'upcoming';                                // Mendatang
}
```

Di halaman event, ditampilkan 3 section: **Sedang Berlangsung → Mendatang → Selesai**.

### 9.5 RSVP
```
[User klik "Saya Hadir"]
    │
    ▼
ev.rsvp[CUR] = 1
pushLog('konfirmasi hadir', ev.title)
toast('Konfirmasi hadir berhasil!')
```

- Hanya opsi "Hadir" (tidak ada "Tidak Bisa" / "Mungkin")
- Tidak mengisi = dianggap tidak hadir

**Tampilan berdasarkan role:**
- **Penyelenggara:** daftar avatar + nama yang sudah RSVP + jumlah total
- **Non-penyelenggara:** tombol "Saya Hadir" (berubah jadi "Kamu sudah konfirmasi hadir" setelah klik) + link "Hubungi Penyelenggara via WA" (`href: https://wa.me/{org.ph}`)

### 9.6 Komentar Event
```
[User ketik komentar → klik kirim]
    │
    ▼
Validasi: input tidak kosong
    │
    ▼
ev.comments.push({ by: CUR, t: text, ts: nowStr() })
toast('Komentar ditambahkan')
render() → komentar muncul di list
```

- Urutan kronologis
- Tampilkan: avatar, nama panggilan (clickable → goPerson), timestamp, isi komentar

### 9.7 Edit Event
**LOGIC GAP — BELUM ADA DI MOCKUP:**
```
IT PERLU BUAT:
[Owner/Admin klik Edit]
    │
    ▼
Form yang sama seperti "Buat Event" tapi PRE-FILLED dengan data existing
    │
    ▼
Simpan → update ev object
pushLog('mengedit event', ev.title)
```

### 9.8 Hapus Event
```
[Owner/Admin klik Hapus]
    │
    ▼
confirm2('Yakin ingin menghapus event?')
    │
    ├── Ya → EV.splice(indexOf(ev), 1)
    │        pushLog('menghapus event', ev.title)
    │        toast('Event dihapus')
    │        S.ed = null → kembali ke list
    │
    └── Tidak → batal
```

---

## 10. FEEDBACK & SARAN

### 10.1 Lokasi
Di halaman Profil → tombol "Feedback & Saran"

### 10.2 Fitur

| Aksi | Member | Admin | Developer |
|------|--------|-------|-----------|
| Post feedback (judul opsional + isi) | ✅ | ✅ | ✅ |
| Upvote "Setuju" | ✅ | ✅ | ✅ |
| Balas feedback (badge Developer) | ❌ | ❌ | ✅ |

### 10.3 Flow

**Post Feedback:**
```
[Klik "Tulis Feedback"]
    │
    ▼
Form: Judul (opsional) + Isi Feedback (wajib)
    │
    ▼
Validasi: isi harus terisi
    │
    ▼
FEEDBACKS.unshift({ id, by: CUR, title, body, votes: 0, voters: [], reply: null })
toast('Feedback terkirim!')
```

**Upvote (toggle):**
```
[Klik "Setuju"]
    │
    ▼
Cek: apakah CUR sudah ada di fb.voters?
  ├── SUDAH → hapus dari voters, votes--  (un-upvote)
  └── BELUM → tambah ke voters, votes++
```

**Balas (Developer Only):**
```
[Developer klik "Balas sebagai Developer"]
    │
    ▼
prompt() → input teks balasan  [di mockup; IT ganti dengan form inline]
    │
    ▼
fb.reply = { by: CUR, t: text, ts: nowStr() }
```

### 10.4 Tampilan
- Mirip review Google Play Store
- Urut terbaru
- Tiap feedback: nama panggilan (clickable), isi, jumlah upvote, tombol "Setuju", balasan developer (jika ada)
- Balasan developer ditandai badge "Developer" + warna berbeda (hijau teal `#0D9488`)
- Balasan developer punya timestamp kapan dibalas

---

## 11. ADMIN TOOLS

### 11.1 Sub-halaman

| Menu | Isi |
|------|-----|
| **Kelola Anggota** | List semua anggota + tombol Edit/Hapus per orang. Tombol "Tambah Anggota Baru" di atas |
| **Kelola Struktur Keluarga** | List family units (pasangan + anak). Edit relasi nikah/cerai, pindahkan anak |
| **Kelola Admin** | List anggota gen 2+ dengan toggle role. Admin: toggle member↔admin. Developer: dropdown member/admin/developer |
| **Kelola Event** | List semua event + tombol Edit/Hapus per event |
| **Activity Log** | List kronologis perubahan. Format: "[Nama] [aksi] pada [target] — [waktu]". Nama clickable ke profil |
| **Statistik** (Developer only) | Total anggota, profil lengkap (>80%), jumlah admin, event aktif. + Login Log (20 terakhir) |

### 11.2 Kelola Anggota
- List semua anggota sorted by gen → nama
- Tiap anggota: avatar + nama + gen + tombol Edit + tombol Hapus
- Edit → `S.edt = member_id` → form edit profil (sama seperti Section 8)
- Hapus → flow hapus anggota (lihat 11.3)

### 11.3 Hapus Anggota — Proteksi
```
[Admin klik Hapus]
    │
    ▼
Cek: apakah anggota punya keturunan?
(ada di F[].ch dimana f.l === id atau f.s === id && ch.length > 0)
    │
    ├── PUNYA ANAK → BLOKIR
    │   Tampilkan: "Tidak bisa menghapus. [Nama] masih memiliki keturunan di tree."
    │
    └── TIDAK PUNYA ANAK
        │
        ▼
    confirm2('Yakin hapus [Nama]?')
        │
        ▼
    Hapus dari D{}
    Hapus dari semua F[].ch yang contains id
    Jika dia spouse → set f.s = null
    Jika dia lineage tanpa anak → hapus family unit
    recalcTree()
    pushLog('menghapus anggota', nk)
```

### 11.4 Anti Double-Click Modal
- Flag `isModalOpen` mencegah multiple confirm/alert dialog terbuka bersamaan
- Setiap `confirm2()` set `isModalOpen = true`, callback set `isModalOpen = false`

### 11.5 Kelola Struktur Keluarga
- List semua family units: "L & S (status)" + daftar anak
- Edit → toggle status married/cerai → `recalcTree()`

### 11.6 Kelola Admin — UI per Role
**Admin melihat:**
```
Toggle switch per anggota: Member ↔ Admin
  - Hijau (on)  = admin
  - Abu-abu (off) = member
  - Diri sendiri = disabled (tidak bisa demote diri)
  - Developer = readonly (admin tidak bisa ubah developer)
```

**Developer melihat:**
```
Dropdown per anggota: Member / Admin / Developer
  - Bisa angkat admin jadi developer
  - Diri sendiri = disabled
```

### 11.7 Statistik (Developer Only)
- **Total Anggota:** `Object.keys(D).length`
- **Profil Lengkap (>80%):** anggota dengan `comp() >= 80`
- **Jumlah Admin:** role === 'admin' || role === 'developer'
- **Event Aktif:** `evStatus(ev) !== 'done'`
- **Login Log:** 20 terakhir dari `LOGIN_LOG[]`

**BELUM ADA:** Angka-angka ini belum clickable ke detail list. IT buat: klik angka → drill-down ke list anggota/event yang memenuhi kriteria.

---

## 12. NOTIFIKASI

### 12.1 In-App
- Badge merah di ikon bell (header tree + tab event)
- Klik bell → halaman notifikasi
- Tiap notifikasi: teks + timestamp

### 12.2 Generate Notifikasi
```
Otomatis saat:
  - pushLog() dipanggil → generate notif sesuai aksi
  - User buka app → cek birthday (bd vs hari ini)
  - Event RSVP → notif ke penyelenggara
  - Komentar event → notif ke penyelenggara + peserta RSVP
```

### 12.3 Filter Notifikasi
```
NOTIFS[].for:
  ['all']      → semua orang lihat
  ['admin']    → hanya admin+ lihat
  ['ivan']     → hanya user 'ivan' lihat (contoh: notif RSVP ke penyelenggara)
```

### 12.4 Jenis Notifikasi

| Event | Untuk Siapa |
|-------|------------|
| Event baru dibuat | Semua anggota |
| Anggota baru bergabung (profil >50% lengkap) | Semua anggota |
| Komentar baru di event yang kamu RSVP | Peserta event |
| Konfirmasi hadir di event-mu | Penyelenggara event |
| Komentar baru di event-mu | Penyelenggara event |
| Anggota baru self-register | Admin+ |
| Anggota edit profil | Admin+ |
| Ulang tahun hari ini | Semua anggota |

### 12.5 Birthday Notification
- Auto-generate dari field `bd` (tanggal lahir) vs tanggal hari ini
- Format: "Hari ini ulang tahun [Nama]! Selamat ulang tahun!"

### 12.6 LOGIC GAP — Perlu di production
- **Read/unread status:** saat ini semua notif dianggap unread — IT tambahkan field `read: boolean`
- **Auto-cleanup:** notif >30 hari belum dihapus otomatis
- **Reminder event H-7 / H-3 / hari-H** → perlu server-side scheduler (cron job)
- **Birthday notif** saat ini hanya muncul di sisi client saat app dibuka → IT perlu server-side scheduler
- **Rangkuman WA 2 mingguan** (Fontte) → production feature, bukan mockup
- **Web push notification** → agar user dapat notif meskipun app tidak dibuka

---

## 13. PROFIL (TAB PROFIL)

### 13.1 Konten
1. Foto + nama + badge role + generasi
2. Completeness bar
3. Info kontak (tanggal lahir, alamat, WA, IG)
4. Tombol: Edit Profil Saya, Buat Event, Feedback & Saran, Font Besar/Normal, Export Silsilah ke PNG
5. Section "Tentang Website" (developer names: Yogi + Ivan, clickable ke profil)
6. Tombol Keluar

### 13.2 Export ke PNG
```
[User klik "Export Silsilah ke PNG"]
    │
    ▼
1. Buat canvas dengan resolusi 3× tree size:
   canvas.width  = TW * 3
   canvas.height = TH * 3
2. Serialize tree SVG ke string
3. Buat Image dari SVG blob
4. drawImage ke canvas (background: var(--cream))
5. canvas.toBlob('image/png')
6. Download: <a download="silsilah-djoepri-darmo.png" href=blob>
7. toast('Silsilah berhasil diunduh!')
```

**Catatan:** Resolusi 3× agar PNG tajam saat di-zoom/print. Foto profil base64 harus sudah embedded di SVG (bukan external URL).

---

## 14. TAMBAH ANGGOTA (Admin+)

### 14.1 Tambah Anak (Keturunan Langsung)
```
[Admin klik "Tambah Anggota Baru" → pilih "Anak"]
    │
    ▼
Form: Nama*, Panggilan*, Tanggal Lahir, Gender*, Alamat, WA, IG, Orang Tua*
    │
    ▼
Validasi → semua field wajib terisi
    │
    ▼
Buat member baru:
  - ID = uid() → 'u_' + timestamp
  - gen = gen orang tua + 1
  - isL = true
  - adopted = checkbox "Anak Angkat"
    │
    ▼
Hubungkan ke family:
  Cari F[] dimana f.l === parentId
  ├── ADA → f.ch.push(newID)
  └── TIDAK ADA → F.push({ id: uid(), l: parentId, s: null, ch: [newID] })
    │
    ▼
recalcTree()
pushLog('menambahkan anggota baru', newNick)
toast('Anggota berhasil ditambahkan!')
```

### 14.2 Tambah Pasangan (Mantu)
```
[Admin klik "Tambah Pasangan" di edit profil / popup]
    │
    ▼
Form: Nama*, Panggilan*, Gender*, Alamat, WA, IG
  + Pilih pasangan (dropdown anggota keturunan yang belum punya pasangan)
  + Status pernikahan (Menikah / Cerai)
    │
    ▼
Buat member baru:
  - isL = false (mantu)
  - gen = gen pasangannya
    │
    ▼
Buat family unit baru:
  F.push({ id: uid(), l: spouseId, s: newID, ch: [], st: status })
    │
    ▼
recalcTree()
```

### 14.3 Aturan
- Anak angkat: checkbox → `D[id].adopted = true` → garis ke anak = dashed
- `l` (lineage) SELALU keturunan langsung → TIDAK PERNAH mantu
- Jika seseorang punya >1 pasangan → ada >1 family unit dengan `l` yang sama tapi `s` berbeda

---

## 15. DATA STRUCTURE

### 15.1 Member (D{})
```javascript
{
  id: 'ivan',           // string, unique
  n: 'Muhammad Arifin Dzikran',  // nama lengkap
  nk: 'Ivan',           // nama panggilan
  g: 'M',               // gender: 'M' atau 'F'
  bd: '2003-01-27',     // tanggal lahir (ISO date string)
  by: 2003,             // tahun lahir (number)
  dy: '',               // tahun wafat (number or empty)
  addr: 'Ozone Residence D/8 Bintaro',  // alamat
  au: 'Mar 2026',       // alamat terakhir diupdate
  ph: '6281310479196',  // nomor WA (tanpa +)
  ig: 'mdzikran',       // instagram (tanpa @)
  gen: 3,               // generasi (0-4)
  isL: true,            // true = keturunan langsung, false = mantu
  adopted: false,       // anak angkat
  gm: 'https://...',    // link Google Maps
  burial: '',           // alamat pemakaman (jika wafat)
  photo: 'data:image/jpeg;base64,...',  // foto profil
  role: 'developer'     // 'member' | 'admin' | 'developer'
}
```

### 15.2 Family Unit (F[])
```javascript
{
  id: 'f2f',            // unique ID
  l: 'dina',            // lineage parent (keturunan langsung Djoepri)
  s: 'iskandar',        // spouse / mantu (pasangan dari luar)
  ch: ['dm12','dm13','ivan'],  // children IDs (urut lahir)
  st: 'married'         // 'married' | 'cerai'
}
```

**Prinsip penting:**
- `l` (lineage) SELALU keturunan langsung Djoepri Darmo
- `s` (spouse) SELALU mantu (pasangan dari luar keluarga)
- Ini menentukan garis turunan: garis vertikal ke anak ditarik dari titik tengah pasangan, tapi arah garis ke atas mengarah ke `l`, bukan ke `s`

### 15.3 Event (EV[])
```javascript
{
  id: 'e1',
  title: 'Kumpul Keluarga Besar 2026',
  dt:    new Date('2026-04-12T09:00'),   // waktu mulai
  dtEnd: new Date('2026-04-12T13:00'),   // waktu selesai
  date: '12 Apr 2026, 09:00 WIB',       // display string
  place: 'Pendopo Joglo, Yogyakarta',
  gm: 'https://maps.google.com/...',
  org: 'adhit',                          // organizer member ID
  desc: 'Kumpul tahunan...',
  color: '#8D6E63',
  poster: null,                          // data URL jika ada
  rsvp: { gerry: 1, anggun: 1 },       // key = member ID, value = 1
  comments: [
    { by: 'gerry', t: 'Siap hadir!', ts: '26 Mar 2026' }
  ]
}
```

### 15.4 Feedback (FEEDBACKS[])
```javascript
{
  id: 'fb1',
  by: 'anggun',             // member ID pengirim
  title: 'Tambah fitur chat',
  body: 'Biar gak harus ke WA...',
  votes: 4,
  voters: ['lanang','adhit','gerry','mutia'],
  reply: {                   // null jika belum dibalas
    by: 'ivan',
    t: 'Noted! Akan dipertimbangkan.',
    ts: '29 Mar 2026'
  }
}
```

### 15.5 Activity Log (ALOG[])
```javascript
{
  who: 'ivan',               // member ID pelaku
  action: 'mengubah alamat', // deskripsi aksi
  target: 'ivan',            // target (member ID atau nama event)
  ts: '30 Mar 2026, 14:22'  // timestamp
}
```

Contoh tampilan: *"Ivan mengubah alamat pada Mutia — 2 jam lalu"*

### 15.6 Notifications (NOTIFS[])
```javascript
{
  t: 'Ayu konfirmasi hadir di Kumpul Keluarga Besar 2026',
  ts: '2 jam lalu',
  for: ['all']              // ['all'] | ['admin'] | [member_id]
}
```

### 15.7 Login Log (LOGIN_LOG[])
```javascript
{
  ph: '6281310479196',
  role: 'developer',
  ts: '4 Apr 2026, 10:30'
}
```

---

## 16. LOGIC GAP — BELUM ADA / PERLU DIPUTUSKAN

### 16.1 Belum Ada di Mockup (IT Perlu Buat)

| No | Item | Keterangan |
|----|------|-----------|
| 1 | **Edit Event Form** | Hanya ada Create + Delete. IT buat form edit yang pre-filled |
| 2 | **Foto crop resize handle** | Crop dialog hanya drag kotak, belum bisa resize. Tambahkan handle di corner |
| 3 | **Poster event preview + crop** | File upload ada tapi belum ada preview/crop |
| 4 | **Relasi ipar/menantu di detail** | `getRel()` belum mengenali relasi ipar (sibling's spouse), besan, dll |
| 5 | **Developer stats drill-down** | Statistik hanya angka, belum clickable ke detail list |
| 6 | **Reminder H-7 / H-3 / Hari-H** | Perlu server-side scheduler / cron job |
| 7 | **Rangkuman WA 2 mingguan** | Integrasi Fontte/Wablas, kirim ringkasan bi-weekly via WA |
| 8 | **Session expiry / auto-logout** | Tidak ada timeout di mockup. IT putuskan: berapa lama session valid? |
| 9 | **Forgot password / reset** | Belum ada flow reset password |
| 10 | **Duplicate phone validation** | Belum cek duplikat nomor saat registrasi |
| 11 | **Validasi pendaftar baru** | Siapapun bisa daftar. Perlu approval admin? Atau cukup validasi orang tua? |
| 12 | **Registrasi sebagai mantu** | Saat ini registrasi hanya sebagai keturunan. Perlu flow untuk mantu |
| 13 | **Orang tua belum ada saat registrasi** | Perlu opsi "Orang tua saya belum ada" + input manual |
| 14 | **Archive vs Delete anggota** | Mockup langsung delete. Production mungkin perlu soft-delete/archive |
| 15 | **Undo/revert dari activity log** | Log read-only. Perlu fitur revert? |
| 16 | **Notifikasi push (web push)** | Saat ini hanya in-app |
| 17 | **Read/unread status notifikasi** | Saat ini semua dianggap unread |
| 18 | **Auto-cleanup notif lama** | Belum ada auto-hapus notif >30 hari |
| 19 | **Multiple foto per profil** | Saat ini 1 foto. Perlu galeri? |

### 16.2 Keputusan Teknis untuk IT

| No | Pertanyaan | Rekomendasi |
|----|-----------|-------------|
| 1 | Database? | PostgreSQL atau MongoDB. Pilih yang Yogi paling nyaman |
| 2 | Backend framework? | Node.js (Express/Fastify) atau Python (FastAPI) |
| 3 | Hosting? | VPS (DigitalOcean/Linode) atau serverless (Vercel/Railway) |
| 4 | Domain? | Belum dipilih. Saran: keluarga-djoepri.id atau djoepri.family |
| 5 | File storage? | Cloudflare R2 atau S3 untuk foto profil dan poster event |
| 6 | WA OTP provider? | Fontte (Rp 50-150/pesan) atau Wablas |
| 7 | SSL? | Wajib. Let's Encrypt (gratis) |
| 8 | Backup strategy? | Daily database backup, weekly full backup |

---

## 17. DATA KELUARGA YANG SUDAH ADA

### 17.1 Sumber Data
1. Input manual dari Ivan (Gen 1 + sebagian Gen 2)
2. Google Form response dari keluarga (7 responden: Ayu, Adhit, Anggun, Lanang, Ivan, Gerry, Mutia)

### 17.2 Jumlah Data Saat Ini
- **Gen 0:** 2 orang (Mbah Djoepri + Mbah Ariyah)
- **Gen 1:** 11 orang (7 anak kandung + 4 mantu yang diketahui)
- **Gen 2:** ~18 orang (sebagian real, sebagian dummy)
- **Gen 3:** ~20 orang (7 dari form response, sisanya dummy)
- **Gen 4:** ~14 orang (anak-anak dari Gen 3)
- **Total: ~65 real + 15 dummy = ~80 nodes**

### 17.3 Dummy Data
- Anggota bernama "Dummy 1" s/d "Dummy 15" adalah placeholder
- Perlu diganti dengan data asli saat IT deploy
- Dummy digunakan untuk cabang keluarga Setyaningsih (belum ada data), Tjiptadi (belum ada data), Suyudno (belum ada data)

---

## 18. DESIGN TOKENS

### 18.1 Warna

| Token | Hex | Penggunaan |
|-------|-----|-----------|
| `--brown` | `#5D4037` | Primary, header, button |
| `--brownL` | `#8D6E63` | Secondary text, label |
| `--brownP` | `#D7CCC8` | Border, divider |
| `--cream` | `#FDF5E6` | Background sections |
| `--warm` | `#FFFAF3` | Page background |
| `--male` | `#7BAFD4` | Node laki-laki |
| `--female` | `#D4A0B9` | Node perempuan |
| `--dead` | `#90A4AE` | Node almarhum |
| `--coral` | `#E8836B` | Danger, cerai, hapus |
| `--sage` | `#6B8E5A` | Success, hadir, WA |
| `--amber` | `#F59E0B` | Warning, highlight user |
| `--dev` | `#0D9488` | Developer badge |

### 18.2 Font
- **Family:** Nunito (Google Fonts), fallback: Segoe UI, sans-serif
- **Base size:** 15px (mobile), 17px (desktop ≥768px)
- **Font larger mode:** toggle di Profil, menambah 2px ke base

### 18.3 Responsive
- Mobile-first, full-screen (tanpa frame HP)
- Desktop (≥768px): nav icons + font diperbesar
- Touch-friendly: minimum tap target 44×44px

---

## 19. PRIORITAS DEVELOPMENT

### Phase 1 — MVP (Target: 2 minggu)
1. Database setup + data migration dari mockup
2. Login (password-based, nanti upgrade ke OTP)
3. Tree visualization (SVG + zoom/pan)
4. Profil view + edit
5. Search

### Phase 2 — Fitur Sosial (Target: 2 minggu)
1. Event (create, RSVP, komentar)
2. Notifikasi in-app
3. Foto upload + crop
4. Admin tools

### Phase 3 — Polish (Target: 1 minggu)
1. Feedback section
2. Export PNG
3. Birthday notifications
4. WhatsApp OTP (ganti password)

### Phase 4 — Production (Target: 1 minggu)
1. Domain + SSL + hosting
2. WA OTP integration (Fontte)
3. Reminder scheduler (H-7, H-3, hari-H)
4. WA rangkuman 2 mingguan
5. Backup strategy

---

## 20. KEAMANAN & EDGE CASE UMUM

### 20.1 Null Safety
```javascript
function safeD(id) {
  return D[id] || { nk: '?', n: '?', g: 'M', gen: 0 };
}
```
Gunakan `safeD(id)` di semua tempat yang render nama/avatar dari ID, terutama di komentar, RSVP list, dan activity log. Ini mencegah crash jika member dihapus tapi masih direferensikan.

### 20.2 Anti Double-Click Modal
```javascript
let isModalOpen = false;

function confirm2(msg, onYes) {
  if (isModalOpen) return;
  isModalOpen = true;
  // show confirm dialog
  // onYes/onNo callback: set isModalOpen = false
}
```

### 20.3 Quote Escaping di Event Handler
Di template string HTML, nested quotes dalam `onclick`/`oninput` handler harus pakai `&quot;`:
```javascript
// BENAR:
onclick="doSomething(&quot;value&quot;)"

// SALAH (akan crash):
onclick="doSomething("value")"
```

---

## 21. REFERENSI FUNGSI

| Fungsi | Kegunaan |
|--------|----------|
| `mk()` | Factory function buat member baru |
| `uid()` | Generate unique ID |
| `nowStr()` | Tanggal hari ini format "DD Mon YYYY" |
| `pre(p)` | Return "Alm." / "Almh." / "" berdasarkan gender+wafat |
| `comp(p)` | Hitung % kelengkapan profil (0-100) |
| `avt(p, sz)` | Render avatar HTML (foto atau inisial) |
| `svgAvt(p, sz, x, y)` | Render avatar di dalam SVG |
| `infoR()` | Render info row (ikon + label + value) |
| `profileForm()` | Render form profil (untuk edit/tambah) |
| `getRole()` | Return SESSION_ROLE |
| `isAdmin()` | role === admin atau developer |
| `isDev()` | role === developer |
| `getRel(id)` | Hitung semua relasi keluarga |
| `relChips()` | Render clickable chips untuk relasi |
| `evStatus(ev)` | Return 'upcoming'/'ongoing'/'done' |
| `goPerson(id)` | Navigasi lintas tab ke node + popup |
| `recalcTree()` | Hitung ulang layout tree setelah data berubah |
| `checkDirty(cb)` | Cek form dirty → confirm atau langsung execute |
| `pushLog()` | Tambah entry ke activity log |
| `toast()` | Tampilkan toast notification |
| `confirm2()` | Custom confirm dialog (anti double-click) |
| `showCropDialog()` | Tampilkan crop foto dialog |
| `deleteMember()` | Hapus anggota (dengan proteksi keturunan) |
| `safeD(id)` | Safe accessor untuk D{} — fallback jika member tidak ditemukan |
| `jumpTo(id)` | Scroll tree ke node + highlight + buka popup |

---

## 22. REKOMENDASI DATABASE SCHEMA

Ini rekomendasi, Yogi boleh adjust sesuai stack:

```sql
-- Members
CREATE TABLE members (
  id VARCHAR(50) PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  nickname VARCHAR(100) NOT NULL,
  gender CHAR(1) NOT NULL,  -- 'M' or 'F'
  birth_date DATE,
  death_year INT,
  address TEXT,
  address_updated_at DATE,
  phone VARCHAR(20),
  instagram VARCHAR(100),
  generation INT NOT NULL,
  is_lineage BOOLEAN DEFAULT TRUE,
  is_adopted BOOLEAN DEFAULT FALSE,
  google_maps_url TEXT,
  burial_address TEXT,
  photo_url TEXT,
  role VARCHAR(20) DEFAULT 'member',
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Family Units
CREATE TABLE families (
  id VARCHAR(50) PRIMARY KEY,
  lineage_id VARCHAR(50) REFERENCES members(id),
  spouse_id VARCHAR(50) REFERENCES members(id),
  status VARCHAR(20) DEFAULT 'married',  -- 'married' or 'cerai'
  created_at TIMESTAMP DEFAULT NOW()
);

-- Family Children (junction table)
CREATE TABLE family_children (
  family_id VARCHAR(50) REFERENCES families(id),
  child_id VARCHAR(50) REFERENCES members(id),
  birth_order INT,
  PRIMARY KEY (family_id, child_id)
);

-- Events
CREATE TABLE events (
  id VARCHAR(50) PRIMARY KEY,
  title VARCHAR(255) NOT NULL,
  start_time TIMESTAMP NOT NULL,
  end_time TIMESTAMP,
  place VARCHAR(255),
  maps_url TEXT,
  organizer_id VARCHAR(50) REFERENCES members(id),
  description TEXT,
  poster_url TEXT,
  color VARCHAR(10),
  created_at TIMESTAMP DEFAULT NOW()
);

-- Event RSVP
CREATE TABLE event_rsvp (
  event_id VARCHAR(50) REFERENCES events(id),
  member_id VARCHAR(50) REFERENCES members(id),
  created_at TIMESTAMP DEFAULT NOW(),
  PRIMARY KEY (event_id, member_id)
);

-- Event Comments
CREATE TABLE event_comments (
  id SERIAL PRIMARY KEY,
  event_id VARCHAR(50) REFERENCES events(id),
  member_id VARCHAR(50) REFERENCES members(id),
  content TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Feedback
CREATE TABLE feedbacks (
  id VARCHAR(50) PRIMARY KEY,
  member_id VARCHAR(50) REFERENCES members(id),
  title VARCHAR(255),
  body TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Feedback Votes
CREATE TABLE feedback_votes (
  feedback_id VARCHAR(50) REFERENCES feedbacks(id),
  member_id VARCHAR(50) REFERENCES members(id),
  PRIMARY KEY (feedback_id, member_id)
);

-- Feedback Replies
CREATE TABLE feedback_replies (
  id SERIAL PRIMARY KEY,
  feedback_id VARCHAR(50) REFERENCES feedbacks(id),
  member_id VARCHAR(50) REFERENCES members(id),
  content TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Activity Log
CREATE TABLE activity_log (
  id SERIAL PRIMARY KEY,
  who_id VARCHAR(50) REFERENCES members(id),
  action VARCHAR(255),
  target VARCHAR(255),
  created_at TIMESTAMP DEFAULT NOW()
);

-- Login Log
CREATE TABLE login_log (
  id SERIAL PRIMARY KEY,
  phone VARCHAR(20),
  role VARCHAR(20),
  created_at TIMESTAMP DEFAULT NOW()
);

-- Notifications
CREATE TABLE notifications (
  id SERIAL PRIMARY KEY,
  content TEXT NOT NULL,
  target_type VARCHAR(20),  -- 'all', 'admin', 'member'
  target_id VARCHAR(50),    -- specific member ID if target_type='member'
  is_read BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT NOW()
);
```

---

## 23. CATATAN TEKNIS

### 23.1 Performance
- `recalcTree()` menghitung ulang SEMUA posisi. Di ~100 node ini masih OK, tapi di 500+ node mungkin perlu optimasi (lazy calculation, virtual scroll)
- Foto base64 di SVG bisa membuat PNG export lambat. Di production, pakai URL

### 23.2 Browser Support
- Target: Chrome (Android) + Safari (iOS) + Chrome/Edge/Firefox (desktop)
- `css touch-action: none` pada `.tw` untuk mencegah browser zoom saat pinch
- `pointer-events` untuk unified mouse/touch handling
- `overscroll-behavior: none` untuk mencegah pull-to-refresh

### 23.3 Responsive
- Mobile-first, full screen
- Desktop (≥768px): bottom nav icons + font diperbesar
- Tree zoom/pan bekerja identik di touch dan mouse

---

---

## 24. CATATAN PENGEMBANGAN

### 24.1 Status Saat Ini
- Mockup HTML selesai (v7.1)
- Domain sudah dibeli: djoepridarmo.id
- Nameserver sudah dikonfigurasi oleh Khoirul (tim IT)
- Backend belum dikerjakan — Khoirul handle banyak project sekaligus, belum ada pergerakan
- Ivan mengerjakan sendiri sambil menunggu / paralel dengan Khoirul
- Yogi Satrianto (kakak ipar): posisi supervisor, bukan developer aktif

### 24.2 Aturan Dummy Data
- Kalau butuh data contoh/placeholder, gunakan **nama fiktif Indonesia** (bukan nama asli anggota keluarga)
- Anggota bernama "Dummy 1" s/d "Dummy 15" di mockup adalah placeholder — ganti sebelum deploy

### 24.3 Format Output Mockup
- Mockup harus berupa **single file HTML** yang bisa dibuka langsung di browser
- Tidak boleh ada external dependencies selain CDN (Google Fonts, dll)
- Tujuan: mudah di-share ke Yogi atau anggota keluarga tanpa setup apapun

---

*Dokumen ini dibuat berdasarkan mockup v7 (keluarga-djoepri-darmo-v7_1.htm) yang telah melalui 37 poin revisi dan 7 iterasi versi. Versi 2.0 menggabungkan PRD v1.0 + Buku Panduan Logic menjadi satu dokumen referensi tunggal.*
