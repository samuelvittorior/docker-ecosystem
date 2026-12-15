# Traefik (reverse proxy + HTTPS otomatis)

Menggantikan folder lama `reverse-proxy-docker` (nginx + certbot). Image
`traefik:v3.5` (basis Alpine) dengan konfigurasi **provider file** sehingga
tidak perlu mengakses Docker socket.

## File

| File | Fungsi |
|---|---|
| `docker-compose.yml` | Publish port 80, 443, 8101 + volume sertifikat |
| `traefik/traefik.yml` | Konfigurasi statis: entrypoint, ACME HTTP-01, log |
| `traefik/dynamic.yml` | Router, middleware, service (routing per domain) |

## Cara kerja

- `:80` (`web`): redirect HTTP -> HTTPS, kecuali challenge ACME
  (`/.well-known/acme-challenge/`).
- `:443` (`websecure`): HTTPS pakai sertifikat Let's Encrypt (`certResolver:
  letsencrypt`). Sertifikat diterbitkan & diperpanjang otomatis.
- `:8101` (`attendapp-http`): jalur HTTP langsung tanpa domain ke
  `http://IP_PUBLIK:8101` (diteruskan ke `attendapp-nginx:80`).

Routing ada di `traefik/dynamic.yml`:

| URL | Target |
|---|---|
| `https://attd.kovcc.web.id` | `http://attendapp-nginx:80` |
| `http://IP_PUBLIK:8101` | `http://attendapp-nginx:80` |
| `https://dockge.kovcc.web.id` | `http://dockge:5001` |

Target harus berupa **nama service / alias** di network `shared-network`
(`attendapp-nginx` adalah alias `laravel-nginx` di `app-laravel-docker`,
`dockge` adalah nama service di `dockge-docker`).

## Sebelum start

1. Ganti email ACME di `traefik/traefik.yml` (`certificatesResolvers.letsencrypt.acme.email`).
2. DNS A record `attd` dan `dockge` harus sudah mengarah ke IP VPS
   (Let's Encrypt memverifikasi via HTTP port 80).
3. Port 80 & 443 terbuka di firewall: `sudo ufw allow 80,443/tcp`.
4. Network bersama sudah ada: `docker network create shared-network`.

```bash
cd ~/projects/docker-ecosystem/traefik-docker
docker compose up -d
docker compose logs -f traefik
```

Log sukses memperlihatkan `Configuration loaded` dan baris ACME
`Certificate obtained` / `Error ...` bila DNS belum mengarah ke VPS.

## Sertifikat

`acme.json` disimpan di volume Docker bernama `traefik-letsencrypt` (mount
`/letsencrypt`), jadi tidak hilang saat container recreate dan tidak ikut git.
Traefik membuat file dengan mode 600 secara otomatis.

Cek isi volume:

```bash
docker run --rm -v traefik-letsencrypt:/data alpine ls -l /data
```

## Menambah aplikasi lain

Tambahkan router + service di `traefik/dynamic.yml`, contoh:

```yaml
# di bagian http.routers
    ithelper-secure:
      rule: "Host(`desk.kovcc.web.id`)"
      entryPoints: [websecure]
      middlewares: [compress]
      service: ithelper
      tls:
        certResolver: letsencrypt

# di bagian http.services
    ithelper:
      loadBalancer:
        servers:
          - url: "http://ithelper-nginx:80"
```

Tidak perlu recreate container: `watch: true` membuat Traefik membaca ulang
`dynamic.yml` dalam beberapa detik.

## Troubleshooting

| Gejala | Penyebab / solusi |
|---|---|
| `error: unable to obtain ACME certificate` | DNS belum mengarah ke VPS atau port 80 tertutup. Cek `dig +short attd.kovcc.web.id` dan `sudo ufw status`. |
| Sertifikat tidak terbit / `ERR Unable to obtain ACME certificate` | Biasanya DNS A record belum mengarah ke IP VPS baru saat Traefik mencoba (dulu `NXDOMAIN` atau masih IP server lama), sehingga `acme.json` menyimpan kegagalan. Perbaiki A record `attd` & `dockge`, tunggu propagasi (`dig +short ... @1.1.1.1`), lalu restart Traefik agar retry: `docker compose restart traefik`. Jika DNS sudah benar, Traefik juga akan retry otomatis. Pastikan port 80 terbuka dan mengarah ke VPS baru. |
| `404 page not found` | `Host(...)` tidak cocok atau service target tidak ditemukan di `shared-network`. Cek alias container (`docker network inspect shared-network`). |
| `502 Bad Gateway` | Target (mis. `attendapp-nginx`) mati atau nama alias salah; Traefik sendiri sehat. |
