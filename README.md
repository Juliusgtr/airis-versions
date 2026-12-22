# Papan Versi Aplikasi Airis-chan

File `versions.json` adalah papan pengumuman versi terbaru Manga-chan♪,
Unduh-chan♪, Video-chan♪, Foto-chan♪, Speed-chan♪, Awan-chan♪, dan Catat-chan♪. Tombol **Cek Update** di
Pengaturan tiap aplikasi membaca file ini, lalu tombol unduhnya membuka
folder Gofile resmi: https://gofile.io/d/TYbrkKce

APK aplikasi tetap hanya di Gofile. Repo ini hanya berisi daftar versi.

## Memperbarui papan versi

Setelah versi baru terunggah ke Gofile, jalankan helper lokal:

```text
python3 ~/workspace/custom-connectors/custom.github/bin/update_versions.py --app manga --version 1.9 --file MangaChan-v1.9.apk
```

Pilihan `--app`: `manga`, `unduh`, `video`, `foto`, `speedchan`, `awanchan`, `catatchan`.
