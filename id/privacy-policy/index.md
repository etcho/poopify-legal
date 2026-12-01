---
layout: default
title: "Kebijakan Privasi"
permalink: /id/privacy-policy/
lang: id
---

*Ini adalah terjemahan. Jika terjadi pertentangan, [versi bahasa Inggris](https://etcho.github.io/poopify-legal/privacy-policy/) yang berlaku.*

# Poopify - Kebijakan Privasi

**Tanggal berlaku:** 21 Oktober 2026
**Versi:** 1.0

Kebijakan Privasi ini menjelaskan data pribadi apa yang diproses oleh aplikasi Poopify ("Aplikasi"), mengapa, dan hak apa yang Anda miliki. Kebijakan ini berlaku untuk Aplikasi di semua perangkat dan untuk layanan opsional Sinkronisasi Cloud.

## Ringkasan

- **Secara bawaan, catatan kesehatan Anda tidak pernah meninggalkan perangkat Anda.** Dalam Mode Lokal, semua yang Anda catat (buang air besar, siklus menstruasi, gejala, catatan, profil) disimpan hanya di ponsel Anda. Kami tidak menerimanya.
- **Sinkronisasi Cloud bersifat opsional.** Jika Anda mengaktifkannya dan memberikan persetujuan eksplisit, salinan catatan Anda disimpan di cloud (Google Firebase, di Uni Eropa) agar dapat disinkronkan antar perangkat Anda. Sinkronisasi Cloud disediakan secara bertahap dan **mungkin tidak tersedia di semua wilayah**.
- **Kami tidak pernah menjual data Anda, tidak pernah menggunakan catatan kesehatan Anda untuk iklan, dan tidak pernah membagikannya kepada siapa pun untuk kepentingan mereka sendiri.**
- Aplikasi menampilkan iklan dan menggunakan analitik serta pelaporan kerusakan dari Google. Layanan ini menerima pengenal perangkat dan informasi penggunaan aplikasi, **tetapi bukan isi catatan kesehatan Anda.**
- Anda dapat mematikan Sinkronisasi Cloud, mengekspor data Anda, atau menghapus akun cloud Anda kapan saja, langsung di Aplikasi (Menu > Privasi).

---

## 1. Siapa yang bertanggung jawab atas data Anda

Pengendali data pribadi Anda adalah:

Everton Carvalho Leite, pengembang independen, Rio de Janeiro, Brasil
Email: **poopify.dev@gmail.com**

- **Kontak pelindungan data / Encarregado (LGPD):** Everton Carvalho Leite, poopify.dev@gmail.com

## 2. Data yang disimpan hanya di perangkat Anda (Mode Lokal)

Saat Anda menggunakan Aplikasi tanpa Sinkronisasi Cloud, data berikut disimpan **hanya di perangkat Anda**, di penyimpanan pribadi Aplikasi:
- catatan yang Anda masukkan: tanggal dan waktu, ciri-ciri tinja, gejala, nyeri, catatan obat dan makanan, metode kebersihan, informasi siklus menstruasi, catatan teks bebas;
- profil yang Anda buat (nama, ikon, tanggal lahir opsional) dan pengaturan Aplikasi.

Kami tidak memiliki akses ke data ini. Data ini tidak dikirim kepada kami atau pihak ketiga mana pun, kecuali dalam kasus berikut, yang Anda kendalikan:
- **Ekspor dan berbagi:** saat Anda mengekspor cadangan, CSV, JSON, atau PDF, file dibuat di perangkat Anda dan hanya dikirim ke tempat yang Anda pilih untuk dibagikan.
- **Pencadangan perangkat Android:** bergantung pada pengaturan perangkat Anda, Android dapat menyertakan data Aplikasi dalam pencadangan perangkat Anda sendiri ke akun Google Anda. Pencadangan ini dikelola oleh Google dan pengaturan perangkat Anda, bukan oleh kami.

## 3. Sinkronisasi Cloud (opsional)

Sinkronisasi Cloud adalah fitur opsional yang disediakan secara bertahap. Fitur ini **mungkin tidak tersedia di semua negara atau wilayah**, dan jika tidak tersedia, Aplikasi tidak menampilkannya.

### 3.1 Apa yang kami proses
Jika Anda mengaktifkan Sinkronisasi Cloud, kami memproses:
- **Data akun:** pengenal akun yang unik dan alamat email akun yang Anda gunakan untuk masuk (misalnya akun Google Anda), yang dikelola oleh Firebase Authentication.
- **Catatan kesehatan Anda:** salinan catatan dan profil yang dijelaskan di Bagian 2, **tidak termasuk data lokasi**.
- **Data teknis sinkronisasi:** pengenal perangkat yang dibuat oleh Aplikasi, waktu perubahan, dan status sinkronisasi.
- **Catatan persetujuan:** versi Kebijakan Privasi dan Ketentuan Penggunaan yang Anda setujui, beserta waktunya.
- **Sinyal integritas Aplikasi:** informasi yang memastikan bahwa permintaan berasal dari salinan Aplikasi yang asli (Firebase App Check dengan Google Play Integrity).

### 3.2 Mengapa dan atas dasar hukum apa
- **Tujuan:** hanya untuk menyimpan catatan Anda dan menyinkronkannya antar perangkat yang masuk ke akun Anda, serta memungkinkan Anda memulihkannya di perangkat baru.
- **Dasar hukum:** **persetujuan eksplisit** Anda (GDPR pasal 6(1)(a) dan pasal 9(2)(a); LGPD pasal 7, I dan pasal 11, I; serta aturan yang setara di yurisdiksi lain). Data akun dan data teknis diproses karena diperlukan untuk menyediakan layanan yang Anda minta (GDPR pasal 6(1)(b); LGPD pasal 7, V).
- Anda dapat **menarik persetujuan kapan saja** dengan menghapus data cloud Anda di Aplikasi (Bagian 9). Mematikan Sinkronisasi Cloud saja hanya menghentikan sinkronisasi: salinan yang sudah ada di cloud tetap di sana sampai Anda menghapusnya, dan Aplikasi menawarkan untuk menghapusnya saat Anda mematikan Sinkronisasi Cloud. Penarikan persetujuan tidak memengaruhi pemrosesan yang telah terjadi sebelumnya.
- Kami **tidak** menggunakan data cloud Anda untuk analitik, iklan, pembuatan profil, penelitian, pelatihan kecerdasan buatan, atau tujuan lain selain menyediakan Sinkronisasi Cloud kepada Anda.

### 3.3 Di mana data Anda disimpan
Data Sinkronisasi Cloud disimpan di server Google Cloud yang berlokasi di **Uni Eropa** (Firestore multi-region "eur3"). Google bertindak sebagai prosesor kami berdasarkan Firebase Data Processing and Security Terms.

### 3.4 Siapa yang dapat mengaksesnya
- **Melalui Aplikasi, hanya akun Anda.** Aturan keamanan di server memblokir akun lain untuk membaca atau menulis data Anda.
- **Pengembang, hanya dalam kasus luar biasa.** Data dienkripsi saat transit dan saat disimpan, tetapi tidak secara end-to-end: secara teknis, data dapat dilihat melalui konsol administrasi layanan. Konsol itu dibatasi hanya untuk akun pengembang, dilindungi autentikasi dua faktor, dan aksesnya dicatat. Kami hanya melihat data cloud Anda jika Anda secara eksplisit meminta bantuan kami terkait akun Anda, atau jika hukum mewajibkan kami.
- **Google**, sebagai penyedia infrastruktur kami, memproses data hanya untuk menyimpannya atas nama kami.

### 3.5 Ketersediaan per wilayah
Sinkronisasi Cloud dapat tidak tersedia di beberapa negara atau wilayah karena alasan hukum atau teknis. Jika Sinkronisasi Cloud menjadi tidak tersedia di tempat Anda, sinkronisasi berhenti, data di perangkat Anda tidak terpengaruh, dan Anda tetap dapat menghapus akun cloud dan data cloud Anda kapan saja di Menu > Privasi.

## 4. Iklan

- Aplikasi menampilkan iklan yang disediakan oleh **Google AdMob**. AdMob dapat memproses ID iklan perangkat Anda, alamat IP, dan informasi tentang iklan yang ditampilkan dan diklik.
- Di Wilayah Ekonomi Eropa, Inggris Raya, dan Swiss, serta di tempat lain yang diwajibkan hukum, kami meminta persetujuan Anda sebelum iklan dipersonalisasi, menggunakan alat persetujuan Google. Anda dapat mengubah pilihan Anda kapan saja di menu Aplikasi, pada **Opsi privasi iklan** (ditampilkan di tempat pilihan ini berlaku).
- Di Android, Anda juga dapat mereset atau menghapus ID iklan Anda di pengaturan perangkat.
- **Isi catatan kesehatan Anda tidak pernah dibagikan kepada AdMob atau digunakan untuk memilih iklan.**
- Jika Anda membeli "Hapus Iklan", iklan tidak lagi ditampilkan.
- Informasi lebih lanjut: https://policies.google.com/technologies/partner-sites

## 5. Analitik dan laporan kerusakan

- Kami menggunakan **Google Analytics untuk Firebase** untuk memahami bagaimana Aplikasi digunakan (misalnya layar mana yang dibuka dan fitur mana yang digunakan), dan **Firebase Crashlytics** untuk menerima laporan tentang kerusakan dan kesalahan.
- Layanan ini memproses pengenal instance Aplikasi, informasi perangkat dan sistem operasi, perkiraan lokasi yang diturunkan dari alamat IP (negara dan wilayah), dan peristiwa penggunaan.
- Peristiwa penggunaan mencatat **bahwa** suatu fitur digunakan (misalnya "sebuah catatan dibuat"), **tidak pernah isi** dari yang Anda catat.
- **Dasar hukum:** kepentingan sah kami dalam menjaga Aplikasi tetap berfungsi dan meningkatkannya (GDPR pasal 6(1)(f); LGPD pasal 7, IX), atau persetujuan Anda jika hukum mewajibkannya.
- Analytics terhubung ke Google AdMob hanya untuk mengukur kinerja dan pendapatan iklan yang ditampilkan di Aplikasi. **Data analitik tidak digunakan untuk mempersonalisasi iklan** (personalisasi iklan dan sinyal Google dimatikan di pengaturan Analytics kami) dan tidak dibagikan kepada mitra periklanan lain.
- **Retensi:** data peristiwa analitik disimpan selama 2 bulan, dan data analitik tingkat pengguna hingga 14 bulan. Laporan kerusakan disimpan hingga 90 hari.

## 6. Pembelian

Pembelian (seperti "Hapus Iklan") diproses oleh **Google Play**. Kami hanya menerima informasi yang diperlukan untuk mengonfirmasi pembelian (seperti token pembelian dan status). Kami tidak menerima detail pembayaran Anda. Kebijakan privasi Google berlaku untuk pembayaran tersebut.

## 7. Email dukungan

Jika Anda mengirim email kepada kami, kami memproses alamat email dan isi pesan Anda hanya untuk menjawab Anda, dan kami menyimpan percakapan itu sebagai catatan riwayat dukungan kami, sampai Anda meminta kami menghapusnya. Mohon jangan mengirim informasi kesehatan lewat email kecuali diperlukan.

## 8. Dengan siapa kami membagikan data

Kami tidak menjual data pribadi, dan kami tidak "membagikannya" untuk periklanan perilaku lintas konteks.

Kami menggunakan penyedia layanan berikut (prosesor), yang memproses data atas nama kami dan sesuai instruksi kami, atau sebagai pengendali independen jika dinyatakan:

| Penyedia | Layanan | Data | Peran |
|---|---|---|---|
| Google (Firebase Authentication, Cloud Firestore, App Check) | Sinkronisasi Cloud | Akun, data Sinkronisasi Cloud | Prosesor |
| Google (Analytics untuk Firebase, Crashlytics) | Analitik dan laporan kerusakan | Peristiwa penggunaan, data perangkat, pengenal | Prosesor |
| Google (AdMob) | Periklanan | ID iklan, IP, interaksi iklan | Pengendali independen untuk iklan, lihat Bagian 4 |
| Google (Google Play) | Pembelian | Data pembelian | Pengendali independen |

Kami juga dapat mengungkapkan data jika diwajibkan hukum, atau untuk melindungi hak, keselamatan, atau keamanan pengguna atau Aplikasi, tetapi hanya sebatas yang benar-benar diperlukan, dan kami akan memberi tahu Anda jika hukum mengizinkan.

## 9. Pilihan dan hak Anda

### 9.1 Tersedia di Aplikasi kapan saja
- **Matikan Sinkronisasi Cloud:** data Anda tetap di perangkat Anda dan Aplikasi terus berfungsi dalam Mode Lokal.
- **Hapus akun cloud dan data cloud Anda:** di Aplikasi (Menu > Privasi > Hapus akun Sinkronisasi Cloud, atau Menu > Sinkronisasi Cloud > Hapus akun dan data cloud), atau di [https://etcho.github.io/poopify-legal/id/delete-account/](https://etcho.github.io/poopify-legal/id/delete-account/).
- **Ekspor data Anda** (cadangan SQL, CSV, JSON, PDF), untuk akses dan portabilitas.
- **Perbaiki atau hapus catatan** langsung di Aplikasi.

### 9.2 Hak Anda
Bergantung pada tempat tinggal Anda, Anda mungkin berhak untuk: mengakses data Anda; memperbaikinya; menghapusnya; membatasi atau menolak pemrosesan; portabilitas data; menarik persetujuan; tidak menjadi subjek keputusan yang semata-mata didasarkan pada pemrosesan otomatis; dan diberi tahu dengan siapa data dibagikan.
- **Uni Eropa / EEA / Inggris Raya (GDPR / UK GDPR):** semua hak di atas. Anda juga dapat mengajukan keluhan kepada otoritas pelindungan data setempat.
- **Brasil (LGPD, pasal 18):** konfirmasi pemrosesan, akses, perbaikan, anonimisasi, pemblokiran atau penghapusan data yang tidak diperlukan, portabilitas, penghapusan data yang diproses berdasarkan persetujuan, informasi tentang pembagian data, informasi tentang kemungkinan menolak memberi persetujuan dan akibatnya, serta penarikan persetujuan. Anda juga dapat mengajukan keluhan kepada ANPD (Autoridade Nacional de Proteção de Dados).
- **Amerika Serikat:** lihat Bagian 11 dan 12.
- **Negara lain:** kami menghormati hak yang setara berdasarkan hukum setempat Anda.

Untuk menggunakan hak apa pun yang tidak tersedia langsung di Aplikasi, kirim email ke **poopify.dev@gmail.com**. Kami akan menjawab dalam jangka waktu yang diwajibkan hukum untuk setiap jenis permintaan (misalnya, hingga 15 hari untuk konfirmasi dan akses lengkap ke data Anda berdasarkan LGPD, dan satu bulan berdasarkan GDPR, yang dalam beberapa kasus dapat diperpanjang menurut GDPR). Kami mungkin perlu memverifikasi bahwa permintaan berasal dari pemilik akun.

## 10. Berapa lama kami menyimpan data

| Data | Retensi |
|---|---|
| Data Mode Lokal | Di perangkat Anda sampai Anda menghapusnya atau menghapus instalasi Aplikasi |
| Data Sinkronisasi Cloud | Sampai Anda menghapus akun cloud atau data cloud Anda; atau, paling lambat, sampai akun tidak digunakan oleh perangkat mana pun selama 24 bulan berturut-turut; atau sampai Sinkronisasi Cloud dihentikan. Data di perangkat Anda tidak terpengaruh dalam semua kasus tersebut |
| Data cloud yang dihapus | Dihapus dari sistem aktif kami segera; salinan sisa di sistem pencadangan Google dihapus dalam jangka waktu yang ditetapkan oleh ketentuan penghapusan data Google Cloud |
| Catatan persetujuan (versi dokumen ini yang Anda setujui, dan kapan) | Disimpan bersama akun Sinkronisasi Cloud Anda dan dihapus bersamanya, atau saat Anda menghapus data cloud Anda |
| Analitik / laporan kerusakan | Lihat Bagian 5 |
| Email dukungan | Lihat Bagian 7 |

## 11. Informasi tambahan untuk penduduk Amerika Serikat

- **Kategori yang dikumpulkan:** pengenal (ID akun, ID instance Aplikasi, ID iklan, alamat IP); aktivitas internet atau elektronik (peristiwa penggunaan Aplikasi); perkiraan geolokasi (dari IP, untuk analitik); **informasi pribadi sensitif / data kesehatan konsumen** (hanya dengan Sinkronisasi Cloud, lihat Bagian 12); informasi komersial (status pembelian).
- Kami tidak menjual informasi pribadi dan tidak membagikannya untuk periklanan perilaku lintas konteks, dan tidak melakukannya dalam 12 bulan terakhir.
- Kami menggunakan informasi pribadi sensitif hanya untuk menyediakan layanan yang Anda minta, sehingga hak untuk membatasi penggunaannya diterapkan secara bawaan.
- **California, Colorado, Connecticut, Virginia, Oregon, Texas, dan negara bagian lain yang memiliki undang-undang privasi konsumen:** Anda berhak mengetahui, mengakses, memperbaiki, dan menghapus informasi pribadi Anda, serta tidak didiskriminasi karena menggunakan hak-hak ini. Anda dapat mengajukan banding atas keputusan apa pun terkait permintaan Anda dengan membalas tanggapan kami.
- Kami tidak dengan sengaja mengumpulkan informasi pribadi dari anak di bawah 13 tahun melalui akun Sinkronisasi Cloud (lihat Bagian 13).

## 12. Kebijakan Privasi Data Kesehatan Konsumen (Washington, Nevada, Connecticut, dan undang-undang serupa)

{% include id/consumer-health-data.md %}

## 13. Anak-anak

- Aplikasi adalah jurnal kesehatan pribadi dan tidak ditujukan untuk anak-anak.
- **Akun Sinkronisasi Cloud hanya untuk orang dewasa** (18 tahun atau usia dewasa menurut hukum di tempat Anda tinggal).
- Orang tua dan wali dapat menggunakan Aplikasi untuk menyimpan catatan tentang anak mereka, di profil terpisah. Dalam hal ini, orang tua atau wali bertanggung jawab atas informasi tersebut dan memberikan persetujuan atas nama anak.
- Jika Anda yakin seorang anak membuat akun Sinkronisasi Cloud, hubungi kami dan kami akan menghapusnya.

## 14. Keamanan

Kami melindungi data Anda dengan langkah-langkah teknis dan organisasi yang sesuai dengan tingkat sensitivitasnya, termasuk:
- enkripsi saat transit (TLS) dan saat disimpan;
- aturan server yang membuat setiap akun hanya dapat mengakses datanya sendiri;
- verifikasi bahwa permintaan berasal dari Aplikasi yang asli;
- akses administratif yang terbatas, dilindungi autentikasi dua faktor, dan dicatat;
- minimalisasi data (misalnya, data lokasi tidak pernah disinkronkan);
- pengujian otomatis atas aturan keamanan kami.

Tidak ada sistem yang sepenuhnya aman. Jika insiden keamanan memengaruhi data pribadi Anda, kami akan memberi tahu otoritas yang berwenang dan Anda, kapan dan sebagaimana diwajibkan hukum (misalnya, dalam 72 jam kepada otoritas pengawas berdasarkan GDPR).

## 15. Transfer internasional

Kami berbasis di Brasil, dan penyedia kami dapat memproses data di negara lain. Data Sinkronisasi Cloud disimpan di Uni Eropa. Ketika data pribadi ditransfer secara internasional, kami mengandalkan perlindungan yang sesuai, seperti Standard Contractual Clauses dari Komisi Eropa, EU-U.S. Data Privacy Framework jika berlaku, dan mekanisme yang diatur dalam pasal 33 LGPD, sebagaimana ditawarkan oleh Google dalam ketentuan pemrosesan datanya.

## 16. Perubahan pada kebijakan ini

Kami akan memberi tahu Anda di Aplikasi tentang perubahan material sebelum berlaku. Jika suatu perubahan memengaruhi cara kami memproses data Sinkronisasi Cloud, kami akan meminta persetujuan Anda lagi. Versi sebelumnya tetap tersedia di alamat versi bahasa Inggris diikuti nomor versi (misalnya, https://etcho.github.io/poopify-legal/privacy-policy/1.0/).

Kebijakan ini dapat diterjemahkan ke bahasa lain. Jika terjadi pertentangan antara terjemahan dan versi bahasa Inggris, versi bahasa Inggris yang berlaku, kecuali hukum negara Anda mensyaratkan lain.

## 17. Kontak

Email: **poopify.dev@gmail.com**

## Riwayat versi

| Versi | Tanggal berlaku | Perubahan |
|---|---|---|
| 1.0 | 21 Oktober 2026 | Versi pertama |
