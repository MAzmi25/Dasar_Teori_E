<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


  { "en": "Apa Satuan Dari Tegangan Listrik?", "id": "Satuan Tegangan Listrik Adalah Volt." },
  { "en": "Apa Satuan Dari Arus Listrik?", "id": "Satuan Arus Listrik Adalah Ampere." },
  { "en": "Apa Satuan Dari Hambatan Listrik?", "id": "Satuan Hambatan Listrik Adalah Ohm." },
  { "en": "Apa Satuan Dari Daya Listrik?", "id": "Satuan Daya Listrik Adalah Watt." },
  { "en": "Apa Satuan Dari Energi Listrik?", "id": "Satuan Energi Listrik Adalah Joule." },
  { "en": "Apa Satuan Dari Kapasitansi?", "id": "Satuan Untuk Kapasitansi Adalah Farad." },
  { "en": "Apa Satuan Dari Induktansi?", "id": "Satuan Untuk Induktansi Adalah Henry." },
  { "en": "Apa Satuan Dari Frekuensi?", "id": "Satuan Untuk Frekuensi Adalah Hertz." },
  { "en": "Apa Satuan Dari Muatan Listrik?", "id": "Satuan Untuk Muatan Listrik Adalah Coulomb." },
  { "en": "Apa Satuan Dari Konduktansi?", "id": "Satuan Untuk Konduktansi Adalah Siemens." },
  { "en": "Bagaimana Bunyi Hukum Ohm?", "id": "Tegangan Berbanding Lurus Dengan Arus." },
  { "en": "Apa Rumus Dasar Hukum Ohm?", "id": "V Sama Dengan I Dikalikan R." },
  { "en": "Siapa Penemu Hukum Ohm?", "id": "Georg Simon Ohm Menemukan Hukum Ini." },
  { "en": "Apa Itu Arus Searah (DC)?", "id": "Arus Yang Mengalir Dalam Satu Arah." },
  { "en": "Apa Itu Arus Bolak-Balik (AC)?", "id": "Arus Yang Arahnya Berubah Periodik." },
  { "en": "Apa Fungsi Dari Resistor?", "id": "Untuk Menghambat Aliran Arus Listrik." },
  { "en": "Apa Fungsi Dari Kapasitor?", "id": "Menyimpan Energi Dalam Medan Listrik." },
  { "en": "Apa Fungsi Dari Induktor?", "id": "Menyimpan Energi Dalam Medan Magnet." },
  { "en": "Apa Fungsi Dari Dioda?", "id": "Menyearahkan Arus Listrik Satu Arah." },
  { "en": "Apa Fungsi Dari Transistor?", "id": "Sebagai Saklar Dan Penguat Sinyal." },
  { "en": "Bagaimana Bunyi Hukum Arus Kirchhoff (KCL)?", "id": "Jumlah Arus Masuk Sama Dengan Keluar." },
  { "en": "Bagaimana Bunyi Hukum Tegangan Kirchhoff (KVL)?", "id": "Jumlah Tegangan Dalam Loop Tertutup Nol." },
  { "en": "Apa Nama Lain Dari Hukum I Kirchhoff?", "id": "Hukum Arus Kirchhoff Atau KCL." },
  { "en": "Apa Nama Lain Dari Hukum II Kirchhoff?", "id": "Hukum Tegangan Kirchhoff Atau KVL." },
  { "en": "Apa Itu Rangkaian Seri?", "id": "Komponen Terhubung Dari Ujung Ke Ujung." },
  { "en": "Apa Itu Rangkaian Paralel?", "id": "Komponen Terhubung Pada Titik Yang Sama." },
  { "en": "Bagaimana Sifat Arus Pada Rangkaian Seri?", "id": "Arus Yang Mengalir Selalu Sama." },
  { "en": "Bagaimana Sifat Tegangan Pada Rangkaian Paralel?", "id": "Tegangan Pada Setiap Cabang Sama." },
  { "en": "Bagaimana Menghitung Hambatan Total Rangkaian Seri?", "id": "Menjumlahkan Semua Nilai Hambatan Individu." },
  { "en": "Bagaimana Menghitung Hambatan Total Rangkaian Paralel?", "id": "Jumlah Kebalikan Dari Setiap Nilai Hambatan." },
  { "en": "Apa Itu Sumber Tegangan Ideal?", "id": "Memberikan Tegangan Konstan Tanpa Hambatan Dalam." },
  { "en": "Apa Itu Sumber Arus Ideal?", "id": "Memberikan Arus Konstan Tanpa Hambatan Dalam." },
  { "en": "Apa Partikel Pembawa Muatan Negatif?", "id": "Partikel Pembawa Muatan Negatif Adalah Elektron." },
  { "en": "Apa Partikel Pembawa Muatan Positif?", "id": "Partikel Pembawa Muatan Positif Adalah Proton." },
  { "en": "Apa Nama Alat Ukur Tegangan Listrik?", "id": "Alat Untuk Mengukur Tegangan Adalah Voltmeter." },
  { "en": "Apa Nama Alat Ukur Arus Listrik?", "id": "Alat Untuk Mengukur Arus Adalah Amperemeter." },
  { "en": "Apa Nama Alat Ukur Hambatan Listrik?", "id": "Alat Untuk Mengukur Hambatan Adalah Ohmmeter." },
  { "en": "Apa Itu Multimeter Atau Avometer?", "id": "Alat Pengukur Arus Tegangan Dan Hambatan." },
  { "en": "Bahan Apa Yang Baik Menghantarkan Listrik?", "id": "Bahan Konduktor Seperti Tembaga Dan Perak." },
  { "en": "Bahan Apa Yang Menghambat Aliran Listrik?", "id": "Bahan Isolator Seperti Karet Dan Plastik." },
  { "en": "Apa Itu Bahan Semikonduktor?", "id": "Bahan Antara Konduktor Dan Isolator." },
  { "en": "Sebutkan Contoh Bahan Semikonduktor?", "id": "Contohnya Adalah Silikon Dan Germanium." },
  { "en": "Apa Rumus Untuk Menghitung Daya Listrik?", "id": "P Sama Dengan V Dikalikan I." },
  { "en": "Apa Rumus Untuk Menghitung Energi Listrik?", "id": "W Sama Dengan P Dikalikan T." },
  { "en": "Apa Itu Node Dalam Rangkaian Listrik?", "id": "Titik Pertemuan Dua Atau Lebih Komponen." },
  { "en": "Apa Itu Loop Dalam Rangkaian Listrik?", "id": "Jalur Tertutup Dalam Sebuah Rangkaian Listrik." },
  { "en": "Apa Itu Mesh Dalam Rangkaian Listrik?", "id": "Loop Yang Tidak Mengandung Loop Lain." },
  { "en": "Apa Yang Dimaksud Dengan Ground Atau Tanah?", "id": "Titik Referensi Tegangan Nol Dalam Rangkaian." },
  { "en": "Apa Itu Transformator Atau Trafo?", "id": "Alat Menaikkan Atau Menurunkan Tegangan AC." },
  { "en": "Apa Fungsi Inti Besi Pada Trafo?", "id": "Memusatkan Fluks Magnet Agar Efisien." },
  { "en": "Apa Itu Trafo Step-Up?", "id": "Transformator Yang Berfungsi Menaikkan Tegangan." },
  { "en": "Apa Itu Trafo Step-Down?", "id": "Transformator Yang Berfungsi Menurunkan Tegangan." },
  { "en": "Apa Itu Efisiensi Transformator?", "id": "Perbandingan Daya Keluaran Terhadap Daya Masukan." },
  { "en": "Apa Itu Generator Listrik?", "id": "Mesin Pengubah Energi Mekanik Menjadi Listrik." },
  { "en": "Apa Itu Motor Listrik?", "id": "Mesin Pengubah Energi Listrik Menjadi Mekanik." },
  { "en": "Apa Prinsip Kerja Generator?", "id": "Berdasarkan Hukum Induksi Elektromagnetik Faraday." },
  { "en": "Apa Bagian Utama Dari Motor DC?", "id": "Stator Rotor Komutator Dan Sikat Karbon." },
  { "en": "Apa Itu Fluks Magnetik?", "id": "Jumlah Garis Gaya Magnetik Yang Lewat." },
  { "en": "Apa Satuan Dari Fluks Magnetik?", "id": "Satuan Untuk Fluks Magnetik Adalah Weber." },
  { "en": "Apa Itu Medan Magnet?", "id": "Daerah Sekitar Magnet Yang Masih Terpengaruh." },
  { "en": "Apa Itu Elektromagnetisme?", "id": "Hubungan Antara Listrik Dan Kemagnetan." },
  { "en": "Siapa Yang Menemukan Induksi Elektromagnetik?", "id": "Michael Faraday Menemukan Induksi Elektromagnetik." },
  { "en": "Apa Itu Gaya Gerak Listrik (GGL)?", "id": "Energi Per Satuan Muatan Oleh Sumber." },
  { "en": "Apa Satuan Dari GGL (Gaya Gerak Listrik)?", "id": "Satuannya Sama Dengan Tegangan Yaitu Volt." },
  { "en": "Apa Itu Reaktansi Kapasitif?", "id": "Hambatan Kapasitor Terhadap Arus Bolak-Balik." },
  { "en": "Apa Itu Reaktansi Induktif?", "id": "Hambatan Induktor Terhadap Arus Bolak-Balik." },
  { "en": "Apa Itu Impedansi?", "id": "Hambatan Total Rangkaian AC (Arus Bolak-Balik)." },
  { "en": "Apa Satuan Untuk Impedansi?", "id": "Satuan Untuk Impedansi Adalah Ohm." },
  { "en": "Bagaimana Rumus Impedansi Rangkaian RLC Seri?", "id": "Akar Dari R Kuadrat Ditambah Selisih Reaktansi." },
  { "en": "Apa Itu Frekuensi Sudut?", "id": "Ukuran Kecepatan Rotasi Dalam Satuan Radian." },
  { "en": "Apa Rumus Frekuensi Sudut?", "id": "Omega Sama Dengan Dua Pi Kali Frekuensi." },
  { "en": "Apa Itu Resonansi Pada Rangkaian RLC?", "id": "Saat Reaktansi Induktif Sama Dengan Kapasitif." },
  { "en": "Apa Akibat Terjadinya Resonansi Seri?", "id": "Impedansi Rangkaian Menjadi Nilai Minimum." },
  { "en": "Apa Itu Faktor Daya?", "id": "Rasio Daya Nyata Terhadap Daya Tampak." },
  { "en": "Berapa Nilai Faktor Daya Ideal?", "id": "Nilai Faktor Daya Ideal Adalah Satu." },
  { "en": "Apa Itu Daya Nyata (Real Power)?", "id": "Daya Yang Sebenarnya Digunakan Oleh Beban." },
  { "en": "Apa Itu Daya Reaktif (Reactive Power)?", "id": "Daya Yang Diperlukan Medan Magnet Listrik." },
  { "en": "Apa Itu Daya Tampak (Apparent Power)?", "id": "Kombinasi Vektor Dari Daya Nyata Reaktif." },
  { "en": "Apa Satuan Daya Nyata?", "id": "Satuan Untuk Daya Nyata Adalah Watt." },
  { "en": "Apa Satuan Daya Reaktif?", "id": "Satuan Untuk Daya Reaktif Adalah VAR." },
  { "en": "Apa Satuan Daya Tampak?", "id": "Satuan Untuk Daya Tampak Adalah VA." },
  { "en": "Apa Itu Analisis Node?", "id": "Metode Analisis Rangkaian Berbasis Hukum KCL." },
  { "en": "Apa Itu Analisis Mesh?", "id": "Metode Analisis Rangkaian Berbasis Hukum KVL." },
  { "en": "Apa Teorema Superposisi?", "id": "Respon Total Jumlah Respon Tiap Sumber." },
  { "en": "Apa Teorema Thevenin?", "id": "Penyederhanaan Rangkaian Menjadi Sumber Tegangan Seri." },
  { "en": "Apa Teorema Norton?", "id": "Penyederhanaan Rangkaian Menjadi Sumber Arus Paralel." },
  { "en": "Apa Itu Jembatan Wheatstone?", "id": "Mengukur Nilai Hambatan Yang Tidak Diketahui." },
  { "en": "Kapan Jembatan Wheatstone Dikatakan Seimbang?", "id": "Ketika Voltmeter Menunjukkan Angka Nol." },
  { "en": "Apa Itu Sistem Listrik Tiga Fasa?", "id": "Sistem Dengan Tiga Sumber Tegangan AC." },
  { "en": "Berapa Perbedaan Fasa Antar Tegangan Tiga Fasa?", "id": "Perbedaan Fasa Sebesar Seratus Dua Puluh Derajat." },
  { "en": "Apa Itu Hubungan Bintang (Star/Y)?", "id": "Titik Netral Menjadi Satu Pada Hubungan." },
  { "en": "Apa Itu Hubungan Delta (Segitiga)?", "id": "Ujung Fasa Terhubung Ke Awal Berikutnya." },
  { "en": "Apa Itu Tegangan Fasa?", "id": "Tegangan Antara Satu Fasa Dengan Netral." },
  { "en": "Apa Itu Tegangan Antar Fasa?", "id": "Tegangan Antara Dua Jalur Fasa Berbeda." },
  { "en": "Apa Fungsi Dari Sekring (Fuse)?", "id": "Melindungi Rangkaian Dari Arus Berlebih." },
  { "en": "Apa Itu Pemutus Sirkuit (Circuit Breaker)?", "id": "Saklar Otomatis Pelindung Sirkuit Listrik." },
  { "en": "Apa Kepanjangan Dari LED (Light Emitting Diode)?", "id": "Kepanjangannya Adalah Light Emitting Diode." },
  { "en": "Apa Fungsi Utama Dari Dioda Zener?", "id": "Sebagai Regulator Atau Penstabil Tegangan DC." },
  { "en": "Apa Bahan Dasar Pembuatan Semikonduktor?", "id": "Bahan Dasarnya Umumnya Adalah Silikon." },
  { "en": "Berapa Tegangan Barrier Untuk Dioda Silikon?", "id": "Tegangan Barrier Sekitar 0.7 Volt." },
  { "en": "Berapa Tegangan Barrier Untuk Dioda Germanium?", "id": "Tegangan Barrier Sekitar 0.3 Volt." },
  { "en": "Apa Yang Dimaksud Dengan Doping Semikonduktor?", "id": "Proses Menambahkan Ketidakmurnian Pada Semikonduktor Murni." },
  { "en": "Apa Itu Semikonduktor Tipe-N?", "id": "Semikonduktor Dengan Kelebihan Elektron Pembawa Muatan." },
  { "en": "Apa Itu Semikonduktor Tipe-P?", "id": "Semikonduktor Dengan Kelebihan Hole Pembawa Muatan." },
  { "en": "Apa Itu Proses Penyearahan (Rectification)?", "id": "Proses Mengubah Sinyal AC Menjadi DC." },
  { "en": "Apa Itu Penyearah Setengah Gelombang?", "id": "Penyearah Yang Hanya Melewatkan Setengah Siklus." },
  { "en": "Apa Itu Penyearah Gelombang Penuh?", "id": "Penyearah Yang Melewatkan Seluruh Siklus AC." },
  { "en": "Apa Kepanjangan BJT (Bipolar Junction Transistor)?", "id": "Kepanjangannya Adalah Bipolar Junction Transistor." },
  { "en": "Sebutkan Tiga Kaki Pada Transistor BJT?", "id": "Basis Emitor Dan Kolektor Adalah Kakinya." },
  { "en": "Sebutkan Dua Jenis Transistor BJT?", "id": "Transistor Jenis NPN Dan Jenis PNP." },
  { "en": "Apa Kepanjangan FET (Field-Effect Transistor)?", "id": "Kepanjangannya Adalah Field-Effect Transistor." },
  { "en": "Sebutkan Tiga Kaki Pada Transistor FET?", "id": "Gate Drain Dan Source Adalah Kakinya." },
  { "en": "Apa Fungsi Filter Dalam Catu Daya?", "id": "Meratakan Tegangan DC Hasil Penyearahan." },
  { "en": "Komponen Apa Yang Digunakan Sebagai Filter?", "id": "Komponen Utama Filter Adalah Kapasitor." },
  { "en": "Apa Itu Osilator Dalam Elektronika?", "id": "Rangkaian Pembangkit Sinyal Periodik Tanpa Input." },
  { "en": "Apa Itu Penguat Operasional (Op-Amp)?", "id": "Penguat Diferensial Dengan Penguatan Sangat Tinggi." },
  { "en": "Berapa Impedansi Masukan Op-Amp Ideal?", "id": "Impedansi Masukan Op-Amp Ideal Tak Terhingga." },
  { "en": "Berapa Impedansi Keluaran Op-Amp Ideal?", "id": "Impedansi Keluaran Op-Amp Ideal Adalah Nol." },
  { "en": "Apa Itu Penguatan Tegangan Loop Terbuka?", "id": "Penguatan Op-Amp Tanpa Rangkaian Umpan Balik." },
  { "en": "Apa Itu Rangkaian Inverting Amplifier?", "id": "Rangkaian Penguat Yang Membalik Fasa Sinyal." },
  { "en": "Apa Itu Rangkaian Non-Inverting Amplifier?", "id": "Rangkaian Penguat Tanpa Membalik Fasa Sinyal." },
  { "en": "Apa Fungsi Gerbang Logika NOT?", "id": "Memberikan Keluaran Kebalikan Dari Masukan." },
  { "en": "Bagaimana Cara Kerja Gerbang Logika AND?", "id": "Keluaran Tinggi Jika Semua Masukan Tinggi." },
  { "en": "Bagaimana Cara Kerja Gerbang Logika OR?", "id": "Keluaran Tinggi Jika Salah Satu Masukan Tinggi." },
  { "en": "Bagaimana Cara Kerja Gerbang Logika NAND?", "id": "Kebalikan Dari Gerbang Logika AND." },
  { "en": "Bagaimana Cara Kerja Gerbang Logika NOR?", "id": "Kebalikan Dari Gerbang Logika OR." },
  { "en": "Bagaimana Cara Kerja Gerbang Logika XOR?", "id": "Keluaran Tinggi Jika Masukan Saling Berbeda." },
  { "en": "Bagaimana Cara Kerja Gerbang Logika XNOR?", "id": "Keluaran Tinggi Jika Masukan Saling Sama." },
  { "en": "Apa Nama Lain Aljabar Logika?", "id": "Nama Lainnya Adalah Aljabar Boolean." },
  { "en": "Apa Itu Sistem Bilangan Biner?", "id": "Sistem Bilangan Berbasis Dua (0 Dan 1)." },
  { "en": "Apa Itu Bit Dalam Sistem Digital?", "id": "Satuan Data Terkecil Dalam Komputasi Digital." },
  { "en": "Apa Itu Flip-Flop Dalam Rangkaian Digital?", "id": "Elemen Penyimpan Data Satu Bit Informasi." },
  { "en": "Apa Itu Register Dalam Rangkaian Digital?", "id": "Sekumpulan Flip-Flop Untuk Menyimpan Data." },
  { "en": "Apa Itu Counter Atau Pencacah?", "id": "Rangkaian Sekuensial Penghitung Jumlah Pulsa." },
  { "en": "Apa Kepanjangan Dari IC (Integrated Circuit)?", "id": "Kepanjangannya Adalah Sirkuit Terpadu (Integrated Circuit)." },
  { "en": "Apa Itu Mikrokontroler?", "id": "Komputer Mikro Dalam Sebuah Chip Tunggal." },
  { "en": "Apa Itu Sensor Dalam Sistem Elektronika?", "id": "Perangkat Pendeteksi Perubahan Fisik Atau Kimia." },
  { "en": "Apa Itu Transduser?", "id": "Perangkat Pengubah Satu Bentuk Energi Lainnya." },
  { "en": "Apa Fungsi LDR (Light Dependent Resistor)?", "id": "Resistor Yang Nilainya Tergantung Intensitas Cahaya." },
  { "en": "Apa Fungsi Termistor?", "id": "Resistor Yang Nilainya Tergantung Perubahan Suhu." },
  { "en": "Apa Fungsi Potensiometer?", "id": "Resistor Variabel Yang Nilainya Dapat Diatur." },
  { "en": "Apa Itu Relai (Relay)?", "id": "Saklar Yang Dioperasikan Secara Elektromekanis." },
  { "en": "Apa Kepanjangan RMS (Root Mean Square)?", "id": "Root Mean Square Atau Nilai Efektif." },
  { "en": "Untuk Sinyal Apa Nilai RMS Digunakan?", "id": "Digunakan Untuk Sinyal Arus Bolak-Balik (AC)." },
  { "en": "Apa Hubungan Nilai Puncak Dan RMS?", "id": "Nilai RMS Adalah Puncak Dibagi Akar Dua." },
  { "en": "Apa Itu Fasor (Phasor)?", "id": "Representasi Vektor Kompleks Dari Sinyal Sinusoidal." },
  { "en": "Apa Kegunaan Diagram Fasor?", "id": "Memudahkan Analisis Rangkaian Arus Bolak-Balik." },
  { "en": "Apa Itu Konduktivitas Listrik?", "id": "Ukuran Kemampuan Bahan Menghantarkan Arus Listrik." },
  { "en": "Apa Kebalikan Dari Konduktivitas?", "id": "Kebalikan Dari Konduktivitas Adalah Resistivitas." },
  { "en": "Apa Itu Permeabilitas Magnetik?", "id": "Kemampuan Bahan Membentuk Medan Magnet Internal." },
  { "en": "Apa Itu Reluktansi Magnetik?", "id": "Ukuran Oposisi Terhadap Fluks Magnetik." },
  { "en": "Apa Itu Histeresis Magnetik?", "id": "Keterlambatan Magnetisasi Saat Medan Magnet Berubah." },
  { "en": "Apa Itu Arus Eddy (Eddy Current)?", "id": "Arus Listrik Yang Terinduksi Dalam Konduktor." },
  { "en": "Bagaimana Cara Mengurangi Arus Eddy?", "id": "Menggunakan Inti Berlapis Atau Laminasi." },
  { "en": "Apa Itu Efek Kulit (Skin Effect)?", "id": "Kecenderungan Arus AC Mengalir Di Permukaan." },
  { "en": "Kapan Efek Kulit Menjadi Signifikan?", "id": "Efeknya Signifikan Pada Frekuensi Sangat Tinggi." },
  { "en": "Apa Itu Osiloskop?", "id": "Alat Ukur Untuk Melihat Bentuk Sinyal." },
  { "en": "Sumbu Vertikal Osiloskop Merepresentasikan Apa?", "id": "Sumbu Vertikal Merepresentasikan Amplitudo Tegangan." },
  { "en": "Sumbu Horizontal Osiloskop Merepresentasikan Apa?", "id": "Sumbu Horizontal Merepresentasikan Waktu." },
  { "en": "Apa Itu Generator Fungsi?", "id": "Alat Pembangkit Berbagai Bentuk Sinyal Listrik." },
  { "en": "Apa Itu Bandwidth Dalam Elektronika?", "id": "Rentang Frekuensi Operasi Suatu Sistem." },
  { "en": "Apa Itu Decibel (dB)?", "id": "Satuan Logaritmik Untuk Mengukur Rasio Daya." },
  { "en": "Apa Itu Noise Dalam Sinyal Listrik?", "id": "Sinyal Acak Yang Tidak Diinginkan." },
  { "en": "Apa Itu Signal-to-Noise Ratio (SNR)?", "id": "Rasio Perbandingan Kekuatan Sinyal Terhadap Derau." },
  { "en": "Apa Itu Distorsi Harmonik?", "id": "Munculnya Komponen Frekuensi Kelipatan Fundamental." },
  { "en": "Apa Fungsi Kapasitor Bypass?", "id": "Menyaring Sinyal AC Yang Tidak Diinginkan." },
  { "en": "Apa Fungsi Kapasitor Kopling?", "id": "Melewatkan Sinyal AC Menahan Sinyal DC." },
  { "en": "Apa Itu Short Circuit Atau Hubung Singkat?", "id": "Koneksi Berhambatan Rendah Antara Dua Titik." },
  { "en": "Apa Itu Open Circuit Atau Rangkaian Terbuka?", "id": "Kondisi Dimana Jalur Arus Terputus." },
  { "en": "Apa Itu Jaringan Transmisi Listrik?", "id": "Sistem Penyaluran Listrik Jarak Jauh." },
  { "en": "Mengapa Transmisi Listrik Menggunakan Tegangan Tinggi?", "id": "Untuk Mengurangi Kerugian Daya Pada Saluran." },
  { "en": "Apa Itu Gardu Induk?", "id": "Pusat Pengaturan Dan Transformasi Tegangan Listrik." },
  { "en": "Apa Itu Jaringan Distribusi Listrik?", "id": "Sistem Penyaluran Listrik Ke Pelanggan Akhir." },
  { "en": "Apa Itu Sistem Tenaga Listrik?", "id": "Sistem Mencakup Pembangkitan Transmisi Dan Distribusi." },
  { "en": "Apa Itu Beban Listrik?", "id": "Peralatan Yang Mengkonsumsi Energi Listrik." },
  { "en": "Sebutkan Contoh Beban Resistif?", "id": "Contohnya Adalah Pemanas Dan Lampu Pijar." },
  { "en": "Sebutkan Contoh Beban Induktif?", "id": "Contohnya Adalah Motor Listrik Dan Transformator." },
  { "en": "Sebutkan Contoh Beban Kapasitif?", "id": "Contohnya Adalah Bank Kapasitor." },
  { "en": "Apa Itu Koreksi Faktor Daya?", "id": "Upaya Memperbaiki Faktor Daya Mendekati Satu." },
  { "en": "Komponen Apa Untuk Koreksi Faktor Daya?", "id": "Biasanya Menggunakan Bank Kapasitor." },
  { "en": "Apa Itu Common Emitter Configuration?", "id": "Konfigurasi Penguat BJT Dengan Emitor Ditahan." },
  { "en": "Apa Itu Common Collector Configuration?", "id": "Konfigurasi Penguat BJT Dengan Kolektor Ditahan." },
  { "en": "Apa Nama Lain Konfigurasi Common Collector?", "id": "Nama Lainnya Adalah Pengikut Emitor." },
  { "en": "Apa Itu Common Base Configuration?", "id": "Konfigurasi Penguat BJT Dengan Basis Ditahan." },
  { "en": "Apa Itu Arus Bocor (Leakage Current)?", "id": "Arus Kecil Yang Mengalir Saat Perangkat Mati." },
  { "en": "Apa Itu Elektroplating Atau Penyepuhan?", "id": "Proses Pelapisan Logam Menggunakan Arus Listrik." },
  { "en": "Apa Itu Elektrolisis?", "id": "Penguraian Senyawa Kimia Oleh Arus Listrik." },
  { "en": "Apa Itu Anoda Dalam Elektrolisis?", "id": "Elektroda Tempat Terjadinya Reaksi Oksidasi." },
  { "en": "Apa Itu Katoda Dalam Elektrolisis?", "id": "Elektroda Tempat Terjadinya Reaksi Reduksi." },
  { "en": "Apa Itu Hukum Faraday Tentang Elektrolisis?", "id": "Massa Zat Berbanding Lurus Muatan Listrik." },
  { "en": "Apa Itu Termokopel (Thermocouple)?", "id": "Sensor Suhu Berdasarkan Efek Seebeck." },
  { "en": "Apa Itu Sistem Kontrol Loop Terbuka?", "id": "Sistem Kontrol Tanpa Menggunakan Umpan Balik." },
  { "en": "Apa Itu Sistem Kontrol Loop Tertutup?", "id": "Sistem Kontrol Yang Menggunakan Umpan Balik." },
  { "en": "Apa Fungsi Umpan Balik (Feedback)?", "id": "Membandingkan Keluaran Dengan Masukan Referensi." },
  { "en": "Apa Itu Fungsi Alih (Transfer Function)?", "id": "Rasio Output Terhadap Input Domain Laplace." },
  { "en": "Apa Itu Set Point Dalam Sistem Kontrol?", "id": "Nilai Referensi Yang Diinginkan Dari Sistem." },
  { "en": "Apa Itu Error Dalam Sistem Kontrol?", "id": "Selisih Antara Set Point Dan Keluaran." },
  { "en": "Apa Kepanjangan Kontroler PID?", "id": "Proportional Integral Derivative Controller Adalah Kepanjangannya." },
  { "en": "Apa Fungsi Aksi Proportional (P)?", "id": "Memberikan Respon Proporsional Terhadap Error." },
  { "en": "Apa Fungsi Aksi Integral (I)?", "id": "Menghilangkan Error Kondisi Tunak (Steady-State)." },
  { "en": "Apa Fungsi Aksi Derivative (D)?", "id": "Mempercepat Respon Dan Mengurangi Overshoot." },
  { "en": "Apa Itu Motor Stepper?", "id": "Motor Yang Bergerak Dalam Langkah Diskrit." },
  { "en": "Apa Itu Motor Servo?", "id": "Motor Loop Tertutup Dengan Kontrol Posisi." },
  { "en": "Apa Itu Motor Induksi?", "id": "Motor AC Yang Bekerja Berdasarkan Induksi." },
  { "en": "Apa Nama Lain Dari Motor Induksi?", "id": "Nama Lainnya Adalah Motor Asinkron." },
  { "en": "Apa Itu Slip Pada Motor Induksi?", "id": "Perbedaan Kecepatan Rotor Dan Medan Putar." },
  { "en": "Apa Itu Motor Sinkron?", "id": "Motor AC Yang Kecepatan Rotornya Sinkron." },
  { "en": "Apa Itu Encoder Dalam Sistem Motor?", "id": "Sensor Untuk Mendeteksi Posisi Atau Kecepatan." },
  { "en": "Apa Kepanjangan SCR (Silicon Controlled Rectifier)?", "id": "Silicon Controlled Rectifier Atau Penyearah Terkendali." },
  { "en": "Apa Fungsi Utama SCR?", "id": "Sebagai Saklar Elektronik Untuk Daya Besar." },
  { "en": "Bagaimana Cara Mengaktifkan SCR?", "id": "Memberikan Pulsa Singkat Pada Terminal Gate." },
  { "en": "Apa Kepanjangan TRIAC?", "id": "Triode for Alternating Current Adalah Kepanjangannya." },
  { "en": "Apa Fungsi Utama TRIAC?", "id": "Mengendalikan Arus AC Pada Kedua Arah." },
  { "en": "Apa Kepanjangan DIAC?", "id": "Diode for Alternating Current Adalah Kepanjangannya." },
  { "en": "Apa Fungsi Utama DIAC?", "id": "Sebagai Pemicu Untuk TRIAC Atau SCR." },
  { "en": "Apa Itu Inverter Dalam Elektronika Daya?", "id": "Rangkaian Pengubah Tegangan DC Menjadi AC." },
  { "en": "Apa Itu Konverter (Rectifier)?", "id": "Rangkaian Pengubah Tegangan AC Menjadi DC." },
  { "en": "Apa Itu Chopper Dalam Elektronika Daya?", "id": "Rangkaian Pengubah Tegangan DC Ke DC." },
  { "en": "Apa Itu Cycloconverter?", "id": "Rangkaian Pengubah Frekuensi AC Ke AC." },
  { "en": "Apa Kepanjangan PWM (Pulse Width Modulation)?", "id": "Modulasi Lebar Pulsa (Pulse Width Modulation)." },
  { "en": "Apa Tujuan Penggunaan Teknik PWM?", "id": "Mengatur Daya Atau Kecepatan Motor Listrik." },
  { "en": "Apa Itu Medan Listrik?", "id": "Daerah Sekitar Muatan Yang Dipengaruhi Gaya." },
  { "en": "Apa Satuan Dari Kuat Medan Listrik?", "id": "Satuannya Adalah Newton Per Coulomb (N/C)." },
  { "en": "Apa Itu Garis Gaya Listrik?", "id": "Garis Imajiner Arah Medan Listrik." },
  { "en": "Apa Itu Permitivitas?", "id": "Ukuran Kemampuan Bahan Menyimpan Energi Listrik." },
  { "en": "Apa Itu Potensial Listrik?", "id": "Energi Potensial Per Satuan Muatan Listrik." },
  { "en": "Apa Itu Dielektrik?", "id": "Bahan Isolator Listrik Yang Dapat dipolarisasi." },
  { "en": "Apa Itu Kekuatan Dielektrik?", "id": "Medan Listrik Maksimum Tanpa Merusak Bahan." },
  { "en": "Apa Kegunaan Dari Deret Fourier?", "id": "Menguraikan Sinyal Periodik Menjadi Sinyal Sinusoidal." },
  { "en": "Apa Itu Transformasi Laplace?", "id": "Mengubah Fungsi Waktu Ke Domain Frekuensi." },
  { "en": "Untuk Apa Transformasi Laplace Digunakan?", "id": "Memudahkan Analisis Rangkaian Dan Sistem Kontrol." },
  { "en": "Apa Itu Sinyal Analog?", "id": "Sinyal Kontinu Yang Nilainya Terus Berubah." },
  { "en": "Apa Itu Sinyal Digital?", "id": "Sinyal Diskrit Dengan Level Tegangan Tertentu." },
  { "en": "Apa Itu Proses Sampling?", "id": "Mengambil Sampel Sinyal Analog Pada Interval." },
  { "en": "Apa Itu Proses Kuantisasi?", "id": "Membulatkan Nilai Sampel Ke Level Terdekat." },
  { "en": "Apa Kepanjangan ADC (Analog-to-Digital Converter)?", "id": "Pengubah Sinyal Analog Ke Sinyal Digital." },
  { "en": "Apa Kepanjangan DAC (Digital-to-Analog Converter)?", "id": "Pengubah Sinyal Digital Ke Sinyal Analog." },
  { "en": "Apa Itu Multiplexer (MUX)?", "id": "Memilih Satu Dari Banyak Sinyal Input." },
  { "en": "Apa Itu Demultiplexer (DEMUX)?", "id": "Meneruskan Satu Input Ke Banyak Output." },
  { "en": "Apa Itu Sinyal Impuls?", "id": "Sinyal Dengan Durasi Sangat Singkat Amplitudo Besar." },
  { "en": "Apa Itu Respon Impuls?", "id": "Keluaran Sistem Ketika Diberi Masukan Impuls." },
  { "en": "Apa Itu Konvolusi Dalam Teori Sinyal?", "id": "Operasi Matematis Menggabungkan Dua Sinyal." },
  { "en": "Apa Itu Belitan (Winding) Pada Motor?", "id": "Kumpulan Lilitan Kawat Penghantar Arus." },
  { "en": "Apa Fungsi Sikat (Brush) Pada Motor?", "id": "Menghubungkan Arus Ke Bagian Yang Berputar." },
  { "en": "Apa Fungsi Komutator Pada Motor DC?", "id": "Membalik Arah Arus Dalam Belitan Rotor." },
  { "en": "Apa Itu Stator?", "id": "Bagian Motor Yang Diam Tidak Berputar." },
  { "en": "Apa Itu Rotor?", "id": "Bagian Motor Yang Berputar Atau Bergerak." },
  { "en": "Apa Itu Torsi Pada Motor?", "id": "Gaya Putar Yang Dihasilkan Oleh Motor." },
  { "en": "Apa Itu Beban Puncak (Peak Load)?", "id": "Permintaan Listrik Tertinggi Dalam Periode Tertentu." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Air (PLTA)?", "id": "Pembangkit Listrik Menggunakan Energi Potensial Air." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Uap (PLTU)?", "id": "Pembangkit Listrik Menggunakan Energi Panas Uap." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Nuklir (PLTN)?", "id": "Pembangkit Listrik Menggunakan Reaksi Fisi Nuklir." },
  { "en": "Apa Itu Jaringan Cerdas (Smart Grid)?", "id": "Jaringan Listrik Modern Dengan Kontrol Digital." },
  { "en": "Apa Itu Pembumian (Grounding) Sistem Listrik?", "id": "Menghubungkan Sistem Ke Tanah Demi Keamanan." },
  { "en": "Mengapa Pembumian Penting Dilakukan?", "id": "Melindungi Manusia Dan Peralatan Dari Bahaya." },
  { "en": "Apa Itu Sengatan Listrik?", "id": "Efek Fisiologis Akibat Aliran Arus Listrik." },
  { "en": "Apa Itu Isolasi Listrik?", "id": "Bahan Yang Mencegah Aliran Arus Listrik." },
  { "en": "Apa Kepanjangan MCB (Miniature Circuit Breaker)?", "id": "Miniature Circuit Breaker Atau Pemutus Sirkuit Mini." },
  { "en": "Apa Fungsi Utama MCB?", "id": "Melindungi Instalasi Listrik Dari Beban Berlebih." },
  { "en": "Apa Kepanjangan ELCB (Earth Leakage Circuit Breaker)?", "id": "Pemutus Sirkuit Jika Terjadi Arus Bocor." },
  { "en": "Apa Fungsi Utama ELCB?", "id": "Melindungi Manusia Dari Bahaya Sengatan Listrik." },
  { "en": "Apa Itu Resistivitas Bahan?", "id": "Ukuran Hambatan Intrinsik Suatu Bahan." },
  { "en": "Apa Satuan Dari Resistivitas?", "id": "Satuannya Adalah Ohm-meter (Ω·m)." },
  { "en": "Apa Itu Efek Piezoelektrik?", "id": "Kemampuan Bahan Hasilkan Tegangan Saat Ditekan." },
  { "en": "Apa Itu Efek Seebeck?", "id": "Tegangan Timbul Akibat Perbedaan Suhu Konduktor." },
  { "en": "Apa Itu Efek Peltier?", "id": "Perpindahan Panas Akibat Aliran Arus Listrik." },
  { "en": "Apa Itu Superkonduktor?", "id": "Bahan Dengan Hambatan Listrik Nol Total." },
  { "en": "Apa Itu Suhu Kritis Superkonduktor?", "id": "Suhu Dimana Sifat Superkonduktivitas Muncul." },
  { "en": "Apa Itu Strain Gauge?", "id": "Sensor Untuk Mengukur Regangan Pada Benda." },
  { "en": "Apa Itu LVDT (Linear Variable Differential Transformer)?", "id": "Sensor Pengukur Perpindahan Atau Posisi Linier." },
  { "en": "Apa Itu Sel Surya (Solar Cell)?", "id": "Perangkat Pengubah Energi Cahaya Menjadi Listrik." },
  { "en": "Apa Nama Efek Fisika Sel Surya?", "id": "Efek Fotovoltaik Adalah Prinsip Kerjanya." },
  { "en": "Apa Itu Baterai?", "id": "Perangkat Penyimpan Energi Kimia Menjadi Listrik." },
  { "en": "Apa Itu Sel Primer Pada Baterai?", "id": "Baterai Yang Tidak Dapat Diisi Ulang." },
  { "en": "Apa Itu Sel Sekunder Pada Baterai?", "id": "Baterai Yang Dapat Diisi Ulang Kembali." },
  { "en": "Sebutkan Contoh Baterai Sel Primer?", "id": "Baterai Alkalin Dan Seng-Karbon Adalah Contoh." },
  { "en": "Sebutkan Contoh Baterai Sel Sekunder?", "id": "Baterai Lithium-ion Dan Aki Asam Timbal." },
  { "en": "Apa Itu Kapasitas Baterai?", "id": "Jumlah Muatan Listrik Yang Dapat Disimpan." },
  { "en": "Apa Satuan Kapasitas Baterai?", "id": "Satuannya Umumnya Ampere-hour (Ah)." },
  { "en": "Apa Itu Hukum Coulomb?", "id": "Menjelaskan Gaya Antara Dua Muatan Listrik." },
  { "en": "Apa Itu Hukum Biot-Savart?", "id": "Menghitung Medan Magnet Akibat Arus Listrik." },
  { "en": "Apa Itu Hukum Ampere?", "id": "Menghubungkan Arus Dengan Medan Magnet Sirkular." },
  { "en": "Apa Itu Hukum Gauss Untuk Listrik?", "id": "Menghubungkan Fluks Listrik Dengan Muatan Total." },
  { "en": "Apa Itu Hukum Gauss Untuk Magnetisme?", "id": "Menyatakan Tidak Adanya Monopol Kutub Magnet." },
  { "en": "Apa Itu Persamaan Maxwell?", "id": "Empat Persamaan Dasar Teori Elektromagnetisme." },
  { "en": "Bagaimana Cara Membaca Kode Warna Resistor?", "id": "Dengan Menggunakan Urutan Warna Gelang Resistor." },
  { "en": "Apa Arti Pita Keempat Pada Resistor?", "id": "Pita Keempat Menunjukkan Nilai Toleransi Resistor." },
  { "en": "Apa Arti Pita Kelima Pada Resistor?", "id": "Pita Kelima Untuk Resistor Presisi Tinggi." },
  { "en": "Apa Warna Untuk Angka Nol Resistor?", "id": "Warna Hitam Merepresentasikan Angka Nol." },
  { "en": "Apa Warna Untuk Angka Sembilan Resistor?", "id": "Warna Putih Merepresentasikan Angka Sembilan." },
  { "en": "Apa Warna Toleransi Lima Persen Resistor?", "id": "Warna Emas Menunjukkan Toleransi Lima Persen." },
  { "en": "Apa Warna Toleransi Sepuluh Persen Resistor?", "id": "Warna Perak Menunjukkan Toleransi Sepuluh Persen." },
  { "en": "Apa Itu Konstanta Waktu Rangkaian RC?", "id": "Waktu Pengisian Kapasitor Sebesar 63.2 Persen." },
  { "en": "Bagaimana Rumus Konstanta Waktu Rangkaian RC?", "id": "Tau Sama Dengan Resistansi Kali Kapasitansi." },
  { "en": "Apa Itu Konstanta Waktu Rangkaian RL?", "id": "Waktu Arus Mencapai 63.2 Persen Maksimal." },
  { "en": "Bagaimana Rumus Konstanta Waktu Rangkaian RL?", "id": "Tau Sama Dengan Induktansi Dibagi Resistansi." },
  { "en": "Apa Itu Respon Transien?", "id": "Respon Sementara Sirkuit Terhadap Perubahan." },
  { "en": "Apa Itu Respon Keadaan Tunak (Steady-State)?", "id": "Respon Sirkuit Setelah Waktu Yang Lama." },
  { "en": "Apa Itu Faktor Kualitas (Q Factor)?", "id": "Ukuran Kualitas Resonansi Sebuah Rangkaian." },
  { "en": "Apa Ciri Rangkaian Dengan Faktor Q Tinggi?", "id": "Memiliki Redaman Rendah Dan Sangat Selektif." },
  { "en": "Apa Itu Modulasi Dalam Komunikasi?", "id": "Proses Menumpangkan Sinyal Informasi Ke Pembawa." },
  { "en": "Apa Itu Sinyal Pembawa (Carrier Signal)?", "id": "Sinyal Frekuensi Tinggi Pembawa Informasi." },
  { "en": "Apa Kepanjangan AM (Amplitude Modulation)?", "id": "Kepanjangannya Adalah Modulasi Amplitudo." },
  { "en": "Bagaimana Prinsip Kerja Modulasi Amplitudo?", "id": "Amplitudo Carrier Berubah Sesuai Sinyal Informasi." },
  { "en": "Apa Kepanjangan FM (Frequency Modulation)?", "id": "Kepanjangannya Adalah Modulasi Frekuensi." },
  { "en": "Bagaimana Prinsip Kerja Modulasi Frekuensi?", "id": "Frekuensi Carrier Berubah Sesuai Sinyal Informasi." },
  { "en": "Apa Itu Demodulasi?", "id": "Proses Memisahkan Sinyal Informasi Dari Pembawa." },
  { "en": "Apa Fungsi Utama Antena?", "id": "Mengubah Sinyal Listrik Menjadi Gelombang Elektromagnetik." },
  { "en": "Apa Itu Polarisasi Gelombang Elektromagnetik?", "id": "Orientasi Arah Getar Medan Listrik Gelombang." },
  { "en": "Apa Itu Propagasi Gelombang Radio?", "id": "Cara Gelombang Radio Merambat Di Ruang." },
  { "en": "Apa Itu Decoder Dalam Rangkaian Digital?", "id": "Mengubah Kode Biner Menjadi Sinyal Spesifik." },
  { "en": "Apa Itu Encoder Dalam Rangkaian Digital?", "id": "Mengubah Sinyal Aktif Menjadi Kode Biner." },
  { "en": "Apa Itu Half Adder (Penjumlah Setengah)?", "id": "Menjumlahkan Dua Buah Bilangan Satu Bit." },
  { "en": "Apa Itu Full Adder (Penjumlah Penuh)?", "id": "Menjumlahkan Tiga Buah Bilangan Satu Bit." },
  { "en": "Apa Itu Ripple-Carry Adder?", "id": "Penjumlah Biner Yang Carry-Outnya Berurutan." },
  { "en": "Apa Itu Sinyal Clock?", "id": "Sinyal Periodik Untuk Sinkronisasi Rangkaian Digital." },
  { "en": "Apa Itu Duty Cycle (Siklus Kerja)?", "id": "Persentase Waktu Sinyal Dalam Keadaan Tinggi." },
  { "en": "Apa Kepanjangan RAM (Random Access Memory)?", "id": "Memori Akses Acak (Random Access Memory)." },
  { "en": "Apa Sifat Dari Memori RAM?", "id": "Memori Bersifat Volatile Atau Data Hilang." },
  { "en": "Apa Kepanjangan ROM (Read-Only Memory)?", "id": "Memori Hanya Baca (Read-Only Memory)." },
  { "en": "Apa Sifat Dari Memori ROM?", "id": "Memori Bersifat Non-Volatile Atau Data Tetap." },
  { "en": "Apa Itu PROM (Programmable Read-Only Memory)?", "id": "ROM Yang Dapat Diprogram Satu Kali." },
  { "en": "Apa Itu EPROM (Erasable Programmable ROM)?", "id": "PROM Yang Dapat Dihapus Dengan Sinar UV." },
  { "en": "Apa Itu EEPROM (Electrically Erasable PROM)?", "id": "PROM Yang Dapat Dihapus Dengan Sinyal Listrik." },
  { "en": "Apa Itu Flash Memory?", "id": "Jenis EEPROM Yang Cepat Dan Fleksibel." },
  { "en": "Apa Itu Akurasi Alat Ukur?", "id": "Kedekatan Hasil Ukur Dengan Nilai Sebenarnya." },
  { "en": "Apa Itu Presisi Alat Ukur?", "id": "Kedekatan Hasil Pengukuran Ulang Satu Sama Lain." },
  { "en": "Apa Itu Resolusi Alat Ukur?", "id": "Perubahan Terkecil Yang Dapat Diukur Alat." },
  { "en": "Apa Itu Sensitivitas Alat Ukur?", "id": "Rasio Perubahan Output Terhadap Perubahan Input." },
  { "en": "Apa Itu Kalibrasi Alat Ukur?", "id": "Proses Menyesuaikan Alat Ukur Dengan Standar." },
  { "en": "Apa Fungsi Dari Wattmeter?", "id": "Alat Untuk Mengukur Daya Listrik Nyata." },
  { "en": "Apa Fungsi Dari KWh Meter?", "id": "Alat Mengukur Konsumsi Energi Listrik." },
  { "en": "Apa Itu Clamp Meter (Tang Ampere)?", "id": "Mengukur Arus Listrik Tanpa Memutus Rangkaian." },
  { "en": "Apa Itu Megger (Mega-Ohm Meter)?", "id": "Alat Ukur Tahanan Isolasi Yang Tinggi." },
  { "en": "Apa Itu Galvanometer?", "id": "Alat Sangat Sensitif Untuk Deteksi Arus." },
  { "en": "Apa Itu Triangular Daya (Power Triangle)?", "id": "Representasi Grafis Hubungan Tiga Jenis Daya." },
  { "en": "Sisi Miring Segitiga Daya Merepresentasikan Apa?", "id": "Sisi Miring Merepresentasikan Daya Tampak (VA)." },
  { "en": "Sisi Alas Segitiga Daya Merepresentasikan Apa?", "id": "Sisi Alas Merepresentasikan Daya Nyata (Watt)." },
  { "en": "Sisi Tegak Segitiga Daya Merepresentasikan Apa?", "id": "Sisi Tegak Merepresentasikan Daya Reaktif (VAR)." },
  { "en": "Apa Itu Regulasi Tegangan?", "id": "Kemampuan Sistem Mempertahankan Tegangan Tetap." },
  { "en": "Apa Penyebab Jatuh Tegangan (Voltage Drop)?", "id": "Impedansi Saluran Transmisi Dan Arus Beban." },
  { "en": "Apa Itu Blackout Dalam Sistem Tenaga?", "id": "Pemadaman Listrik Total Di Area Luas." },
  { "en": "Apa Itu Brownout Dalam Sistem Tenaga?", "id": "Penurunan Tegangan Disengaja Atau Tidak Disengaja." },
  { "en": "Apa Itu Load Shedding (Pelepasan Beban)?", "id": "Pemadaman Terencana Mencegah Keruntuhan Sistem." },
  { "en": "Apa Itu SCADA (Supervisory Control And Data Acquisition)?", "id": "Sistem Pemantauan Dan Kontrol Jaringan Listrik." },
  { "en": "Apa Itu Konduktor?", "id": "Material Yang Mudah Mengalirkan Arus Listrik." },
  { "en": "Apa Itu Isolator?", "id": "Material Yang Sulit Mengalirkan Arus Listrik." },
  { "en": "Apa Itu Kapasitor Elektrolit (Elco)?", "id": "Kapasitor Terpolarisasi Dengan Kapasitansi Tinggi." },
  { "en": "Apa Ciri Kapasitor Elektrolit?", "id": "Memiliki Kutub Positif Dan Kutub Negatif." },
  { "en": "Apa Itu Kapasitor Keramik?", "id": "Kapasitor Nilai Tetap Berbahan Dasar Keramik." },
  { "en": "Apa Itu Kapasitor Mika?", "id": "Kapasitor Sangat Stabil Dengan Bahan Mika." },
  { "en": "Apa Itu Kapasitor Variabel (Varco)?", "id": "Kapasitor Yang Nilai Kapasitansinya Dapat Diubah." },
  { "en": "Apa Itu Resistor Film Karbon?", "id": "Resistor Terbuat Dari Lapisan Film Karbon." },
  { "en": "Apa Itu Resistor Film Logam?", "id": "Resistor Presisi Tinggi Dari Lapisan Logam." },
  { "en": "Apa Itu Resistor Wirewound?", "id": "Resistor Terbuat Dari Lilitan Kawat Resistif." },
  { "en": "Apa Keunggulan Resistor Wirewound?", "id": "Memiliki Disipasi Daya Tinggi Dan Akurat." },
  { "en": "Apa Itu Induktor Inti Udara?", "id": "Induktor Tanpa Inti Material Magnetik." },
  { "en": "Apa Itu Induktor Inti Ferit?", "id": "Induktor Dengan Inti Ferit Untuk Frekuensi Tinggi." },
  { "en": "Apa Itu Choke?", "id": "Induktor Yang Dirancang Memblokir Arus AC." },
  { "en": "Apa Itu Ballast Elektronik?", "id": "Rangkaian Pembatas Arus Untuk Lampu Fluorescent." },
  { "en": "Apa Itu Catu Daya (Power Supply)?", "id": "Peralatan Penyedia Tenaga Listrik Untuk Beban." },
  { "en": "Apa Itu Catu Daya Linier?", "id": "Catu Daya Dengan Regulator Berbasis Transistor." },
  { "en": "Apa Itu Catu Daya Switching (SMPS)?", "id": "Catu Daya Efisien Menggunakan Teknik Switching." },
  { "en": "Apa Kepanjangan SMPS?", "id": "Switch-Mode Power Supply Adalah Kepanjangannya." },
  { "en": "Apa Keuntungan Catu Daya Switching?", "id": "Ukuran Lebih Kecil Dan Efisiensi Tinggi." },
  { "en": "Apa Kerugian Catu Daya Linier?", "id": "Ukuran Lebih Besar Dan Efisiensi Rendah." },
  { "en": "Apa Itu Heat Sink (Pendingin)?", "id": "Komponen Untuk Menyerap Dan Melepas Panas." },
  { "en": "Mengapa Transistor Daya Memerlukan Heat Sink?", "id": "Untuk Mencegah Kerusakan Akibat Panas Berlebih." },
  { "en": "Apa Itu Efek Termoelektrik?", "id": "Konversi Langsung Perbedaan Suhu Menjadi Tegangan." },
  { "en": "Apa Kepanjangan PCB (Printed Circuit Board)?", "id": "Papan Sirkuit Tercetak (Printed Circuit Board)." },
  { "en": "Apa Fungsi Utama PCB?", "id": "Menghubungkan Komponen Elektronik Secara Fisik." },
  { "en": "Apa Itu Jalur (Trace) Pada PCB?", "id": "Jalur Konduktif Tembaga Yang Menghubungkan Komponen." },
  { "en": "Apa Itu Solder?", "id": "Logam Campuran Untuk Menyambung Komponen Ke PCB." },
  { "en": "Apa Kepanjangan PPE (Personal Protective Equipment)?", "id": "Alat Pelindung Diri (Personal Protective Equipment)." },
  { "en": "Sebutkan Contoh PPE Untuk Teknisi Listrik?", "id": "Sarung Tangan Isolasi Sepatu Safety Helm." },
  { "en": "Apa Itu Prosedur Lockout-Tagout (LOTO)?", "id": "Prosedur Keamanan Mengisolasi Sumber Energi Berbahaya." },
  { "en": "Mengapa Prosedur LOTO Penting?", "id": "Mencegah Kecelakaan Saat Perbaikan Atau Perawatan." },
  { "en": "Apa Itu Busbar?", "id": "Batang Konduktor Tembaga Atau Aluminium." },
  { "en": "Dimana Busbar Biasa Digunakan?", "id": "Digunakan Dalam Panel Distribusi Daya Listrik." },
  { "en": "Apa Itu Sambungan P-N (P-N Junction)?", "id": "Batas Pertemuan Semikonduktor Tipe-P Tipe-N." },
  { "en": "Apa Itu Daerah Deplesi (Depletion Region)?", "id": "Daerah Sekitar Sambungan P-N Tanpa Pembawa." },
  { "en": "Apa Itu Panjar Maju (Forward Bias)?", "id": "Memberi Tegangan Positif Ke Sisi P." },
  { "en": "Apa Akibat Pemberian Panjar Maju?", "id": "Daerah Deplesi Menyempit Dan Arus Mengalir." },
  { "en": "Apa Itu Panjar Mundur (Reverse Bias)?", "id": "Memberi Tegangan Negatif Ke Sisi P." },
  { "en": "Apa Akibat Pemberian Panjar Mundur?", "id": "Daerah Deplesi Melebar Menghambat Arus." },
  { "en": "Apa Itu Tegangan Tembus (Breakdown Voltage)?", "id": "Tegangan Mundur Yang Merusak Sambungan P-N." },
  { "en": "Apa Itu Zener Breakdown?", "id": "Tembus Tegangan Pada Dioda Doping Tinggi." },
  { "en": "Apa Itu Avalanche Breakdown?", "id": "Tembus Tegangan Akibat Tumbukan Pembawa Muatan." },
  { "en": "Apa Pernyataan Dari Hukum Lenz?", "id": "Arus Induksi Melawan Perubahan Fluks Penyebabnya." },
  { "en": "Apa Itu Induktansi Diri (Self-Inductance)?", "id": "Sifat Kumparan Hasilkan GGL Induksi Diri." },
  { "en": "Apa Itu Induktansi Mutual (Mutual Inductance)?", "id": "GGL Terinduksi Akibat Perubahan Arus Kumparan Lain." },
  { "en": "Apa Itu Koefisien Kopling Magnetik?", "id": "Ukuran Seberapa Erat Dua Kumparan Terhubung." },
  { "en": "Berapa Nilai Koefisien Kopling Ideal?", "id": "Nilai Koefisien Kopling Ideal Adalah Satu." },
  { "en": "Apa Itu Teorema Transfer Daya Maksimum?", "id": "Transfer Daya Maksimal Saat Impedansi Sesuai." },
  { "en": "Kapan Transfer Daya Maksimum Terjadi?", "id": "Saat Hambatan Beban Sama Dengan Sumber." },
  { "en": "Apa Itu Dualitas Dalam Teori Rangkaian?", "id": "Hubungan Antar Konsep Yang Saling Berlawanan." },
  { "en": "Apa Dual Dari Tegangan?", "id": "Dual Dari Tegangan Adalah Arus Listrik." },
  { "en": "Apa Dual Dari Hambatan?", "id": "Dual Dari Hambatan Adalah Konduktansi." },
  { "en": "Apa Dual Dari Rangkaian Seri?", "id": "Dual Dari Rangkaian Seri Adalah Paralel." },
  { "en": "Apa Itu Tabel Kebenaran (Truth Table)?", "id": "Tabel Yang Menunjukkan Keluaran Logika." },
  { "en": "Apa Itu Peta Karnaugh (K-Map)?", "id": "Metode Grafis Untuk Menyederhanakan Fungsi Logika." },
  { "en": "Apa Tujuan Utama Penggunaan Peta Karnaugh?", "id": "Menyederhanakan Persamaan Logika Boolean." },
  { "en": "Apa Itu Teorema De Morgan?", "id": "Aturan Mengubah Operasi AND Menjadi OR." },
  { "en": "Apa Kepanjangan TTL (Transistor-Transistor Logic)?", "id": "Keluarga Gerbang Logika Berbasis Transistor BJT." },
  { "en": "Apa Kepanjangan CMOS (Complementary Metal-Oxide-Semiconductor)?", "id": "Keluarga Logika Berbasis Transistor MOSFET." },
  { "en": "Apa Keunggulan Logika CMOS Dibanding TTL?", "id": "Konsumsi Daya Jauh Lebih Rendah." },
  { "en": "Apa Itu Fan-Out Dalam Gerbang Logika?", "id": "Jumlah Maksimum Input Yang Dapat Digerakkan." },
  { "en": "Apa Itu Fan-In Dalam Gerbang Logika?", "id": "Jumlah Maksimum Input Pada Satu Gerbang." },
  { "en": "Apa Itu Propagation Delay?", "id": "Waktu Tunda Sinyal Dari Input Ke Output." },
  { "en": "Apa Itu Sinyal Gelombang Kotak (Square Wave)?", "id": "Sinyal Periodik Dengan Dua Level Tegangan." },
  { "en": "Apa Itu Sinyal Gelombang Segitiga (Triangle Wave)?", "id": "Sinyal Yang Naik Turun Secara Linear." },
  { "en": "Apa Itu Sinyal Gigi Gergaji (Sawtooth Wave)?", "id": "Sinyal Naik Linear Lalu Turun Cepat." },
  { "en": "Apa Itu Rise Time (Waktu Naik)?", "id": "Waktu Sinyal Naik Dari 10% Ke 90%." },
  { "en": "Apa Itu Fall Time (Waktu Turun)?", "id": "Waktu Sinyal Turun Dari 90% Ke 10%." },
  { "en": "Apa Itu Slew Rate Pada Op-Amp?", "id": "Laju Perubahan Tegangan Output Maksimum." },
  { "en": "Apa Itu Common-Mode Rejection Ratio (CMRR)?", "id": "Kemampuan Op-Amp Menolak Sinyal Mode Sama." },
  { "en": "Apa Itu Faktor Daya Mendahului (Leading)?", "id": "Arus Mendahului Tegangan Pada Beban Kapasitif." },
  { "en": "Apa Itu Faktor Daya Tertinggal (Lagging)?", "id": "Arus Tertinggal Dari Tegangan Beban Induktif." },
  { "en": "Apa Itu Fasa Dalam Gelombang AC?", "id": "Posisi Sudut Gelombang Pada Titik Waktu." },
  { "en": "Apa Itu Perbedaan Fasa (Phase Difference)?", "id": "Perbedaan Sudut Antara Dua Gelombang Sinusoidal." },
  { "en": "Berapa Perbedaan Fasa Antara Tegangan Dan Arus Resistif?", "id": "Tidak Ada Perbedaan Fasa Alias Sefasa." },
  { "en": "Apa Itu Belitan Medan (Field Winding)?", "id": "Kumparan Pembangkit Medan Magnet Pada Mesin." },
  { "en": "Apa Itu Armatur Atau Jangkar?", "id": "Bagian Mesin Listrik Tempat GGL Diinduksikan." },
  { "en": "Apa Itu GGL Balik (Back EMF)?", "id": "Tegangan Terinduksi Yang Melawan Arus Motor." },
  { "en": "Apa Fungsi GGL Balik Pada Motor?", "id": "Membatasi Arus Dan Mengatur Kecepatan Motor." },
  { "en": "Apa Itu Kecepatan Sinkron?", "id": "Kecepatan Putar Medan Magnet Stator." },
  { "en": "Bagaimana Rumus Menghitung Kecepatan Sinkron?", "id": "120 Kali Frekuensi Dibagi Jumlah Kutub." },
  { "en": "Apa Itu Eksitasi Pada Mesin Sinkron?", "id": "Pemberian Arus DC Ke Belitan Medan." },
  { "en": "Apa Itu Starting Torque (Torsi Awal)?", "id": "Torsi Yang Dihasilkan Motor Saat Mulai." },
  { "en": "Apa Itu Running Torque (Torsi Jalan)?", "id": "Torsi Yang Dihasilkan Motor Saat Berputar." },
  { "en": "Apa Itu Photodiode?", "id": "Dioda Yang Sensitif Terhadap Intensitas Cahaya." },
  { "en": "Apa Itu Phototransistor?", "id": "Transistor Yang Dikendalikan Oleh Intensitas Cahaya." },
  { "en": "Apa Itu Optocoupler Atau Optoisolator?", "id": "Komponen Isolasi Sirkuit Menggunakan Cahaya." },
  { "en": "Mengapa Optocoupler Digunakan Dalam Rangkaian?", "id": "Untuk Isolasi Listrik Antara Dua Sirkuit." },
  { "en": "Apa Itu Varistor?", "id": "Resistor Yang Nilainya Tergantung Pada Tegangan." },
  { "en": "Apa Fungsi Utama Varistor?", "id": "Melindungi Rangkaian Dari Lonjakan Tegangan Tinggi." },
  { "en": "Apa Itu Ferrite Bead?", "id": "Komponen Pasif Untuk Menekan Noise Frekuensi Tinggi." },
  { "en": "Apa Itu Thyristor?", "id": "Keluarga Perangkat Semikonduktor Empat Lapis (PNPN)." },
  { "en": "Sebutkan Contoh Perangkat Thyristor?", "id": "Contohnya Adalah SCR TRIAC Dan DIAC." },
  { "en": "Apa Itu Arus Latching?", "id": "Arus Minimum Agar Thyristor Tetap Menyala." },
  { "en": "Apa Itu Arus Holding?", "id": "Arus Minimum Agar Thyristor Tidak Mati." },
  { "en": "Apa Itu Jitter Dalam Sinyal Digital?", "id": "Variasi Waktu Sinyal Dari Posisi Idealnya." },
  { "en": "Apa Itu Interkoneksi?", "id": "Jaringan Listrik Yang Menghubungkan Beberapa Area." },
  { "en": "Apa Keuntungan Sistem Interkoneksi Listrik?", "id": "Meningkatkan Keandalan Dan Efisiensi Sistem." },
  { "en": "Apa Itu Sistem Proteksi Listrik?", "id": "Sistem Pengaman Jaringan Dari Gangguan." },
  { "en": "Apa Fungsi Relai Proteksi?", "id": "Mendeteksi Gangguan Dan Memberi Sinyal Trip." },
  { "en": "Apa Itu Gangguan Hubung Singkat Fasa Ke Tanah?", "id": "Hubungan Langsung Antara Konduktor Fasa Ke Tanah." },
  { "en": "Apa Itu Gangguan Hubung Singkat Antar Fasa?", "id": "Hubungan Langsung Antara Dua Atau Tiga Fasa." },
  { "en": "Apa Itu Kestabilan Sistem Tenaga?", "id": "Kemampuan Sistem Kembali Normal Setelah Gangguan." },
  { "en": "Apa Itu Kestabilan Transien?", "id": "Kestabilan Sistem Segera Setelah Gangguan Besar." },
  { "en": "Apa Itu Inrush Current?", "id": "Arus Masuk Tinggi Saat Trafo Dihidupkan." },
  { "en": "Apa Itu Harmonisa Dalam Sistem Tenaga?", "id": "Gelombang Distorsi Dengan Frekuensi Kelipatan Fundamental." },
  { "en": "Apa Sumber Utama Harmonisa?", "id": "Beban Non-Linier Seperti Penyearah Dan Inverter." },
  { "en": "Apa Efek Negatif Harmonisa?", "id": "Menyebabkan Pemanasan Berlebih Dan Kegagalan Peralatan." },
  { "en": "Apa Itu Filter Harmonisa?", "id": "Rangkaian Untuk Meredam Atau Menghilangkan Harmonisa." },
  { "en": "Apa Itu Sistem Kendali Terdistribusi (DCS)?", "id": "Sistem Otomasi Dengan Kontroler Tersebar." },
  { "en": "Apa Kepanjangan PLC (Programmable Logic Controller)?", "id": "Kontroler Logika Terprogram (Programmable Logic Controller)." },
  { "en": "Apa Fungsi Utama PLC?", "id": "Otomatisasi Proses Industri Seperti Di Pabrik." },
  { "en": "Apa Bahasa Pemrograman Umum Untuk PLC?", "id": "Bahasa Pemrograman Umum Adalah Diagram Tangga." },
  { "en": "Apa Itu Antarmuka Manusia-Mesin (HMI)?", "id": "Panel Grafis Untuk Interaksi Dengan Mesin." },
  { "en": "Apa Itu Aktuator?", "id": "Komponen Yang Menggerakkan Mekanisme Atau Sistem." },
  { "en": "Sebutkan Contoh Aktuator Listrik?", "id": "Contohnya Adalah Solenoid Dan Motor Listrik." },
  { "en": "Apa Itu Solenoid?", "id": "Kumparan Kawat Yang Menghasilkan Medan Magnet." },
  { "en": "Apa Itu Katup Solenoid (Solenoid Valve)?", "id": "Katup Yang Dioperasikan Secara Elektromekanis." },
  { "en": "Apa Itu Efisiensi Energi?", "id": "Rasio Output Energi Berguna Terhadap Input." },
  { "en": "Mengapa Efisiensi Energi Penting?", "id": "Mengurangi Biaya Operasi Dan Dampak Lingkungan." },
  { "en": "Apa Itu Audit Energi?", "id": "Inspeksi Untuk Mengidentifikasi Peluang Hemat Energi." },
  { "en": "Apa Itu Konversi Analog Ke Digital?", "id": "Proses Mengubah Sinyal Analog Menjadi Digital." },
  { "en": "Apa Itu Resolusi ADC?", "id": "Jumlah Bit Yang Digunakan Mewakili Sinyal." },
  { "en": "Apa Itu Laju Sampling (Sampling Rate)?", "id": "Seberapa Sering Sinyal Analog Diukur." },
  { "en": "Apa Bunyi Teorema Sampling Nyquist?", "id": "Laju Sampling Harus Dua Kali Frekuensi Maksimal." },
  { "en": "Apa Itu Aliasing?", "id": "Efek Distorsi Akibat Laju Sampling Rendah." },
  { "en": "Apa Fungsi Dari Filter Lolos Bawah?", "id": "Melewatkan Frekuensi Rendah Meredam Frekuensi Tinggi." },
  { "en": "Apa Fungsi Dari Filter Lolos Atas?", "id": "Melewatkan Frekuensi Tinggi Meredam Frekuensi Rendah." },
  { "en": "Apa Fungsi Dari Filter Lolos Pita?", "id": "Hanya Melewatkan Rentang Frekuensi Tertentu." },
  { "en": "Apa Fungsi Dari Filter Tolak Pita?", "id": "Meredam Rentang Frekuensi Tertentu Yang Spesifik." },
  { "en": "Apa Itu Frekuensi Cutoff?", "id": "Frekuensi Dimana Daya Sinyal Setengah." },
  { "en": "Apa Itu Orde Filter?", "id": "Menentukan Tingkat Kemiringan Kurva Respon Filter." },
  { "en": "Apa Itu Filter Pasif?", "id": "Filter Yang Terbuat Dari Komponen Pasif." },
  { "en": "Apa Itu Filter Aktif?", "id": "Filter Yang Menggunakan Komponen Aktif Op-Amp." },
  { "en": "Apa Keuntungan Dari Filter Aktif?", "id": "Dapat Memberikan Penguatan Sinyal." },
  { "en": "Apa Kepanjangan MOSFET?", "id": "Metal-Oxide-Semiconductor Field-Effect Transistor Adalah Kepanjangannya." },
  { "en": "Sebutkan Dua Tipe Kanal MOSFET?", "id": "Ada Tipe Kanal-N Dan Tipe Kanal-P." },
  { "en": "Sebutkan Dua Mode Utama Transistor MOSFET?", "id": "Mode Peningkatan (Enhancement) Dan Mode Penipisan (Depletion)." },
  { "en": "Apa Kepanjangan IGBT?", "id": "Insulated-Gate Bipolar Transistor Adalah Kepanjangannya." },
  { "en": "Apa Keunggulan Utama Transistor IGBT?", "id": "Gabungan Kecepatan MOSFET Daya BJT." },
  { "en": "Apa Itu Dioda Schottky?", "id": "Dioda Dengan Tegangan Maju Sangat Rendah." },
  { "en": "Apa Keuntungan Utama Dioda Schottky?", "id": "Kecepatan Switching Sangat Cepat." },
  { "en": "Apa Itu Saluran Transmisi?", "id": "Struktur Pemandu Gelombang Elektromagnetik Atau Listrik." },
  { "en": "Apa Itu Impedansi Karakteristik?", "id": "Impedansi Saluran Transmisi Tak Terhingga." },
  { "en": "Apa Itu Koefisien Refleksi?", "id": "Rasio Amplitudo Gelombang Pantul Dan Datang." },
  { "en": "Apa Itu Gelombang Berdiri (Standing Wave)?", "id": "Superposisi Gelombang Datang Dan Gelombang Pantul." },
  { "en": "Apa Kepanjangan SWR (Standing Wave Ratio)?", "id": "Standing Wave Ratio Atau Rasio Gelombang Berdiri." },
  { "en": "Berapa Nilai SWR Yang Ideal?", "id": "Nilai SWR Ideal Adalah Satu Banding Satu." },
  { "en": "Apa Akibat Nilai SWR Yang Buruk?", "id": "Daya Tidak Tersalur Efisien Ke Beban." },
  { "en": "Apa Itu Pencocokan Impedansi (Impedance Matching)?", "id": "Menyesuaikan Impedansi Sumber Dan Beban." },
  { "en": "Mengapa Pencocokan Impedansi Penting?", "id": "Untuk Transfer Daya Maksimal Tanpa Refleksi." },
  { "en": "Apa Itu Radiasi Antena?", "id": "Proses Pemancaran Energi Elektromagnetik Oleh Antena." },
  { "en": "Apa Itu Pola Radiasi Antena?", "id": "Representasi Grafis Arah Pancaran Energi Antena." },
  { "en": "Apa Itu Gain Antena?", "id": "Kemampuan Antena Memfokuskan Energi Arah Tertentu." },
  { "en": "Apa Itu Direktifitas Antena?", "id": "Rasio Intensitas Radiasi Maksimum Terhadap Rata-Rata." },
  { "en": "Apa Itu Antena Dipol?", "id": "Antena Sederhana Terdiri Dari Dua Konduktor." },
  { "en": "Apa Itu Antena Monopol?", "id": "Antena Setengah Dipol Dengan Bidang Tanah." },
  { "en": "Apa Itu Bidang Tanah (Ground Plane)?", "id": "Permukaan Konduktif Yang Bertindak Sebagai Reflektor." },
  { "en": "Apa Itu Resistor Pull-up?", "id": "Menarik Sinyal Ke Level Tegangan Tinggi." },
  { "en": "Apa Itu Resistor Pull-down?", "id": "Menarik Sinyal Ke Level Tegangan Rendah." },
  { "en": "Apa Fungsi Resistor Pull-up Atau Pull-down?", "id": "Memastikan Keadaan Logika Sinyal Tetap Tentu." },
  { "en": "Apa Itu Debouncing?", "id": "Mengatasi Pantulan Sinyal Pada Saklar Mekanis." },
  { "en": "Mengapa Debouncing Diperlukan Untuk Tombol?", "id": "Mencegah Pembacaan Input Ganda Yang Salah." },
  { "en": "Apa Itu Loop Umpan Balik Negatif?", "id": "Umpan Balik Yang Mengurangi Sinyal Kesalahan." },
  { "en": "Apa Efek Umpan Balik Negatif?", "id": "Meningkatkan Stabilitas Dan Linearitas Sistem." },
  { "en": "Apa Itu Loop Umpan Balik Positif?", "id": "Umpan Balik Yang Menambah Sinyal Kesalahan." },
  { "en": "Apa Efek Umpan Balik Positif?", "id": "Menyebabkan Osilasi Atau Ketidakstabilan Sistem." },
  { "en": "Apa Kepanjangan DSP (Digital Signal Processing)?", "id": "Pemrosesan Sinyal Digital (Digital Signal Processing)." },
  { "en": "Apa Kepanjangan FFT (Fast Fourier Transform)?", "id": "Algoritma Efisien Menghitung Transformasi Fourier Diskrit." },
  { "en": "Apa Itu Sistem Per-Unit?", "id": "Normalisasi Besaran Listrik Dengan Nilai Dasar." },
  { "en": "Mengapa Sistem Per-Unit Digunakan?", "id": "Menyederhanakan Analisis Sistem Tenaga Listrik." },
  { "en": "Apa Itu Analisis Gangguan (Fault Analysis)?", "id": "Menganalisis Efek Hubung Singkat Pada Sistem." },
  { "en": "Apa Itu Arus Gangguan Simetris?", "id": "Arus Gangguan Yang Melibatkan Ketiga Fasa." },
  { "en": "Apa Itu Arus Gangguan Asimetris?", "id": "Arus Gangguan Yang Tidak Melibatkan Ketiga Fasa." },
  { "en": "Apa Itu Kurva Histeresis?", "id": "Grafik Hubungan Kerapatan Fluks Dan Medan." },
  { "en": "Apa Itu Remanensi Atau Magnet Sisa?", "id": "Magnetisasi Tersisa Setelah Medan Dihilangkan." },
  { "en": "Apa Itu Gaya Koersif?", "id": "Kekuatan Medan Magnet Balik Untuk Menghilangkan Remanensi." },
  { "en": "Apa Itu Bahan Magnetik Keras?", "id": "Bahan Sulit Dimagnetisasi Dan Sulit Dihilangkan." },
  { "en": "Apa Itu Bahan Magnetik Lunak?", "id": "Bahan Mudah Dimagnetisasi Dan Mudah Dihilangkan." },
  { "en": "Sebutkan Contoh Bahan Magnetik Keras?", "id": "Contohnya Adalah Neodymium Dan Alnico." },
  { "en": "Sebutkan Contoh Bahan Magnetik Lunak?", "id": "Contohnya Adalah Besi Murni Dan Ferit." },
  { "en": "Apa Kepanjangan IP (Ingress Protection)?", "id": "Standar Perlindungan Terhadap Benda Padat Cair." },
  { "en": "Apa Arti Digit Pertama Kode IP?", "id": "Perlindungan Terhadap Masuknya Benda Padat." },
  { "en": "Apa Arti Digit Kedua Kode IP?", "id": "Perlindungan Terhadap Masuknya Cairan Atau Air." },
  { "en": "Apa Kepanjangan NEMA?", "id": "National Electrical Manufacturers Association Adalah Kepanjangannya." },
  { "en": "Apa Itu Standar NEMA?", "id": "Standar Untuk Peralatan Listrik Di Amerika Utara." },
  { "en": "Apa Kepanjangan NEC (National Electrical Code)?", "id": "Aturan Standar Instalasi Listrik Di Amerika." },
  { "en": "Apa Tujuan Utama Dari NEC?", "id": "Menjamin Keamanan Pemasangan Instalasi Listrik." },
  { "en": "Apa Itu Kelas Isolasi Motor?", "id": "Menunjukkan Batas Suhu Operasi Maksimum Belitan." },
  { "en": "Apa Itu Duty Cycle Motor?", "id": "Menunjukkan Pola Operasi Motor Secara Kontinu." },
  { "en": "Apa Itu Nameplate Pada Motor?", "id": "Label Spesifikasi Teknis Yang Tertera Motor." },
  { "en": "Apa Itu Starting Bintang-Segitiga (Star-Delta)?", "id": "Metode Mengurangi Arus Start Motor Induksi." },
  { "en": "Mengapa Arus Start Motor Perlu Dibatasi?", "id": "Mencegah Jatuh Tegangan Pada Jaringan Listrik." },
  { "en": "Apa Itu Soft Starter?", "id": "Perangkat Elektronik Untuk Mengurangi Tegangan Start." },
  { "en": "Apa Kepanjangan VFD (Variable Frequency Drive)?", "id": "Penggerak Frekuensi Variabel (Variable Frequency Drive)." },
  { "en": "Apa Fungsi Utama Dari VFD?", "id": "Mengatur Kecepatan Putaran Motor AC." },
  { "en": "Bagaimana VFD Mengatur Kecepatan Motor?", "id": "Dengan Mengubah Frekuensi Tegangan Masukan Motor." },
  { "en": "Apa Itu Pengereman Regeneratif (Regenerative Braking)?", "id": "Mengubah Energi Kinetik Motor Menjadi Listrik." },
  { "en": "Apa Itu Pengereman Dinamis (Dynamic Braking)?", "id": "Mengubah Energi Kinetik Menjadi Panas Resistor." },
  { "en": "Apa Itu Arus Konvensional?", "id": "Arah Aliran Muatan Positif Dalam Rangkaian." },
  { "en": "Apa Itu Aliran Elektron?", "id": "Arah Aliran Elektron Sebenarnya Dalam Rangkaian." },
  { "en": "Apa Itu Disipasi Daya?", "id": "Perubahan Energi Listrik Menjadi Bentuk Lain." },
  { "en": "Bagaimana Resistor Mendisipasikan Daya?", "id": "Resistor Mendisipasikan Daya Menjadi Energi Panas." },
  { "en": "Apa Itu Rangkaian Resonator?", "id": "Rangkaian Yang Berosilasi Pada Frekuensi Tertentu." },
  { "en": "Apa Itu Kristal Osilator?", "id": "Osilator Sangat Stabil Menggunakan Kristal Piezoelektrik." },
  { "en": "Apa Itu Atenuasi (Attenuation)?", "id": "Pelemahan Kekuatan Sinyal Saat Merambat." },
  { "en": "Apa Itu Penguatan (Amplification)?", "id": "Proses Peningkatan Kekuatan Atau Amplitudo Sinyal." },
  { "en": "Apa Satuan Penguatan Dalam Decibel?", "id": "Penguatan Diukur Dalam Satuan Decibel (dB)." },
  { "en": "Apa Itu Impedansi Input?", "id": "Impedansi Yang Terlihat Oleh Sumber Sinyal." },
  { "en": "Apa Itu Impedansi Output?", "id": "Impedansi Internal Yang Dilihat Oleh Beban." },
  { "en": "Apa Itu Buffer Amplifier?", "id": "Penguat Dengan Gain Satu Impedansi Input Tinggi." },
  { "en": "Apa Fungsi Buffer Amplifier?", "id": "Mengisolasi Sumber Sinyal Dari Beban." },
  { "en": "Apa Itu Rangkaian Terbuka (Open Loop)?", "id": "Rangkaian Tanpa Adanya Jalur Umpan Balik." },
  { "en": "Apa Itu Rangkaian Tertutup (Closed Loop)?", "id": "Rangkaian Yang Menggunakan Jalur Umpan Balik." },
  { "en": "Apa Itu Konduktor Tanam (Buried Conductor)?", "id": "Konduktor Yang Dipasang Di Dalam Tanah." },
  { "en": "Apa Itu Sistem Distribusi Radial?", "id": "Jaringan Distribusi Dengan Satu Arah Aliran." },
  { "en": "Apa Itu Sistem Distribusi Ring?", "id": "Jaringan Distribusi Membentuk Loop Tertutup." },
  { "en": "Apa Keuntungan Sistem Distribusi Ring?", "id": "Keandalan Lebih Tinggi Dibanding Sistem Radial." },
  { "en": "Apa Itu Proteksi Arus Lebih?", "id": "Proteksi Yang Bekerja Berdasarkan Arus Berlebih." },
  { "en": "Apa Itu Proteksi Jarak (Distance Protection)?", "id": "Proteksi Berdasarkan Pengukuran Impedansi Saluran." },
  { "en": "Apa Itu Transformasi Sumber (Source Transformation)?", "id": "Mengubah Sumber Tegangan Ke Sumber Arus." },
  { "en": "Apa Syarat Melakukan Transformasi Sumber?", "id": "Sumber Tegangan Harus Seri Dengan Resistor." },
  { "en": "Apa Teorema Millman?", "id": "Menyederhanakan Rangkaian Paralel Beberapa Sumber." },
  { "en": "Apa Teorema Resiprositas (Reciprocity Theorem)?", "id": "Posisi Sumber Tegangan Dan Arus Ditukar." },
  { "en": "Apa Itu Beban Seimbang (Balanced Load)?", "id": "Beban Tiga Fasa Dengan Impedansi Identik." },
  { "en": "Apa Itu Beban Tidak Seimbang (Unbalanced Load)?", "id": "Beban Tiga Fasa Dengan Impedansi Berbeda." },
  { "en": "Apa Itu Urutan Fasa (Phase Sequence)?", "id": "Urutan Puncak Tegangan Dalam Sistem Tiga-Fasa." },
  { "en": "Sebutkan Dua Jenis Urutan Fasa?", "id": "Urutan Fasa Positif Dan Urutan Fasa Negatif." },
  { "en": "Apa Metode Dua Wattmeter?", "id": "Mengukur Daya Total Sistem Tiga Fasa." },
  { "en": "Kapan Metode Dua Wattmeter Digunakan?", "id": "Untuk Mengukur Daya Pada Beban Seimbang." },
  { "en": "Apa Itu Konstanta Dielektrik?", "id": "Rasio Permitivitas Bahan Terhadap Ruang Hampa." },
  { "en": "Apa Itu Saturasi Magnetik?", "id": "Kondisi Saat Bahan Tak Bisa Dimagnetisasi Lagi." },
  { "en": "Apa Itu Pelindung Elektromagnetik (Shielding)?", "id": "Menggunakan Konduktor Untuk Memblokir Medan Elektromagnetik." },
  { "en": "Mengapa Pelindung Elektromagnetik Diperlukan?", "id": "Melindungi Sirkuit Sensitif Dari Interferensi." },
  { "en": "Apa Itu Efek Hall (Hall Effect)?", "id": "Tegangan Timbul Melintang Akibat Medan Magnet." },
  { "en": "Apa Aplikasi Dari Efek Hall?", "id": "Digunakan Dalam Berbagai Jenis Sensor Magnetik." },
  { "en": "Apa Itu LCR Meter?", "id": "Alat Ukur Nilai Induktansi Kapasitansi Resistansi." },
  { "en": "Apa Itu Penganalisis Spektrum (Spectrum Analyzer)?", "id": "Menampilkan Komponen Frekuensi Dari Suatu Sinyal." },
  { "en": "Apa Itu Penganalisis Logika (Logic Analyzer)?", "id": "Menganalisis Dan Menampilkan Sinyal Digital." },
  { "en": "Apa Itu Tachometer?", "id": "Alat Untuk Mengukur Kecepatan Putaran Poros." },
  { "en": "Apa Itu Mesin Keadaan (State Machine)?", "id": "Model Komputasi Berdasarkan Status Dan Transisi." },
  { "en": "Apa Itu Rangkaian Sinkron?", "id": "Rangkaian Digital Yang Bekerja Dengan Sinyal Clock." },
  { "en": "Apa Itu Rangkaian Asinkron?", "id": "Rangkaian Digital Tanpa Sinyal Clock Global." },
  { "en": "Apa Itu Glitch Dalam Sinyal Digital?", "id": "Pulsa Sesaat Yang Tidak Diinginkan." },
  { "en": "Apa Itu Hazard Dalam Rangkaian Logika?", "id": "Potensi Glitch Akibat Penundaan Propagasi." },
  { "en": "Apa Kepanjangan UPS (Uninterruptible Power Supply)?", "id": "Uninterruptible Power Supply Atau Catu Daya Bebas Hambatan." },
  { "en": "Apa Fungsi Utama Dari UPS?", "id": "Menyediakan Daya Cadangan Saat Listrik Padam." },
  { "en": "Apa Itu UPS Tipe Standby (Offline)?", "id": "UPS Yang Aktif Hanya Saat Listrik Padam." },
  { "en": "Apa Itu UPS Tipe Online?", "id": "UPS Yang Terus Menerus Mengolah Daya Listrik." },
  { "en": "Apa Keunggulan UPS Tipe Online?", "id": "Memberikan Proteksi Daya Listrik Paling Baik." },
  { "en": "Apa Fungsi Dari Konverter Buck (Buck Converter)?", "id": "Menurunkan Level Tegangan DC Secara Efisien." },
  { "en": "Apa Fungsi Dari Konverter Boost (Boost Converter)?", "id": "Menaikkan Level Tegangan DC Secara Efisien." },
  { "en": "Apa Fungsi Dari Konverter Buck-Boost?", "id": "Dapat Menaikkan Atau Menurunkan Tegangan DC." },
  { "en": "Apa Itu Topologi Catu Daya?", "id": "Struktur Atau Desain Dari Suatu Rangkaian Catu Daya." },
  { "en": "Apa Itu Multiplexing?", "id": "Mengirim Beberapa Sinyal Melalui Satu Saluran." },
  { "en": "Apa Itu FDM (Frequency Division Multiplexing)?", "id": "Multiplexing Dengan Membagi Pita Frekuensi." },
  { "en": "Apa Itu TDM (Time Division Multiplexing)?", "id": "Multiplexing Dengan Membagi Slot Waktu." },
  { "en": "Apa Itu Noise Figure?", "id": "Ukuran Degradasi SNR Oleh Suatu Komponen." },
  { "en": "Apa Itu Integritas Sinyal (Signal Integrity)?", "id": "Ukuran Kualitas Sinyal Listrik Yang Ditransmisikan." },
  { "en": "Apa Yang Dimaksud Dengan Ampacity Konduktor?", "id": "Arus Maksimum Yang Dapat Dibawa Konduktor." },
  { "en": "Faktor Apa Yang Mempengaruhi Ampacity?", "id": "Ukuran Konduktor Suhu Sekitar Dan Isolasi." },
  { "en": "Apa Itu Pipa Listrik (Conduit)?", "id": "Pipa Pelindung Untuk Kabel Atau Kawat Listrik." },
  { "en": "Apa Fungsi Dari Kotak Sambung (Junction Box)?", "id": "Melindungi Sambungan Kabel Listrik Dari Lingkungan." },
  { "en": "Apa Arti Rating Tegangan Kabel?", "id": "Tegangan Maksimum Yang Aman Untuk Kabel." },
  { "en": "Apa Itu Kabel NYA?", "id": "Kabel Tembaga Berinti Tunggal Berisolasi PVC." },
  { "en": "Apa Itu Kabel NYM?", "id": "Kabel Berinti Lebih Dari Satu Berisolasi PVC." },
  { "en": "Apa Itu Kode PUIL?", "id": "Peraturan Umum Instalasi Listrik Di Indonesia." },
  { "en": "Apa Itu Impedansi Gelombang Ruang Hampa?", "id": "Impedansi Ruang Hampa Sekitar 377 Ohm." },
  { "en": "Apa Itu Desah Termal (Thermal Noise)?", "id": "Derau Akibat Agitasi Termal Pembawa Muatan." },
  { "en": "Apa Nama Lain Desah Termal?", "id": "Nama Lainnya Adalah Johnson-Nyquist Noise." },
  { "en": "Apa Itu Desah Tembakan (Shot Noise)?", "id": "Derau Akibat Sifat Diskrit Muatan Listrik." },
  { "en": "Apa Itu Flicker Noise?", "id": "Derau Frekuensi Rendah Dengan Spektrum 1/f." },
  { "en": "Apa Itu Op-Amp Diferensiator?", "id": "Rangkaian Op-Amp Yang Melakukan Operasi Diferensial." },
  { "en": "Apa Itu Op-Amp Integrator?", "id": "Rangkaian Op-Amp Yang Melakukan Operasi Integral." },
  { "en": "Apa Itu Comparator (Pembanding)?", "id": "Membandingkan Dua Tegangan Dan Menghasilkan Output." },
  { "en": "Apa Itu Schmitt Trigger?", "id": "Komparator Dengan Histeresis Untuk Mengurangi Noise." },
  { "en": "Apa Fungsi Dioda Freewheeling (Flyback)?", "id": "Melindungi Rangkaian Dari Lonjakan Tegangan Induktif." },
  { "en": "Dimana Dioda Freewheeling Biasanya Dipasang?", "id": "Dipasang Paralel Dengan Beban Induktif." },
  { "en": "Apa Itu Rangkaian Snubber?", "id": "Rangkaian Peredam Lonjakan Tegangan Saat Switching." },
  { "en": "Apa Komponen Utama Rangkaian Snubber?", "id": "Terdiri Dari Resistor Dan Kapasitor Seri." },
  { "en": "Apa Itu Magnetoresistansi?", "id": "Perubahan Hambatan Bahan Akibat Medan Magnet." },
  { "en": "Apa Itu Efek Wiegand?", "id": "Sifat Magnetik Kawat Khusus Hasilkan Pulsa." },
  { "en": "Apa Itu Gelombang Mikro (Microwave)?", "id": "Gelombang Elektromagnetik Dengan Frekuensi Sangat Tinggi." },
  { "en": "Apa Itu Pemandu Gelombang (Waveguide)?", "id": "Struktur Logam Berongga Pemandu Gelombang Mikro." },
  { "en": "Apa Itu Kavitasi Resonansi (Cavity Resonator)?", "id": "Ruang Konduktif Untuk Menyimpan Energi Elektromagnetik." },
  { "en": "Apa Itu Magnetron?", "id": "Tabung Vakum Pembangkit Gelombang Mikro Daya Tinggi." },
  { "en": "Apa Itu Klystron?", "id": "Tabung Vakum Penguat Sinyal Frekuensi Tinggi." },
  { "en": "Apa Itu Traveling Wave Tube (TWT)?", "id": "Tabung Penguat Gelombang Mikro Berpita Lebar." },
  { "en": "Apa Itu Solid State Drive (SSD)?", "id": "Media Penyimpanan Menggunakan Sirkuit Terpadu." },
  { "en": "Apa Itu Arus Gelap (Dark Current)?", "id": "Arus Kecil Mengalir Tanpa Adanya Cahaya." },
  { "en": "Untuk Komponen Apa Arus Gelap Berlaku?", "id": "Berlaku Untuk Komponen Peka Cahaya." },
  { "en": "Apa Itu Efisiensi Kuantum?", "id": "Rasio Elektron Terkumpul Per Foton Masuk." },
  { "en": "Apa Itu Kepadatan Arus (Current Density)?", "id": "Besar Arus Listrik Per Satuan Luas." },
  { "en": "Apa Satuan Dari Kepadatan Arus?", "id": "Satuannya Adalah Ampere Per Meter Persegi." },
  { "en": "Apa Itu Momen Dipol Listrik?", "id": "Ukuran Pemisahan Muatan Listrik Positif Negatif." },
  { "en": "Apa Itu Polarisasi Dielektrik?", "id": "Pergeseran Muatan Dalam Bahan Dielektrik." },
  { "en": "Apa Itu Kerugian Dielektrik (Dielectric Loss)?", "id": "Disipasi Energi Panas Dalam Bahan Dielektrik." },
  { "en": "Apa Itu Arus Perpindahan (Displacement Current)?", "id": "Arus Yang Timbul Akibat Perubahan Medan." },
  { "en": "Siapa Yang Mengusulkan Konsep Arus Perpindahan?", "id": "James Clerk Maxwell Mengusulkan Konsep Ini." },
  { "en": "Apa Itu Potensial Vektor Magnetik?", "id": "Besaran Vektor Yang Curl-nya Adalah Medan Magnet." },
  { "en": "Apa Itu Teorema Poynting?", "id": "Menjelaskan Aliran Energi Dalam Medan Elektromagnetik." },
  { "en": "Apa Itu Vektor Poynting?", "id": "Menunjukkan Arah Dan Besaran Transfer Energi." },
  { "en": "Apa Itu Teknik Modulasi Pulsa?", "id": "Modulasi Yang Mengubah Parameter Rangkaian Pulsa." },
  { "en": "Apa Kepanjangan PAM (Pulse Amplitude Modulation)?", "id": "Amplitudo Pulsa Bervariasi Sesuai Sinyal Informasi." },
  { "en": "Apa Kepanjangan PDM (Pulse Duration Modulation)?", "id": "Durasi Pulsa Bervariasi Sesuai Sinyal Informasi." },
  { "en": "Apa Kepanjangan PPM (Pulse Position Modulation)?", "id": "Posisi Pulsa Bervariasi Sesuai Sinyal Informasi." },
  { "en": "Apa Kepanjangan PCM (Pulse Code Modulation)?", "id": "Representasi Digital Dari Sinyal Analog." },
  { "en": "Apa Itu Crosstalk?", "id": "Interferensi Antara Dua Sinyal Pada Saluran." },
  { "en": "Apa Itu Interleaving?", "id": "Teknik Mengatur Data Melindungi Dari Burst Error." },
  { "en": "Apa Itu Kode Hamming?", "id": "Jenis Kode Pendeteksi Dan Pengoreksi Kesalahan." },
  { "en": "Apa Itu Parity Bit?", "id": "Bit Tambahan Untuk Mendeteksi Kesalahan Data." },
  { "en": "Apa Itu Redundansi Siklik (CRC)?", "id": "Teknik Pendeteksian Kesalahan Untuk Data Digital." },
  { "en": "Apa Itu Plot Bode (Bode Plot)?", "id": "Grafik Respon Frekuensi Suatu Sistem Kontrol." },
  { "en": "Plot Bode Terdiri Dari Dua Grafik Apa?", "id": "Grafik Magnitudo Dan Grafik Fasa." },
  { "en": "Apa Itu Margin Penguatan (Gain Margin)?", "id": "Ukuran Kestabilan Relatif Dalam Sistem Kontrol." },
  { "en": "Apa Itu Margin Fasa (Phase Margin)?", "id": "Ukuran Kestabilan Terhadap Penundaan Waktu." },
  { "en": "Apa Itu Plot Nyquist?", "id": "Metode Grafis Analisis Kestabilan Sistem." },
  { "en": "Apa Itu Kriteria Kestabilan Nyquist?", "id": "Menentukan Kestabilan Sistem Loop Tertutup." },
  { "en": "Apa Itu Root Locus?", "id": "Grafik Posisi Kutub Loop Tertutup." },
  { "en": "Apa Itu Pita Energi Pada Material?", "id": "Rentang Tingkat Energi Yang Boleh Dimiliki Elektron." },
  { "en": "Apa Itu Celah Pita (Band Gap)?", "id": "Energi Pemisah Antara Pita Valensi Konduksi." },
  { "en": "Bagaimana Celah Pita Pada Konduktor?", "id": "Pita Valensi Dan Konduksi Saling Tumpang Tindih." },
  { "en": "Bagaimana Celah Pita Pada Isolator?", "id": "Memiliki Celah Pita Energi Sangat Lebar." },
  { "en": "Apa Itu Level Energi Fermi?", "id": "Tingkat Energi Dengan Probabilitas Setengah Terisi." },
  { "en": "Apa Itu Semikonduktor Intrinsik?", "id": "Semikonduktor Murni Tanpa Adanya Bahan Dopant." },
  { "en": "Apa Itu Semikonduktor Ekstrinsik?", "id": "Semikonduktor Yang Telah Diberi Bahan Dopant." },
  { "en": "Apa Itu Proses Rekombinasi?", "id": "Proses Elektron Dan Hole Saling Menghilangkan." },
  { "en": "Apa Itu Waktu Hidup Pembawa (Carrier Lifetime)?", "id": "Waktu Rata-Rata Pembawa Muatan Ada." },
  { "en": "Apa Itu Islanding Dalam Sistem Tenaga?", "id": "Kondisi Dimana Sebagian Jaringan Terisolasi." },
  { "en": "Mengapa Islanding Berbahaya?", "id": "Dapat Membahayakan Pekerja Dan Merusak Peralatan." },
  { "en": "Apa Itu Studi Aliran Daya?", "id": "Analisis Aliran Daya Listrik Dalam Jaringan." },
  { "en": "Apa Itu Persamaan Ayunan (Swing Equation)?", "id": "Mendeskripsikan Dinamika Rotor Mesin Sinkron." },
  { "en": "Apa Kepanjangan FACTS?", "id": "Flexible AC Transmission Systems Adalah Kepanjangannya." },
  { "en": "Apa Tujuan Utama Dari FACTS?", "id": "Meningkatkan Kontrol Dan Kapasitas Transfer Daya." },
  { "en": "Apa Kepanjangan HVDC?", "id": "High-Voltage Direct Current Adalah Kepanjangannya." },
  { "en": "Apa Keuntungan Transmisi HVDC?", "id": "Kerugian Lebih Rendah Untuk Jarak Sangat Jauh." },
  { "en": "Apa Itu Kedalaman Kulit (Skin Depth)?", "id": "Ukuran Seberapa Dalam Arus AC Menembus." },
  { "en": "Apa Itu Kondisi Batas Elektromagnetik?", "id": "Perilaku Medan Di Batas Dua Medium." },
  { "en": "Apa Itu Filter FIR (Finite Impulse Response)?", "id": "Filter Digital Tanpa Menggunakan Umpan Balik." },
  { "en": "Apa Itu Filter IIR (Infinite Impulse Response)?", "id": "Filter Digital Yang Menggunakan Umpan Balik." },
  { "en": "Apa Keuntungan Filter FIR?", "id": "Selalu Stabil Dan Memiliki Fasa Linier." },
  { "en": "Apa Keuntungan Filter IIR?", "id": "Lebih Efisien Secara Komputasi Daripada FIR." },
  { "en": "Apa Itu Teorema Konvolusi?", "id": "Konvolusi Domain Waktu Perkalian Domain Frekuensi." },
  { "en": "Apa Fungsi Jendela (Windowing) Dalam DSP?", "id": "Mengurangi Kebocoran Spektral Saat Analisis Fourier." },
  { "en": "Apa Itu Termistor NTC?", "id": "Resistansi Turun Ketika Suhu Naik." },
  { "en": "Apa Itu Termistor PTC?", "id": "Resistansi Naik Ketika Suhu Naik." },
  { "en": "Apa Itu Dioda Varactor (Varicap)?", "id": "Dioda Yang Kapasitansinya Bervariasi Dengan Tegangan." },
  { "en": "Apa Aplikasi Utama Dioda Varactor?", "id": "Digunakan Dalam Rangkaian Penalaan Frekuensi (Tuning)." },
  { "en": "Apa Itu Dioda Gunn?", "id": "Dioda Pembangkit Gelombang Mikro Daya Rendah." },
  { "en": "Apa Itu Efek Gunn?", "id": "Fenomena Resistansi Diferensial Negatif." },
  { "en": "Apa Itu Elemen Peltier?", "id": "Komponen Termoelektrik Untuk Pemanasan Atau Pendinginan." },
  { "en": "Apa Kepanjangan VHDL?", "id": "VHSIC Hardware Description Language Adalah Kepanjangannya." },
  { "en": "Apa Itu Verilog?", "id": "Bahasa Deskripsi Perangkat Keras (Hardware Description Language)." },
  { "en": "Apa Fungsi VHDL Atau Verilog?", "id": "Mendeskripsikan Dan Mensimulasikan Sirkuit Digital." },
  { "en": "Apa Kepanjangan FPGA (Field-Programmable Gate Array)?", "id": "Gerbang Logika Yang Dapat Diprogram Pengguna." },
  { "en": "Apa Keunggulan Utama Dari FPGA?", "id": "Fleksibilitas Tinggi Untuk Membuat Desain Kustom." },
  { "en": "Apa Kepanjangan CPLD?", "id": "Complex Programmable Logic Device Adalah Kepanjangannya." },
  { "en": "Apa Perbedaan Utama FPGA Dan CPLD?", "id": "FPGA Lebih Kompleks CPLD Lebih Sederhana." },
  { "en": "Apa Itu Pengukuran Empat Titik (Four-Point Probe)?", "id": "Metode Pengukuran Resistansi Yang Sangat Akurat." },
  { "en": "Mengapa Pengukuran Empat Titik Akurat?", "id": "Menghilangkan Efek Resistansi Kabel Pengukuran." },
  { "en": "Apa Itu Tegangan Offset Input Op-Amp?", "id": "Tegangan DC Kecil Untuk Output Nol." },
  { "en": "Apa Itu Arus Bias Input Op-Amp?", "id": "Arus DC Kecil Yang Masuk Terminal Op-Amp." },
  { "en": "Apa Itu Gain-Bandwidth Product (GBP)?", "id": "Hasil Kali Penguatan Dan Lebar Pita." },
  { "en": "Apa Sifat GBP Pada Op-Amp?", "id": "Nilainya Cenderung Konstan Untuk Op-Amp." },
  { "en": "Apa Itu Ground Loop?", "id": "Kondisi Dengan Beberapa Jalur Ke Ground." },
  { "en": "Apa Masalah Yang Ditimbulkan Ground Loop?", "id": "Dapat Menyebabkan Noise Atau Dengung (Hum)." },
  { "en": "Apa Itu Isolasi Galvanik?", "id": "Memisahkan Dua Bagian Sirkuit Tanpa Koneksi." },
  { "en": "Bagaimana Cara Mencapai Isolasi Galvanik?", "id": "Menggunakan Trafo Optocoupler Atau Kapasitor." },
  { "en": "Apa Itu Corona Discharge?", "id": "Pelepasan Listrik Akibat Ionisasi Udara." },
  { "en": "Kapan Corona Discharge Sering Terjadi?", "id": "Terjadi Di Sekitar Konduktor Tegangan Tinggi." },
  { "en": "Apa Itu Bus Diferensial?", "id": "Sistem Pensinyalan Menggunakan Dua Jalur Komplementer." },
  { "en": "Apa Keuntungan Pensinyalan Diferensial?", "id": "Sangat Tahan Terhadap Gangguan Noise." },
  { "en": "Sebutkan Contoh Standar Pensinyalan Diferensial?", "id": "Contohnya Adalah RS-485 Dan Ethernet." },
  { "en": "Apa Itu Throughput?", "id": "Laju Transfer Data Efektif Dalam Komunikasi." },
  { "en": "Apa Itu Latency (Latensi)?", "id": "Waktu Tunda Pengiriman Data Dari Sumber." },
  { "en": "Apa Itu Jaringan Ad-Hoc?", "id": "Jaringan Nirkabel Terdesentralisasi Tanpa Infrastruktur." },
  { "en": "Apa Itu Spread Spectrum?", "id": "Teknik Menyebarkan Sinyal Ke Frekuensi Lebar." },
  { "en": "Apa Tujuan Teknik Spread Spectrum?", "id": "Meningkatkan Keamanan Dan Ketahanan Terhadap Interferensi." },
  { "en": "Apa Itu Kawat Litz?", "id": "Kabel Terdiri Dari Banyak Kawat Terisolasi." },
  { "en": "Apa Tujuan Penggunaan Kawat Litz?", "id": "Mengurangi Efek Kulit Pada Frekuensi Tinggi." },
  { "en": "Apa Itu Elektrolit Padat?", "id": "Bahan Padat Yang Berperilaku Seperti Elektrolit." },
  { "en": "Apa Itu Superkapasitor?", "id": "Kapasitor Dengan Kepadatan Energi Sangat Tinggi." },
  { "en": "Apa Nama Lain Dari Superkapasitor?", "id": "Nama Lainnya Adalah Ultracapacitor Atau EDLC." },
  { "en": "Apa Perbedaan Baterai Dan Superkapasitor?", "id": "Superkapasitor Mengisi Daya Lebih Cepat." },
  { "en": "Apa Itu Pirolisis?", "id": "Dekomposisi Termokimia Material Pada Suhu Tinggi." },
  { "en": "Apa Itu Efek Barkhausen?", "id": "Perubahan Bertahap Magnetisasi Bahan Feromagnetik." },
  { "en": "Apa Itu Domain Magnetik?", "id": "Wilayah Kecil Dengan Arah Magnetisasi Seragam." },
  { "en": "Apa Itu Degaussing?", "id": "Proses Menghilangkan Medan Magnet Yang Tidak Diinginkan." },
  { "en": "Apa Itu Linearitas Sistem?", "id": "Sifat Dimana Output Proporsional Dengan Input." },
  { "en": "Apa Itu Time-Invariant System?", "id": "Sistem Yang Karakternya Tidak Berubah Waktu." },
  { "en": "Apa Itu Sistem Kausal?", "id": "Sistem Yang Outputnya Bergantung Pada Input." },
  { "en": "Apa Itu Eigenvalue Dalam Sistem?", "id": "Nilai Karakteristik Yang Menentukan Perilaku Sistem." },
  { "en": "Apa Itu Ruang Keadaan (State Space)?", "id": "Representasi Matematis Sistem Dinamis." },
  { "en": "Apa Itu Keteramatan (Observability)?", "id": "Kemampuan Mengamati Keadaan Internal Dari Output." },
  { "en": "Apa Itu Ketercapaian (Reachability)?", "id": "Kemampuan Menggerakkan Sistem Ke Keadaan Apapun." },
  { "en": "Apa Itu Zero-Crossing Detector?", "id": "Sirkuit Yang Mendeteksi Saat Sinyal Melewati Nol." },
  { "en": "Apa Itu Rangkaian Clamper?", "id": "Menggeser Level DC Sinyal AC." },
  { "en": "Apa Itu Rangkaian Clipper?", "id": "Memotong Atau Membatasi Sebagian Sinyal AC." },
  { "en": "Apa Itu Dioda Tunnel?", "id": "Dioda Dengan Efek Terowongan Kuantum." },
  { "en": "Apa Ciri Khas Dioda Tunnel?", "id": "Memiliki Daerah Resistansi Diferensial Negatif." },
  { "en": "Apa Itu Dioda PIN?", "id": "Dioda Dengan Lapisan Intrinsik Diantara P-N." },
  { "en": "Apa Aplikasi Dioda PIN?", "id": "Digunakan Sebagai Saklar Frekuensi Radio." },
  { "en": "Apa Itu Efek Fotokonduktif?", "id": "Peningkatan Konduktivitas Bahan Akibat Cahaya." },
  { "en": "Apa Itu Luminesensi?", "id": "Emisi Cahaya Oleh Suatu Zat." },
  { "en": "Apa Itu Elektroluminesensi?", "id": "Emisi Cahaya Akibat Aliran Arus Listrik." },
  { "en": "Bagaimana Prinsip Kerja Lampu LED?", "id": "Prinsip Kerja Berdasarkan Elektroluminesensi." },
  { "en": "Apa Itu Fosforesensi?", "id": "Emisi Cahaya Tertunda Setelah Eksitasi." },
  { "en": "Apa Itu Elektrostatis?", "id": "Cabang Fisika Mempelajari Muatan Listrik Diam." },
  { "en": "Apa Itu Konvensi Titik (Dot Convention)?", "id": "Menentukan Polaritas Tegangan Induksi Mutual." },
  { "en": "Kapan Tegangan Induksi Dikatakan Positif?", "id": "Saat Arus Masuk Keluar Titik Bersamaan." },
  { "en": "Apa Itu Topologi Jaringan Listrik?", "id": "Struktur Hubungan Antar Elemen Dalam Jaringan." },
  { "en": "Apa Itu Graf Dalam Topologi Jaringan?", "id": "Representasi Jaringan Dengan Simpul Dan Sisi." },
  { "en": "Apa Itu Pohon (Tree) Dalam Graf?", "id": "Subgraf Terhubung Tanpa Adanya Loop Tertutup." },
  { "en": "Apa Itu Cabang (Branch) Dalam Graf?", "id": "Segmen Garis Yang Mewakili Elemen Rangkaian." },
  { "en": "Apa Itu Admitansi (Y)?", "id": "Ukuran Kemudahan Arus Mengalir Kebalikan Impedansi." },
  { "en": "Apa Satuan Dari Admitansi?", "id": "Satuan Untuk Admitansi Adalah Siemens (S)." },
  { "en": "Apa Itu Konduktansi (G)?", "id": "Bagian Riil Dari Admitansi." },
  { "en": "Apa Itu Suseptansi (B)?", "id": "Bagian Imajiner Dari Admitansi." },
  { "en": "Apa Itu Komponen Simetris?", "id": "Metode Analisis Sistem Tiga Fasa Tak Seimbang." },
  { "en": "Sebutkan Tiga Komponen Simetris?", "id": "Urutan Positif Negatif Dan Nol." },
  { "en": "Apa Itu Komponen Urutan Positif?", "id": "Sistem Seimbang Dengan Urutan Fasa Asli." },
  { "en": "Apa Itu Komponen Urutan Negatif?", "id": "Sistem Seimbang Dengan Urutan Fasa Terbalik." },
  { "en": "Apa Itu Komponen Urutan Nol?", "id": "Tiga Vektor Sefasa Dengan Magnitudo Sama." },
  { "en": "Apa Itu Kestabilan Sudut Rotor?", "id": "Kemampuan Generator Tetap Sinkron Setelah Gangguan." },
  { "en": "Apa Itu Kestabilan Tegangan?", "id": "Kemampuan Sistem Mempertahankan Tegangan Diterima." },
  { "en": "Apa Itu Zona Proteksi Relai?", "id": "Area Spesifik Yang Dilindungi Oleh Relai." },
  { "en": "Apa Itu Gaya Lorentz?", "id": "Gaya Pada Muatan Bergerak Medan Magnet." },
  { "en": "Apa Itu Sangkar Faraday (Faraday Cage)?", "id": "Selubung Konduktif Untuk Memblokir Medan Listrik." },
  { "en": "Apa Itu Rangkaian Magnetik?", "id": "Analogi Rangkaian Listrik Untuk Medan Magnet." },
  { "en": "Apa Itu Gaya Gerak Magnet (GGM)?", "id": "Analogi Tegangan Dalam Rangkaian Magnetik." },
  { "en": "Apa Rumus Gaya Gerak Magnet?", "id": "GGM Sama Dengan Jumlah Lilitan Kali Arus." },
  { "en": "Apa Itu Efek Miller (Miller Effect)?", "id": "Peningkatan Kapasitansi Input Pada Penguat Membalik." },
  { "en": "Apa Efek Negatif Dari Efek Miller?", "id": "Membatasi Respon Frekuensi Tinggi Suatu Penguat." },
  { "en": "Apa Itu Efek Early?", "id": "Variasi Lebar Basis Efektif Transistor BJT." },
  { "en": "Apa Akibat Dari Efek Early?", "id": "Meningkatkan Arus Kolektor Dengan Tegangan Kolektor." },
  { "en": "Apa Itu Latch-up Pada Rangkaian CMOS?", "id": "Kondisi Hubung Singkat Internal Akibat Thyristor." },
  { "en": "Apa Pemicu Terjadinya Latch-up?", "id": "Tegangan Berlebih Atau Arus Berlebih." },
  { "en": "Apa Itu Rangkaian Crowbar?", "id": "Rangkaian Proteksi Terhadap Tegangan Berlebih." },
  { "en": "Bagaimana Cara Kerja Rangkaian Crowbar?", "id": "Sengaja Membuat Hubung Singkat Meledakkan Sekring." },
  { "en": "Apa Itu Pengecek Paritas (Parity Checker)?", "id": "Rangkaian Logika Pemeriksa Kesalahan Data." },
  { "en": "Apa Itu Generator Paritas (Parity Generator)?", "id": "Rangkaian Logika Penghasil Bit Paritas." },
  { "en": "Apa Kepanjangan ALU (Arithmetic Logic Unit)?", "id": "Unit Aritmetika Dan Logika (Arithmetic Logic Unit)." },
  { "en": "Apa Fungsi Utama Dari ALU?", "id": "Melakukan Operasi Aritmetika Dan Logika." },
  { "en": "Apa Itu Jembatan Maxwell?", "id": "Mengukur Induktansi Tidak Dikenal Dengan Akurat." },
  { "en": "Apa Itu Jembatan Hay?", "id": "Mengukur Induktansi Dengan Faktor Q Tinggi." },
  { "en": "Apa Itu Jembatan Schering?", "id": "Mengukur Kapasitansi Dan Faktor Disipasi." },
  { "en": "Apa Itu Q Meter?", "id": "Alat Ukur Faktor Kualitas Komponen." },
  { "en": "Apa Itu Bahan Piroelektrik?", "id": "Bahan Penghasil Tegangan Saat Suhunya Berubah." },
  { "en": "Apa Perbedaan Piroelektrik Dan Termoelektrik?", "id": "Piroelektrik Respon Perubahan Suhu Bukan Level." },
  { "en": "Apa Itu Bahan Feromagnetik?", "id": "Bahan Yang Dapat Ditarik Magnet Kuat." },
  { "en": "Apa Itu Bahan Paramagnetik?", "id": "Bahan Yang Ditarik Lemah Oleh Magnet." },
  { "en": "Apa Itu Bahan Diamagnetik?", "id": "Bahan Yang Ditolak Lemah Oleh Magnet." },
  { "en": "Apa Itu Suhu Curie?", "id": "Suhu Dimana Bahan Feromagnetik Menjadi Paramagnetik." },
  { "en": "Apa Itu Teorema Shannon-Hartley?", "id": "Menentukan Kapasitas Saluran Komunikasi Maksimum." },
  { "en": "Apa Itu Kapasitas Saluran?", "id": "Laju Data Maksimum Tanpa Kesalahan." },
  { "en": "Apa Perbedaan Deteksi Dan Koreksi Kesalahan?", "id": "Deteksi Menemukan Koreksi Juga Memperbaiki Kesalahan." },
  { "en": "Apa Itu Komunikasi Half-Duplex?", "id": "Komunikasi Dua Arah Tapi Secara Bergantian." },
  { "en": "Apa Itu Komunikasi Full-Duplex?", "id": "Komunikasi Dua Arah Secara Bersamaan." },
  { "en": "Apa Itu Komunikasi Simplex?", "id": "Komunikasi Yang Hanya Berlangsung Satu Arah." },
  { "en": "Sebutkan Contoh Komunikasi Simplex?", "id": "Contohnya Adalah Siaran Radio Dan Televisi." },
  { "en": "Apa Itu Catu Daya Tak Terdengar (Phantom Power)?", "id": "Menyediakan Daya DC Melalui Kabel Sinyal." },
  { "en": "Dimana Phantom Power Umum Digunakan?", "id": "Umum Digunakan Untuk Mikrofon Kondensor Profesional." },
  { "en": "Apa Itu Penguat Kelas A?", "id": "Transistor Aktif Selama Seluruh Siklus Sinyal." },
  { "en": "Apa Keunggulan Penguat Kelas A?", "id": "Memiliki Linearitas Paling Baik Minim Distorsi." },
  { "en": "Apa Kerugian Penguat Kelas A?", "id": "Efisiensi Daya Sangat Rendah Boros Panas." },
  { "en": "Apa Itu Penguat Kelas B?", "id": "Setiap Transistor Aktif Setengah Siklus Sinyal." },
  { "en": "Apa Itu Distorsi Crossover?", "id": "Distorsi Pada Penguat Kelas B Dekat Nol." },
  { "en": "Apa Itu Penguat Kelas AB?", "id": "Kompromi Antara Kelas A Dan Kelas B." },
  { "en": "Apa Itu Penguat Kelas C?", "id": "Transistor Aktif Kurang Dari Setengah Siklus." },
  { "en": "Dimana Penguat Kelas C Digunakan?", "id": "Digunakan Dalam Pemancar Radio Frekuensi Tinggi." },
  { "en": "Apa Itu Penguat Kelas D?", "id": "Penguat Switching Yang Sangat Efisien." },
  { "en": "Apa Prinsip Kerja Penguat Kelas D?", "id": "Menggunakan Modulasi Lebar Pulsa (PWM)." },
  { "en": "Apa Itu Penguat Diferensial?", "id": "Menguatkan Selisih Antara Dua Sinyal Masukan." },
  { "en": "Apa Itu Penguat Cascode?", "id": "Kombinasi Common-Emitter Dan Common-Base." },
  { "en": "Apa Keuntungan Penguat Cascode?", "id": "Memiliki Bandwidth Dan Isolasi Balik Tinggi." },
  { "en": "Apa Itu Penguat Darlington?", "id": "Dua Transistor BJT Terhubung Bersama." },
  { "en": "Apa Ciri Khas Penguat Darlington?", "id": "Memiliki Penguatan Arus Yang Sangat Tinggi." },
  { "en": "Apa Itu Cermin Arus (Current Mirror)?", "id": "Rangkaian Menyalin Arus Melalui Satu Perangkat." },
  { "en": "Apa Itu Beban Aktif?", "id": "Menggunakan Komponen Aktif Sebagai Beban Penguat." },
  { "en": "Apa Itu Tegangan Saturasi Kolektor-Emitor?", "id": "Tegangan Rendah Saat Transistor Sepenuhnya Jenuh." },
  { "en": "Apa Itu Daerah Aktif Transistor?", "id": "Daerah Operasi Normal Untuk Penguatan Sinyal." },
  { "en": "Apa Itu Daerah Cut-off Transistor?", "id": "Daerah Dimana Transistor Sepenuhnya Mati." },
  { "en": "Apa Itu Daerah Saturasi Transistor?", "id":"Daerah Dimana Transistor Sepenuhnya Hidup." },
  { "en": "Apa Itu Garis Beban DC (DC Load Line)?", "id": "Grafik Hubungan Arus Tegangan Kolektor." },
  { "en": "Apa Itu Titik-Q (Quiescent Point)?", "id": "Titik Operasi DC Transistor Tanpa Sinyal." },
  { "en": "Mengapa Titik-Q Harus Stabil?", "id": "Agar Penguatan Sinyal Tetap Konsisten." },
  { "en": "Apa Itu Thermal Runaway?", "id": "Kondisi Ketidakstabilan Termal Pada Transistor BJT." },
  { "en": "Apa Penyebab Thermal Runaway?", "id": "Peningkatan Suhu Menyebabkan Peningkatan Arus." },
  { "en": "Bagaimana Mencegah Thermal Runaway?", "id": "Dengan Menggunakan Rangkaian Bias Yang Tepat." },
  { "en": "Apa Itu Kopling RC Antar Penguat?", "id": "Menggunakan Kapasitor Untuk Menghubungkan Tahapan Penguat." },
  { "en": "Apa Itu Kopling Trafo Antar Penguat?", "id": "Menggunakan Trafo Untuk Menghubungkan Tahapan Penguat." },
  { "en": "Apa Itu Kopling Langsung Antar Penguat?", "id": "Menghubungkan Langsung Tanpa Komponen Kopling." },
  { "en": "Apa Itu Proximity Effect?", "id": "Kecenderungan Arus Mengalir Pada Sisi Konduktor." },
  { "en": "Apa Perbedaan Efek Kulit Dan Proximity?", "id": "Efek Kulit Internal Proximity Eksternal." },
  { "en": "Apa Itu Korona Rugi (Corona Loss)?", "id": "Kerugian Daya Akibat Pelepasan Muatan Korona." },
  { "en": "Apa Itu Transposisi Saluran Transmisi?", "id": "Proses Menukar Posisi Konduktor Secara Periodik." },
  { "en": "Mengapa Transposisi Saluran Dilakukan?", "id": "Untuk Menyeimbangkan Induktansi Dan Kapasitansi Saluran." },
  { "en": "Apa Itu Saluran Transmisi Terdistribusi?", "id": "Model Saluran Yang Memperhitungkan Parameter Tersebar." },
  { "en": "Apa Itu Saluran Transmisi Tanpa Rugi?", "id": "Model Ideal Saluran Tanpa Adanya Resistansi." },
  { "en": "Apa Itu Kecepatan Propagasi?", "id": "Kecepatan Perambatan Gelombang Sepanjang Saluran." },
  { "en": "Apa Itu Zero Voltage Switching (ZVS)?", "id": "Saklar Aktif Saat Tegangan Melintas Nol." },
  { "en": "Apa Itu Zero Current Switching (ZCS)?", "id": "Saklar Aktif Saat Arus Melintas Nol." },
  { "en": "Apa Keuntungan ZVS Dan ZCS?", "id": "Mengurangi Kerugian Switching Dan Meningkatkan Efisiensi." },
  { "en": "Apa Itu Komutasi (Commutation)?", "id": "Proses Transfer Arus Antara Saklar Elektronik." },
  { "en": "Apa Itu Faktor Lilitan (Winding Factor)?", "id": "Hasil Kali Faktor Pitch Dan Distribusi." },
  { "en": "Apa Itu Faktor Pitch (Pitch Factor)?", "id": "Rasio GGL Lilitan Singkat Terhadap Penuh." },
  { "en": "Apa Itu Faktor Distribusi (Distribution Factor)?", "id": "Rasio GGL Lilitan Terdistribusi Terpusat." },
  { "en": "Apa Itu Kondensor Sinkron?", "id": "Motor Sinkron Tanpa Beban Untuk Koreksi Daya." },
  { "en": "Bagaimana Kondensor Sinkron Bekerja?", "id": "Menyerap Atau Memasok Daya Reaktif Ke Jaringan." },
  { "en": "Apa Itu Generator Induksi?", "id": "Mesin Asinkron Yang Berfungsi Sebagai Generator." },
  { "en": "Kapan Motor Induksi Bekerja Sebagai Generator?", "id": "Saat Rotor Berputar Lebih Cepat Sinkron." },
  { "en": "Apa Itu Koordinasi Isolasi?", "id": "Menyesuaikan Kekuatan Isolasi Dengan Tegangan Lebih." },
  { "en": "Apa Kepanjangan BIL (Basic Insulation Level)?", "id": "Tingkat Isolasi Dasar (Basic Insulation Level)." },
  { "en": "Apa Itu Jarak Rambat (Creepage Distance)?", "id": "Jarak Terpendek Sepanjang Permukaan Isolator." },
  { "en": "Apa Itu Jarak Bebas (Clearance Distance)?", "id": "Jarak Terpendek Melalui Udara Antara Konduktor." },
  { "en": "Apa Itu Penempatan Kutub (Pole Placement)?", "id": "Teknik Desain Pengontrol Dalam Ruang Keadaan." },
  { "en": "Apa Itu Fotolitografi?", "id": "Proses Transfer Pola Menggunakan Cahaya." },
  { "en": "Apa Itu Etsa (Etching)?", "id": "Proses Pengikisan Material Secara Selektif." },
  { "en": "Apa Itu Deposisi (Deposition)?", "id": "Proses Penambahan Lapisan Material Tipis." },
  { "en": "Apa Itu Implantasi Ion?", "id": "Teknik Memasukkan Ion Dopant Ke Semikonduktor." },
  { "en": "Apa Itu Metastabilitas Dalam Rangkaian Digital?", "id": "Keadaan Tidak Stabil Antara Logika 0 Dan 1." },
  { "en": "Kapan Metastabilitas Dapat Terjadi?", "id": "Saat Sinyal Asinkron Masuk Ke Sistem Sinkron." },
  { "en": "Apa Itu Waktu Pengaturan (Setup Time)?", "id": "Waktu Data Stabil Sebelum Clock Tiba." },
  { "en": "Apa Itu Waktu Penahanan (Hold Time)?", "id": "Waktu Data Stabil Setelah Clock Tiba." },
  { "en": "Apa Pelanggaran Waktu Pengaturan (Setup Violation)?", "id": "Data Berubah Terlalu Dekat Sebelum Clock." },
  { "en": "Apa Pelanggaran Waktu Penahanan (Hold Violation)?", "id": "Data Berubah Terlalu Cepat Setelah Clock." },
  { "en": "Apa Itu Mesin Moore (Moore Machine)?", "id": "Keluaran Mesin Keadaan Hanya Tergantung Status." },
  { "en": "Apa Itu Mesin Mealy (Mealy Machine)?", "id": "Keluaran Mesin Keadaan Tergantung Status Input." },
  { "en": "Apa Kepanjangan PLL (Phase-Locked Loop)?", "id": "Phase-Locked Loop Adalah Kepanjangannya." },
  { "en": "Apa Fungsi Utama Dari PLL?", "id": "Menghasilkan Sinyal Stabil Yang Terkunci Fasa." },
  { "en": "Apa Kepanjangan VCO (Voltage-Controlled Oscillator)?", "id": "Osilator Yang Frekuensinya Dikendalikan Tegangan." },
  { "en": "Apa Itu Mixer Dalam Penerima Radio?", "id": "Mencampur Dua Sinyal Menghasilkan Frekuensi Baru." },
  { "en": "Apa Itu Frekuensi Menengah (IF)?", "id": "Frekuensi Tetap Hasil Proses Pencampuran (Mixing)." },
  { "en": "Apa Fungsi Resistor Shunt?", "id": "Memperluas Jangkauan Ukur Arus Amperemeter." },
  { "en": "Bagaimana Resistor Shunt Dipasang?", "id": "Dipasang Paralel Dengan Alat Ukur Amperemeter." },
  { "en": "Apa Fungsi Resistor Pengali (Multiplier)?", "id": "Memperluas Jangkauan Ukur Tegangan Voltmeter." },
  { "en": "Bagaimana Resistor Pengali Dipasang?", "id": "Dipasang Seri Dengan Alat Ukur Voltmeter." },
  { "en": "Apa Itu Busur Api Listrik (Arc Flash)?", "id": "Ledakan Energi Akibat Hubung Singkat Udara." },
  { "en": "Apa Bahaya Utama Dari Arc Flash?", "id": "Panas Ekstrem Cahaya Intens Dan Gelombang Tekanan." },
  { "en": "Apa Itu Kebakaran Listrik Kelas C?", "id": "Kebakaran Yang Melibatkan Peralatan Listrik Bertegangan." },
  { "en": "Alat Pemadam Apa Untuk Kebakaran Kelas C?", "id": "Gunakan Pemadam Jenis Karbon Dioksida (CO2)." },
  { "en": "Apa Itu Efek Ferranti?", "id": "Tegangan Ujung Penerima Lebih Tinggi Pengirim." },
  { "en": "Kapan Efek Ferranti Terjadi?", "id": "Pada Saluran Transmisi Panjang Tanpa Beban." },
  { "en": "Apa Penyebab Efek Ferranti?", "id": "Kapasitansi Saluran Yang Menghasilkan Arus Pengisian." },
  { "en": "Apa Itu Kabel Koaksial?", "id": "Kabel Dengan Konduktor Dalam Dan Pelindung Luar." },
  { "en": "Apa Fungsi Pelindung Pada Kabel Koaksial?", "id": "Melindungi Sinyal Dari Interferensi Elektromagnetik." },
  { "en": "Apa Itu Twisted Pair Cable?", "id": "Kabel Dengan Pasangan Kawat Yang Dipilin." },
  { "en": "Mengapa Kawat Pada Kabel Twisted Pair Dipilin?", "id": "Untuk Mengurangi Interferensi Dan Crosstalk." },
  { "en": "Apa Itu UTP (Unshielded Twisted Pair)?", "id": "Kabel Twisted Pair Tanpa Lapisan Pelindung." },
  { "en": "Apa Itu STP (Shielded Twisted Pair)?", "id": "Kabel Twisted Pair Dengan Lapisan Pelindung." },
  { "en": "Apa Itu Serat Optik (Fiber Optic)?", "id": "Media Transmisi Data Menggunakan Pulsa Cahaya." },
  { "en": "Apa Keunggulan Utama Serat Optik?", "id": "Kapasitas Bandwidth Sangat Besar Kebal Interferensi." },
  { "en": "Apa Itu Mode Tunggal (Single-Mode) Fiber?", "id": "Serat Optik Untuk Transmisi Jarak Jauh." },
  { "en": "Apa Itu Mode Ganda (Multi-Mode) Fiber?", "id": "Serat Optik Untuk Transmisi Jarak Pendek." },
  { "en": "Apa Itu Atenuator?", "id": "Perangkat Untuk Mengurangi Kekuatan Sinyal." },
  { "en": "Apa Itu Sirkulator?", "id": "Perangkat Tiga Port Mengarahkan Sinyal Sirkular." },
  { "en": "Apa Itu Isolator RF?", "id": "Perangkat Dua Port Melewatkan Sinyal Satu Arah." },
  { "en": "Apa Itu Kopling Terarah (Directional Coupler)?", "id": "Mencuplik Sebagian Kecil Sinyal Dari Saluran." },
  { "en": "Apa Itu Parameter-S (Scattering Parameters)?", "id": "Parameter Menggambarkan Perilaku Jaringan Frekuensi Tinggi." },
  { "en": "Apa Itu Diagram Smith (Smith Chart)?", "id": "Alat Grafis Analisis Saluran Transmisi." },
  { "en": "Apa Fungsi Diagram Smith?", "id": "Menyederhanakan Perhitungan Pencocokan Impedansi." },
  { "en": "Apa Itu Resonansi Paramagnetik Elektron (EPR)?", "id": "Teknik Spektroskopi Untuk Mempelajari Radikal Bebas." },
  { "en": "Apa Itu Relaksasi Spin-Lattice?", "id": "Proses Spin Kembali Ke Keseimbangan Termal." },
  { "en": "Apa Itu Arus Termionik?", "id": "Aliran Elektron Dari Permukaan Logam Panas." },
  { "en": "Apa Itu Dioda Vakum?", "id": "Komponen Elektronik Dua Elektroda Dalam Vakum." },
  { "en": "Apa Itu Trioda Vakum?", "id": "Dioda Vakum Dengan Tambahan Kisi Kendali." },
  { "en": "Apa Itu Tabung Sinar Katoda (CRT)?", "id": "Tabung Vakum Menampilkan Gambar Dengan Berkas Elektron." },
  { "en": "Apa Itu Fosfor?", "id": "Bahan Yang Berpendar Saat Terkena Radiasi." },
  { "en": "Apa Itu Emisi Medan (Field Emission)?", "id": "Emisi Elektron Akibat Medan Listrik Kuat." },
  { "en": "Apa Itu Magnetohidrodinamika (MHD)?", "id": "Studi Dinamika Fluida Konduktif Dan Magnet." },
  { "en": "Apa Itu Generator MHD?", "id": "Menghasilkan Listrik Langsung Dari Gas Bergerak." },
  { "en": "Apa Itu Elektromagnetisme Komputasi (CEM)?", "id": "Cabang Studi Menyelesaikan Masalah Elektromagnetik Numerik." },
  { "en": "Apa Itu Metode Elemen Hingga (FEM)?", "id": "Teknik Numerik Populer Dalam Analisis CEM." },
  { "en": "Apa Itu Finite-Difference Time-Domain (FDTD)?", "id": "Metode Numerik Lainnya Dalam Analisis CEM." },
  { "en": "Apa Itu Metamaterial?", "id": "Material Buatan Dengan Sifat Elektromagnetik Unik." },
  { "en": "Apa Itu Indeks Bias Negatif?", "id": "Sifat Unik Beberapa Metamaterial." },
  { "en": "Apa Itu Efek Aharonov-Bohm?", "id": "Fenomena Kuantum Partikel Dipengaruhi Medan Elektromagnetik." },
  { "en": "Apa Itu Kuantisasi Fluks Magnetik?", "id": "Fluks Magnetik Melalui Cincin Superkonduktor Terkuantisasi." },
  { "en": "Apa Itu SQUID (Superconducting Quantum Interference Device)?", "id": "Magnetometer Paling Sensitif Yang Pernah Ada." },
  { "en": "Apa Prinsip Kerja SQUID?", "id": "Berdasarkan Efek Josephson Dan Kuantisasi Fluks." },
  { "en": "Apa Itu Efek Josephson?", "id": "Arus Mengalir Antara Dua Superkonduktor Terpisah." },
  { "en": "Apa Itu Spintronik?", "id": "Studi Peran Spin Elektron Dalam Elektronika." },
  { "en": "Apa Itu Tahanan Magnet Raksasa (GMR)?", "id": "Efek Perubahan Resistansi Drastis Medan Magnet." },
  { "en": "Dimana Efek GMR Digunakan?", "id": "Digunakan Dalam Kepala Baca Hard Disk Drive." },
  { "en": "Apa Itu Memristor?", "id": "Elemen Rangkaian Pasif Keempat Yang Hipotetis." },
  { "en": "Apa Sifat Unik Dari Memristor?", "id": "Mengingat Jumlah Arus Yang Pernah Melewatinya." },
  { "en": "Apa Itu Sel Bahan Bakar (Fuel Cell)?", "id": "Perangkat Mengubah Energi Kimia Menjadi Listrik." },
  { "en": "Apa Itu Efek Barkhausen?", "id": "Derau Magnetik Akibat Pergerakan Dinding Domain." },
  { "en": "Apa Itu Magnetostriksi?", "id": "Perubahan Bentuk Bahan Feromagnetik Medan Magnet." },
  { "en": "Apa Itu Saklar Buluh (Reed Switch)?", "id": "Saklar Yang Dioperasikan Oleh Medan Magnet." },
  { "en": "Apa Itu Demodulator Kuadratur?", "id": "Mengekstrak Sinyal In-phase (I) Dan Kuadratur (Q)." },
  { "en": "Apa Itu Sinyal I/Q?", "id": "Representasi Sinyal Pembawa Informasi Fasa Amplitudo." },
  { "en": "Apa Itu Konstanta Propagasi?", "id": "Ukuran Perubahan Amplitudo Fasa Gelombang." },
  { "en": "Apa Itu Konstanta Atenuasi?", "id": "Bagian Riil Konstanta Propagasi." },
  { "en": "Apa Itu Konstanta Fasa?", "id": "Bagian Imajiner Konstanta Propagasi." },
  { "en": "Apa Representasi Titik Pusat Diagram Smith?", "id": "Representasi Impedansi Yang Sesuai Sempurna." },
  { "en": "Apa Arti Parameter S11?", "id": "Koefisien Refleksi Pada Port Masukan (Input)." },
  { "en": "Apa Arti Parameter S21?", "id": "Penguatan Atau Kerugian Maju Dari Jaringan." },
  { "en": "Apa Arti Parameter S12?", "id": "Isolasi Atau Kerugian Balik Dari Jaringan." },
  { "en": "Apa Arti Parameter S22?", "id": "Koefisien Refleksi Pada Port Keluaran (Output)." },
  { "en": "Apa Itu Mode TE (Transverse Electric)?", "id": "Medan Listrik Tegak Lurus Arah Rambat." },
  { "en": "Apa Itu Mode TM (Transverse Magnetic)?", "id": "Medan Magnet Tegak Lurus Arah Rambat." },
  { "en": "Apa Itu Saluran Mikrostrip (Microstrip Line)?", "id": "Jenis Saluran Transmisi Planar Pada PCB." },
  { "en": "Apa Itu Proteksi Diferensial?", "id": "Membandingkan Arus Masuk Dan Keluar Peralatan." },
  { "en": "Kapan Proteksi Diferensial Bekerja?", "id": "Bekerja Jika Terdapat Selisih Arus Signifikan." },
  { "en": "Peralatan Apa Yang Dilindungi Relai Buchholz?", "id": "Melindungi Transformator Daya Berisi Minyak." },
  { "en": "Apa Dua Tingkat Deteksi Relai Buchholz?", "id": "Alarm Untuk Akumulasi Gas Trip Gangguan." },
  { "en": "Apa Itu Relai Arus Lebih Sesaat?", "id": "Bekerja Seketika Tanpa Tundaan Waktu Sengaja." },
  { "en": "Apa Itu Relai Arus Lebih Waktu Tentu?", "id": "Bekerja Dengan Tundaan Waktu Yang Tetap." },
  { "en": "Apa Itu Relai Arus Lebih Waktu Terbalik?", "id": "Waktu Tunda Berbanding Terbalik Dengan Arus." },
  { "en": "Apa Itu Minterm Dalam Aljabar Boolean?", "id": "Suku Perkalian Yang Mengandung Semua Variabel." },
  { "en": "Apa Itu Maxterm Dalam Aljabar Boolean?", "id": "Suku Penjumlahan Yang Mengandung Semua Variabel." },
  { "en": "Apa Itu Kondisi Balapan (Race Condition)?", "id": "Output Bergantung Pada Urutan Kejadian Sinyal." },
  { "en": "Bagaimana Cara Menghindari Kondisi Balapan?", "id": "Dengan Menggunakan Desain Sirkuit Yang Sinkron." },
  { "en": "Apa Itu Pipeline Dalam Prosesor?", "id": "Teknik Mengeksekusi Instruksi Secara Tumpang Tindih." },
  { "en": "Apa Tujuan Utama Dari Pipeline?", "id": "Meningkatkan Throughput Atau Kinerja Komputasi." },
  { "en": "Apa Itu Semikonduktor Celah Pita Langsung?", "id": "Elektron Dapat Rekombinasi Langsung Memancarkan Cahaya." },
  { "en": "Apa Itu Semikonduktor Celah Pita Tidak Langsung?", "id": "Rekombinasi Elektron Membutuhkan Bantuan Fonon." },
  { "en": "Sebutkan Contoh Semikonduktor Celah Pita Langsung?", "id": "Contohnya Adalah Gallium Arsenide (GaAs)." },
  { "en": "Sebutkan Contoh Semikonduktor Celah Pita Tidak Langsung?", "id": "Contohnya Adalah Silikon (Si) Dan Germanium (Ge)." },
  { "en": "Apa Itu Massa Efektif Elektron?", "id": "Massa Semu Elektron Dalam Struktur Kristal." },
  { "en": "Apa Itu Mobilitas Pembawa Muatan?", "id": "Ukuran Kecepatan Pembawa Muatan Medan Listrik." },
  { "en": "Apa Itu Metode Tuning Ziegler-Nichols?", "id": "Metode Heuristik Untuk Menyetel Parameter PID." },
  { "en": "Apa Itu Kompensator Lead-Lag?", "id": "Memperbaiki Respon Transien Dan Keadaan Tunak." },
  { "en": "Apa Itu Keterkontrolan (Controllability)?", "id": "Kemampuan Mengarahkan Sistem Ke Keadaan Tertentu." },
  { "en": "Apa Itu Keteramatan (Observability)?", "id": "Kemampuan Menentukan Keadaan Internal Dari Output." },
  { "en": "Apa Itu Jembatan Kelvin?", "id": "Modifikasi Jembatan Wheatstone Ukur Resistansi Rendah." },
  { "en": "Apa Itu Efek Pemuatan (Loading Effect)?", "id": "Kesalahan Pengukuran Akibat Alat Ukur Membebani." },
  { "en": "Bagaimana Mengurangi Efek Pemuatan Voltmeter?", "id": "Gunakan Voltmeter Dengan Impedansi Input Tinggi." },
  { "en": "Apa Satuan Tingkat Tekanan Suara?", "id": "Satuan Tingkat Tekanan Suara Adalah Decibel." },
  { "en": "Apa Itu Jaringan Crossover Audio?", "id": "Memisahkan Sinyal Audio Ke Frekuensi Berbeda." },
  { "en": "Apa Fungsi Jaringan Crossover Pada Speaker?", "id": "Mengirim Frekuensi Tepat Ke Driver Speaker." },
  { "en": "Apa Kepanjangan ECG (Electrocardiogram)?", "id": "Rekaman Aktivitas Listrik Dari Jantung." },
  { "en": "Apa Kepanjangan EEG (Electroencephalogram)?", "id": "Rekaman Aktivitas Listrik Dari Otak." },
  { "en": "Apa Prinsip Dasar Defibrilator?", "id": "Memberikan Kejutan Listrik Untuk Mereset Jantung." },
  { "en": "Apa Itu Impedansi Bioelektrik?", "id": "Hambatan Jaringan Biologis Terhadap Arus Listrik." },
  { "en": "Apa Itu Radiasi Benda Hitam?", "id": "Radiasi Elektromagnetik Dari Benda Penyerap Sempurna." },
  { "en": "Apa Itu Hukum Planck?", "id": "Mendeskripsikan Spektrum Radiasi Benda Hitam." },
  { "en": "Apa Itu Efek Fotoelektrik?", "id": "Pelepasan Elektron Dari Bahan Akibat Cahaya." },
  { "en": "Apa Itu Foton?", "id": "Kuantum Atau Partikel Diskret Dari Cahaya." },
  { "en": "Apa Itu Dualitas Gelombang-Partikel?", "id": "Cahaya Elektron Dapat Berperilaku Gelombang Partikel." },
  { "en": "Apa Itu Prinsip Ketidakpastian Heisenberg?", "id": "Tidak Bisa Mengetahui Posisi Momentum Pasti." },
  { "en": "Apa Itu Bilangan Kuantum?", "id": "Bilangan Menggambarkan Keadaan Energi Elektron Atom." },
  { "en": "Apa Itu Ikatan Kovalen?", "id": "Ikatan Kimia Akibat Pemakaian Elektron Bersama." },
  { "en": "Apa Itu Ikatan Ionik?", "id": "Ikatan Kimia Akibat Gaya Tarik Elektrostatis." },
  { "en": "Apa Itu Kisi Kristal?", "id": "Susunan Atom Ion Atau Molekul Teratur." },
  { "en": "Apa Itu Sel Satuan (Unit Cell)?", "id": "Blok Bangunan Terkecil Dari Kisi Kristal." },
  { "en": "Apa Itu Fonon?", "id": "Kuantum Getaran Dalam Kisi Kristal." },
  { "en": "Apa Itu Epitaksi?", "id": "Pertumbuhan Lapisan Kristal Di Atas Substrat." },
  { "en": "Apa Itu Proses Annealing?", "id": "Proses Pemanasan Pendinginan Untuk Mengubah Sifat." },
  { "en": "Apa Itu Hamburan (Scattering)?", "id": "Defleksi Partikel Atau Radiasi Akibat Tumbukan." },
  { "en": "Apa Itu Arus Difusi?", "id": "Aliran Pembawa Muatan Dari Konsentrasi Tinggi." },
  { "en": "Apa Itu Arus Drift?", "id": "Aliran Pembawa Muatan Akibat Medan Listrik." },
  { "en": "Apa Itu Persamaan Kontinuitas?", "id": "Menjelaskan Transportasi Kuantitas Yang Kekal." },
  { "en": "Apa Itu Permukaan Ekuipotensial?", "id": "Permukaan Dengan Nilai Potensial Listrik Sama." },
  { "en": "Bagaimana Arah Medan Listrik Terhadap Ekuipotensial?", "id": "Selalu Tegak Lurus Dengan Permukaan Ekuipotensial." },
  { "en": "Apa Itu Persamaan Poisson?", "id": "Menghubungkan Potensial Listrik Dengan Kerapatan Muatan." },
  { "en": "Apa Itu Persamaan Laplace?", "id": "Bentuk Khusus Persamaan Poisson Tanpa Muatan." },
  { "en": "Apa Itu Metode Pencerminan Muatan?", "id": "Teknik Menyelesaikan Masalah Elektrostatis." },
  { "en": "Apa Itu Momen Magnetik?", "id": "Ukuran Kecenderungan Objek Sejajar Medan Magnet." },
  { "en": "Apa Itu Girator?", "id": "Elemen Pasif Dua Port Membalik Impedansi." },
  { "en": "Apa Itu Konverter Impedansi Negatif?", "id": "Rangkaian Aktif Yang Menghasilkan Impedansi Negatif." },
  { "en": "Apa Itu Osilator Jembatan Wien?", "id": "Osilator Gelombang Sinus Menggunakan Jembatan Wien." },
  { "en": "Apa Itu Osilator Pergeseran Fasa?", "id": "Osilator Menggunakan Jaringan RC Untuk Pergeseran Fasa." },
  { "en": "Apa Itu Osilator Colpitts?", "id": "Osilator LC Menggunakan Pembagi Tegangan Kapasitif." },
  { "en": "Apa Itu Osilator Hartley?", "id": "Osilator LC Menggunakan Pembagi Tegangan Induktif." },
  { "en": "Apa Itu Osilator Clapp?", "id": "Modifikasi Osilator Colpitts Dengan Kapasitor Tambahan." },
  { "en": "Apa Kriteria Kestabilan Barkhausen?", "id": "Syarat Terjadinya Osilasi Pada Sistem." },
  { "en": "Sebutkan Dua Syarat Kriteria Barkhausen?", "id": "Penguatan Loop Satu Fasa Loop Nol." },
  { "en": "Apa Itu Derau Fasa (Phase Noise)?", "id": "Fluktuasi Acak Fasa Sinyal Osilator." },
  { "en": "Apa Itu Frekuensi Gambar (Image Frequency)?", "id": "Frekuensi Yang Tidak Diinginkan Penerima Superheterodyne." },
  { "en": "Apa Fungsi Filter Anti-Aliasing?", "id": "Membatasi Bandwidth Sinyal Sebelum Proses Sampling." },
  { "en": "Apa Itu Oversampling?", "id": "Sampling Sinyal Jauh Di Atas Laju Nyquist." },
  { "en": "Apa Keuntungan Dari Oversampling?", "id": "Meningkatkan Resolusi Dan Mengurangi Noise." },
  { "en": "Apa Itu Interpolasi Digital?", "id": "Proses Meningkatkan Laju Sampling Sinyal Digital." },
  { "en": "Apa Itu Desimasi Digital?", "id": "Proses Mengurangi Laju Sampling Sinyal Digital." },
  { "en": "Apa Itu Kuantisasi Vektor?", "id": "Teknik Kuantisasi Sekelompok Sampel Secara Bersamaan." },
  { "en": "Apa Itu Dithering?", "id": "Menambahkan Derau Acak Sebelum Kuantisasi." },
  { "en": "Mengapa Dithering Digunakan?", "id": "Mengurangi Distorsi Akibat Kesalahan Kuantisasi." },
  { "en": "Apa Itu Pengkodean Entropi?", "id": "Metode Kompresi Data Tanpa Kehilangan (Lossless)." },
  { "en": "Sebutkan Contoh Algoritma Pengkodean Entropi?", "id": "Contohnya Adalah Pengkodean Huffman Dan Aritmetika." },
  { "en": "Apa Itu Diagram Mata (Eye Diagram)?", "id": "Metode Tampilan Untuk Analisis Kualitas Sinyal." },
  { "en": "Apa Yang Dapat Dianalisis Dari Diagram Mata?", "id": "Jitter Noise Dan Distorsi Antar Simbol." },
  { "en": "Apa Itu Distorsi Antar Simbol (ISI)?", "id": "Interferensi Simbol Dengan Simbol Berikutnya." },
  { "en": "Apa Itu Filter Raised-Cosine?", "id": "Filter Untuk Mengurangi Distorsi Antar Simbol." },
  { "en": "Apa Itu Equalizer Dalam Komunikasi?", "id": "Filter Untuk Mengkompensasi Distorsi Pada Saluran." },
  { "en": "Apa Itu Waktu Mati (Dead Time)?", "id": "Tundaan Mencegah Hubung Singkat Pada Inverter." },
  { "en": "Apa Itu Shoot-Through Dalam Rangkaian Inverter?", "id": "Kondisi Hubung Singkat Antara Rel Daya." },
  { "en": "Apa Fungsi Rangkaian Gate Drive?", "id": "Mengemudikan Gerbang Transistor Daya Secara Efektif." },
  { "en": "Apa Itu Rangkaian Snubber RCD?", "id": "Snubber Menggunakan Resistor Kapasitor Dan Dioda." },
  { "en": "Apa Itu Medan Dekat (Near Field) Antena?", "id": "Daerah Reaktif Yang Dekat Dengan Antena." },
  { "en": "Apa Itu Medan Jauh (Far Field) Antena?", "id": "Daerah Radiatif Jauh Dari Antena." },
  { "en": "Apa Itu Larik Antena (Antenna Array)?", "id": "Sekumpulan Antena Bekerja Sebagai Satu Kesatuan." },
  { "en": "Apa Itu Beamforming?", "id": "Teknik Mengarahkan Sinyal Ke Arah Tertentu." },
  { "en": "Apa Itu Teorema Resiprositas Antena?", "id": "Sifat Pancar Terima Antena Adalah Sama." },
  { "en": "Apa Itu FinFET?", "id": "Jenis MOSFET Tiga Dimensi Non-Planar." },
  { "en": "Apa Keunggulan Utama Dari FinFET?", "id": "Mengurangi Arus Bocor Dan Konsumsi Daya." },
  { "en": "Apa Itu Ionisasi Tumbukan (Impact Ionization)?", "id": "Pembawa Muatan Hasilkan Pasangan Elektron-Hole." },
  { "en": "Apa Itu Efek Hot-Carrier?", "id": "Degradasi Perangkat Akibat Elektron Berenergi Tinggi." },
  { "en": "Apa Itu State Observer?", "id": "Model Estimasi Keadaan Internal Suatu Sistem." },
  { "en": "Apa Itu Filter Kalman?", "id": "Algoritma Estimasi Optimal Menggunakan Deret Pengukuran." },
  { "en": "Apa Itu Identifikasi Sistem?", "id": "Membangun Model Matematis Dari Data Pengukuran." },
  { "en": "Apa Itu Ground Bounce?", "id": "Fluktuasi Tegangan Referensi Ground Akibat Switching." },
  { "en": "Apa Itu Crosstalk Ujung Dekat (NEXT)?", "id": "Interferensi Diukur Pada Sisi Sumber Gangguan." },
  { "en": "Apa Itu Crosstalk Ujung Jauh (FEXT)?", "id": "Interferensi Diukur Pada Sisi Penerima." },
  { "en": "Apa Itu Diskontinuitas Impedansi?", "id": "Perubahan Impedansi Tiba-Tiba Sepanjang Saluran." },
  { "en": "Apa Akibat Diskontinuitas Impedansi?", "id": "Menyebabkan Refleksi Sinyal Dan Degradasi Kualitas." },
  { "en": "Apa Itu Isolasi Kelas I?", "id": "Perlindungan Dasar Dengan Koneksi Ke Ground." },
  { "en": "Apa Itu Isolasi Kelas II?", "id": "Perlindungan Dengan Isolasi Ganda Tanpa Ground." },
  { "en": "Apa Itu Isolasi Kelas III?", "id": "Perlindungan Menggunakan Tegangan Ekstra Rendah." },
  { "en": "Apa Itu Arus Sentuh (Touch Current)?", "id": "Arus Bocor Yang Mengalir Melalui Tubuh." },
  { "en": "Apa Itu Ikatan Ekuipotensial?", "id": "Menghubungkan Semua Bagian Konduktif Secara Listrik." },
  { "en": "Apa Tujuan Ikatan Ekuipotensial?", "id": "Mencegah Perbedaan Tegangan Berbahaya Antar Benda." },
  { "en": "Apa Itu Suhu Neel?", "id": "Suhu Dimana Bahan Antiferomagnetik Menjadi Paramagnetik." },
  { "en": "Apa Itu Bahan Antiferomagnetik?", "id": "Momen Magnetik Tetangga Saling Berlawanan Arah." },
  { "en": "Apa Itu Bahan Ferielektrik?", "id": "Bahan Dengan Polarisasi Listrik Spontan Terbalik." },
  { "en": "Apa Perbedaan Piezoelektrik Dan Ferielektrik?", "id": "Semua Ferielektrik Adalah Piezoelektrik." },
  { "en": "Apa Kepanjangan MEMS?", "id": "Sistem Mikro-Elektro-Mekanik (Micro-Electro-Mechanical Systems)." },
  { "en": "Sebutkan Contoh Aktuator MEMS?", "id": "Aktuator Elektrostatis Piezoelektrik Dan Termal." },
  { "en": "Apa Itu Cache Memory?", "id": "Memori Kecil Cepat Penyimpan Data Sering Diakses." },
  { "en": "Apa Kepanjangan ISA (Instruction Set Architecture)?", "id": "Arsitektur Set Instruksi (Instruction Set Architecture)." },
  { "en": "Apa Itu Arsitektur RISC?", "id": "Komputer Dengan Set Instruksi Yang Disederhanakan." },
  { "en": "Apa Itu Arsitektur CISC?", "id": "Komputer Dengan Set Instruksi Yang Kompleks." },
  { "en": "Apa Kepanjangan DMA (Direct Memory Access)?", "id": "Akses Memori Langsung (Direct Memory Access)." },
  { "en": "Apa Fungsi Kontroler DMA?", "id": "Memindahkan Data Tanpa Melibatkan Prosesor Utama." },
  { "en": "Apa Itu Bus Alamat (Address Bus)?", "id": "Jalur Untuk Mengirim Alamat Lokasi Memori." },
  { "en": "Apa Itu Bus Data (Data Bus)?", "id": "Jalur Untuk Mengirim Data Antar Komponen." },
  { "en": "Apa Itu Bus Kontrol (Control Bus)?", "id": "Jalur Untuk Mengirim Sinyal Perintah Kontrol." },
  { "en": "Apa Itu Siklus Mesin (Machine Cycle)?", "id": "Langkah Dasar Pengambilan Eksekusi Satu Instruksi." },
  { "en": "Apa Itu Interupsi (Interrupt)?", "id": "Sinyal Yang Menghentikan Prosesor Untuk Tugas Prioritas." },
  { "en": "Apa Itu Interrupt Service Routine (ISR)?", "id": "Fungsi Yang Dijalankan Saat Terjadi Interupsi." },
  { "en": "Apa Itu Watchdog Timer?", "id": "Pewaktu Untuk Mereset Sistem Jika Terjadi Kegagalan." },
  { "en": "Apa Itu Brown-Out Reset (BOR)?", "id": "Mereset Mikrokontroler Saat Tegangan Turun Drastis." },
  { "en": "Apa Itu Giroskop?", "id": "Sensor Untuk Mengukur Orientasi Atau Kecepatan Sudut." },
  { "en": "Apa Itu Akselerometer?", "id": "Sensor Untuk Mengukur Akselerasi Atau Getaran." },
  { "en": "Apa Itu Magnetometer?", "id": "Sensor Untuk Mengukur Kekuatan Arah Medan Magnet." },
  { "en": "Apa Kepanjangan IMU (Inertial Measurement Unit)?", "id": "Unit Pengukuran Inersia (Inertial Measurement Unit)." },
  { "en": "IMU Terdiri Dari Sensor Apa Saja?", "id": "Gabungan Giroskop Akselerometer Dan Magnetometer." },
  { "en": "Apa Itu Penguat Lock-in?", "id": "Mengekstrak Sinyal Dengan Frekuensi Dikenal." },
  { "en": "Apa Itu Modulasi Delta?", "id": "Teknik Konversi Analog Ke Digital Satu Bit." },
  { "en": "Apa Itu Jaringan Syaraf Tiruan (ANN)?", "id": "Model Komputasi Terinspirasi Dari Otak Biologis." },
  { "en": "Apa Itu Logika Fuzzy?", "id": "Bentuk Logika Multi-Nilai Berbasis Derajat Kebenaran." },
  { "en": "Apa Itu Algoritma Genetika?", "id": "Metode Optimisasi Terinspirasi Dari Evolusi Biologis." },
  { "en": "Apa Itu Telegrafi?", "id": "Transmisi Pesan Teks Jarak Jauh." },
  { "en": "Apa Itu Kode Morse?", "id": "Metode Pengkodean Karakter Menggunakan Sinyal Titik-Garis." },
  { "en": "Apa Itu Teleponi?", "id": "Teknologi Transmisi Suara Jarak Jauh." },
  { "en": "Apa Itu Pertukaran Telepon (Telephone Exchange)?", "id": "Menghubungkan Panggilan Antar Pelanggan Secara Otomatis." },
  { "en": "Apa Itu Modem?", "id": "Perangkat Modulasi Dan Demodulasi Sinyal Digital." },
  { "en": "Apa Itu Baud Rate?", "id": "Jumlah Perubahan Sinyal Per Detik." },
  { "en": "Apa Perbedaan Bit Rate Dan Baud Rate?", "id": "Bit Rate Bisa Lebih Tinggi Baud Rate." },
  { "en": "Apa Itu Protokol Komunikasi?", "id": "Aturan Yang Mengatur Pertukaran Data." },
  { "en": "Apa Itu Model OSI?", "id": "Model Referensi Konseptual Untuk Komunikasi Jaringan." },
  { "en": "Berapa Jumlah Lapisan Pada Model OSI?", "id": "Model OSI Terdiri Dari Tujuh Lapisan." },
  { "en": "Apa Itu Lapisan Fisik (Physical Layer)?", "id": "Lapisan Terendah Bertanggung Jawab Transmisi Bit." },
  { "en": "Apa Itu Lapisan Tautan Data (Data Link Layer)?", "id": "Mengatur Transfer Data Antara Dua Node." },
  { "en": "Apa Itu Alamat MAC?", "id": "Alamat Unik Perangkat Keras Pada Jaringan." },
  { "en": "Apa Itu Lapisan Jaringan (Network Layer)?", "id": "Mengatur Pengalamatan Dan Rute Paket Data." },
  { "en": "Apa Itu Alamat IP?", "id": "Alamat Numerik Unik Untuk Perangkat Jaringan." },
  { "en": "Apa Itu Router?", "id": "Perangkat Jaringan Yang Meneruskan Paket Data." },
  { "en": "Apa Itu Paket Data?", "id": "Unit Data Terformat Yang Dikirim Jaringan." },
  { "en": "Apa Itu Radiometer?", "id": "Alat Pengukur Fluks Radiasi Elektromagnetik." },
  { "en": "Apa Itu Bolometer?", "id": "Sensor Radiasi Termal Yang Sangat Sensitif." },
  { "en": "Apa Itu Efek Elektro-Optik?", "id": "Perubahan Sifat Optik Bahan Medan Listrik." },
  { "en": "Apa Itu Efek Pockels?", "id": "Efek Elektro-Optik Linear Terhadap Medan Listrik." },
  { "en": "Apa Itu Efek Kerr?", "id": "Efek Elektro-Optik Kuadratik Terhadap Medan Listrik." },
  { "en": "Apa Itu Modulator Elektro-Optik?", "id": "Mengontrol Intensitas Cahaya Menggunakan Medan Listrik." },
  { "en": "Apa Itu Efek Akusto-Optik?", "id": "Interaksi Antara Gelombang Suara Dan Cahaya." },
  { "en": "Apa Itu Pemindaian Raster (Raster Scan)?", "id": "Pola Pemindaian Berkas Elektron Baris Demi Baris." },
  { "en": "Apa Itu Interlacing?", "id": "Teknik Menampilkan Gambar Dengan Memindai Garis Ganjil-Genap." },
  { "en": "Apa Itu Pixel (Picture Element)?", "id": "Titik Terkecil Dalam Gambar Digital." },
  { "en": "Apa Itu Resolusi Spasial?", "id": "Ukuran Detail Terkecil Yang Dapat Dibedakan." },
  { "en": "Apa Itu Kedalaman Warna (Color Depth)?", "id": "Jumlah Bit Untuk Mewakili Warna Pixel." },
  { "en": "Apa Itu Model Warna RGB?", "id": "Model Warna Aditif Menggunakan Merah Hijau Biru." },
  { "en": "Apa Itu Model Warna CMYK?", "id": "Model Warna Subtraktif Untuk Percetakan." },
  { "en": "Apa Itu Gamma Correction?", "id": "Mengoreksi Kecerahan Gambar Untuk Persepsi Manusia." },
  { "en": "Apa Itu Plasma?", "id": "Keadaan Materi Keempat Berupa Gas Terionisasi." },
  { "en": "Apa Itu Tampilan Plasma?", "id": "Tampilan Menggunakan Sel Gas Plasma Kecil." },
  { "en": "Apa Itu Dioda Organik Pemancar Cahaya (OLED)?", "id": "LED Menggunakan Senyawa Organik." },
  { "en": "Apa Itu Tampilan Kristal Cair (LCD)?", "id": "Tampilan Menggunakan Sifat Modulasi Cahaya Kristal." },
  { "en": "Apa Itu Efek Terowongan Kuantum?", "id": "Partikel Menembus Penghalang Energi Potensial." },
  { "en": "Apa Itu Sumur Kuantum (Quantum Well)?", "id": "Struktur Potensial Menjebak Partikel Satu Dimensi." },
  { "en": "Apa Itu Titik Kuantum (Quantum Dot)?", "id": "Partikel Semikonduktor Berukuran Sangat Kecil." },
  { "en": "Apa Itu Spin Valve?", "id": "Perangkat Spintronik Berbasis Efek GMR." },
  { "en": "Apa Sifat Listrik Utama Graphene?", "id": "Konduktivitas Sangat Tinggi Mobilitas Elektron Cepat." },
  { "en": "Apa Itu Derajat Kebebasan (DOF) Robot?", "id": "Jumlah Arah Gerakan Independen Suatu Robot." },
  { "en": "Apa Itu Kinematika Maju (Forward Kinematics)?", "id": "Menghitung Posisi End-Effector Dari Sudut Sendi." },
  { "en": "Apa Itu Kinematika Mundur (Inverse Kinematics)?", "id": "Menghitung Sudut Sendi Dari Posisi End-Effector." },
  { "en": "Apa Itu End-Effector?", "id": "Alat Di Ujung Lengan Robot." },
  { "en": "Apa Itu Sensor Proprioseptif?", "id": "Sensor Yang Mengukur Keadaan Internal Robot." },
  { "en": "Apa Itu Sensor Eksteroseptif?", "id": "Sensor Yang Mengukur Lingkungan Sekitar Robot." },
  { "en": "Apa Itu Emisi Terstimulasi (Stimulated Emission)?", "id": "Prinsip Dasar Penguatan Cahaya Dalam Laser." },
  { "en": "Apa Syarat Terjadinya Emisi Terstimulasi?", "id": "Harus Ada Kondisi Inversi Populasi." },
  { "en": "Apa Itu Inversi Populasi?", "id": "Kondisi Lebih Banyak Elektron Tingkat Energi Tinggi." },
  { "en": "Apa Itu Detektor Foto Konduktif?", "id": "Resistansi Berubah Sesuai Intensitas Cahaya." },
  { "en": "Apa Itu Detektor Foto Voltaik?", "id": "Menghasilkan Tegangan Saat Terkena Cahaya." },
  { "en": "Apa Itu Responsivitas Detektor Foto?", "id": "Rasio Arus Foto Dihasilkan Terhadap Daya Optik." },
  { "en": "Apa Itu Rasio Redaman (Damping Ratio)?", "id": "Ukuran Redaman Osilasi Dalam Sistem." },
  { "en": "Apa Itu Frekuensi Osilasi Alami?", "id": "Frekuensi Osilasi Sistem Tanpa Adanya Redaman." },
  { "en": "Apa Itu Penstabil Sistem Tenaga (PSS)?", "id": "Meredam Osilasi Daya Frekuensi Rendah." },
  { "en": "Apa Kepanjangan HSM (Hardware Security Module)?", "id": "Modul Perangkat Keras Keamanan (Hardware Security Module)." },
  { "en": "Apa Fungsi Utama HSM?", "id": "Melindungi Dan Mengelola Kunci Digital Kriptografi." },
  { "en": "Apa Itu Generator Angka Acak Sejati (TRNG)?", "id": "Menghasilkan Angka Acak Dari Fenomena Fisik." },
  { "en": "Apa Itu Generator Angka Pseudo-Acak (PRNG)?", "id": "Menghasilkan Angka Acak Menggunakan Algoritma Deterministik." },
  { "en": "Apa Kepanjangan ATE (Automatic Test Equipment)?", "id": "Peralatan Uji Otomatis (Automatic Test Equipment)." },
  { "en": "Apa Kepanjangan DFT (Design for Testability)?", "id": "Desain Untuk Kemudahan Pengujian (Design for Testability)." },
  { "en": "Apa Tujuan Utama Dari DFT?", "id": "Memudahkan Dan Mempercepat Proses Pengujian Chip." },
  { "en": "Apa Kepanjangan JTAG (Joint Test Action Group)?", "id": "Standar Industri Untuk Verifikasi Dan Pengujian PCB." },
  { "en": "Apa Itu Sel Surya Perovskite?", "id": "Jenis Sel Surya Menggunakan Struktur Perovskite." },
  { "en": "Apa Itu Bahan Termoelektrik?", "id": "Bahan Pengonversi Panas Langsung Menjadi Listrik." },
  { "en": "Apa Kepanjangan EMC (Electromagnetic Compatibility)?", "id": "Kompatibilitas Elektromagnetik (Electromagnetic Compatibility)." },
  { "en": "Apa Itu Emisi Terkonduksi (Conducted Emission)?", "id": "Gangguan Elektromagnetik Merambat Melalui Kabel." },
  { "en": "Apa Itu Emisi Teradiasi (Radiated Emission)?", "id": "Gangguan Elektromagnetik Merambat Melalui Udara." },
  { "en": "Apa Itu Kerentanan (Susceptibility) EMC?", "id": "Kecenderungan Perangkat Terganggu Oleh EMI." },
  { "en": "Apa Itu Jalur Gandengan (Coupling Path)?", "id": "Mekanisme Transfer Energi EMI Ke Korban." },
  { "en": "Apa Itu Mode Diferensial (Differential Mode)?", "id": "Arus Mengalir Berlawanan Arah Pada Dua Konduktor." },
  { "en": "Apa Itu Mode Bersama (Common Mode)?", "id": "Arus Mengalir Searah Pada Beberapa Konduktor." },
  { "en": "Apa Fungsi Ferit Common Mode Choke?", "id": "Meredam Derau Arus Mode Bersama." },
  { "en": "Apa Itu Ruang Anechoic?", "id": "Ruangan Dirancang Menyerap Pantulan Gelombang Elektromagnetik." },
  { "en": "Apa Itu Spektrum Elektromagnetik?", "id": "Rentang Semua Jenis Radiasi Elektromagnetik." },
  { "en": "Apa Itu Alokasi Frekuensi?", "id": "Pembagian Spektrum Frekuensi Untuk Penggunaan Tertentu." },
  { "en": "Apa Itu Interferensi Elektromagnetik (EMI)?", "id": "Gangguan Yang Mempengaruhi Sirkuit Listrik." },
  { "en": "Apa Perbedaan EMI Dan EMC?", "id": "EMI Adalah Gangguan EMC Adalah Kemampuan Bertahan." },
  { "en": "Apa Itu Elektronika Cetak (Printed Electronics)?", "id": "Metode Pencetakan Sirkuit Pada Berbagai Substrat." },
  { "en": "Apa Itu Tinta Konduktif?", "id": "Tinta Mengandung Partikel Konduktif Seperti Perak." },
  { "en": "Apa Itu Elektronika Organik?", "id": "Bidang Elektronika Menggunakan Bahan Berbasis Karbon." },
  { "en": "Apa Itu Polimer Konduktif?", "id": "Polimer Organik Yang Dapat Menghantarkan Listrik." },
  { "en": "Apa Itu Elektronika Fleksibel?", "id": "Perangkat Elektronik Yang Dibangun Di Substrat Fleksibel." },
  { "en": "Apa Itu Wearable Electronics?", "id": "Perangkat Elektronik Yang Dikenakan Di Tubuh." },
  { "en": "Apa Itu Epitaxy Berkas Molekul (MBE)?", "id": "Teknik Deposisi Untuk Menumbuhkan Lapisan Tipis." },
  { "en": "Apa Itu Deposisi Uap Kimia (CVD)?", "id": "Teknik Deposisi Menggunakan Reaksi Kimia Gas." },
  { "en": "Apa Itu Sputtering?", "id": "Teknik Deposisi Fisik Menggunakan Bombardir Ion." },
  { "en": "Apa Itu Wafer Semikonduktor?", "id": "Irisan Tipis Material Semikonduktor Murni." },
  { "en": "Apa Itu Ruang Bersih (Cleanroom)?", "id": "Lingkungan Terkontrol Dengan Kontaminasi Sangat Rendah." },
  { "en": "Mengapa Fabrikasi Chip Memerlukan Ruang Bersih?", "id": "Partikel Debu Kecil Dapat Merusak Sirkuit." },
  { "en": "Apa Itu Yield Dalam Fabrikasi?", "id": "Persentase Chip Fungsional Dari Sebuah Wafer." },
  { "en": "Apa Itu Hukum Moore?", "id": "Pengamatan Jumlah Transistor Berlipat Ganda." },
  { "en": "Apa Itu Skala Denard?", "id": "Aturan Penskalaan Untuk Transistor MOSFET." },
  { "en": "Apa Itu Efek Saluran Pendek?", "id": "Efek Degradasi Kinerja MOSFET Ukuran Kecil." },
  { "en": "Apa Itu DIBL (Drain-Induced Barrier Lowering)?", "id": "Salah Satu Contoh Efek Saluran Pendek." },
  { "en": "Apa Itu Gerbang Logika Reversibel?", "id": "Gerbang Logika Dimana Input Dapat Dipulihkan." },
  { "en": "Apa Itu Komputasi Kuantum?", "id": "Komputasi Menggunakan Fenomena Mekanika Kuantum." },
  { "en": "Apa Itu Qubit?", "id": "Unit Dasar Informasi Dalam Komputasi Kuantum." },
  { "en": "Apa Itu Superposisi Kuantum?", "id": "Kemampuan Qubit Berada Dalam Beberapa Keadaan." },
  { "en": "Apa Itu Keterkaitan Kuantum (Entanglement)?", "id": "Koneksi Kuat Antara Dua Atau Lebih Qubit." },
  { "en": "Apa Itu Dekohorensi Kuantum?", "id": "Hilangnya Sifat Kuantum Akibat Interaksi Lingkungan." },
  { "en": "Apa Itu Komputasi Neuromorfik?", "id": "Perangkat Keras Komputer Terinspirasi Otak Manusia." },
  { "en": "Apa Itu Jaringan Listrik Mikro (Microgrid)?", "id": "Jaringan Listrik Lokal Terkendali." },
  { "en": "Apa Kemampuan Utama Jaringan Listrik Mikro?", "id": "Dapat Beroperasi Terhubung Atau Terpisah Jaringan." },
  { "en": "Apa Itu Vehicle-to-Grid (V2G)?", "id": "Sistem Dimana Mobil Listrik Memasok Listrik." },
  { "en": "Apa Itu Energy Harvesting?", "id": "Mengumpulkan Energi Dari Sumber Sekitar." },
  { "en": "Sebutkan Contoh Sumber Energy Harvesting?", "id": "Getaran Cahaya Panas Dan Gelombang Radio." },
  { "en": "Apa Itu Arus Bolak-balik Frekuensi Tinggi (HFFAC)?", "id": "Sistem Distribusi AC Menggunakan Frekuensi Tinggi." },
  { "en": "Apa Itu Resonansi Stokastik?", "id": "Fenomena Dimana Noise Dapat Meningkatkan Sinyal." },
  { "en": "Apa Itu Kekacauan (Chaos) Dalam Sistem Dinamis?", "id": "Perilaku Kompleks Tak Terduga Sangat Sensitif." },
  { "en": "Apa Itu Osilator Chaotic?", "id": "Sirkuit Elektronik Yang Menunjukkan Perilaku Kacau." },
  { "en": "Apa Itu Fraktal?", "id": "Pola Geometris Kompleks Berulang Setiap Skala." },
  { "en": "Apa Itu Jaringan Sensor Nirkabel (WSN)?", "id": "Jaringan Spasial Perangkat Sensor Otonom." },
  { "en": "Apa Itu Komunikasi Cahaya Tampak (VLC)?", "id": "Komunikasi Nirkabel Menggunakan Spektrum Cahaya Tampak." },
  { "en": "Apa Nama Populer Untuk Teknologi VLC?", "id": "Nama Populernya Adalah Li-Fi." },
  { "en": "Apa Itu Sistem Tenaga Hibrida?", "id": "Menggabungkan Dua Atau Lebih Sumber Energi." },
  { "en": "Apa Itu Penyimpanan Energi Udara Terkompresi (CAES)?", "id": "Menyimpan Energi Dengan Mengkompresi Udara Bawah Tanah." },
  { "en": "Apa Itu Penyimpanan Energi Roda Gila (Flywheel)?", "id": "Menyimpan Energi Dalam Bentuk Energi Rotasi." },
  { "en": "Apa Itu Magnet Superkonduktor Penyimpan Energi (SMES)?", "id": "Menyimpan Energi Dalam Medan Magnet Superkonduktor." },
  { "en": "Apa Itu Grid Inertia?", "id": "Energi Kinetik Tersimpan Dalam Generator Berputar." },
  { "en": "Mengapa Grid Inertia Penting?", "id": "Membantu Menjaga Kestabilan Frekuensi Jaringan Listrik." },
  { "en": "Apa Itu Respon Frekuensi Cepat (FFR)?", "id": "Injeksi Daya Cepat Untuk Menstabilkan Frekuensi." },
  { "en": "Apa Itu Pembangkit Listrik Virtual (VPP)?", "id": "Agregasi Sumber Energi Terdistribusi (DER)." },
  { "en": "Apa Itu Manajemen Sisi Permintaan (DSM)?", "id": "Mempengaruhi Pola Konsumsi Listrik Pengguna." },
  { "en": "Apa Itu Respon Permintaan (Demand Response)?", "id": "Pengguna Mengurangi Konsumsi Saat Sinyal Diterima." },
  { "en": "Apa Itu Permitivitas Ruang Hampa (ε₀)?", "id": "Konstanta Fisik Kemampuan Vakum Melewatkan Medan." },
  { "en": "Apa Itu Permeabilitas Ruang Hampa (μ₀)?", "id": "Konstanta Fisik Kemampuan Vakum Membentuk Medan." },
  { "en": "Apa Definisi Vektor Poynting?", "id": "Kerapatan Daya Dan Arah Aliran Energi." },
  { "en": "Apa Itu Polarisasi Gelombang Linier?", "id": "Getaran Medan Listrik Terbatas Satu Bidang." },
  { "en": "Apa Itu Polarisasi Gelombang Sirkular?", "id": "Ujung Vektor Medan Listrik Membentuk Lingkaran." },
  { "en": "Apa Itu Polarisasi Gelombang Eliptis?", "id": "Ujung Vektor Medan Listrik Membentuk Elips." },
  { "en": "Apa Itu Sudut Brewster?", "id": "Sudut Datang Dengan Pantulan Terpolarisasi Sempurna." },
  { "en": "Apa Itu Trafo Pengubah Tap (Tap Changer)?", "id": "Trafo Dengan Rasio Lilitan Yang Dapat Diubah." },
  { "en": "Apa Itu On-Load Tap Changer (OLTC)?", "id": "Pengubah Tap Yang Bekerja Saat Trafo Berbeban." },
  { "en": "Apa Itu Off-Load Tap Changer?", "id": "Pengubah Tap Saat Trafo Tidak Bertegangan." },
  { "en": "Apa Itu Skema Bus Tunggal?", "id": "Semua Sirkuit Terhubung Ke Satu Busbar Utama." },
  { "en": "Apa Itu Skema Bus Ganda?", "id": "Memiliki Dua Busbar Untuk Fleksibilitas Operasi." },
  { "en": "Apa Itu Kegagalan Berantai (Cascading Failure)?", "id": "Gangguan Awal Memicu Gangguan Lainnya Berurutan." },
  { "en": "Apa Itu Kemampuan Black Start?", "id": "Menghidupkan Pembangkit Tanpa Bantuan Jaringan Eksternal." },
  { "en": "Apa Kepanjangan OFDM (Orthogonal Frequency-Division Multiplexing)?", "id": "Teknik Modulasi Digital Multi-Carrier Ortogonal." },
  { "en": "Apa Keunggulan Utama OFDM?", "id": "Tahan Terhadap Fading Multi-Jalur (Multipath Fading)." },
  { "en": "Apa Kepanjangan CDMA (Code-Division Multiple Access)?", "id": "Teknik Akses Ganda Menggunakan Kode Unik." },
  { "en": "Apa Itu Diagram Konstelasi?", "id": "Representasi Sinyal Modulasi Digital Pada Bidang." },
  { "en": "Apa Batas Shannon (Shannon Limit)?", "id": "Batas Atas Teoritis Laju Data Saluran." },
  { "en": "Apa Itu Asimtot Plot Bode?", "id": "Garis Lurus Perkiraan Respon Frekuensi." },
  { "en": "Apa Itu Frekuensi Crossover Fasa?", "id": "Frekuensi Saat Fasa Loop Terbuka -180 Derajat." },
  { "en": "Apa Itu Frekuensi Crossover Penguatan?", "id": "Frekuensi Saat Penguatan Loop Terbuka 0 dB." },
  { "en": "Apa Itu Gramian Keterkontrolan?", "id": "Matriks Untuk Menentukan Keterkontrolan Suatu Sistem." },
  { "en": "Apa Perbedaan Glitch Dan Hazard?", "id": "Hazard Adalah Potensi Glitch Adalah Kejadiannya." },
  { "en": "Apa Itu Analisis Waktu Statis (STA)?", "id": "Menganalisis Waktu Sirkuit Tanpa Simulasi Input." },
  { "en": "Apa Itu Analisis Waktu Dinamis (DTA)?", "id": "Menganalisis Waktu Sirkuit Dengan Vektor Input." },
  { "en": "Apa Itu Clock Skew Dalam Sirkuit Digital?", "id": "Perbedaan Waktu Tiba Sinyal Clock." },
  { "en": "Apa Itu Clock Jitter Dalam Sirkuit Digital?", "id": "Variasi Periodisitas Sinyal Clock Dari Ideal." },
  { "en": "Sebutkan Contoh Tipe Termokopel?", "id": "Tipe K Tipe J Dan Tipe T." },
  { "en": "Apa Itu Kompensasi Sambungan Dingin?", "id": "Mengoreksi Tegangan Akibat Suhu Sambungan Referensi." },
  { "en": "Apa Itu Bit Paling Signifikan Terendah (LSB)?", "id": "Resolusi Atau Langkah Terkecil Dari ADC." },
  { "en": "Apa Itu Matriks Jacobian?", "id": "Matriks Turunan Parsial Untuk Analisis Robot." },
  { "en": "Apa Itu Ruang Konfigurasi Robot?", "id": "Ruang Semua Pose Yang Mungkin Dari Robot." },
  { "en": "Apa Itu Singularitas Robot?", "id": "Konfigurasi Robot Kehilangan Derajat Kebebasan." },
  { "en": "Apa Kepanjangan EMG (Electromyography)?", "id": "Teknik Perekaman Sinyal Listrik Dari Otot." },
  { "en": "Apa Kepanjangan EOG (Electrooculography)?", "id": "Teknik Perekaman Potensial Kornea-Retina Mata." },
  { "en": "Apa Itu Respon Galvanik Kulit (GSR)?", "id": "Perubahan Konduktivitas Listrik Kulit." },
  { "en": "Apa Kepanjangan MQTT (Message Queuing Telemetry Transport)?", "id": "Protokol Pesan Ringan Untuk Perangkat IoT." },
  { "en": "Apa Itu CoAP (Constrained Application Protocol)?", "id": "Protokol Web Untuk Perangkat Dengan Keterbatasan." },
  { "en": "Apa Itu Transfer Daya Nirkabel?", "id": "Transmisi Energi Listrik Tanpa Menggunakan Kabel." },
  { "en": "Apa Itu Gandengan Induktif (Inductive Coupling)?", "id": "Metode Transfer Daya Nirkabel Jarak Dekat." },
  { "en": "Apa Itu Pemrosesan Sinyal Analog (ASP)?", "id": "Pemrosesan Sinyal Dalam Bentuk Analognya." },
  { "en": "Apa Itu Filter Chebyshev?", "id": "Filter Dengan Ripple Di Passband Atau Stopband." },
  { "en": "Apa Itu Filter Butterworth?", "id": "Filter Dengan Respon Frekuensi Maksimal Datar." },
  { "en": "Apa Itu Filter Bessel?", "id": "Filter Dengan Tundaan Grup Maksimal Datar." },
  { "en": "Apa Itu Filter Elliptic (Cauer)?", "id": "Filter Dengan Ripple Di Passband Stopband." },
  { "en": "Apa Ciri Filter Elliptic?", "id": "Memiliki Transisi Paling Tajam Antara Passband." },
  { "en": "Apa Itu Tundaan Grup (Group Delay)?", "id": "Ukuran Distorsi Fasa Sinyal Pada Filter." },
  { "en": "Apa Itu Topologi Sallen-Key?", "id": "Topologi Populer Untuk Filter Aktif Orde Dua." },
  { "en": "Apa Itu Girator Tersimulasi?", "id": "Rangkaian Op-Amp Yang Meniru Perilaku Induktor." },
  { "en": "Apa Itu Konverter Frekuensi-ke-Tegangan (F/V)?", "id": "Sirkuit Menghasilkan Tegangan Proporsional Frekuensi Input." },
  { "en": "Apa Itu Konverter Tegangan-ke-Frekuensi (V/F)?", "id": "Osilator Dengan Frekuensi Proporsional Tegangan Input." },
  { "en": "Apa Itu Detektor Selubung (Envelope Detector)?", "id": "Sirkuit Elektronik Untuk Demodulasi Sinyal AM." },
  { "en": "Apa Itu Batas Stabilitas (Stability Margin)?", "id": "Ukuran Seberapa Jauh Sistem Dari Ketidakstabilan." },
  { "en": "Apa Itu Sistem Waktu Diskrit?", "id": "Sistem Yang Bekerja Pada Sampel Diskrit." },
  { "en": "Apa Itu Transformasi-Z?", "id": "Alat Matematis Untuk Analisis Sistem Waktu Diskrit." },
  { "en": "Apa Peran Transformasi-Z?", "id": "Serupa Dengan Peran Transformasi Laplace Analog." },
  { "en": "Apa Itu Kutub Dan Nol Sistem Diskrit?", "id": "Menentukan Karakteristik Sistem Dalam Bidang-Z." },
  { "en": "Apa Itu Lingkaran Satuan (Unit Circle)?", "id": "Batas Kestabilan Untuk Sistem Waktu Diskrit." },
  { "en": "Apa Syarat Kestabilan Sistem Diskrit?", "id": "Semua Kutub Harus Berada Di Dalam Lingkaran Satuan." },
  { "en": "Apa Itu Aliasing Domain Frekuensi?", "id": "Tumpang Tindih Spektrum Akibat Sampling." },
  { "en": "Apa Itu Zero-Order Hold?", "id": "Metode Rekonstruksi Sinyal Diskrit Menjadi Tangga." },
  { "en": "Apa Itu Jitter Apertur?", "id": "Variasi Waktu Dalam Proses Sampling ADC." },
  { "en": "Apa Itu Bilangan Titik-Mengambang (Floating-Point)?", "id": "Representasi Angka Dengan Bagian Pecahan." },
  { "en": "Apa Itu Bilangan Titik-Tetap (Fixed-Point)?", "id": "Representasi Angka Dengan Jumlah Digit Tetap." },
  { "en": "Apa Itu Underflow Aritmetika?", "id": "Hasil Komputasi Terlalu Kecil Untuk Direpresentasikan." },
  { "en": "Apa Itu Overflow Aritmetika?", "id": "Hasil Komputasi Terlalu Besar Untuk Direpresentasikan." },
  { "en": "Apa Itu Arsitektur Harvard?", "id": "Arsitektur Komputer Dengan Memori Data Terpisah." },
  { "en": "Apa Itu Arsitektur Von Neumann?", "id": "Arsitektur Komputer Dengan Memori Data Bersama." },
  { "en": "Apa Itu Pipelining Instruksi?", "id": "Teknik Tumpang Tindih Eksekusi Beberapa Instruksi." },
  { "en": "Apa Itu Hazard Pipeline?", "id": "Masalah Yang Mencegah Instruksi Berikutnya Dieksekusi." },
  { "en": "Sebutkan Jenis Hazard Pipeline?", "id": "Hazard Struktural Data Dan Kontrol." },
  { "en": "Apa Itu Prediksi Cabang (Branch Prediction)?", "id": "Teknik Mengurangi Penalti Akibat Percabangan." },
  { "en": "Apa Itu Eksekusi Spekulatif?", "id": "Mengeksekusi Instruksi Sebelum Semua Kondisi Diketahui." },
  { "en": "Apa Itu Komputasi Paralel?", "id": "Menjalankan Banyak Perhitungan Atau Proses Bersamaan." },
  { "en": "Apa Itu Hukum Amdahl?", "id": "Formula Batas Peningkatan Kinerja Sistem Paralel." },
  { "en": "Apa Itu SIMD (Single Instruction, Multiple Data)?", "id": "Satu Instruksi Diterapkan Ke Banyak Data." },
  { "en": "Apa Itu MIMD (Multiple Instruction, Multiple Data)?", "id": "Setiap Prosesor Mengeksekusi Instruksi Dan Data Berbeda." },
  { "en": "Apa Itu Thread Dalam Komputasi?", "id": "Unit Eksekusi Terkecil Yang Dijadwalkan Sistem." },
  { "en": "Apa Itu Multithreading?", "id": "Kemampuan Prosesor Mengeksekusi Beberapa Thread." },
  { "en": "Apa Itu Sel Baterai?", "id": "Unit Elektrokimia Dasar Dalam Sebuah Baterai." },
  { "en": "Apa Itu Keadaan Pengisian (State of Charge)?", "id": "Tingkat Pengisian Baterai Relatif Terhadap Kapasitas." },
  { "en": "Apa Itu Kedalaman Pelepasan (Depth of Discharge)?", "id": "Persentase Kapasitas Baterai Yang Telah Dikosongkan." },
  { "en": "Apa Itu Self-Discharge Baterai?", "id": "Kehilangan Muatan Internal Baterai Tanpa Beban." },
  { "en": "Apa Itu Sistem Manajemen Baterai (BMS)?", "id": "Sirkuit Elektronik Yang Mengelola Baterai Isi Ulang." },
  { "en": "Apa Fungsi Utama Dari BMS?", "id": "Melindungi Baterai Dari Operasi Di Luar Batas." },
  { "en": "Apa Itu Penyeimbangan Sel (Cell Balancing)?", "id": "Menyamakan Keadaan Pengisian Antar Sel Baterai." },
  { "en": "Mengapa Penyeimbangan Sel Penting?", "id": "Memaksimalkan Kapasitas Dan Umur Pak Baterai." },
  { "en": "Apa Itu Efek Memori Baterai?", "id": "Efek Pada Baterai NiCd Mengurangi Kapasitas." },
  { "en": "Apa Itu Siklus Hidup Baterai?", "id": "Jumlah Siklus Pengisian-Pengosongan Sebelum Degradasi." },
  { "en": "Apa Itu Tingkat-C (C-Rate)?", "id": "Ukuran Laju Pengisian Pengosongan Baterai." },
  { "en": "Apa Arti Tingkat 1C?", "id": "Mengisi Penuh Baterai Dalam Waktu Satu Jam." },
  { "en": "Apa Itu Impedansi Internal Baterai?", "id": "Hambatan Aliran Arus Di Dalam Baterai." },
  { "en": "Apa Itu Efek Thomson?", "id": "Pemanasan Atau Pendinginan Konduktor Akibat Arus." },
  { "en": "Bagaimana Rumus Dasar Skin Depth?", "id": "Berbanding Terbalik Dengan Akar Kuadrat Frekuensi." },
  { "en": "Apa Kondisi Batas Medan Listrik Tangensial?", "id": "Komponen Tangensial Medan Listrik Adalah Kontinu." },
  { "en": "Apa Kondisi Batas Medan Magnet Normal?", "id": "Komponen Normal Kerapatan Fluks Magnet Kontinu." },
  { "en": "Apa Fungsi Bus Coupler Di Gardu Induk?", "id": "Menghubungkan Dua Atau Lebih Busbar Terpisah." },
  { "en": "Apa Itu Line Trap Atau Wave Trap?", "id": "Menghalangi Sinyal Pembawa Frekuensi Tinggi." },
  { "en": "Dimana Line Trap Biasanya Dipasang?", "id": "Dipasang Seri Dengan Saluran Transmisi." },
  { "en": "Apa Itu Koordinasi Relai Proteksi?", "id": "Mengatur Waktu Kerja Relai Secara Selektif." },
  { "en": "Apa Fungsi Relai Tegangan Lebih?", "id": "Bekerja Ketika Tegangan Melebihi Batas Atas." },
  { "en": "Apa Fungsi Relai Tegangan Kurang?", "id": "Bekerja Ketika Tegangan Jatuh Dibawah Batas." },
  { "en": "Apa Fungsi Relai Frekuensi Lebih?", "id": "Bekerja Saat Frekuensi Sistem Melebihi Batas." },
  { "en": "Apa Fungsi Relai Frekuensi Kurang?", "id": "Bekerja Saat Frekuensi Sistem Turun Drastis." },
  { "en": "Apa Kepanjangan BIST (Built-in Self-Test)?", "id": "Uji Diri Bawaan (Built-in Self-Test)." },
  { "en": "Apa Tujuan Utama Dari BIST?", "id": "Memungkinkan Sirkuit Menguji Dirinya Sendiri." },
  { "en": "Apa Itu Boundary Scan?", "id": "Metode Pengujian Interkoneksi Antar Chip." },
  { "en": "Apa Sinyal JTAG TDI (Test Data In)?", "id": "Jalur Masukan Untuk Data Uji Serial." },
  { "en": "Apa Sinyal JTAG TDO (Test Data Out)?", "id": "Jalur Keluaran Untuk Data Uji Serial." },
  { "en": "Apa Sinyal JTAG TCK (Test Clock)?", "id": "Sinyal Clock Untuk Operasi Pengujian JTAG." },
  { "en": "Apa Sinyal JTAG TMS (Test Mode Select)?", "id": "Mengontrol Mesin Keadaan Pengontrol JTAG." },
  { "en": "Apa Itu Derau Kuantisasi (Quantization Noise)?", "id": "Galat Akibat Pembulatan Dalam Proses Kuantisasi." },
  { "en": "Bagaimana Mengurangi Derau Kuantisasi?", "id": "Dengan Menambah Jumlah Bit Kuantisasi." },
  { "en": "Apa Itu Pembentukan Derau (Noise Shaping)?", "id": "Memindahkan Energi Derau Kuantisasi Ke Frekuensi Lain." },
  { "en": "Apa Itu Jendela Hamming (Hamming Window)?", "id": "Fungsi Jendela Untuk Mengurangi Kebocoran Spektral." },
  { "en": "Apa Itu Jendela Hanning (Hanning Window)?", "id": "Fungsi Jendela Lainnya Untuk Analisis Spektral." },
  { "en": "Apa Itu Kriteria Kestabilan Jury?", "id": "Metode Analisis Kestabilan Sistem Waktu Diskrit." },
  { "en": "Apa Itu Pembatalan Kutub-Nol (Pole-Zero Cancellation)?", "id": "Kondisi Dimana Kutub Dan Nol Berimpit." },
  { "en": "Apa Akibat Pembatalan Kutub-Nol?", "id": "Dapat Menyebabkan Kehilangan Keteramatan Atau Keterkontrolan." },
  { "en": "Apa Itu Pencocokan Stub (Stub Matching)?", "id": "Teknik Pencocokan Impedansi Menggunakan Saluran Stub." },
  { "en": "Apa Itu Transformator Seperempat Gelombang?", "id": "Saluran Transmisi Untuk Mencocokkan Impedansi Riil." },
  { "en": "Apa Itu Balun?", "id": "Komponen Penghubung Saluran Seimbang Dan Tidak Seimbang." },
  { "en": "Apa Kepanjangan Balun?", "id": "Balanced to Unbalanced Adalah Kepanjangannya." },
  { "en": "Apa Itu Dioda Foto Avalanche (APD)?", "id": "Detektor Foto Dengan Penguatan Internal." },
  { "en": "Apa Keunggulan APD Dibanding Dioda PIN?", "id": "Memiliki Sensitivitas Yang Jauh Lebih Tinggi." },
  { "en": "Apa Itu Arus Ambang (Threshold Current) Laser?", "id": "Arus Minimal Agar Laser Mulai Berpendar." },
  { "en": "Apa Itu Pengkodean One-Hot?", "id": "Representasi Dimana Hanya Satu Bit Aktif." },
  { "en": "Apa Itu Kode Gray?", "id": "Pengkodean Dimana Dua Nilai Berurutan Berbeda Satu Bit." },
  { "en": "Apa Keuntungan Kode Gray?", "id": "Mengurangi Kesalahan Pada Sistem Elektromekanis." },
  { "en": "Apa Itu Sinkroniser (Synchronizer)?", "id": "Rangkaian Untuk Menangani Sinyal Masukan Asinkron." },
  { "en": "Berapa Lapis Register Untuk Sinkroniser?", "id": "Biasanya Menggunakan Dua Atau Tiga Register." },
  { "en": "Apa Itu Saturable Core Reactor?", "id": "Induktor Inti Besi Yang Dapat Dijenuhkan." },
  { "en": "Apa Itu Penguat Magnetik?", "id": "Perangkat Mirip Trafo Untuk Menguatkan Sinyal." },
  { "en": "Apa Itu Efek Proksimitas (Proximity Effect)?", "id": "Distribusi Ulang Arus Akibat Konduktor Berdekatan." },
  { "en": "Apa Itu Elektret?", "id": "Bahan Dielektrik Dengan Muatan Listrik Permanen." },
  { "en": "Bagaimana Prinsip Kerja Mikrofon Elektret?", "id": "Menggunakan Bahan Elektret Sebagai Diafragma Kapasitor." },
  { "en": "Apa Itu Efek Girator-Kapasitor?", "id": "Mensimulasikan Induktor Dengan Girator Dan Kapasitor." },
  { "en": "Apa Itu Konverter Impedansi Tergeneralisasi (GIC)?", "id": "Rangkaian Op-Amp Untuk Mensimulasikan Elemen." },
  { "en": "Apa Itu Topologi Cauer?", "id": "Sintesis Filter Pasif Berdasarkan Fraksi Berlanjut." },
  { "en": "Apa Itu Pemrosesan Sinyal Multi-laju?", "id": "Sistem Yang Menggunakan Lebih Dari Satu Laju Sampling." },
  { "en": "Apa Itu Bank Filter?", "id": "Kumpulan Filter Lolos Pita Untuk Memisahkan Sinyal." },
  { "en": "Apa Itu Transformasi Wavelet?", "id": "Representasi Sinyal Dalam Skala Dan Waktu." },
  { "en": "Apa Itu Mother Wavelet?", "id": "Bentuk Gelombang Prototipe Dalam Transformasi Wavelet." },
  { "en": "Apa Itu Sistem Linear Time-Varying (LTV)?", "id": "Sistem Linear Yang Parameternya Berubah Waktu." },
  { "en": "Apa Itu Kontrol Adaptif?", "id": "Pengontrol Yang Menyesuaikan Parameternya Secara Otomatis." },
  { "en": "Apa Itu Kontrol Prediktif Model (MPC)?", "id": "Strategi Kontrol Menggunakan Model Proses Eksplisit." },
  { "en": "Apa Itu Kontrol Kokoh (Robust Control)?", "id": "Desain Kontroler Yang Tahan Ketidakpastian Model." },
  { "en": "Apa Itu Fungsi Lyapunov?", "id": "Fungsi Skalar Untuk Menganalisis Kestabilan Sistem." },
  { "en": "Apa Itu Teori Kestabilan Lyapunov?", "id": "Metode Menganalisis Kestabilan Tanpa Menyelesaikan Persamaan." },
  { "en": "Apa Itu Diagram Blok?", "id": "Representasi Grafis Sistem Menggunakan Blok Fungsional." },
  { "en": "Apa Itu Grafik Aliran Sinyal?", "id": "Representasi Grafis Sistem Persamaan Linear." },
  { "en": "Apa Itu Rumus Penguatan Mason?", "id": "Menghitung Fungsi Transfer Dari Grafik Aliran Sinyal." },
  { "en": "Apa Itu Sistem MIMO (Multiple-Input, Multiple-Output)?", "id": "Sistem Dengan Beberapa Masukan Dan Beberapa Keluaran." },
  { "en": "Apa Keuntungan Sistem MIMO?", "id": "Meningkatkan Kapasitas Dan Keandalan Komunikasi." },
  { "en": "Apa Itu Diversity Dalam Komunikasi?", "id": "Mengirim Sinyal Melalui Beberapa Jalur Independen." },
  { "en": "Apa Itu Spatial Multiplexing?", "id": "Mengirim Aliran Data Berbeda Secara Simultan." },
  { "en": "Apa Itu Kode Blok Ruang-Waktu (STBC)?", "id": "Teknik Pengkodean Untuk Sistem MIMO." },
  { "en": "Apa Itu Fading Rayleigh?", "id": "Model Statistik Fading Tanpa Komponen Dominan." },
  { "en": "Apa Itu Fading Rician?", "id": "Model Statistik Fading Dengan Komponen Dominan." },
  { "en": "Apa Itu Efek Doppler?", "id": "Perubahan Frekuensi Akibat Gerakan Relatif." },
  { "en": "Apa Itu Pergeseran Doppler (Doppler Shift)?", "id": "Besarnya Perubahan Frekuensi Akibat Efek Doppler." },
  { "en": "Apa Itu Waktu Koherensi Saluran?", "id": "Durasi Waktu Dimana Respon Saluran Konstan." },
  { "en": "Apa Itu Bandwidth Koherensi?", "id": "Rentang Frekuensi Dimana Saluran Dianggap Datar." },
  { "en": "Apa Itu Fading Datar (Flat Fading)?", "id": "Fading Yang Mempengaruhi Semua Frekuensi Secara Seragam." },
  { "en": "Apa Itu Fading Selektif Frekuensi?", "id": "Fading Yang Mempengaruhi Frekuensi Berbeda Secara Berbeda." },
  { "en": "Apa Itu Handover Atau Handoff?", "id": "Proses Mentransfer Panggilan Antar Sel Nirkabel." },
  { "en": "Apa Itu Selular?", "id": "Sistem Komunikasi Nirkabel Berbasis Area Geografis." },
  { "en": "Apa Itu Penggunaan Kembali Frekuensi (Frequency Reuse)?", "id": "Menggunakan Frekuensi Sama Di Sel Tidak Berdekatan." },
  { "en": "Apa Itu Interferensi Antar Sel (Inter-Cell Interference)?", "id": "Interferensi Dari Sel Tetangga." },
  { "en": "Apa Itu Sektorisasi Sel?", "id": "Membagi Sel Menjadi Beberapa Sektor." },
  { "en": "Apa Tujuan Sektorisasi Sel?", "id": "Mengurangi Interferensi Dan Meningkatkan Kapasitas." },
  { "en": "Apa Itu Femtocell?", "id": "Stasiun Pangkalan Nirkabel Berdaya Rendah." },
  { "en": "Apa Itu Jaringan Kognitif?", "id": "Jaringan Yang Cerdas Mengkonfigurasi Dirinya Sendiri." },
  { "en": "Apa Itu Radio Kognitif?", "id": "Radio Yang Dapat Mengubah Parameter Transmisinya." },
  { "en": "Apa Itu Deteksi Spektrum (Spectrum Sensing)?", "id": "Mendeteksi Pengguna Berlisensi Dalam Pita Frekuensi." },
  { "en": "Apa Itu Decoupling Kapasitor?", "id": "Menekan Noise Dan Menstabilkan Tegangan Catu Daya." },
  { "en": "Dimana Kapasitor Decoupling Ditempatkan?", "id": "Ditempatkan Sedekat Mungkin Dengan Pin Daya IC." },
  { "en": "Apa Itu Via Pada PCB?", "id": "Lubang Konduktif Penghubung Antar Lapisan PCB." },
  { "en": "Apa Itu Blind Via?", "id": "Via Menghubungkan Lapisan Luar Ke Lapisan Dalam." },
  { "en": "Apa Itu Buried Via?", "id": "Via Yang Hanya Menghubungkan Antar Lapisan Dalam." },
  { "en": "Apa Itu Solder Mask?", "id": "Lapisan Pelindung Pada PCB Mencegah Hubung Singkat." },
  { "en": "Apa Itu Silkscreen?", "id": "Lapisan Tinta Pada PCB Untuk Label Komponen." },
  { "en": "Apa Itu Annular Ring?", "id": "Area Tembaga Sekitar Lubang Bor PCB." },
  { "en": "Apa Itu Footprint Komponen?", "id": "Pola Pad Pada PCB Untuk Pemasangan Komponen." },
  { "en": "Apa Itu Reflow Soldering?", "id": "Proses Pemanasan Melelehkan Pasta Solder." },
  { "en": "Apa Itu Wave Soldering?", "id": "Proses Penyolderan Melewatkan PCB Gelombang Solder." },
  { "en": "Apa Itu Waktu Rata-Rata Antar Kegagalan (MTBF)?", "id": "Waktu Rata-Rata Operasi Sebelum Terjadi Kegagalan." },
  { "en": "Apa Itu Waktu Rata-Rata Untuk Perbaikan (MTTR)?", "id": "Waktu Rata-Rata Yang Diperlukan Untuk Perbaikan." },
  { "en": "Apa Itu Ketersediaan (Availability)?", "id": "Rasio MTBF Terhadap Jumlah MTBF MTTR." },
  { "en": "Apa Itu Kurva Bak Mandi (Bathtub Curve)?", "id": "Grafik Tingkat Kegagalan Produk Seiring Waktu." },
  { "en": "Apa Fase Pertama Kurva Bak Mandi?", "id": "Fase Kegagalan Dini Atau Infant Mortality." },
  { "en": "Apa Fase Kedua Kurva Bak Mandi?", "id": "Fase Umur Berguna Dengan Tingkat Kegagalan Konstan." },
  { "en": "Apa Fase Ketiga Kurva Bak Mandi?", "id": "Fase Aus (Wear-Out) Tingkat Kegagalan Meningkat." },
  { "en": "Apa Itu Elektromigrasi?", "id": "Transportasi Material Akibat Perpindahan Momentum Elektron." },
  { "en": "Apa Akibat Buruk Dari Elektromigrasi?", "id": "Dapat Menyebabkan Kegagalan Pada Sirkuit Terpadu." },
  { "en": "Apa Itu Guci Leyden (Leyden Jar)?", "id": "Bentuk Awal Kapasitor Penyimpan Muatan Listrik." },
  { "en": "Apa Itu Pemancar Celah Api (Spark-Gap)?", "id": "Bentuk Awal Pemancar Radio Menghasilkan Derau." },
  { "en": "Apa Itu Coherer?", "id": "Bentuk Awal Detektor Gelombang Radio." },
  { "en": "Apa Itu Tabung Audion?", "id": "Tabung Vakum Trioda Pertama Untuk Penguatan." },
  { "en": "Siapa Penemu Tabung Audion?", "id": "Lee De Forest Menemukan Tabung Audion." },
  { "en": "Apa Itu Radiasi Siklotron?", "id": "Radiasi Elektromagnetik Dari Muatan Medan Magnet." },
  { "en": "Apa Itu Radiasi Sinkrotron?", "id": "Radiasi Dari Muatan Berkecepatan Sangat Tinggi." },
  { "en": "Apa Itu Radiasi Cherenkov?", "id": "Radiasi Saat Partikel Lewati Medium Cepat Cahaya." },
  { "en": "Apa Kepanjangan THD (Total Harmonic Distortion)?", "id": "Distorsi Harmonik Total (Total Harmonic Distortion)." },
  { "en": "Apa Itu Distorsi Intermodulasi (IMD)?", "id": "Terbentuknya Sinyal Tambahan Akibat Non-Linearitas." },
  { "en": "Apa Itu Derau Putih (White Noise)?", "id": "Sinyal Derau Dengan Kerapatan Spektral Datar." },
  { "en": "Apa Itu Derau Merah Jambu (Pink Noise)?", "id": "Kerapatan Spektral Berkurang Seiring Kenaikan Frekuensi." },
  { "en": "Apa Itu Kurva Fletcher-Munson?", "id": "Grafik Kontur Kenyaringan Sama Untuk Telinga Manusia." },
  { "en": "Apa Itu Fungsi Kerja (Work Function)?", "id": "Energi Minimum Melepaskan Elektron Dari Permukaan." },
  { "en": "Apa Itu Afinitas Elektron?", "id": "Energi Dilepaskan Saat Elektron Ditambahkan Atom Netral." },
  { "en": "Apa Itu Semikonduktor Degenerate?", "id": "Semikonduktor Doping Berat Berperilaku Seperti Logam." },
  { "en": "Apa Itu Keadaan Permukaan (Surface States)?", "id": "Keadaan Elektronik Yang Ditemukan Di Permukaan Material." },
  { "en": "Apa Itu Sintesis Logika?", "id": "Proses Mengubah Deskripsi RTL Menjadi Gerbang Logika." },
  { "en": "Apa Itu Place and Route?", "id": "Proses Menempatkan Dan Menghubungkan Gerbang Logika." },
  { "en": "Apa Itu Clock Gating?", "id": "Teknik Mematikan Clock Untuk Menghemat Daya." },
  { "en": "Apa Itu Power Gating?", "id": "Teknik Mematikan Catu Daya Blok Sirkuit." },
  { "en": "Apa Itu Antena Yagi-Uda?", "id": "Antena Direktif Menggunakan Elemen Reflektor Dan Director." },
  { "en": "Apa Fungsi Elemen Reflektor Antena Yagi?", "id": "Memantulkan Gelombang Ke Arah Elemen Aktif." },
  { "en": "Apa Fungsi Elemen Director Antena Yagi?", "id": "Mengarahkan Gelombang Ke Arah Pancaran Utama." },
  { "en": "Apa Itu Antena Log-Periodik?", "id": "Antena Multi-Elemen Dengan Karakteristik Frekuensi Lebar." },
  { "en": "Apa Itu Antena Patch (Mikrostrip)?", "id": "Antena Dibuat Dengan Mengetsa Logam Pada PCB." },
  { "en": "Apa Itu Jaringan Urutan-Nol?", "id": "Impedansi Rangkaian Terhadap Arus Urutan Nol." },
  { "en": "Apa Itu Jaringan Urutan-Positif?", "id": "Impedansi Rangkaian Terhadap Arus Urutan Positif." },
  { "en": "Apa Itu Jaringan Urutan-Negatif?", "id": "Impedansi Rangkaian Terhadap Arus Urutan Negatif." },
  { "en": "Apa Rating MVA Pemutus Sirkuit?", "id": "Kapasitas Pemutusan Arus Gangguan Maksimum." },
  { "en": "Apa Itu Kelistrikan Atmosfer?", "id": "Studi Tentang Fenomena Listrik Di Atmosfer." },
  { "en": "Apa Itu Medan Listrik Cuaca Cerah?", "id": "Medan Listrik Vertikal Yang Ada Di Atmosfer." },
  { "en": "Apa Itu Petir?", "id": "Pelepasan Muatan Listrik Elektrostatis Skala Besar." },
  { "en": "Apa Itu Guntur?", "id": "Gelombang Kejut Akustik Akibat Ekspansi Udara Petir." },
  { "en": "Apa Itu Pemimpin Bertangga (Stepped Leader)?", "id": "Saluran Terionisasi Awal Yang Turun Dari Awan." },
  { "en": "Apa Itu Return Stroke?", "id": "Lucutan Arus Besar Dari Tanah Ke Awan." },
  { "en": "Apa Itu Penangkal Petir?", "id": "Batang Logam Untuk Melindungi Struktur Dari Petir." },
  { "en": "Apa Itu Muatan Triboelektrik?", "id": "Muatan Listrik Timbul Akibat Kontak Gesekan." },
  { "en": "Apa Itu Deret Triboelektrik?", "id": "Daftar Material Diurutkan Berdasarkan Polaritas Muatan." },
  { "en": "Apa Kepanjangan ESD (Electrostatic Discharge)?", "id": "Pelepasan Muatan Listrik Statis (Electrostatic Discharge)." },
  { "en": "Mengapa ESD Berbahaya Bagi Komponen Elektronik?", "id": "Dapat Merusak Sirkuit Internal Yang Sensitif." },
  { "en": "Apa Itu Gelang Anti-Statis?", "id": "Alat Keselamatan Mencegah Penumpukan Listrik Statis." },
  { "en": "Apa Itu Karpet Anti-Statis?", "id": "Karpet Disipatif Untuk Mencegah Kerusakan ESD." },
  { "en": "Apa Itu Dielektroforesis?", "id": "Gerakan Partikel Dielektrik Dalam Medan Non-Seragam." },
  { "en": "Apa Itu Ferrofluida?", "id": "Cairan Yang Menjadi Sangat Termagnetisasi." },
  { "en": "Apa Itu Elektrowetting?", "id": "Modifikasi Sifat Pembasahan Permukaan Medan Listrik." },
  { "en": "Apa Itu Angin Ionik?", "id": "Aliran Udara Dihasilkan Oleh Pelepasan Korona." },
  { "en": "Apa Itu Generator Van de Graaff?", "id": "Generator Elektrostatis Penghasil Tegangan Sangat Tinggi." },
  { "en": "Apa Itu Kolom Tesla (Tesla Coil)?", "id": "Sirkuit Trafo Resonansi Pencipta Tegangan Tinggi." },
  { "en": "Apa Itu Osilasi Plasma?", "id": "Osilasi Cepat Kepadatan Elektron Dalam Plasma." },
  { "en": "Apa Itu Frekuensi Plasma?", "id": "Frekuensi Alami Osilasi Elektron Dalam Plasma." },
  { "en": "Apa Itu Selubung Debye (Debye Sheath)?", "id": "Lapisan Plasma Dekat Permukaan Benda." },
  { "en": "Apa Itu Fusi Nuklir?", "id": "Reaksi Penggabungan Inti Atom Hasilkan Energi." },
  { "en": "Apa Itu Tokamak?", "id": "Perangkat Berbentuk Torus Untuk Fusi Magnetik." },
  { "en": "Apa Itu Pemanasan Ohm (Ohmic Heating)?", "id": "Pemanasan Plasma Menggunakan Arus Listrik." },
  { "en": "Apa Itu Belitan Poloidal?", "id": "Menghasilkan Medan Magnet Untuk Kestabilan Plasma." },
  { "en": "Apa Itu Belitan Toroidal?", "id": "Menghasilkan Medan Magnet Utama Untuk Penahanan Plasma." },
  { "en": "Apa Itu Kriogenik?", "id": "Studi Produksi Perilaku Material Suhu Rendah." },
  { "en": "Apa Itu Helium Superfluida?", "id": "Fase Helium Dengan Viskositas Nol." },
  { "en": "Apa Itu Efek Meissner?", "id": "Pengusiran Medan Magnet Dari Superkonduktor." },
  { "en": "Apa Itu Superkonduktor Tipe I?", "id": "Memiliki Satu Medan Kritis Dan Efek Meissner." },
  { "en": "Apa Itu Superkonduktor Tipe II?", "id": "Memiliki Dua Medan Kritis Dan Keadaan Campuran." },
  { "en": "Apa Itu Vorteks Abrikosov?", "id": "Kuantisasi Fluks Magnetik Dalam Superkonduktor Tipe II." },
  { "en": "Apa Itu Efek Kulit Anomali?", "id": "Efek Kulit Pada Logam Normal Suhu Rendah." },
  { "en": "Apa Itu Osilasi de Haas-van Alphen?", "id": "Osilasi Suseptibilitas Magnetik Logam." },
  { "en": "Apa Itu Efek Kuantum Hall?", "id": "Versi Mekanika Kuantum Dari Efek Hall." },
  { "en": "Apa Itu Tahanan Kuantum Hall?", "id": "Konduktansi Hall Terkuantisasi Dalam Kelipatan." },
  { "en": "Apa Itu Elektron Balistik?", "id": "Elektron Bergerak Tanpa Mengalami Hamburan." },
  { "en": "Apa Itu Konduktansi Kuantum?", "id": "Konduktansi Terkuantisasi Pada Konduktor Satu Dimensi." },
  { "en": "Apa Itu Kebisingan 1/f (Flicker Noise)?", "id": "Derau Dengan Spektrum Daya Berbanding Terbalik Frekuensi." },
  { "en": "Apa Itu Arus Persisten?", "id": "Arus Listrik Mengalir Tanpa Batas Superkonduktor." },
  { "en": "Apa Itu Proksimitas Superkonduktor?", "id": "Efek Terinduksinya Sifat Superkonduktor." },
  { "en": "Apa Itu Terowongan Josephson?", "id": "Terowongan Pasangan Cooper Antara Dua Superkonduktor." },
  { "en": "Apa Itu Persamaan London?", "id": "Persamaan Konstitutif Untuk Superkonduktor." },
  { "en": "Apa Itu Panjang Koherensi Superkonduktor?", "id": "Jarak Interaksi Antara Elektron Pasangan Cooper." },
  { "en": "Apa Itu Teori BCS?", "id": "Teori Mikroskopis Pertama Tentang Superkonduktivitas." },
  { "en": "Siapa Pengembang Teori BCS?", "id": "Bardeen Cooper Dan Schrieffer Mengembangkannya." },
  { "en": "Apa Itu Pasangan Cooper?", "id": "Pasangan Elektron Terikat Bersama Melalui Interaksi." },
  { "en": "Apa Itu Celah Energi Superkonduktor?", "id": "Energi Yang Diperlukan Memutuskan Pasangan Cooper." },
  { "en": "Apa Itu Superkonduktor Suhu Tinggi?", "id": "Superkonduktor Dengan Suhu Kritis Di Atas 30K." },
  { "en": "Apa Itu Efek Termoionik?", "id": "Emisi Elektron Dari Bahan Panas." },
  { "en": "Apa Itu Dioda Terbalik (Backward Diode)?", "id": "Jenis Dioda Tunnel Dengan Karakteristik Khusus." },
  { "en": "Apa Itu Detektor Homodyne?", "id": "Penerima Sinkron Menggunakan Osilator Lokal Sefasa." },
  { "en": "Apa Itu Detektor Heterodyne?", "id": "Penerima Mencampur Sinyal Dengan Frekuensi Lokal." },
  { "en": "Apa Prinsip Kerja Mikrofon Dinamis?", "id": "Induksi Elektromagnetik Menggunakan Kumparan Bergerak." },
  { "en": "Apa Prinsip Kerja Mikrofon Kondensor?", "id": "Perubahan Kapasitansi Akibat Getaran Diafragma." },
  { "en": "Apa Itu Mikrofon Pita (Ribbon Microphone)?", "id": "Menggunakan Pita Logam Tipis Medan Magnet." },
  { "en": "Apa Fungsi Voice Coil Pada Speaker?", "id": "Kumparan Yang Bergerak Dalam Medan Magnet." },
  { "en": "Apa Fungsi Spider Pada Speaker?", "id": "Menjaga Voice Coil Tetap Di Tengah." },
  { "en": "Apa Fungsi Cone Pada Speaker?", "id": "Menggerakkan Udara Untuk Menghasilkan Gelombang Suara." },
  { "en": "Apa Ciri Gelombang Alfa EEG?", "id": "Terjadi Saat Rileks Dengan Mata Tertutup." },
  { "en": "Apa Ciri Gelombang Beta EEG?", "id": "Terjadi Saat Kondisi Waspada Atau Aktif." },
  { "en": "Apa Ciri Gelombang Delta EEG?", "id": "Terjadi Selama Tidur Lelap Tanpa Mimpi." },
  { "en": "Apa Fungsi Utama Alat Pacu Jantung?", "id": "Mengirim Impuls Listrik Untuk Mengatur Detak." },
  { "en": "Apa Prinsip Bedah Listrik (Electrosurgery)?", "id": "Menggunakan Arus Frekuensi Tinggi Memotong Membakar." },
  { "en": "Apa Kepanjangan AGC (Automatic Generation Control)?", "id": "Kontrol Pembangkitan Otomatis (Automatic Generation Control)." },
  { "en": "Apa Tujuan Utama Dari AGC?", "id": "Menjaga Frekuensi Sistem Dan Pertukaran Daya." },
  { "en": "Apa Itu Economic Dispatch?", "id": "Alokasi Beban Ke Pembangkit Paling Ekonomis." },
  { "en": "Apa Itu STATCOM (Static Synchronous Compensator)?", "id": "Perangkat FACTS Berbasis Inverter Sumber Tegangan." },
  { "en": "Apa Fungsi Utama STATCOM?", "id": "Mengatur Tegangan Dan Menyerap Daya Reaktif." },
  { "en": "Apa Itu SSSC (Static Synchronous Series Compensator)?", "id": "Perangkat FACTS Injeksi Tegangan Seri." },
  { "en": "Apa Itu Laser Helium-Neon (He-Ne)?", "id": "Jenis Laser Gas Populer Hasilkan Cahaya Merah." },
  { "en": "Apa Itu Laser Nd:YAG?", "id": "Laser Solid-State Menggunakan Kristal YAG." },
  { "en": "Apa Itu Divergensi Berkas (Beam Divergence)?", "id": "Ukuran Pelebaran Berkas Laser Seiring Jarak." },
  { "en": "Apa Itu Panjang Koherensi?", "id": "Jarak Perambatan Dimana Gelombang Tetap Koheren." },
  { "en": "Apa Itu Kriteria Lawson?", "id": "Syarat Kepadatan Waktu Energi Untuk Fusi." },
  { "en": "Apa Itu Penahanan Magnetik (Magnetic Confinement)?", "id": "Menggunakan Medan Magnet Untuk Menahan Plasma." },
  { "en": "Apa Itu Penahanan Inersia (Inertial Confinement)?", "id": "Menggunakan Laser Untuk Memampatkan Bahan Bakar Fusi." },
  { "en": "Apa Itu Big-Endian?", "id": "Byte Paling Signifikan Disimpan Di Alamat Terendah." },
  { "en": "Apa Itu Little-Endian?", "id": "Byte Paling Tidak Signifikan Di Alamat Terendah." },
  { "en": "Apa Itu Firmware?", "id": "Perangkat Lunak Permanen Tertanam Dalam Perangkat Keras." },
  { "en": "Apa Itu Bootloader?", "id": "Program Kecil Yang Memuat Sistem Operasi." },
  { "en": "Apa Kepanjangan MMU (Memory Management Unit)?", "id": "Unit Manajemen Memori (Memory Management Unit)." },
  { "en": "Apa Fungsi Utama MMU?", "id": "Menerjemahkan Alamat Virtual Ke Alamat Fisik." },
  { "en": "Standar Apa Yang Didefinisikan IEEE 802.3?", "id": "Standar Untuk Jaringan Area Lokal Ethernet." },
  { "en": "Standar Apa Yang Didefinisikan IEEE 802.11?", "id": "Standar Untuk Jaringan Area Lokal Nirkabel (Wi-Fi)." },
  { "en": "Apa Arti Tanda CE (CE Marking)?", "id": "Produk Memenuhi Standar Keselamatan Uni Eropa." },
  { "en": "Apa Itu Multivibrator Astabil?", "id": "Sirkuit Tanpa Keadaan Stabil Hasilkan Gelombang Kotak." },
  { "en": "Apa Itu Multivibrator Monostabil?", "id": "Memiliki Satu Keadaan Stabil Hasilkan Pulsa Tunggal." },
  { "en": "Apa Nama Lain Multivibrator Monostabil?", "id": "Nama Lainnya Adalah One-Shot." },
  { "en": "Apa Itu Multivibrator Bistabil?", "id": "Memiliki Dua Keadaan Stabil Berfungsi Flip-Flop." },
  { "en": "Apa Itu Dioda Varicap?", "id": "Dioda Yang Berfungsi Sebagai Kapasitor Terkendali Tegangan." },
  { "en": "Apa Itu Efek Fotomagnetik?", "id": "Perubahan Sifat Magnetik Bahan Akibat Cahaya." },
  { "en": "Apa Itu Termistor?", "id": "Resistor Yang Nilainya Sensitif Terhadap Suhu." },
  { "en": "Apa Itu Koefisien Suhu?", "id": "Ukuran Perubahan Karakteristik Perangkat Suhu." },
  { "en": "Apa Itu Koefisien Suhu Positif (PTC)?", "id": "Resistansi Meningkat Seiring Kenaikan Suhu." },
  { "en": "Apa Itu Koefisien Suhu Negatif (NTC)?", "id": "Resistansi Menurun Seiring Kenaikan Suhu." },
  { "en": "Apa Itu Efek Optogalvanik?", "id": "Perubahan Impedansi Listrik Gas Akibat Cahaya." },
  { "en": "Apa Itu Termofon?", "id": "Transduser Akustik Berbasis Efek Termal." },
  { "en": "Apa Itu Aktuator Elektrostatik?", "id": "Aktuator Yang Digerakkan Oleh Gaya Elektrostatis." },
  { "en": "Apa Itu Motor Reluktansi?", "id": "Motor Sinkron Yang Bekerja Berdasarkan Torsi Reluktansi." },
  { "en": "Apa Itu Motor Histeresis?", "id": "Motor Sinkron Menggunakan Kerugian Histeresis Rotor." },
  { "en": "Apa Itu Motor Universal?", "id": "Motor Seri Yang Dapat Beroperasi AC DC." },
  { "en": "Apa Itu Pengaturan Kecepatan Motor DC?", "id": "Dapat Diatur Dengan Mengubah Tegangan Jangkar." },
  { "en": "Apa Itu Pengereman Plugging Motor?", "id": "Membalik Polaritas Tegangan Untuk Pengereman Cepat." },
  { "en": "Apa Itu Kelas Tugas (Duty Class) Motor?", "id": "Spesifikasi Pola Beban Operasi Motor." },
  { "en": "Apa Itu Faktor Servis Motor?", "id": "Ukuran Kemampuan Motor Bekerja Diatas Rating." },
  { "en": "Apa Itu Pengujian Tanpa Beban Motor?", "id": "Mengukur Rugi Inti Dan Rugi Gesekan." },
  { "en": "Apa Itu Pengujian Rotor Terkunci?", "id": "Mengukur Impedansi Dan Rugi Tembaga Lilitan." },
  { "en": "Apa Itu Diagram Lingkaran Motor Induksi?", "id": "Representasi Grafis Kinerja Motor Induksi." },
  { "en": "Apa Itu Belitan Amortisseur?", "id": "Belitan Tambahan Meredam Osilasi Mesin Sinkron." },
  { "en": "Apa Itu Reaksi Jangkar?", "id": "Efek Medan Magnet Jangkar Terhadap Medan Utama." },
  { "en": "Apa Itu Interpole Atau Kutub Bantu?", "id": "Kutub Tambahan Mengurangi Percikan Api Komutator." },
  { "en": "Apa Itu Lilitan Kompensasi?", "id": "Belitan Mengatasi Efek Distorsi Reaksi Jangkar." },
  { "en": "Apa Itu Metode Ward Leonard?", "id": "Sistem Kontrol Kecepatan Motor DC Presisi." },
  { "en": "Apa Itu Efek Crookes?", "id": "Area Gelap Dekat Katoda Tabung Vakum." },
  { "en": "Apa Itu Paschen's Law?", "id": "Hukum Menjelaskan Tegangan Breakdown Gas." },
  { "en": "Apa Itu Pelepasan Townsend?", "id": "Reaksi Berantai Ionisasi Dalam Gas." },
  { "en": "Apa Itu Streamer Discharge?", "id": "Filamen Plasma Terionisasi Dalam Pelepasan Listrik." },
  { "en": "Apa Itu Lichtenberg Figure?", "id": "Pola Bercabang Akibat Pelepasan Listrik Tegangan Tinggi." },
  { "en": "Apa Itu Kirlian Photography?", "id": "Teknik Fotografi Merekam Pelepasan Muatan Korona." },
  { "en": "Apa Itu Efek Elektrohidrolik?", "id": "Gelombang Kejut Dihasilkan Oleh Percikan Listrik Cairan." },
  { "en": "Apa Itu Efek Rehbinder?", "id": "Pengurangan Kekuatan Padatan Akibat Perubahan Energi." },
  { "en": "Apa Itu Efek Elasto-Optik?", "id": "Perubahan Indeks Bias Bahan Akibat Regangan." },
  { "en": "Apa Itu Fotorefraksi?", "id": "Perubahan Indeks Bias Bahan Akibat Cahaya." },
  { "en": "Apa Itu Elektrokromisme?", "id": "Perubahan Warna Reversibel Akibat Tegangan Listrik." },
  { "en": "Apa Itu Termokromisme?", "id": "Perubahan Warna Reversibel Akibat Perubahan Suhu." },
  { "en": "Apa Itu Fotoionisasi?", "id": "Proses Ionisasi Atom Atau Molekul Foton." },
  { "en": "Apa Itu Penjepit Optik (Optical Tweezer)?", "id": "Menggunakan Berkas Laser Untuk Memanipulasi Objek." },
  { "en": "Apa Itu Efek Sagnac?", "id": "Fenomena Yang Digunakan Dalam Giroskop Serat Optik." },
  { "en": "Apa Itu Efek Faraday?", "id": "Rotasi Polarisasi Cahaya Akibat Medan Magnet." },
  { "en": "Apa Itu Rotator Faraday?", "id": "Komponen Optik Memutar Polarisasi Cahaya." },
  { "en": "Apa Itu Sel Pockels?", "id": "Modulator Optik Berdasarkan Efek Pockels." },
  { "en": "Apa Itu Sel Kerr?", "id": "Modulator Optik Berdasarkan Efek Kerr." },
  { "en": "Apa Itu Emisi Elektron Sekunder?", "id": "Emisi Elektron Akibat Tumbukan Partikel Lain." },
  { "en": "Apa Itu Photomultiplier Tube (PMT)?", "id": "Detektor Sangat Sensitif Menggunakan Emisi Sekunder." },
  { "en": "Apa Itu Microchannel Plate (MCP)?", "id": "Pengganda Elektron Sekunder Berbentuk Lempengan Tipis." },
  { "en": "Apa Itu Efek Auger?", "id": "Elektron Mengisi Kekosongan Transfer Energi Elektron." },
  { "en": "Apa Itu Spektroskopi Elektron Auger (AES)?", "id": "Teknik Analisis Permukaan Berdasarkan Efek Auger." },
  { "en": "Apa Itu Detektor Sintilasi?", "id": "Mendeteksi Radiasi Menggunakan Bahan Yang Berpendar." },
  { "en": "Apa Itu Kebocoran Arus (Leakage Current)?", "id": "Arus Non-Ideal Mengalir Melalui Isolator." },
  { "en": "Apa Itu Penyerapan Dielektrik?", "id": "Fenomena Muatan Sisa Kapasitor Setelah Dikosongkan." },
  { "en": "Apa Itu Faktor Disipasi (Tan δ)?", "id": "Ukuran Kerugian Energi Dalam Bahan Dielektrik." },
  { "en": "Apa Itu Konstanta Waktu Termal?", "id": "Ukuran Seberapa Cepat Suhu Perangkat Berubah." },
  { "en": "Apa Itu Impedansi Termal?", "id": "Ukuran Hambatan Terhadap Aliran Panas." },
  { "en": "Apa Itu Sirkuit Terpadu Monolitik?", "id": "Semua Komponen Sirkuit Dibuat Satu Substrat." },
  { "en": "Apa Itu Sirkuit Terpadu Hibrida?", "id": "Menggabungkan Beberapa Chip Dan Komponen Pasif." },
  { "en": "Apa Itu System on a Chip (SoC)?", "id": "Mengintegrasikan Semua Komponen Sistem Komputer Chip." },
  { "en": "Apa Itu System in a Package (SiP)?", "id": "Menggabungkan Beberapa Chip Dalam Satu Kemasan." }



        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
