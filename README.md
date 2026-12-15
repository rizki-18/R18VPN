# R18VPN

Aplikasi tunneling Android untuk SSH, Xray, dan SlowDNS dalam satu
aplikasi. Config awal kosong — isi dengan akun dan config kamu sendiri.

**Unduh:** [GitHub Releases](https://github.com/rizki-18/R18VPN/releases)
— selalu ambil APK dari halaman rilis ini.

## Fitur

- **SSH** port 80 (Payload + Bug/Proxy + SNI, payload WebSocket dan
  Enhanced) dan port 443 (SNI saja).
- **Xray** VMess / VLESS / Trojan (WS, TCP, gRPC; TLS dan non-TLS),
  impor dari link, bisa diedit per jenis.
- **SlowDNS** (dnstt): NS, kunci publik server, resolver otomatis
  atau manual.
- Import/Expor config lewat file (`.r18`, tersimpan di
  `Download/R18VPN`) dan clipboard, dengan pilihan **Lock**
  (terenkripsi, tidak bisa dilihat/diedit, masa aktif diatur pembuat,
  config expired tidak bisa dipakai/diimpor) atau **Unlock**.
- Tes Ping semua config di jalur aslinya, Per-app Proxy, notifikasi
  status dengan tombol Putuskan, uji kecepatan, tema warna, catatan
  per config.
- Host to IP, Host Checker, What's my IP, Payload Gen
  (WebSocket, Enhanced, WebSocket+Enhanced, dan versi split).
- Cek update otomatis dari GitHub Releases.
- Backup & Restore config terenkripsi password.

## Cara install

1. Unduh `R18VPN.apk` dari
   [Releases](https://github.com/rizki-18/R18VPN/releases).
2. Install APK-nya (izinkan install dari sumber ini bila diminta).
   Syarat: Android 8 atau lebih baru, prosesor arm64.
3. Buka aplikasi, tambah config lewat tanda **+**
   (Import Manual/File/Clipboard), lalu **CONNECT** dan izinkan VPN.

Update berikutnya cukup install APK baru menimpa yang lama; config
tersimpan tidak hilang. Aplikasi memberi tahu bila ada versi baru.

## Kredit inti

- [Xray-core](https://github.com/XTLS/Xray-core) (MPL-2.0)
- [dnstt](https://www.bamsoftware.com/software/dnstt/)
- [hev-socks5-tunnel](https://github.com/heiher/hev-socks5-tunnel)
- [sshj](https://github.com/hierynomus/sshj)

## Catatan

Aplikasi ini alat tunneling; akun, server, dan bug adalah tanggung
jawab pemakai. Dilarang memakai untuk hacking, carding, DDoS, spam,
penipuan, torrent, mining, dan konten 18+.

Info akun dan aturan: https://r18vpn.eu.cc

R18VPN by Rizki18
