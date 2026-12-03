# Cisco Switching

## Konfigurasi VLAN

Virtual LAN (VLAN) digunakan untuk memisahkan perangkat secara logis dalam jaringan switching. VLAN memungkinkan administrator jaringan membagi satu switch fisik menjadi beberapa broadcast domain yang terpisah secara logis.

VLAN meningkatkan segmentasi jaringan, menyederhanakan pengelolaan jaringan, dan membantu mengisolasi lalu lintas jaringan.

### Konfigurasi

Contoh berikut membuat VLAN 10 dan menetapkan port switch GigabitEthernet 0/1 sebagai access port.

```cisco
enable
configure terminal

vlan 10
 name MANAGEMENT
 exit

interface gigabitEthernet 0/1
 switchport mode access
 switchport access vlan 10
 exit

end
```

### Penjelasan Perintah

| Perintah | Deskripsi |
|---|---|
| `enable` | Masuk ke privileged EXEC mode |
| `configure terminal` | Masuk ke global configuration mode |
| `vlan 10` | Membuat VLAN 10 |
| `name MANAGEMENT` | Memberikan nama MANAGEMENT pada VLAN 10 |
| `interface gigabitEthernet 0/1` | Memilih interface switch |
| `switchport mode access` | Mengatur interface sebagai access port |
| `switchport access vlan 10` | Menetapkan interface ke VLAN 10 |
| `end` | Kembali ke privileged EXEC mode |

### Verifikasi

Gunakan perintah berikut untuk memverifikasi konfigurasi VLAN:

```cisco
show vlan brief
show interfaces gigabitEthernet 0/1 switchport
```

Perintah tersebut menampilkan database VLAN dan konfigurasi switchport.