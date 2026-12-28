# TinyML dan Edge AI pada IoT: Penerapan, Optimasi Model, dan Tantangannya

**Mini Systematic Literature Review — Tugas Mandiri Internet of Things (IFT4133)**

Friena Sellisya Saputri
NIM: 23105702
Program Studi Informatika

## 1. Pendahuluan

Perangkat Internet of Things (IoT) digunakan pada berbagai bidang, seperti kesehatan, pertanian, otomasi industri, dan pemantauan lingkungan. Pada cara konvensional, data mentah dari perangkat dikirim ke cloud untuk diproses. Cara ini menimbulkan keterlambatan respons atau latensi, biaya komunikasi, dan risiko kebocoran data pribadi, terutama pada aplikasi yang membutuhkan keputusan cepat.

Tiny Machine Learning (TinyML) dan Edge AI merupakan jawaban atas masalah tersebut. TinyML menjalankan inferensi model machine learning secara langsung pada mikrokontroler atau perangkat edge yang sumber dayanya terbatas [1], [2]. Data diproses secara lokal, sehingga perangkat dapat mengambil keputusan tanpa menunggu cloud, dengan latensi rendah, konsumsi energi kecil, dan privasi yang lebih baik.

Walaupun demikian, penerapan TinyML tidak mudah. Model deep learning umumnya berukuran besar dan membutuhkan daya proses tinggi, sedangkan mikrokontroler memiliki memori kecil, daya proses rendah, dan energi terbatas. Oleh karena itu, model harus dioptimalkan, antara lain dengan kuantisasi, pruning, dan distilasi pengetahuan [2].

Berdasarkan latar belakang tersebut, laporan ini menjawab dua pertanyaan penelitian berikut.

- **RQ1:** Bagaimana TinyML/Edge AI diterapkan pada satu bidang IoT, dan apa model serta perangkat yang digunakan?
- **RQ2:** Bagaimana teknik optimasi model (kuantisasi, pruning, distilasi) memengaruhi akurasi, memori, latensi, dan energi?

## 2. Metode

Laporan ini disusun sebagai mini systematic literature review. Pencarian artikel dilakukan dengan kata kunci berikut.

1. `TinyML Edge AI IoT application on-device inference`
2. `model quantization pruning microcontroller accuracy latency energy`

Database yang menjadi acuan pencarian adalah IEEE Xplore, ACM Digital Library, ScienceDirect, SpringerLink, dan Google Scholar. Pencarian awal kandidat artikel dibantu oleh AI. Setelah kandidat ditemukan, DOI setiap artikel diverifikasi dan artikel aslinya dibaca sebelum digunakan dalam laporan ini.

Kriteria inklusi adalah artikel jurnal atau prosiding terbitan 2022-2026, relevan dengan RQ1 atau RQ2, serta melaporkan model, perangkat, atau hasil pengukuran akurasi, memori, latensi, atau energi. Kriteria eksklusi adalah artikel bukan jurnal/prosiding, terbit sebelum 2022, hanya dokumentasi teknis, dan tidak relevan dengan pertanyaan penelitian.

Berdasarkan kriteria tersebut, empat artikel utama dipilih: dua tinjauan literatur [1], [2] dan dua penelitian eksperimen [3], [4]. Satu artikel cadangan juga dicatat dalam search log.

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

Keempat artikel menunjukkan penerapan TinyML yang beragam: deteksi bahasa isyarat, tulisan tangan, masker medis, dan gestur [1]; kesehatan, pertanian, otomasi industri, dan pemantauan lingkungan [2]; klasifikasi citra skala ImageNet [3]; serta deteksi anomali jalan dari citra penginderaan jauh [4]. Persamaannya, inferensi dilakukan secara lokal pada perangkat sehingga latensi dan pengiriman data mentah ke cloud berkurang.

Model yang digunakan juga berkembang. Alajlan dan Ibrahim [1] menemukan ANN (21%), CNN (12%), dan MobileNet-V1 (6%) paling sering memberi hasil terbaik. Elhanashi et al. [2] menekankan model ringan seperti MobileNet dan EfficientNet serta tools seperti TensorFlow Lite for Microcontrollers dan Edge Impulse. Sadiq et al. [3] menggunakan model mobile terkuantisasi 8-bit, sedangkan Khatoon et al. [4] menggunakan Binary Neural Network (BNN). Model TinyML bergerak dari model umum menuju model yang dirancang khusus agar ringan dan sesuai perangkat.

Perangkat yang digunakan didominasi mikrokontroler ARM Cortex-M, terutama keluarga STM32 [1]. Sadiq et al. [3] bereksperimen pada STM32 L552, F469, F746, dan H743 dengan memori eksternal SDRAM dan NOR Flash, sedangkan Khatoon et al. [4] menargetkan ARM Cortex-M0 berdaya sangat rendah. Pilihan perangkat bergantung pada kebutuhan aplikasi: aplikasi citra berat membutuhkan memori lebih besar, sedangkan deteksi sederhana cukup memakai mikrokontroler sangat kecil.

Perbedaan utama antarartikel terletak pada jenis buktinya. Artikel tinjauan [1], [2] memetakan bidang, model, dan perangkat secara luas, sedangkan artikel eksperimen [3], [4] membuktikan kinerja pada satu tugas dan perangkat tertentu. Keduanya saling melengkapi sebagai gambaran umum dan bukti kuantitatif.

### 4.2 Pengaruh Teknik Optimasi Model (RQ2)

Kuantisasi menurunkan presisi bobot dan aktivasi model, misalnya dari float 32-bit menjadi integer 8-bit. Elhanashi et al. [2] menyatakan kuantisasi memperkecil model, mempercepat inferensi, dan mengurangi daya tanpa penurunan akurasi yang berarti. Sadiq et al. [3] memakai kuantisasi 8-bit pada seluruh modelnya. Khatoon et al. [4] melangkah lebih jauh dengan BNN biner: memori aktivasi turun 28 kali dan memori bobot turun 7,5 kali, sedangkan akurasi hanya turun 2,5%. Kuantisasi memberi penghematan memori besar dengan pengorbanan akurasi yang relatif kecil.

Pruning membuang koneksi neuron yang kurang penting. Gabungan pruning dan kuantisasi pada BNN Khatoon et al. [4] membuat inferensi 3,6 kali lebih cepat, dengan model akhir 2,3 KB, latensi 0,6 ms, dan akurasi 78,8%. Elhanashi et al. [2] juga menyebut distilasi pengetahuan sebagai teknik kompresi penting, tetapi pengaruhnya belum diukur langsung pada dua artikel eksperimen terpilih sehingga buktinya masih kualitatif.

Pengaruh optimasi terhadap latensi tidak selalu sederhana. Sadiq et al. [3] menunjukkan model yang dipaksa muat pada memori internal justru berakurasi rendah dan berlatensi tinggi karena arsitekturnya menjadi tidak efisien. Pemanfaatan memori eksternal dengan framework TinyOps menaikkan akurasi sampai 6,7% dan mempercepat latensi 1,4 kali. Optimasi tidak hanya berarti memperkecil model, tetapi juga menyesuaikan model dan perangkat lunak inferensi dengan arsitektur perangkat.

Pengaruh energi harus dinilai hati-hati. Model TinyOps Sadiq et al. [3] berdaya sesaat sampai 2,2 kali lebih besar, tetapi energi per inferensinya lebih kecil karena latensinya 1,4 sampai 3,7 kali lebih rendah. Perangkat berdaya lebih besar belum tentu lebih boros; energi per inferensi adalah ukuran yang lebih tepat.

Satu catatan kritis perlu disampaikan mengenai artikel Khatoon et al. [4]. Angka kecepatan inferensi pada abstrak artikel tersebut tidak sama dengan angka rinci pada isi artikel. Abstrak menyebutkan kenaikan kecepatan sebesar 25%, sedangkan isi artikel menyebutkan inferensi yang 3,6 kali lebih cepat. Laporan ini menggunakan angka dari isi artikel beserta konteks pengukurannya. Perbedaan tersebut menunjukkan pentingnya membaca artikel asli secara menyeluruh dan tidak hanya mengandalkan abstrak.

## 5. Relevansi dengan Proyek IoT Penulis

Proyek IoT penulis adalah prototipe sistem penyiraman tanaman otomatis berbasis Arduino Uno R3 dan sensor kelembapan tanah, dengan relay satu kanal dan pompa mini sebagai aktuator. Edge AI cocok diterapkan pada proyek ini karena keputusan menyiram dapat diambil langsung pada perangkat berdasarkan pembacaan sensor kelembapan tanah, tanpa menunggu pengiriman data ke cloud. Pengambilan keputusan lokal membuat sistem tetap bekerja tanpa koneksi internet, mengurangi latensi, dan menghemat energi komunikasi. Akan tetapi, memori Arduino Uno sangat terbatas, sehingga model yang digunakan harus sangat kecil, misalnya decision tree sederhana atau model terkuantisasi untuk memprediksi kebutuhan air tanaman. Tantangan utamanya adalah ketepatan pembacaan sensor, ketersediaan data pelatihan yang mewakili kondisi tanaman, dan pembaruan model apabila jenis tanaman atau kondisi lingkungan berubah.

## 6. Kesimpulan

TinyML dan Edge AI telah diterapkan pada kesehatan, pertanian, otomasi industri, pemantauan lingkungan, klasifikasi citra, dan deteksi anomali jalan, dengan model ANN, CNN, MobileNet, model mobile terkuantisasi, dan BNN pada mikrokontroler ARM Cortex-M, terutama STM32. Inferensi lokal mengurangi latensi dan pengiriman data mentah ke cloud.

Teknik optimasi model berpengaruh besar terhadap kinerja TinyML. Kuantisasi dan pruning menurunkan kebutuhan memori dan latensi secara signifikan dengan penurunan akurasi yang relatif kecil. Pengaruh energi harus dinilai dari energi per inferensi, bukan hanya daya sesaat. Distilasi pengetahuan berpotensi membantu, tetapi buktinya pada artikel yang dipilih masih kualitatif. Tantangan yang masih terbuka adalah belum adanya framework dan benchmark yang standar, keterbatasan memori dan daya proses, privasi data lokal, serta pembaruan model pada banyak perangkat yang tersebar.

## 7. AI Acknowledgement

Dalam penyusunan laporan ini, penulis menggunakan teknologi Artificial Intelligence (AI), yaitu Muse (Caleb), untuk membantu menyusun kata kunci pencarian, memahami istilah dan bagian artikel yang sulit, merapikan tabel ringkasan literatur, dan memperbaiki bahasa. Seluruh artikel dan referensi telah diperiksa serta diverifikasi melalui sumber aslinya. Analisis, interpretasi hasil kajian, sintesis literatur, dan kesimpulan merupakan tanggung jawab penulis.

## Daftar Pustaka

[1] N. N. Alajlan and D. M. Ibrahim, "TinyML: Enabling of Inference Deep Learning Models on Ultra-Low-Power IoT Edge Devices for AI Applications," *Micromachines*, vol. 13, no. 6, p. 851, 2022, doi: 10.3390/mi13060851.

[2] A. Elhanashi, P. Dini, S. Saponara, and Q. Zheng, "Advancements in TinyML: Applications, Limitations, and Impact on IoT Devices," *Electronics*, vol. 13, no. 17, p. 3562, 2024, doi: 10.3390/electronics13173562.

[3] S. Sadiq, J. Hare, S. Craske, P. Maji, and G. Merrett, "Enabling ImageNet-Scale Deep Learning on MCUs for Accurate and Efficient Inference," *IEEE Internet of Things Journal*, vol. 11, no. 7, 2024, doi: 10.1109/JIOT.2023.3331654.

[4] A. Khatoon, W. Wang, A. Ullah, L. Li, and M. Wang, "Optimized Binary Neural Networks for Road Anomaly Detection: A TinyML Approach on Edge Devices," *Computers, Materials & Continua*, vol. 80, no. 1, pp. 527-546, 2024, doi: 10.32604/cmc.2024.051147.
