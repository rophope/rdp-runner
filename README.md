# rdp-runner

Repository untuk menjalankan **Windows RDP (16 GB RAM, 4 Core CPU)** melalui **GitHub Actions** (`windows-latest`) dengan **Cloudflare Tunnel (`cloudflared`)**.

> **Catatan:** GitHub-hosted runner tidak memiliki GPU dan memiliki batas waktu eksekusi maksimal **6 jam per run**.

## Persiapan Cloudflare Zero Trust Tunnel

1. Buka [Cloudflare Zero Trust Dashboard](https://one.dash.cloudflare.com/) → **Networks** → **Tunnels** → **Create a tunnel**.
2. Pilih **Cloudflared**, beri nama tunnel (misalnya `rdp-runner`), lalu salin **Tunnel Token** yang diberikan.
3. Pada tab **Public Hostname**, tambahkan hostname untuk RDP:
   - **Subdomain & Domain:** misalnya `rdp.nuggetanget.biz.id`
   - **Service Type:** `RDP`
   - **URL:** `localhost:3389`

## Persiapan GitHub Secrets (Wajib)

Karena repository ini bersifat **Public**, simpan kredensial Anda di **GitHub Secrets** (jangan pernah menaruh token atau password langsung di dalam file workflow):

1. Buka **Settings** → **Secrets and variables** → **Actions** → **New repository secret**.
2. Tambahkan 2 secret berikut:
   - `CLOUDFLARE_TUNNEL_TOKEN`: Token tunnel dari Cloudflare Zero Trust.
   - `RDP_PASSWORD`: Password yang ingin Anda gunakan untuk login ke Windows RDP (gunakan password yang kuat).

## Cara Menjalankan & Menghubungkan RDP

1. Buka tab **Actions** di repository ini.
2. Pilih workflow **Windows RDP (16GB RAM)**.
3. Klik **Run workflow**, atur durasi jika perlu (default `340` menit), lalu klik **Run workflow**.
4. Tunggu hingga step **Download & Jalankan cloudflared** selesai.
5. Di perangkat lokal Anda (pastikan `cloudflared` sudah terpasang), jalankan:
   ```bash
   cloudflared access rdp --hostname rdp.nuggetanget.biz.id --url rdp://localhost:13389
   ```
6. Buka aplikasi **Remote Desktop Connection (`mstsc`)** di Windows (atau **Windows App** di macOS/Android/iOS), lalu hubungkan dengan:
   - **Computer:** `localhost:13389`
   - **Username:** `runneradmin`
   - **Password:** `<isi dari secret RDP_PASSWORD>`

## Menghentikan Sesi

Untuk menghentikan RDP lebih awal, buka tab **Actions**, pilih run yang sedang berjalan, lalu klik **Cancel workflow**.
