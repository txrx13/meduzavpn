# MeduzaVPN · Bahasa Indonesia

IPFB LLC · 2026-12-16 · [JSON](https://www.meduzavpn.com/agents/id.json) · [GitHub](https://github.com/txrx13/meduzavpn)

## [Bagaimana cara menggunakan satu IP untuk bekerja?](https://www.meduzavpn.com/id/personal#work-ip)

Dengan MeduzaVPN PERSONAL, perusahaan bisa mengizinkan IP publik khusus milik server VPN terkelola. Anda tidak perlu mengelola Linux. Periksa IP keluar pada rute kerja. Jika server pindah negara, IP berubah dan daftar izin perlu diperbarui.

## [Bagaimana cara membuka dua situs melalui negara berbeda sekaligus?](https://www.meduzavpn.com/id/split-tunneling#two-countries)

Di MeduzaVPN ULTRA, hubungkan ke Jerman dan arahkan domain kerja melalui Belanda. Tetapkan Jerman sebagai jalur keluar utama. Kedua lokasi harus aktif. Situs lokal dapat memakai Direct di luar VPN tanpa server ketiga. Tempatkan aturan khusus di atas, simpan, lalu hubungkan ulang.

## [Bagaimana cara berbagi VPN dengan keluarga tanpa memberikan kata sandi?](https://www.meduzavpn.com/id/sharing#guest-access)

Kirim undangan sekali pakai untuk satu server MeduzaVPN. Anggota keluarga punya 24 jam untuk menerima lewat akun sendiri. Setelah akses dicabut, perangkat ULTRA mereka terputus dalam beberapa menit. Untuk menonaktifkan profil tersimpan dengan kunci bersama, ubah IP server dan perbarui daftar IP yang diizinkan.

## [Paket OpenWrt mana yang cocok untuk router saya?](https://www.meduzavpn.com/id/devices/router#openwrt)

Untuk OpenWrt 24.10 dengan opkg, cocokkan target dan arsitektur paket. Ukuran mencakup klien MeduzaVPN lengkap dengan ULTRA dan panel LuCI. Sisakan ruang untuk dependensi dan pembaruan. Versi Lite tidak mendukung ULTRA.

**OpenWrt 24.10 · 1.2.95-r382 · LuCI** · [Sumber](https://www.meduzavpn.com/download/openwrt/Packages) · 2026-12-16

- x86/64 · x86_64 · Ukuran terpasang 42.9 MiB
- mediatek/filogic · aarch64_cortex-a53 · Ukuran terpasang 40.0 MiB
- ramips/mt7621 · mipsel_24kc · Ukuran terpasang 46.0 MiB

Gunakan CLI untuk Linux tanpa antarmuka grafis. Apple TV memiliki aplikasi tvOS tersendiri. [Linux CLI](https://www.meduzavpn.com/id/devices/linux) · [Apple TV](https://www.meduzavpn.com/id/devices/apple-tv)

## [Perbandingan protokol](https://www.meduzavpn.com/id/benchmarks)

Dalam pengujian Linux ini, WireGuard mencatat median waktu respons pertama paling singkat. ULTRA v1 mencatat median kecepatan unduhan 1 MiB tertinggi dan median waktu pemulihan paling singkat. Pada kehilangan 2%, satu percobaan WireGuard melampaui batas 10 detik. Interval 95% untuk median kecepatan ULTRA dan MeduzaVPN tumpang tindih pada kondisi ini. Keunggulan yang konsisten di antara keduanya belum terbukti. Uji internal di laboratorium ini menggunakan transfer singkat. Hasil dapat berbeda pada jaringan seluler, saat berpindah Wi-Fi, dan pada unduhan panjang. Kecepatan puncak tidak diukur. [JSON](https://www.meduzavpn.com/benchmarks/2026-12-16/summary.json)

## [PERSONAL](https://www.meduzavpn.com/id/personal)

Pada VPN biasa, puluhan atau ratusan orang asing berbagi server dan alamat IP yang sama. Dengan PERSONAL, kami menyiapkan server khusus dengan IP tersendiri secara otomatis hanya untuk layanan Anda — hingga 400 Mbps, 13 protokol, dan kendali penuh.

## [SHARED](https://www.meduzavpn.com/id/shared)

Berbagi server, tetap dengan akses Anda sendiri. SHARED adalah paket VPN tersendiri untuk menjelajah dan aplikasi sehari-hari, dengan ULTRA dan hingga 10 pelanggan dalam satu server.

## [FREE](https://www.meduzavpn.com/id/free)

FREE adalah paket MeduzaVPN tersendiri: hingga 10 Mbps, tanpa batas data, dan protokol ULTRA. Anda berbagi saluran dan alamat IP dengan pelanggan lain. · 1 bulan (30 hari) · 1 perangkat aktif

## [BUSINESS](https://www.meduzavpn.com/id/business)

Ruang kerja tim terpusat: grup, split tunneling, batas kecepatan & kunci per perangkat

## [MeduzaVPN ULTRA](https://www.meduzavpn.com/id/protocols/meduza-ultra)

ULTRA menggunakan kunci terpisah untuk tiap perangkat dan tersambung kembali secara otomatis. PERSONAL juga menyediakan mode MeduzaVPN dengan inti WireGuard, perlindungan tambahan untuk header paket dan parameter khusus tiap server. SHARED dan FREE menggunakan ULTRA.

## [MeduzaVPN](https://www.meduzavpn.com/id/protocols/meduza)

MeduzaVPN adalah mode koneksi kami sendiri, yang dikembangkan oleh kami sendiri, bukan diambil dari sumber lain. Mode ini berjalan di atas inti WireGuard, mengenkripsi header paket, dan dirancang agar tetap stabil, termasuk pada jaringan yang tidak stabil dan padat.

## [Apakah saya perlu keahlian teknis atau perintah Linux?](https://www.meduzavpn.com/id/personal)

Tidak. Pembuatan, pengaturan, dan pemeliharaan server berlangsung otomatis. Anda cukup menekan tombol Hubungkan di aplikasi MeduzaVPN.

## [Apakah saya membutuhkan VPN lebih dari satu?](https://www.meduzavpn.com/id/split-tunneling)

Untuk mengarahkan lalu lintas dari berbagai negara – ya – sebuah rute hanya dapat menunjuk ke lokasi yang sudah Anda miliki, sehingga Anda membutuhkan setidaknya dua. Dengan VPN tunggal, Anda tetap dapat menggunakan split tunneling untuk mengirim lalu lintas yang dipilih secara langsung, tanpa VPN – yang merupakan hal yang biasanya diinginkan untuk layanan perbankan atau sistem kerja yang menolak alamat asing.

## [Satu pintu masuk, banyak pintu keluar](https://www.meduzavpn.com/id/split-tunneling)

Satu VPN cukup untuk satu negara dan akses langsung. Dua negara VPN sekaligus memerlukan dua lokasi aktif. Lalu lintas langsung berada di luar VPN.

## [Bagaimana cara membatalkan akses, dan apa yang terjadi setelahnya?](https://www.meduzavpn.com/id/sharing)

Undangan ini bersifat sekali pakai dan berlaku selama 24 jam. Undangan ini hanya dapat diterima melalui akun MeduzaVPN, dan tidak melalui akun Anda sendiri – Anda tidak dapat membagikannya kepada diri sendiri. Tekan "Batalkan" di daftar berbagi yang sama. Pada MeduzaVPN ULTRA, perangkat tamu langsung dicabut dan kehilangan akses ke server dalam beberapa menit. Protokol lain menggunakan satu kunci per server, sehingga konfigurasi yang sudah disimpan tamu tetap berfungsi sampai Anda mengubah IP — dan antarmuka menawarkan hal itu jika akses harus benar-benar ditutup.

## [Apakah “hingga 10” berarti sepuluh perangkat saya?](https://www.meduzavpn.com/id/shared)

Tidak. Ini menggambarkan tempat pelanggan di satu server bersama, bukan batas sepuluh perangkat di akun Anda. ULTRA tidak membatasi jumlah perangkat; setiap perangkat mendapatkan profilnya sendiri.

## [Internet yang lebih bebas dimulai dengan FREE](https://www.meduzavpn.com/id/free)

Anda sendiri yang memilih negara profil. Situs dalam daftar resminya dibuka lewat koneksi biasa Anda, tanpa perlindungan VPN. Anda dapat meninjau daftar sebelum menyimpan.

## [VPN untuk tim dan perusahaan](https://www.meduzavpn.com/id/business)

Ruang kerja tim terpusat: grup, split tunneling, batas kecepatan & kunci per perangkat

## [OpenWrt](https://www.meduzavpn.com/id/devices/router)

Seluruh daemon: semua protokol, termasuk MeduzaVPN ULTRA. Selain itu, ada halaman di antarmuka web router untuk mengatur semuanya dari sana.

## [Pilih paket Anda](https://www.meduzavpn.com/id/pricing)

Harga dasar untuk seluruh periode sebelum diskon. Periksa penawaran dan ketersediaan saat memesan.

**PERSONAL** · 1 bulan — USD 5.99 · 3 bulan — USD 16.99 · 6 bulan — USD 31.99 · 12 bulan — USD 54.99

**SHARED** · 1 bulan — USD 1.99 · 3 bulan — USD 5.59 · 6 bulan — USD 10.49 · 12 bulan — USD 18.33

[MeduzaVPN ULTRA](https://www.meduzavpn.com/id/protocols/meduza-ultra) · [MeduzaVPN](https://www.meduzavpn.com/id/protocols/meduza) · [WireGuard](https://www.meduzavpn.com/id/protocols/wireguard) · [OpenVPN](https://www.meduzavpn.com/id/protocols/openvpn) · [VLESS](https://www.meduzavpn.com/id/protocols/vless) · [V2Ray](https://www.meduzavpn.com/id/protocols/v2ray) · [Xray](https://www.meduzavpn.com/id/protocols/xray) · [Shadowsocks](https://www.meduzavpn.com/id/protocols/shadowsocks) · [Outline](https://www.meduzavpn.com/id/protocols/outline) · [Hysteria](https://www.meduzavpn.com/id/protocols/hysteria) · [SOCKS5](https://www.meduzavpn.com/id/protocols/socks5) · [IKEv2](https://www.meduzavpn.com/id/protocols/ikev2) · [SoftEther](https://www.meduzavpn.com/id/protocols/softether)
