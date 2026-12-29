# R18VPN

Aplikasi tunneling Android untuk SSH, Xray, dan SlowDNS dalam satu aplikasi. Config awal kosong — isi dengan akun dan config kamu sendiri.

**Versi terbaru: v1.6.66 (build 114)** — **Unduh:** [R18VPN v1.6.66](https://github.com/rizki-18/R18VPN/releases/tag/v1.6.66) — selalu ambil APK (`R18VPN.apk`) dari halaman [GitHub Releases](https://github.com/rizki-18/R18VPN/releases) ini.

SHA-256 `R18VPN.apk` v1.6.66: `37399f8394392c0b4dac035e92d7d5972576348c0b090a613d6bca2f6c182ef8`

Sidik jari SHA-256 sertifikat penandatangan: `45:36:B7:2F:B6:EF:21:8F:E9:BF:A7:99:73:05:25:35:72:B3:19:BF:75:DE:B1:26:E8:8B:68:8D:31:6C:76:45`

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
- Kartu status di atas log: nama config, durasi terhubung, ping terakhir, grafik kecepatan, laju dan total Unduh/Unggah. Ukuran font log diatur di Settings.
- **Log ramah + Salin ringkasan log**: ringkasan bahasa sederhana (mis. terhubung via qtype apa, resolver mana, ping berapa; atau gejala gagal/putus beserta saran singkat) tampil di kartu status. Tombol Salin ringkasan log menyalin versi, mesin, Query, resolver, hasil probe, gejala, dan saran — tanpa key, kata sandi, username, dan log mentah — siap dibagikan saat minta bantuan.
- **DNS Tester**: uji kecepatan resolver DNS dan pakai yang tercepat ke Settings. **Cek Host & Port**: resolusi IP plus uji TCP dan TLS/SNI. Bug hidup tercepat dari Tools Uji Bug dan hasil Payload Gen bisa langsung jadi config baru. What's my IP menampilkan ISP/kota/negara dan peringatan bila IP tunnel sama dengan IP asli.
- **SlowDNS dua mesin, satu daftar Query**: mesin dipilih dari panjang key (48 karakter hex = mesin R18, 64 karakter hex = mesin umum dnstt). Sejak v1.6.63 kedua mesin memakai daftar Query yang sama — Auto, TXT, DHCID, AAAA, NULL, NS, CNAME, MX, SRV, A — jadi mesin umum tidak lagi hanya TXT. Editor SlowDNS punya kolom **Resolver** (kosong = default provider+publik, `provider`/`public` = sumber itu saja, atau isi IP resolver sendiri) dan kolom **Query**; Auto memindai resolver+qtype tercepat tiap connect. Akun app-lock yang mengubah handshake dnstt tidak didukung.
- **SlowDNS R18 jauh lebih cepat** (mesin v4.2–v4.6): DHCID kini dipakai otomatis dan diutamakan, poll downstream paralel, jawaban downstream ember besar sampai ±1100 byte dengan fallback otomatis ke ukuran lama bila jaringan memotong, dan ping jauh lebih rendah. **Penting:** server SlowDNS terbaru (qtype gabungan) membutuhkan aplikasi **v1.6.63 atau lebih baru**; sebaliknya qtype baru dan ember besar membutuhkan server pasangan terbaru (SlowDNS v4.6, terpasang lewat installer/upgrade SlowDNS atau upgrade Autoscript-vps) — tanpa itu aplikasi turun otomatis ke qtype/ukuran yang dijawab server. Khusus mesin R18, aplikasi dan server sebaiknya naik bersamaan; config lama (key dan domain) tetap berlaku.
- **Tes UDP asli** sesudah terhubung: paket UDP sungguhan dikirim lewat tunnel dan hasilnya tampil satu baris di log, lolos beserta ms-nya atau gagal; gagal tes tidak memutus koneksi.
- **IP endpoint manual** di editor SSH dan Xray: kosong berarti memakai Host seperti biasa; terisi IP server, aplikasi mendial IP itu lebih dulu sementara SNI dan header host tetap nama domain, berguna saat domain sulit dijangkau.
- **Health score** ringkas di daftar config ("Sehat N", atau "Sehat -" bila belum ada data), dari riwayat berhasil/gagal connect dan ping terakhir.
- **FakeDNS (SSH/SlowDNS)** dengan sakelar di Settings, bawaan mati: pertanyaan DNS dijawab lokal dengan alamat samaran dan nama aslinya diselesaikan server, jadi DNS tidak bolak-balik lewat tunnel. Matikan sakelarnya untuk aplikasi yang butuh IP asli.
- Cek update otomatis dari GitHub Releases dengan kartu pemberitahuan mengambang di halaman utama (ketuk untuk catatan rilis dan unduh, **Nanti** menunda sampai besok, tombol silang menyembunyikan sampai ada versi lebih baru), Bagikan Aplikasi, dan Lapor Bug. Logo aplikasi adaptive icon mengikuti bentuk launcher (lingkaran/squircle).
- Backup & Restore config terenkripsi password.
- Kolom berdefault boleh dikosongkan dan kosong berarti bawaan, dengan teks bayangan menunjukkan nilainya: DNS, URL dan interval HTTP Ping, MTU 1280, Port DNS 53, UDPGW Port 7300, dan ukuran font log 11.
- Editor SlowDNS punya kolom Port DNS (bawaan 53; port khusus wajib mode Manual dengan IP server tujuan), tanda mata untuk melihat/menyalin Key SlowDNS dan semua kolom password, dan badge versi menampilkan nomor build.
- Perbaikan menyeluruh v1.6.49: ganti config tanpa celah trafik di luar VPN, ShareNet wajib password, SOCKS lokal ber-token per sesi, masking log Lock lebih rapat, istilah dan Pengaturan berkelompok yang rapi, Subdomain Finder berbatas dan bisa dibatalkan.

## Perubahan v1.6.58–v1.6.66

- **v1.6.66** — Sakelar Domain .id langsung (Xray) di Settings, bawaan menyala; peringatan sertifikat TLS di log jalur SSH; reconnect dibatasi lima kali gagal berturut-turut lalu berhenti sendiri.

- **v1.6.65** — Perbaikan audit: ShareNet mode SOCKS berfungsi lagi, password ShareNet dan akun Uji Bug tersimpan terenkripsi, DNS Tester memverifikasi jawaban resolver, Cek Host & Port menampilkan masa berlaku sertifikat, Subdomain Finder memakai index Common Crawl terbaru, What's my IP lewat HTTPS.

- **v1.6.64** — Log ramah: ringkasan bahasa manusia di kartu status, tombol Salin ringkasan log (tanpa key/sandi/username), halaman Log lebih lega.
- **v1.6.63** — Query SlowDNS gabungan: satu daftar Auto/TXT/DHCID/AAAA/NULL/NS/CNAME/MX/SRV/A untuk kedua mesin (R18 dan dnstt), scanner memprobe semua qtype dan memilih yang hidup, log probe ringkas satu baris. Server SlowDNS terbaru membutuhkan aplikasi versi ini atau lebih baru.
- **v1.6.62** — Form SlowDNS baru (kolom Resolver + Query) dan SlowDNS R18 ember besar: jawaban downstream sampai ±1100 byte, fallback otomatis ke ukuran lama.
- **v1.6.61** — SlowDNS R18 v4.3 jauh lebih cepat, ping jauh lebih rendah: DHCID otomatis dan diutamakan, poll downstream paralel 4x, antrean dibatasi agar ping tidak membengkak saat transfer.
- **v1.6.60** — Perbaikan SlowDNS R18 v4.2: record AAAA berindeks (tidak rusak oleh resolver yang mengacak urutan) dan sesi probe tidak lagi memenuhi batas koneksi Dropbear server.
- **v1.6.59** — Mesin SlowDNS R18 naik generasi (v4.1): polling downstream agresif, jendela upstream berbasis RTT, cache scanner persisten. Khusus mesin R18 aplikasi dan server harus naik bersamaan.
- **v1.6.58** — Pemolesan tampilan (tipografi, warna, spasi konsisten di semua halaman), kartu pemberitahuan update mengambang, logo adaptive icon baru.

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

Lisensi: R18VPN adalah perangkat lunak proprietary (All Rights Reserved) — APK rilis resmi boleh dipakai apa adanya untuk keperluan pribadi; lihat [LICENSE](LICENSE).

R18VPN by Rizki18
