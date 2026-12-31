# rdp-runner

Repository untuk menjalankan **Windows RDP (16 GB RAM, 4 Core CPU)** melalui **GitHub Actions** (`windows-latest`) dengan tunnel **ngrok**.

> **Catatan:** GitHub-hosted runner tidak memiliki GPU dan memiliki batas waktu eksekusi maksimal **6 jam per run**.

## Persiapan Secrets (Wajib)

Karena repository ini bersifat **Public**, simpan kredensial Anda di **GitHub Secrets** (jangan pernah menaruh token atau password langsung di dalam file workflow):

1. Buka **Settings** → **Secrets and variables** → **Actions** → **New repository secret**.
2. Tambahkan 2 secret berikut:
   - `NGROK_AUTH_TOKEN`: Authtoken dari akun [ngrok](https://dashboard.ngrok.com/get-started/your-authtoken).
   - `RDP_PASSWORD`: Password yang ingin Anda gunakan untuk login ke Windows RDP (gunakan password yang kuat).

## Cara Menjalankan RDP

1. Buka tab **Actions** di repository ini.
2. Pilih workflow **Windows RDP (16GB RAM)**.
3. Klik **Run workflow**, atur durasi jika perlu (default `340` menit), lalu klik **Run workflow**.
4. Tunggu beberapa saat hingga step **Download & Jalankan ngrok** selesai, lalu buka log step tersebut untuk melihat **Alamat RDP** (`0.tcp.ngrok.io:xxxxx`).
5. Buka aplikasi **Remote Desktop Connection (`mstsc`)** di Windows (atau **Windows App** di macOS/Android/iOS), lalu hubungkan dengan:
   - **Computer:** `<Alamat RDP dari log>`
   - **Username:** `runneradmin`
   - **Password:** `<isi dari secret RDP_PASSWORD>`

## Menghentikan Sesi

Untuk menghentikan RDP lebih awal, buka tab **Actions**, pilih run yang sedang berjalan, lalu klik **Cancel workflow**.
