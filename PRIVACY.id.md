# Kebijakan Privasi Salah Bar

*Terakhir diperbarui: 13 Desember 2026*

**Singkatnya: tidak ada akun, analitik, iklan, maupun pelacakan.** Pengaturan
Anda, lokasi Anda, dan catatan salat Anda tetap di perangkat Anda sendiri.
Pengembang tidak menerima data Anda sedikit pun, kecuali waktu azan yang Anda kirim ke server Salah Bar sendiri jika Anda menautkan Amazon Echo, serta alamat Home Assistant Anda dan waktu azan jika Anda menghubungkan Google Home (di bawah).

**Amazon Echo** (Mac dan iPhone; tidak ada yang dikirim sampai Anda menautkan Echo di Pengaturan → Rumah Pintar → Amazon Echo): Echo tidak dapat mengambil audio dari Mac atau ponsel Anda, jadi Salah Bar mengirim waktu azan mendatang untuk kota yang Anda pilih bagi Echo, dan azan mana yang diputar (rekaman Anda sendiri, jika Anda memilihnya), ke server Salah Bar sendiri di Cloudflare, yang memulai azan di Echo Anda melalui skill Alexa Salah Bar. Hanya dalam keadaan ini dan dengan Google Home (di bawah) server pengembang menerima data Anda. Apa yang disimpannya, apa yang diterima Amazon, dan cara menghapusnya: [Adhan on Amazon Echo](https://salah-bar.com/privacy/#alexa). *Putuskan tautan* menghapus semuanya.

**Google Home melalui Home Assistant** (Mac dan iPhone; tidak ada yang dikirim sampai Anda menghubungkannya di Pengaturan → Rumah Pintar → Google Home): Google tidak mengizinkan aplikasi memutar suaranya sendiri di speaker Nest dari internet, jadi Salah Bar mengirim alamat webhook Home Assistant Anda, waktu azan mendatang untuk kota rumah Anda, dan azan mana yang diputar ke server Salah Bar yang sama. Server menyimpan alamat itu dalam bentuk terenkripsi, mengirim ke Home Assistant Anda hanya waktu dan rekaman tiap azan sesaat sebelum waktunya, dan menyimpan catatan singkat pengiriman terakhir agar aplikasi dapat menunjukkan apakah semuanya sampai. Aplikasi hanya menyimpan nama host alamat itu. Selengkapnya: [Adhan on Google Home](https://salah-bar.com/privacy/#google-home). Jika Anda menghapusnya di Salah Bar, alamat dan catatan di server ikut terhapus, juga waktu azan bila tidak ada Echo yang ditautkan.

Kebijakan ini mencakup Salah Bar untuk Mac, serta Salah Bar untuk iPhone, iPad,
dan Apple Watch (aplikasi yang sama, segera hadir di App Store).

[English](PRIVACY.md) · [Türkçe](PRIVACY.tr.md) · [العربية](PRIVACY.ar.md) · [اردو](PRIVACY.ur.md) · Bahasa Indonesia · [Bahasa Melayu](PRIVACY.ms.md) · [Français](PRIVACY.fr.md) · [Русский](PRIVACY.ru.md) · [Deutsch](PRIVACY.de.md) · [Español](PRIVACY.es.md) · [فارسی](PRIVACY.fa.md) · [বাংলা](PRIVACY.bn.md)

## Yang tetap di perangkat Anda

- **Lokasi Anda.** Dengan izin Anda, Mac, iPhone, atau Apple Watch Anda
  memberi tahu Salah Bar di mana Anda berada, untuk menghitung waktu salat dan
  arah kiblat. Perhitungannya dilakukan di perangkat. Salah Bar menyimpan
  lokasi terakhir Anda di perangkat agar waktunya tepat saat dibuka
  berikutnya. Anda dapat memilih sebuah kota sebagai gantinya dan tidak pernah
  membagikan lokasi Anda.
- **Pengaturan Anda**, file azan Anda sendiri, catatan salat Anda (termasuk,
  jika Anda mengaktifkannya, tanda jemaah dan masjid serta salat sunah), puasa
  Anda, favorit Al-Qur'an Anda, posisi terakhir Anda berhenti di setiap surah,
  kemajuan khatam dan wirid Anda, hitungan tasbih Anda, serta surah atau doa
  apa pun yang Anda pilih untuk diunduh.
- **Untuk muslimah** (iPhone dan iPad). Jika Anda memilih *Muslimah* di
  Pengaturan, hari-hari uzur yang Anda catat dan puasa yang harus diganti
  disimpan di perangkat, dengan cara yang sama seperti catatan salat. Tidak
  ada apa pun tentangnya yang ditampilkan di widget, di Live Activity, atau di
  jam tangan selain masa senyap itu sendiri.
- **Apple Health** (iPhone, Untuk muslimah, nonaktif sampai Anda
  mengaktifkannya). Jika Anda mengaktifkan tautan Health, Salah Bar menuliskan
  masa uzur yang telah selesai ke pelacakan siklus di Health (aliran
  menstruasi, satu entri per hari) dan membaca hari-hari siklus yang dicatat
  aplikasi lain di sana, hingga 180 hari ke belakang, agar hari-hari uzur Anda
  lengkap. Hanya itu data Health yang disentuhnya. Data itu dibaca dan ditulis
  di perangkat melalui HealthKit milik Apple dan tidak pernah meninggalkannya;
  Salah Bar tidak mengirim data Health ke mana pun dan pengembang tidak dapat
  melihatnya. Anda dapat mematikan tautan itu kapan saja di Pengaturan atau di
  aplikasi Health.
- **Kalender Anda** (Mac, iPhone, dan iPad, nonaktif sampai Anda
  mengaktifkannya). Untuk memperingatkan Anda saat sebuah rapat bertabrakan
  dengan waktu salat, Salah Bar membaca acara dari kalender yang Anda pilih,
  di perangkat. Jika Anda mengaktifkan blok salat, ia menambahkan acara
  singkat "Zuhur", "Asar"… ke kalender yang Anda pilih dan hanya pernah
  mengubah blok yang dibuatnya sendiri. Acara Anda tidak pernah meninggalkan
  perangkat.
- **Apakah Anda sedang sibuk** (Mac). Agar tetap senyap selama panggilan, pada
  waktu salat Salah Bar memeriksa apakah mikrofon atau kamera sedang digunakan,
  atau apakah Focus sedang aktif. Ia hanya memeriksa *apakah* keduanya sedang
  digunakan. Ia tidak pernah merekam, mendengarkan, atau melihat apa pun, dan
  tidak menyimpan apa pun tentangnya.
- **Notifikasi, widget, Live Activity, dan Layar Kunci** dijadwalkan dan
  digambar oleh macOS, iOS, dan watchOS di perangkat. Live Activity (iPhone)
  diperbarui oleh aplikasi itu sendiri; tidak ada server push yang terlibat.
- **CarPlay** (iPhone) menampilkan waktu salat, Al-Qur'an, dan doa milik
  aplikasi di layar mobil. Tidak ada yang dikirim ke mobil selain yang
  digambar dan diputar.
- **Doa yang dibacakan** (iPhone dan iPad). "Bacaan dan suara" membacakan arti
  sebuah doa dengan suara bawaan perangkat (sintesis ucapan Apple). Teksnya
  diucapkan di perangkat, tidak dikirim ke mana pun.
- **Kartu berbagi, stiker, dan foto** (iPhone dan iPad). Kartu atau stiker
  yang Anda buat adalah gambar yang dibuat di perangkat. Jika Anda menyimpan
  sebuah kartu, Salah Bar hanya *menambahkannya* ke pustaka foto Anda; ia
  tidak pernah membaca foto Anda. Jika Anda menambahkan paket stiker ke
  WhatsApp, Telegram, atau Pesan, gambarnya diserahkan ke aplikasi itu, dan
  kebijakan privasi aplikasi itu sendiri berlaku untuk apa yang terjadi
  selanjutnya.
- **Siri, Pintasan, dan kontrol** berjalan di perangkat dengan data milik
  aplikasi. Apa yang Anda ucapkan kepada Siri ditangani oleh Apple berdasarkan
  kebijakan privasi Apple.
- **Diagnostik** (Pengaturan → Lanjutan di iPhone) membuat laporan teks (versi
  aplikasi, pengaturan Anda tanpa kota-kota Anda, dan log aplikasi) hanya saat
  Anda memintanya, dan laporan itu hanya pergi ke tempat yang Anda pilih untuk
  membagikannya.

## Perangkat Anda saling berbicara

- **Apple Watch.** iPhone mengirimkan ke jam tangan pengaturan Anda, kota Anda
  (atau lokasi terakhir Anda), catatan salat dan puasa Anda di sekitar hari
  ini, melalui WatchConnectivity milik Apple; jam tangan mengirim balik apa
  yang Anda tandai di pergelangan tangan. Ini berlangsung antara dua perangkat
  Anda sendiri, tidak pernah melalui pengembang. Saat iPhone Anda mengikuti
  lokasi Anda, jam tangan dapat memakai lokasinya sendiri untuk waktu salat
  ketika jauh dari ponsel.
- **iCloud** (hanya versi Mac App Store dan aplikasi iPhone/iPad). Jika Anda
  mengaktifkan *Sinkronkan dengan iCloud*, pengaturan, catatan salat, puasa,
  kemajuan Al-Qur'an (favorit, posisi berhenti, khatam, halaman Mushaf yang
  sedang dibaca) Anda, penanda Al-Qur'an, wirid harian, tasbih, zikir yang
  sudah ditampilkan dan hari Al-Kahfi diputar, lembar zakat, dan, untuk
  muslimah, catatan siklus disimpan di akun iCloud Anda sendiri (penyimpanan
  key-value milik Apple) sehingga Mac, iPhone, dan iPad Anda berbagi data itu.
  Data itu pergi ke server Apple di bawah Akun Apple Anda dan [kebijakan
  privasi Apple](https://www.apple.com/legal/privacy/); pengembang tidak
  memiliki akses ke sana. Versi yang diunduh dari GitHub tidak memiliki
  iCloud. Penanda hadis, penanda, sorotan, catatan, catatan tempel, koleksi, dan posisi baca di Perpustakaan, doa favorit Anda, serta, jika *Simpan Impor Saya di Google Drive* aktif, daftar buku yang Anda impor (judul dan penulis) juga melalui jalan yang sama.
- **File sinkronisasi** (semua versi, nonaktif sampai Anda mengaktifkannya).
  *Pengaturan → File sinkronisasi* memungkinkan Anda menyimpan sebuah file
  bernama "Salah Bar sync.json" di drive cloud pilihan Anda (iCloud Drive,
  Google Drive, OneDrive, Dropbox, Nextcloud…) agar Salah Bar di Windows,
  Android, Mac lain, atau iPhone dapat berbagi data yang sama. File itu
  menyimpan, untuk setiap perangkat Anda, nama dan platformnya serta data yang
  sama dengan sinkronisasi iCloud: pengaturan (tanpa hal-hal yang khusus
  perangkat seperti peringatan kilat), catatan salat, puasa, kemajuan
  Al-Qur'an (termasuk halaman Mushaf yang sedang dibaca), catatan khatam,
  penanda Al-Qur'an, wirid harian, tasbih, tanda zikir dan Al-Kahfi, lembar
  zakat, dan, untuk muslimah, catatan siklus. Salah Bar hanya membaca dan
  menulis satu file itu. Ke mana file itu pergi adalah urusan antara Anda dan
  drive yang Anda pilih, berdasarkan kebijakan privasi layanan itu; pengembang
  tidak pernah melihatnya. File ini juga menyimpan penanda hadis, penanda, sorotan, catatan, catatan tempel, koleksi, dan posisi baca di Perpustakaan, doa favorit Anda, serta, jika *Simpan Impor Saya di Google Drive* aktif, daftar buku yang Anda impor (judul dan penulis).
- **Google Drive** (semua versi, nonaktif sampai Anda mengaktifkannya).
  *Pengaturan → Sinkronisasi → Sinkronkan dengan Google Drive* memungkinkan Anda
  masuk dengan Google alih-alih memilih file. Salah Bar lalu meminta satu izin
  saja kepada Google, yaitu menyimpan file miliknya sendiri di folder aplikasi
  tersembunyi Google Drive Anda (cakupan `drive.appdata`): ia tidak dapat
  melihat, membuka, atau mengubah file Anda yang lain di Drive. Di sana ia
  menyimpan file sinkronisasi yang sama, "Salah Bar sync.json", dan
  mengirimkannya langsung dari perangkat Anda ke Drive Anda sendiri melalui
  HTTPS; tidak ada server Salah Bar di antaranya, dan pengembang tidak pernah
  melihat file itu maupun akun Anda. Token masuk disimpan di Keychain Mac atau
  iPhone Anda, hanya di perangkat itu; Salah Bar juga menyimpan alamat email
  akun Anda untuk menampilkannya. [Kebijakan privasi
  Google](https://policies.google.com/privacy) berlaku untuk akun Google dan
  Drive Anda. *Keluar* mengeluarkan data perangkat ini dari file dan
  menghentikan sinkronisasi di sini; *Hapus Data Saya dari Drive* menghapus file
  itu (beserta data setiap perangkat di dalamnya) dan mencabut akses Salah Bar.
  Anda juga dapat mencabut akses dari Akun Google Anda (Keamanan → Aplikasi
  pihak ketiga) dan menghapus data tersembunyinya di Drive → Setelan → Kelola
  aplikasi. Penggunaan informasi yang diterima Salah Bar dari Google API
  mematuhi [Google API Services User Data
  Policy](https://developers.google.com/terms/api-services-user-data-policy),
  termasuk persyaratan Penggunaan Terbatas: ia hanya membaca dan menulis file
  sinkronisasinya sendiri di Drive Anda, untuk menyinkronkan perangkat Anda, dan
  tidak pernah memakainya untuk hal lain atau memberikannya kepada siapa pun. Jika Anda mengaktifkan *Pengaturan → Sinkronisasi → Simpan Impor Saya di Google Drive* (nonaktif sampai Anda mengaktifkannya), Salah Bar juga menyimpan di folder tersembunyi yang sama salinan setiap buku yang Anda impor, dalam format bacaannya sendiri, beserta sampulnya, agar perangkat Anda yang lain dapat mengunduhnya; nama file tidak memuat judul, dan buku di atas 50 MB tetap di perangkat. Buku dari perpustakaan Salah Bar sendiri tidak pernah diunggah. *Hapus Data Saya dari Drive* juga menghapus buku-buku ini.
- **Speaker** (Mac, nonaktif sampai Anda mengaktifkannya). *Pengaturan →
  Notifikasi → Speaker* menemukan speaker Google Cast dan Sonos di jaringan
  rumah Anda dan memutar azan di sana. Untuk setiap azan, Mac menyediakan satu
  berkas audio itu saja di jaringan Anda pada alamat yang memuat bagian acak,
  dan speaker mengambilnya dari Mac; speaker tidak mendapat apa pun selain
  nama salat sebagai judul. Tidak ada yang lewat internet atau sampai ke
  pengembang. Speaker yang Anda pilih dan kapan masing-masing terakhir memutar
  azan tetap di Mac itu.

## Yang lewat internet

Salah Bar hanya terhubung ke layanan di bawah ini, dan hanya untuk melakukan
yang Anda minta. Tak satu pun dari layanan itu menerima nama Anda, pengaturan
Anda, lokasi Anda, atau sebuah akun, tetapi seperti permintaan web mana pun,
mereka melihat alamat IP perangkat Anda.

| Layanan | Kapan | Yang diterimanya |
|---|---|---|
| **Apple** (layanan lokasi) | Saat lokasi Anda berubah | Koordinat Anda, untuk diubah menjadi nama tempat seperti "Manisa, TR" ([kebijakan privasi Apple](https://www.apple.com/legal/privacy/) berlaku) |
| **Apple Maps** | Saat Anda mencari kota di Pengaturan, dan saat Anda membuka *Masjid terdekat* di samping Kiblat | Teks yang Anda ketik, atau lokasi Anda, untuk menemukan kota itu atau masjid di sekitarnya (kebijakan privasi Apple berlaku) |
| **Open-Meteo** (api.open-meteo.com) | Hanya jika *Tampilkan cuaca* aktif (Pengaturan → Tampilan): saat Anda mengaktifkannya, lalu paling sering setiap 30 menit selama aplikasi terbuka | Lokasi Anda yang dibulatkan ke 0,1° (sekitar 10 km), untuk mendapatkan cuaca saat ini dan prakiraan beberapa hari ke depan di sana; tidak ada hal lain yang dikirim bersamanya |
| **Harga emas dan perak** (cdn.jsdelivr.net, latest.currency-api.pages.dev: API kurs gratis fawazahmed0) | Hanya saat *Ambil harga dari internet* aktif (lembar zakat; aktif secara bawaan): saat Anda membuka lembar zakat, paling sering tiap 6 jam | Permintaan daftar harga emas dan perak hari itu, masing-masing dalam semua mata uang sekaligus; tidak ada yang dikirim tentang Anda, mata uang Anda, atau lembar Anda |
| **mp3quran.net** | Hanya saat Anda memakai pemutar Al-Qur'an, Mushaf, mode Hifz, atau Radio | Permintaan daftar qari (paling banyak sekali seminggu), surah yang Anda putar atau unduh, dan waktu ayat yang menyorot ayat yang sedang dibaca; di Radio, daftar stasiun (paling banyak sekali seminggu, saat Anda membuka Radio) dan stasiun yang Anda dengarkan, dialirkan dari qurango.net milik mereka |
| **EveryAyah.com** | Hanya dalam mode Hifz, untuk qari yang waktu ayatnya tidak dimiliki mp3quran.net | Permintaan ayat yang Anda ulang, satu file per ayat |
| **Quran for Android** (android.quran.com, files.quran.app) | Hanya saat Anda memilih terjemahan atau tafsir di Mushaf, atau gaya halaman cetak (Madani, Shamarly, IndoPak) | Permintaan file terjemahan itu atau gambar halaman itu, diunduh sekali |
| **Halaman Madinah 1441** (GitHub: rilis `mushaf-madani-1441` proyek ini) | Hanya saat Anda memilih gaya halaman Madinah 1441 di Mushaf | Permintaan gambar halaman itu dan posisi ayatnya (cetakan 1441 Kompleks Raja Fahd, disalin ke rilis proyek ini dengan izin Kompleks), diunduh sekali; tidak ada apa pun tentang Anda yang dikirim |
| **hisnmuslim.com** | Hanya saat Anda memutar doa (jendela Doa, tab Zikir, *Dengarkan* di kartu zikir, atau zikir pagi dan petang) atau mengunduh doa untuk dipakai offline | Permintaan rekaman yang Anda putar atau unduh (rekaman Hamad al-Duraihim, qari bawaan) |
| **IslamHouse.com** dan **archive.org** | Hanya saat Anda memilih qari doa lain (Sulayman al-Shuwaihi dan Walid Abu Ziyad dari IslamHouse; Abu Ahmad al-Shaydhmi dan qari aplikasi Dua & Zikr dari archive.org) dan memutar atau mengunduh rekamannya | Permintaan file rekaman |
| **Wikimedia Commons** (upload.wikimedia.org) | Hanya saat Anda memutar nama dari Asmaul Husna (atau kartu nama hari ini) atau mengunduh nama-nama itu untuk offline | Permintaan rekaman yang Anda putar atau unduh |
| **GitHub** | Saat Anda menambahkan azan dari pustaka online; dan, pada versi Mac yang diunduh dari GitHub, saat memeriksa pembaruan (setiap 6 jam, dengan pembaru Sparkle) | Permintaan file azan (dari rilis GitHub proyek ini), atau umpan (feed) pembaruan |
| **Pustaka hadis** (GitHub: rilis `hadith-data` proyek ini) | Hanya saat Anda membuka Hadis (Lainnya → Hadis, atau Hadis… di menu Mac): daftar filenya, paling sering seminggu sekali; serta hadis pilihan atau kitab yang Anda pilih untuk diunduh | Permintaan file tersebut (hadis pilihan HadeethEnc.com dan kitab-kitab fawazahmed0, disalin ke rilis proyek ini); tidak ada data tentang Anda yang dikirim, dan pencarian dilakukan di perangkat Anda |
| **Perpustakaan Islam** (GitHub: rilis `library-data` proyek ini) | Hanya saat Anda membuka Perpustakaan (Lainnya → Perpustakaan, atau Perpustakaan… di menu Mac): daftar bukunya, paling sering seminggu sekali; dan buku yang Anda pilih untuk diunduh | Permintaan untuk file tersebut (buku-buku, disalin ke rilis proyek ini dengan izin pemegang haknya); tidak ada informasi tentang Anda yang dikirim, dan pencarian dilakukan di perangkat Anda. Penanda, catatan, dan posisi baca hanya berpindah lewat sinkronisasi yang Anda aktifkan |
| **Situs web masjid Anda** (tautan yang Anda berikan) atau **islamic.app** (api.islamic.app) | Hanya saat *Waktu iqamah dari masjid Anda* aktif (Pengaturan → Iqamah): saat Anda menyimpan tautan, saat Anda mengetuk *Perbarui sekarang*, dan seminggu sekali | Permintaan jadwal iqamah di tautan itu (atau masjid itu di islamic.app); tidak ada hal lain yang dikirim |
| **Diyanet** (dinhizmetleri.diyanet.gov.tr; www.turkiye.gov.tr), **DITIB** (www.ditib.de), **JAIS** (e-khutbah.jais.gov.my), **JAKIM** (www.islam.gov.my), **Kementerian Wakaf Kuwait** (www.awqaf.gov.kw, content.awqaf.gov.kw), **Kementerian Habous Maroko** (www.habous.gov.ma), **Islamic Network** (sermons.islamic.network, cdn.islamic.network: the UAE's) | Hanya untuk *Khotbah pekan ini* di iPhone: saat Anda membukanya, dan saat Hari Ini menampilkan kartunya pada Kamis atau Jumat, untuk negara yang diikutinya (yang Anda pilih, atau negara kota yang ditampilkan, ditentukan di ponsel Anda); dan saat Anda membuka teks khotbah (untuk JAKIM dan Kuwait, halaman khotbah itu dulu, untuk menemukan PDF-nya), berkas Word, atau rekamannya | Permintaan daftar khotbah otoritas itu dan berkas yang Anda buka atau unduh; tidak ada apa pun tentang Anda atau lokasi Anda. Halaman Mesir dan Singapura dibuka di tampilan browser milik Salah Bar sendiri, seperti halaman web mana pun yang Anda kunjungi |
| **Google** (accounts.google.com, oauth2.googleapis.com, www.googleapis.com) | Hanya saat *Sinkronkan dengan Google Drive* aktif: ketika Anda masuk, dan setiap kali sinkronisasi | Proses masuk Anda, di halaman Google sendiri, dan file sinkronisasi yang dijelaskan di atas, ke dan dari Drive Anda sendiri; jika *Simpan Impor Saya di Google Drive* aktif, buku yang Anda impor beserta sampulnya |
| **Lembaga keagamaan negara Anda** (dinhizmetleri.diyanet.gov.tr beserta salinannya di e-Devlet www.turkiye.gov.tr, ditib.de, e-khutbah.jais.gov.my) | Hanya jika *Khutbah minggu ini* aktif (iPhone, iPad, dan Android): saat Anda membuka layarnya (paling sering sekali sejam), dan pada Kamis dan Jumat sampai khutbah minggu itu terbit | Permintaan daftar khutbah lembaga itu, serta PDF atau rekaman yang Anda buka atau unduh |
| **YouTube** (www.youtube.com) | Bersama daftar khutbah Turki (Diyanet), pada waktu yang sama | Permintaan feed publik kanal YouTube milik Salah Bar sendiri, untuk menemukan video khutbah minggu itu; tanpa akun, kunci, atau cookie |
| **Pemutar YouTube** (www.youtube-nocookie.com) | Hanya saat Anda mengetuk *Tonton* pada khutbah suatu minggu | Video diputar di pemutar YouTube dengan privasi yang ditingkatkan di dalam aplikasi; Salah Bar tidak mengirim apa pun tentang Anda, dan [kebijakan privasi Google](https://policies.google.com/privacy) berlaku untuk pemutar itu |

Tidak ada yang lain yang dihubungi. Tanzil.net (teks Al-Qur'an), Aladhan, dan
Diyanet (tabel waktu salat yang dipakai dalam pengujian aplikasi) disebutkan
sebagai sumber di dalam aplikasi, tetapi aplikasi tidak pernah terhubung ke
mereka: teks Al-Qur'an sudah disertakan di dalam aplikasi, dan waktu salat
dihitung di perangkat Anda, bukan diunduh. Satu-satunya pengecualian adalah daftar khutbah Jumat Diyanet (*Khutbah minggu ini*, di atas).

Menekan **Dukung Salah Bar** membuka Buy Me a Coffee atau GitHub Sponsors di
browser Anda, dan tautan ke Salah Bar untuk Android membuka Google Play. Yang
Anda lakukan di sana tunduk pada kebijakan privasi mereka; Salah Bar sendiri
tidak mengirim apa pun.

**Cuaca** (mati sampai Anda menyalakannya, di setiap perangkat). Langit di balik salat berikutnya dan di widget dihitung di perangkat dari waktu salat. Jika Anda menyalakan *Tampilkan cuaca* (Pengaturan → Tampilan), Salah Bar terlebih dahulu memberi tahu apa yang akan dikirim, lalu meminta cuaca saat ini dan prakiraan beberapa hari ke depan kepada Open-Meteo (open-meteo.com) untuk lokasi Anda yang dibulatkan ke 0,1° (sekitar 10 km), paling sering setiap 30 menit selama aplikasi terbuka (di Mac, selama berjalan), tanpa akun, kunci, cookie, atau pengenal. Jawabannya (suhu, awan, hujan, salju…) tetap di perangkat dan dibagikan ke widget-nya. Mematikan sakelar menghentikan permintaan dan menghapus jawaban terakhir. Ketentuan dan kebijakan privasi Open-Meteo berlaku untuk permintaan itu; data cuacanya berlisensi CC BY 4.0. Di App Store ini dinyatakan sebagai Lokasi Perkiraan, tidak terkait dengan Anda, tidak digunakan untuk pelacakan, untuk Fungsi Aplikasi, dan hanya selama sakelar menyala.

**Webhook** (Mac, Pengaturan → Lanjutan → Webhook) nonaktif secara bawaan: jika Anda mengaktifkannya, Salah Bar mengirim nama salat, waktunya dan iqamah, kota, serta tanggal Hijriah ke satu alamat yang Anda masukkan, pada waktu salat, pada pengingat sebelumnya, dan saat azan mulai dan berhenti. Alamat itu harus ada di jaringan Anda sendiri kecuali Anda mengaktifkan *Izinkan alamat internet*; pengembang tidak pernah melihatnya.

## Label privasi App Store

Untuk bagian "Privasi App" di App Store: Salah Bar tidak mengumpulkan data apa
pun dan tidak melacak apa pun. Akses lokasi, Health, kalender, dan foto hanya
dipakai di perangkat, seperti dijelaskan di atas, dan tidak pernah dikaitkan
dengan Anda atau dikirim ke pengembang.

## Anak-anak

Salah Bar tidak punya akun dan tidak meminta informasi pribadi dari siapa pun, termasuk anak-anak. Pengembang tidak menerima data dari siapa pun, selain waktu azan dari Amazon Echo yang ditautkan atau Google Home; profil Amazon Kids tidak dapat memakai skill Alexa.

## Perubahan

Jika kebijakan ini berubah, versi barunya akan diterbitkan di halaman ini
dengan tanggal baru.

## Kontak

Pertanyaan tentang privasi: buka isu (issue) di
https://github.com/be-liever95/salah-bar/issues.
