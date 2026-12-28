# TinyML dan Edge AI pada IoT: Penerapan, Optimasi Model, dan Tantangannya

**Mini Systematic Literature Review — Tugas Mandiri Internet of Things (IFT4133)**

Friena Sellisya Saputri
NIM: 23105702
Program Studi Informatika

## 1. Pendahuluan

Perangkat Internet of Things (IoT) digunakan pada berbagai bidang, seperti kesehatan, pertanian, otomasi industri, dan pemantauan lingkungan. Perangkat tersebut menghasilkan data secara terus-menerus. Pada cara konvensional, data mentah dikirim ke cloud untuk diproses. Cara ini menimbulkan beberapa masalah, yaitu keterlambatan respons atau latensi, biaya komunikasi, dan risiko kebocoran data pribadi. Masalah tersebut menjadi penting pada aplikasi yang membutuhkan keputusan cepat, misalnya pemantauan kesehatan, kendaraan otonom, dan deteksi kerusakan infrastruktur.

Tiny Machine Learning (TinyML) dan Edge AI merupakan jawaban atas masalah tersebut. TinyML menjalankan inferensi model machine learning secara langsung pada mikrokontroler atau perangkat edge yang sumber dayanya terbatas [1], [2]. Dengan cara ini, data diproses secara lokal pada perangkat. Perangkat dapat mengambil keputusan tanpa menunggu pengiriman data ke cloud. Keuntungan utamanya adalah latensi yang rendah, konsumsi energi yang kecil, dan perlindungan privasi yang lebih baik.

Walaupun demikian, penerapan TinyML tidak mudah. Model deep learning umumnya berukuran besar dan membutuhkan daya proses yang tinggi. Sebaliknya, mikrokontroler hanya memiliki memori yang kecil, daya proses yang rendah, dan energi yang terbatas. Oleh karena itu, model harus dioptimalkan agar dapat berjalan pada perangkat tersebut. Teknik optimasi yang umum digunakan adalah kuantisasi, pruning, dan distilasi pengetahuan [2].

Berdasarkan latar belakang tersebut, laporan ini menjawab dua pertanyaan penelitian berikut.

- **RQ1:** Bagaimana TinyML/Edge AI diterapkan pada satu bidang IoT, dan apa model serta perangkat yang digunakan?
- **RQ2:** Bagaimana teknik optimasi model (kuantisasi, pruning, distilasi) memengaruhi akurasi, memori, latensi, dan energi?

## 2. Metode

Laporan ini disusun sebagai mini systematic literature review. Pencarian artikel dilakukan dengan kata kunci berikut.

1. `TinyML Edge AI IoT application on-device inference`
2. `model quantization pruning microcontroller accuracy latency energy`

Database yang menjadi acuan pencarian adalah IEEE Xplore, ACM Digital Library, ScienceDirect, SpringerLink, dan Google Scholar. Pencarian awal kandidat artikel dibantu oleh AI. Setelah kandidat ditemukan, DOI setiap artikel diverifikasi dan artikel aslinya dibaca sebelum digunakan dalam laporan ini.

Kriteria inklusi yang digunakan adalah artikel jurnal atau prosiding konferensi terbitan tahun 2022 sampai 2026, relevan dengan RQ1 atau RQ2, serta melaporkan model, perangkat, atau hasil pengukuran akurasi, memori, latensi, atau energi. Kriteria eksklusi yang digunakan adalah artikel yang bukan jurnal atau prosiding, terbit sebelum tahun 2022, hanya berupa dokumentasi teknis atau situs resmi, dan tidak relevan dengan pertanyaan penelitian.

Berdasarkan kriteria tersebut, empat artikel utama dipilih untuk dianalisis. Dua artikel berupa tinjauan literatur, yaitu Alajlan dan Ibrahim [1] serta Elhanashi et al. [2]. Dua artikel lainnya berupa penelitian eksperimen, yaitu Sadiq et al. [3] dan Khatoon et al. [4]. Satu artikel cadangan juga dicatat dalam search log untuk digunakan apabila diperlukan.

## 3. Hasil

Tabel 1 menunjukkan ringkasan empat artikel yang dianalisis dalam laporan ini.

**Tabel 1. Ringkasan Literatur**

| No. | Penulis/Tahun | Fokus Penelitian | Metode | Temuan Utama |
|---|---|---|---|---|
| 1 | Alajlan & Ibrahim, 2022 | Penerapan TinyML pada perangkat edge IoT berdaya sangat rendah | Tinjauan sistematis PRISMA terhadap 38 artikel | ANN, CNN, dan MobileNet-V1 paling sering memberi hasil terbaik; perangkat terbanyak keluarga STM32; deteksi bahasa isyarat mencapai 98,84% dan deteksi masker mencapai 99,83% |
| 2 | Elhanashi et al., 2024 | Perkembangan, penerapan, dan keterbatasan TinyML pada perangkat IoT | Tinjauan literatur 2020-2023 dari Google Scholar, IEEE Xplore, dan PubMed | Penerapan pada kesehatan, pertanian, otomasi industri, dan pemantauan lingkungan; kuantisasi, pruning, dan distilasi penting untuk model ringan |
| 3 | Sadiq et al., 2024 | Deep learning skala ImageNet pada mikrokontroler dengan memori eksternal dan TinyOps | Eksperimen model mobile terkuantisasi 8-bit pada ARM Cortex-M STMicroelectronics | Akurasi sampai 6,7% lebih tinggi dan latensi 1,4 kali lebih cepat; energi per inferensi lebih kecil walaupun daya sesaat lebih besar |
| 4 | Khatoon et al., 2024 | Deteksi anomali jalan dengan Binary Neural Network teroptimasi | BNN dengan kuantisasi dan pruning pada ARM Cortex-M0, Massachusetts Roads Dataset | Memori aktivasi turun 28 kali, inferensi 3,6 kali lebih cepat, akurasi turun 2,5%; model akhir 2,3 KB, latensi 0,6 ms, akurasi 78,8% |

## 4. Pembahasan

### 4.1 Penerapan TinyML/Edge AI pada Bidang IoT (RQ1)

Keempat artikel menunjukkan bahwa TinyML diterapkan pada bidang IoT yang beragam. Alajlan dan Ibrahim [1] menemukan penerapan seperti deteksi bahasa isyarat, pengenalan tulisan tangan, deteksi masker medis, dan pengenalan gestur. Elhanashi et al. [2] menyebutkan bidang yang lebih luas, yaitu kesehatan, pertanian, otomasi industri, dan pemantauan lingkungan. Sadiq et al. [3] menerapkan deep learning untuk klasifikasi citra skala ImageNet pada mikrokontroler. Khatoon et al. [4] menerapkan TinyML untuk mendeteksi anomali jalan, seperti retak dan kerusakan, dari citra penginderaan jauh. Persamaan dari keempat artikel tersebut adalah inferensi dilakukan secara lokal pada perangkat. Cara ini mengurangi latensi dan mengurangi kebutuhan pengiriman data mentah ke cloud.

Model yang digunakan juga menunjukkan perkembangan. Pada tinjauan Alajlan dan Ibrahim [1], model yang paling sering memberikan hasil terbaik adalah Artificial Neural Network (ANN) sebesar 21%, Convolutional Neural Network (CNN) sebesar 12%, dan MobileNet-V1 sebesar 6%. Elhanashi et al. [2] menekankan model ringan seperti MobileNet dan EfficientNet serta tools pendukung seperti TensorFlow Lite for Microcontrollers, uTensor, dan Edge Impulse. Pada penelitian eksperimen yang lebih baru, Sadiq et al. [3] menggunakan model mobile seperti ProxylessNAS, MNASNet, MobileNetV3, EfficientNet, dan MCUNet yang diskalakan dan dikuantisasi 8-bit. Khatoon et al. [4] menggunakan Binary Neural Network (BNN) dengan bobot dan aktivasi biner. Perkembangan ini menunjukkan bahwa model TinyML bergerak dari model umum menuju model yang dirancang khusus agar ringan dan sesuai dengan perangkat.

Perangkat yang digunakan didominasi oleh mikrokontroler ARM Cortex-M. Alajlan dan Ibrahim [1] menemukan perangkat keluarga STM32 sebagai perangkat yang paling sering digunakan, terutama STM32-F746ZG dan STM32-H743ZI2. Sadiq et al. [3] melakukan eksperimen pada mikrokontroler STMicroelectronics L552, F469, F746, dan H743 dengan tambahan memori eksternal berupa SDRAM dan NOR Flash. Khatoon et al. [4] menargetkan ARM Cortex-M0 yang berdaya sangat rendah. Perbedaan perangkat tersebut menunjukkan bahwa pilihan perangkat bergantung pada kebutuhan aplikasi. Aplikasi citra yang berat membutuhkan memori yang lebih besar, sedangkan aplikasi deteksi sederhana dapat berjalan pada mikrokontroler yang sangat kecil.

Perbedaan utama antarartikel terletak pada jenis buktinya. Artikel tinjauan [1], [2] memetakan bidang, model, dan perangkat secara luas. Artikel eksperimen [3], [4] membuktikan kinerja TinyML pada satu tugas dan perangkat tertentu dengan angka pengukuran. Kedua jenis artikel tersebut saling melengkapi. Artikel tinjauan memberikan gambaran umum, sedangkan artikel eksperimen memberikan bukti kuantitatif.

### 4.2 Pengaruh Teknik Optimasi Model (RQ2)

Kuantisasi adalah teknik optimasi yang paling konsisten dibahas oleh keempat artikel. Kuantisasi menurunkan presisi bobot dan aktivasi model, misalnya dari float 32-bit menjadi integer 8-bit. Elhanashi et al. [2] menyatakan bahwa kuantisasi memperkecil ukuran model, mempercepat inferensi, dan mengurangi konsumsi daya tanpa penurunan akurasi yang berarti. Sadiq et al. [3] menggunakan kuantisasi 8-bit pada seluruh model eksperimennya. Khatoon et al. [4] melangkah lebih jauh dengan BNN yang bobot dan aktivasinya dibuat biner. Hasilnya, memori aktivasi turun 28 kali dan memori bobot turun 7,5 kali, sedangkan akurasi hanya turun 2,5% [4]. Temuan tersebut menunjukkan bahwa kuantisasi memberikan penghematan memori yang besar dengan pengorbanan akurasi yang relatif kecil.

Pruning membuang koneksi neuron yang kurang penting pada jaringan. Khatoon et al. [4] menggabungkan pruning dengan kuantisasi pada BNN. Gabungan teknik tersebut membuat inferensi menjadi 3,6 kali lebih cepat dan model akhir hanya berukuran 2,3 KB dengan latensi 0,6 ms dan akurasi 78,8% [4]. Elhanashi et al. [2] juga menyebutkan pruning dan distilasi pengetahuan sebagai teknik kompresi yang penting. Akan tetapi, pengaruh distilasi belum diukur secara langsung pada dua artikel eksperimen yang dipilih. Oleh karena itu, bukti mengenai distilasi dalam laporan ini masih bersifat kualitatif dan membutuhkan penelitian lanjutan.

Pengaruh optimasi terhadap latensi tidak selalu sederhana. Sadiq et al. [3] menunjukkan bahwa model yang dipaksa muat pada memori internal mikrokontroler justru memiliki akurasi yang rendah dan latensi yang tinggi. Penyebabnya adalah arsitektur model menjadi tidak efisien karena dibatasi oleh ukuran memori internal. Sebagai jalan keluar, Sadiq et al. [3] memanfaatkan memori eksternal yang besar dan mempercepat inferensi dengan framework TinyOps. Hasilnya, akurasi naik sampai 6,7% dan latensi menjadi 1,4 kali lebih cepat dibandingkan pendekatan memori internal terbaik sebelumnya. Temuan ini menunjukkan bahwa optimasi tidak hanya berarti memperkecil model. Optimasi juga berarti menyesuaikan model dan perangkat lunak inferensi dengan arsitektur perangkat.

Pengaruh optimasi terhadap energi harus dinilai secara hati-hati. Sadiq et al. [3] menemukan bahwa model TinyOps memiliki daya sesaat sampai 2,2 kali lebih besar daripada model memori internal. Akan tetapi, energi per inferensinya justru lebih kecil karena latensinya 1,4 sampai 3,7 kali lebih rendah. Artinya, perangkat yang dayanya lebih besar belum tentu lebih boros. Konsumsi energi ditentukan oleh daya dan lama waktu inferensi. Oleh karena itu, energi per inferensi adalah ukuran yang lebih tepat untuk menilai efisiensi perangkat edge.

Satu catatan kritis perlu disampaikan mengenai artikel Khatoon et al. [4]. Angka kecepatan inferensi pada abstrak artikel tersebut tidak sama dengan angka rinci pada isi artikel. Abstrak menyebutkan kenaikan kecepatan sebesar 25%, sedangkan isi artikel menyebutkan inferensi yang 3,6 kali lebih cepat. Laporan ini menggunakan angka dari isi artikel beserta konteks pengukurannya. Perbedaan tersebut menunjukkan pentingnya membaca artikel asli secara menyeluruh dan tidak hanya mengandalkan abstrak.

## 5. Relevansi dengan Proyek IoT Penulis

Proyek IoT penulis adalah penyiram tanaman otomatis. Edge AI cocok diterapkan pada proyek ini karena keputusan menyiram dapat diambil langsung pada perangkat berdasarkan data sensor, misalnya kelembapan tanah, suhu, dan intensitas cahaya, tanpa menunggu pengiriman data ke cloud. Pengambilan keputusan lokal membuat sistem tetap bekerja saat koneksi internet terganggu, mengurangi latensi, dan menghemat bandwidth serta energi komunikasi. Model yang dibutuhkan relatif kecil, misalnya regresi, decision tree, atau jaringan saraf kecil untuk memprediksi kebutuhan air tanaman, sehingga model tersebut dapat dioptimalkan dengan kuantisasi atau pruning agar muat pada mikrokontroler seperti ESP32. Tantangan utamanya adalah ketepatan pembacaan sensor, ketersediaan data pelatihan yang mewakili kondisi tanaman, dan pembaruan model apabila jenis tanaman atau kondisi lingkungan berubah.

## 6. Kesimpulan

Berdasarkan empat artikel yang dianalisis, TinyML dan Edge AI telah diterapkan pada berbagai bidang IoT, seperti kesehatan, pertanian, otomasi industri, pemantauan lingkungan, klasifikasi citra, dan deteksi anomali jalan. Model yang digunakan meliputi ANN, CNN, MobileNet, model mobile terkuantisasi, dan Binary Neural Network. Perangkat yang digunakan didominasi oleh mikrokontroler ARM Cortex-M, terutama keluarga STM32. Inferensi lokal pada perangkat terbukti mengurangi latensi dan kebutuhan pengiriman data mentah ke cloud.

Teknik optimasi model berpengaruh besar terhadap kinerja TinyML. Kuantisasi dan pruning menurunkan kebutuhan memori dan latensi secara signifikan dengan penurunan akurasi yang relatif kecil. Pengaruh energi harus dinilai dari energi per inferensi, bukan hanya daya sesaat. Distilasi pengetahuan berpotensi membantu, tetapi buktinya pada artikel yang dipilih masih kualitatif. Tantangan yang masih terbuka adalah belum adanya framework dan benchmark yang standar, keterbatasan memori dan daya proses, privasi data lokal, serta pembaruan model pada banyak perangkat yang tersebar.

## 7. AI Acknowledgement

Penulis menggunakan Muse (Caleb) sebagai alat bantu untuk menyusun kata kunci pencarian, memahami istilah dan bagian artikel yang sulit, merapikan tabel ringkasan literatur, dan memperbaiki bahasa. Kandidat artikel yang ditemukan dengan bantuan AI diverifikasi DOI-nya, artikel aslinya dibaca oleh penulis, dan seluruh isi laporan diperiksa serta disesuaikan oleh penulis sebelum dikumpulkan.

## Daftar Pustaka

[1] N. N. Alajlan and D. M. Ibrahim, "TinyML: Enabling of Inference Deep Learning Models on Ultra-Low-Power IoT Edge Devices for AI Applications," *Micromachines*, vol. 13, no. 6, p. 851, 2022, doi: 10.3390/mi13060851.

[2] A. Elhanashi, P. Dini, S. Saponara, and Q. Zheng, "Advancements in TinyML: Applications, Limitations, and Impact on IoT Devices," *Electronics*, vol. 13, no. 17, p. 3562, 2024, doi: 10.3390/electronics13173562.

[3] S. Sadiq, J. Hare, S. Craske, P. Maji, and G. Merrett, "Enabling ImageNet-Scale Deep Learning on MCUs for Accurate and Efficient Inference," *IEEE Internet of Things Journal*, vol. 11, no. 7, 2024, doi: 10.1109/JIOT.2023.3331654.

[4] A. Khatoon, W. Wang, A. Ullah, L. Li, and M. Wang, "Optimized Binary Neural Networks for Road Anomaly Detection: A TinyML Approach on Edge Devices," *Computers, Materials & Continua*, vol. 80, no. 1, pp. 527-546, 2024, doi: 10.32604/cmc.2024.051147.
