# BoxLite Sandbox — workflow tim

Menjalankan skrip di dalam micro-VM terisolasi perangkat keras (BoxLite) di runner
GitHub Actions. Jaringan keluar **dimatikan total secara bawaan** (antarmuka jaringan
tamu tidak dibuat); bila `allow_net` diisi, hanya host di daftar itu yang boleh
dihubungi. Tidak ada rahasia yang diteruskan ke dalam box.

## Gerbang otorisasi (wajib)

Hanya untuk pekerjaan yang diotorisasi Tuan Muda: aset sendiri, program bounty resmi
berscope, repo/kit sendiri, fixture lokal. Uji keamanan dinamis tetap butuh persetujuan
eksplisit per target (gerbang bughunter) dan gerbang Sebastian. Workflow ini tidak
mengubah aturan itu — ia hanya menyediakan tempat eksekusi yang aman.

## Cara pakai

```bash
gh workflow run boxlite-sandbox -R riodiko26-ui/openhands-codespace \
  -f image="python:slim" \
  -f skrip="python3 -c \"print('halo')\"" \
  -f allow_net="" \
  -f timeout_detik="300"
gh run watch -R riodiko26-ui/openhands-codespace
```

- `image`: image OCI apa pun (mis. `alpine:latest`, `node:alpine`, `python:slim`).
- `skrip`: skrip shell multi-baris; dijalankan dengan `sh` di dalam box.
- `allow_net`: daftar host egress pisah koma, mis. `github.com,example.com`.
  Kosong = tidak ada jaringan keluar sama sekali.
- Keluaran lengkap tersimpan sebagai artefak `sandbox-output` pada run.

## Batas

- Runner bersifat sekali pakai: berkas di dalam box hilang sesudah run selesai
  (unduh artefak bila perlu disimpan).
- Batas waktu job 20 menit; `timeout_detik` mengatur eksekusi skrip di dalam box.
- Kuota Actions repo privat: 2.000 menit/bulan — satu run sandbox ±1 menit.
- BoxLite terpasang terpaku v0.16.0 (installer memverifikasi checksum tarball).

Teruji 3 Des 2026 (run 47010687899, 47011276423, 47011442527): kernel tamu sendiri
(Linux boxlite 6.12.87), berkas persisten antar-exec, tanpa `allow_net` semua egress
gagal (mode disabled), dengan `allow_net=example.com` host itu menjawab 200 dan host
lain (pypi.org) tetap gagal. Catatan: image `python:slim` tidak punya curl — uji
jaringan pakai Python/urllib. Kebijakan egress ditetapkan saat box dibuat
(`NetworkSpec`), tidak bisa diubah sesudahnya.
