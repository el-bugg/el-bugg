# Rencana Implementasi dan Evaluasi Canary Deployment pada Pembaruan Aplikasi Web E-MAS-KAPOR

**Penyusun:** Ahmad Zaki Aldrin — NIM 2301010023 — Program Studi Ilmu Komputer, Universitas Bumigora
**Tanggal:** 3 Desember 2026
**Status:** Dokumen rencana. Belum ada konfigurasi atau kode yang dijalankan; seluruh berkas teknis baru dibuat pada tahap implementasi setelah rencana ini disetujui.

---

## 0. Ringkasan Dokumen

Dokumen ini merinci rencana implementasi eksperimen *canary deployment* untuk pembaruan aplikasi E-MAS-KAPOR: dua salinan aplikasi berjalan berdampingan (V1 versi stabil, V2 versi pembaruan), Nginx membagi trafik dengan bobot 90/10, V2 diberi gangguan terkontrol, lalu trafik dikembalikan sepenuhnya ke V1 (rollback). Eksperimen mengukur pembagian trafik aktual, HTTP error rate, response time, dan *recovery time*.

Setiap penjelasan disertai **Catatan** kecil berisi alasan pemilihan, rujukan, atau batasan — agar setiap pernyataan dalam dokumen ini dapat dipertanggungjawabkan saat diskusi bimbingan maupun saat menjelaskan ke pihak lain.

> **Catatan —** Dokumen ini sengaja dipisahkan dari skrip/konfigurasi agar tahap perencanaan dan tahap pembuatan tidak tercampur. Semua angka parameter (90/10, 30 req/s, 10 menit) adalah nilai awal yang dapat disesuaikan setelah uji coba awal di mesin peneliti.

---

## 1. Latar Belakang dan Tujuan

### 1.1 Masalah pembaruan secara langsung

Pembaruan aplikasi yang langsung mengganti seluruh layanan sekaligus (*big-bang release*) membuat semua pengguna terkena cacat rilis pada saat yang sama. Ketika terjadi kegagalan, pemulihan bergantung pada rollback manual yang memakan waktu, dan selama itu layanan tetap terganggu.

> **Catatan —** Pola risiko ini adalah alasan utama dirumuskannya strategi rilis bertahap. Referensi konsep: Martin Fowler, *CanaryRelease* (https://martinfowler.com/bliki/CanaryRelease.html) dan Google SRE Workbook bab *Canarying Releases* (https://sre.google/workbook/canarying-releases/).

### 1.2 Canary deployment sebagai mitigasi

Canary deployment menjalankan versi baru di samping versi lama, mengalirkan sebagian kecil trafik ke versi baru, mengamati metrik kesehatan, lalu memutuskan: menaikkan porsi trafik (promosi) atau mengembalikan seluruh trafik ke versi lama (rollback). Prinsipnya: *expose small, observe, decide*.

> **Catatan —** Istilah "canary" diambil dari praktik burung kenari di tambang batu bara sebagai indikator awal bahaya. Dalam konteks ini, V2 adalah "kenari": jika V2 sakit (error/timeout), pengguna mayoritas di V1 tetap aman.

### 1.3 Tujuan evaluasi

Eksperimen ini mengevaluasi empat besaran utama pada saat pembaruan aplikasi:

1. **Pembagian trafik** — apakah rasio 90/10 benar-benar tercapai di lapisan Nginx.
2. **HTTP error rate** — proporsi respons gagal (status ≥ 500 dan koneksi gagal) sebelum, selama, dan setelah gangguan.
3. **Response time** — p95 dan p99 waktu respons pada setiap tahap.
4. **Recovery time** — lama waktu sejak rollback dijalankan sampai kondisi layanan kembali setara baseline.

> **Catatan —** Keempat besaran dipilih karena dapat diukur langsung dari lapisan yang dikendalikan peneliti (Nginx dan klien uji k6), sehingga tidak membutuhkan akses instrumentasi internal server produksi. Ini sejalan dengan batasan izin penelitian yang dijelaskan di Bagian 2.

---

## 2. Ruang Lingkup dan Batasan

| Masuk ruang lingkup | Di luar ruang lingkup |
|---|---|
| Lingkungan uji lokal milik peneliti (Docker Compose di satu mesin) | Server, jaringan, database, dan trafik produksi Polda NTB |
| Salinan kode aplikasi E-MAS-KAPOR dengan data fiktif | Data personel/pengguna nyata atau informasi rahasia |
| Dua versi aplikasi (V1 stabil, V2 pembaruan fitur) | Perubahan kode fitur di luar yang sudah ada di branch pembaruan |
| Nginx sebagai pembagi trafik berbobot | Load balancer perangkat keras atau layanan cloud |
| Gangguan terkontrol buatan pada V2 (error/latency) | Serangan, pemindaian, atau uji beban ke sistem pihak lain |
| Uji beban k6 dari mesin peneliti | Klaim kesiapan produksi atau sertifikasi keamanan |

> **Catatan —** Batasan ini konsisten dengan bahan diskusi izin penelitian yang sudah disusun: eksperimen berlangsung di lingkungan uji mandiri, memakai data dummy, dan tidak mengakses atau membebani sistem produksi. Pernyataan "tidak mengakses produksi" juga berarti seluruh angka pada dokumen ini hanya berlaku untuk lingkungan uji.

> **Catatan —** Aplikasi memakai antrean `sync` (lihat `.env`: `QUEUE_CONNECTION=sync`), sehingga tidak ada worker antrean yang perlu diduplikasi untuk V2. Jika konfigurasi berubah di kemudian hari, worker tambahan harus dimasukkan ke rencana.

---

## 3. Konsep Dasar (Ringkas untuk Presentasi)

### 3.1 Canary, blue-green, dan rolling

| Strategi | Cara kerja | Kelebihan | Kekurangan untuk kasus ini |
|---|---|---|---|
| Big-bang | Semua trafik pindah ke versi baru sekaligus | Sederhana | Risiko penuh; rollback lambat |
| Rolling | Instance diganti bertahap | Tanpa duplikasi versi lama | Tidak ada pembanding versi bersamaan; rollback bergulir |
| Blue-green | Dua lingkungan penuh, pindah 100% | Rollback instan (tukar) | Tidak menguji versi baru dengan trafik nyata bertahap |
| **Canary** | Versi baru menerima porsi kecil trafik, diamati, lalu dipromosikan/di-rollback | Paparan terbatas; bukti empiris dari trafik nyata | Perlu mekanisme pembagian trafik dan pemantauan |

> **Catatan —** Tabel ini sering ditanyakan saat sidang. Poin kuncinya: canary dipilih karena penelitian ingin *mengukur perilaku pembaruan secara bertahap*, bukan hanya berpindah versi. Blue-green dan rolling disebut sebagai pembanding konsep, bukan sebagai objek eksperimen.

### 3.2 Weighted routing

Nginx `upstream` mendukung atribut `weight` pada tiap `server`. Dengan round-robin berbobot, dari 10 request, sekitar 9 diarahkan ke V1 dan 1 ke V2. Bobot diubah dengan menyunting satu berkas konfigurasi lalu `nginx -s reload` (reload tanpa memutus koneksi).

> **Catatan —** Rujukan: modul `ngx_http_upstream_module` (https://nginx.org/en/docs/http/ngx_http_upstream_module.html) dan mekanisme reload pada https://nginx.org/en/docs/control.html. Karena koneksi FastCGI dapat di-*keepalive*, rasio aktual bersifat mendekati (bukan tepat 10,000%) — verifikasi tetap dilakukan lewat pencacahan header versi.

### 3.3 Identifikasi versi

Setiap container aplikasi diberi variabel `APP_VERSION` (`v1` / `v2`). Middleware menambahkan header `X-App-Version` pada setiap respons, dan endpoint `/health` mengembalikan JSON `{status, version}`. Dengan begitu, distribusi trafik dapat dihitung dari respons k6 maupun log akses Nginx.

> **Catatan —** Tanpa penanda versi, pembagian trafik hanya bisa diasumsikan dari konfigurasi, bukan dibuktikan dari data. Header `X-App-Version` membuat pembagian trafik menjadi **terukur**, yang merupakan salah satu tujuan evaluasi.

### 3.4 Gangguan terkontrol

Middleware khusus di V2 membaca berkas `storage/canary/fault.json` pada setiap request. Mode `off` = normal; `error` = persentase request tertentu dibalas HTTP 500; `latency` = request ditunda sejumlah milidetik. Mode diubah lewat skrip tanpa me-restart container.

> **Catatan —** Gangguan buatan dipilih agar eksperimen *dapat diulang* dan penyebabnya diketahui pasti (bukan menunggu bug alami). Menyimpan mode di berkas (bukan environment variable) memungkinkan perubahan saat runtime; environment variable hanya terbaca saat proses PHP-FPM dimulai sehingga memerlukan restart yang mengganggu pengukuran uptime.

### 3.5 Rollback dan recovery time

Rollback dijalankan dengan mengubah bobot menjadi 100/0 lalu `nginx -s reload`. *Recovery time* didefinisikan sebagai selang waktu sejak perintah rollback dieksekusi sampai error rate kembali di bawah 1% (diukur per jendela 1 menit) dan p95 kembali mendekati baseline.

> **Catatan —** Definisi operasional ini penting agar "cepat pulih" tidak menjadi klaim kabur. Angka ambang 1% dan jendela 1 menit adalah parameter yang dideklarasikan di depan, bukan dipilih setelah melihat hasil.

### 3.6 Observability

Dua sumber data: (1) ringkasan metrik k6 (error rate, p95/p99, throughput, jumlah request per versi); (2) log akses Nginx berformat khusus (`$status`, `$request_time`, `$sent_http_x_app_version`). Keduanya disimpan per *run* di folder hasil.

> **Catatan —** Rujukan metrik k6: https://grafana.com/docs/k6/latest/using-k6/metrics/ dan format log Nginx: https://nginx.org/en/docs/http/ngx_http_log_module.html. Dua sumber dipakai agar hasil utama (k6) dapat disilangkan dengan catatan sisi server (Nginx), misalnya saat menjelaskan lonjakan error pada detik tertentu.

---

## 4. Arsitektur Lingkungan

### 4.1 Topologi

```
k6 (host, Windows) ──HTTP──► nginx-canary :8080
                              │ upstream kapor_backend
                              │   app-v1 :9000  weight 9 (90%)
                              │   app-v2 :9000  weight 1 (10%)
                    ┌─────────┴─────────┐
              FastCGI│                   │FastCGI
              ┌──────▼─────┐       ┌─────▼──────┐
              │  app-v1    │       │  app-v2    │
              │  (stabil)  │       │ (pembaruan)│
              └──────┬─────┘       └─────┬──────┘
                     │   state bersama   │
              ┌──────▼───────────────────▼──────┐
              │ MariaDB (volume db-canary)      │
              │ Redis  (session + cache)        │
              └─────────────────────────────────┘
```

### 4.2 Alur satu request

1. k6 mengirim request ke `http://localhost:8080/...`.
2. Nginx memilih upstream sesuai bobot — mayoritas ke `app-v1`, sebagian ke `app-v2`.
3. PHP-FPM versi terpilih memproses request; middleware menambahkan header `X-App-Version`.
4. Respons kembali ke k6; k6 mencatat status, durasi, dan header versi.
5. Nginx menulis baris log akses: waktu, status, durasi, versi upstream.

> **Catatan —** Alur ini penting saat presentasi karena menunjukkan bahwa pengukuran pembagian trafik terjadi *di jalur yang sama* dengan pengukuran error dan latency — tidak ada dua jalur pengukuran yang berbeda.

### 4.3 Komponen dan tanggung jawab

| Komponen | Peran | Catatan teknis |
|---|---|---|
| `app-v1` | Salinan versi stabil (kondisi repo saat ini) | Image `kapor-app:v1`, `APP_VERSION=v1` |
| `app-v2` | Salinan versi pembaruan (branch fitur `fitur-import-sdm`) | Image `kapor-app:v2`, `APP_VERSION=v2`, middleware gangguan aktif |
| `nginx-canary` | Titik masuk tunggal; pembagi trafik berbobot | Upstream dari berkas `upstream-weights.conf` yang di-generate skrip |
| `db` (MariaDB) | Basis data bersama kedua versi | Snapshot sebelum setiap sesi eksperimen |
| `redis` | Sesi dan cache bersama | Agar login tidak terputus saat request berpindah versi |
| `k6` (host) | Pembangkit beban dan pencatat metrik | Dijalankan dari host, bukan container, agar beban tercatat apa adanya |

> **Catatan —** k6 sengaja dijalankan di host: jika dijalankan di dalam jaringan Docker, hasil latency dapat terpengaruh oleh kompetisi sumber daya container uji. Rujukan pola eksekusi: https://grafana.com/docs/k6/latest/

### 4.4 State bersama: database, sesi, cache, aset

| State | Pengaturan pada lingkungan canary | Konsekuensi jika tidak disetel demikian |
|---|---|---|
| Database | Satu MariaDB bersama, migrasi bersifat aditif | Dua basis data terpisah membuat data V1/V2 tidak konsisten — bukan skenario canary yang valid |
| Sesi | `SESSION_DRIVER=redis` | Sesi file per container: login berhasil di V1 lalu gagal di V2 (cookie tidak dikenal) |
| Cache | `CACHE_STORE=redis` | Cache terbelah per container; hasil tidak mewakili satu layanan |
| Aset statis | Hasil build Vite dibekukan sama untuk kedua image | Nama berkas ber-hash berbeda menyebabkan 404 aset pada versi yang tidak memiliki berkasnya |

> **Catatan —** Empat baris tabel ini adalah hasil pemeriksaan konfigurasi repo saat ini (`.env`: `SESSION_DRIVER=file`, `CACHE_STORE=file`, `QUEUE_CONNECTION=sync`). Untuk eksperimen canary, driver sesi dan cache dipindah ke Redis yang sudah tersedia di `docker-compose.yml` — perubahan ini hanya berlaku pada lingkungan uji, bukan pada aplikasi produksi.

> **Catatan —** Migrasi aditif: jika branch pembaruan menambah kolom/tabel, migrasi dijalankan **sekali** pada fase persiapan (bukan saat canary berjalan), dan V1 harus tetap kompatibel dengan skema hasil migrasi. Snapshot DB diambil sebelum migrasi agar dapat dipulihkan.

---

## 5. Keputusan Teknis dan Alternatifnya

| ID | Keputusan | Pilihan yang dipakai | Alasan ringkas |
|---|---|---|---|
| D1 | Mekanisme pembagian trafik | `upstream` berbobot + `nginx -s reload` | Sederhana, terbaca di konfigurasi, standar Nginx |
| D2 | Penanda versi | Header `X-App-Version` + `/health` | Distribusi trafik dapat dibuktikan dari data respons |
| D3 | Gangguan terkontrol | Berkas toggle dibaca middleware per request | Dapat diubah tanpa restart; eksperimen dapat diulang |
| D4 | Paket aplikasi | Dua image (`v1`, `v2`) dari Dockerfile yang sama | Isolasi versi bersih; tidak mengganggu stack dev |
| D5 | Alat metrik | k6 + log akses Nginx | Cukup untuk empat metrik; tanpa infrastruktur tambahan |
| D6 | Rollback | Skrip + reload Nginx (manual terpicu) | Sesuai fokus evaluasi terkendali; otomasi jadi saran lanjutan |
| D7 | Sesi & cache | Redis bersama | Sesi lintas versi tetap valid |
| D8 | Basis data | Satu instance bersama + snapshot | Konsistensi data antar versi terjaga |

> **Catatan D1 —** Alternatif `split_clients` (membagi berdasarkan hash klien) ditolak karena menghasilkan distribusi per-klien, bukan per-request; untuk uji beban dengan banyak klien hasilnya mirip namun lebih sulit dijelaskan. Alternatif sticky-cookie ditolak karena mengunci pengguna pada satu versi sehingga distribusi global tidak terukur.

> **Catatan D3 —** Alternatif injeksi di jaringan (`tc netem`) ditolak karena memerlukan hak istimewa pada host dan memengaruhi seluruh container, bukan hanya V2. Alternatif environment variable + restart ditolak karena memutus koneksi saat diaktifkan dan mencemari pengukuran recovery.

> **Catatan D4 —** Alternatif "satu image, dua folder kode" ditolak karena kedua proses tetap berbagi dependensi dan cache opcode; kegagalan di satu versi dapat merembet ke versi lain, sehingga bukan isolasi canary yang jujur.

> **Catatan D5 —** Prometheus + Grafana ditolak untuk tahap ini karena menambah komponen yang harus dioperasikan dan dijelaskan, sementara empat metrik evaluasi sudah tercakup k6 dan log Nginx. Ini dicatat sebagai pengembangan lanjutan, bukan kekurangan eksperimen.

---

## 6. Rancangan Berkas (Dibuat pada Tahap Implementasi)

### 6.1 Lingkungan

| Berkas | Isi pokok |
|---|---|
| `docker-compose.canary.yml` | Layanan `app-v1`, `app-v2`, `nginx-canary` (port host 8080), `db`, `redis`; volume terpisah dari stack dev |
| `docker/nginx/canary/nginx.conf` | Server block menuju `upstream kapor_backend`; format log khusus; `/nginx_status` untuk diagnosa |
| `docker/nginx/canary/upstream-weights.conf` | Hanya berisi blok `upstream` dan bobot; ditulis ulang oleh skrip |
| `docker/php/Dockerfile` (dipakai ulang) | Arg build `APP_VERSION`; image diberi tag `kapor-app:v1` dan `kapor-app:v2` |

Contoh ilustrasi blok bobot (bukan berkas final):

```
upstream kapor_backend {
    server app-v1:9000 weight=9;
    server app-v2:9000 weight=1;
}
```

> **Catatan —** Bobot dipisah ke berkas sendiri supaya skrip rollback hanya menulis satu berkas kecil dan menjalankan `nginx -t && nginx -s reload`; konfigurasi utama tidak pernah disunting otomatis sehingga risiko salah sunting berkurang.

### 6.2 Instrumentasi aplikasi (pada kedua salinan)

| Berkas | Fungsi |
|---|---|
| `app/Http/Middleware/AddAppVersionHeader.php` | Menambahkan `X-App-Version` dari env pada semua respons |
| `app/Http/Middleware/CanaryFault.php` | Di V2: membaca `storage/canary/fault.json`; menerapkan mode `error`/`latency` |
| `routes/web.php` → `GET /health` | Mengembalikan `{status:"ok", version:"v1|v2"}` untuk cek cepat |
| `bootstrap/app.php` | Registrasi kedua middleware |

> **Catatan —** Instrumentasi ditambahkan sebagai commit kecil yang sama pada kedua salinan versi, sehingga V1 dan V2 identik kecuali fitur yang diuji. Tanpa ini, perbedaan kinerja bisa keliru diatribusikan ke fitur baru padahal berasal dari perbedaan kode instrumentasi.

> **Catatan —** `/health` dibuat seringan mungkin (tanpa query DB) agar tidak menambah beban yang diukur; pemanggilan DB tetap terjadi pada halaman aplikasi seperti `/login`.

### 6.3 Skrip operasi

| Berkas | Fungsi |
|---|---|
| `scripts/canary/set-weights.sh <v1> <v2>` | Menulis `upstream-weights.conf`, uji konfigurasi, reload Nginx |
| `scripts/canary/rollback.sh` | `set-weights.sh 10 0` + catat stempel waktu rollback ke log hasil |
| `scripts/canary/fault.sh on error [persen]` / `fault.sh on latency [ms]` / `fault.sh off` | Menulis `fault.json` ke container V2 |
| `scripts/canary/snapshot-db.sh <run-id>` | `mysqldump` ke `results/<run-id>/db-before.sql` |
| `scripts/canary/run-phase.sh <nama-fase>` | Menjalankan skenario k6 yang sesuai + menyimpan ringkasan |

> **Catatan —** Setiap skrip bersifat idempoten (aman dijalankan ulang) dan menulis jejak ke `results/<run-id>/timeline.log` berisi stempel waktu setiap aksi (gangguan aktif, rollback, dsb). Jejak ini yang dipakai menghitung recovery time dan menjadi bukti urutan kejadian saat presentasi.

### 6.4 Skenario uji beban k6

| Berkas | Skenario |
|---|---|
| `tests/k6/lib/common.js` | Base URL, header, pemeriksaan status dan versi |
| `tests/k6/baseline-100-0.js` | Beban tetap, bobot 100/0 (V1 saja) |
| `tests/k6/canary-90-10.js` | Beban tetap, bobot 90/10, V2 sehat |
| `tests/k6/canary-fault.js` | Beban tetap 15 menit: normal → gangguan → rollback → pemulihan |
| `tests/k6/rollback.js` | Varian khusus pengukuran recovery (opsional pengganti `canary-fault.js`) |

Contoh ilustrasi opsi k6 (bukan berkas final):

```
export const options = {
  scenarios: {
    steady: { executor: 'constant-arrival-rate', rate: 30, timeUnit: '1s',
              duration: '10m', preAllocatedVUs: 50 },
  },
  thresholds: { http_req_failed: ['rate<0.05'], http_req_duration: ['p(95)<800'] },
};
```

> **Catatan —** `constant-arrival-rate` dipilih agar laju request konstan meskipun latency naik — pada skenario gangguan, inilah kondisi yang membuat error rate dan antrean terlihat, bukan laju yang otomatis mengendur. Rujukan: https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/constant-arrival-rate/

### 6.5 Struktur hasil

```
results/<run-id>/
  k6-summary.json      ringkasan metrik k6
  k6-detail.csv        data per request (untuk grafik per detik)
  access.log           log Nginx selama run
  db-before.sql        snapshot sebelum run
  timeline.log         stempel waktu aksi (gangguan, rollback)
  notes.md             kondisi mesin, anomali, catatan manual
```

> **Catatan —** `<run-id>` berformat `YYYYMMDD-HHMM-<fase>-<ulangan>` agar urutan dan pengulangan terlacak tanpa membuka isi berkas. Keterlacakan ini yang memungkinkan tabel "rata-rata ± simpangan baku" di Bagian 9 diuji ulang oleh pembimbing.

---

## 7. Rancangan Eksperimen

### 7.1 Parameter beban awal

| Parameter | Nilai awal | Keterangan |
|---|---|---|
| Laju request | 30 req/detik | Mampu ditangani satu mesin uji tanpa menjenuhkan CPU |
| Durasi per tahap | 10 menit | 60 detik pemanasan + 9 menit pengukuran |
| Campuran endpoint | `GET /health` (ringan) + `GET /login` (render Blade + sesi) | Mewakili dua kelas beban berbeda |
| Ulangan | 3 kali per tahap | Untuk rata-rata dan simpangan baku |
| Jeda antar-run | 2 menit | Menurunkan pengaruh cache/CPU dari run sebelumnya |

> **Catatan —** Angka ini bukan target performa, melainkan parameter agar perbandingan antar tahap adil (beban sama di semua tahap). Jika mesin uji kesulitan, laju diturunkan seragam untuk semua tahap — bukan hanya pada satu tahap, karena itu akan merusak komparabilitas.

### 7.2 Tahapan eksperimen

| Tahap | Bobot V1/V2 | Gangguan V2 | Tujuan | Durasi |
|---|---|---|---|---|
| T0 Persiapan | 100/0 lalu 0/100 | off | Verifikasi kedua versi hidup, `/health` benar, snapshot DB | ±5 menit |
| T1 Baseline | 100/0 | off | Kondisi acuan: error rate, p95, throughput V1 saja | 10 menit |
| T2 Canary sehat | 90/10 | off | Uji pembagian trafik; apakah kehadiran V2 mengubah kesehatan layanan | 10 menit |
| T3 Gangguan | 90/10 → 100/0 | mode `error` (100% di V2) | Ukur dampak gangguan dan recovery: menit 0–2 normal, menit 2 gangguan aktif, menit 5 rollback, menit 5–15 pemulihan | 15 menit |
| T4 (opsional) Latency | 90/10 → 100/0 | mode `latency` 2000 ms | Varian gangguan lambat untuk membandingkan pola pemulihan | 15 menit |

> **Catatan —** T3 dirancang sebagai satu run berkelanjutan supaya *recovery time* terukur di dalam kondisi beban yang sama — bukan dibandingkan antar-run yang berbeda kondisi mesin. Stempel waktu rollback dicatat oleh `rollback.sh` dan menjadi titik nol pengukuran.

> **Catatan —** Ekspektasi kasar T3: dengan gangguan 100% pada V2, sekitar 10% request total gagal selama gangguan. Setelah rollback, error rate harus kembali mendekati 0. Deviasi dari ekspektasi ini (misalnya 7% atau 13%) justru menjadi bahan analisis pembagian trafik aktual.

### 7.3 Urutan pelaksanaan satu sesi

1. Jalankan `snapshot-db.sh` dan pastikan `fault.sh off`.
2. T1 → T2 → T3, masing-masing 3 ulangan dengan jeda 2 menit.
3. Setelah setiap run: salin ringkasan k6 dan `access.log`, catat kondisi mesin (CPU/RAM) di `notes.md`.
4. Kembalikan bobot ke 100/0 dan pastikan gangguan mati sebelum sesi ditutup.

> **Catatan —** Urutan ini menempatkan baseline lebih dulu agar bila mesin uji menunjukkan anomali sejak awal (misalnya port bentrok atau container lambat start), masalahnya terlihat sebelum data canary diambil. Data yang terlanjur diambil dalam kondisi mesin tidak wajar ditandai dan tidak dipakai dalam analisis.

---

## 8. Metrik dan Cara Pengukuran

| Kode | Metrik | Definisi / rumus | Sumber |
|---|---|---|---|
| M1 | Error rate total | request gagal ÷ total request (gagal = status ≥ 500 atau koneksi gagal) | k6 `http_req_failed` |
| M2 | Error rate per versi | error V1 ÷ request V1; error V2 ÷ request V2 (berdasarkan header versi) | k6 + `access.log` |
| M3 | Response time | p95 dan p99 durasi request | k6 `http_req_duration` |
| M4 | Throughput | request berhasil per detik | k6 `http_reqs` |
| M5 | Pembagian trafik aktual | jumlah request per versi ÷ total (diharapkan 90% ± 2% ke V1) | header versi + `access.log` |
| M6 | Recovery time | detik sejak stempel rollback sampai error rate jendela 1 menit < 1% dan p95 ≤ 1,2 × baseline | `timeline.log` + `k6-detail.csv` |

> **Catatan M1 —** k6 menghitung `http_req_failed` berdasarkan ekspektasi status; untuk endpoint yang diharapkan 200, respons 500 terhitung gagal. Threshold `rate<0.05` pada skenario dipakai sebagai alarm saat run, bukan sebagai kriteria hasil.

> **Catatan M6 —** Ambang "1,2 × baseline" dipilih agar pemulihan tidak hanya berarti "tidak ada error" tetapi juga "latency kembali wajar". Kedua syarat harus terpenuhi pada jendela 1 menit yang sama; jika tidak, jendela digeser per detik sampai terpenuhi atau run berakhir, dan bila tidak pernah terpenuhi dilaporkan sebagai "tidak pulih dalam durasi run" — bukan dihilangkan.

---

## 9. Rencana Analisis Hasil

1. **Agregasi:** untuk setiap tahap, hitung rata-rata dan simpangan baku M1–M5 dari 3 ulangan.
2. **Grafik utama:** error rate per detik pada T3 (menunjukkan momen gangguan dan momen pulih), p95 per tahap, dan bar pembagian trafik aktual.
3. **Uji klaim:**
   - Pembagian trafik tercapai: M5 pada T2 dalam rentang 88–92%.
   - Canary sehat tidak merusak layanan: M1/M3 pada T2 setara T1 dalam batas variasi wajar.
   - Rollback efektif: M6 pada T3 ≤ 60 detik.
   - Gangguan terdeteksi proporsional: M1 pada T3 selama gangguan mendekati porsi trafik V2 (≈10%).
4. **Pembahasan:** deviasi dijelaskan dari data pendukung (`access.log`, `timeline.log`), bukan spekulasi.

> **Catatan —** Keempat klaim di atas ditetapkan sebagai hipotesis sebelum data diambil. Ini praktik baku agar analisis tidak menjadi "mencari pembenaran setelah melihat angka"; rujukan konsep SLO/threshold: https://sre.google/workbook/implementing-slos/

---

## 10. Risiko dan Mitigasi

| Risiko | Dampak | Mitigasi |
|---|---|---|
| Skema DB berubah saat canary | V1 error karena kolom/tabel berbeda | Migrasi aditif dijalankan sekali di fase persiapan; snapshot sebelum run |
| Sesi terputus saat pindah versi | Login gagal acak; error rate palsu | `SESSION_DRIVER=redis` bersama |
| Aset statis beda hash antar versi | 404 aset pada versi yang tidak punya berkas | Build Vite dibekukan sama untuk kedua image |
| Mesin uji jenuh (CPU/RAM) | Latency naik karena sumber daya, bukan versi | Laju 30 req/s; catat CPU/RAM tiap run; jeda antar-run |
| Gangguan lupa dimatikan | Baseline tercemar | `fault.sh off` wajib di awal/akhir sesi; `notes.md` mencatat status |
| Reload Nginx gagal karena salah konfigurasi | Layanan tidak menerima perubahan bobot | Skrip menjalankan `nginx -t` sebelum reload; konfigurasi utama tidak disunting otomatis |
| k6 tidak tersedia di Windows | Uji beban tidak bisa dijalankan | Prasyarat di Bagian 11; verifikasi dengan `k6 version` sebelum sesi |

> **Catatan —** Tiga risiko teratas (skema, sesi, aset) adalah yang paling sering menjatuhkan validitas eksperimen canary karena menghasilkan error yang bukan disebabkan versi baru. Ketiganya dimitigasi di tingkat konfigurasi, bukan dengan "hati-hati saat menjalankan".

---

## 11. Prasyarat dan Persiapan Mesin

| Kebutuhan | Versi/ukuran | Verifikasi |
|---|---|---|
| Docker Desktop (Windows, WSL2) | Versi stabil terbaru | `docker version`, `docker compose version` |
| k6 | Rilis resmi terbaru | `k6 version` |
| Git Bash | Terpasang bersama Git for Windows | `bash --version` |
| RAM tersedia | ≥ 8 GB (disarankan 16 GB) | Task Manager sebelum run |
| Port bebas | 8080 (Nginx canary), 3307 (MariaDB opsional) | `netstat -ano | findstr :8080` |
| Ruang disk | ≥ 5 GB untuk image + hasil | `df -h` / Explorer |

> **Catatan —** Tautan resmi: Docker Desktop https://docs.docker.com/desktop/setup/install/windows-install/ dan k6 https://grafana.com/docs/k6/latest/set-up/install-k6/. Port 8080 dipilih agar tidak bentrok dengan stack dev yang memakai 8001.

---

## 12. Checklist Persiapan

**Fase A — Administratif**
- [ ] Diskusi awal dengan Polda NTB selesai; arahan prosedur izin diperoleh.
- [ ] Persetujuan dosen pembimbing atas rencana eksperimen ini.

**Fase B — Materi eksperimen**
- [ ] Salinan kode V1 (kondisi stabil) dan V2 (branch fitur) disiapkan sebagai dua image.
- [ ] Commit instrumentasi (header versi, `/health`, middleware gangguan) diterapkan pada kedua salinan.
- [ ] Data fiktif disiapkan; tidak ada data pribadi di lingkungan uji.

**Fase C — Lingkungan**
- [ ] `docker-compose.canary.yml` dan konfigurasi Nginx dibuat serta lolos `nginx -t`.
- [ ] `SESSION_DRIVER`/`CACHE_STORE` disetel ke Redis; aset Vite dibekukan.
- [ ] Skrip `set-weights.sh`, `rollback.sh`, `fault.sh`, `snapshot-db.sh` diuji idempoten.
- [ ] Skenario k6 lolos uji asap (1 menit) pada 100/0 dan 90/10.

**Fase D — Sebelum setiap sesi**
- [ ] Snapshot DB diambil; `fault.sh off` dikonfirmasi.
- [ ] Port 8080 bebas; RAM/CPU dalam kondisi wajar.
- [ ] Folder `results/<run-id>/` dibuat; `notes.md` disiapkan.

> **Catatan —** Checklist ini adalah gerbang: butir Fase D yang belum tercentang berarti sesi belum boleh dimulai. Ini mencegah run "setengah siap" yang datanya harus dibuang.

---

## 13. Rujukan

1. Fowler, M. *CanaryRelease*. https://martinfowler.com/bliki/CanaryRelease.html
2. Google SRE Workbook — *Canarying Releases*. https://sre.google/workbook/canarying-releases/
3. Google SRE Workbook — *Implementing SLOs*. https://sre.google/workbook/implementing-slos/
4. Nginx — *Module ngx_http_upstream_module*. https://nginx.org/en/docs/http/ngx_http_upstream_module.html
5. Nginx — *Controlling nginx*. https://nginx.org/en/docs/control.html
6. Nginx — *Module ngx_http_log_module*. https://nginx.org/en/docs/http/ngx_http_log_module.html
7. Grafana k6 — *Metrics*. https://grafana.com/docs/k6/latest/using-k6/metrics/
8. Grafana k6 — *Constant-arrival-rate executor*. https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/constant-arrival-rate/
9. Docker — *Docker Compose documentation*. https://docs.docker.com/compose/
10. Laravel — *Middleware*. https://laravel.com/docs/12.x/middleware

> **Catatan —** Rujukan 1–3 adalah landasan konsep canary dan pengukuran; 4–6 landasan mekanisme pembagian trafik dan pencatatan; 7–10 landasan alat uji dan implementasi. Saat presentasi, cukup tunjuk satu rujukan per klaim utama agar tidak melebar.
