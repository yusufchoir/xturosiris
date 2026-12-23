# Deploy XTUROSIRIS di Coolify

Project ini sudah disiapkan agar bisa langsung di-deploy di **Coolify v4** menggunakan **Docker Compose** (disarankan, full stack 3 service) maupun **Dockerfile** tunggal.

---

## Opsi 1: Deploy via Docker Compose (Direkomendasikan)

Menjalankan seluruh stack XTUROSIRIS:
1. **`osiris-cache`** (Nginx, port internal `8080`) — **Entry point publik**. Menyediakan kompresi gzip untuk API JSON besar (`/api/cctv?region=all` dari ~4.3 MB menjadi ~0.5 MB), cache tile CARTO, serta buffer & timeout 120 detik untuk fan-out API.
2. **`osiris`** (Next.js standalone, port internal `3000`) — Aplikasi utama + seluruh API route. Cache katalog CCTV & geocoder disimpan di volume persisten `osiris-app-cache` (`/app/.cache`).
3. **`osiris-intel`** (Express, port internal `4000`) — Engine ontologi internal (OpenSanctions OFAC SDN & Wikidata SPARQL). Hanya diakses internal oleh `osiris` lewat `http://osiris-intel:4000`.

### Langkah di Coolify
1. Push repo ini ke GitHub / GitLab / Gitea Anda.
2. Di Coolify: **Projects → + New Resource → Public/Private Repository**.
3. Pilih **Build Pack**: **Docker Compose**.
4. **Docker Compose Location**: `/docker-compose.yaml`.
5. Pada tab **General / Services**:
   - Atur **Domain** (misal `https://osiris.domainanda.com`) pada service **`osiris-cache`** (port `8080` otomatis terdeteksi via `SERVICE_FQDN_OSIRIS_CACHE_8080`).
   - Biarkan `osiris` dan `osiris-intel` **tanpa domain publik** (hanya internal).
6. Pada tab **Environment Variables** (semua opsional):
   - XTUROSIRIS berjalan penuh **tanpa API key**.
   - Jika menggunakan domain custom dan fitur OI/MCP, set:
     - `OI_PUBLIC_ORIGIN=https://osiris.domainanda.com`
   - Lihat `.env.example` untuk daftar variabel opsional lainnya.
7. Klik **Deploy**.

> **Rekomendasi resource server:** Minimal **2 vCPU & 2 GB RAM** (4 GB RAM direkomendasikan saat build Next.js + `onnxruntime-web` + index OpenSanctions).

---

## Opsi 2: Deploy Single Container via Dockerfile (Minimal)

Jika hanya ingin menjalankan aplikasi web utama tanpa Nginx cache dan tanpa `osiris-intel`:
1. Di Coolify, pilih **Build Pack**: **Dockerfile**.
2. **Dockerfile Location**: `/Dockerfile`.
3. **Ports Exposes**: `3000`.
4. **Healthcheck**: Path `/api/health`, port `3000` (sudah tertanam di `Dockerfile`).
5. *(Opsional)* Tambahkan Persistent Storage mount `/app/.cache` agar cache CCTV & geocoder tidak hilang saat redeploy.

> Catatan: Tanpa `osiris-intel`, endpoint `/api/entity/expand` akan mengembalikan `502`, sementara semua fitur peta dan feed lainnya tetap berjalan normal.
