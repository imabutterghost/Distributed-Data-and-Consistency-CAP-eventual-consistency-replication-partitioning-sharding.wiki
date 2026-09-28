Dokumen ini menjelaskan konsep dasar pengelolaan data terdistribusi dan konsistensi data pada sistem terdistribusi. Pembahasan mencakup CAP Theorem, Eventual Consistency, Replication, serta Partitioning/Sharding. Konsep-konsep tersebut digunakan untuk memahami bagaimana sistem dapat tetap tersedia dan mampu menangani pertumbuhan data ketika data dan layanan tersebar pada beberapa server atau node.

# Diagram Arsitektur
Berikut adalah gambaran sederhana bagaimana data dapat didistribusikan pada beberapa node dalam sebuah sistem:

<img width="620" height="620" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/c35ad245-23d8-4bd0-bfb1-ee2042ce7dd3" />

Dalam arsitektur tersebut, data tidak hanya disimpan pada satu server. Beberapa node dapat menyimpan salinan data atau bagian data tertentu. Pendekatan ini memungkinkan sistem meningkatkan kapasitas, menangani kegagalan node, dan melayani permintaan dari banyak pengguna.

# Konsep Distributed Data
Distributed Data adalah pendekatan penyimpanan data di mana data ditempatkan pada beberapa komputer atau node yang saling terhubung melalui jaringan.

Pada database tradisional, seluruh data dapat disimpan pada satu server. Namun, ketika jumlah pengguna dan volume data meningkat, satu server dapat menjadi bottleneck. Sistem kemudian dapat menggunakan beberapa node untuk membagi beban penyimpanan dan pemrosesan.

Terdapat dua pendekatan utama dalam mendistribusikan data:

Replication — membuat beberapa salinan data yang sama pada node berbeda.
Partitioning/Sharding — membagi data menjadi beberapa bagian dan menyimpan setiap bagian pada node yang berbeda.

Kedua pendekatan tersebut dapat digunakan secara bersamaan dalam sistem terdistribusi.

# CAP Theorem
CAP Theorem merupakan konsep penting dalam sistem terdistribusi. CAP menjelaskan tiga karakteristik yang berkaitan dengan sistem yang menyimpan data pada beberapa node:
## A. Consistency
Setiap pembacaan data akan mendapatkan data yang sama atau versi data yang sesuai dengan aturan konsistensi yang diterapkan.

Contohnya, jika sebuah data telah diperbarui, pengguna yang melakukan pembacaan pada node berbeda diharapkan mendapatkan nilai yang konsisten.
## B. Availability
Setiap request yang diterima oleh sistem mendapatkan response, meskipun terdapat sebagian node yang mengalami masalah.

Sistem tetap berusaha memberikan layanan kepada pengguna daripada menolak request.
## C. Partition Tolerance

Sistem tetap dapat beroperasi ketika terjadi gangguan komunikasi atau network partition antara beberapa node.

Dalam sistem terdistribusi, network partition merupakan kondisi yang perlu diperhitungkan karena node berkomunikasi melalui jaringan.

## Hubungan CAP
Secara sederhana:

<img width="415" height="415" alt="Frame 29" src="https://github.com/user-attachments/assets/906102e6-a47f-41c0-ac32-2a1145e75291" />

Ketika terjadi network partition, desain sistem harus menentukan bagaimana sistem menangani trade-off antara Consistency dan Availability.

Contohnya, sebuah sistem dapat memilih untuk menunggu sinkronisasi data agar konsistensi tetap terjaga, atau tetap melayani request meskipun beberapa node mungkin belum memiliki data terbaru.

# Eventual Consistency
Eventual Consistency adalah model konsistensi di mana data pada beberapa node tidak harus langsung sama setelah terjadi perubahan.

Node dapat memiliki nilai yang berbeda untuk sementara waktu. Namun, apabila tidak ada perubahan baru dan proses sinkronisasi berjalan dengan baik, seluruh replica pada akhirnya akan memiliki data yang sama.

Contoh:

Waktu 1

Node 1 : Saldo = Rp100.000
Node 2 : Saldo = Rp100.000


User melakukan update

Node 1 : Saldo = Rp75.000
Node 2 : Saldo = Rp100.000


Beberapa saat kemudian

Node 1 : Saldo = Rp75.000
Node 2 : Saldo = Rp75.000

Perbedaan sementara tersebut disebut sebagai consistency lag.

Model ini sering digunakan ketika sistem lebih mengutamakan availability dan kemampuan sistem untuk tetap beroperasi dibandingkan konsistensi yang harus langsung terlihat pada semua node.

# Replication
Replication adalah proses membuat dan mempertahankan salinan data pada beberapa node.

<img width="415" height="415" alt="Untitled Diagram drawio (1)" src="https://github.com/user-attachments/assets/ccbbe4e9-43f8-4c7a-b235-f7e2ecfd6068" />

Ketika data pada primary berubah, perubahan tersebut dikirim atau direplikasi ke node lainnya.

## Tujuan Replication
1. Fault Tolerance
Jika satu node mengalami kegagalan, salinan data masih tersedia pada node lainnya.

2. Read Scalability
Request pembacaan dapat dibagi ke beberapa replica sehingga beban primary database dapat dikurangi.

3. Availability
Sistem dapat tetap menyediakan data ketika salah satu node tidak dapat digunakan.

## Tantangan Replication
Replication juga menimbulkan masalah baru, terutama terkait konsistensi.

<img width="550" height="550" alt="Untitled Diagram drawio (2)" src="https://github.com/user-attachments/assets/5eea2e5c-da9b-4bfc-bf30-a6ce94498e65" />

Jika proses replication membutuhkan waktu, Replica 1 dan Replica 2 dapat memiliki data yang berbeda untuk sementara.

Hal ini menjadi salah satu alasan mengapa sistem terdistribusi perlu menentukan model konsistensi yang digunakan.

# Partitioning / Sharding
Partitioning adalah proses membagi data menjadi beberapa bagian sehingga setiap bagian dapat disimpan dan diproses secara terpisah.

Ketika partition dilakukan pada database yang berbeda secara horizontal, pendekatan tersebut sering disebut sebagai sharding.

<img width="510" height="510" alt="Untitled Diagram drawio (3)" src="https://github.com/user-attachments/assets/12f5f053-a650-4089-aac5-981773926945" />

Dengan pendekatan tersebut, setiap node hanya perlu menangani sebagian data.

## Contoh Sharding Berdasarkan ID

Misalnya terdapat 1 juta data pengguna.

Data dapat dibagi:
| Shard | Data |
| :--- | ---: |
| Shard 1 | User ID 1–333.333 |
| Shard 2 | User ID 333.334–666.666 |
| Shard 3 | User ID 666.667–1.000.000 |

Dengan demikian, data tidak harus ditampung oleh satu database.

## Keuntungan Sharding
Kapasitas penyimpanan dapat ditingkatkan dengan menambah node.
Beban query dapat dibagi ke beberapa server.
Sistem dapat menangani jumlah data yang lebih besar.
## Tantangan Sharding
Sharding juga menambah kompleksitas sistem. Beberapa operasi yang membutuhkan data dari banyak shard dapat menjadi lebih sulit karena sistem harus mengambil dan menggabungkan data dari beberapa node.

# Replication vs Partitioning
Keduanya sama-sama digunakan dalam distributed data, tetapi memiliki tujuan yang berbeda.
| Aspek | Replication | Partitioning / Sharding |
| --- | --- | --- |
| Konsep | Menyalin data | Membagi data |
| Isi setiap node | Data yang sama | Data yang berbeda |
| Tujuan utama | Availability & fault tolerance | Scalability |
| Contoh | Primary + Replica | Shard 1 + Shard 2 + Shard 3 |
| Risiko utama | Data tidak sinkron | Query antar-shard lebih kompleks |

Keduanya juga dapat digunakan secara bersamaan. 

<img width="1240" height="520" alt="Untitled Diagram drawio (4)" src="https://github.com/user-attachments/assets/a7f0775f-8665-413e-aed6-9a746188565b" />

Dalam arsitektur tersebut, sharding digunakan untuk membagi data, sedangkan replication digunakan untuk membuat salinan dari setiap shard.

# Workflow Sistem
Alur sederhana sistem distributed data dapat digambarkan sebagai berikut:
1. Client mengirim request
2. Load Balancer menentukan node
3. Request diteruskan ke database
4. Database menentukan shard
5. Data dibaca / diubah
6. Perubahan direplikasi
7. Replica melakukan sinkronisasi

Sebagai contoh, ketika pengguna mengubah profil:

1. Client mengirim request update.
2. Request diterima oleh server aplikasi.
3. Sistem menentukan shard tempat data pengguna berada.
4. Data diperbarui pada node utama.
5. Perubahan dikirim ke replica.
6. Replica melakukan sinkronisasi.
7. Setelah proses selesai, seluruh replica pada akhirnya memiliki data yang sama.

Jika sistem menggunakan eventual consistency, terdapat kemungkinan replica belum langsung memiliki data terbaru setelah proses update.

# Kenapa Menggunakan Distributed Data?
Pendekatan distributed data digunakan ketika kebutuhan sistem sudah melebihi kemampuan satu server atau ketika sistem membutuhkan availability yang lebih tinggi.

Beberapa alasan penggunaannya:
## 1. Scalability
Data dan workload dapat dibagi ke beberapa node sehingga kapasitas sistem dapat ditingkatkan dengan menambah server.

## 2. Availability
Ketika salah satu node mengalami kegagalan, node lain masih dapat melayani request tergantung desain sistem.

## 3. Fault Tolerance
Replication memungkinkan sistem memiliki salinan data sehingga kegagalan satu node tidak langsung menyebabkan kehilangan seluruh data.

## 4. Performance
Request dapat dibagi ke beberapa node sehingga beban tidak hanya ditangani oleh satu server.

## 5. Pengelolaan Data dalam Skala Besar
Sharding memungkinkan data dalam jumlah besar dibagi menjadi beberapa bagian sehingga lebih mudah dikelola oleh beberapa node.

# Ringkasan Konsep
Berikut merupakan ringkasan dari konsep-konsep utama yang digunakan dalam Distributed Data and Consistency.

| Konsep | Fungsi Utama | Masalah yang Ditangani |
| --- | --- | --- |
| **CAP Theorem** | Menjelaskan trade-off dalam sistem terdistribusi | Consistency, Availability, dan Partition Tolerance |
| **Eventual Consistency** | Mengatur bagaimana perubahan data disinkronkan antar-node | Perbedaan data sementara antar-node |
| **Replication** | Membuat dan mempertahankan salinan data | Availability dan fault tolerance |
| **Partitioning / Sharding** | Membagi data ke beberapa node | Scalability dan kapasitas penyimpanan |

# Kesimpulan
Distributed Data and Consistency merupakan bagian penting dalam perancangan sistem terdistribusi. Ketika data disimpan pada beberapa node, sistem perlu mempertimbangkan bagaimana data dibagi, bagaimana salinan data dikelola, serta bagaimana sistem menangani kegagalan jaringan dan node.

CAP Theorem membantu memahami hubungan antara consistency, availability, dan partition tolerance. Sementara itu, replication digunakan untuk menyediakan salinan data pada beberapa node, sedangkan partitioning/sharding digunakan untuk membagi data agar dapat diproses oleh beberapa node. Pada sistem yang menggunakan eventual consistency, perubahan data dapat membutuhkan waktu sebelum seluruh replica memiliki kondisi yang sama.

Dengan menggabungkan konsep-konsep tersebut, sistem dapat dirancang agar mampu menangani pertumbuhan jumlah data dan pengguna sekaligus tetap memiliki kemampuan untuk menghadapi kegagalan pada sebagian komponennya.