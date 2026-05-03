# 📡 Telecommunication Company Network Topology Project

## 📌 Deskripsi
Project ini merupakan simulasi topologi jaringan pada sebuah perusahaan telekomunikasi yang dirancang untuk mendukung operasional berbagai divisi seperti resepsionis, marketing, sales, dan engineer. Jaringan ini mengimplementasikan segmentasi, konektivitas wireless, serta routing untuk memastikan komunikasi yang efisien dan aman antar bagian.

## 🧩 Topologi Jaringan
Topologi terdiri dari:
- Router (sebagai penghubung antar network)
- Switch (sebagai distribusi jaringan)
- Wireless Access Point (WLAN)
- Server (pusat layanan data)
- End devices (PC/Laptop)
- Segmentasi user berdasarkan divisi

## 👥 Pembagian Pengguna
Jaringan dibagi menjadi beberapa bagian:
- Resepsionis
- Marketing
- Sales
- Engineer

Setiap divisi berada dalam jaringan yang terpisah untuk meningkatkan keamanan dan manajemen traffic.

## ⚙️ Konfigurasi yang Digunakan

### VLAN (Virtual Local Area Network)
- Digunakan untuk memisahkan jaringan tiap divisi
- Contoh:
  - VLAN 10 → Resepsionis  
  - VLAN 20 → Marketing  
  - VLAN 30 → Sales  
  - VLAN 40 → Engineer  
- Meningkatkan keamanan dan efisiensi jaringan

### WLAN (Wireless Local Area Network)
- Access Point digunakan untuk koneksi wireless
- Memungkinkan mobilitas user dalam area kantor

### DHCP (Optional jika digunakan)
- Memberikan IP address secara otomatis ke client
- Mempermudah pengelolaan jaringan

### IP Route (Static Routing)
- Digunakan untuk mengatur jalur komunikasi antar jaringan
- Memastikan setiap VLAN dapat berkomunikasi sesuai kebutuhan

### Server
- Digunakan sebagai pusat layanan (misalnya file server / web server)
- Dapat diakses oleh seluruh divisi sesuai konfigurasi jaringan

## 🎯 Tujuan Project
- Memahami implementasi jaringan pada perusahaan telekomunikasi
- Menerapkan VLAN untuk segmentasi berdasarkan divisi
- Menggunakan WLAN untuk konektivitas fleksibel
- Mengimplementasikan routing statis (IP route)
- Mengelola akses ke server secara terpusat
