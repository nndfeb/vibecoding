# Panduan Lengkap: Vibe Coding yang Efektif & Efisien Token

> Dokumentasi pribadi untuk workflow AI-assisted development dengan Antigravity IDE, Docker, dan WSL.

---

## Bagian 1: Apakah Docker di WSL Itu Benar?

**Ya, 100% benar — bahkan ini adalah best practice.**

### Alasannya

Docker pada dasarnya adalah teknologi Linux (menggunakan namespaces dan cgroups dari kernel Linux). Ketika kamu menjalankan Docker di Windows tanpa WSL, Docker harus membuat virtual machine penuh — berat dan lambat. Dengan WSL 2, Docker berjalan langsung di atas kernel Linux asli, sehingga:

1. **Performa I/O jauh lebih cepat** — terutama jika project kamu disimpan di filesystem WSL (`~/projects`), bukan di `/mnt/c/...`. Perbedaannya bisa 5-10x lipat untuk operasi seperti `npm install` atau build image.
2. **Kompatibilitas penuh** — environment development kamu identik dengan server production (yang hampir pasti Linux).
3. **Hemat resource** — WSL 2 berbagi memori secara dinamis dengan Windows, tidak seperti VM tradisional yang mengunci RAM.

### Aturan emas penyimpanan file

```
✅ BENAR:  ~/projects/my-app          (filesystem Linux, cepat)
❌ SALAH:  /mnt/c/Users/Nendi/my-app  (filesystem Windows via mount, lambat)
```

Jika project kamu masih di drive C, pindahkan:

```bash
cp -r /mnt/c/Users/Nendi/my-app ~/projects/
```

### Setup Docker yang direkomendasikan

Ada dua pilihan:

**Opsi A — Docker Desktop dengan WSL 2 backend** (paling mudah)
- Install Docker Desktop di Windows
- Settings → General → centang "Use WSL 2 based engine"
- Settings → Resources → WSL Integration → aktifkan untuk distro Ubuntu kamu

**Opsi B — Docker Engine langsung di WSL** (lebih ringan, tanpa GUI)

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
# logout & login lagi agar group berlaku
```

Opsi B lebih hemat RAM (~1-2 GB) karena tidak ada aplikasi Docker Desktop, tapi kamu kehilangan GUI. Untuk vibe coding, Opsi B sebenarnya cukup karena AI agent berinteraksi lewat CLI.

---

## Bagian 2: Prinsip Vibe Coding yang Efisien Token

Token = uang dan waktu. Setiap kali AI membaca file besar atau mengulang konteks yang sama, kamu membakar token. Berikut prinsip-prinsipnya, diurutkan dari yang paling berdampak.

### Prinsip 1: Konteks kecil dan tajam mengalahkan konteks besar

AI bekerja paling baik ketika diberi *hanya* informasi yang relevan. Memberikan seluruh codebase ke AI untuk memperbaiki satu fungsi itu seperti menyuruh dokter membaca seluruh riwayat hidupmu untuk mengobati flu.

**Praktiknya:**
- Sebutkan file spesifik: *"Bug ada di `src/auth/login.ts` fungsi `validateToken`"* — bukan *"ada bug di aplikasi saya"*.
- Jika tahu baris kodenya, sebutkan: *"sekitar baris 45-60"*.
- Tutup tab/file yang tidak relevan di IDE — beberapa AI IDE mengirim file yang terbuka sebagai konteks.

**Alasannya:** AI agent yang harus mencari sendiri lokasi bug akan membaca 10-20 file (puluhan ribu token) sebelum menemukannya. Jika kamu beri tahu lokasinya, dia langsung kerja.

### Prinsip 2: Satu sesi = satu tugas

Jangan campur "fix bug login" dengan "tambahin dark mode" dalam satu percakapan. Setiap pesan baru dalam percakapan membawa SELURUH riwayat sebelumnya — jadi percakapan panjang yang melebar topiknya membakar token secara eksponensial.

**Praktiknya:**
- Selesai satu tugas → mulai chat/sesi baru untuk tugas berikutnya.
- Jika percakapan sudah panjang (>20 pesan) dan AI mulai "lupa" atau melambat, mulai sesi baru dengan ringkasan singkat.

**Alasannya:** Percakapan 50 pesan berarti pesan ke-51 mengirim ulang ~50 pesan sebelumnya sebagai konteks. Sesi baru = konteks bersih = murah dan akurat.

### Prinsip 3: Buat file aturan proyek (AGENTS.md / system prompt)

Daripada menjelaskan berulang-ulang "pakai TypeScript strict, jangan pakai any, ikuti pola repository", tulis sekali di file aturan. Antigravity (dan Cursor, Claude Code, dll) membaca file ini otomatis.

**Contoh `AGENTS.md` di root project:**

```markdown
# Aturan Proyek

## Stack
- Next.js 14 (App Router), TypeScript strict, Tailwind, Prisma + PostgreSQL
- Jalankan via Docker: `docker compose up -d`

## Konvensi
- Semua API route ada di `src/app/api/`
- Komponen UI di `src/components/`, satu komponen per file
- Jangan pernah pakai `any` — pakai tipe eksplisit atau `unknown`
- Error handling pakai pattern Result, bukan throw di business logic

## Perintah penting
- Test: `docker compose exec app npm test`
- Lint: `npm run lint`
- Migrasi DB: `npx prisma migrate dev`

## Larangan
- Jangan edit file di `src/generated/`
- Jangan install package baru tanpa konfirmasi
```

**Alasannya:** File ini dibaca sekali per sesi (ratusan token), tapi menghemat ribuan token dari penjelasan berulang dan — lebih penting — mencegah AI menghasilkan kode yang salah gaya lalu harus direvisi (revisi = token dobel).

### Prinsip 4: Rencana dulu, kode kemudian (Plan-then-Execute)

Untuk tugas non-trivial, minta AI membuat rencana DULU sebelum menulis kode. Review rencananya. Baru suruh eksekusi.

```
Kamu: "Saya mau tambah fitur export PDF. JANGAN tulis kode dulu.
       Buatkan rencana: file apa saja yang berubah, library apa,
       dan langkah-langkahnya."

AI:   [memberikan rencana 10 baris]

Kamu: "Poin 3 ganti, jangan pakai puppeteer, pakai react-pdf saja.
       Sisanya OK, eksekusi."
```

**Alasannya:** Mengoreksi rencana (10 baris teks) jauh lebih murah daripada mengoreksi implementasi (300 baris kode di 5 file). Kesalahan arah yang ketahuan setelah kode jadi berarti membuang semua token yang sudah dipakai.

### Prinsip 5: Beri AI cara memverifikasi sendiri

AI agent paling efektif ketika punya "feedback loop" — bisa menjalankan test/lint dan melihat hasilnya sendiri, lalu memperbaiki tanpa bolak-balik tanya kamu.

**Praktiknya:**
- Pastikan ada perintah test yang cepat: `npm test`, `pytest`, dll.
- Sebutkan di prompt: *"Setelah selesai, jalankan `npm test` dan pastikan semua hijau."*
- Docker membantu di sini: AI bisa `docker compose exec app npm test` tanpa merusak environment.

**Alasannya:** Tanpa verifikasi mandiri, siklusnya jadi: AI tulis kode → kamu jalankan → error → kamu paste error → AI fix → ulangi. Setiap putaran membakar token untuk mengirim ulang konteks. Dengan self-verify, AI menyelesaikan loop itu internal dalam satu sesi.

### Prinsip 6: Pilih model sesuai tugas

Antigravity mendukung beberapa model. Jangan pakai model terbesar untuk semua hal.

| Tugas | Model yang cocok |
|---|---|
| Autocomplete, rename, tugas kecil | Model cepat/kecil |
| Tulis fungsi/komponen baru | Model menengah |
| Arsitektur, debugging rumit, refactor besar | Model terkuat |

**Alasannya:** Model besar bisa 10-20x lebih mahal per token. Mengganti nama variabel tidak butuh model genius.

### Prinsip 7: Commit kecil dan sering = checkpoint murah

Sebelum minta AI melakukan perubahan besar, commit dulu state yang bekerja.

```bash
git add -A && git commit -m "checkpoint: sebelum refactor auth"
```

**Alasannya:** Jika AI merusak sesuatu, kamu tinggal `git checkout .` atau `git reset --hard` — tanpa harus membayar token AI untuk "memperbaiki kerusakan yang dia buat sendiri", yang sering kali jadi lubang tanpa dasar.

---

## Bagian 3: Workflow per Jenis Tugas

Ini bagian inti. Setiap jenis tugas punya tahapan optimal yang berbeda. Urutannya dirancang agar kesalahan ketahuan sedini mungkin (saat masih murah diperbaiki).

---

### 🐛 Workflow A: Fix Bug

```
Reproduksi → Lokalisasi → Tulis test gagal → Fix → Verifikasi → Commit
```

**Tahap 1 — Reproduksi dulu, jangan langsung minta fix.**
Pastikan kamu bisa memunculkan bug secara konsisten. Catat: input apa, output yang diharapkan, output yang terjadi, dan pesan error lengkap.

*Alasan:* Bug yang tidak bisa direproduksi tidak bisa diverifikasi sudah ter-fix. AI yang diberi deskripsi samar ("kadang error") akan menebak-nebak — dan menebak itu mahal.

**Tahap 2 — Lokalisasi sebelum bertanya.**
Gunakan error stack trace, `git log` (kapan terakhir bekerja?), atau `git bisect` untuk mempersempit lokasi. Lalu beri AI prompt yang tajam:

```
Bug: login gagal dengan error "JWT malformed" setelah commit a3f9c2.
File: src/auth/token.ts, fungsi verifyToken (baris ~30).
Error lengkap: [paste stack trace]
Cara reproduksi: POST /api/login dengan body {...}
Expected: token valid diterima. Actual: throw JsonWebTokenError.
```

*Alasan:* Prompt seperti ini menyelesaikan bug dalam 1-2 putaran. Prompt "loginnya error, tolong fix" bisa makan 10 putaran eksplorasi.

**Tahap 3 — Minta AI tulis test yang GAGAL dulu.**

```
"Sebelum fix, tulis satu test yang mereproduksi bug ini.
Jalankan dan pastikan test-nya MERAH."
```

*Alasan:* Ini bukti bahwa (a) AI paham bugnya dengan benar, dan (b) nanti ada cara objektif memastikan fix-nya bekerja. Tanpa ini, "sudah ter-fix" hanyalah klaim.

**Tahap 4 — Fix dengan perubahan minimal.**

```
"Sekarang fix bug-nya. Ubah seminimal mungkin —
jangan refactor, jangan rapikan kode lain, fokus ke bug ini saja."
```

*Alasan:* AI suka "sekalian merapikan" kode di sekitarnya. Ini berbahaya saat fix bug karena perubahan tambahan bisa memunculkan bug baru, dan diff yang besar sulit di-review.

**Tahap 5 — Verifikasi: test baru hijau + semua test lama tetap hijau.**

```bash
docker compose exec app npm test
```

**Tahap 6 — Commit dengan pesan jelas.**

```bash
git commit -m "fix(auth): handle expired JWT in verifyToken

Token kadaluarsa melempar error mentah alih-alih return 401.
Menambahkan test regression di token.test.ts"
```

---

### ✨ Workflow B: Menambah Fitur

```
Spesifikasi → Rencana (review!) → Skeleton → Implementasi bertahap → Test → Integrasi → Commit
```

**Tahap 1 — Tulis spesifikasi singkat (5-10 menit, manual).**
Sebelum menyentuh AI, jawab sendiri: Apa yang fitur ini lakukan? Apa inputnya, outputnya? Apa yang TIDAK termasuk scope? Edge case apa yang penting?

*Alasan:* "Garbage in, garbage out" berlaku ekstrem pada AI. Spesifikasi 10 baris yang jelas menghasilkan fitur yang benar di percobaan pertama. Permintaan satu kalimat samar menghasilkan tiga kali pengerjaan ulang.

**Tahap 2 — Minta rencana, REVIEW, baru setujui.**

```
"Saya mau tambah fitur: [paste spesifikasi].
JANGAN tulis kode. Buatkan rencana implementasi:
- File yang dibuat/diubah
- Perubahan skema database (jika ada)
- Library baru (jika ada)
- Urutan langkah
- Risiko yang kamu lihat"
```

Baca rencananya dengan serius. Ini momen termurah untuk koreksi arah.

*Alasan:* Lihat Prinsip 4 di atas. Selain hemat token, ini juga momen kamu *belajar* — kamu melihat bagaimana fitur seharusnya dipecah.

**Tahap 3 — Implementasi bertahap, bukan sekaligus.**
Untuk fitur besar, pecah eksekusinya:

```
"Eksekusi langkah 1-2 dulu (skema DB + migrasi). Berhenti setelah itu."
[review hasilnya]
"OK lanjut langkah 3-4 (API endpoint)."
[review]
"Lanjut terakhir (UI)."
```

*Alasan:* Jika AI mengerjakan 8 langkah sekaligus dan langkah 2-nya salah, langkah 3-8 yang dibangun di atasnya ikut salah. Review bertahap memotong rantai kesalahan.

**Tahap 4 — Test untuk perilaku, bukan implementasi.**

```
"Tulis test untuk fitur ini. Fokus ke perilaku yang dilihat user:
- Happy path
- Edge case: [sebutkan dari spesifikasimu]
- Error case: input tidak valid"
```

**Tahap 5 — Test integrasi manual sekali.**
Jalankan aplikasinya, klik-klik fiturnya sendiri. AI bisa lolos semua unit test tapi UX-nya aneh.

**Tahap 6 — Commit per unit logis** (bukan satu commit raksasa).

---

### 🔧 Workflow C: Refactor

```
Pastikan test ada → Commit checkpoint → Refactor PER LANGKAH KECIL → Test setiap langkah → Commit setiap langkah
```

Refactor adalah tugas paling berbahaya untuk AI — karena tujuannya mengubah struktur TANPA mengubah perilaku, dan AI tidak selalu bisa membedakan keduanya.

**Tahap 0 — Aturan mutlak: JANGAN refactor tanpa test.**
Jika area yang mau direfactor belum punya test, tulis test dulu (workflow terpisah):

```
"Sebelum refactor, tulis characterization test untuk modul payment.ts —
test yang mengunci perilaku SAAT INI, termasuk perilaku anehnya.
Jangan ubah kode produksi sama sekali."
```

*Alasan:* Test adalah satu-satunya jaring pengaman yang membuktikan refactor tidak mengubah perilaku. Tanpa test, kamu tidak refactoring — kamu berjudi.

**Tahap 1 — Commit checkpoint.**

```bash
git commit -am "checkpoint: pre-refactor payment module"
```

**Tahap 2 — Definisikan target yang spesifik.**
❌ *"Rapikan kode ini"* — terlalu samar, AI akan mengubah segalanya.
✅ *"Ekstrak logika kalkulasi pajak dari `processPayment` ke fungsi murni `calculateTax` di file terpisah. Jangan ubah perilaku apapun."*

**Tahap 3 — Satu transformasi per putaran.**
Refactor besar = rangkaian refactor kecil. Contoh urutan untuk memecah file 800 baris:

1. Ekstrak fungsi-fungsi utilitas ke `utils.ts` → test → commit
2. Ekstrak tipe/interface ke `types.ts` → test → commit
3. Pecah class besar jadi dua → test → commit
4. Rename untuk kejelasan → test → commit

*Alasan:* Jika langkah 3 merusak sesuatu, kamu tahu PERSIS perubahan mana penyebabnya, dan `git reset` hanya membuang langkah 3 — bukan seluruh pekerjaan. Diff kecil juga jauh lebih mudah kamu review dan pelajari.

**Tahap 4 — Verifikasi ketat setiap langkah:**

```bash
npm test && npm run lint && npm run build
```

Semua harus hijau sebelum lanjut ke transformasi berikutnya.

---

### 🧪 Workflow D: Menulis Test

```
Identifikasi prioritas → Test perilaku kritis dulu → Review assertion-nya → Coba mutasi → Masukkan ke CI
```

**Tahap 1 — Prioritaskan, jangan kejar coverage 100%.**
Urutan prioritas:
1. **Business logic kritis** — kalkulasi uang, autentikasi, otorisasi
2. **Kode yang sering berubah** — area yang aktif dikembangkan
3. **Bug yang pernah terjadi** — setiap bug fix wajib punya regression test
4. Sisanya menyusul

*Alasan:* Coverage 100% pada kode trivial (getter/setter) membuang waktu dan token. Coverage 80% pada kode kritis menyelamatkan production.

**Tahap 2 — Prompt yang baik untuk test:**

```
"Tulis test untuk src/billing/invoice.ts fungsi calculateTotal.
Konteks bisnis: diskon maksimal 50%, pajak 11%, pembulatan ke atas.
Cover: happy path, diskon 0%, diskon di batas 50%, diskon >50% (harus error),
qty 0, harga negatif (harus error).
Framework: vitest. Pakai pola AAA (Arrange-Act-Assert)."
```

*Alasan:* AI tidak tahu aturan bisnismu (diskon maks 50%? pajak berapa?). Tanpa konteks bisnis, AI menulis test yang hanya memvalidasi "kode melakukan apa yang kode lakukan" — test sirkular yang tidak menangkap bug logika.

**Tahap 3 — REVIEW assertion-nya. Ini wajib.**
Bahaya terbesar test buatan AI: AI melihat implementasi yang salah, lalu menulis test yang meng-assert perilaku salah tersebut. Test hijau, bug tetap ada.

Cara review: baca setiap `expect(...)` dan tanya dirimu — *"apakah ini memang perilaku yang BENAR secara bisnis, atau cuma perilaku yang ADA sekarang?"*

**Tahap 4 — Uji kualitas test dengan mutasi kecil.**
Sengaja rusak kodenya sedikit (ubah `<=` jadi `<`, ubah `0.11` jadi `0.10`), jalankan test. Test harus MERAH. Kalau tetap hijau, test-nya tidak menguji apa-apa.

```
"Saya mau verifikasi kualitas test. Ubah sementara batas diskon
di invoice.ts dari 50 ke 60, jalankan test, laporkan hasilnya,
lalu kembalikan kodenya."
```

**Tahap 5 — Otomatiskan.** Pastikan test jalan otomatis (git hook atau CI) supaya AI di sesi-sesi berikutnya juga "dijaga" oleh test ini.

---

## Bagian 4: Anti-Pattern yang Harus Dihindari

| Anti-pattern | Kenapa buruk | Gantinya |
|---|---|---|
| "Tolong fix semua bug di project saya" | AI membaca semuanya, menebak, hasil dangkal | Satu bug spesifik per sesi |
| Menerima kode AI tanpa membaca | Kamu tidak belajar + bug halus lolos | Baca setiap diff, tanya jika tidak paham |
| Percakapan satu untuk segalanya | Token meledak, AI "lupa" konteks awal | Sesi baru per tugas |
| Refactor + fitur baru sekaligus | Diff tercampur, mustahil di-debug | Pisahkan: refactor dulu, commit, baru fitur |
| Membiarkan AI loop memperbaiki errornya sendiri >3x | Sering makin dalam ke lubang yang salah | Stop, `git reset`, mulai sesi baru dengan pendekatan berbeda |
| Tidak pernah commit selama AI bekerja | Sekali rusak, semua hilang | Commit setiap unit kerja selesai |

---

## Bagian 5: Setup Docker yang AI-Friendly

Struktur yang memudahkan AI agent bekerja mandiri:

```yaml
# docker-compose.yml
services:
  app:
    build: .
    volumes:
      - .:/app
      - /app/node_modules
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgresql://dev:dev@db:5432/myapp
    depends_on:
      - db

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: dev
      POSTGRES_PASSWORD: dev
      POSTGRES_DB: myapp
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

Tambahkan shortcut di `package.json` atau `Makefile` agar AI (dan kamu) punya perintah standar:

```json
{
  "scripts": {
    "dev": "docker compose up -d",
    "test": "docker compose exec app vitest run",
    "lint": "docker compose exec app eslint .",
    "logs": "docker compose logs -f app"
  }
}
```

*Alasan:* Perintah yang konsisten dan terdokumentasi (di AGENTS.md) membuat AI bisa menjalankan verifikasi sendiri (Prinsip 5) tanpa bertanya "bagaimana cara menjalankan test-nya?" setiap sesi.

---

## Bagian 6: Ringkasan Cepat (Cheat Sheet)

**Sebelum mulai sesi:**
- [ ] Project di filesystem WSL (`~/`), bukan `/mnt/c/`
- [ ] `AGENTS.md` ada dan up-to-date
- [ ] `git status` bersih (commit dulu kalau ada perubahan)
- [ ] Tahu persis SATU tugas yang mau diselesaikan

**Saat memberi prompt:**
- [ ] Sebutkan file/fungsi/baris spesifik
- [ ] Sertakan error lengkap + cara reproduksi (untuk bug)
- [ ] Minta rencana dulu untuk tugas >30 menit
- [ ] Tetapkan batasan: "jangan ubah X", "jangan install package baru"

**Saat AI bekerja:**
- [ ] Review setiap rencana sebelum eksekusi
- [ ] Review setiap diff sebelum menerima
- [ ] AI stuck 3x di error yang sama? Reset, ganti pendekatan

**Setelah selesai:**
- [ ] Test hijau (baru + lama)
- [ ] Lint & build lolos
- [ ] Commit dengan pesan deskriptif
- [ ] Sesi baru untuk tugas berikutnya

---

*Dibuat: Juni 2026 — untuk dipelajari dan disesuaikan dengan workflow pribadi.*
