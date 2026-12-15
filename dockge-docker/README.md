# Dockge (pengganti Portainer)

GUI manajemen Docker yang jauh lebih ringan dari Portainer (penting untuk VPS
2 GB RAM). Image `louislam/dockge:1`.

## Akses

| Jalur | URL | Keterangan |
|---|---|---|
| Langsung (HTTP) | `http://IP_PUBLIK:5443` | Port host 5443 -> port container 5001 |
| Subdomain (HTTPS) | `https://dockge.kovcc.web.id` | Lewat Traefik (`traefik/dynamic.yml`) |

Saat pertama dibuka, Dockge meminta membuat akun admin (username + password).
Akun & riwayat tersimpan di `./data/` (tidak ikut git).

## Volume & folder

| Host | Container | Fungsi |
|---|---|---|
| `/var/run/docker.sock` | `/var/run/docker.sock` | Wajib untuk mengelola container |
| `./data` | `/app/data` | Database user/setting Dockge |
| `/home/user/projects/stacks` (default) | `/opt/stacks` | Folder compose stack yang dikelola dari UI |

Ubah path stack lewat variabel `DOCKGE_STACKS_PATH` (dan port lewat
`DOCKGE_PORT`) bila perlu:

```bash
cd ~/projects/docker-ecosystem/dockge-docker
DOCKGE_PORT=5443 DOCKGE_STACKS_PATH=/home/user/projects/stacks docker compose up -d
```

## Menjalankan

```bash
cd ~/projects/docker-ecosystem/dockge-docker
mkdir -p data /home/user/projects/stacks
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
