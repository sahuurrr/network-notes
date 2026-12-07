# Networking Fundamentals

Pelajari prinsip dasar jaringan komputer, model komunikasi, perangkat jaringan, serta teknologi yang menghubungkan berbagai sistem digital.

**Domain:** Networking  
**Level:** Pemula  
**Fokus:** Konsep jaringan, perangkat jaringan, dan model OSI

---

## 1. Apa Itu Jaringan Komputer?

Jaringan komputer menghubungkan dua perangkat atau lebih agar dapat bertukar informasi dan berbagi sumber daya.

Komunikasi berlangsung melalui media kabel maupun nirkabel dengan mengikuti protokol yang mengatur proses pengiriman dan penerimaan data.

Sumber daya yang umum dibagikan melalui jaringan meliputi:

- Berkas dan dokumen
- Printer serta perangkat bersama
- Akses internet
- Aplikasi dan layanan jaringan

### Mengapa Jaringan Komputer Penting?

Jaringan menjadi fondasi komunikasi digital modern. Teknologi ini mendukung kolaborasi, pemanfaatan sumber daya bersama, akses jarak jauh, serta pertukaran informasi antarsistem dari berbagai lokasi.

## 2. Model OSI

**Open Systems Interconnection (OSI) Model** merupakan kerangka konseptual yang membagi komunikasi jaringan menjadi tujuh lapisan.

Setiap lapisan memiliki tanggung jawab berbeda, mulai dari pengiriman sinyal hingga mendukung layanan yang digunakan aplikasi.

| Lapisan | Nama | Fungsi Utama |
|---|---|---|
| 7 | Application | Menyediakan layanan jaringan bagi aplikasi |
| 6 | Presentation | Mengatur representasi, format, dan enkripsi data |
| 5 | Session | Mengelola sesi komunikasi |
| 4 | Transport | Mendukung pengiriman data secara end-to-end |
| 3 | Network | Menangani pengalamatan logis dan routing paket |
| 2 | Data Link | Mengatur framing dan pengiriman dalam jaringan lokal |
| 1 | Physical | Mengirimkan bit melalui media fisik |

### Memahami Setiap Lapisan

- **Layer 7 – Application:** Menyediakan layanan jaringan yang digunakan aplikasi, seperti HTTP, DNS, dan SMTP.
- **Layer 6 – Presentation:** Mengatur representasi data, termasuk encoding, kompresi, dan enkripsi.
- **Layer 5 – Session:** Membentuk, mengelola, dan mengakhiri sesi komunikasi.
- **Layer 4 – Transport:** Mendukung komunikasi end-to-end melalui protokol seperti TCP dan UDP.
- **Layer 3 – Network:** Menggunakan alamat logis, seperti alamat IP, untuk meneruskan paket antarjaringan.
- **Layer 2 – Data Link:** Menyusun data menjadi frame dan menangani pengiriman lokal menggunakan alamat MAC.
- **Layer 1 – Physical:** Mengirimkan bit melalui kabel tembaga, serat optik, maupun gelombang radio.

### Mengapa Model OSI Penting?

Model OSI membantu memahami alur komunikasi sekaligus memberikan kerangka untuk menelusuri gangguan jaringan.

Contohnya:

- Gangguan koneksi fisik dan kabel — Layer 1.
- Masalah VLAN dan alamat MAC — Layer 2.
- Kesalahan alamat IP dan routing — Layer 3.
- Gangguan komunikasi TCP dan UDP — Layer 4.

Model ini berfungsi sebagai acuan, bukan gambaran mutlak setiap protokol atau perangkat dalam penerapan nyata. Beberapa teknologi dapat bekerja pada lebih dari satu lapisan.

## 3. Network Devices

**Network devices** merupakan komponen fisik maupun virtual yang mendukung komunikasi dalam jaringan. Perannya mencakup menghubungkan endpoint, meneruskan lalu lintas data, menerapkan kebijakan keamanan, dan menjalankan layanan.

### 3.1 Jenis-Jenis Perangkat Jaringan

| Perangkat | Fungsi Utama |
|---|---|
| Network Interface Card (NIC) | Menghubungkan host ke jaringan |
| Hub | Mengulang sinyal masuk ke port lainnya |
| Switch | Meneruskan Ethernet frame dalam LAN |
| Router | Meneruskan paket IP antarjaringan |
| Wireless Access Point (AP) | Menjembatani klien Wi-Fi ke jaringan |
| Firewall | Menerapkan kebijakan keamanan jaringan |
| Modem | Mengonversi sinyal pada teknologi akses tertentu |
| Optical Network Terminal (ONT) | Mengakhiri koneksi akses serat optik |
| Server | Menjalankan layanan dan menyediakan sumber daya jaringan |

### 3.2 Cara Kerja Perangkat Jaringan

**Network Interface Card (NIC)**

NIC menjadi antarmuka antara host dan jaringan. Komponen ini mendukung koneksi Ethernet atau Wi-Fi, baik dalam bentuk bawaan maupun perangkat tambahan.

**Hub**

Hub merupakan perangkat Layer 1 yang mengulang sinyal masuk ke seluruh port lainnya. Perangkat ini tidak mempelajari alamat MAC ataupun menentukan port tujuan berdasarkan alamat tersebut.

**Switch**

Switch umumnya bekerja pada Layer 2. Perangkat ini mempelajari alamat MAC sumber dan menggunakan MAC address table untuk meneruskan Ethernet frame melalui port yang sesuai.

Managed switch juga dapat mendukung VLAN, port security, dan Spanning Tree Protocol.

![Diagram arsitektur network switch](https://commons.wikimedia.org/wiki/Special:FilePath/Network-Switch-Architecture-Diagram.jpeg)

*Gambar 1. Arsitektur network switch.*

<small>Sumber: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Network-Switch-Architecture-Diagram.jpeg) · Destination8infinity · CC BY-SA 4.0.</small>

**Router**

Router umumnya bekerja pada Layer 3. Perangkat ini meneruskan paket IP antarjaringan berdasarkan informasi dalam routing table.

Penggunaannya mencakup koneksi antara jaringan lokal dan jaringan eksternal, termasuk internet.

**Wireless Access Point (AP)**

Access point menghubungkan klien Wi-Fi ke jaringan. Dalam konfigurasi infrastruktur yang umum, perangkat ini menjembatani komunikasi antara klien nirkabel dan LAN kabel.

**Firewall**

Firewall memantau serta mengendalikan lalu lintas berdasarkan kebijakan keamanan. Kemampuan inspeksinya bergantung pada teknologi dan konfigurasi yang digunakan.

**Modem dan Optical Network Terminal (ONT)**

Modem mengonversi sinyal pada teknologi akses tertentu, termasuk kabel dan DSL.

ONT mengakhiri koneksi optik pada jaringan fiber-to-the-premises. Fungsinya berbeda dari router, meskipun keduanya dapat ditempatkan dalam satu perangkat terintegrasi.

**Server**

Server menjalankan layanan bagi sistem lain, seperti DNS, DHCP, berbagi berkas, web hosting, dan autentikasi.

Istilah ini merujuk pada peran dalam sistem komputasi, bukan bentuk perangkat keras tertentu.

### 3.3 Perbedaan Switch dan Router

Keduanya menangani lalu lintas jaringan, tetapi menggunakan informasi pengalamatan yang berbeda dalam proses penerusan data.

| Aspek | Switch | Router |
|---|---|---|
| Lapisan OSI Utama | Layer 2 | Layer 3 |
| Alamat Utama | Alamat MAC | Alamat IP |
| Satuan Data | Ethernet frame | Paket IP |
| Peran Utama | Menghubungkan perangkat dalam LAN | Menghubungkan jaringan berbeda |
| Informasi Penerusan | MAC address table | Routing table |

Tabel tersebut menggambarkan fungsi yang umum dijumpai. Layer 3 switch juga dapat meneruskan lalu lintas IP, sedangkan perangkat jaringan terintegrasi dapat menggabungkan beberapa fungsi.

### 3.4 Hubungan Antarperangkat dalam Jaringan

Jaringan kantor berskala kecil dapat terdiri atas:

- ONT atau modem untuk koneksi ISP.
- Router untuk komunikasi dengan jaringan eksternal.
- Firewall untuk perlindungan lalu lintas data.
- Switch untuk koneksi kabel.
- Access point untuk jangkauan Wi-Fi.
- Server untuk menjalankan layanan internal.

Ilustrasi berikut menunjukkan salah satu contoh susunan fisik jaringan LAN.

![Topologi fisik jaringan LAN sederhana](https://commons.wikimedia.org/wiki/Special:FilePath/LAN-physicalTopology.png)

*Gambar 2. Topologi fisik jaringan LAN.*

<small>Sumber: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:LAN-physicalTopology.png) · Mattias.Campe · CC BY-SA 3.0 / GFDL 1.2 atau versi lebih baru.</small>

Rancangan sebenarnya menyesuaikan kebutuhan jaringan. Beberapa fungsi juga dapat digabungkan dalam satu perangkat.

### 3.5 Pengantar Network Topologies

**Network topology** atau topologi jaringan menggambarkan susunan perangkat beserta hubungan koneksinya. Representasi ini dapat menunjukkan tata letak fisik maupun jalur komunikasi secara logis.

Beberapa jenis topologi yang umum digunakan:

- **Bus:** Seluruh perangkat berbagi satu jalur komunikasi utama.
- **Star:** Setiap perangkat terhubung melalui satu titik pusat, biasanya switch.
- **Ring:** Perangkat membentuk jalur komunikasi tertutup.
- **Mesh:** Perangkat memiliki beberapa jalur koneksi.
- **Tree:** Beberapa segmen jaringan disusun secara hierarkis.

![Ilustrasi berbagai topologi jaringan komputer](https://commons.wikimedia.org/wiki/Special:FilePath/NetworkTopologies.svg)

*Gambar 3. Struktur umum topologi jaringan.*

<small>Sumber: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:NetworkTopologies.svg) · Malyszkz · Domain publik.</small>

### 3.6 Praktik — Membangun LAN Sederhana

**Tujuan:** Membuat LAN sederhana dan menguji komunikasi antara dua komputer.

**Perangkat yang dibutuhkan:**

- 1 switch Cisco Catalyst 2960
- 2 PC
- Kabel Ethernet

**Konfigurasi IP:**

| Perangkat | Alamat IP | Subnet Mask |
|---|---|---|
| PC0 | 192.168.10.10 | 255.255.255.0 |
| PC1 | 192.168.10.20 | 255.255.255.0 |

**Langkah praktik:**

1. Buat topologi menggunakan Cisco Packet Tracer.
2. Hubungkan kedua PC ke switch.
3. Atur alamat IP masing-masing komputer.
4. Uji konektivitas menggunakan perintah `ping`.
5. Amati MAC address table pada switch.

Default gateway belum diperlukan dalam pengujian awal karena kedua komputer berada dalam subnet IP yang sama.

### 3.7 Evaluasi Pemahaman

Jawab pertanyaan berikut berdasarkan pemahamanmu sendiri:

1. Apa yang membedakan switch dan router?
2. Mengapa komputer membutuhkan Network Interface Card?
3. Bagaimana proses pengiriman data antara dua komputer dalam LAN yang sama?
4. Apa perbedaan fungsi access point dan router?
5. Apa perbedaan topologi fisik dan topologi logis?

## 4. Catatan Pembelajaran Praktis

Knowledge Library ini menghimpun penjelasan teknis, contoh konfigurasi, referensi troubleshooting, dan latihan praktik.

Tujuannya adalah membangun kemampuan jaringan melalui pemahaman konsep dan penerapan langsung.

### Materi Terkait

- Cisco Switching
- VLAN Configuration
- IP Addressing and Subnetting
- Routing Fundamentals
- Network Troubleshooting

---

*Bagian dari koleksi Networking di Network Notes.*