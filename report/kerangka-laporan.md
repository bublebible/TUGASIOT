# Kerangka Laporan Mini-SLR IoT

Judul usulan: **TinyML dan Edge AI pada IoT: Penerapan, Optimasi Model, dan Tantangannya**

- Nama: Friena Sellisya Saputri
- NIM: 23105702
- Mata kuliah: Internet of Things (IFT4133)
- Ketentuan format: A4, Times New Roman 12 pt, spasi 1,5; margin kiri dan atas 3 cm, kanan dan bawah 2,5 cm; isi 3-5 halaman di luar halaman judul dan daftar pustaka; nama berkas akhir `23105702_FrienaSellisyaSaputri_MiniSLR_IoT.pdf` di folder `report/`.

## 1. Pendahuluan

Isi yang ditulis:

- Latar belakang singkat: perangkat IoT menghasilkan data terus-menerus, tetapi pengiriman data mentah ke cloud menimbulkan latensi, biaya komunikasi, dan risiko privasi.
- TinyML dan Edge AI sebagai jawaban: inferensi model machine learning dijalankan langsung pada mikrokontroler atau perangkat edge yang sumber dayanya terbatas.
- Masalah: model deep learning umumnya besar dan berat, sedangkan memori, daya proses, dan energi perangkat IoT kecil.
- Dua Research Questions pilihan:
  - **RQ1:** Bagaimana TinyML/Edge AI diterapkan pada satu bidang IoT, dan apa model serta perangkat yang digunakan?
  - **RQ2:** Bagaimana teknik optimasi model (kuantisasi, pruning, distilasi) memengaruhi akurasi, memori, latensi, dan energi?

## 2. Metode

Isi yang ditulis:

- Database pencarian: IEEE Xplore, ACM Digital Library, ScienceDirect, SpringerLink, dan Google Scholar. Pencarian awal kandidat artikel dibantu AI, kemudian DOI setiap artikel diverifikasi dan artikel asli dibaca.
- Kata kunci:
  1. `TinyML Edge AI IoT application on-device inference`
  2. `model quantization pruning microcontroller accuracy latency energy`
- Kriteria inklusi: artikel jurnal atau prosiding konferensi terbitan 2022-2026; relevan dengan RQ1 atau RQ2; melaporkan model, perangkat, atau hasil pengukuran akurasi, memori, latensi, atau energi.
- Kriteria eksklusi: bukan artikel jurnal/prosiding; terbit sebelum 2022; hanya dokumentasi teknis atau situs resmi; tidak relevan dengan RQ.
- Jumlah artikel terpilih: 4 artikel utama dan 1 artikel cadangan.

## 3. Hasil: Tabel Ringkasan Literatur

| No. | Penulis/Tahun | Fokus Penelitian | Metode | Temuan Utama |
|---|---|---|---|---|
| 1 | Alajlan & Ibrahim, 2022 | Penerapan TinyML pada perangkat edge IoT berdaya sangat rendah | Tinjauan sistematis PRISMA terhadap 38 artikel | ANN, CNN, dan MobileNet-V1 paling sering memberi hasil terbaik; perangkat terbanyak keluarga STM32; contoh deteksi bahasa isyarat 98,84% dan deteksi masker 99,83% |
| 2 | Elhanashi et al., 2024 | Perkembangan, penerapan, dan keterbatasan TinyML pada perangkat IoT | Tinjauan literatur 2020-2023 dari Google Scholar, IEEE Xplore, dan PubMed | Penerapan pada kesehatan, pertanian, otomasi industri, dan pemantauan lingkungan; kuantisasi, pruning, dan distilasi penting untuk model ringan |
| 3 | Sadiq et al., 2024 | Deep learning skala ImageNet pada mikrokontroler dengan memori eksternal dan TinyOps | Eksperimen model mobile terkuantisasi 8-bit pada ARM Cortex-M STMicroelectronics | Akurasi sampai 6,7% lebih tinggi dan latensi 1,4 kali lebih cepat; energi per inferensi lebih kecil walaupun daya sesaat lebih besar |
| 4 | Khatoon et al., 2024 | Deteksi anomali jalan dengan Binary Neural Network teroptimasi | BNN dengan kuantisasi dan pruning pada ARM Cortex-M0, Massachusetts Roads Dataset | Memori aktivasi turun 28 kali, inferensi 3,6 kali lebih cepat, akurasi turun 2,5%; model akhir 2,3 KB, latensi 0,6 ms, akurasi 78,8% |

## 4. Pembahasan

Pembahasan ditulis membandingkan antarartikel untuk setiap RQ, bukan merangkum artikel satu per satu.

### 4.1 Pembahasan RQ1

Poin perbandingan:

- Bidang penerapan yang muncul: deteksi bahasa isyarat dan masker medis (Alajlan & Ibrahim), kesehatan, pertanian, otomasi industri, dan pemantauan lingkungan (Elhanashi et al.), klasifikasi citra skala ImageNet (Sadiq et al.), dan deteksi anomali jalan (Khatoon et al.).
- Model yang digunakan bergerak dari ANN/CNN/MobileNet pada tinjauan awal menuju model mobile terkuantisasi dan Binary Neural Network pada penelitian eksperimen terbaru.
- Perangkat yang digunakan didominasi mikrokontroler ARM Cortex-M, terutama keluarga STM32, dengan memori dari beberapa KB sampai beberapa MB.
- Persamaan temuan: inferensi lokal mengurangi latensi dan kebutuhan mengirim data mentah ke cloud.
- Perbedaan temuan: artikel tinjauan memetakan bidang dan perangkat secara luas, sedangkan artikel eksperimen membuktikan kinerja pada satu tugas dan perangkat tertentu.

### 4.2 Pembahasan RQ2

Poin perbandingan:

- Kuantisasi menurunkan presisi bobot dan aktivasi, misalnya dari float 32-bit ke integer 8-bit, sehingga ukuran model dan kebutuhan memori turun dengan penurunan akurasi yang kecil (Elhanashi et al.; Sadiq et al.).
- Pruning membuang koneksi neuron yang kurang penting sehingga komputasi dan memori turun; pada Khatoon et al. gabungan BNN, kuantisasi, dan pruning menurunkan memori aktivasi 28 kali dan mempercepat inferensi 3,6 kali dengan akurasi turun 2,5%.
- Distilasi pengetahuan disebut sebagai teknik kompresi penting pada tinjauan Elhanashi et al., tetapi belum diukur langsung pada dua artikel eksperimen yang dipilih.
- Latensi tidak selalu turun hanya karena model diperkecil: Sadiq et al. menunjukkan model yang dipaksa muat di memori internal justru berlatensi tinggi, sedangkan pemanfaatan memori eksternal dengan TinyOps memberi akurasi lebih tinggi dan latensi lebih rendah.
- Energi harus dinilai per inferensi, bukan hanya daya sesaat: model TinyOps berdaya sesaat sampai 2,2 kali lebih besar, tetapi energi per inferensinya lebih kecil karena latensinya jauh lebih rendah.
- Catatan kritis: angka kecepatan pada abstrak Khatoon et al. (naik 25%) tidak sama dengan angka rinci pada isi artikel (inferensi 3,6 kali lebih cepat), sehingga laporan memakai angka isi artikel beserta konteks pengukurannya.

## 5. Relevansi dengan Proyek IoT Penulis

Draf paragraf, sesuaikan dengan rincian proyek penulis sebelum dikumpulkan:

Proyek IoT penulis adalah penyiram tanaman otomatis. Edge AI cocok diterapkan pada proyek ini karena keputusan menyiram dapat diambil langsung pada perangkat berdasarkan data sensor, misalnya kelembapan tanah, suhu, dan intensitas cahaya, tanpa menunggu pengiriman data ke cloud. Pengambilan keputusan lokal membuat sistem tetap bekerja saat koneksi internet terganggu, mengurangi latensi, dan menghemat bandwidth serta energi komunikasi. Model yang dibutuhkan relatif kecil, misalnya regresi, decision tree, atau jaringan saraf kecil untuk memprediksi kebutuhan air tanaman, sehingga model tersebut dapat dioptimalkan dengan kuantisasi atau pruning agar muat pada mikrokontroler seperti ESP32. Tantangan utamanya adalah ketepatan pembacaan sensor, ketersediaan data pelatihan yang mewakili kondisi tanaman, dan pembaruan model apabila jenis tanaman atau kondisi lingkungan berubah.

## 6. Kesimpulan

Isi yang ditulis:

- Jawaban RQ1: TinyML/Edge AI diterapkan pada berbagai bidang IoT dengan model ANN, CNN, MobileNet, model mobile terkuantisasi, dan BNN pada mikrokontroler ARM Cortex-M, terutama STM32.
- Jawaban RQ2: kuantisasi dan pruning menurunkan memori dan latensi secara besar dengan penurunan akurasi yang relatif kecil; pengaruh energi harus dinilai per inferensi; distilasi berpotensi membantu tetapi buktinya pada artikel terpilih masih kualitatif.
- Tantangan yang masih terbuka: belum ada framework dan benchmark standar, memori dan daya proses terbatas, privasi data lokal, serta pembaruan model pada banyak perangkat.

## 7. AI Acknowledgement

Draf pernyataan, disesuaikan sebelum laporan dikumpulkan:

> Penulis menggunakan Muse (Caleb) sebagai alat bantu untuk menyusun kata kunci pencarian, memahami istilah dan bagian artikel yang sulit, merapikan tabel ringkasan literatur, dan memperbaiki bahasa. Kandidat artikel yang ditemukan dengan bantuan AI diverifikasi DOI-nya, artikel aslinya dibaca oleh penulis, dan seluruh isi laporan diperiksa serta disesuaikan oleh penulis sebelum dikumpulkan.

## Daftar Pustaka (IEEE)

[1] N. N. Alajlan and D. M. Ibrahim, "TinyML: Enabling of Inference Deep Learning Models on Ultra-Low-Power IoT Edge Devices for AI Applications," *Micromachines*, vol. 13, no. 6, p. 851, 2022, doi: 10.3390/mi13060851.

[2] A. Elhanashi, P. Dini, S. Saponara, and Q. Zheng, "Advancements in TinyML: Applications, Limitations, and Impact on IoT Devices," *Electronics*, vol. 13, no. 17, p. 3562, 2024, doi: 10.3390/electronics13173562.

[3] S. Sadiq, J. Hare, S. Craske, P. Maji, and G. Merrett, "Enabling ImageNet-Scale Deep Learning on MCUs for Accurate and Efficient Inference," *IEEE Internet of Things Journal*, vol. 11, no. 7, 2024, doi: 10.1109/JIOT.2023.3331654.

[4] A. Khatoon, W. Wang, A. Ullah, L. Li, and M. Wang, "Optimized Binary Neural Networks for Road Anomaly Detection: A TinyML Approach on Edge Devices," *Computers, Materials & Continua*, vol. 80, no. 1, pp. 527-546, 2024, doi: 10.32604/cmc.2024.051147.
