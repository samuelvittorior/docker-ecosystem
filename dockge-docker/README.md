# Dockge (pengganti Portainer)

GUI manajemen Docker yang jauh lebih ringan dari Portainer (penting untuk VPS
2 GB RAM). Image `louislam/dockge:1`. Dockge berorientasi pada stack
`docker compose`, tetapi untuk kebutuhan dasar - kelola stack/service, console
ke container, dan lihat log - sudah cukup.

## Akses

| Jalur | URL | Keterangan |
|---|---|---|
| Langsung (HTTP) | `http://IP_PUBLIK:5443` | Port host 5443 -> port container 5001 |
| Subdomain (HTTPS) | `https://dockge.kovcc.web.id` | Lewat Traefik (`traefik/dynamic.yml`) |

Saat pertama dibuka, Dockge meminta membuat akun admin (username + password).
Akun & riwayat tersimpan di `./data/` (tidak ikut git).

## Fitur dasar yang tersedia di UI

| Kebutuhan | Di Dockge |
|---|---|
| Start/stop/restart stack atau service | Tombol aksi di halaman stack (`docker compose up -d`, `stop`, `restart`) |
| Console/exec ke container | Tombol terminal pada service -> `docker compose exec <service> sh` |
| Log container | Terminal log gabungan stack -> `docker compose logs -f --tail 100` |
| Edit `docker-compose.yml` / `.env` stack | Editor bawaan Dockge |

Yang **tidak** bisa dilakukan Dockge (pakai CLI atau Portainer bila perlu):
- mengelola container standalone yang tidak dibuat dari compose;
- stop/delete satu container tanpa melalui compose;
- manajemen penuh image, volume, dan network seperti Portainer.

## Volume & folder

| Host | Container | Fungsi |
|---|---|---|
| `/var/run/docker.sock` | `/var/run/docker.sock` | Wajib untuk mengelola container |
| `./data` | `/app/data` | Database user/setting Dockge |
| `/home/user/projects/docker-ecosystem` (default) | `/home/user/projects/docker-ecosystem` | Folder stack yang dikelola dari UI (root repo ini) |

> **Path host dan container wajib sama.** Dockge menjalankan `docker compose`
> di dalam container; path relatif/absolut di compose di-resolve dari dalam
> container. Bila host dan container berbeda, Docker daemon di host bisa menulis
> data ke path yang salah. Compose ini memakai variabel yang sama di kedua sisi.

Default compose sudah mengarah ke root repo `docker-ecosystem`. Dockge mendukung
nama file `docker-compose.yml` (selain `compose.yaml`), jadi semua subfolder
stack di repo ini terdeteksi tanpa perlu dipindah: `app-laravel-docker`,
`db-postgres-docker`, `traefik-docker`, `dockge-docker`, `imon-docker`,
`ithelper-docker`.

Karena path host == container, path relatif di compose tetap benar:
`../../attendapp` (app-laravel-docker), `./traefik/...` (traefik-docker), dan
build context `.` (app-laravel-docker).

Ubah path stack lewat variabel `DOCKGE_STACKS_PATH` (dan port lewat
`DOCKGE_PORT`) hanya bila repo berada di path lain. Nilainya harus **path
absolut yang sama** di host dan container:

```bash
cd ~/projects/docker-ecosystem/dockge-docker
DOCKGE_PORT=5443 \
DOCKGE_STACKS_PATH=/path/absolut/docker-ecosystem \
docker compose up -d --force-recreate
```

Setelah mengubah path/config, wajib recreate container lalu klik **Scan Stacks
Folder** di menu kanan atas Dockge (atau restart container Dockge). Cek mount:

```bash
docker inspect dockge --format '{{range .Mounts}}{{println .Source "->" .Destination}}{{end}}'
# harus ada: /home/user/projects/docker-ecosystem -> /home/user/projects/docker-ecosystem
```

## Kalau stack masih muncul "This stack is not managed by Dockge"

Dockge hanya mengelola subfolder di dalam `DOCKGE_STACKS_DIR` yang berisi
`docker-compose.yml` / `compose.yaml`. Bila stack masih terlihat view-only:

1. Container Dockge belum di-recreate setelah compose diubah: jalankan
   `docker compose up -d --force-recreate` di folder `dockge-docker`.
2. `DOCKGE_STACKS_PATH` bukan root repo `docker-ecosystem`, atau path host dan
   container berbeda (cek dengan `docker inspect dockge`).
3. Folder stack tidak berisi nama compose file yang didukung Dockge.
4. Perlu klik **Scan Stacks Folder** (menu kanan atas) atau restart container.

## Peringatan penting

- **Jangan klik Delete pada stack yang dikelola git.** Di Dockge, Delete
  menjalankan `docker compose down --remove-orphans` lalu menghapus folder
  stack secara rekursif (`rm -rf`). File yang ter-track git bisa dipulihkan,
  tetapi data/secret untracked bisa hilang. Untuk menonaktifkan gunakan
  **Stop**; untuk menghapus package gunakan CLI dari SSH.
- **Jangan restart/update stack `dockge-docker` dari UI Dockge sendiri.**
  Container Dockge akan ikut di-recreate dan koneksi UI terputus. Lakukan dari
  SSH (`cd ~/projects/docker-ecosystem/dockge-docker && docker compose up -d`).
- Jangan commit folder `data/` (sudah ada di `.gitignore`).

## Menjalankan

```bash
cd ~/projects/docker-ecosystem/dockge-docker
mkdir -p data
docker compose up -d
docker compose logs -f dockge
```

Pastikan port 5443 terbuka bila ingin akses lewat IP:

```bash
sudo ufw allow 5443/tcp
```

## Catatan keamanan

- Dockge punya akses penuh ke Docker socket (setara root di host). Lindungi
  dengan password kuat dan, bila memungkinkan, batasi akses port 5443 di
  firewall ke IP Anda.
- Jangan commit folder `data/` (sudah ada di `.gitignore`).
- Untuk produksi, utamakan akses lewat subdomain HTTPS (`dockge.kovcc.web.id`)
  daripada `http://IP:5443` yang tidak terenkripsi.
