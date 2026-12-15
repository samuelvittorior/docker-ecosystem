# Docker Ecosystem - AttendApp (2 vCPU / 2 GB RAM)

Kumpulan Docker Compose terpisah yang saling terhubung lewat satu network
bersama (`shared-network`). Versi ini adalah retrofit **lean** dari stack lama
(6 GB RAM) untuk VPS kecil **2 vCPU / 2 GB RAM, Debian 12** (pakaicloud,
Jakarta).

> Kode aplikasi Laravel **tidak** disimpan di repo ini. Repo ini hanya berisi
> konfigurasi infrastruktur. Kode aplikasi ada di repo terpisah (`attendapp`)
> dan di-mount ke container lewat volume `${LARAVEL_APP_PATH:-../../attendapp}`.

## Perubahan dari stack lama

| Komponen | Lama (6 GB) | Baru (2 GB) |
|---|---|---|
| Reverse proxy / SSL | `reverse-proxy-docker` (nginx + certbot manual) | `traefik-docker` (Let's Encrypt otomatis, renew otomatis) |
| GUI Docker | Portainer `:9443` | `dockge-docker` `:5443` (lebih ringan) |
| Redis | `redis-shared-docker` (redis:alpine) | **Dihapus total** - cache/session Laravel memakai driver `file` |
| PostgreSQL | `postgres:15-alpine`, tuning large | `postgres:17-alpine`, tuning `small` (shared_buffers 256MB) |
| PHP-FPM | 15 child | 10 child |
| Image | campuran | Alpine semua |
| Swap host | belum wajib | **2 GB swap wajib dibuat** (bagian 3) |

---

## Arsitektur

```
                            Internet
                                |
              +-----------------+-----------------+
              |                                   |
   :80 / :443 (Traefik)                   :5443 (Dockge)
   https://attd.kovcc.web.id              http://IP_VPS:5443
   https://dockge.kovcc.web.id            https://dockge.kovcc.web.id
   http://IP_VPS:8101 (entrypoint khusus)
              |
              v
   +--------------------------------------------------+
   | traefik (traefik:v3.5, provider file)            |
   |  attd.kovcc.web.id   -> attendapp-nginx:80       |
   |  dockge.kovcc.web.id -> dockge:5001              |
   |  :8101               -> attendapp-nginx:80       |
   +---------------------+----------------------------+
                         | shared-network
                         v
   +--------------------------------------------------+
   | attendapp-nginx (nginx:alpine) listen 80         |
   | root: /var/www/html/public                       |
   +---------------------+----------------------------+
                         | fastcgi_pass app:9000
                         v
   +--------------------------------------------------+
   | attendapp-app (php-fpm Alpine, max 10 child)     |
   | /var/www/html <- ../../attendapp                 |
   +---------------------+----------------------------+
                         | DB_HOST=postgres-db
                         v
   +--------------------------------------------------+
   | postgres-db (postgres:17-alpine)                 |
   | shared_buffers 256MB, port hanya 127.0.0.1:5432  |
   +--------------------------------------------------+
```

Tidak ada Redis: cache, session, dan cache rekap AttendApp disimpan di
`storage/framework/` (driver `file`). Semua container berada di
`shared-network`.

## Peran tiap folder

| Folder | Isi | Port host |
|---|---|---|
| `db-postgres-docker/` | PostgreSQL 17 Alpine bersama, membuat/memakai `shared-network` | `127.0.0.1:5432` (loopback saja) |
| `traefik-docker/` | Traefik v3 Alpine: reverse proxy + SSL otomatis | **80, 443, 8101** |
| `dockge-docker/` | Dockge (GUI Docker, pengganti Portainer) | **5443** |
| `app-laravel-docker/` | PHP-FPM + nginx internal AttendApp | internal (9000, 80) |
| `ithelper-docker/`, `imon-docker/` | Aplikasi lain (belum dimigrasikan ke Traefik) | internal |
| `tools/` | Skrip bantu operasional (health, diagnosa, dns, swap, dll) | - |

> Satu folder = satu ekosistem = satu `docker compose`. Jangan menggabungkan dua
> aplikasi dalam satu compose: `container_name` dan alias network harus unik.

## Struktur direktori di VPS

Kedua repo harus berada di folder induk yang sama karena volume memakai path
relatif `${LARAVEL_APP_PATH:-../../attendapp}` (dihitung dari folder
`app-laravel-docker/`):

```
/home/user/projects/
|-- docker-ecosystem/            <- repo ini
|   |-- app-laravel-docker/      <- AttendApp
|   |-- db-postgres-docker/
|   |-- traefik-docker/
|   |-- dockge-docker/
|   `-- tools/
`-- attendapp/                   <- repo aplikasi AttendApp
```

Bila struktur berbeda (mis. `attendapp/` di dalam `docker-ecosystem/`), timpa
lewat file `app-laravel-docker/.env`:

```bash
cd ~/projects/docker-ecosystem/app-laravel-docker
echo 'LARAVEL_APP_PATH=../attendapp' > .env
docker compose up -d --force-recreate app laravel-nginx
```

---## Panduan VPS Debian 12 dari nol

Urutan: user + sudo -> update -> swap 2 GB -> Docker -> firewall -> DNS ->
clone repo -> env -> network -> jalankan stack.

### 0) Masuk ke VPS

Bila VPS masih hanya punya `root`:

```bash
ssh root@IP_VPS
```

Bila sudah ada user dengan sudo (mis. `user` yang disediakan pakaicloud):

```bash
ssh user@IP_VPS
```

### 1) Buat user non-root dengan sudo (bila belum ada)

Ganti `user` dengan nama yang Anda inginkan.

```bash
adduser user
usermod -aG sudo user
# Salin SSH key (bila login root memakai key)
mkdir -p /home/user/.ssh
cp /root/.ssh/authorized_keys /home/user/.ssh/authorized_keys 2>/dev/null || true
chown -R user:user /home/user/.ssh
chmod 700 /home/user/.ssh
chmod 600 /home/user/.ssh/authorized_keys 2>/dev/null || true
```

Uji dari laptop (terminal baru), jangan tutup sesi root sebelum berhasil:

```bash
ssh user@IP_VPS
sudo whoami          # harus mencetak: root
```

### 2) Update sistem, timezone, paket dasar

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl git ca-certificates gnupg unzip nano ufw
sudo timedatectl set-timezone Asia/Jakarta
timedatectl | head -3
```

### 3) Buat SWAP 2 GB (WAJIB untuk RAM 2 GB)

Tanpa swap, build image / migrasi / lonjakan PHP-FPM bisa memicu OOM killer
(container mati mendadak). Swap 2 GB di disk membuat sistem tetap hidup;
kecepatannya lebih lambat dari RAM tetapi jauh lebih baik daripada crash.

```bash
# 3.1 Buat file swap 2 GB (fallocate lebih cepat; dd sebagai cadangan)
sudo fallocate -l 2G /swapfile || sudo dd if=/dev/zero of=/swapfile bs=1M count=2048 status=progress
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# 3.2 Aktif permanen setelah reboot
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# 3.3 Kurangi agresivitas swap (tetap pakai RAM dulu)
echo 'vm.swappiness=10' | sudo tee /etc/sysctl.d/99-swap.conf
echo 'vm.vfs_cache_pressure=50' | sudo tee -a /etc/sysctl.d/99-swap.conf
sudo sysctl --system >/dev/null

# 3.4 Verifikasi
free -h
swapon --show
```

Harus muncul baris `Swap: 2.0Gi`. Bila `fallocate` gagal di filesystem tertentu,
`sleep 1` lalu jalankan perintah `dd` secara manual.

### 4) Install Docker Engine + Compose (official Debian 12 bookworm)

```bash
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
https://download.docker.com/linux/debian bookworm stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

sudo usermod -aG docker $USER
sudo systemctl enable --now docker
```

**Logout lalu login ulang** agar grup `docker` aktif, lalu verifikasi:

```bash
docker --version
docker compose version
docker run --rm hello-world
```

### 5) Firewall (UFW)

```bash
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 8101/tcp       # akses langsung AttendApp http://IP_VPS:8101
sudo ufw allow 5443/tcp       # akses langsung Dockge http://IP_VPS:5443
sudo ufw enable
sudo ufw status
```

Port **5432 tidak dibuka**. Database hanya bisa diakses dari dalam VPS / SSH
tunnel (lihat bagian pgAdmin).

### 6) DNS di IDwebhost

1. Catat IP publik VPS: `curl -4 ifconfig.me`.
2. Login ke **idwebhost** -> **cPanel** -> **DNS Zone Editor** -> pilih domain
   (mis. `kovcc.web.id`) -> **Manage**.
3. Tambahkan A record:

   | Type | Name | Record / Address | TTL |
   |---|---|---|---|
   | A | `attd` | `IP_VPS` | 14400 |
   | A | `dockge` | `IP_VPS` | 14400 |

   **Name cukup label** (`attd`, bukan `attd.kovcc.web.id`, kalau tidak panel
   menambahkan domain lagi di belakangnya).
4. Verifikasi dari VPS/laptop:

```bash
dig +short attd.kovcc.web.id @1.1.1.1
dig +short dockge.kovcc.web.id @1.1.1.1
bash tools/dns-check.sh attd.kovcc.web.id
```

Harus mengembalikan IP VPS. Bila `SERVFAIL`, zone belum aktif di nameserver
provider; tunggu beberapa jam atau hubungi support. Bila memakai nameserver
lain (Cloudflare dll), A record dibuat di sana, bukan di cPanel idwebhost.

---
### 7) Clone repo (harus bersebelahan)

```bash
mkdir -p ~/projects && cd ~/projects
git clone https://github.com/samuelvittorior/docker-ecosystem.git
git clone https://github.com/itksgit/attendapp.git
ls -1   # docker-ecosystem  attendapp
```

Verifikasi path yang dipakai volume:

```bash
ls -l ~/projects/docker-ecosystem/../../attendapp/composer.json
```

### 8) Siapkan file environment (WAJIB ganti password default)

```bash
cd ~/projects/docker-ecosystem
nano db-postgres-docker/.env.docker
nano app-laravel-docker/.env.docker
nano traefik-docker/traefik/traefik.yml
```

| File | Variabel | Keterangan |
|---|---|---|
| `db-postgres-docker/.env.docker` | `POSTGRES_PASSWORD` | ganti dari `postgres` |
| `db-postgres-docker/.env.docker` | `POSTGRES_TUNING` | biarkan `small` untuk 2 GB |
| `app-laravel-docker/.env.docker` | `DB_PASSWORD` | **harus sama** dengan `POSTGRES_PASSWORD` |
| `app-laravel-docker/.env.docker` | `APP_KEY` | base64 32 byte, rahasiakan |
| `app-laravel-docker/.env.docker` | `APP_URL` | `https://attd.kovcc.web.id` |
| `app-laravel-docker/.env.docker` | `APP_FORCE_HTTPS` | biarkan `false` (jalur `IP:8101` tetap http) |
| `traefik-docker/traefik/traefik.yml` | `email` (ACME) | email valid untuk notifikasi Let's Encrypt |

Catatan `.env.docker` ikut ter-commit dan dipakai workflow deploy aplikasi
(`git pull --ff-only`). Sebaiknya ubah nilai di repo, bukan manual di VPS, agar
`git pull` berikutnya tidak gagal karena working tree kotor.

Opsional, siapkan `.env` Laravel di repo aplikasi (tidak ikut repo). Nilai
penting sudah dikirim container lewat `env_file`, jadi `.env` hanya fallback:

```bash
cd ~/projects/attendapp
cp .env.example .env
# samakan DB_PASSWORD & APP_KEY dengan app-laravel-docker/.env.docker
# CACHE_DRIVER=file, SESSION_DRIVER=file
```

> Dependency PHP 8.2: `composer.lock` repo disesuaikan untuk PHP 8.2 (image
> `php:8.2-fpm-alpine`). Selalu pakai `composer install` (bukan `update`) di server.

### 9) Buat network bersama (WAJIB, sekali saja)

```bash
docker network create shared-network
docker network ls | grep shared-network
```

> Compose `db-postgres-docker` juga mendefinisikan network ini; bila belum ada,
> `docker compose up` di sana akan membuatnya. Membuat manual lebih dulu
> memastikan semua stack memakai network yang sama.

### 10) Jalankan stack berurutan

Urutan penting: **db -> traefik -> dockge -> app**.

```bash
cd ~/projects/docker-ecosystem

cd db-postgres-docker  && docker compose up -d && cd ..
cd traefik-docker      && docker compose up -d && cd ..
cd dockge-docker       && docker compose up -d && cd ..
cd app-laravel-docker  && docker compose up -d --build && cd ..
```

Cek status & log:

```bash
docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
cd ~/projects/docker-ecosystem/app-laravel-docker && docker compose logs -f app
cd ~/projects/docker-ecosystem/traefik-docker && docker compose logs -f traefik
```

Tunggu sampai log `app` menampilkan self-check: `APP_KEY: OK`, `Cache: OK`,
`Database: OK`. Selama entrypoint bekerja (menunggu PostgreSQL, migrate,
optimize), Traefik akan menjawab **502** - normal, tunggu 10-60 detik.

### 11) Apa yang dilakukan entrypoint `app`

1. Membuat `storage/` & `bootstrap/cache/`, `chown` ke `www-data`.
2. Menunggu PostgreSQL siap (`pg_isready`). Tidak ada penantian Redis lagi.
3. `composer install` bila `vendor/` belum ada.
4. `php artisan storage:link`.
5. `php artisan optimize:clear` (membuang cache basi sebelum membuat cache baru).
6. `php artisan migrate --force` bila `RUN_MIGRATIONS=true`.
7. `config:cache`, `route:cache`, `view:cache` bila `RUN_OPTIMIZE=true`.
8. `chown` ulang `bootstrap/cache`.
9. Self-check: `APP_KEY`, `Cache` (put/get + driver efektif), `Database` (PDO).

---

## Akses aplikasi

| Jalur | URL | Catatan |
|---|---|---|
| HTTPS domain | `https://attd.kovcc.web.id` | Sertifikat Let's Encrypt otomatis |
| HTTP langsung | `http://IP_VPS:8101` | Entrypoint Traefik `attendapp-http` |
| Dockge HTTPS | `https://dockge.kovcc.web.id` | Login admin Dockge |
| Dockge langsung | `http://IP_VPS:5443` | Tidak terenkripsi; utamakan HTTPS |

> Cookie session terikat ke host: login di domain tidak otomatis login di
> `IP_VPS:8101` (dan sebaliknya). Ini normal.

---
## Traefik & HTTPS otomatis

Konfigurasi:

- `traefik-docker/traefik/traefik.yml` - entrypoint `web` (:80), `websecure`
  (:443), `attendapp-http` (:8101), ACME HTTP-01, storage
  `/letsencrypt/acme.json`.
- `traefik-docker/traefik/dynamic.yml` - router & service per domain:
  - `attd.kovcc.web.id` -> `http://attendapp-nginx:80`
  - `dockge.kovcc.web.id` -> `http://dockge:5001`
  - `:8101` -> `http://attendapp-nginx:80`
- Sertifikat disimpan di volume Docker bernama `traefik-letsencrypt` (bukan di
  repo), jadi tidak hilang saat recreate.
- `watch: true` membuat perubahan `dynamic.yml` langsung dibaca tanpa recreate.

Target routing HARUS nama service/alias di `shared-network`. `attendapp-nginx`
adalah alias di `app-laravel-docker/docker-compose.yml`; tanpa alias itu
Traefik mengembalikan 502 ("no such host").

Prasyarat penerbitan sertifikat:

1. DNS A record sudah mengarah ke IP VPS.
2. Port 80 terbuka di firewall dan tidak dipakai proses lain di host
   (`sudo ss -tlnp | grep ':80 '`).
3. Email ACME di `traefik.yml` sudah diganti.

Cek sertifikat & log:

```bash
docker compose -f traefik-docker/docker-compose.yml logs --tail=60 traefik | grep -i acme
curl -I https://attd.kovcc.web.id
curl -I https://dockge.kovcc.web.id
```

### Gagal terbit karena DNS belum benar -> retry

Traefik sebenarnya otomatis mencoba ulang, tetapi percobaan berikutnya memakai
backoff dan bisa lama. Kalau DNS baru diperbaiki, percepat dengan restart:

```bash
# 1) Pastikan DNS SUDAH benar untuk KEDUA domain (harus keluar IP VPS baru)
dig +short attd.kovcc.web.id @1.1.1.1
dig +short dockge.kovcc.web.id @1.1.1.1
curl -4 ifconfig.me          # bandingkan dengan IP di atas

# 2) Pastikan port 80 sudah mengarah ke Traefik VPS baru
curl -sI http://attd.kovcc.web.id/ | head -3
#    harus 308 redirect ke https (Traefik), BUKAN halaman nginx server lama

# 3) Restart Traefik supaya ACME langsung retry
cd ~/projects/docker-ecosystem/traefik-docker
docker compose restart traefik
docker compose logs -f traefik
```

Tunggu baris log `Certificate obtained` / tidak ada lagi `ERR Unable to obtain`.
Jangan restart berulang-ulang sebelum DNS benar: Let's Encrypt membatasi
**5 kegagalan validasi per hostname per jam**. Satu-dua kegagalan aman.
Kalau `dockge.kovcc.web.id` masih `NXDOMAIN`, perbaiki A record dulu (Name
harus `dockge`, bukan `dockge.kovcc.web.id`) dan tunggu propagasi.

Menambah aplikasi lain (mis. ITHelper) cukup menambah router + service di
`dynamic.yml` dengan target alias container aplikasi (`ithelper-nginx:80`),
lalu pastikan container aplikasi berada di `shared-network`.

## Dockge (pengganti Portainer)

- Port host **5443** diteruskan ke port container 5001.
- `/var/run/docker.sock` di-mount agar Dockge bisa mengelola container.
- Folder stack: default `/home/user/projects/docker-ecosystem` di host **dan** di
  container (path harus sama; Dockge mewajibkan ini agar path relatif stack
  benar). Karena `docker-compose.yml` didukung Dockge, semua subfolder stack
  (`app-laravel-docker`, `db-postgres-docker`, `traefik-docker`, `dockge-docker`,
  `imon-docker`, `ithelper-docker`) terdeteksi sebagai managed stack: bisa
  start/stop/restart, buka console per service (`docker compose exec`), dan
  lihat log (`docker compose logs`).
- Data user/riwayat: `dockge-docker/data/` (di-gitignore).
- Dockge tetap berbasis compose: container standalone dan manajemen
  network/volume/image penuh tidak tersedia (pakai CLI bila perlu).

```bash
cd ~/projects/docker-ecosystem/dockge-docker
mkdir -p data
docker compose up -d --force-recreate   # wajib setelah mengubah path/config
```

Setelah container jalan, buka Dockge dan klik **Scan Stacks Folder** bila stack
belum muncul. Bila repo tidak di `/home/user/projects/docker-ecosystem`, set
`DOCKGE_STACKS_PATH` ke path absolut repo (harus sama di host dan container)
lalu `docker compose up -d --force-recreate`.

> **Jangan klik Delete pada stack repo** - Dockge menjalankan `docker compose
> down` lalu menghapus folder stack secara rekursif. Gunakan **Stop** atau CLI.
> Jangan pula restart/update stack `dockge-docker` dari UI Dockge sendiri.

Buka `http://IP_VPS:5443` atau `https://dockge.kovcc.web.id`, buat akun admin
pertama kali. Karena Dockge setara akses root host, pakai password kuat dan
batasi firewall bila perlu. Detail: `dockge-docker/README.md`.

## Migrasi dari VPS lama (6 GB)

### PostgreSQL 15 -> 17

Volume `postgres-data` lama **tidak kompatibel** dengan image PG17. Pilih salah
satu:

**A. VPS baru (disarankan) - restore dari dump**

Di VPS lama:

```bash
docker exec postgres-db pg_dump -U postgres -Fc attendapp > attendapp.dump
scp attendapp.dump user@IP_VPS_BARU:/home/user/
```

Di VPS baru (setelah stack db berjalan):

```bash
docker cp /home/user/attendapp.dump postgres-db:/tmp/attendapp.dump
docker exec postgres-db psql -U postgres -c 'CREATE DATABASE attendapp OWNER attendapp;' 2>/dev/null || true
docker exec postgres-db pg_restore -U postgres -d attendapp --no-owner --role=attendapp /tmp/attendapp.dump
docker exec postgres-db psql -U postgres -d attendapp -c '\dt' | head
```

**B. Upgrade in-place volume lama (PG15 -> PG17)**

Gunakan `pg_dumpall`/`pg_restore` atau `pg_upgrade`; jangan hanya mengganti tag
image pada volume lama (PostgreSQL akan menolak start karena format data beda).
Cara paling aman: dump logis dari container PG15, hapus volume lama, jalankan
PG17, restore.

### Sertifikat SSL

Tidak perlu memindah certbot lama. Di VPS baru, Traefik menerbitkan sertifikat
baru otomatis setelah DNS A record `attd` & `dockge` mengarah ke IP VPS baru.
Cukup ubah **IP pada A record di IDwebhost**, tunggu propagasi, lalu pastikan
port 80 bisa dijangkau Let's Encrypt.

### Redis

Tidak ada migrasi data Redis yang diperlukan: session & cache lama memang
bersifat sementara, dan aplikasi sekarang memakai driver `file`. Pastikan
`.env.docker` aplikasi berisi `CACHE_DRIVER=file` dan `SESSION_DRIVER=file`.

---
## Deploy manual (repo ini tanpa CI/CD)

Repo `docker-ecosystem` sengaja tidak memakai GitHub Actions. Perubahan infra
jarang terjadi; `git pull` + recreate container lebih mudah diaudit.

```bash
ssh user@IP_VPS
cd ~/projects/docker-ecosystem
git status --short
git pull --ff-only origin main
```

Recreate hanya service yang berubah:

| Yang berubah | Perintah |
|---|---|
| `traefik-docker/traefik/*.yml` | `cd traefik-docker && docker compose up -d --force-recreate` (atau tunggu `watch`) |
| `traefik-docker/docker-compose.yml` | `cd traefik-docker && docker compose up -d` |
| `dockge-docker/**` | `cd dockge-docker && docker compose up -d --force-recreate` |
| `app-laravel-docker/{Dockerfile,entrypoint.sh,php/**,nginx/**}` | `cd app-laravel-docker && docker compose up -d --build --force-recreate app laravel-nginx` |
| `app-laravel-docker/.env.docker` | `cd app-laravel-docker && docker compose up -d --force-recreate app` |
| `db-postgres-docker/.env.docker` | `cd db-postgres-docker && docker compose up -d` (catatan: initdb/tuning hanya saat volume baru) |
| `tools/*.sh`, `README.md` | tidak perlu recreate |

Jebakan "sudah git pull tapi tidak berubah":

1. **nginx** hanya memuat ulang config saat recreate/reload container.
2. **PHP OPcache** (`opcache.validate_timestamps=0`) tidak membaca file baru
   sampai container `app` di-recreate.
3. **`.env.docker`** dibaca saat container start -> wajib recreate.
4. **`app` butuh waktu menyala** (tunggu PostgreSQL, migrate, optimize) ->
   502 sementara adalah normal.

Verifikasi setelah deploy:

```bash
curl -sI https://attd.kovcc.web.id/login | head -1
curl -sI http://IP_VPS:8101/login | head -1
docker ps --format '{{.Names}}\t{{.Status}}'
```

### CI/CD aplikasi (`attendapp`, repo terpisah)

Workflow `.github/workflows/deploy.yml` di repo aplikasi: test (lint + PHPUnit),
lalu `git pull` di repo aplikasi + `docker restart attendapp-app`. Tidak menyentuh
repo infra. Secret yang dipakai: `VPS_HOST`, `VPS_USER`, `VPS_SSH_KEY`,
`VPS_PORT`, `VPS_APP_PATH`. Lihat komentar di file workflow untuk detail.

> Baris `REDIS_*` dan ekstensi `redis` sudah dihapus dari workflow & config.

## pgAdmin 4 lewat SSH tunnel

Port 5432 hanya di-bind ke `127.0.0.1` di VPS. Di pgAdmin:

- **Connection -> Host**: `127.0.0.1`, **Port**: `5432`
- **SSH Tunnel**: aktif, Tunnel host = `IP_VPS`, port `22`, user SSH VPS
- Maintenance database: `attendapp`, user `postgres`, password DB

Atau tunnel manual:

```bash
ssh -N -L 5432:127.0.0.1:5432 user@IP_VPS
# lalu di pgAdmin: Host 127.0.0.1, Port 5432, tanpa SSH tunnel
```

Verifikasi cepat di VPS:

```bash
sudo ss -tlnp | grep 5432
docker exec postgres-db psql -U postgres -d attendapp -c '\dt'
```

> Jangan pernah memakai `ports: "5432:5432"` tanpa `127.0.0.1:`.

## Tools

Jalankan dari root repo `docker-ecosystem`:

| Skrip | Fungsi |
|---|---|
| `bash tools/diagnose.sh` | Diagnosa stack (container, port, network, Traefik config, nginx, log) |
| `bash tools/why-500.sh` | Cari penyebab error 500 (log Laravel, APP_KEY, cache file, DB, env) |
| `bash tools/app-health.sh` | Cek kesehatan container, HTTP, domain HTTPS, koneksi DB |
| `bash tools/perf-check.sh` | Ukur RAM/swap, gzip, TTFB, cache Laravel, OPcache, tuning PG |
| `bash tools/dns-check.sh <domain>` | Cek A record & status resolver publik |
| `bash tools/reset-stack.sh` | Bersihkan container sisa lalu recreate Traefik + aplikasi |
| `bash tools/fix-buildkit.sh` | Perbaiki cache BuildKit yang rusak saat build |

Skrip certbot lama (`enable-https.sh`, `renew-https.sh`) sudah dihapus karena
Traefik mengurus penerbitan & perpanjangan sertifikat otomatis.

## Cheatsheet pemeliharaan

```bash
docker ps -a
docker stats --no-stream

cd ~/projects/docker-ecosystem
(cd traefik-docker && docker compose logs -f traefik)
(cd dockge-docker && docker compose logs -f dockge)
(cd app-laravel-docker && docker compose logs -f app)

(cd app-laravel-docker && docker compose exec app sh)
(cd app-laravel-docker && docker compose exec app php artisan migrate --force)
(cd app-laravel-docker && docker compose exec app php artisan config:clear)
(cd app-laravel-docker && docker compose up -d --build app laravel-nginx)

docker image prune -f
docker system df
free -h
```
## Troubleshooting

| Gejala | Sebab / solusi |
|---|---|
| `network shared-network not found` | Network belum dibuat: `docker network create shared-network` lalu `docker compose up -d` ulang. |
| Traefik 404 untuk domain | `Host(...)` di `dynamic.yml` salah atau typo domain. Cek `docker compose logs traefik`. |
| Traefik 502 | Target (`attendapp-nginx`, `dockge`) mati atau alias network salah. Cek `docker network inspect shared-network`; pastikan `attendapp-nginx` ada. |
| Sertifikat tidak terbit (`acme` error) | DNS belum mengarah ke VPS, port 80 tertutup, atau email ACME belum diganti. Cek `dig +short attd.kovcc.web.id` & `dig +short dockge.kovcc.web.id` (harus IP VPS baru), lalu `docker compose restart traefik` agar ACME retry. Lihat bagian *Gagal terbit karena DNS belum benar -> retry*. |
| `NXDOMAIN` untuk `dockge.kovcc.web.id` | A record belum ada/belum propagasi, atau Name di IDwebhost diisi `dockge.kovcc.web.id` (harus `dockge`). Perbaiki, tunggu, cek `dig`, lalu restart Traefik. |
| Dockge: "This stack is not managed by Dockge" / tidak ada tombol aksi | Pastikan container Dockge sudah di-recreate (`docker inspect dockge` harus menunjukkan mount `/home/user/projects/docker-ecosystem` ke path yang sama), `DOCKGE_STACKS_PATH` menunjuk root repo, lalu klik **Scan Stacks Folder**. Lihat `dockge-docker/README.md`. |
| Dockge Delete menghapus folder stack | Tombol Delete menjalankan `docker compose down --remove-orphans` lalu `rm -rf` folder stack. Jangan pakai Delete untuk stack yang dikelola git; gunakan Stop atau CLI. |
| `http://IP_VPS:8101` redirect ke HTTPS / rusak | `APP_FORCE_HTTPS` jangan `true`; biarkan `false` agar jalur http tetap benar. |
| `403`/`502` setelah recreate | `app` masih booting (entrypoint migrate/optimize). Tunggu, lihat `docker compose logs -f app`. |
| `mkdir ... Permission denied` | Entrypoint sudah `chown`; bila manual: `sudo chown -R www-data:www-data storage bootstrap/cache` di `~/projects/attendapp`. |
| `Composer could not find composer.json` | `LARAVEL_APP_PATH` salah. Default harus `../../attendapp` (sibling repo). |
| `No application encryption key` | `APP_KEY` kosong/tidak valid di `app-laravel-docker/.env.docker`; buat `php artisan key:generate --show`, lalu recreate `app`. |
| Error 500 setelah ganti `.env.docker` | Cache basi/OPcache. Entrypoint menghapus cache saat start; recreate: `docker compose up -d --force-recreate app`. |
| RAM penuh / OOM / lambat berat | Cek `free -h` & `docker stats`. Pastikan swap 2 GB aktif, `POSTGRES_TUNING=small`, dan tidak ada container Redis lama. |
| `npm`/`composer` killed saat build | RAM habis: tambah swap, atau build ulang saat aplikasi lain berhenti: `docker compose stop app laravel-nginx`. |
| Dockge tidak bisa dibuka di :5443 | Container belum jalan atau port belum dibuka: `sudo ufw allow 5443/tcp`; cek `docker compose logs dockge`. |
| Build error `snapshot ... does not exist` | Cache BuildKit rusak: `bash tools/fix-buildkit.sh` lalu build ulang. |
| pgAdmin `server closed the connection unexpectedly` | SSH tunnel tidak aktif atau port belum di-bind ke `127.0.0.1`; cek `ss -tlnp \| grep 5432`. |
| `could not translate host name "postgres-db"` | Connection Host di pgAdmin harus `127.0.0.1`, bukan nama container. |
| Port 80 sudah dipakai | Apache/nginx di host aktif: `sudo systemctl stop apache2 nginx` (atau disable). |

## Catatan keamanan & perawatan

- **Ganti password default** (`POSTGRES_PASSWORD`, `DB_PASSWORD`) dan `APP_KEY`
  sebelum online. `.env.docker` ikut ter-commit; bila repo publik, pertimbangkan
  memindahkan rahasia ke file yang di-gitignore.
- **PostgreSQL** hanya `127.0.0.1:5432`; akses eksternal wajib SSH tunnel.
- **Dockge** memegang Docker socket (setara root host). Pakai password kuat,
  dan bila memungkinkan batasi port 5443 ke IP Anda di UFW.
- **Tuning RAM:** `db-postgres-docker/postgres/conf.d/shared-buffer.sql` dan
  `POSTGRES_TUNING=small` dioptimalkan untuk 2 GB. Jangan set `medium`/`large`
  di VPS ini.
- **Swap:** 2 GB file swap harus tetap aktif setelah reboot (cek `/etc/fstab`
  dan `swapon --show`).
- **Sertifikat:** tersimpan di volume `traefik-letsencrypt`; backup volume ini
  bila ingin pindah server tanpa menunggu ACME lagi (sebenarnya tidak wajib,
  Traefik bisa menerbitkan ulang).
