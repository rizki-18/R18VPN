# R18VPN

Aplikasi tunneling Android untuk SSH, Xray, dan SlowDNS dalam satu aplikasi. Config awal kosong — isi dengan akun dan config kamu sendiri.

**Versi terbaru: v1.6.57 (build 105)** — **Unduh:** [GitHub Releases](https://github.com/rizki-18/R18VPN/releases) — selalu ambil APK dari halaman rilis ini.

## Fitur

- **SSH** port 80 (Payload + Bug/Proxy + SNI, payload WebSocket dan Enhanced) dan port 443 (SNI saja). Kolom SNI bisa diisi bug, host domain langsung, `[host]`, atau `[bug]`.
- **Xray** VMess / VLESS / Trojan (WS, TCP, gRPC, HTTPUpgrade, XHTTP; TLS dan non-TLS), impor dari link, bisa diedit per jenis. Port 80 ada kolom Payload seperti SSH, lengkap bug/proxy dan SNI. Mux aktif, FakeDNS + DNS cache, MTU bawaan 1280, domain .id langsung dan Block QUIC (ada sakelarnya di Settings) — ketiganya di jalur Xray.
- **Folder config**: config bisa dikelompokkan dalam tab folder, misalnya SSH, Xray, dan Edukasi; tekan lama config untuk memindahkannya ke folder lain.
- **Tools Uji Bug**: testing bug dalam jumlah masal dengan ceklis Payload Custom, WS, WS Enhanced, WS Enhanced+Split, dan SNI; bug hidup bila banner SSH keluar.
- **Subdomain Finder**: cari subdomain dari domain utama, semua yang punya IP ditampilkan lengkap dengan angka responnya, bisa dikirim ke Tools Uji Bug.
- Impor/Expor config lewat file (`.r18`, tersimpan di `Download/R18VPN`) dan clipboard, dengan pilihan **Lock** (terenkripsi dan bertanda tangan digital pembuatnya, tidak bisa dilihat/diedit, masa aktif diatur pembuat, config expired atau diubah isinya tidak bisa dipakai/diimpor) atau **Unlock**.
- Tes Ping semua config di jalur aslinya, Per-app Proxy, notifikasi status dengan tombol Putuskan, uji kecepatan, tema warna, catatan per config.
- Sub-status alasan reconnect/berhenti di bawah header dan di notifikasi (mis. jaringan berubah, server tidak menjawab, akun ditolak atau expired) dengan hitung mundur jeda reconnect; tampil sama untuk config Lock dan Unlock, isi config Lock tetap tersembunyi di log.
- Tampilan rapi: menu samping tanpa kolom dengan simbol yang jelas, editor config ringkas bertahap (kolom penting di atas, lanjutan dilipat), log berwarna, dan animasi halus.
- Log otomatis mulai lagi sesudah 50 baris; jarak baris kosong di banner server dipertahankan, warna `(ms)` mengikuti hasil ping, log config terkunci tampil bersih tanpa titik-titik, dan akun SSH salah/expired langsung berhenti dengan pesan jelas lalu Disconnected. Respon server dan link banner tampil utuh, isi config terkunci tetap tersembunyi, dan baris Sending Payload log terkunci tampil tanpa titik dua tertinggal, dan link banner tampil utuh dengan garis miring dua.
- DNS bawaan berotasi otomatis (1.1.1.1, 1.0.0.1, 8.8.8.8, 8.8.4.4) bila DNS utama mati atau lambat; isi manual di Settings tetap dihormati. Ada juga sakelar TCP No Delay dan bantuan contoh pengisian di editor config (isi bantuan tampil penuh dalam bahasa Inggris saat mode Inggris dipilih).
- VPN berjalan IPv4 saja: IPv6 tidak diumumkan ke HP, jadi Chrome langsung memakai IPv4 dan situs seperti GitHub dan Google termuat utuh, tidak menggantung di jalur IPv6 yang tidak terjangkau.
- Kartu status di atas log: nama config, durasi terhubung, ping terakhir, grafik kecepatan, laju dan total Unduh/Unggah. Log bisa difilter (Semua/Lolos/Awas/Gagal), dicari, dan ukuran fontnya diatur di Settings.
- **DNS Tester**: uji kecepatan resolver DNS dan pakai yang tercepat ke Settings. **Cek Host & Port**: resolusi IP plus uji TCP dan TLS/SNI. Bug hidup tercepat dari Tools Uji Bug dan hasil Payload Gen bisa langsung jadi config baru. What's my IP menampilkan ISP/kota/negara dan peringatan bila IP tunnel sama dengan IP asli.
- **Auto SlowDNS**: editor SlowDNS punya mode Otomatis/Manual; mode Otomatis memilih sumber resolver Keduanya/DNS Provider/Publik dan memindai resolver+qtype tercepat tiap connect, dengan log penjelasan bila gagal. Mesin dipilih dari panjang key: 48 karakter hex memakai mesin R18 (qtype TXT/DHCID/AAAA), 64 karakter hex memakai mesin umum dnstt standar (qtype TXT). Akun app-lock yang mengubah handshake dnstt tidak didukung.
- **Tes UDP asli** sesudah terhubung: paket UDP sungguhan dikirim lewat tunnel dan hasilnya tampil satu baris di log, lolos beserta ms-nya atau gagal; gagal tes tidak memutus koneksi.
- **IP endpoint manual** di editor SSH dan Xray: kosong berarti memakai Host seperti biasa; terisi IP server, aplikasi mendial IP itu lebih dulu sementara SNI dan header host tetap nama domain, berguna saat domain sulit dijangkau.
- **Health score** ringkas di daftar config ("Sehat N", atau "Sehat -" bila belum ada data), dari riwayat berhasil/gagal connect dan ping terakhir.
- **FakeDNS (SSH/SlowDNS)** dengan sakelar di Settings, bawaan mati: pertanyaan DNS dijawab lokal dengan alamat samaran dan nama aslinya diselesaikan server, jadi DNS tidak bolak-balik lewat tunnel. Matikan sakelarnya untuk aplikasi yang butuh IP asli.
- Cek update otomatis dari GitHub Releases, Bagikan Aplikasi, dan Lapor Bug.
- Backup & Restore config terenkripsi password.
- Kolom berdefault boleh dikosongkan dan kosong berarti bawaan, dengan teks bayangan menunjukkan nilainya: DNS, URL dan interval HTTP Ping, MTU 1280, Port DNS 53, UDPGW Port 7300, dan ukuran font log 11.
- Editor SlowDNS punya kolom Port DNS (bawaan 53; port khusus wajib mode Manual dengan IP server tujuan), tanda mata untuk melihat/menyalin Key SlowDNS dan semua kolom password, dan badge versi menampilkan nomor build.
- Perbaikan menyeluruh v1.6.49: ganti config tanpa celah trafik di luar VPN, ShareNet wajib password, SOCKS lokal ber-token per sesi, masking log Lock lebih rapat, istilah dan Pengaturan berkelompok yang rapi, Subdomain Finder berbatas dan bisa dibatalkan.

## Cara install

1. Unduh `R18VPN.apk` dari [Releases](https://github.com/rizki-18/R18VPN/releases).
2. Install APK-nya (izinkan install dari sumber ini bila diminta). Syarat: Android 8 atau lebih baru, prosesor arm64.
3. Buka aplikasi, tambah config lewat tanda **+** (Import Manual/File/Clipboard), lalu **CONNECT** dan izinkan VPN.

Update berikutnya cukup install APK baru menimpa yang lama; config tersimpan tidak hilang. Aplikasi memberi tahu bila ada versi baru.

## Kredit inti

- Xray-core (MPL-2.0)
- dnstt (CC0)
- hev-socks5-tunnel
- sshj

## Catatan

Aplikasi ini alat tunneling; akun, server, dan bug adalah tanggung jawab pemakai. Dilarang memakai untuk hacking, carding, DDoS, spam, penipuan, torrent, mining, dan konten 18+.

Info akun dan aturan: https://r18vpn.eu.cc

R18VPN by Rizki18
