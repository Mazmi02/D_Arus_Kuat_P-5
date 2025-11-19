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


  { "en": "Apa Itu Summation Transformer?", "id": "Trafo Penjumlah Arus Tiga Fasa." },
  { "en": "Apa Itu Pilot Wire Supervision?", "id": "Memantau Kondisi Kabel Pilot Proteksi." },
  { "en": "Apa Itu Stabilizing Resistor?", "id": "Resistor Seri Pada Relay Diferensial." },
  { "en": "Apa Itu Metrosil Non-Linear Resistor?", "id": "Pembatas Tegangan Puncak Relay Diferensial." },
  { "en": "Apa Itu Knee Point Voltage Test?", "id": "Uji Titik Jenuh Magnetik CT." },
  { "en": "Apa Itu CT Magnetizing Current?", "id": "Arus Hilang Untuk Magnetisasi Inti." },
  { "en": "Apa Itu Percentage Bias Setting?", "id": "Kemiringan Kurva Karakteristik Relay Diferensial." },
  { "en": "Apa Itu Restraint Current?", "id": "Arus Penahan Agar Relay Tidak Trip." },
  { "en": "Apa Itu Operate Current?", "id": "Arus Selisih Yang Memicu Trip." },
  { "en": "Apa Itu Second Harmonic Block?", "id": "Blokir Trip Akibat Arus Inrush Trafo." },
  { "en": "Apa Itu Fifth Harmonic Block?", "id": "Blokir Trip Akibat Overfluxing Trafo." },
  { "en": "Apa Itu CT Mismatch Compensation?", "id": "Koreksi Beda Rasio CT Secara Digital." },
  { "en": "Apa Itu Vector Group Compensation?", "id": "Koreksi Geseran Fasa Trafo Digital." },
  { "en": "Apa Itu Zero Sequence Elimination?", "id": "Membuang Arus Tanah Dari Perhitungan." },
  { "en": "Apa Itu Restricted Earth Fault?", "id": "Proteksi Tanah Zona Terbatas Trafo." },
  { "en": "Apa Itu Neutral CT Input?", "id": "Masukan Arus Dari Titik Netral." },
  { "en": "Apa Itu Negative Sequence Protection?", "id": "Proteksi Beban Tidak Seimbang Generator." },
  { "en": "Apa Itu Rotor Heating Constant?", "id": "Konstanta I2t Tahan Panas Rotor." },
  { "en": "Apa Itu Thermal Overload Protection?", "id": "Proteksi Panas Berlebih Berbasis Arus." },
  { "en": "Apa Itu Time Constant Heating?", "id": "Kecepatan Kenaikan Suhu Peralatan." },
  { "en": "Apa Itu Time Constant Cooling?", "id": "Kecepatan Penurunan Suhu Saat Mati." },
  { "en": "Apa Itu Hot Spot Temperature?", "id": "Suhu Tertinggi Dalam Lilitan Trafo." },
  { "en": "Apa Itu Ambient Temperature Setting?", "id": "Pengaturan Suhu Lingkungan Relay Termal." },
  { "en": "Apa Itu RTD Input Module?", "id": "Modul Masukan Sensor Suhu Resistance." },
  { "en": "Apa Itu Thermocouple Input Module?", "id": "Modul Masukan Sensor Suhu Termokopel." },
  { "en": "Apa Itu Buchholz Relay Operation?", "id": "Deteksi Gas Dan Aliran Minyak." },
  { "en": "Apa Itu Gas Accumulation Alarm?", "id": "Alarm Kumpulan Gas Gangguan Kecil." },
  { "en": "Apa Itu Oil Surge Trip?", "id": "Trip Akibat Tekanan Minyak Mendadak." },
  { "en": "Apa Itu Pressure Relief Device?", "id": "Katup Buang Tekanan Lebih Tangki." },
  { "en": "Apa Itu Sudden Pressure Relay?", "id": "Relay Deteksi Laju Kenaikan Tekanan." },
  { "en": "Apa Itu Tank Earth Protection?", "id": "Proteksi Arus Bocor Tangki Trafo." },
  { "en": "Apa Itu Core Balance CT?", "id": "CT Lingkaran Deteksi Arus Tanah." },
  { "en": "Apa Itu Residual Voltage Protection?", "id": "Proteksi Tegangan Nol Pergeseran Netral." },
  { "en": "Apa Itu Neutral Displacement Relay?", "id": "Nama Lain Residual Voltage Protection." },
  { "en": "Apa Itu Open Delta Connection?", "id": "Hubungan VT Untuk Ukur Tegangan Nol." },
  { "en": "Apa Itu Ferroresonance Damping?", "id": "Peredaman Osilasi Trafo Tegangan Induktif." },
  { "en": "Apa Itu Fuse Failure Supervision?", "id": "Deteksi Sekring VT Putus." },
  { "en": "Apa Itu MCB Trip Supervision?", "id": "Deteksi MCB Tegangan Jatuh Trip." },
  { "en": "Apa Itu Trip Circuit Supervision?", "id": "Monitor Kontinuitas Rangkaian Trip Coil." },
  { "en": "Apa Itu DC Supply Supervision?", "id": "Monitor Tegangan Suplai Baterai Relay." },
  { "en": "Apa Itu Lockout Relay Function?", "id": "Mengunci Breaker Setelah Gangguan Permanen." },
  { "en": "Apa Itu Bistable Relay Mechanism?", "id": "Relay Dua Posisi Stabil Mekanis." },
  { "en": "Apa Itu Self Reset Relay?", "id": "Relay Kembali Normal Saat Gangguan Hilang." },
  { "en": "Apa Itu Hand Reset Relay?", "id": "Relay Perlu Reset Manual Operator." },
  { "en": "Apa Itu Electrical Reset Relay?", "id": "Relay Direset Sinyal Listrik Jarak Jauh." },
  { "en": "Apa Itu Flag Indicator Relay?", "id": "Bendera Mekanis Tanda Relay Bekerja." },
  { "en": "Apa Itu LED Indicator Relay?", "id": "Lampu Tanda Status Operasi Relay." },
  { "en": "Apa Itu HMI Display Relay?", "id": "Layar LCD Antarmuka Relay Digital." },
  { "en": "Apa Itu Front Port Communication?", "id": "Port Koneksi Laptop Setting Relay." },
  { "en": "Apa Itu Rear Port Communication?", "id": "Port Koneksi Ke Sistem SCADA." },
  { "en": "Apa Itu IEC 61850 Protocol?", "id": "Standar Komunikasi Digital Gardu Induk." },
  { "en": "Apa Itu GOOSE Message?", "id": "Pesan Cepat Antar Relay Digital." },
  { "en": "Apa Itu Merging Unit Device?", "id": "Pengubah Sinyal Analog Ke Digital." },
  { "en": "Apa Itu Station Bus Network?", "id": "Jaringan Komunikasi Level Gardu Induk." },
  { "en": "Apa Itu Process Bus Network?", "id": "Jaringan Komunikasi Level Peralatan Primer." },
  { "en": "Apa Itu Time Synchronization PTP?", "id": "Sinkronisasi Waktu Presisi Via Ethernet." },
  { "en": "Apa Itu SNTP Time Sync?", "id": "Sinkronisasi Waktu Jaringan Sederhana." },
  { "en": "Apa Itu IRIG-B Time Code?", "id": "Sinyal Waktu Terkoneksi Kabel Coaxial." },
  { "en": "Apa Itu Event Recorder Log?", "id": "Catatan Urutan Kejadian Gangguan." },
  { "en": "Apa Itu Disturbance Recorder?", "id": "Perekam Gelombang Saat Terjadi Gangguan." },
  { "en": "Apa Itu Fault Locator Function?", "id": "Fitur Hitung Jarak Gangguan Kabel." },
  { "en": "Apa Itu Breaker Monitoring?", "id": "Fitur Pantau Kondisi Mekanis Breaker." },
  { "en": "Apa Itu I2t Breaker Wear?", "id": "Akumulasi Energi Busur Kontak Breaker." },
  { "en": "Apa Itu Newton Raphson Method?", "id": "Metode Iterasi Hitung Aliran Daya Cepat." },
  { "en": "Apa Itu Gauss Seidel Method?", "id": "Metode Iterasi Hitung Aliran Daya Sederhana." },
  { "en": "Apa Itu Fast Decoupled Method?", "id": "Metode Aliran Daya Cepat Abaikan Resistansi." },
  { "en": "Apa Itu Jacobian Matrix Power Flow?", "id": "Matriks Turunan Parsial Persamaan Daya." },
  { "en": "Apa Itu Swing Bus Reference?", "id": "Bus Penyeimbang Daya Aktif Dan Reaktif." },
  { "en": "Apa Itu PV Bus Generator?", "id": "Bus Kontrol Daya Aktif Dan Tegangan." },
  { "en": "Apa Itu PQ Bus Load?", "id": "Bus Beban Daya Aktif Dan Reaktif." },
  { "en": "Apa Itu Flat Start?", "id": "Asumsi Awal Tegangan Satu Sudut Nol." },
  { "en": "Apa Itu Convergence Criteria?", "id": "Batas Toleransi Kesalahan Perhitungan Iterasi." },
  { "en": "Apa Itu Acceleration Factor?", "id": "Faktor Mempercepat Konvergensi Gauss Seidel." },
  { "en": "Apa Itu Load Flow Solution?", "id": "Hasil Akhir Tegangan Dan Sudut Bus." },
  { "en": "Apa Itu Line Loss Calculation?", "id": "Menghitung Rugi Daya Pada Saluran Transmisi." },
  { "en": "Apa Itu Transformer Tap Model?", "id": "Representasi Trafo Variabel Dalam Aliran Daya." },
  { "en": "Apa Itu Phase Shifter Model?", "id": "Representasi Trafo Geser Fasa Aliran Daya." },
  { "en": "Apa Itu Static Load Model?", "id": "Beban Sebagai Impedansi Atau Arus Konstan." },
  { "en": "Apa Itu Dynamic Load Model?", "id": "Beban Berubah Terhadap Waktu (Motor)." },
  { "en": "Apa Itu ZIP Load Model?", "id": "Gabungan Impedansi, Arus, Daya Konstan." },
  { "en": "Apa Itu Contingency Ranking?", "id": "Mengurutkan Gangguan Berdasarkan Tingkat Keparahan." },
  { "en": "Apa Itu Voltage Stability Index?", "id": "Indikator Kedekatan Sistem Ke Runtuh Tegangan." },
  { "en": "Apa Itu PV Curve Nose Point?", "id": "Titik Kritis Batas Stabilitas Tegangan." },
  { "en": "Apa Itu QV Sensitivity?", "id": "Perubahan Tegangan Akibat Injeksi Daya Reaktif." },
  { "en": "Apa Itu Available Transfer Capability? (ATC)", "id": "Sisa Kapasitas Transmisi Yang Bisa Dipakai." },
  { "en": "Apa Itu Total Transfer Capability? (TTC)", "id": "Batas Maksimum Daya Melalui Saluran Transmisi." },
  { "en": "Apa Itu Transmission Reliability Margin?", "id": "Cadangan Kapasitas Untuk Ketidakpastian Sistem." },
  { "en": "Apa Itu Capacity Benefit Margin?", "id": "Cadangan Kapasitas Untuk Pasokan Pembangkit Luar." },
  { "en": "Apa Itu Locational Marginal Pricing?", "id": "Harga Listrik Berbeda Tiap Lokasi Bus." },
  { "en": "Apa Itu Congestion Cost?", "id": "Biaya Akibat Keterbatasan Kapasitas Transmisi." },
  { "en": "Apa Itu Ancillary Service Cost?", "id": "Biaya Layanan Pendukung (Frekuensi, Tegangan)." },
  { "en": "Apa Itu Black Start Service?", "id": "Layanan Menghidupkan Kembali Grid Padam." },
  { "en": "Apa Itu Reactive Power Service?", "id": "Layanan Penyediaan Var Jaga Tegangan." },
  { "en": "Apa Itu Frequency Regulation Service?", "id": "Layanan Menjaga Stabilitas Frekuensi Grid." },
  { "en": "Apa Itu Operating Reserve Service?", "id": "Layanan Cadangan Daya Siap Pakai." },
  { "en": "Apa Itu Load Frequency Control?", "id": "Sistem Otomatis Jaga Frekuensi Dan Interchange." },
  { "en": "Apa Itu Area Control Error?", "id": "Selisih Daya Aktual Dan Jadwal Interchange." },
  { "en": "Apa Itu Tie Line Bias?", "id": "Faktor Koreksi Frekuensi Pada Kontrol LFC." },
  { "en": "Apa Itu Governor Deadband?", "id": "Rentang Frekuensi Dimana Governor Tidak Merespon." },
  { "en": "Apa Itu Speed Droop Characteristic?", "id": "Grafik Penurunan Kecepatan Terhadap Beban." },
  { "en": "Apa Itu Turbine Valve Point?", "id": "Titik Efisiensi Tertentu Bukaan Katup Uap." },
  { "en": "Apa Itu Heat Rate Curve?", "id": "Grafik Efisiensi Panas Terhadap Output Daya." },
  { "en": "Apa Itu Incremental Heat Rate?", "id": "Tambahan Panas Untuk Tambahan Satu MW." },
  { "en": "Apa Itu Economic Dispatch Lambda?", "id": "Biaya Marjinal Sistem Pada Beban Tertentu." },
  { "en": "Apa Itu Penalty Factor Loss?", "id": "Faktor Hukuman Akibat Rugi Transmisi Jauh." },
  { "en": "Apa Itu Unit Commitment Schedule?", "id": "Jadwal Nyala Mati Pembangkit Per Jam." },
  { "en": "Apa Itu Spinning Reserve Allocation?", "id": "Pembagian Cadangan Putar Antar Unit Generator." },
  { "en": "Apa Itu Cold Start Cost?", "id": "Biaya Menyalakan Generator Dari Dingin." },
  { "en": "Apa Itu Hot Start Cost?", "id": "Biaya Menyalakan Generator Yang Masih Panas." },
  { "en": "Apa Itu Shut Down Cost?", "id": "Biaya Mematikan Unit Pembangkit." },
  { "en": "Apa Itu Minimum Up Time?", "id": "Waktu Minimum Generator Harus Tetap Nyala." },
  { "en": "Apa Itu Minimum Down Time?", "id": "Waktu Minimum Generator Harus Tetap Mati." },
  { "en": "Apa Itu Pumped Storage Dispatch?", "id": "Jadwal Pompa Dan Turbin PLTA Pompa." },
  { "en": "Apa Itu Hydro Thermal Coordination?", "id": "Optimasi Gabungan Pembangkit Air Dan Uap." },
  { "en": "Apa Itu Water Value Hydro?", "id": "Nilai Ekonomis Air Waduk Disimpan." },
  { "en": "Apa Itu Reservoir Volume Curve?", "id": "Grafik Hubungan Volume Air Dan Elevasi." },
  { "en": "Apa Itu Tailrace Water Level?", "id": "Ketinggian Air Buangan Keluar Turbin." },
  { "en": "Apa Itu Net Head Hydro?", "id": "Selisih Tinggi Air Masuk Dan Keluar." },
  { "en": "Apa Itu Penstock Head Loss?", "id": "Rugi Tekanan Air Gesekan Pipa Pesat." },
  { "en": "Apa Itu Cavitation Erosion?", "id": "Kikisnya Sudu Turbin Akibat Gelembung Air." },
  { "en": "Apa Itu Draft Tube Surge?", "id": "Guncangan Air Pipa Buang Beban Rendah." },
  { "en": "Apa Itu Runaway Speed Hydro?", "id": "Kecepatan Maksimum Turbin Saat Lepas Beban." },
  { "en": "Apa Itu Deflector Pelton Wheel?", "id": "Pembelok Pancaran Air Saat Lepas Beban." },
  { "en": "Apa Itu Spear Valve Pelton?", "id": "Jarum Pengatur Besar Pancaran Air Pelton." },
  { "en": "Apa Itu Wicket Gate Francis?", "id": "Sudu Pengarah Aliran Air Masuk Turbin." },
  { "en": "Apa Itu Kaplan Blade Angle?", "id": "Sudut Kemiringan Baling-Baling Turbin Kaplan." },
  { "en": "Apa Itu Trash Rack Cleaning?", "id": "Pembersihan Sampah Saringan Air Masuk." },
  { "en": "Apa Itu Surge Tank Function?", "id": "Meredam Tekanan Air Pipa Pesat Panjang." },
  { "en": "Apa Itu Water Hammer Effect?", "id": "Lonjakan Tekanan Air Saat Katup Tutup." },
  { "en": "Apa Itu Generator Air Gap?", "id": "Jarak Antara Rotor Dan Stator Generator." },
  { "en": "Apa Itu Magnetic Center Line?", "id": "Posisi Seimbang Rotor Terhadap Medan Magnet." },
  { "en": "Apa Itu Thrust Bearing Load?", "id": "Beban Gaya Dorong Poros Vertikal Generator." },
  { "en": "Apa Itu Guide Bearing Generator?", "id": "Bantalan Penahan Gaya Samping Poros." },
  { "en": "Apa Itu Jacking Oil System?", "id": "Pompa Angkat Poros Sebelum Putar." },
  { "en": "Apa Itu Brake Dust Cleaner?", "id": "Penyedot Debu Rem Mekanis Generator." },
  { "en": "Apa Itu CO2 Fire Suppression?", "id": "Sistem Pemadam Api Gas Generator." },
  { "en": "Apa Itu Generator Heater?", "id": "Pemanas Anti Embun Saat Generator Mati." },
  { "en": "Apa Itu Partial Discharge Probe?", "id": "Sensor Deteksi PD Slot Stator." },
  { "en": "Apa Itu Flux Probe Analyzer?", "id": "Alat Deteksi Hubung Singkat Lilitan Rotor." },
  { "en": "Apa Itu Shaft Voltage Brush?", "id": "Sikat Karbon Grounding Poros Generator." },
  { "en": "Apa Itu Excitation Carbon Brush?", "id": "Sikat Penyalur Arus DC Ke Rotor." },
  { "en": "Apa Itu Slip Ring Polishing?", "id": "Menghaluskan Permukaan Cincin Gesek Rotor." },
  { "en": "Apa Itu Commutator Film?", "id": "Lapisan Oksida Cokelat Pelindung Komutator." },
  { "en": "Apa Itu Brush Spring Tension?", "id": "Tekanan Pegas Penahan Sikat Karbon." },
  { "en": "Apa Itu Pig Tail Brush?", "id": "Kabel Tembaga Koneksi Sikat Karbon." },
  { "en": "Apa Itu Brush Holder Angle?", "id": "Sudut Kemiringan Rumah Sikat Karbon." },
  { "en": "Apa Itu Sparking At Brushes?", "id": "Percikan Api Akibat Kontak Sikat Buruk." },
  { "en": "Apa Itu Brush Chatter Noise?", "id": "Suara Getaran Sikat Karbon Loncat." },
  { "en": "Apa Itu Selective Brush Action?", "id": "Arus Hanya Lewat Sebagian Sikat Paralel." },
  { "en": "Apa Itu Grooving Of Ring?", "id": "Alur Dalam Cincin Akibat Sikat Keras." },
  { "en": "Apa Itu Ghosting Of Ring?", "id": "Jejak Bayangan Pada Permukaan Slip Ring." },
  { "en": "Apa Itu Threading Of Ring?", "id": "Goresan Garis Halus Pada Slip Ring." },
  { "en": "Apa Itu High Bar Commutator?", "id": "Segmen Komutator Menonjol Keluar." },
  { "en": "Apa Itu Low Bar Commutator?", "id": "Segmen Komutator Turun Ke Dalam." },
  { "en": "Apa Itu Mica Protrusion?", "id": "Isolasi Mika Menonjol Diatas Segmen Tembaga." },
  { "en": "Apa Itu Commutator Skimming?", "id": "Bubut Ulang Permukaan Komutator Di Tempat." },
  { "en": "Apa Itu Armature Drop Test?", "id": "Uji Tegangan Jatuh Tiap Segmen Komutator." },
  { "en": "Apa Itu Bar To Bar Test?", "id": "Uji Tahanan Antar Segmen Komutator." },
  { "en": "Apa Itu Neutral Plane Adjustment?", "id": "Geser Posisi Sikat Cari Titik Netral." },
  { "en": "Apa Itu Black Band Test?", "id": "Uji Komutasi Mesin DC Beban Penuh." },
  { "en": "Apa Itu Flashover Commutator?", "id": "Loncatan Api Keliling Komutator." },
  { "en": "Apa Itu Bucking Field?", "id": "Medan Seri Melawan Medan Shunt." },
  { "en": "Apa Itu Stator Wedge?", "id": "Pengganjal Keras Dalam Slot Stator." },
  { "en": "Apa Itu Ripple Spring Stator?", "id": "Pegas Penekan Batang Stator." },
  { "en": "Apa Itu End Winding Support?", "id": "Penyangga Ujung Lilitan Stator Generator." },
  { "en": "Apa Itu Corona Shield Generator?", "id": "Cincin Perata Medan Listrik Stator." },
  { "en": "Apa Itu Stator Slot RTD?", "id": "Sensor Suhu Dalam Alur Stator." },
  { "en": "Apa Itu Hydrogen Cooler Leak?", "id": "Kebocoran Gas Pendingin Ke Air." },
  { "en": "Apa Itu Generator Breaker Rating?", "id": "Kapasitas Arus Pemutus Generator." },
  { "en": "Apa Itu Generator Step Up Transformer?", "id": "Trafo Penaik Tegangan Generator Utama." },
  { "en": "Apa Itu Unit Auxiliary Transformer?", "id": "Trafo Pemakaian Sendiri Unit Pembangkit." },
  { "en": "Apa Itu Station Service Transformer?", "id": "Trafo Layanan Umum Pembangkit." },
  { "en": "Apa Itu Starting Transformer?", "id": "Trafo Untuk Start Awal Pembangkit." },
  { "en": "Apa Itu Isophase Bus Cooling?", "id": "Pendinginan Busbar Fasa Terisolasi." },
  { "en": "Apa Itu Busduct Pressurization?", "id": "Memberi Tekanan Udara Busbar." },
  { "en": "Apa Itu Generator Neutral Cubicle?", "id": "Panel Titik Netral Generator." },
  { "en": "Apa Itu Neutral Earthing Transformer?", "id": "Trafo Pentanahan Titik Netral." },
  { "en": "Apa Itu Secondary Injection Test?", "id": "Uji Injeksi Arus Ke Relay." },
  { "en": "Apa Itu Primary Injection Test?", "id": "Uji Injeksi Arus Ke Busbar." },
  { "en": "Apa Itu Contact Resistance Measurement?", "id": "Pengukuran Tahanan Kontak Pemutus." },
  { "en": "Apa Itu Insulation Resistance Test?", "id": "Pengukuran Tahanan Isolasi Megger." },
  { "en": "Apa Itu Polarization Index Test?", "id": "Rasio Megger Sepuluh Per Satu Menit." },
  { "en": "Apa Itu Tan Delta Capacitance Test?", "id": "Uji Faktor Daya Isolasi Kapasitansi." },
  { "en": "Apa Itu Partial Discharge Test?", "id": "Deteksi Peluahan Listrik Dalam Isolasi." },
  { "en": "Apa Itu Frequency Response Analysis?", "id": "Analisis Respon Frekuensi Lilitan Trafo." },
  { "en": "Apa Itu DGA Oil Analysis?", "id": "Analisis Gas Terlarut Minyak Trafo." },
  { "en": "Apa Itu Furan Analysis Test?", "id": "Analisis Degradasi Kertas Isolasi." },
  { "en": "Apa Itu Corrosive Sulfur Test?", "id": "Deteksi Sulfur Korosif Pada Minyak." },
  { "en": "Apa Itu Breakdown Voltage Test?", "id": "Uji Tegangan Tembus Minyak Isolasi." },
  { "en": "Apa Itu Water Content Test?", "id": "Pengukuran Kadar Air Dalam Minyak." },
  { "en": "Apa Itu Acid Number Test?", "id": "Pengukuran Tingkat Keasaman Minyak." },
  { "en": "Apa Itu Oxidation Stability Test?", "id": "Uji Ketahanan Oksidasi Minyak." },
  { "en": "Apa Itu PCB Content Test?", "id": "Deteksi Kandungan PCB Berbahaya." },
  { "en": "Apa Itu Oil Power Factor?", "id": "Faktor Daya Dielektrik Minyak." },
  { "en": "Apa Itu Oil Resistivity Test?", "id": "Tahanan Jenis Minyak Isolasi." },
  { "en": "Apa Itu Particle Count Test?", "id": "Menghitung Partikel Kotoran Minyak." },
  { "en": "Apa Itu Degree Of Polymerization?", "id": "Panjang Rantai Molekul Kertas Isolasi." },
  { "en": "Apa Itu Tensile Strength Paper?", "id": "Kekuatan Tarik Kertas Isolasi." },
  { "en": "Apa Itu Transformer Life Assessment?", "id": "Penilaian Sisa Umur Pakai Trafo." },
  { "en": "Apa Itu Residual Life Estimation?", "id": "Estimasi Waktu Sisa Operasi Trafo." },
  { "en": "Apa Itu Hot Spot Factor?", "id": "Faktor Kenaikan Suhu Titik Panas." },
  { "en": "Apa Itu Ambient Temperature Factor?", "id": "Faktor Suhu Lingkungan Sekitar." },
  { "en": "Apa Itu Load Factor Transformer?", "id": "Rasio Beban Rata-Rata Maksimum." },
  { "en": "Apa Itu Cyclic Loading Factor?", "id": "Faktor Beban Berubah Harian." },
  { "en": "Apa Itu Emergency Overloading?", "id": "Beban Lebih Darurat Waktu Singkat." },
  { "en": "Apa Itu Long Time Overloading?", "id": "Beban Lebih Durasi Panjang." },
  { "en": "Apa Itu Short Time Overloading?", "id": "Beban Lebih Durasi Pendek." },
  { "en": "Apa Itu Transformer Thermal Model?", "id": "Model Matematis Panas Trafo." },
  { "en": "Apa Itu Top Oil Temperature?", "id": "Suhu Minyak Bagian Atas Trafo." },
  { "en": "Apa Itu Bottom Oil Temperature?", "id": "Suhu Minyak Bagian Bawah Trafo." },
  { "en": "Apa Itu Winding Gradient Temperature?", "id": "Beda Suhu Lilitan Dan Minyak." },
  { "en": "Apa Itu Time Constant Thermal?", "id": "Waktu Mencapai Suhu Stabil." },
  { "en": "Apa Itu Cooling System Control?", "id": "Kontrol Otomatis Kipas Dan Pompa." },
  { "en": "Apa Itu Pump Motor Failure?", "id": "Kerusakan Motor Pompa Minyak." },
  { "en": "Apa Itu Fan Motor Failure?", "id": "Kerusakan Motor Kipas Pendingin." },
  { "en": "Apa Itu Radiator Fin Cleaning?", "id": "Membersihkan Sirip Radiator Kotor." },
  { "en": "Apa Itu Silica Gel Regeneration?", "id": "Memanaskan Silica Gel Jenuh." },
  { "en": "Apa Itu Breather Oil Cup?", "id": "Mangkok Minyak Penyaring Debu." },
  { "en": "Apa Itu Conservator Air Cell?", "id": "Kantong Udara Dalam Konservator." },
  { "en": "Apa Itu Buchholz Gas Accumulation?", "id": "Kumpulan Gas Akibat Gangguan." },
  { "en": "Apa Itu Buchholz Oil Surge?", "id": "Aliran Minyak Cepat Ke Konservator." },
  { "en": "Apa Itu Pressure Relief Device?", "id": "Alat Buang Tekanan Lebih." },
  { "en": "Apa Itu Sudden Pressure Relay?", "id": "Relay Deteksi Tekanan Naik Cepat." },
  { "en": "Apa Itu Tank Vacuum Test?", "id": "Uji Tahan Vakum Tangki Trafo." },
  { "en": "Apa Itu Tank Pressure Test?", "id": "Uji Tahan Tekanan Positif Tangki." },
  { "en": "Apa Itu Oil Leakage Check?", "id": "Pemeriksaan Kebocoran Minyak Visual." },
  { "en": "Apa Itu Gasket Replacement?", "id": "Penggantian Karet Seal Bocor." },
  { "en": "Apa Itu Bushing Oil Level?", "id": "Indikator Tinggi Minyak Bushing." },
  { "en": "Apa Itu Bushing Tan Delta?", "id": "Faktor Daya Isolasi Bushing." },
  { "en": "Apa Itu Bushing Capacitance?", "id": "Nilai Kapasitansi Isolasi Bushing." },
  { "en": "Apa Itu Spark Gap Bushing?", "id": "Sela Api Pelindung Bushing." },
  { "en": "Apa Itu Test Tap Bushing?", "id": "Terminal Uji Kapasitansi Bushing." },
  { "en": "Apa Itu Draw Lead Bushing?", "id": "Kabel Tembus Tengah Bushing." },
  { "en": "Apa Itu Bottom Connected Bushing?", "id": "Koneksi Bawah Bushing Arus Besar." },
  { "en": "Apa Itu Resin Impregnated Paper?", "id": "Kertas Diresapi Resin Epoksi." },
  { "en": "Apa Itu Oil Impregnated Paper?", "id": "Kertas Diresapi Minyak Isolasi." },
  { "en": "Apa Itu Resin Impregnated Synthetic?", "id": "Sintetis Diresapi Resin Epoksi." },
  { "en": "Apa Itu Composite Insulator Bushing?", "id": "Bushing Isolator Karet Silikon." },
  { "en": "Apa Itu Porcelain Insulator Bushing?", "id": "Bushing Isolator Bahan Keramik." },
  { "en": "Apa Itu Creepage Distance Bushing?", "id": "Jarak Rambat Permukaan Bushing." },
  { "en": "Apa Itu Arcing Horn Bushing?", "id": "Tanduk Api Pelindung Bushing." },
  { "en": "Apa Itu Terminal Connector Clamp?", "id": "Klem Sambungan Kabel Terminal." },
  { "en": "Apa Itu Bimetallic Connector?", "id": "Konektor Dua Logam Berbeda." },
  { "en": "Apa Itu Thermal Imaging Connector?", "id": "Pemeriksaan Panas Konektor Kamera." },
  { "en": "Apa Itu Torque Wrench Tightening?", "id": "Mengencangkan Baut Sesuai Standar." },
  { "en": "Apa Itu Contact Grease Application?", "id": "Pelumas Konduktif Pada Sambungan." },
  { "en": "Apa Itu Oxide Inhibitor Compound?", "id": "Zat Pencegah Oksidasi Aluminium." },
  { "en": "Apa Itu Cable Termination Lug?", "id": "Sepatu Kabel Ujung Terminasi." },
  { "en": "Apa Itu Heat Shrink Termination?", "id": "Terminasi Metode Panas Susut." },
  { "en": "Apa Itu Cold Shrink Termination?", "id": "Terminasi Metode Dingin Susut." },
  { "en": "Apa Itu Elbow Connector MV?", "id": "Konektor Kabel Siku Tegangan Menengah." },
  { "en": "Apa Itu T-Body Connector?", "id": "Konektor Kabel Bentuk Huruf T." },
  { "en": "Apa Itu Separable Connector?", "id": "Konektor Kabel Bisa Dipisah." },
  { "en": "Apa Itu Touch Proof Termination?", "id": "Terminasi Aman Sentuh Tahan Air." },
  { "en": "Apa Itu Screened Termination?", "id": "Terminasi Dengan Lapisan Grounding." },
  { "en": "Apa Itu Unscreened Termination?", "id": "Terminasi Tanpa Lapisan Grounding." },
  { "en": "Apa Itu Indoor Termination?", "id": "Terminasi Untuk Dalam Ruangan." },
  { "en": "Apa Itu Outdoor Termination?", "id": "Terminasi Tahan Cuaca Luar." },
  { "en": "Apa Itu Cable Joint Kit?", "id": "Paket Sambungan Kabel Tanah." },
  { "en": "Apa Itu Straight Through Joint?", "id": "Sambungan Lurus Kabel Sejenis." },
  { "en": "Apa Itu Transition Joint Cable?", "id": "Sambungan Antara Dua Jenis Kabel." },
  { "en": "Apa Itu Resin Cast Joint?", "id": "Sambungan Kabel Cor Resin Keras." },
  { "en": "Apa Itu Armor Continuity Kit?", "id": "Penyambung Anyaman Baja Pelindung Kabel." },
  { "en": "Apa Itu Lead Sheath Bonding?", "id": "Penyambungan Pelindung Timbal Kabel Tanah." },
  { "en": "Apa Itu Coffin Box Cable?", "id": "Kotak Sambungan Kabel Minyak Tanah." },
  { "en": "Apa Itu Stop Joint Cable?", "id": "Sambungan Penahan Aliran Minyak Kabel." },
  { "en": "Apa Itu Gas Feeding Tank?", "id": "Tangki Suplai Gas Kabel Tekanan." },
  { "en": "Apa Itu Oil Pressure Alarm?", "id": "Alarm Tekanan Minyak Kabel Rendah." },
  { "en": "Apa Itu Sheath Resistance Test?", "id": "Ukur Tahanan Isolasi Pelindung Kabel." },
  { "en": "Apa Itu Cross Bonding Link?", "id": "Plat Penghubung Silang Sheath Kabel." },
  { "en": "Apa Itu Link Box Water Ingress?", "id": "Masuknya Air Ke Kotak Sambungan." },
  { "en": "Apa Itu Contact Resistance Link Box?", "id": "Tahanan Kontak Baut Sambungan Box." },
  { "en": "Apa Itu SVL Tester?", "id": "Alat Uji Arrester Pelindung Sheath." },
  { "en": "Apa Itu Cable Identification System?", "id": "Alat Identifikasi Kabel Di Parit." },
  { "en": "Apa Itu Cable Spiking Gun?", "id": "Alat Tusuk Kabel Pastikan Mati." },
  { "en": "Apa Itu Hydraulic Cable Cutter?", "id": "Pemotong Kabel Tenaga Hidrolik Manual." },
  { "en": "Apa Itu Cable Drum Jack?", "id": "Dongkrak Penyangga Gulungan Kabel Besar." },
  { "en": "Apa Itu Cable Pulling Winch?", "id": "Mesin Penarik Kabel Bawah Tanah." },
  { "en": "Apa Itu Dynamometer Cable Pulling?", "id": "Alat Ukur Gaya Tarik Kabel." },
  { "en": "Apa Itu Cable Roller Guide?", "id": "Roda Pemandu Kabel Saat Ditarik." },
  { "en": "Apa Itu Bell Mouth Duct?", "id": "Pelindung Mulut Pipa Kabel Beton." },
  { "en": "Apa Itu Mandrel Test Duct?", "id": "Uji Kelurusan Pipa Kabel Tanah." },
  { "en": "Apa Itu Brush Cleaning Duct?", "id": "Membersihkan Kotoran Dalam Pipa Kabel." },
  { "en": "Apa Itu Lubricant Cable Pulling?", "id": "Cairan Licin Memudahkan Tarik Kabel." },
  { "en": "Apa Itu Cable Snake Grip?", "id": "Anyaman Kawat Penarik Ujung Kabel." },
  { "en": "Apa Itu Swivel Link Cable?", "id": "Mencegah Kabel Melintir Saat Tarik." },
  { "en": "Apa Itu Weak Link Fuse?", "id": "Sekring Mekanis Putus Saat Macet." },
  { "en": "Apa Itu Cable Tray Earthing?", "id": "Pentanahan Rak Kabel Logam." },
  { "en": "Apa Itu Cable Cleat Short Circuit?", "id": "Klem Penahan Gaya Hubung Singkat." },
  { "en": "Apa Itu Trefoil Cleat?", "id": "Klem Tiga Kabel Susunan Segitiga." },
  { "en": "Apa Itu Single Core Cleat?", "id": "Klem Kabel Tunggal Non Magnetik." },
  { "en": "Apa Itu Aluminum Cleat?", "id": "Klem Logam Kuat Tahan Karat." },
  { "en": "Apa Itu Fire Resistant Coating?", "id": "Cat Tahan Api Untuk Kabel." },
  { "en": "Apa Itu Intumescent Paint?", "id": "Cat Mengembang Saat Terkena Api." },
  { "en": "Apa Itu Cable Tunnel Ventilation?", "id": "Sirkulasi Udara Terowongan Kabel." },
  { "en": "Apa Itu Water Mist Fire Suppression?", "id": "Pemadam Kabut Air Terowongan Kabel." },
  { "en": "Apa Itu Gas Detection Tunnel?", "id": "Deteksi Gas Beracun Terowongan Kabel." },
  { "en": "Apa Itu Sump Pump Tunnel?", "id": "Pompa Buang Air Rembesan Terowongan." },
  { "en": "Apa Itu Emergency Phone Tunnel?", "id": "Telepon Darurat Dalam Terowongan Kabel." },
  { "en": "Apa Itu Access Control Tunnel?", "id": "Sistem Kunci Pintu Terowongan Kabel." },
  { "en": "Apa Itu Feeder Pillar Panel?", "id": "Panel Distribusi Listrik Pinggir Jalan." },
  { "en": "Apa Itu Street Lighting Pillar?", "id": "Panel Kontrol Lampu Penerangan Jalan." },
  { "en": "Apa Itu Distribution Box Pole?", "id": "Kotak Pembagi Di Tiang Listrik." },
  { "en": "Apa Itu Service Wire Clamp?", "id": "Klem Kabel Sambungan Rumah." },
  { "en": "Apa Itu Preformed Dead End?", "id": "Kawat Lilitan Penarik Kabel Udara." },
  { "en": "Apa Itu Suspension Clamp Assembly?", "id": "Set Penggantung Kabel Di Tiang." },
  { "en": "Apa Itu Pole Band Clamp?", "id": "Klem Sabuk Tiang Beton Bulat." },
  { "en": "Apa Itu Crossarm Steel Angle?", "id": "Besi Siku Dudukan Isolator Tiang." },
  { "en": "Apa Itu Stay Wire Assembly?", "id": "Kawat Skur Penahan Tarikan Tiang." },
  { "en": "Apa Itu Guy Grip Dead End?", "id": "Ujung Kawat Skur Tanpa Klem." },
  { "en": "Apa Itu Turnbuckle Stay Wire?", "id": "Baut Pengencang Kawat Skur Tiang." },
  { "en": "Apa Itu Stay Rod Anchor?", "id": "Batang Angkur Ditanam Dalam Tanah." },
  { "en": "Apa Itu Concrete Stay Block?", "id": "Beton Pemberat Dalam Tanah Skur." },
  { "en": "Apa Itu Stay Insulator Egg?", "id": "Isolator Telur Pemisah Kawat Skur." },
  { "en": "Apa Itu Pole Foundation Depth?", "id": "Kedalaman Tanam Tiang Standar." },
  { "en": "Apa Itu Soil Backfill Tamping?", "id": "Pemadatan Tanah Urug Lubang Tiang." },
  { "en": "Apa Itu Pole Number Plate?", "id": "Plat Nomor Identitas Tiang Listrik." },
  { "en": "Apa Itu Danger Sign Plate?", "id": "Tanda Bahaya Kilat Tegangan Tinggi." },
  { "en": "Apa Itu Anti Climbing Device?", "id": "Kawat Duri Penghalang Panjat Tiang." },
  { "en": "Apa Itu Bird Guard Cover?", "id": "Penutup Isolator Mencegah Gangguan Burung." },
  { "en": "Apa Itu Tree Trimming Clearance?", "id": "Jarak Aman Dahan Pohon Kabel." },
  { "en": "Apa Itu Rights Of Way?", "id": "Jalur Bebas Hambatan Saluran Listrik." },
  { "en": "Apa Itu Line Patrol Inspection?", "id": "Pemeriksaan Visual Jalur Kabel Listrik." },
  { "en": "Apa Itu Drone Inspection Line?", "id": "Pemeriksaan Kabel Menggunakan Pesawat Drone." },
  { "en": "Apa Itu Thermal Camera Drone?", "id": "Drone Kamera Panas Deteksi Hotspot." },
  { "en": "Apa Itu Lidar Survey Line?", "id": "Pemetaan Laser Jarak Aman Pohon." },
  { "en": "Apa Itu Corona Camera Inspection?", "id": "Deteksi Kebocoran Arus Isolator Udara." },
  { "en": "Apa Itu Wood Pole Decay?", "id": "Pelapukan Tiang Kayu Akibat Jamur." },
  { "en": "Apa Itu Concrete Pole Crack?", "id": "Retak Beton Tiang Akibat Karat." },
  { "en": "Apa Itu Steel Pole Corrosion?", "id": "Karat Pada Tiang Besi Galvanis." },
  { "en": "Apa Itu Insulator Pollution Flashover?", "id": "Loncatan Api Akibat Debu Basah." },
  { "en": "Apa Itu Salt Fog Pollution?", "id": "Polusi Garam Laut Pada Isolator." },
  { "en": "Apa Itu Silicone Grease Coating?", "id": "Pelapis Anti Air Isolator Keramik." },
  { "en": "Apa Itu High Pressure Washing?", "id": "Cuci Isolator Bertegangan Air Semprot." },
  { "en": "Apa Itu Live Line Maintenance?", "id": "Perawatan Tanpa Memadamkan Listrik." },
  { "en": "Apa Itu Hot Stick Working?", "id": "Kerja Bertegangan Menggunakan Tongkat Isolasi." },
  { "en": "Apa Itu Conductive Suit Safety?", "id": "Baju Pelindung Medan Listrik Tinggi." },
  { "en": "Apa Itu Insulated Aerial Lift?", "id": "Mobil Tangga Isolasi Kerja Bertegangan." },
  { "en": "Apa Itu Bucket Truck Liner?", "id": "Pelapis Dalam Keranjang Mobil Tangga." },
  { "en": "Apa Itu Hydraulic Boom Insulation?", "id": "Lengan Hidrolik Bahan Fiber Isolasi." },
  { "en": "Apa Itu Minimum Approach Distance?", "id": "Jarak Aman Terdekat Boleh Dekat." },
  { "en": "Apa Itu Line Hose Cover?", "id": "Selang Karet Penutup Kabel Bertegangan." },
  { "en": "Apa Itu Blanket Clamp Pin?", "id": "Jepitan Penahan Selimut Karet Isolasi." },
  { "en": "Apa Itu Crossarm Cover Guard?", "id": "Penutup Isolasi Lengan Tiang Listrik." },
  { "en": "Apa Itu Load Pickup Tool?", "id": "Alat Pemutus Beban Portable Isolasi." },
  { "en": "Apa Itu Temporary Grounding Set?", "id": "Kabel Pentanahan Sementara Keamanan Kerja." },
  { "en": "Apa Itu Equipotential Grounding Zone?", "id": "Zona Aman Kerja Tegangan Sama." },
  { "en": "Apa Itu Personal Voltage Detector?", "id": "Alarm Saku Deteksi Medan Listrik." },
  { "en": "Apa Itu Arc Flash Boundary?", "id": "Batas Aman Energi Panas Busur." },
  { "en": "Apa Itu Calorie Rating Clothing?", "id": "Nilai Tahan Panas Baju Kerja." },
  { "en": "Apa Itu Face Shield Chin?", "id": "Pelindung Wajah Dan Dagu Lengkap." },
  { "en": "Apa Itu Balaclava Fire Resistant?", "id": "Kupluk Tahan Api Pelindung Kepala." },
  { "en": "Apa Itu Insulating Glove Class?", "id": "Tingkat Ketahanan Voltase Sarung Tangan." },
  { "en": "Apa Itu Leather Glove Protector?", "id": "Sarung Kulit Pelindung Mekanis Karet." },
  { "en": "Apa Itu Glove Inflator Tester?", "id": "Alat Pompa Cek Bocor Sarung." },
  { "en": "Apa Itu Dielectric Boot Tester?", "id": "Alat Uji Tahan Tegangan Sepatu." },
  { "en": "Apa Itu Glove Tester Machine?", "id": "Mesin Uji Kebocoran Sarung Tangan." },
  { "en": "Apa Itu Hot Stick Tester?", "id": "Alat Uji Isolasi Tongkat Bertegangan." },
  { "en": "Apa Itu Grounding Cable Tester?", "id": "Alat Uji Tahanan Kabel Pentanahan." },
  { "en": "Apa Itu Blanket Clamp?", "id": "Penjepit Selimut Karet Pada Kabel." },
  { "en": "Apa Itu Line Hose Connector?", "id": "Penyambung Selang Penutup Kabel." },
  { "en": "Apa Itu Cutout Cover?", "id": "Penutup Isolasi Sekring Cut Out." },
  { "en": "Apa Itu Lightning Arrester Cover?", "id": "Penutup Isolasi Pelindung Surja." },
  { "en": "Apa Itu Pole Top Cover?", "id": "Penutup Isolasi Puncak Tiang Listrik." },
  { "en": "Apa Itu Crossarm End Cover?", "id": "Penutup Ujung Lengan Tiang Besi." },
  { "en": "Apa Itu Insulator Hood?", "id": "Tudung Isolasi Penutup Isolator Tumpu." },
  { "en": "Apa Itu Dead End Cover?", "id": "Penutup Isolator Tarik Ujung Kabel." },
  { "en": "Apa Itu Stirrup Clamp?", "id": "Klem Jumper Untuk Pasang Grounding." },
  { "en": "Apa Itu Bail Clamp?", "id": "Klem Jumper Bentuk Setengah Lingkaran." },
  { "en": "Apa Itu Hot Line Tap Clamp?", "id": "Klem Percabangan Pasang Pakai Tongkat." },
  { "en": "Apa Itu Wedge Connector?", "id": "Konektor Jepit Sistem Pasak Pukul." },
  { "en": "Apa Itu Ampact Tool?", "id": "Alat Tembak Pasang Konektor Wedge." },
  { "en": "Apa Itu Hydraulic Crimping Tool?", "id": "Tang Pres Kabel Tenaga Hidrolik." },
  { "en": "Apa Itu Battery Crimping Tool?", "id": "Tang Pres Kabel Tenaga Baterai." },
  { "en": "Apa Itu Manual Crimping Tool?", "id": "Tang Pres Kabel Tenaga Tangan." },
  { "en": "Apa Itu Cable Cutter Ratchet?", "id": "Pemotong Kabel Gigi Searah Manual." },
  { "en": "Apa Itu Hydraulic Cable Spiker?", "id": "Alat Tusuk Kabel Jarak Jauh." },
  { "en": "Apa Itu Voltage Indicator Phasing?", "id": "Alat Cek Fasa Dan Tegangan." },
  { "en": "Apa Itu Wireless Phasing Tester?", "id": "Alat Cek Fasa Tanpa Kabel." },
  { "en": "Apa Itu Insulation Piercing Clip?", "id": "Klip Tusuk Isolasi Untuk Pengukuran." },
  { "en": "Apa Itu Test Lead Set?", "id": "Kabel Proba Alat Ukur Listrik." },
  { "en": "Apa Itu Fused Test Probe?", "id": "Proba Ukur Dilengkapi Sekring Pengaman." },
  { "en": "Apa Itu Alligator Clip?", "id": "Jepit Buaya Untuk Terminal Listrik." },
  { "en": "Apa Itu Magnetic Probe Tip?", "id": "Ujung Proba Magnet Tempel Baut." },
  { "en": "Apa Itu Current Transformer Clamp?", "id": "Klem Sensor Arus Tang Ampere." },
  { "en": "Apa Itu Flexible Current Probe?", "id": "Sensor Arus Lingkaran Fleksibel (Rogowski)." },
  { "en": "Apa Itu Leakage Current Clamp?", "id": "Tang Ampere Ukur Arus Bocor." },
  { "en": "Apa Itu Power Clamp Meter?", "id": "Tang Ampere Ukur Daya Watt." },
  { "en": "Apa Itu Harmonic Clamp Meter?", "id": "Tang Ampere Ukur Distorsi Harmonisa." },
  { "en": "Apa Itu Earth Clamp Meter?", "id": "Tang Ukur Grounding Tanpa Pasak." },
  { "en": "Apa Itu Process Calibrator?", "id": "Alat Kalibrasi Sinyal Kontrol Industri." },
  { "en": "Apa Itu Current Loop Calibrator?", "id": "Sumber Dan Ukur Sinyal 4-20mA." },
  { "en": "Apa Itu Voltage Calibrator?", "id": "Sumber Tegangan Presisi Kalibrasi Meter." },
  { "en": "Apa Itu Thermocouple Calibrator?", "id": "Simulator Suhu Sensor Termokopel." },
  { "en": "Apa Itu RTD Calibrator?", "id": "Simulator Tahanan Sensor Suhu RTD." },
  { "en": "Apa Itu Pressure Calibrator?", "id": "Alat Kalibrasi Sensor Tekanan." },
  { "en": "Apa Itu Dead Weight Tester?", "id": "Alat Kalibrasi Tekanan Beban Mati." },
  { "en": "Apa Itu Decade Resistance Box?", "id": "Kotak Resistor Nilai Bisa Diubah." },
  { "en": "Apa Itu Decade Capacitance Box?", "id": "Kotak Kapasitor Nilai Bisa Diubah." },
  { "en": "Apa Itu Decade Inductance Box?", "id": "Kotak Induktor Nilai Bisa Diubah." },
  { "en": "Apa Itu Wheatstone Bridge Box?", "id": "Alat Ukur Tahanan Jembatan Presisi." },
  { "en": "Apa Itu Kelvin Double Bridge?", "id": "Alat Ukur Tahanan Sangat Rendah." },
  { "en": "Apa Itu Standard Resistor?", "id": "Resistor Acuan Kalibrasi Akurasi Tinggi." },
  { "en": "Apa Itu Standard Cell?", "id": "Baterai Acuan Tegangan Sangat Stabil." },
  { "en": "Apa Itu Electronic Load?", "id": "Beban Buatan Uji Power Supply." },
  { "en": "Apa Itu AC Power Source?", "id": "Sumber Listrik AC Variabel Stabil." },
  { "en": "Apa Itu DC Power Source?", "id": "Sumber Listrik DC Variabel Stabil." },
  { "en": "Apa Itu Frequency Converter Source?", "id": "Sumber Listrik Ubah Frekuensi Hz." },
  { "en": "Apa Itu Grid Simulator?", "id": "Simulator Jaringan Listrik Uji Inverter." },
  { "en": "Apa Itu PV Simulator?", "id": "Simulator Panel Surya Uji Inverter." },
  { "en": "Apa Itu Battery Simulator?", "id": "Simulator Karakteristik Baterai Uji Charger." },
  { "en": "Apa Itu Load Bank Resistive?", "id": "Beban Pemanas Uji Genset." },
  { "en": "Apa Itu Load Bank Inductive?", "id": "Beban Reaktif Uji Faktor Daya." },
  { "en": "Apa Itu Load Bank Capacitive?", "id": "Beban Kapasitif Uji Leading PF." },
  { "en": "Apa Itu Dummy Load RF?", "id": "Beban Buatan Pemancar Radio." },
  { "en": "Apa Itu Attenuator RF?", "id": "Peredam Sinyal Frekuensi Radio." },
  { "en": "Apa Itu Directional Coupler RF?", "id": "Pemisah Sinyal Maju Dan Pantul." },
  { "en": "Apa Itu Network Analyzer RF?", "id": "Alat Analisis Parameter Jaringan RF." },
  { "en": "Apa Itu Spectrum Analyzer RF?", "id": "Alat Analisis Spektrum Frekuensi Radio." },
  { "en": "Apa Itu Signal Generator RF?", "id": "Pembangkit Sinyal Frekuensi Radio." },
  { "en": "Apa Itu Oscilloscope Probe 10x?", "id": "Proba Osiloskop Peredam Sepuluh Kali." },
  { "en": "Apa Itu Differential Probe Scope?", "id": "Proba Ukur Beda Tegangan Isolasi." },
  { "en": "Apa Itu Current Probe Scope?", "id": "Proba Ukur Arus Untuk Osiloskop." },
  { "en": "Apa Itu High Voltage Probe?", "id": "Proba Ukur Tegangan Sangat Tinggi." },
  { "en": "Apa Itu Logic Probe?", "id": "Alat Cek Logika Digital Sederhana." },
  { "en": "Apa Itu Logic Pulser?", "id": "Alat Suntik Pulsa Digital." },
  { "en": "Apa Itu IC Tester?", "id": "Alat Uji Kondisi Chip IC." },
  { "en": "Apa Itu Transistor Tester?", "id": "Alat Uji Kaki Dan Fungsi Transistor." },
  { "en": "Apa Itu ESR Meter?", "id": "Alat Ukur Tahanan Seri Kapasitor." },
  { "en": "Apa Itu Battery Internal Resistance Meter?", "id": "Alat Ukur Tahanan Dalam Baterai." },
  { "en": "Apa Itu Flux Meter?", "id": "Alat Ukur Kekuatan Medan Magnet." },
  { "en": "Apa Itu Gauss Meter?", "id": "Nama Lain Dari Flux Meter." },
  { "en": "Apa Itu EMF Meter?", "id": "Alat Ukur Radiasi Elektromagnetik." },
  { "en": "Apa Itu Static Electricity Meter?", "id": "Alat Ukur Muatan Listrik Statis." },
  { "en": "Apa Itu Ionizer Fan?", "id": "Kipas Penghilang Listrik Statis." },
  { "en": "Apa Itu Wrist Strap Tester?", "id": "Alat Uji Gelang Anti Statis." },
  { "en": "Apa Itu Surface Resistivity Meter?", "id": "Alat Ukur Tahanan Permukaan Bahan." },
  { "en": "Apa Itu Gloss Meter?", "id": "Alat Ukur Tingkat Kilap Permukaan." },
  { "en": "Apa Itu Colorimeter?", "id": "Alat Ukur Warna Permukaan Benda." },
  { "en": "Apa Itu Hardness Tester?", "id": "Alat Ukur Kekerasan Logam." },
  { "en": "Apa Itu Roughness Tester?", "id": "Alat Ukur Kekasaran Permukaan Logam." },
  { "en": "Apa Itu Ultrasonic Flaw Detector?", "id": "Deteksi Retak Logam Gelombang Suara." },
  { "en": "Apa Itu Eddy Current Flaw Detector?", "id": "Deteksi Retak Logam Arus Eddy." },
  { "en": "Apa Itu Magnetic Particle Inspection?", "id": "Deteksi Retak Serbuk Magnetik." },
  { "en": "Apa Itu Dye Penetrant Test?", "id": "Deteksi Retak Cairan Penembus Warna." },
  { "en": "Apa Itu X-Ray Inspection?", "id": "Pemeriksaan Bagian Dalam Sinar X." },
  { "en": "Apa Itu Industrial Endoscope?", "id": "Kamera Kabel Periksa Ruang Sempit." },
  { "en": "Apa Itu Boroscope?", "id": "Nama Lain Industrial Endoscope." },
  { "en": "Apa Itu Pipe Locator?", "id": "Alat Deteksi Pipa Bawah Tanah." },
  { "en": "Apa Itu Metal Detector?", "id": "Alat Deteksi Logam Dalam Tanah." },
  { "en": "Apa Itu Ground Penetrating Radar?", "id": "Radar Pemindai Struktur Bawah Tanah." },
  { "en": "Apa Itu Concrete Cover Meter?", "id": "Ukur Tebal Beton Diatas Besi." },
  { "en": "Apa Itu Rebar Locator?", "id": "Deteksi Lokasi Besi Tulangan Beton." },
  { "en": "Apa Itu Moisture Meter Concrete?", "id": "Ukur Kadar Air Dalam Beton." },
  { "en": "Apa Itu Moisture Meter Wood?", "id": "Ukur Kadar Air Dalam Kayu." },
  { "en": "Apa Itu Thermosiphon Effect Trafo?", "id": "Sirkulasi Alami Minyak Akibat Panas." },
  { "en": "Apa Itu Radiator Valve Trafo?", "id": "Katup Isolasi Sirip Pendingin Trafo." },
  { "en": "Apa Itu Conservator Atmospheric Seal?", "id": "Sistem Konservator Terbuka Ke Udara." },
  { "en": "Apa Itu Conservator Diaphragm Seal?", "id": "Sistem Konservator Tertutup Membran Karet." },
  { "en": "Apa Itu Pressure Vacuum Gauge?", "id": "Alat Ukur Tekanan Tangki Trafo." },
  { "en": "Apa Itu Nitrogen Cylinder System?", "id": "Tabung Gas Pelindung Trafo Hermetik." },
  { "en": "Apa Itu Transformer Oil Inhibitor?", "id": "Zat Tambahan Pencegah Oksidasi Minyak." },
  { "en": "Apa Itu Oil Passivation?", "id": "Proses Menambah Passivator Ke Minyak." },
  { "en": "Apa Itu Transformer Dry Out?", "id": "Proses Membuang Uap Air Isolasi." },
  { "en": "Apa Itu Hot Oil Circulation?", "id": "Sirkulasi Minyak Panas Bersihkan Trafo." },
  { "en": "Apa Itu Oil Reclamation Plant?", "id": "Mesin Daur Ulang Minyak Trafo." },
  { "en": "Apa Itu Fuller's Earth Filter?", "id": "Filter Tanah Liat Penyerap Asam." },
  { "en": "Apa Itu Vacuum Degassifier?", "id": "Alat Pembuang Gas Terlarut Minyak." },
  { "en": "Apa Itu Particulate Filter?", "id": "Penyaring Partikel Padat Dalam Minyak." },
  { "en": "Apa Itu Oil Breakdown Voltage?", "id": "Tegangan Tembus Dielektrik Minyak Isolasi." },
  { "en": "Apa Itu Water Content PPM?", "id": "Satuan Kadar Air Sejuta Bagian." },
  { "en": "Apa Itu Acid Number MgKOH?", "id": "Satuan Tingkat Keasaman Minyak Trafo." },
  { "en": "Apa Itu Power Factor Oil?", "id": "Faktor Rugi Dielektrik Minyak Isolasi." },
  { "en": "Apa Itu Corrosive Sulfur?", "id": "Sulfur Reaktif Penyebab Korosi Tembaga." },
  { "en": "Apa Itu Copper Sulfide?", "id": "Endapan Konduktif Hasil Korosi Tembaga." },
  { "en": "Apa Itu Paper Degradation?", "id": "Kerusakan Kertas Isolasi Akibat Panas." },
  { "en": "Apa Itu Furfural Content?", "id": "Indikator Kimia Umur Kertas Isolasi." },
  { "en": "Apa Itu Degree Of Polymerization?", "id": "Ukuran Kekuatan Mekanis Kertas Isolasi." },
  { "en": "Apa Itu Tensile Strength Paper?", "id": "Kekuatan Tarik Kertas Isolasi Trafo." },
  { "en": "Apa Itu Winding Hot Spot?", "id": "Titik Terpanas Dalam Lilitan Trafo." },
  { "en": "Apa Itu Optical Temperature Sensor?", "id": "Sensor Suhu Serat Optik Langsung." },
  { "en": "Apa Itu Thermal Image Calculation?", "id": "Perhitungan Suhu Hotspot Berbasis Arus." },
  { "en": "Apa Itu Transformer Loading Guide?", "id": "Panduan Pembebanan Trafo Standar IEC." },
  { "en": "Apa Itu Cyclic Loading?", "id": "Beban Berubah Sesuai Siklus Harian." },
  { "en": "Apa Itu Emergency Overloading?", "id": "Beban Lebih Saat Kondisi Darurat." },
  { "en": "Apa Itu Loss Of Life?", "id": "Pengurangan Umur Trafo Akibat Panas." },
  { "en": "Apa Itu Aging Factor?", "id": "Faktor Percepatan Penuaan Isolasi Trafo." },
  { "en": "Apa Itu Transformer Efficiency?", "id": "Perbandingan Daya Keluar Dan Masuk." },
  { "en": "Apa Itu All Day Efficiency?", "id": "Efisiensi Energi Selama 24 Jam." },
  { "en": "Apa Itu Iron Loss?", "id": "Rugi Daya Inti Besi Trafo." },
  { "en": "Apa Itu Copper Loss?", "id": "Rugi Daya Lilitan Tembaga Trafo." },
  { "en": "Apa Itu Stray Loss?", "id": "Rugi Arus Eddy Tangki Trafo." },
  { "en": "Apa Itu Hysteresis Loss?", "id": "Rugi Magnetisasi Inti Besi Trafo." },
  { "en": "Apa Itu Eddy Current Loss?", "id": "Rugi Arus Pusar Inti Besi." },
  { "en": "Apa Itu Lamination Core?", "id": "Lapisan Tipis Inti Kurangi Eddy." },
  { "en": "Apa Itu Grain Oriented Steel?", "id": "Baja Silikon Arah Butir Teratur." },
  { "en": "Apa Itu Step Lap Core?", "id": "Sambungan Inti Bertingkat Kurangi Bising." },
  { "en": "Apa Itu Mitred Joint Core?", "id": "Sambungan Inti Miring 45 Derajat." },
  { "en": "Apa Itu Core Earthing?", "id": "Pentanahan Inti Besi Satu Titik." },
  { "en": "Apa Itu Floating Core?", "id": "Inti Besi Tidak Ditanahkan (Bahaya)." },
  { "en": "Apa Itu Core Flux Density?", "id": "Kerapatan Medan Magnet Inti Besi." },
  { "en": "Apa Itu Saturation Flux?", "id": "Batas Maksimum Fluks Inti Besi." },
  { "en": "Apa Itu Overfluxing Condition?", "id": "Tegangan Tinggi Frekuensi Rendah." },
  { "en": "Apa Itu Magnetizing Current?", "id": "Arus Beban Nol Pembangkit Fluks." },
  { "en": "Apa Itu Inrush Current?", "id": "Lonjakan Arus Magnetisasi Saat Start." },
  { "en": "Apa Itu Sympathetic Inrush?", "id": "Inrush Akibat Trafo Lain Nyala." },
  { "en": "Apa Itu Vector Group Dyn5?", "id": "Hubungan Delta Bintang Jam Lima." },
  { "en": "Apa Itu Vector Group YNd1?", "id": "Hubungan Bintang Delta Jam Satu." },
  { "en": "Apa Itu Vector Group Zn?", "id": "Hubungan Zigzag Pada Sisi Tegangan." },
  { "en": "Apa Itu Phase Shift 30?", "id": "Geseran Sudut Fasa 30 Derajat." },
  { "en": "Apa Itu Polarity Subtractive?", "id": "Polaritas Standar Trafo Distribusi ANSI." },
  { "en": "Apa Itu Polarity Additive?", "id": "Polaritas Tegangan Primer Sekunder Jumlah." },
  { "en": "Apa Itu Parallel Operation Syarat?", "id": "Tegangan, Fasa, Impedansi Harus Sama." },
  { "en": "Apa Itu Circulating Current?", "id": "Arus Putar Antar Trafo Paralel." },
  { "en": "Apa Itu Load Sharing?", "id": "Pembagian Beban Sesuai Kapasitas Trafo." },
  { "en": "Apa Itu Tap Changer?", "id": "Pengubah Rasio Lilitan Pengatur Tegangan." },
  { "en": "Apa Itu Off Circuit Tap?", "id": "Ubah Tap Saat Trafo Mati." },
  { "en": "Apa Itu On Load Tap?", "id": "Ubah Tap Saat Trafo Berbeban." },
  { "en": "Apa Itu Selector Switch?", "id": "Saklar Pemilih Posisi Tap Trafo." },
  { "en": "Apa Itu Diverter Switch?", "id": "Saklar Pemindah Arus Beban Cepat." },
  { "en": "Apa Itu Transition Resistor?", "id": "Resistor Peredam Arus Saat Pindah." },
  { "en": "Apa Itu Vacuum Interrupter OLTC?", "id": "Pemutus Arus Tap Dalam Vakum." },
  { "en": "Apa Itu Automatic Voltage Regulator? (AVR)", "id": "Kontroler Otomatis Motor Tap Changer." },
  { "en": "Apa Itu Line Drop Compensation?", "id": "Kompensasi Tegangan Jatuh Ujung Kabel." },
  { "en": "Apa Itu Master Follower Scheme?", "id": "Satu Trafo Mengatur Tap Paralel." },
  { "en": "Apa Itu Independent Operation?", "id": "Trafo Mengatur Tap Sendiri Sendiri." },
  { "en": "Apa Itu Runaway Tap Changer?", "id": "Kegagalan Tap Changer Terus Bergerak." },
  { "en": "Apa Itu Tap Change Incomplete?", "id": "Mekanisme Macet Di Tengah Langkah." },
  { "en": "Apa Itu Generator Circuit Breaker?", "id": "Pemutus Utama Keluaran Generator Pembangkit." },
  { "en": "Apa Itu Isolated Phase Bus?", "id": "Busbar Fasa Terpisah Casing Aluminium." },
  { "en": "Apa Itu Short Circuit Force?", "id": "Gaya Tolak Menolak Arus Gangguan." },
  { "en": "Apa Itu Generator Neutral Earthing?", "id": "Pentanahan Titik Netral Stator Generator." },
  { "en": "Apa Itu Distribution Transformer?", "id": "Trafo Penurun Tegangan Ke Pelanggan." },
  { "en": "Apa Itu High Impedance Fault?", "id": "Gangguan Tanah Arus Sangat Kecil." },
  { "en": "Apa Itu Arcing Ground Fault?", "id": "Gangguan Tanah Dengan Busur Api." },
  { "en": "Apa Itu Earth Fault Indicator?", "id": "Alat Deteksi Lokasi Gangguan Tanah." },
  { "en": "Apa Itu Short Circuit Indicator?", "id": "Alat Deteksi Lokasi Hubung Singkat." },
  { "en": "Apa Itu Fault Passage Indicator?", "id": "Nama Lain Fault Indicator (FPI)." },
  { "en": "Apa Itu Ring Main Unit? (RMU)", "id": "Panel Distribusi Sistem Cincin Kabel." },
  { "en": "Apa Itu Load Break Switch? (LBS)", "id": "Saklar Pemutus Beban Nominal Saja." },
  { "en": "Apa Itu Fuse Switch Disconnector?", "id": "Saklar LBS Dengan Pengaman Sekring." },
  { "en": "Apa Itu Shunt Trip Coil?", "id": "Kumparan Pembuka Saklar Jarak Jauh." },
  { "en": "Apa Itu Motor Charging Spring?", "id": "Motor Pengisi Pegas Operasi Saklar." },
  { "en": "Apa Itu Manometer Gas SF6?", "id": "Alat Ukur Tekanan Gas RMU." },
  { "en": "Apa Itu Cable Compartment?", "id": "Ruang Terminasi Kabel Pada Panel." },
  { "en": "Apa Itu Busbar Compartment?", "id": "Ruang Rel Tembaga Pada Panel." },
  { "en": "Apa Itu Mechanism Compartment?", "id": "Ruang Mekanik Penggerak Saklar Panel." },
  { "en": "Apa Itu Capacitive Voltage Indicator?", "id": "Lampu Indikator Adanya Tegangan Kabel." },
  { "en": "Apa Itu Phase Comparator?", "id": "Alat Cek Kesamaan Fasa Tegangan." },
  { "en": "Apa Itu Interlock Mechanism?", "id": "Pengaman Mencegah Kesalahan Operasi Saklar." },
  { "en": "Apa Itu Padlock Facility?", "id": "Lubang Gembok Pengunci Tuas Saklar." },
  { "en": "Apa Itu Cable Test Point?", "id": "Terminal Uji Kabel Tanpa Buka." },
  { "en": "Apa Itu Heat Shrink Cable Breakout?", "id": "Segel Percabangan Kabel Panas Susut." },
  { "en": "Apa Itu Cold Shrink Cable Breakout?", "id": "Segel Percabangan Kabel Dingin Susut." },
  { "en": "Apa Itu Shear Bolt Cable Lug?", "id": "Sepatu Kabel Baut Putus Otomatis." },
  { "en": "Apa Itu Compression Cable Lug?", "id": "Sepatu Kabel Metode Pres Hidrolik." },
  { "en": "Apa Itu Cable Gland Brass?", "id": "Klem Kabel Bahan Kuningan Industri." },
  { "en": "Apa Itu Cable Gland Plastic?", "id": "Klem Kabel Bahan Plastik Ringan." },
  { "en": "Apa Itu Armor Continuity Kit?", "id": "Penyambung Grounding Anyaman Baja Kabel." },
  { "en": "Apa Itu Earth Tag Gland?", "id": "Terminal Grounding Pada Klem Kabel." },
  { "en": "Apa Itu Lock Nut Gland?", "id": "Mur Pengunci Klem Kabel Panel." },
  { "en": "Apa Itu Sealing Washer Gland?", "id": "Ring Karet Penahan Air Gland." },
  { "en": "Apa Itu Blind Plug Gland?", "id": "Penutup Lubang Gland Tidak Terpakai." },
  { "en": "Apa Itu Reducer Gland?", "id": "Adaptor Pengecil Ukuran Drat Gland." },
  { "en": "Apa Itu Adaptor Gland?", "id": "Pengubah Jenis Drat Klem Kabel." },
  { "en": "Apa Itu Busbar Insulating Support?", "id": "Isolator Penyangga Rel Tembaga Panel." },
  { "en": "Apa Itu Busbar Fishplate?", "id": "Plat Penyambung Antar Batang Busbar." },
  { "en": "Apa Itu Busbar Expansion Joint?", "id": "Sambungan Fleksibel Atasi Pemuaian Panas." },
  { "en": "Apa Itu Busbar Heat Shrink Sleeve?", "id": "Selongsong Isolasi Bakar Rel Daya." },
  { "en": "Apa Itu Busbar Paint Marking?", "id": "Cat Penanda Fasa Pada Busbar." },
  { "en": "Apa Itu Shutter Mechanism Panel?", "id": "Penutup Otomatis Terminal Saat Drawout." },
  { "en": "Apa Itu Racking Handle?", "id": "Tuas Engkol Keluar Masuk Breaker." },
  { "en": "Apa Itu Door Interlock Panel?", "id": "Pintu Terkunci Saat Saklar On." },
  { "en": "Apa Itu Panel Ventilation Fan?", "id": "Kipas Sirkulasi Udara Pendingin Panel." },
  { "en": "Apa Itu Panel Filter Mat?", "id": "Busa Penyaring Debu Lubang Ventilasi." },
  { "en": "Apa Itu Panel Thermostat?", "id": "Saklar Suhu Otomatis Kipas Heater." },
  { "en": "Apa Itu Panel Hygrostat?", "id": "Saklar Kelembaban Otomatis Anti Embun." },
  { "en": "Apa Itu Anti Condensation Heater?", "id": "Pemanas Mencegah Embun Dalam Panel." },
  { "en": "Apa Itu DIN Rail Mounting?", "id": "Rel Standar Dudukan MCB Terminal." },
  { "en": "Apa Itu Wire Ferrule?", "id": "Pin Terminal Ujung Kabel Serabut." },
  { "en": "Apa Itu Wire Marker?", "id": "Label Nomor Identitas Kabel Kontrol." },
  { "en": "Apa Itu Terminal Block Disconnect?", "id": "Terminal Kabel Bisa Dibuka Pisau." },
  { "en": "Apa Itu Terminal Block Fuse?", "id": "Terminal Kabel Dilengkapi Sekring Kaca." },
  { "en": "Apa Itu Terminal Block Ground?", "id": "Terminal Kabel Terhubung Body Panel." },
  { "en": "Apa Itu End Clamp Terminal?", "id": "Pengunci Deretan Terminal Pada Rel." },
  { "en": "Apa Itu End Plate Terminal?", "id": "Penutup Sisi Akhir Terminal Blok." },
  { "en": "Apa Itu Partition Plate Terminal?", "id": "Pemisah Antar Kelompok Terminal Blok." },
  { "en": "Apa Itu Cross Connector Terminal?", "id": "Jumper Penghubung Antar Terminal Blok." },
  { "en": "Apa Itu Pilot Light LED?", "id": "Lampu Indikator Status Panel Hemat." },
  { "en": "Apa Itu Push Button Flush?", "id": "Tombol Tekan Rata Permukaan Panel." },
  { "en": "Apa Itu Push Button Mushroom?", "id": "Tombol Jamur Untuk Stop Darurat." },
  { "en": "Apa Itu Selector Switch Key?", "id": "Saklar Pilih Menggunakan Anak Kunci." },
  { "en": "Apa Itu Cam Switch?", "id": "Saklar Putar Mekanis Banyak Kontak." },
  { "en": "Apa Itu Limit Switch Roller?", "id": "Saklar Batas Dengan Roda Gulir." },
  { "en": "Apa Itu Micro Switch?", "id": "Saklar Kecil Sensitif Tekanan Ringan." },
  { "en": "Apa Itu Foot Switch?", "id": "Saklar Injak Operasi Kaki Operator." },
  { "en": "Apa Itu Float Switch?", "id": "Saklar Pelampung Level Air Tangki." },
  { "en": "Apa Itu Pressure Switch?", "id": "Saklar Aktif Berdasarkan Tekanan Fluida." },
  { "en": "Apa Itu Flow Switch?", "id": "Saklar Aktif Berdasarkan Aliran Air." },
  { "en": "Apa Itu Temperature Switch?", "id": "Saklar Aktif Berdasarkan Suhu Benda." },
  { "en": "Apa Itu Proximity Switch Inductive?", "id": "Sensor Deteksi Logam Tanpa Sentuh." },
  { "en": "Apa Itu Proximity Switch Capacitive?", "id": "Sensor Deteksi Benda Non Logam." },
  { "en": "Apa Itu Photoelectric Switch?", "id": "Sensor Deteksi Benda Menggunakan Cahaya." },
  { "en": "Apa Itu Fiber Optic Sensor?", "id": "Sensor Cahaya Menggunakan Serat Optik." },
  { "en": "Apa Itu Ultrasonic Sensor?", "id": "Sensor Jarak Menggunakan Gelombang Suara." },
  { "en": "Apa Itu Laser Distance Sensor?", "id": "Sensor Jarak Menggunakan Sinar Laser." },
  { "en": "Apa Itu Incremental Encoder?", "id": "Sensor Putaran Hasilkan Pulsa Digital." },
  { "en": "Apa Itu Absolute Encoder?", "id": "Sensor Putaran Hasilkan Kode Posisi." },
  { "en": "Apa Itu Thermocouple Sensor?", "id": "Sensor Suhu Dua Logam Berbeda." },
  { "en": "Apa Itu RTD Sensor PT100?", "id": "Sensor Suhu Platinum 100 Ohm." },
  { "en": "Apa Itu Thermistor NTC?", "id": "Sensor Suhu Nilai Turun Panas." },
  { "en": "Apa Itu Thermistor PTC?", "id": "Sensor Suhu Nilai Naik Panas." },
  { "en": "Apa Itu Load Cell Sensor?", "id": "Sensor Berat Jembatan Timbang Elektronik." },
  { "en": "Apa Itu Strain Gauge?", "id": "Sensor Regangan Material Akibat Gaya." },
  { "en": "Apa Itu LVDT Sensor?", "id": "Sensor Posisi Linear Trafo Diferensial." },
  { "en": "Apa Itu Accelerometer Sensor?", "id": "Sensor Percepatan Dan Getaran Mesin." },
  { "en": "Apa Itu Vibration Sensor?", "id": "Sensor Deteksi Getaran Motor Pompa." },
  { "en": "Apa Itu Tilt Sensor?", "id": "Sensor Kemiringan Sudut Benda." },
  { "en": "Apa Itu Gyroscope Sensor?", "id": "Sensor Kecepatan Sudut Putar Benda." },
  { "en": "Apa Itu Magnetic Reed Switch?", "id": "Saklar Kaca Aktif Medan Magnet." },
  { "en": "Apa Itu Hall Effect Sensor?", "id": "Sensor Medan Magnet Semikonduktor." },
  { "en": "Apa Itu Current Transformer Split?", "id": "Trafo Arus Inti Bisa Dibuka." },
  { "en": "Apa Itu Rogowski Coil?", "id": "Sensor Arus Fleksibel Tanpa Inti." },
  { "en": "Apa Itu Shunt Resistor?", "id": "Resistor Ukur Arus DC Besar." },
  { "en": "Apa Itu Voltage Transducer?", "id": "Pengubah Tegangan Tinggi Ke Sinyal." },
  { "en": "Apa Itu Current Transducer?", "id": "Pengubah Arus Besar Ke Sinyal." },
  { "en": "Apa Itu Power Transducer?", "id": "Pengubah Daya Watt Ke Sinyal." },
  { "en": "Apa Itu Frequency Transducer?", "id": "Pengubah Frekuensi Hz Ke Sinyal." },
  { "en": "Apa Itu Power Factor Transducer?", "id": "Pengubah Cos Phi Ke Sinyal." },
  { "en": "Apa Itu Signal Isolator?", "id": "Pemisah Galvanis Sinyal Masukan Keluaran." },
  { "en": "Apa Itu Signal Converter?", "id": "Pengubah Jenis Sinyal Analog Berbeda." },
  { "en": "Apa Itu Temperature Transmitter?", "id": "Pengirim Sinyal Suhu Jarak Jauh." },
  { "en": "Apa Itu Pressure Transmitter?", "id": "Pengirim Sinyal Tekanan Jarak Jauh." },
  { "en": "Apa Itu Level Transmitter?", "id": "Pengirim Sinyal Ketinggian Cairan." },
  { "en": "Apa Itu Flow Transmitter?", "id": "Pengirim Sinyal Aliran Fluida." },
  { "en": "Apa Itu Smart Transmitter?", "id": "Transmitter Digital Protokol HART." },
  { "en": "Apa Itu Hart Communicator?", "id": "Alat Setting Transmitter Protokol HART." },
  { "en": "Apa Itu Fieldbus Device?", "id": "Perangkat Komunikasi Data Digital Lapangan." },
  { "en": "Apa Itu Profibus DP?", "id": "Protokol Fieldbus Kecepatan Tinggi Siemens." },
  { "en": "Apa Itu Profibus PA?", "id": "Protokol Fieldbus Untuk Proses Instrumen." },
  { "en": "Apa Itu Modbus RTU?", "id": "Protokol Serial Standar Paling Umum." },
  { "en": "Apa Itu Modbus TCP?", "id": "Protokol Modbus Lewat Jaringan Ethernet." },
  { "en": "Apa Itu Ethernet IP?", "id": "Protokol Industri Lewat Jaringan Ethernet." },
  { "en": "Apa Itu DeviceNet?", "id": "Jaringan Perangkat Level Bawah Rockwell." },
  { "en": "Apa Itu ControlNet?", "id": "Jaringan Kontrol Real-Time Deterministik." },
  { "en": "Apa Itu AS-Interface?", "id": "Jaringan Sensor Aktuator Sederhana 2-Kabel." },
  { "en": "Apa Itu IO-Link?", "id": "Komunikasi Point-to-Point Sensor Cerdas." },
  { "en": "Apa Itu Protokol CANopen?", "id": "Protokol Komunikasi Lapangan Berbasis CAN." },
  { "en": "Apa Itu Protokol EtherCAT?", "id": "Ethernet Real Time Kecepatan Tinggi." },
  { "en": "Apa Itu Profinet IRT?", "id": "Profinet Isochronous Real Time." },
  { "en": "Apa Itu Foundation Fieldbus?", "id": "Protokol Digital Instrumen Proses." },
  { "en": "Apa Itu Wireless HART?", "id": "Protokol HART Tanpa Kabel." },
  { "en": "Apa Itu Standar ISA100?", "id": "Standar Wireless Otomasi Industri." },
  { "en": "Apa Itu Protokol Zigbee?", "id": "Protokol Wireless Jarak Pendek Hemat." },
  { "en": "Apa Itu Protokol LoRaWAN?", "id": "Protokol Wireless Jarak Jauh Hemat." },
  { "en": "Apa Itu Protokol OPC UA?", "id": "Standar Pertukaran Data Industri Modern." },
  { "en": "Apa Itu Protokol MQTT?", "id": "Protokol Pesan Ringan Untuk IoT." },
  { "en": "Apa Itu Gateway IoT?", "id": "Penghubung Sensor Ke Cloud Internet." },
  { "en": "Apa Itu Cloud Server?", "id": "Server Penyimpanan Data Di Internet." },
  { "en": "Apa Itu Big Data Analytics?", "id": "Analisis Data Besar Industri." },
  { "en": "Apa Itu Predictive Maintenance?", "id": "Perawatan Berdasarkan Prediksi Data Mesin." },
  { "en": "Apa Itu Preventive Maintenance?", "id": "Perawatan Berdasarkan Jadwal Waktu." },
  { "en": "Apa Itu Corrective Maintenance?", "id": "Perbaikan Setelah Terjadi Kerusakan." },
  { "en": "Apa Itu Run To Failure?", "id": "Operasi Sampai Mesin Rusak Total." },
  { "en": "Apa Itu Asset Management System?", "id": "Sistem Pengelolaan Aset Fisik Pabrik." },
  { "en": "Apa Itu CMMS Software?", "id": "Software Manajemen Perawatan Terkomputerisasi." },
  { "en": "Apa Itu OEE Calculation?", "id": "Perhitungan Efektivitas Peralatan Keseluruhan." },
  { "en": "Apa Itu Availability Rate?", "id": "Rasio Waktu Operasi Terhadap Jadwal." },
  { "en": "Apa Itu Performance Rate?", "id": "Rasio Kecepatan Aktual Terhadap Desain." },
  { "en": "Apa Itu Quality Rate?", "id": "Rasio Produk Bagus Terhadap Total." },
  { "en": "Apa Itu Six Sigma?", "id": "Metode Peningkatan Kualitas Proses Produksi." },
  { "en": "Apa Itu Lean Manufacturing?", "id": "Metode Produksi Minim Pemborosan." },
  { "en": "Apa Itu Kaizen?", "id": "Perbaikan Terus Menerus Berkelanjutan." },
  { "en": "Apa Itu 5S Methodology?", "id": "Metode Penataan Tempat Kerja Rapi." },
  { "en": "Apa Itu Poka Yoke?", "id": "Metode Anti Salah Dalam Proses." },
  { "en": "Apa Itu Root Cause Analysis?", "id": "Analisis Akar Penyebab Masalah." },
  { "en": "Apa Itu Fishbone Diagram?", "id": "Diagram Tulang Ikan Analisis Sebab." },
  { "en": "Apa Itu Pareto Chart?", "id": "Grafik Batang Analisis Prioritas Masalah." },
  { "en": "Apa Itu FMEA Analysis?", "id": "Analisis Mode Kegagalan Dan Dampak." },
  { "en": "Apa Itu Hazop Study?", "id": "Studi Bahaya Dan Operabilitas Proses." },
  { "en": "Apa Itu LOPA Analysis?", "id": "Analisis Lapisan Proteksi Keselamatan." },
  { "en": "Apa Itu SIL Assessment?", "id": "Penilaian Tingkat Integritas Keselamatan." },
  { "en": "Apa Itu SIS System?", "id": "Sistem Instrumen Keselamatan Terpadu." },
  { "en": "Apa Itu ESD System?", "id": "Sistem Pematian Darurat Proses." },
  { "en": "Apa Itu FGS System?", "id": "Sistem Deteksi Api Dan Gas." },
  { "en": "Apa Itu BMS Burner Management?", "id": "Sistem Manajemen Pembakaran Boiler." },
  { "en": "Apa Itu HIPPS System?", "id": "Sistem Proteksi Tekanan Tinggi Integritas." },
  { "en": "Apa Itu PSV Safety Valve?", "id": "Katup Pengaman Tekanan Mekanis." },
  { "en": "Apa Itu Rupture Disc?", "id": "Piringan Pecah Pelindung Tekanan Lebih." },
  { "en": "Apa Itu Breather Valve?", "id": "Katup Pernapasan Tangki Timbun." },
  { "en": "Apa Itu Flame Arrestor?", "id": "Penahan Rambatan Api Pipa Gas." },
  { "en": "Apa Itu Gas Detector?", "id": "Sensor Deteksi Kebocoran Gas." },
  { "en": "Apa Itu LEL Gas?", "id": "Batas Bawah Ledakan Gas." },
  { "en": "Apa Itu UEL Gas?", "id": "Batas Atas Ledakan Gas." },
  { "en": "Apa Itu PPM Gas?", "id": "Bagian Per Juta Konsentrasi Gas." },
  { "en": "Apa Itu Toxic Gas?", "id": "Gas Beracun Bagi Manusia." },
  { "en": "Apa Itu Combustible Gas?", "id": "Gas Mudah Terbakar." },
  { "en": "Apa Itu Inert Gas?", "id": "Gas Tidak Bereaksi Kimia." },
  { "en": "Apa Itu Nitrogen Purging?", "id": "Membersihkan Pipa Dengan Gas Nitrogen." },
  { "en": "Apa Itu Hydrotest Pipe?", "id": "Uji Tekanan Pipa Dengan Air." },
  { "en": "Apa Itu Pigging Pipe?", "id": "Pembersihan Pipa Menggunakan PIG." },
  { "en": "Apa Itu SCADA System?", "id": "Sistem Pengawas Dan Akuisisi Data." },
  { "en": "Apa Itu DCS System?", "id": "Sistem Kontrol Terdistribusi Proses." },
  { "en": "Apa Itu PLC System?", "id": "Kontroler Logika Terprogram Industri." },
  { "en": "Apa Itu PAC Controller?", "id": "Kontroler Otomasi Terprogram Canggih." },
  { "en": "Apa Itu Soft PLC?", "id": "Software PLC Pada Komputer PC." },
  { "en": "Apa Itu Industrial PC?", "id": "Komputer Standar Industri Tahan Banting." },
  { "en": "Apa Itu Touch Panel HMI?", "id": "Layar Sentuh Antarmuka Mesin." },
  { "en": "Apa Itu Industrial Ethernet?", "id": "Ethernet Standar Lingkungan Industri." },
  { "en": "Apa Itu Fiber Optic Cable?", "id": "Kabel Serat Kaca Transmisi Cahaya." },
  { "en": "Apa Itu RS485 Serial?", "id": "Standar Komunikasi Serial Industri." },
  { "en": "Apa Itu RS232 Serial?", "id": "Standar Komunikasi Serial Jarak Pendek." },
  { "en": "Apa Itu USB Interface?", "id": "Antarmuka Serial Universal Komputer." },
  { "en": "Apa Itu Terminator Resistor?", "id": "Resistor Ujung Jaringan RS485." },
  { "en": "Apa Itu Shielded Cable?", "id": "Kabel Dengan Lapisan Pelindung Noise." },
  { "en": "Apa Itu Twisted Pair Cable?", "id": "Kabel Pasangan Berpilin Kurangi Noise." },
  { "en": "Apa Itu Coaxial Cable?", "id": "Kabel Sumbu Tunggal Frekuensi Tinggi." },
  { "en": "Apa Itu BNC Connector?", "id": "Konektor Bayonet Kabel Coaxial." },
  { "en": "Apa Itu RJ45 Connector?", "id": "Konektor Standar Kabel Ethernet LAN." },
  { "en": "Apa Itu DB9 Connector?", "id": "Konektor Serial 9 Pin Standar." },
  { "en": "Apa Itu Terminal Block?", "id": "Blok Sambungan Kabel Panel." },
  { "en": "Apa Itu Cable Lug?", "id": "Sepatu Kabel Sambungan Baut." },
  { "en": "Apa Itu Cable Gland?", "id": "Pengikat Kabel Masuk Panel." },
  { "en": "Apa Itu Cable Tray?", "id": "Rak Penyangga Kabel Listrik." },
  { "en": "Apa Itu Cable Ladder?", "id": "Tangga Penyangga Kabel Besar." },
  { "en": "Apa Itu Conduit Pipe?", "id": "Pipa Pelindung Kabel Instalasi." },
  { "en": "Apa Itu Flexible Conduit?", "id": "Pipa Pelindung Kabel Bisa Tekuk." },
  { "en": "Apa Itu Wire Duct?", "id": "Jalur Kabel Berlubang Dalam Panel." },
  { "en": "Apa Itu Spiral Wrap?", "id": "Pelindung Kabel Spiral Plastik." },
  { "en": "Apa Itu Heat Shrink Tube?", "id": "Selongsong Kabel Susut Panas." },
  { "en": "Apa Itu Electrical Tape?", "id": "Isolasi Tipis Pembalut Sambungan Kabel." },
  { "en": "Apa Itu Self Amalgamating Tape?", "id": "Isolasi Karet Menyatu Sendiri." },
  { "en": "Apa Itu Cable Tie?", "id": "Pengikat Kabel Plastik Nilon." },
  { "en": "Apa Itu Label Wire?", "id": "Penanda Identitas Kabel Kontrol." },
  { "en": "Apa Itu Panel Enclosure?", "id": "Box Pelindung Komponen Listrik." },
  { "en": "Apa Itu Mounting Plate?", "id": "Plat Dasar Pasang Komponen Panel." },
  { "en": "Apa Itu DIN Rail?", "id": "Rel Standar Pasang MCB Terminal." },
  { "en": "Apa Itu Busbar Copper?", "id": "Batang Tembaga Penghantar Arus Besar." },
  { "en": "Apa Itu Busbar Insulator?", "id": "Isolator Penyangga Batang Busbar." },
  { "en": "Apa Itu Panel Fan?", "id": "Kipas Pendingin Udara Panel." },
  { "en": "Apa Itu Panel Filter?", "id": "Penyaring Debu Udara Masuk Panel." },
  { "en": "Apa Itu Panel Heater?", "id": "Pemanas Mencegah Embun Dalam Panel." },
  { "en": "Apa Itu Panel Thermostat?", "id": "Pengatur Suhu Otomatis Heater Fan." },
  { "en": "Apa Itu Panel Hygrostat?", "id": "Pengatur Kelembaban Otomatis Panel." },
  { "en": "Apa Itu Door Switch?", "id": "Saklar Pintu Lampu Panel Otomatis." },
  { "en": "Apa Itu Panel Lock?", "id": "Kunci Pintu Panel Listrik." },
  { "en": "Apa Itu Hinge Panel?", "id": "Engsel Pintu Panel Listrik." },
  { "en": "Apa Itu Arcing Contact Breaker?", "id": "Kontak Khusus Menahan Busur Api." },
  { "en": "Apa Itu Main Contact Breaker?", "id": "Kontak Utama Mengalirkan Arus Beban." },
  { "en": "Apa Itu Vacuum Interrupter Shield?", "id": "Pelindung Uap Logam Kondensasi Vakum." },
  { "en": "Apa Itu Bellows Vacuum Interrupter?", "id": "Bagian Fleksibel Gerak Kontak Vakum." },
  { "en": "Apa Itu SF6 Puffer Type?", "id": "Tipe Pemutus Semburan Gas Piston." },
  { "en": "Apa Itu SF6 Self Blast?", "id": "Tipe Pemutus Manfaatkan Tekanan Busur." },
  { "en": "Apa Itu Operating Rod Breaker?", "id": "Batang Isolator Penggerak Kontak Breaker." },
  { "en": "Apa Itu Grading Capacitor Breaker?", "id": "Kapasitor Pemerata Tegangan Antar Sela." },
  { "en": "Apa Itu Closing Resistor Breaker?", "id": "Resistor Peredam Tegangan Surja Tutup." },
  { "en": "Apa Itu Opening Resistor Breaker?", "id": "Resistor Peredam Tegangan Surja Buka." },
  { "en": "Apa Itu Gas Density Switch?", "id": "Saklar Deteksi Tekanan Gas Rendah." },
  { "en": "Apa Itu Spring Charge Indicator?", "id": "Penunjuk Status Energi Pegas Breaker." },
  { "en": "Apa Itu Breaker Operation Counter?", "id": "Penghitung Jumlah Operasi Buka Tutup." },
  { "en": "Apa Itu CT Secondary Terminal?", "id": "Terminal Keluaran Arus Sekunder CT." },
  { "en": "Apa Itu VT Secondary Terminal?", "id": "Terminal Keluaran Tegangan Sekunder VT." },
  { "en": "Apa Itu Marshalling Box?", "id": "Kotak Terminal Kabel Kontrol Lapangan." },
  { "en": "Apa Itu Bay Control Unit?", "id": "Unit Kontrol Lokal Satu Bay." },
  { "en": "Apa Itu Local Remote Switch?", "id": "Saklar Pilih Lokasi Kendali Operasi." },
  { "en": "Apa Itu Emergency Trip Button?", "id": "Tombol Pemutus Darurat Di Panel." },
  { "en": "Apa Itu Mimic Bus Panel?", "id": "Diagram Garis Tunggal Di Panel." },
  { "en": "Apa Itu Test Switch Block?", "id": "Blok Terminal Uji Relay Proteksi." },
  { "en": "Apa Itu Combiflex System?", "id": "Sistem Rakitan Relay Modular ABB." },
  { "en": "Apa Itu Drawout Relay Case?", "id": "Casing Relay Bisa Ditarik Keluar." },
  { "en": "Apa Itu Trip Matrix Logic?", "id": "Logika Pemetaan Sinyal Trip Relay." },
  { "en": "Apa Itu Fault Record Analysis?", "id": "Analisis Data Rekaman Gangguan Listrik." },
  { "en": "Apa Itu Redundant Power Supply?", "id": "Dua Sumber Daya Cadangan Alat." },
  { "en": "Apa Itu DC System Ground?", "id": "Sistem Pentanahan Negatif Baterai DC." },
  { "en": "Apa Itu Battery Earth Fault?", "id": "Gangguan Tanah Pada Sistem DC." },
  { "en": "Apa Itu Battery Charger Float?", "id": "Tegangan Jaga Baterai Tetap Penuh." },
  { "en": "Apa Itu Battery Charger Boost?", "id": "Tegangan Isi Cepat Baterai Kosong." },
  { "en": "Apa Itu Battery Discharge Test?", "id": "Uji Kapasitas Buang Muatan Baterai." },
  { "en": "Apa Itu Battery Load Bank?", "id": "Beban Buatan Uji Kapasitas Baterai." },
  { "en": "Apa Itu Battery Cell Impedance?", "id": "Impedansi Internal Satu Sel Baterai." },
  { "en": "Apa Itu Electrolyte Specific Gravity?", "id": "Berat Jenis Cairan Asam Baterai." },
  { "en": "Apa Itu Battery Room Ventilation?", "id": "Sirkulasi Udara Buang Gas Hidrogen." },
  { "en": "Apa Itu Eye Wash Station?", "id": "Pembilas Mata Darurat Kena Asam." },
  { "en": "Apa Itu Spill Containment Kit?", "id": "Alat Penanganan Tumpahan Bahan Kimia." },
  { "en": "Apa Itu Fire Stop Seal?", "id": "Penutup Lubang Kabel Tahan Api." },
  { "en": "Apa Itu Raised Floor System?", "id": "Lantai Panggung Ruang Kontrol Server." },
  { "en": "Apa Itu Precision Air Conditioning?", "id": "AC Presisi Suhu Kelembaban Ruang." },
  { "en": "Apa Itu VESDA System?", "id": "Detektor Asap Aspirasi Sangat Dini." },
  { "en": "Apa Itu FM200 Fire Suppression?", "id": "Gas Pemadam Api Ruang Server." },
  { "en": "Apa Itu Inergen Fire Suppression?", "id": "Gas Campuran Pemadam Api Bersih." },
  { "en": "Apa Itu Gate Turn-Off Thyristor?", "id": "Thyristor Bisa Dimatikan Lewat Gate." },
  { "en": "Apa Itu IGCT Thyristor?", "id": "Thyristor Komutasi Gerbang Terintegrasi." },
  { "en": "Apa Itu MOS Controlled Thyristor?", "id": "Thyristor Dikontrol Oleh Sinyal MOSFET." },
  { "en": "Apa Itu Static Induction Thyristor?", "id": "Thyristor Induksi Statis Kecepatan Tinggi." },
  { "en": "Apa Itu Power MOSFET?", "id": "Transistor Efek Medan Daya Tinggi." },
  { "en": "Apa Itu Reverse Blocking IGBT?", "id": "IGBT Menahan Tegangan Balik." },
  { "en": "Apa Itu Reverse Conducting IGBT?", "id": "IGBT Dengan Dioda Anti Paralel." },
  { "en": "Apa Itu Intelligent Power Module?", "id": "Modul Daya Dengan Driver Terintegrasi." },
  { "en": "Apa Itu Heat Pipe Cooling?", "id": "Pendingin Pipa Kalor Fase Uap." },
  { "en": "Apa Itu Liquid Cold Plate?", "id": "Plat Pendingin Cair Modul Daya." },
  { "en": "Apa Itu Phase Control Thyristor?", "id": "Thyristor Untuk Penyearah Terkendali." },
  { "en": "Apa Itu Inverter Grade Thyristor?", "id": "Thyristor Cepat Untuk Aplikasi Inverter." },
  { "en": "Apa Itu Snubber Capacitor?", "id": "Kapasitor Peredam Lonjakan Tegangan Saklar." },
  { "en": "Apa Itu Snubber Resistor?", "id": "Resistor Peredam Osilasi Rangkaian Snubber." },
  { "en": "Apa Itu Crowbar Circuit?", "id": "Rangkaian Pelindung Tegangan Lebih DC." },
  { "en": "Apa Itu DC Link Capacitor?", "id": "Kapasitor Penyimpan Energi Bus DC." },
  { "en": "Apa Itu Busbar Laminated?", "id": "Busbar Lapis Tipis Induktansi Rendah." },
  { "en": "Apa Itu Current Source Inverter?", "id": "Inverter Sumber Arus Konstan." },
  { "en": "Apa Itu Voltage Source Inverter?", "id": "Inverter Sumber Tegangan Konstan." },
  { "en": "Apa Itu Load Commutated Inverter?", "id": "Inverter Komutasi Oleh Beban Motor." },
  { "en": "Apa Itu Flying Capacitor Inverter?", "id": "Inverter Multilevel Kapasitor Mengambang." },
  { "en": "Apa Itu Diode Clamped Inverter?", "id": "Inverter Multilevel Dioda Penjepit." },
  { "en": "Apa Itu Cascaded H-Bridge?", "id": "Inverter Multilevel Jembatan Seri." },
  { "en": "Apa Itu Modular Multilevel Converter?", "id": "Konverter HVDC Modul Setengah Jembatan." },
  { "en": "Apa Itu Circulating Current Suppression?", "id": "Menekan Arus Sirkulasi Antar Fasa." },
  { "en": "Apa Itu Common Mode Voltage?", "id": "Tegangan Titik Netral Terhadap Tanah." },
  { "en": "Apa Itu Shaft Voltage Bearing?", "id": "Tegangan Poros Merusak Bantalan Motor." },
  { "en": "Apa Itu Bearing Current Protection?", "id": "Proteksi Arus Bantalan Motor VFD." },
  { "en": "Apa Itu dV/dt Filter?", "id": "Filter Laju Kenaikan Tegangan Output." },
  { "en": "Apa Itu Sine Wave Filter?", "id": "Filter Gelombang Sinus Murni Output." },
  { "en": "Apa Itu Active Front End?", "id": "Penyearah Aktif Dua Arah Aliran." },
  { "en": "Apa Itu Matrix Converter?", "id": "Konverter AC-AC Langsung Tanpa DC." },
  { "en": "Apa Itu Cycloconverter?", "id": "Pengubah Frekuensi Langsung Frekuensi Rendah." },
  { "en": "Apa Itu Soft Starter Motor?", "id": "Pengasut Motor Tegangan Bertahap." },
  { "en": "Apa Itu Torque Control Mode?", "id": "Mode Pengaturan Torsi Motor Konstan." },
  { "en": "Apa Itu Speed Control Mode?", "id": "Mode Pengaturan Kecepatan Motor Konstan." },
  { "en": "Apa Itu Position Control Mode?", "id": "Mode Pengaturan Posisi Sudut Motor." },
  { "en": "Apa Itu Field Oriented Control?", "id": "Kontrol Vektor Fluks Dan Torsi." },
  { "en": "Apa Itu Direct Torque Control?", "id": "Kontrol Torsi Langsung Tanpa Modulator." },
  { "en": "Apa Itu Sensorless Vector Control?", "id": "Kontrol Vektor Tanpa Sensor Kecepatan." },
  { "en": "Apa Itu Encoder Feedback?", "id": "Umpan Balik Posisi Dari Encoder." },
  { "en": "Apa Itu Resolver Feedback?", "id": "Umpan Balik Posisi Dari Resolver." },
  { "en": "Apa Itu Hall Sensor Feedback?", "id": "Umpan Balik Posisi Rotor Magnet." },
  { "en": "Apa Itu Regenerative Braking?", "id": "Pengereman Mengembalikan Daya Ke Jala." },
  { "en": "Apa Itu Dynamic Braking?", "id": "Pengereman Membuang Daya Di Resistor." },
  { "en": "Apa Itu DC Injection Braking?", "id": "Pengereman Menyuntik Arus DC Stator." },
  { "en": "Apa Itu Flux Braking?", "id": "Pengereman Meningkatkan Fluks Motor." },
  { "en": "Apa Itu Slip Compensation?", "id": "Kompensasi Kecepatan Saat Beban Naik." },
  { "en": "Apa Itu V/f Curve Setting?", "id": "Pengaturan Kurva Tegangan Frekuensi." },
  { "en": "Apa Itu Carrier Frequency VFD?", "id": "Frekuensi Switching PWM Inverter." },
  { "en": "Apa Itu Dead Time Compensation?", "id": "Kompensasi Waktu Mati Saklar Inverter." },
  { "en": "Apa Itu Thermal Model Protection?", "id": "Proteksi Panas Motor Berbasis Model." },
  { "en": "Apa Itu Stall Protection Motor?", "id": "Proteksi Motor Macet Tidak Berputar." },
  { "en": "Apa Itu Underload Protection Motor?", "id": "Proteksi Beban Hilang Pompa Kosong." },
  { "en": "Apa Itu Flying Start Function?", "id": "Start Motor Yang Sedang Berputar." },
  { "en": "Apa Itu Auto Tuning Function?", "id": "Identifikasi Parameter Motor Otomatis." },
  { "en": "Apa Itu Parameter Copy Function?", "id": "Menyalin Setting Antar Drive." },
  { "en": "Apa Itu Keypad HMI Drive?", "id": "Tombol Layar Antarmuka Drive." },
  { "en": "Apa Itu Potentiometer Speed Ref?", "id": "Referensi Kecepatan Dari Potensio Putar." },
  { "en": "Apa Itu Safe Torque Off?", "id": "Fungsi Keamanan Memutus Torsi Motor." },
  { "en": "Apa Itu EMC Filter Drive?", "id": "Filter Elektromagnetik Internal Drive." },
  { "en": "Apa Itu DC Choke Drive?", "id": "Induktor Perata Arus Bus DC." },
  { "en": "Apa Itu Line Reactor Drive?", "id": "Induktor Sisi Masukan Suplai AC." },
  { "en": "Apa Itu Output Reactor Drive?", "id": "Induktor Sisi Keluaran Ke Motor." },
  { "en": "Apa Itu Shielded Motor Cable?", "id": "Kabel Motor Berpelindung Ground." },
  { "en": "Apa Itu Derating Altitude VFD?", "id": "Penurunan Daya Di Ketinggian." },
  { "en": "Apa Itu NEMA 4X Enclosure?", "id": "Pelindung Tahan Air Dan Korosi." },
  { "en": "Apa Itu First Pole To Clear Factor?", "id": "Faktor Tegangan Lebih Saat Fasa Putus." },
  { "en": "Apa Itu Out Of Phase Switching?", "id": "Menutup Breaker Saat Fasa Tidak Sinkron." },
  { "en": "Apa Itu Capacitive Current Switching?", "id": "Memutus Arus Kapasitor Bank Atau Kabel." },
  { "en": "Apa Itu Inductive Current Switching?", "id": "Memutus Arus Reaktor Atau Trafo Beban Nol." },
  { "en": "Apa Itu Current Chopping Phenomenon?", "id": "Arus Putus Sebelum Titik Nol Alami." },
  { "en": "Apa Itu Reignitiion Voltage?", "id": "Busur Api Menyala Kembali Setelah Padam." },
  { "en": "Apa Itu Restrike Voltage?", "id": "Reignition Terjadi Setelah seperempat Siklus." },
  { "en": "Apa Itu Transient Recovery Voltage? (TRV)", "id": "Tegangan Transien Pada Kontak Saat Buka." },
  { "en": "Apa Itu Rate of Rise of TRV?", "id": "Kecepatan Kenaikan Tegangan Pulih Transien." },
  { "en": "Apa Itu Kilometric Fault?", "id": "Gangguan Jarak Pendek Dari Gardu Induk." },
  { "en": "Apa Itu Short Line Fault?", "id": "Gangguan Pada Kabel Dekat Terminal Breaker." },
  { "en": "Apa Itu Terminal Fault?", "id": "Gangguan Tepat Di Terminal Breaker." },
  { "en": "Apa Itu Synthetic Testing Breaker?", "id": "Uji Breaker Sumber Arus Tegangan Terpisah." },
  { "en": "Apa Itu Unit Testing Breaker?", "id": "Uji Per Kutub Atau Per Ruang." },
  { "en": "Apa Itu Mechanical Endurance Test?", "id": "Uji Ketahanan Operasi Mekanis Berulang." },
  { "en": "Apa Itu Electrical Endurance Test?", "id": "Uji Ketahanan Kontak Terhadap Arus Busur." },
  { "en": "Apa Itu Temperature Rise Test?", "id": "Uji Pemanasan Saat Dialiri Arus Nominal." },
  { "en": "Apa Itu Short Time Withstand Current?", "id": "Arus Kuat Tahan Selama Satu Detik." },
  { "en": "Apa Itu Peak Withstand Current?", "id": "Arus Puncak Tahan Gaya Mekanis." },
  { "en": "Apa Itu Ingress Protection IP54?", "id": "Tahan Debu Dan Cipratan Air." },
  { "en": "Apa Itu Ingress Protection IP65?", "id": "Tahan Debu Dan Semprotan Air." },
  { "en": "Apa Itu Seismic Withstand Capability?", "id": "Ketahanan Peralatan Terhadap Guncangan Gempa." },
  { "en": "Apa Itu Creepage Distance Ratio?", "id": "Jarak Rambat Spesifik Per Kilovolt." },
  { "en": "Apa Itu Pollution Level I?", "id": "Tingkat Polusi Ringan (Light)." },
  { "en": "Apa Itu Pollution Level IV?", "id": "Tingkat Polusi Sangat Berat (Very Heavy)." },
  { "en": "Apa Itu Unified Specific Creepage Distance?", "id": "Standar Baru Jarak Rambat IEC 60815." },
  { "en": "Apa Itu RTV Silicone Coating?", "id": "Pelapis Isolator Keramik Anti Polusi." },
  { "en": "Apa Itu Hydrophobicity Transfer?", "id": "Sifat Tolak Air Pindah Ke Debu." },
  { "en": "Apa Itu Wettability Class?", "id": "Kelas Kemampuan Basah Permukaan Isolator." },
  { "en": "Apa Itu Equivalent Salt Deposit Density?", "id": "Ukuran Kepadatan Garam Pada Isolator." },
  { "en": "Apa Itu Non-Soluble Deposit Density?", "id": "Ukuran Kepadatan Debu Tak Larut." },
  { "en": "Apa Itu Insulator Glaze Damage?", "id": "Kerusakan Lapisan Kaca Isolator Keramik." },
  { "en": "Apa Itu Cement Growth?", "id": "Pemuaian Semen Memecahkan Porselen Isolator." },
  { "en": "Apa Itu Pin Corrosion?", "id": "Karat Pada Besi Pemegang Isolator." },
  { "en": "Apa Itu Zinc Sleeve Protection?", "id": "Pelindung Pin Isolator Dari Korosi." },
  { "en": "Apa Itu Grading Ring Design?", "id": "Cincin Perata Distribusi Tegangan Isolator." },
  { "en": "Apa Itu Corona Ring Function?", "id": "Mencegah Pelepasan Korona Ujung Hardware." },
  { "en": "Apa Itu Composite Insulator Aging?", "id": "Penuaan Isolator Polimer Akibat UV." },
  { "en": "Apa Itu Brittle Fracture?", "id": "Patah Getas Batang Fiber Isolator." },
  { "en": "Apa Itu Tracking And Erosion Test?", "id": "Uji Tahan Jejak Listrik Dan Kikisan." },
  { "en": "Apa Itu Impulse Puncture Test?", "id": "Uji Tembus Badan Isolator Tegangan Petir." },
  { "en": "Apa Itu Thermal Mechanical Performance?", "id": "Uji Siklus Panas Dan Beban Mekanis." },
  { "en": "Apa Itu Locking Key Check?", "id": "Pemeriksaan Kunci Pasak Isolator Gantung." },
  { "en": "Apa Itu Live Line Washing?", "id": "Cuci Isolator Saat Bertegangan." },
  { "en": "Apa Itu Helicopter Washing?", "id": "Cuci Isolator Menggunakan Semprotan Helikopter." },
  { "en": "Apa Itu Dry Ice Blasting?", "id": "Membersihkan Isolator Dengan Es Kering." },
  { "en": "Apa Itu Ultrasonic Inspection?", "id": "Deteksi Retak Atau Bocor Suara." },
  { "en": "Apa Itu UV Camera Inspection?", "id": "Deteksi Korona Visual Kamera Ultraviolet." },
  { "en": "Apa Itu Resistance Grounded System?", "id": "Netral Ditanahkan Lewat Resistor." },
  { "en": "Apa Itu Reactance Grounded System?", "id": "Netral Ditanahkan Lewat Reaktor." },
  { "en": "Apa Itu Resonant Grounded System?", "id": "Netral Ditanahkan Lewat Petersen Coil." },
  { "en": "Apa Itu Ungrounded System?", "id": "Sistem Tanpa Hubungan Netral Tanah." },
  { "en": "Apa Itu Solidly Grounded System?", "id": "Netral Dihubungkan Langsung Ke Tanah." },
  { "en": "Apa Keuntungan Solid Grounding?", "id": "Mencegah Tegangan Lebih Saat Gangguan." },
  { "en": "Apa Keuntungan Resistance Grounding?", "id": "Membatasi Kerusakan Arus Gangguan." },
  { "en": "Apa Keuntungan Ungrounded System?", "id": "Bisa Operasi Saat Satu Fasa Tanah." },
  { "en": "Apa Bahaya Ungrounded System?", "id": "Tegangan Lebih Transien (Arcing Ground)." },
  { "en": "Apa Itu Coefficient of Earthing?", "id": "Rasio Tegangan Sehat Saat Gangguan." },
  { "en": "Apa Itu Effectively Grounded?", "id": "Koefisien Pentanahan Kurang Dari 80%." },
  { "en": "Apa Itu Non-Effectively Grounded?", "id": "Koefisien Pentanahan Lebih Dari 80%." },
  { "en": "Apa Itu Zigzag Grounding Transformer?", "id": "Trafo Pembuat Titik Netral Buatan." },
  { "en": "Apa Itu Open Delta VT Grounding?", "id": "Deteksi Gangguan Tanah Sistem Ungrounded." },
  { "en": "Apa Itu Ground Fault Neutralizer?", "id": "Nama Lain Petersen Coil." },
  { "en": "Apa Itu Arc Suppression Coil?", "id": "Koil Pemadam Busur Api Gangguan." },
  { "en": "Apa Itu Tuning Petersen Coil?", "id": "Menyamakan Arus Induktif Dan Kapasitif." },
  { "en": "Apa Itu Residual Current Compensation?", "id": "Kompensasi Sisa Arus Aktif Gangguan." },
  { "en": "Apa Itu Wattmetric Protection?", "id": "Proteksi Tanah Berbasis Daya Aktif." },
  { "en": "Apa Itu Admittance Protection?", "id": "Proteksi Tanah Berbasis Nilai Admitansi." },
  { "en": "Apa Itu Cross Country Fault?", "id": "Dua Gangguan Tanah Lokasi Berbeda." },
  { "en": "Apa Itu High Resistance Grounding? (HRG)", "id": "Arus Gangguan Dibatasi Sangat Kecil." },
  { "en": "Apa Itu Low Resistance Grounding? (LRG)", "id": "Arus Gangguan Dibatasi Sedang (400A)." },
  { "en": "Apa Itu Grounding Resistor Rating?", "id": "Batas Waktu Dan Arus Resistor." },
  { "en": "Apa Itu Step Voltage Hazard?", "id": "Bahaya Tegangan Antara Dua Kaki." },
  { "en": "Apa Itu Touch Voltage Hazard?", "id": "Bahaya Tegangan Sentuh Tangan Kaki." },
  { "en": "Apa Itu Ground Potential Rise? (GPR)", "id": "Kenaikan Potensial Tanah Gardu." },
  { "en": "Apa Itu Transferred Potential?", "id": "Tegangan Tanah Pindah Lewat Kabel." },
  { "en": "Apa Itu Soil Resistivity Rho?", "id": "Tahanan Jenis Tanah (Ohm-meter)." },
  { "en": "Apa Itu Schlumberger Method?", "id": "Variasi Metode Ukur Tahanan Tanah." },
  { "en": "Apa Itu Fall of Potential?", "id": "Metode Tiga Titik Ukur Grounding." },
  { "en": "Apa Itu 62 Percent Method?", "id": "Lokasi Pasak Potensial Paling Akurat." },
  { "en": "Apa Itu Slope Method?", "id": "Metode Ukur Grounding Lahan Sempit." },
  { "en": "Apa Itu Clamp-on Ground Tester?", "id": "Ukur Grounding Tanpa Lepas Kabel." },
  { "en": "Apa Itu Earth Return Path?", "id": "Jalur Arus Balik Melalui Tanah." },
  { "en": "Apa Itu Counterpoise Wire?", "id": "Kawat Tanah Paralel Transmisi." },
  { "en": "Apa Itu Grounding Grid Design?", "id": "Perancangan Jaring Kawat Tembaga." },
  { "en": "Apa Itu Soil Treatment Material?", "id": "Bahan Kimia Penurun Tahanan Tanah." },
  { "en": "Apa Itu Bentonite Clay?", "id": "Lempung Penahan Air Sekitar Elektroda." },
  { "en": "Apa Itu Conductive Cement?", "id": "Semen Konduktif Pelapis Elektroda." },
  { "en": "Apa Itu Chemical Ground Rod?", "id": "Elektroda Pipa Berisi Garam Mineral." },
  { "en": "Apa Itu Ufer Ground?", "id": "Pentanahan Memanfaatkan Besi Beton Pondasi." },
  { "en": "Apa Itu Exothermic Welding?", "id": "Las Kimia Tembaga Sambungan Grounding." },
  { "en": "Apa Itu Compression Connector?", "id": "Konektor Jepit Mekanis Kabel Grounding." },
  { "en": "Apa Itu Bimetal Washer?", "id": "Ring Pemisah Logam Beda Potensial." },
  { "en": "Apa Itu Galvanic Corrosion?", "id": "Korosi Akibat Kontak Dua Logam." },
  { "en": "Apa Itu Bolted Joint Torque?", "id": "Torsi Baut Sesuai Standar Pabrik." },
  { "en": "Apa Itu Contact Resistance Limit?", "id": "Batas Maksimum Tahanan Kontak Sambungan." },
  { "en": "Apa Itu Joint Compound?", "id": "Senyawa Pencegah Oksidasi Sambungan Aluminium." },
  { "en": "Apa Itu Voltage Unbalance NEMA?", "id": "Standar Ketidakseimbangan Tegangan Motor NEMA." },
  { "en": "Apa Itu Triplen Harmonics Sequence?", "id": "Harmonisa Kelipatan Tiga Urutan Nol." },
  { "en": "Apa Itu Harmonic Derating Transformer?", "id": "Penurunan Daya Trafo Akibat Harmonisa." },
  { "en": "Apa Itu K-Factor 13 Application?", "id": "Trafo Untuk Beban Komputer Server." },
  { "en": "Apa Itu K-Factor 20 Application?", "id": "Trafo Untuk Beban Data Center." },
  { "en": "Apa Itu Passive Filter Tuning?", "id": "Penyetelan Frekuensi Resonansi Filter Pasif." },
  { "en": "Apa Itu Active Filter Bandwidth?", "id": "Rentang Frekuensi Kerja Filter Aktif." },
  { "en": "Apa Itu Battery Charger Rectifier?", "id": "Penyearah Pengisi Baterai Gardu Induk." },
  { "en": "Apa Itu Dropper Diode Function?", "id": "Menurunkan Tegangan Beban DC Sensitif." },
  { "en": "Apa Itu DC Earth Fault?", "id": "Deteksi Kebocoran Arus Sistem DC." },
  { "en": "Apa Itu Battery Capacity Test?", "id": "Uji Kemampuan Baterai Suplai Beban." },
  { "en": "Apa Itu Discharge Rate C10?", "id": "Laju Pengosongan Baterai Sepuluh Jam." },
  { "en": "Apa Itu Boost Charge Voltage?", "id": "Tegangan Pengisian Cepat Baterai Kosong." },
  { "en": "Apa Itu Float Charge Voltage?", "id": "Tegangan Jaga Kondisi Baterai Penuh." },
  { "en": "Apa Itu Conductor Creep?", "id": "Pemanjangan Permanen Kabel Seiring Waktu." },
  { "en": "Apa Itu Sag Tension Calculation?", "id": "Perhitungan Lendutan Dan Tegangan Tarik." },
  { "en": "Apa Itu Ruling Span Design?", "id": "Jarak Bentang Rata-Rata Desain Jalur." },
  { "en": "Apa Itu Wind Loading Span?", "id": "Panjang Kabel Terpaan Angin Samping." },
  { "en": "Apa Itu Weight Span Tower?", "id": "Berat Kabel Ditahan Satu Tower." },
  { "en": "Apa Itu Uplift Force Insulator?", "id": "Gaya Angkat Kabel Pada Isolator." },
  { "en": "Apa Itu Stockbridge Damper Placement?", "id": "Lokasi Pasang Peredam Getaran Kabel." },
  { "en": "Apa Itu Spacer Damper Function?", "id": "Menjaga Jarak Kabel Dan Meredam." },
  { "en": "Apa Itu Relay Pickup Setting?", "id": "Nilai Arus Mulai Relay Bekerja." },
  { "en": "Apa Itu Time Dial Setting?", "id": "Pengali Waktu Operasi Kurva Relay." },
  { "en": "Apa Itu Instantaneous Trip Element?", "id": "Elemen Trip Tanpa Penundaan Waktu." },
  { "en": "Apa Itu Inverse Time Element?", "id": "Waktu Trip Berbanding Terbalik Arus." },
  { "en": "Apa Itu Directional Element Polarization?", "id": "Referensi Arah Tegangan Atau Arus." },
  { "en": "Apa Itu Distance Relay Zone 1?", "id": "Zona Proteksi Instan Tanpa Tunda." },
  { "en": "Apa Itu Distance Relay Zone 2?", "id": "Zona Proteksi Cadangan Ujung Saluran." },
  { "en": "Apa Itu Distance Relay Zone 3?", "id": "Zona Proteksi Cadangan Jarak Jauh." },
  { "en": "Apa Itu Power Swing Blocking?", "id": "Mencegah Trip Saat Ayunan Daya." },
  { "en": "Apa Itu Switch Onto Fault?", "id": "Trip Seketika Saat Menutup Breaker." },
  { "en": "Apa Itu Impulse Voltage Generator?", "id": "Pembangkit Tegangan Surja Petir Buatan." },
  { "en": "Apa Itu Wavefront Time T1?", "id": "Waktu Naik Gelombang Impuls Petir." },
  { "en": "Apa Itu Wavetail Time T2?", "id": "Waktu Turun Gelombang Impuls Petir." },
  { "en": "Apa Itu Standard Impulse Wave?", "id": "Gelombang Standar Satu Koma Dua." },
  { "en": "Apa Itu Sphere Gap Measurement?", "id": "Pengukuran Tegangan Puncak Sela Bola." },
  { "en": "Apa Itu Dividing Capacitor?", "id": "Kapasitor Pembagi Tegangan Tinggi Ukur." },
  { "en": "Apa Itu Partial Discharge Pattern?", "id": "Pola Grafik Fasa Peluahan Listrik." },
  { "en": "Apa Itu Transformer Vector Group?", "id": "Kode Hubungan Belitan Tiga Fasa." },
  { "en": "Apa Itu Dyn11 Connection?", "id": "Delta Bintang Netral Jam Sebelas." },
  { "en": "Apa Itu YNd1 Connection?", "id": "Bintang Netral Delta Jam Satu." },
  { "en": "Apa Itu Zigzag Transformer App?", "id": "Trafo Pembuat Titik Netral Buatan." },
  { "en": "Apa Itu Tertiary Winding Function?", "id": "Lilitan Ketiga Suplai Beban Sendiri." },
  { "en": "Apa Itu Scott Connection Trafo?", "id": "Trafo Pengubah Tiga Ke Dua." },
  { "en": "Apa Itu Open Delta Connection?", "id": "Hubungan Dua Trafo Tiga Fasa." },
  { "en": "Apa Itu Motor Slip Speed?", "id": "Selisih Kecepatan Sinkron Dan Rotor." },
  { "en": "Apa Itu Pull Out Torque?", "id": "Torsi Maksimum Sebelum Motor Berhenti." },
  { "en": "Apa Itu Locked Rotor Torque?", "id": "Torsi Saat Motor Mulai Berputar." },
  { "en": "Apa Itu VFD Carrier Frequency?", "id": "Frekuensi Switching Transistor Output Inverter." },
  { "en": "Apa Itu V/Hz Control Mode?", "id": "Mode Kontrol Tegangan Frekuensi Konstan." },
  { "en": "Apa Itu Vector Control Mode?", "id": "Mode Kontrol Torsi Dan Fluks." },
  { "en": "Apa Itu Regenerative Braking VFD?", "id": "Mengembalikan Energi Pengereman Ke Jaringan." },
  { "en": "Apa Itu Dynamic Braking Resistor?", "id": "Membuang Energi Rem Menjadi Panas." },
  { "en": "Apa Itu Surge Arrester Class?", "id": "Klasifikasi Kemampuan Energi Buang Arrester." },
  { "en": "Apa Itu Temporary Overvoltage Capability?", "id": "Kemampuan Tahan Tegangan Lebih Sesaat." },
  { "en": "Apa Itu Ground Lead Disconnector?", "id": "Pemisah Kabel Tanah Arrester Rusak." },
  { "en": "Apa Itu Surge Counter Monitor?", "id": "Alat Hitung Jumlah Kerja Arrester." },
  { "en": "Apa Itu Transformer Oil Breakdown?", "id": "Tegangan Tembus Dielektrik Minyak Isolasi." },
  { "en": "Apa Itu Water Content Oil?", "id": "Kadar Air Dalam Minyak Trafo." },
  { "en": "Apa Itu Acidity Number Oil?", "id": "Nilai Keasaman Minyak Isolasi Trafo." },
  { "en": "Apa Itu Buchholz Relay Trip?", "id": "Proteksi Gas Dan Tekanan Minyak." },
  { "en": "Apa Itu Pressure Relief Valve?", "id": "Katup Buang Tekanan Lebih Tangki." },
  { "en": "Apa Itu Silica Gel Breather?", "id": "Penyerap Kelembaban Udara Pernapasan Trafo." },
  { "en": "Apa Itu Tap Changer Mechanism?", "id": "Mekanisme Pengubah Rasio Belitan Trafo." },
  { "en": "Apa Itu On Load Tap Changer?", "id": "Ubah Tap Saat Trafo Berbeban." },
  { "en": "Apa Itu Off Circuit Tap Changer?", "id": "Ubah Tap Saat Trafo Mati." },
  { "en": "Apa Itu Current Transformer Saturation?", "id": "Kondisi Inti Besi CT Jenuh." },
  { "en": "Apa Itu CT Accuracy Class?", "id": "Kelas Ketelitian Pengukuran Trafo Arus." },
  { "en": "Apa Itu CT Burden Rating?", "id": "Beban Impedansi Maksimum Rangkaian Sekunder." },
  { "en": "Apa Itu Potential Transformer Ratio?", "id": "Perbandingan Tegangan Primer Dan Sekunder." },
  { "en": "Apa Itu Voltage Transformer Burden?", "id": "Beban Impedansi Rangkaian Sekunder VT." },
  { "en": "Apa Itu Open Delta VT?", "id": "Rangkaian Ukur Tegangan Urutan Nol." },
  { "en": "Apa Itu Ferroresonance In VT?", "id": "Osilasi Resonansi Inti Besi VT." },
  { "en": "Apa Itu Damping Resistor VT?", "id": "Peredam Osilasi Ferroresonansi Trafo Tegangan." },
  { "en": "Apa Itu Circuit Breaker Timing?", "id": "Waktu Buka Tutup Kontak Breaker." },
  { "en": "Apa Itu Contact Resistance Breaker?", "id": "Nilai Tahanan Kontak Utama Breaker." },
  { "en": "Apa Itu SF6 Gas Pressure?", "id": "Tekanan Gas Isolasi Dalam Breaker." },
  { "en": "Apa Itu Vacuum Interrupter Test?", "id": "Uji Tahan Tegangan Botol Vakum." },
  { "en": "Apa Itu Breaker Trip Coil?", "id": "Kumparan Pembuka Kontak Circuit Breaker." },
  { "en": "Apa Itu Breaker Close Coil?", "id": "Kumparan Penutup Kontak Circuit Breaker." },
  { "en": "Apa Itu Spring Charge Motor?", "id": "Motor Pengisi Pegas Mekanik Breaker." },
  { "en": "Apa Itu Anti Pumping Relay?", "id": "Mencegah Operasi Tutup Buka Berulang." },
  { "en": "Apa Itu Lockout Relay Function?", "id": "Mengunci Operasi Setelah Gangguan Berat." },
  { "en": "Apa Itu Busbar Differential Protection?", "id": "Proteksi Hubung Singkat Rel Daya." },
  { "en": "Apa Itu Line Differential Protection?", "id": "Proteksi Kabel Menggunakan Serat Optik." },
  { "en": "Apa Itu Transformer Differential Protection?", "id": "Proteksi Hubung Singkat Internal Trafo." },
  { "en": "Apa Itu Generator Differential Protection?", "id": "Proteksi Hubung Singkat Internal Stator." },
  { "en": "Apa Itu Split Phase Protection?", "id": "Proteksi Diferensial Antar Belitan Fasa." },
  { "en": "Apa Itu Out Of Step Blocking?", "id": "Blokir Trip Saat Ayunan Daya." },
  { "en": "Apa Itu Over Excitation Protection?", "id": "Mencegah Panas Berlebih Lilitan Rotor." },
  { "en": "Apa Itu Under Excitation Limiter?", "id": "Mencegah Generator Lepas Sinkronisasi." },
  { "en": "Apa Itu Over Excitation Limiter?", "id": "Membatasi Arus Medan Maksimum Termal." },
  { "en": "Apa Itu Generator Breaker Failure?", "id": "Kegagalan Pemutus Generator Membuka Arus." },
  { "en": "Apa Itu Sequential Tripping Logic?", "id": "Urutan Stop Turbin Lalu Breaker." },
  { "en": "Apa Itu Simultaneous Tripping Logic?", "id": "Stop Turbin Dan Breaker Bersamaan." },
  { "en": "Apa Itu Generator Motoring Action?", "id": "Generator Mengambil Daya Dari Jaringan." },
  { "en": "Apa Itu Low Forward Power?", "id": "Deteksi Daya Aktif Sangat Rendah." },
  { "en": "Apa Itu Shaft Current Protection?", "id": "Mencegah Kerusakan Bantalan Akibat Arus." },
  { "en": "Apa Itu Vibration Protection Generator?", "id": "Trip Akibat Getaran Mekanis Berlebih." },
  { "en": "Apa Itu Bearing Temperature Protection?", "id": "Trip Akibat Suhu Bantalan Tinggi." },
  { "en": "Apa Itu Stator Winding Temperature?", "id": "Trip Akibat Suhu Lilitan Tinggi." },
  { "en": "Apa Itu Hydrogen Purity Monitor?", "id": "Pantau Kemurnian Gas Pendingin Generator." },
  { "en": "Apa Itu Liquid Level Detector?", "id": "Deteksi Bocor Air Atau Minyak." },
  { "en": "Apa Itu Core Monitor Generator?", "id": "Deteksi Partikel Panas Isolasi Inti." },
  { "en": "Apa Itu Distance Protection Zone 1?", "id": "Proteksi Instan 80 Persen Saluran." },
  { "en": "Apa Itu Distance Protection Zone 2?", "id": "Proteksi Cadangan Ujung Saluran Depan." },
  { "en": "Apa Itu Distance Protection Zone 3?", "id": "Proteksi Cadangan Jarak Jauh Saluran." },
  { "en": "Apa Itu Distance Protection Zone 4?", "id": "Proteksi Cadangan Arah Belakang Busbar." },
  { "en": "Apa Itu Current Reversal Guard?", "id": "Mencegah Trip Salah Arus Balik." },
  { "en": "Apa Itu Echo Logic Scheme?", "id": "Memantulkan Sinyal Trip Ke Pengirim." },
  { "en": "Apa Itu Broken Conductor Protection?", "id": "Deteksi Fasa Putus Tanpa Ground." },
  { "en": "Apa Itu Circuit Breaker Fail?", "id": "Logika Trip Jika Breaker Macet." },
  { "en": "Apa Itu Auto Reclose Blocking?", "id": "Blokir Reclose Pada Gangguan Kabel." },
  { "en": "Apa Itu Synchrocheck Relay Function?", "id": "Izin Tutup Breaker Saat Sinkron." },
  { "en": "Apa Itu Trip Circuit Supervision?", "id": "Monitor Kesiapan Rangkaian Koil Trip." },
  { "en": "Apa Itu Lockout Relay Function?", "id": "Mengunci Sistem Setelah Gangguan Berat." },
  { "en": "Apa Itu Transformer Turns Ratio?", "id": "Perbandingan Jumlah Lilitan Primer Sekunder." },
  { "en": "Apa Itu Winding Resistance Test?", "id": "Ukur Tahanan DC Lilitan Trafo." },
  { "en": "Apa Itu Vector Group Test?", "id": "Verifikasi Geseran Fasa Trafo." },
  { "en": "Apa Itu Short Circuit Impedance?", "id": "Impedansi Trafo Saat Hubung Singkat." },
  { "en": "Apa Itu Zero Sequence Impedance?", "id": "Impedansi Trafo Saat Gangguan Tanah." },
  { "en": "Apa Itu Insulation Resistance Test?", "id": "Uji Tahanan Isolasi Menggunakan Megger." },
  { "en": "Apa Itu Tan Delta Test?", "id": "Uji Faktor Daya Rugi Dielektrik." },
  { "en": "Apa Itu Sweep Frequency Response?", "id": "Deteksi Pergeseran Mekanis Lilitan Trafo." },
  { "en": "Apa Itu Breakdown Voltage Oil?", "id": "Tegangan Tembus Dielektrik Minyak Trafo." },
  { "en": "Apa Itu Acidity Test Oil?", "id": "Tingkat Keasaman Minyak Isolasi Trafo." },
  { "en": "Apa Itu Furan Analysis Test?", "id": "Analisis Degradasi Kertas Isolasi Trafo." },
  { "en": "Apa Itu Stabilizing Resistor Differential?", "id": "Resistor Seri Pada Relay Diferensial." },
  { "en": "Apa Itu Metrosil Non Linear?", "id": "Pembatas Tegangan Puncak Relay Diferensial." },
  { "en": "Apa Itu Instrument Security Factor?", "id": "Faktor Keamanan CT Melindungi Meter." },
  { "en": "Apa Itu Accuracy Limit Factor?", "id": "Batas Akurasi CT Proteksi Jenuh." },
  { "en": "Apa Itu CT Class 5P20?", "id": "Akurasi 5 Persen Pada 20x Arus." },
  { "en": "Apa Itu CT Class 0.2S?", "id": "Akurasi Tinggi Pada Arus Rendah." },
  { "en": "Apa Itu Class X CT?", "id": "Kelas CT Khusus Proteksi Diferensial." },
  { "en": "Apa Itu Rogowski Coil Sensor?", "id": "Sensor Arus Fleksibel Tanpa Inti." },
  { "en": "Apa Itu Optical Current Transformer?", "id": "Sensor Arus Menggunakan Efek Faraday." },
  { "en": "Apa Itu Optical Voltage Transformer?", "id": "Sensor Tegangan Menggunakan Efek Pockels." },
  { "en": "Apa Itu Capacitive Voltage Transformer?", "id": "Trafo Tegangan Menggunakan Pembagi Kapasitor." },
  { "en": "Apa Itu Inductive Voltage Transformer?", "id": "Trafo Tegangan Menggunakan Kumparan Magnetik." },
  { "en": "Apa Itu Wave Trap Blocking?", "id": "Induktor Penahan Frekuensi Tinggi PLC." },
  { "en": "Apa Itu Line Matching Unit?", "id": "Penyesuai Impedansi Sinyal PLC Kabel." },
  { "en": "Apa Itu Circuit Breaker Timing?", "id": "Uji Waktu Buka Tutup Kontak." },
  { "en": "Apa Itu Thermographic Hot Spot?", "id": "Titik Panas Terdeteksi Kamera Inframerah." },
  { "en": "Apa Itu Bolted Connection Torque?", "id": "Kekencangan Baut Sesuai Standar Pabrik." },
  { "en": "Apa Itu Contact Cleaner Spray?", "id": "Cairan Pembersih Kontak Listrik Kimia." },
  { "en": "Apa Itu Electrical Fire Class?", "id": "Kelas C Untuk Kebakaran Listrik." },
  { "en": "Apa Itu Carbon Dioxide Extinguisher?", "id": "Pemadam Api Gas Karbon Dioksida." },
  { "en": "Apa Itu Dry Powder Extinguisher?", "id": "Pemadam Serbuk Kimia Serbaguna." },
  { "en": "Apa Bahaya Foam Extinguisher?", "id": "Bahaya Konduktif Pada Peralatan Listrik." },
  { "en": "Apa Itu Lockout Tagout Color?", "id": "Warna Merah Menandakan Bahaya Operasi." },
  { "en": "Apa Itu Lockout Hasp Device?", "id": "Pengunci Gembok Banyak Lubang LOTO." },
  { "en": "Apa Itu Stator End Winding?", "id": "Bagian Lilitan Di Luar Alur." },
  { "en": "Apa Itu Stator Wedge Tightness?", "id": "Kekencangan Pasak Penahan Lilitan Stator." },
  { "en": "Apa Itu Rotor Retaining Ring?", "id": "Cincin Penahan Lilitan Rotor Berputar." },
  { "en": "Apa Itu Hydrogen Seal Ring?", "id": "Cincin Penyekat Gas Hidrogen Poros." },
  { "en": "Apa Itu Turbine Main Stop Valve?", "id": "Katup Utama Pemutus Uap Turbin." },
  { "en": "Apa Itu Turbine Control Valve?", "id": "Katup Pengatur Aliran Uap Turbin." },
  { "en": "Apa Itu Turning Gear Motor?", "id": "Motor Pemutar Poros Saat Pendinginan." },
  { "en": "Apa Itu Jacking Oil Pump?", "id": "Pompa Angkat Poros Sebelum Putar." },
  { "en": "Apa Itu Lube Oil Cooler?", "id": "Pendingin Minyak Pelumas Bantalan Poros." },
  { "en": "Apa Itu Generator Air Cooler?", "id": "Pendingin Udara Sirkulasi Internal Generator." },
  { "en": "Apa Itu Guy Wire Tension?", "id": "Tegangan Tarik Kawat Skur Tiang." },
  { "en": "Apa Itu Stay Rod Anchor?", "id": "Batang Angkur Tanam Tanah Skur." },
  { "en": "Apa Itu Pole Foundation Depth?", "id": "Kedalaman Tanam Tiang Standar Tanah." },
  { "en": "Apa Itu Crossarm Bracing Strap?", "id": "Besi Penyangga Lengan Tiang Listrik." },
  { "en": "Apa Itu Insulator Pin Type?", "id": "Isolator Tumpu Pasak Tegangan Menengah." },
  { "en": "Apa Itu Insulator Shackle Type?", "id": "Isolator Belenggu Tegangan Rendah." },
  { "en": "Apa Itu Strain Clamp Deadend?", "id": "Klem Tarik Ujung Kabel Udara." },
  { "en": "Apa Itu Suspension Clamp Angle?", "id": "Sudut Ayun Klem Gantung Kabel." },
  { "en": "Apa Itu Preformed Armor Rod?", "id": "Pelindung Kabel Lilitan Kawat Aluminium." },
  { "en": "Apa Itu Vibration Damper Weight?", "id": "Pemberat Peredam Getaran Kabel Udara." },
  { "en": "Apa Itu Relay Self Supervision?", "id": "Relay Memantau Kondisi Internal Sendiri." },
  { "en": "Apa Itu Watchdog Contact Output?", "id": "Kontak Indikasi Kesehatan Relay Proteksi." },
  { "en": "Apa Itu IRIG-B Time Signal?", "id": "Sinyal Sinkronisasi Waktu Presisi Relay." },
  { "en": "Apa Itu SNTP Server Address?", "id": "Alamat Server Waktu Jaringan Ethernet." },
  { "en": "Apa Itu Disturbance Record Trigger?", "id": "Pemicu Rekaman Gelombang Saat Gangguan." },
  { "en": "Apa Itu Event Log Capacity?", "id": "Jumlah Maksimum Catatan Kejadian Relay." },
  { "en": "Apa Itu Binary Input Threshold?", "id": "Batas Tegangan Deteksi Input Digital." },
  { "en": "Apa Itu Relay Output Rating?", "id": "Kapasitas Arus Kontak Keluar Relay." },
  { "en": "Apa Itu CT Polarity Check?", "id": "Memastikan Arah Arus Primer Sekunder." },
  { "en": "Apa Itu VT Polarity Check?", "id": "Memastikan Arah Tegangan Primer Sekunder." },
  { "en": "Apa Itu Busbar Joint Compound?", "id": "Pasta Konduktif Sambungan Rel Tembaga." },
  { "en": "Apa Itu Busbar Heat Shrink?", "id": "Selongsong Isolasi Bakar Rel Daya." },
  { "en": "Apa Itu Post Insulator Voltage?", "id": "Rating Tegangan Isolator Tumpu Busbar." },
  { "en": "Apa Itu Disconnector Motor Drive?", "id": "Motor Penggerak Saklar Pemisah Gardu." },
  { "en": "Apa Itu Manual Crank Handle?", "id": "Engkol Operasi Manual Saat Darurat." },
  { "en": "Apa Itu Earthing Switch Interlock?", "id": "Pengaman Mekanis Saklar Pentanahan." },
  { "en": "Apa Itu Marshalling Kiosk Heater?", "id": "Pemanas Anti Embun Kotak Terminal." },
  { "en": "Apa Itu Gravel Switchyard Layer?", "id": "Lapisan Batu Koral Halaman Gardu." },
  { "en": "Apa Itu Solar Combiner Box?", "id": "Kotak Penggabung Jalur Panel Surya." },
  { "en": "Apa Itu DC Fuse Holder?", "id": "Dudukan Sekring Arus Searah PV." },
  { "en": "Apa Itu PV Cable Connector?", "id": "Konektor Standar Kabel Panel Surya." },
  { "en": "Apa Itu Solar Irradiance Sensor?", "id": "Sensor Intensitas Cahaya Matahari Panel." },
  { "en": "Apa Itu Module Temperature Sensor?", "id": "Sensor Suhu Permukaan Panel Surya." },
  { "en": "Apa Itu Battery Rack Seismic?", "id": "Rak Baterai Tahan Guncangan Gempa." },
  { "en": "Apa Itu Battery Spill Tray?", "id": "Nampan Penampung Tumpahan Cairan Asam." },
  { "en": "Apa Itu Battery Room Exhaust?", "id": "Kipas Buang Gas Hidrogen Baterai." },
  { "en": "Apa Itu Battery Strap Cover?", "id": "Penutup Isolasi Sambungan Antar Baterai." },
  { "en": "Apa Itu Electrolyte Level Mark?", "id": "Tanda Batas Atas Bawah Air Aki." },
  { "en": "Apa Itu Insulation Tester 5kV?", "id": "Alat Uji Isolasi Tegangan Tinggi." },
  { "en": "Apa Itu Earth Tester Digital?", "id": "Alat Ukur Tahanan Tanah Digital." },
  { "en": "Apa Itu Clamp Meter RMS?", "id": "Tang Ampere Ukur Arus Efektif." },
  { "en": "Apa Itu Thermal Camera Resolution?", "id": "Ketajaman Gambar Kamera Panas Inframerah." },
  { "en": "Apa Itu Corona Camera UV?", "id": "Kamera Deteksi Sinar Ultraviolet Korona." },
  { "en": "Apa Itu Oil Breakdown Tester?", "id": "Alat Uji Tegangan Tembus Minyak." },
  { "en": "Apa Itu SF6 Gas Leak Detector?", "id": "Alat Deteksi Kebocoran Gas SF6." },
  { "en": "Apa Itu Voltage Regulation Formula?", "id": "Rumus Hitung Perubahan Tegangan Saluran." },
  { "en": "Apa Itu Transmission Efficiency Formula?", "id": "Rumus Hitung Efisiensi Daya Saluran." },
  { "en": "Apa Itu Surge Impedance Loading?", "id": "Daya Alami Saluran Tanpa Rugi." },
  { "en": "Apa Itu Characteristic Impedance Line?", "id": "Impedansi Saluran Gelombang Berjalan." },
  { "en": "Apa Itu Propagation Constant Gamma?", "id": "Konstanta Perambatan Gelombang Saluran Transmisi." },
  { "en": "Apa Itu Attenuation Constant Alpha?", "id": "Konstanta Pelemahan Gelombang Saluran Transmisi." },
  { "en": "Apa Itu Silicon Controlled Rectifier?", "id": "Thyristor Saklar Satu Arah Terkendali." },
  { "en": "Apa Itu Gate Turn Off Thyristor?", "id": "Thyristor Bisa Padam Lewat Gate." },
  { "en": "Apa Itu Insulated Gate Bipolar Transistor?", "id": "Transistor Daya Gabungan MOSFET BJT." },
  { "en": "Apa Itu Power MOSFET Transistor?", "id": "Transistor Efek Medan Daya Tinggi." },
  { "en": "Apa Itu Fast Recovery Diode?", "id": "Dioda Pemulihan Cepat Frekuensi Tinggi." },
  { "en": "Apa Itu Schottky Barrier Diode?", "id": "Dioda Tegangan Jatuh Sangat Rendah." },
  { "en": "Apa Itu Metal Oxide Varistor?", "id": "Resistor Variabel Pelindung Surja Tegangan." },
  { "en": "Apa Itu Thermistor Negative Coefficient?", "id": "Resistor Turun Nilai Saat Panas." },
  { "en": "Apa Itu Thermistor Positive Coefficient?", "id": "Resistor Naik Nilai Saat Panas." },
  { "en": "Apa Itu Gas Discharge Tube?", "id": "Tabung Gas Pembuang Arus Petir." },
  { "en": "Apa Itu Motor Frame Size?", "id": "Ukuran Standar Dimensi Fisik Motor." },
  { "en": "Apa Itu Motor Shaft Height?", "id": "Tinggi Poros Dari Dudukan Kaki." },
  { "en": "Apa Itu Motor Flange Mounting?", "id": "Dudukan Motor Menggunakan Baut Muka." },
  { "en": "Apa Itu Motor Foot Mounting?", "id": "Dudukan Motor Menggunakan Kaki Bawah." },
  { "en": "Apa Itu Motor Cooling Fan?", "id": "Kipas Pendingin Poros Belakang Motor." },
  { "en": "Apa Itu Motor Fan Cover?", "id": "Penutup Pelindung Kipas Pendingin Motor." },
  { "en": "Apa Itu Motor Terminal Box?", "id": "Kotak Sambungan Kabel Power Motor." },
  { "en": "Apa Itu Motor Lifting Eye?", "id": "Baut Mata Untuk Angkat Motor." },
  { "en": "Apa Itu Motor Nameplate Data?", "id": "Data Spesifikasi Teknis Plat Motor." },
  { "en": "Apa Itu Motor Efficiency Class?", "id": "Kelas Efisiensi Energi Standar IEC." },
  { "en": "Apa Itu Transformer Health Index?", "id": "Skor Numerik Kondisi Kesehatan Trafo." },
  { "en": "Apa Itu Probability Of Failure?", "id": "Kemungkinan Aset Rusak Waktu Tertentu." },
  { "en": "Apa Itu Remaining Useful Life?", "id": "Sisa Waktu Operasi Aset Diperkirakan." },
  { "en": "Apa Itu Asset Risk Matrix?", "id": "Peta Risiko Kegagalan Dan Dampak." },
  { "en": "Apa Itu Condition Based Monitoring?", "id": "Pemantauan Kondisi Aset Real Time." },
  { "en": "Apa Itu Time Based Maintenance?", "id": "Pemeliharaan Rutin Berdasarkan Jadwal Kalender." },
  { "en": "Apa Itu Reliability Centered Maintenance?", "id": "Pemeliharaan Berbasis Keandalan Fungsi Aset." },
  { "en": "Apa Itu Lifecycle Cost Analysis?", "id": "Analisis Biaya Total Selama Umur." },
  { "en": "Apa Itu Capital Expenditure? (CAPEX)", "id": "Biaya Investasi Awal Pembelian Aset." },
  { "en": "Apa Itu Operational Expenditure? (OPEX)", "id": "Biaya Operasional Dan Perawatan Rutin." },
  { "en": "Apa Itu PTP Grandmaster Clock?", "id": "Sumber Waktu Utama Presisi Jaringan." },
  { "en": "Apa Itu Transparent Clock PTP?", "id": "Switch Meneruskan Waktu Dengan Koreksi." },
  { "en": "Apa Itu Boundary Clock PTP?", "id": "Switch Menjadi Master Port Turunan." },
  { "en": "Apa Itu Best Master Clock Algorithm?", "id": "Algoritma Memilih Sumber Waktu Terbaik." },
  { "en": "Apa Itu Time Stamp accuracy?", "id": "Ketelitian Pencatatan Waktu Data Digital." },
  { "en": "Apa Itu PPS Signal Output?", "id": "Sinyal Denyut Per Detik Sinkronisasi." },
  { "en": "Apa Itu Fiber Optic Ring?", "id": "Topologi Jaringan Melingkar Tahan Putus." },
  { "en": "Apa Itu Ring Coupling Switch?", "id": "Switch Penghubung Dua Cincin Jaringan." },
  { "en": "Apa Itu Network Storm Control?", "id": "Mencegah Banjir Paket Data Jaringan." },
  { "en": "Apa Itu Traffic Shaping Network?", "id": "Mengatur Aliran Data Agar Stabil." },
  { "en": "Apa Itu Transformer Vector Dyn1?", "id": "Delta Bintang Geser 30 Derajat." },
  { "en": "Apa Itu Transformer Vector Yd11?", "id": "Bintang Delta Geser 330 Derajat." },
  { "en": "Apa Itu Transformer Vector ZNyn11?", "id": "Zigzag Bintang Netral Jam Sebelas." },
  { "en": "Apa Itu Zero Sequence Trap?", "id": "Belitan Delta Menahan Arus Tanah." },
  { "en": "Apa Itu Tertiary Stabilizing Winding?", "id": "Belitan Delta Penstabil Titik Netral." },
  { "en": "Apa Itu Transformer Banking?", "id": "Menghubungkan Tiga Trafo Satu Fasa." },
  { "en": "Apa Itu Scott-T Connection?", "id": "Ubah Tiga Fasa Jadi Dua." },
  { "en": "Apa Itu Le Blanc Connection?", "id": "Variasi Hubungan Trafo Tiga Fasa." },
  { "en": "Apa Itu Vee Connection Trafo?", "id": "Hubungan Open Delta Dua Trafo." },
  { "en": "Apa Itu T-Connection Trafo?", "id": "Hubungan Tiga Fasa Hemat Inti." },
  { "en": "Apa Itu CVT Transient Response?", "id": "Respon Lambat Saat Tegangan Jatuh." },
  { "en": "Apa Itu CVT Ferroresonance Oscillation?", "id": "Osilasi Tegangan Kapasitor Dan Induktor." },
  { "en": "Apa Itu Active Ferroresonance Suppression?", "id": "Peredam Osilasi Elektronik Pada CVT." },
  { "en": "Apa Itu Passive Ferroresonance Circuit?", "id": "Peredam Osilasi Resistor Dan Induktor." },
  { "en": "Apa Itu Voltage Factor VT?", "id": "Batas Tegangan Lebih Durasi Singkat." },
  { "en": "Apa Itu Residual Voltage Winding?", "id": "Belitan VT Ukur Tegangan Nol." },
  { "en": "Apa Itu VT Secondary Fuse?", "id": "Pengaman Hubung Singkat Sisi Sekunder." },
  { "en": "Apa Itu VT Primary Fuse?", "id": "Pengaman Hubung Singkat Sisi Primer." },
  { "en": "Apa Itu Rack In Racking Handle?", "id": "Tuas Masukkan Breaker Ke Panel." },
  { "en": "Apa Itu Service Position Limit Switch?", "id": "Saklar Deteksi Posisi Masuk Breaker." },
  { "en": "Apa Itu Test Position Limit Switch?", "id": "Saklar Deteksi Posisi Uji Breaker." },
  { "en": "Apa Itu Earthing Switch Interlock?", "id": "Cegah Grounding Saat Ada Tegangan." },
  { "en": "Apa Itu Door Interlock Handle?", "id": "Cegah Buka Pintu Saat On." },
  { "en": "Apa Itu Castell Key System?", "id": "Sistem Kunci Mekanis Urutan Operasi." },
  { "en": "Apa Itu Padlock Hasp Safety?", "id": "Lubang Gembok Pengaman Tuas Saklar." },
  { "en": "Apa Itu Shutter Padlock Facility?", "id": "Gembok Penutup Terminal Tegangan Tinggi." },
  { "en": "Apa Itu Cable Compartment Arc?", "id": "Ledakan Busur Api Ruang Kabel." },
  { "en": "Apa Itu Busbar Compartment Arc?", "id": "Ledakan Busur Api Ruang Busbar." },
  { "en": "Apa Itu Arc Relief Flap?", "id": "Katup Buang Tekanan Ledakan Atas." },
  { "en": "Apa Itu Arc Duct Channel?", "id": "Saluran Buang Gas Panas Keluar." },
  { "en": "Apa Itu Sensitive Earth Fault? (SEF)", "id": "Proteksi Tanah Arus Sangat Kecil." },
  { "en": "Apa Itu Standby Earth Fault?", "id": "Proteksi Tanah Cadangan Waktu Lama." },
  { "en": "Apa Itu Wattmetric Earth Fault?", "id": "Proteksi Tanah Arah Daya Aktif." },
  { "en": "Apa Itu Admittance Based Earth Fault?", "id": "Proteksi Tanah Jaringan Netral Terisolasi." },
  { "en": "Apa Itu Transient Earth Fault?", "id": "Deteksi Gangguan Tanah Sesaat Intermiten." },
  { "en": "Apa Itu Broken Conductor Logic?", "id": "Deteksi Arus Urutan Negatif Tinggi." },
  { "en": "Apa Itu Cold Load Pickup?", "id": "Setting Arus Tinggi Saat Start." },
  { "en": "Apa Itu Inrush Restraint Logic?", "id": "Blokir Trip Saat Trafo Nyala." },
  { "en": "Apa Itu Second Harmonic Blocking?", "id": "Metode Deteksi Arus Inrush Trafo." },
  { "en": "Apa Itu Fifth Harmonic Blocking?", "id": "Metode Deteksi Overfluxing Trafo." },
  { "en": "Apa Itu Generator Under Frequency?", "id": "Proteksi Putaran Turbin Terlalu Rendah." },
  { "en": "Apa Itu Generator Over Frequency?", "id": "Proteksi Putaran Turbin Terlalu Tinggi." },
  { "en": "Apa Itu Generator Reverse Power?", "id": "Mencegah Generator Menjadi Motor Beban." },
  { "en": "Apa Itu Generator Low Forward?", "id": "Mencegah Turbin Uap Tanpa Beban." },
  { "en": "Apa Itu Generator Loss of Field?", "id": "Hilangnya Suplai Arus Medan Rotor." },
  { "en": "Apa Itu Generator Negative Sequence?", "id": "Pemanasan Rotor Akibat Beban Unbalance." },
  { "en": "Apa Itu Generator Thermal Overload?", "id": "Pemanasan Stator Akibat Arus Lebih." },
  { "en": "Apa Itu Generator Differential Relay?", "id": "Proteksi Cepat Gangguan Internal Stator." },
  { "en": "Apa Itu Generator Earth Fault?", "id": "Proteksi Gangguan Isolasi Stator Tanah." },
  { "en": "Apa Itu Generator Pole Slip?", "id": "Lepasnya Sinkronisasi Rotor Dan Stator." },
  { "en": "Apa Itu High Voltage DC Test?", "id": "Uji Kabel Tahan Tegangan DC." },
  { "en": "Apa Itu VLF Withstand Test?", "id": "Uji Kabel AC Frekuensi Rendah." },
  { "en": "Apa Itu VLF Tan Delta Test?", "id": "Ukur Rugi Isolasi Frekuensi Rendah." },
  { "en": "Apa Itu VLF Partial Discharge?", "id": "Deteksi PD Frekuensi Rendah Kabel." },
  { "en": "Apa Itu Damped AC Test?", "id": "Uji Kabel Gelombang Teredam Osilasi." },
  { "en": "Apa Itu Cable Fault Locator?", "id": "Alat Cari Titik Rusak Kabel." },
  { "en": "Apa Itu Cable Thumper Surge?", "id": "Alat Hentakan Suara Cari Gangguan." },
  { "en": "Apa Itu Arc Reflection Filter?", "id": "Filter TDR Saat Thumping Berlangsung." },
  { "en": "Apa Itu Murray Loop Bridge?", "id": "Metode Jembatan Ukur Lokasi Gangguan." },
  { "en": "Apa Itu Cable Identification Set?", "id": "Alat Pastikan Kabel Sebelum Potong." },
  { "en": "Apa Itu Cable Spiking Tool?", "id": "Alat Tusuk Kabel Aman Ledakan." },
  { "en": "Apa Itu Phase Verification Tool?", "id": "Alat Cek Fasa Kabel HV." },
  { "en": "Apa Itu Contact Resistance Micro-Ohm?", "id": "Nilai Tahanan Kontak Dalam Mikro-Ohm." },
  { "en": "Apa Itu Breaker Timing Test?", "id": "Uji Waktu Buka Tutup Kontak." },
  { "en": "Apa Itu Breaker Motion Curve?", "id": "Grafik Kecepatan Gerak Kontak Breaker." },
  { "en": "Apa Itu Breaker Coil Current?", "id": "Grafik Arus Kumparan Saat Operasi." },
  { "en": "Apa Itu Dynamic Contact Resistance?", "id": "Ukur Tahanan Kontak Saat Bergerak." },
  { "en": "Apa Itu Vacuum Bottle Test?", "id": "Uji Kebocoran Ruang Hampa Breaker." },
  { "en": "Apa Itu SF6 Gas Purity?", "id": "Persentase Gas SF6 Murni Tabung." },
  { "en": "Apa Itu SF6 Decomposition Product?", "id": "Zat Beracun Sisa Busur Api." },
  { "en": "Apa Itu SF6 Dew Point?", "id": "Suhu Uap Air Mengembun Gas." },
  { "en": "Apa Itu CT Ratio Error?", "id": "Penyimpangan Nilai Arus Sekunder CT." },
  { "en": "Apa Itu CT Phase Error?", "id": "Penyimpangan Sudut Fasa Arus CT." },
  { "en": "Apa Itu CT Excitation Curve?", "id": "Kurva Tegangan Arus Magnetisasi CT." },
  { "en": "Apa Itu CT Knee Point?", "id": "Titik Jenuh Kurva Eksitasi CT." },
  { "en": "Apa Itu CT Winding Resistance?", "id": "Tahanan Kawat Tembaga Sekunder CT." },
  { "en": "Apa Itu CT Insulation Resistance?", "id": "Tahanan Isolasi Lilitan Ke Tanah." },
  { "en": "Apa Itu CT Polarity Check?", "id": "Pastikan Arah Arus Masuk Keluar." },
  { "en": "Apa Itu VT Polarity Check?", "id": "Pastikan Arah Tegangan Primer Sekunder." },
  { "en": "Apa Itu VT Ratio Error?", "id": "Penyimpangan Nilai Tegangan Sekunder VT." },
  { "en": "Apa Itu VT Phase Error?", "id": "Penyimpangan Sudut Fasa Tegangan VT." },
  { "en": "Apa Itu VT Winding Resistance?", "id": "Tahanan Kawat Tembaga Sekunder VT." },
  { "en": "Apa Itu VT Insulation Resistance?", "id": "Tahanan Isolasi Lilitan Ke Tanah." },
  { "en": "Apa Itu Primary Injection Current?", "id": "Arus Uji Suntik Ke Busbar." },
  { "en": "Apa Itu Secondary Injection Current?", "id": "Arus Uji Suntik Ke Relay." },
  { "en": "Apa Itu Phantom Load Test?", "id": "Uji Meter Energi Beban Semu." },
  { "en": "Apa Itu Meter Creep Test?", "id": "Uji Putaran Piringan Tanpa Beban." },
  { "en": "Apa Itu Dial Test Meter?", "id": "Uji Akurasi Pergerakan Gigi Register." },
  { "en": "Apa Itu Maximum Demand Register?", "id": "Pencatat Beban Puncak Rata-Rata." },
  { "en": "Apa Itu Time Of Use?", "id": "Tarif Listrik Berbeda Sesuai Waktu." },
  { "en": "Apa Itu Load Profile Recording?", "id": "Perekaman Data Beban Interval Waktu." },
  { "en": "Apa Itu Meter Tamper Switch?", "id": "Saklar Deteksi Buka Tutup Meter." },
  { "en": "Apa Itu Magnetic Tamper Sensor?", "id": "Deteksi Medan Magnet Ilegal Meter." },
  { "en": "Apa Itu Reverse Energy Detection?", "id": "Deteksi Aliran Energi Terbalik Meter." },
  { "en": "Apa Itu Optical Port Probe?", "id": "Alat Komunikasi Data Meter Inframerah." },
  { "en": "Apa Itu DLMS COSEM Protocol?", "id": "Standar Komunikasi Meter Listrik Pintar." },
  { "en": "Apa Itu AMI Head End?", "id": "Pusat Pengumpul Data Meter Pintar." },
  { "en": "Apa Itu Meter Data Management?", "id": "Sistem Pengolah Data Bacaan Meter." },
  { "en": "Apa Itu Concentrator Data Unit?", "id": "Pengumpul Data Dari Banyak Meter." },
  { "en": "Apa Itu PLC Communication Meter?", "id": "Komunikasi Meter Lewat Kabel Listrik." },
  { "en": "Apa Itu GPRS Communication Meter?", "id": "Komunikasi Meter Lewat Sinyal Seluler." },
  { "en": "Apa Itu Prepaid Token STS?", "id": "Kode Token Standar Transfer Spesifikasi." },
  { "en": "Apa Itu Clear Credit Token?", "id": "Token Penghapus Sisa Kredit Meter." },
  { "en": "Apa Itu Friendly Credit Period?", "id": "Waktu Dilarang Padam Malam Hari." },
  { "en": "Apa Itu Emergency Credit Loan?", "id": "Pinjaman Pulsa Listrik Darurat Meter." },
  { "en": "Apa Itu Power Limit Trip?", "id": "Meter Padam Karena Beban Lebih." },
  { "en": "Apa Itu Earth Fault Trip?", "id": "Meter Padam Karena Bocor Arus." },
  { "en": "Apa Itu Over Voltage Trip?", "id": "Meter Padam Karena Tegangan Tinggi." },
  { "en": "Apa Itu Terminal Cover Seal?", "id": "Segel Pengaman Tutup Kabel Meter." },
  { "en": "Apa Itu Meter Body Seal?", "id": "Segel Pengaman Bodi Utama Meter." },
  { "en": "Apa Itu MCB Seal PLN?", "id": "Segel Pengaman Pembatas Daya MCB." },
  { "en": "Apa Itu P2TL Inspection Team?", "id": "Tim Penertiban Pemakaian Tenaga Listrik." },
  { "en": "Apa Itu Hook On Meter?", "id": "Alat Ukur Arus Kabel Sambungan." },
  { "en": "Apa Itu Wiring Check Meter?", "id": "Pemeriksaan Sambungan Kabel Ke Meter." },
  { "en": "Apa Itu Error Calculation Meter?", "id": "Hitung Persen Kesalahan Ukur Meter." },
  { "en": "Apa Itu Stopwatch Method Test?", "id": "Uji Akurasi Meter Pakai Waktu." },
  { "en": "Apa Itu Standard Meter Reference?", "id": "Alat Ukur Acuan Kalibrasi Meter." },
  { "en": "Apa Itu Portable Test Bench?", "id": "Meja Uji Meter Listrik Portabel." },
  { "en": "Apa Itu Three Phase Meter?", "id": "Meter Untuk Listrik Tiga Fasa." },
  { "en": "Apa Itu Single Phase Meter?", "id": "Meter Untuk Listrik Satu Fasa." },
  { "en": "Apa Itu CT Connected Meter?", "id": "Meter Menggunakan Trafo Arus Luar." },
  { "en": "Apa Itu Four Wire Meter?", "id": "Meter Tiga Fasa Dengan Netral." },
  { "en": "Apa Itu Three Wire Meter?", "id": "Meter Tiga Fasa Tanpa Netral." },
  { "en": "Apa Itu Active Energy kWh?", "id": "Energi Nyata Satuan Kilo Watt-Jam." },
  { "en": "Apa Itu Reactive Energy kVARh?", "id": "Energi Reaktif Satuan Kilo VAR-Jam." },
  { "en": "Apa Itu Apparent Energy kVAh?", "id": "Energi Semu Satuan Kilo VA-Jam." },
  { "en": "Apa Itu Import Export Register?", "id": "Pencatat Energi Masuk Dan Keluar." },
  { "en": "Apa Itu Net Metering Scheme?", "id": "Skema Tagihan Selisih Ekspor Impor." },
  { "en": "Apa Itu Solar PV Meter?", "id": "Meter Produksi Listrik Panel Surya." },
  { "en": "Apa Itu Bi-Directional Metering?", "id": "Pengukuran Arus Dua Arah Aliran." },
  { "en": "Apa Itu Harmonic Analysis Meter?", "id": "Meter Menganalisis Kandungan Harmonisa Listrik." },
  { "en": "Apa Itu Voltage Sag Log?", "id": "Catatan Kejadian Tegangan Turun Sesaat." },
  { "en": "Apa Itu Load Limit Setting?", "id": "Pengaturan Batas Daya Maksimum Meter." },
  { "en": "Apa Itu Relay Latching Valve?", "id": "Kontaktor Pemutus Arus Dalam Meter." },
  { "en": "Apa Itu Lithium Battery Meter?", "id": "Baterai Cadangan Jam Real Time." },
  { "en": "Apa Itu Supercapacitor Backup RTC?", "id": "Kapasitor Cadangan Jam Saat Padam." },
  { "en": "Apa Itu LCD Display Meter?", "id": "Layar Tampilan Angka Meter Digital." },
  { "en": "Apa Itu Scroll Button Meter?", "id": "Tombol Geser Tampilan Menu Meter." },
  { "en": "Apa Itu Infrared Interface Port?", "id": "Port Komunikasi Data Jarak Dekat." },
  { "en": "Apa Itu RS485 Communication Port?", "id": "Port Komunikasi Data Kabel Serial." },
  { "en": "Apa Itu Modem Module GPRS?", "id": "Modul Komunikasi Seluler Meter Pintar." },
  { "en": "Apa Itu SIM Card Slot?", "id": "Tempat Kartu Seluler Modem Meter." },
  { "en": "Apa Itu Antenna External Meter?", "id": "Antena Penguat Sinyal Modem Meter." },
  { "en": "Apa Itu Signal Strength Indicator?", "id": "Penunjuk Kekuatan Sinyal Modem Meter." },
  { "en": "Apa Itu Mesh Network RF?", "id": "Jaringan Radio Meter Ke Meter." },
  { "en": "Apa Itu Data Concentrator Unit?", "id": "Gerbang Pengumpul Data Meter RF." },
  { "en": "Apa Itu Backbone Network Metering?", "id": "Jaringan Utama Pengirim Data AMI." },
  { "en": "Apa Itu Meter Firmware Update?", "id": "Pembaruan Perangkat Lunak Meter Jauh." },
  { "en": "Apa Itu Remote Disconnect Command?", "id": "Perintah Putus Listrik Dari Pusat." },
  { "en": "Apa Itu Remote Connect Command?", "id": "Perintah Sambung Listrik Dari Pusat." },
  { "en": "Apa Itu Load Shedding Command?", "id": "Perintah Kurangi Beban Dari Pusat." },
  { "en": "Apa Itu Demand Response Signal?", "id": "Sinyal Kontrol Beban Puncak Jaringan." },
  { "en": "Apa Itu Consumer In Home Display?", "id": "Layar Pemakaian Listrik Dalam Rumah." },
  { "en": "Apa Itu Prepayment Interface Unit?", "id": "Keypad Token Terpisah Dari Meter." },
  { "en": "Apa Itu Split Meter Design?", "id": "Meter Di Tiang Keypad Di Rumah." },
  { "en": "Apa Itu MCU Metering Unit?", "id": "Unit Ukur Di Tiang Listrik." },
  { "en": "Apa Itu CIU Customer Interface?", "id": "Unit Keypad Di Dalam Rumah." },
  { "en": "Apa Itu PLC Communication Cable?", "id": "Kabel Listrik Sebagai Media Data." },
  { "en": "Apa Itu Noise Filter PLC?", "id": "Penyaring Gangguan Sinyal Data PLC." },
  { "en": "Apa Itu Phase Coupler PLC?", "id": "Penghubung Sinyal Antar Fasa PLC." },
  { "en": "Apa Itu Signal Attenuation PLC?", "id": "Pelemahan Sinyal Data Kabel Panjang." },
  { "en": "Apa Itu Repeater PLC Signal?", "id": "Penguat Sinyal Data Jarak Jauh." },
  { "en": "Apa Itu Transformer Bypass PLC?", "id": "Alat Sinyal Lewati Trafo Distribusi." },
  { "en": "Apa Itu Optical Probe USB?", "id": "Kabel Data Meter Ke Laptop." },
  { "en": "Apa Itu Meter Reading Software?", "id": "Aplikasi Laptop Baca Data Meter." },
  { "en": "Apa Itu Handheld Unit Reader?", "id": "Alat Baca Meter Portable Petugas." },
  { "en": "Apa Itu Bluetooth Meter Probe?", "id": "Probe Baca Meter Tanpa Kabel." },
  { "en": "Apa Itu OCR Optical Character?", "id": "Teknologi Foto Baca Angka Meter." },
  { "en": "Apa Itu Manual Reading Entry?", "id": "Input Angka Meter Secara Manual." },
  { "en": "Apa Itu Abnormal Reading Flag?", "id": "Tanda Bacaan Meter Tidak Wajar." },
  { "en": "Apa Itu Average Consumption Check?", "id": "Bandingkan Bacaan Dengan Rata-Rata." },
  { "en": "Apa Itu Zero Consumption Check?", "id": "Deteksi Pemakaian Nol Tidak Wajar." },
  { "en": "Apa Itu High Consumption Check?", "id": "Deteksi Lonjakan Pemakaian Tiba-Tiba." },
  { "en": "Apa Itu Billing Cycle Period?", "id": "Periode Waktu Tagihan Rekening Listrik." },
  { "en": "Apa Itu Waktu Beban Puncak? (WBP)", "id": "Jam 17 Sampai 22 Malam." },
  { "en": "Apa Itu Luar Waktu Beban Puncak?", "id": "Jam 22 Sampai 17 Sore." },
  { "en": "Apa Itu Faktor Kali Meter?", "id": "Rasio CT Kali Rasio PT." },
  { "en": "Apa Itu Denda Faktor Daya?", "id": "Biaya Tambahan Jika kVARh Tinggi." },
  { "en": "Berapa Batas Standar Faktor Daya?", "id": "Minimal Nol Koma Delapan Lima." },
  { "en": "Apa Itu Excess kVARh Charge?", "id": "Tagihan Pemakaian Daya Reaktif Berlebih." },
  { "en": "Apa Itu Block Rate Tariff?", "id": "Harga Naik Sesuai Jumlah Pemakaian." },
  { "en": "Apa Itu Flat Rate Tariff?", "id": "Harga Tetap Per KWH Pemakaian." },
  { "en": "Apa Itu Demand Charge KW?", "id": "Biaya Kapasitas Daya Terpasang Bulanan." },
  { "en": "Apa Itu Connection Fee PLN?", "id": "Biaya Pasang Baru Sambungan Listrik." },
  { "en": "Apa Itu Uang Jaminan Langganan?", "id": "Deposit Pelanggan Listrik Pascabayar PLN." },
  { "en": "Apa Itu Pemutusan Sementara Listrik?", "id": "Segel MCB Akibat Telat Bayar." },
  { "en": "Apa Itu Bongkar Rampung Listrik?", "id": "Pencabutan Meter Dan Kabel SR." },
  { "en": "Apa Itu Penertiban Pemakaian Listrik?", "id": "Razia Pencurian Listrik Oleh PLN." },
  { "en": "Apa Itu Pelanggaran Golongan I?", "id": "Pelanggaran Batas Daya MCB Segel." },
  { "en": "Apa Itu Pelanggaran Golongan II?", "id": "Pelanggaran Pengukuran KWH Meter Segel." },
  { "en": "Apa Itu Pelanggaran Golongan III?", "id": "Pelanggaran Daya Dan Pengukuran Sekaligus." },
  { "en": "Apa Itu Pelanggaran Golongan IV?", "id": "Pencurian Listrik Tanpa Meteran Resmi." },
  { "en": "Apa Itu Tagihan Susulan P2TL?", "id": "Denda Akibat Temuan Pelanggaran Listrik." },
  { "en": "Apa Itu Tera Ulang Meter?", "id": "Kalibrasi Resmi Metrologi Legal Meter." },
  { "en": "Apa Itu Segel Metrologi?", "id": "Tanda Sah Kalibrasi KWH Meter." },
  { "en": "Apa Itu Data Concentrator Unit?", "id": "Gerbang Komunikasi Meter Ke Server." },
  { "en": "Apa Itu Meter Interface Unit?", "id": "Modul Komunikasi Pada Meter Air/Gas." },
  { "en": "Apa Itu Handheld Unit Reader?", "id": "Alat Catat Meter Petugas Lapangan." },
  { "en": "Apa Itu Optical Probe Reader?", "id": "Mata Kucing Baca Data Meter." },
  { "en": "Apa Itu Meter Reading Route?", "id": "Rute Urutan Baca Meter Petugas." },
  { "en": "Apa Itu Billing System PLN?", "id": "Aplikasi Penerbitan Tagihan Rekening Listrik." },
  { "en": "Apa Itu Token Listrik 20 Digit?", "id": "Kode STS Isi Ulang Prabayar." },
  { "en": "Apa Itu Credit Transfer Specification?", "id": "Standar Internasional Token Listrik STS." },
  { "en": "Apa Itu Token Gagal Masuk?", "id": "Masalah Key Revision Number Beda." },
  { "en": "Apa Itu Key Revision Number?", "id": "Versi Kunci Enkripsi Meter Prabayar." },
  { "en": "Apa Itu Supply Group Code?", "id": "Kode Wilayah Distribusi Token Listrik." },
  { "en": "Apa Itu Tariff Index Token?", "id": "Kode Tarif Dalam Enkripsi Token." },
  { "en": "Apa Itu Token Change Power?", "id": "Token Ubah Batas Daya Meter." },
  { "en": "Apa Itu Clear Tamper Token?", "id": "Token Hapus Status Periksa Meter." },
  { "en": "Apa Itu Engineering Token Meter?", "id": "Token Khusus Pengujian Pabrikan Meter." },
  { "en": "Apa Itu DNP3 Integrity Poll?", "id": "Permintaan Data Lengkap Dari Master." },
  { "en": "Apa Itu DNP3 Event Poll?", "id": "Permintaan Data Perubahan Saja Master." },
  { "en": "Apa Itu Unsolicited Message DNP3?", "id": "RTU Kirim Data Tanpa Diminta." },
  { "en": "Apa Itu DNP3 Object Group?", "id": "Pengelompokan Tipe Data Protokol DNP3." },
  { "en": "Apa Itu DNP3 Variation?", "id": "Format Spesifik Data Dalam Grup." },
  { "en": "Apa Itu Modbus Register Address?", "id": "Alamat Memori Data Protokol Modbus." },
  { "en": "Apa Itu Modbus Function Code?", "id": "Jenis Perintah Baca Tulis Modbus." },
  { "en": "Apa Itu Modbus Exception Code?", "id": "Kode Error Balasan Dari Slave." },
  { "en": "Apa Itu Holding Register Modbus?", "id": "Data Analog Baca Tulis Modbus." },
  { "en": "Apa Itu Input Register Modbus?", "id": "Data Analog Baca Saja Modbus." },
  { "en": "Apa Itu Coil Status Modbus?", "id": "Data Digital Baca Tulis Modbus." },
  { "en": "Apa Itu Input Status Modbus?", "id": "Data Digital Baca Saja Modbus." },
  { "en": "Apa Itu RS485 Termination Resistor?", "id": "Resistor Ujung Kabel Data Serial." },
  { "en": "Apa Itu RS485 Bias Resistor?", "id": "Resistor Jaga Tegangan Jalur Diam." },
  { "en": "Apa Itu Baud Rate Serial?", "id": "Kecepatan Kirim Bit Data Serial." },
  { "en": "Apa Itu Parity Check Bit?", "id": "Bit Cek Kesalahan Data Sederhana." },
  { "en": "Apa Itu Stop Bit Serial?", "id": "Bit Penanda Akhir Paket Data." },
  { "en": "Apa Itu Half Duplex Communication?", "id": "Komunikasi Dua Arah Bergantian Waktu." },
  { "en": "Apa Itu Full Duplex Communication?", "id": "Komunikasi Dua Arah Bersamaan Waktu." },
  { "en": "Apa Itu Fiber Optic Multimode?", "id": "Serat Optik Inti Besar Pendek." },
  { "en": "Apa Itu Fiber Optic Singlemode?", "id": "Serat Optik Inti Kecil Jauh." },
  { "en": "Apa Itu Optical Power Budget?", "id": "Batas Rugi Cahaya Yang Diizinkan." },
  { "en": "Apa Itu Splicing Loss Limit?", "id": "Batas Rugi Sambungan Las Fiber." },
  { "en": "Apa Itu Macro Bending Loss?", "id": "Rugi Cahaya Akibat Kabel Ditekuk." },
  { "en": "Apa Itu OTDR Dead Zone?", "id": "Jarak Buta Awal Pengukuran OTDR." },
  { "en": "Apa Itu Pulse Width OTDR?", "id": "Lebar Pulsa Cahaya Pengukuran OTDR." },
  { "en": "Apa Itu Refractive Index Fiber?", "id": "Indeks Bias Kaca Serat Optik." },
  { "en": "Apa Itu Backscatter Coefficient?", "id": "Pantulan Balik Cahaya Dalam Fiber." },
  { "en": "Apa Itu Chromatic Dispersion Fiber?", "id": "Pelebaran Pulsa Cahaya Akibat Warna." },
  { "en": "Apa Itu Polarization Mode Dispersion?", "id": "Dispersi Akibat Beda Polarisasi Cahaya." },
  { "en": "Apa Itu Wavelength Division Multiplexing?", "id": "Banyak Warna Cahaya Satu Kabel." },
  { "en": "Apa Itu CWDM Technology?", "id": "WDM Jarak Kanal Lebar Murah." },
  { "en": "Apa Itu DWDM Technology?", "id": "WDM Jarak Kanal Rapat Kapasitas." },
  { "en": "Apa Itu Optical Amplifier EDFA?", "id": "Penguat Sinyal Cahaya Tanpa Listrik." },
  { "en": "Apa Itu Raman Amplifier?", "id": "Penguat Optik Efek Hamburan Raman." },
  { "en": "Apa Itu Dark Fiber Rent?", "id": "Sewa Kabel Optik Tanpa Perangkat." },
  { "en": "Apa Itu Hydrophobicity Class HC1?", "id": "Sifat Tolak Air Paling Baik." },
  { "en": "Apa Itu Hydrophobicity Class HC7?", "id": "Sifat Tolak Air Paling Buruk." },
  { "en": "Apa Itu Pollution Layer Resistance?", "id": "Tahanan Lapisan Kotoran Basah Isolator." },
  { "en": "Apa Itu Leakage Current Surge?", "id": "Lonjakan Arus Bocor Saat Hujan." },
  { "en": "Apa Itu Dry Band Arcing?", "id": "Busur Api Kecil Pita Kering." },
  { "en": "Apa Itu Tracking Erosion Test?", "id": "Uji Jejak Karbon Dan Kikisan." },
  { "en": "Apa Itu Salt Fog Test?", "id": "Uji Kabut Garam Isolator Polimer." },
  { "en": "Apa Itu Steep Front Impulse?", "id": "Gelombang Petir Muka Sangat Curam." },
  { "en": "Apa Itu Composite Insulator Aging?", "id": "Penuaan Karet Silikon Akibat UV." },
  { "en": "Apa Itu Brittle Fracture Rod?", "id": "Patah Getas Batang Fiber Glass." },
  { "en": "Apa Itu Corona Ring Design?", "id": "Bentuk Cincin Perata Medan Listrik." },
  { "en": "Apa Itu Grading Ring Function?", "id": "Mengurangi Tegangan Pikul Piringan Pertama." },
  { "en": "Apa Itu Vibration Damper Placement?", "id": "Posisi Pasang Peredam Getaran Kabel." },
  { "en": "Apa Itu Stockbridge Damper Frequency?", "id": "Frekuensi Resonansi Peredam Getaran Kabel." },
  { "en": "Apa Itu Spacer Damper System?", "id": "Pemisah Kabel Berkas Peredam Getar." },
  { "en": "Apa Itu Sub-Conductor Oscillation?", "id": "Getaran Antar Kabel Dalam Berkas." },
  { "en": "Apa Itu Galloping Conductor Amplitude?", "id": "Ayunan Besar Kabel Akibat Es." },
  { "en": "Apa Itu High Impedance Fault?", "id": "Gangguan Tanah Kontak Tidak Sempurna." },
  { "en": "Apa Itu Down Conductor Tree?", "id": "Kabel Putus Jatuh Ke Pohon." },
  { "en": "Apa Itu Arcing Ground Fault?", "id": "Busur Api Tanah Putus Nyala." },
  { "en": "Apa Itu Sensitive Earth Fault?", "id": "Proteksi Tanah Arus Sangat Kecil." },
  { "en": "Apa Itu Broken Conductor Detection?", "id": "Deteksi Rasio Arus Urutan Negatif." },
  { "en": "Apa Itu Fuse Saving Scheme?", "id": "Recloser Cepat Sebelum Sekring Putus." },
  { "en": "Apa Itu Fuse Blowing Scheme?", "id": "Sekring Putus Sebelum Recloser Trip." },
  { "en": "Apa Itu Loop Automation Scheme?", "id": "Otomatisasi Manuver Jaringan Loop Distribusi." },
  { "en": "Apa Itu Peer to Peer Logic?", "id": "Komunikasi Langsung Antar Recloser Cerdas." },
  { "en": "Apa Itu System Marginal Price?", "id": "Harga Listrik Pembangkit Termahal Operasi." },
  { "en": "Apa Itu Merit Order Effect?", "id": "Energi Murah Menggeser Pembangkit Mahal." },
  { "en": "Apa Itu Capacity Payment Mechanism?", "id": "Pembayaran Untuk Ketersediaan Daya Siap." },
  { "en": "Apa Itu Congestion Management Cost?", "id": "Biaya Mengatasi Keterbatasan Kapasitas Transmisi." },
  { "en": "Apa Itu Transmission Loss Factor?", "id": "Faktor Koreksi Rugi Daya Pengiriman." },
  { "en": "Apa Itu Black Start Service?", "id": "Jasa Menghidupkan Grid Dari Padam." },
  { "en": "Apa Itu Frequency Regulation Service?", "id": "Jasa Menjaga Stabilitas Frekuensi Grid." },
  { "en": "Apa Itu Spinning Reserve Market?", "id": "Pasar Jual Beli Cadangan Putar." },
  { "en": "Apa Itu Demand Side Response?", "id": "Pelanggan Mengurangi Beban Saat Puncak." },
  { "en": "Apa Itu Smart Grid Aggregator?", "id": "Pengumpul Beban Kecil Jadi Satu." },
  { "en": "Apa Itu Virtual Power Plant?", "id": "Gabungan Pembangkit Kecil Terkontrol Pusat." },
  { "en": "Apa Itu Grid Inertia Constant?", "id": "Total Energi Kinetik Sistem Tenaga." },
  { "en": "Apa Itu Synthetic Inertia Control?", "id": "Inverter Meniru Sifat Inersia Generator." },
  { "en": "Apa Itu Fast Frequency Response?", "id": "Respon Baterai Cepat Terhadap Frekuensi." },
  { "en": "Apa Itu Under Frequency Scheme?", "id": "Tahapan Pelepasan Beban Frekuensi Rendah." },
  { "en": "Apa Itu Rate Of Change Frequency?", "id": "Kecepatan Perubahan Frekuensi Per Detik." },
  { "en": "Apa Itu Voltage Collapse Point?", "id": "Titik Kritis Tegangan Sistem Runtuh." },
  { "en": "Apa Itu PV Curve Analysis?", "id": "Analisis Hubungan Daya Dan Tegangan." },
  { "en": "Apa Itu QV Curve Analysis?", "id": "Analisis Hubungan Reaktif Dan Tegangan." },
  { "en": "Apa Itu Load Tap Changer Blocking?", "id": "Mencegah Tap Berubah Saat Runtuh." },
  { "en": "Apa Itu Capacitor Bank Switching?", "id": "Masuk Keluar Kapasitor Jaga Tegangan." },
  { "en": "Apa Itu Shunt Reactor Switching?", "id": "Masuk Keluar Reaktor Jaga Tegangan." },
  { "en": "Apa Itu Static Var Compensator?", "id": "Alat Kompensasi Reaktif Cepat Thyristor." },
  { "en": "Apa Itu Thyristor Controlled Reactor?", "id": "Induktor Variabel Kendali Sudut Fasa." },
  { "en": "Apa Itu Thyristor Switched Capacitor?", "id": "Kapasitor Disaklar Cepat Tanpa Transien." },
  { "en": "Apa Itu STATCOM Voltage Control?", "id": "Inverter Sumber Tegangan Pengatur Reaktif." },
  { "en": "Apa Itu UPFC Power Flow?", "id": "Pengendali Aliran Daya Paling Lengkap." },
  { "en": "Apa Itu Series Compensation Spark Gap?", "id": "Pelindung Kapasitor Seri Saat Gangguan." },
  { "en": "Apa Itu Subsynchronous Resonance Risk?", "id": "Risiko Osilasi Antara Turbin Kapasitor." },
  { "en": "Apa Itu Torsional Stress Monitoring?", "id": "Pantau Tekanan Mekanis Poros Turbin." },
  { "en": "Apa Itu Generator Breaker Failure?", "id": "Kegagalan Pemutus Arus Generator Buka." },
  { "en": "Apa Itu Generator Negative Sequence?", "id": "Arus Tak Seimbang Pemanas Rotor." },
  { "en": "Apa Itu Generator Loss Of Field?", "id": "Hilangnya Arus Penguat Medan Rotor." },
  { "en": "Apa Itu Generator Reverse Power?", "id": "Daya Balik Memutar Generator Motor." },
  { "en": "Apa Itu Generator Inadvertent Energization?", "id": "Tegangan Masuk Saat Generator Mati." },
  { "en": "Apa Itu Generator Stator Ground?", "id": "Hubung Singkat Lilitan Stator Tanah." },
  { "en": "Apa Itu Generator Rotor Ground?", "id": "Hubung Singkat Lilitan Medan Tanah." },
  { "en": "Apa Itu Generator Over Excitation?", "id": "Arus Medan Berlebih Pemanas Rotor." },
  { "en": "Apa Itu Generator Over Voltage?", "id": "Tegangan Terminal Melebihi Batas Isolasi." },
  { "en": "Apa Itu Generator Thermal Overload?", "id": "Pemanasan Stator Akibat Arus Beban." },
  { "en": "Apa Itu Pole Slip Protection?", "id": "Deteksi Lepas Langkah Sinkronisasi Rotor." },
  { "en": "Apa Itu Out Of Step Blocking?", "id": "Mencegah Trip Saat Ayunan Stabil." },
  { "en": "Apa Itu Sequential Tripping Logic?", "id": "Urutan Stop Turbin Sebelum Breaker." },
  { "en": "Apa Itu Transformer Differential Slope?", "id": "Kemiringan Kurva Bias Relay Diferensial." },
  { "en": "Apa Itu Transformer Harmonic Restraint?", "id": "Menahan Trip Akibat Arus Inrush." },
  { "en": "Apa Itu Transformer Overfluxing Protection?", "id": "Proteksi Kejenuhan Inti V Per Hz." },
  { "en": "Apa Itu High Impedance REF?", "id": "REF Stabil Terhadap Saturasi CT." },
  { "en": "Apa Itu Low Impedance REF?", "id": "REF Berbasis Algoritma Relay Numerik." },
  { "en": "Apa Itu Buchholz Relay Gas?", "id": "Akumulasi Gas Akibat Gangguan Kecil." },
  { "en": "Apa Itu Buchholz Relay Surge?", "id": "Aliran Minyak Cepat Gangguan Besar." },
  { "en": "Apa Itu Sudden Pressure Relay?", "id": "Deteksi Kenaikan Tekanan Sangat Cepat." },
  { "en": "Apa Itu Oil Temperature Trip?", "id": "Trip Akibat Suhu Minyak Tinggi." },
  { "en": "Apa Itu Winding Temperature Trip?", "id": "Trip Akibat Suhu Lilitan Tinggi." },
  { "en": "Apa Itu Oil Level Low Trip?", "id": "Trip Akibat Minyak Sangat Rendah." },
  { "en": "Apa Itu Fire Protection Trip?", "id": "Trip Akibat Deteksi Kebakaran Trafo." },
  { "en": "Apa Itu Busbar Check Zone?", "id": "Zona Verifikasi Keseluruhan Rel Daya." },
  { "en": "Apa Itu Busbar Discriminating Zone?", "id": "Zona Pemilih Bagian Busbar Terganggu." },
  { "en": "Apa Itu CT Supervision Relay?", "id": "Deteksi Kabel CT Terbuka Putus." },
  { "en": "Apa Itu End Fault Protection?", "id": "Gangguan Antara CT Dan Breaker." },
  { "en": "Apa Itu Blind Spot Protection?", "id": "Area Tak Tercover CT Utama." },
  { "en": "Apa Itu Distance Protection Zone 1?", "id": "Trip Instan 80 Persen Saluran." },
  { "en": "Apa Itu Distance Protection Zone 2?", "id": "Trip Tunda Ujung Saluran Depan." },
  { "en": "Apa Itu Distance Protection Zone 3?", "id": "Trip Tunda Jarak Jauh Cadangan." },
  { "en": "Apa Itu Fuse Failure Blocking?", "id": "Blokir Trip Saat Sekring VT Putus." },
  { "en": "Apa Itu Current Reversal Logic?", "id": "Cegah Trip Salah Arus Balik." },
  { "en": "Apa Itu Echo Logic Function?", "id": "Memantulkan Sinyal Trip Ke Pengirim." },
  { "en": "Apa Itu Stub Bus Protection?", "id": "Proteksi Area CT Saat Line Off." },
  { "en": "Apa Itu Broken Conductor Detection?", "id": "Deteksi Fasa Putus Tanpa Ground." },
  { "en": "Apa Itu Auto Reclose Dead Time?", "id": "Waktu Tunggu Sebelum Tutup Balik." },
  { "en": "Apa Itu Auto Reclose Reclaim Time?", "id": "Waktu Reset Setelah Sukses Tutup." },
  { "en": "Apa Itu Synchrocheck Angle Limit?", "id": "Batas Beda Sudut Izin Tutup." },
  { "en": "Apa Itu Synchrocheck Voltage Limit?", "id": "Batas Beda Tegangan Izin Tutup." },
  { "en": "Apa Itu Synchrocheck Slip Limit?", "id": "Batas Beda Frekuensi Izin Tutup." },
  { "en": "Apa Itu Line Differential 87L?", "id": "Banding Arus Masuk Keluar Saluran." },
  { "en": "Apa Itu Fiber Optic Channel?", "id": "Media Komunikasi Diferensial Paling Cepat." },
  { "en": "Apa Itu Pilot Wire Channel?", "id": "Kabel Tembaga Khusus Sinyal Diferensial." },
  { "en": "Apa Itu Charge Comparison Protection?", "id": "Membandingkan Fasa Arus Tiap Siklus." },
  { "en": "Apa Itu Directional Comparison Blocking?", "id": "Blokir Trip Jika Gangguan Luar." },
  { "en": "Apa Itu Directional Comparison Unblocking?", "id": "Izin Trip Saat Sinyal Hilang." },
  { "en": "Apa Itu Permissive Overreach Transfer?", "id": "Trip Izin Sinyal Zona 2." },
  { "en": "Apa Itu Permissive Underreach Transfer?", "id": "Trip Izin Sinyal Zona 1." },
  { "en": "Apa Itu Intertrip Signal Send?", "id": "Mengirim Perintah Trip Ke Lawan." },
  { "en": "Apa Itu Intertrip Signal Receive?", "id": "Menerima Perintah Trip Dari Lawan." },
  { "en": "Apa Itu Lockout Relay 86?", "id": "Mengunci Sistem Pasca Gangguan Berat." },
  { "en": "Apa Itu DC Supply Supervision?", "id": "Monitor Tegangan Baterai Suplai Relay." },
  { "en": "Apa Itu Event Recorder Log?", "id": "Catatan Urutan Kejadian Gangguan Listrik." },
  { "en": "Apa Itu Disturbance Recorder Graph?", "id": "Grafik Gelombang Arus Tegangan Gangguan." },
  { "en": "Apa Itu Fault Locator Distance?", "id": "Perkiraan Jarak Gangguan Dari Gardu." },
  { "en": "Apa Itu Generator Negative Sequence?", "id": "Arus Unbalance Pemanas Rotor." },
  { "en": "Apa Itu Generator Loss Of Field?", "id": "Hilang Arus Penguat Medan." },
  { "en": "Apa Itu Generator Reverse Power?", "id": "Generator Berputar Jadi Motor." },
  { "en": "Apa Itu Generator Stator Ground?", "id": "Hubung Singkat Lilitan Tanah." },
  { "en": "Apa Itu Generator Rotor Ground?", "id": "Hubung Singkat Medan Tanah." },
  { "en": "Apa Itu Generator Over Excitation?", "id": "Arus Medan Berlebih Panas." },
  { "en": "Apa Itu Generator Over Voltage?", "id": "Tegangan Terminal Melebihi Batas." },
  { "en": "Apa Itu Generator Thermal Overload?", "id": "Pemanasan Stator Akibat Arus." },
  { "en": "Apa Itu Pole Slip Protection?", "id": "Deteksi Lepas Langkah Sinkron." },
  { "en": "Apa Itu Out Of Step Blocking?", "id": "Cegah Trip Ayunan Stabil." },
  { "en": "Apa Itu Sequential Tripping Logic?", "id": "Urutan Stop Turbin Breaker." },
  { "en": "Apa Itu Transformer Differential Slope?", "id": "Kemiringan Kurva Bias Relay." },
  { "en": "Apa Itu Transformer Harmonic Restraint?", "id": "Tahan Trip Arus Inrush." },
  { "en": "Apa Itu Transformer Overfluxing Protection?", "id": "Proteksi Kejenuhan Inti Besi." },
  { "en": "Apa Itu Restricted Earth Fault?", "id": "Proteksi Tanah Zona Terbatas." },
  { "en": "Apa Itu High Impedance REF?", "id": "Stabil Terhadap Saturasi CT." },
  { "en": "Apa Itu Low Impedance REF?", "id": "Berbasis Algoritma Relay Numerik." },
  { "en": "Apa Itu Buchholz Relay Gas?", "id": "Akumulasi Gas Gangguan Kecil." },
  { "en": "Apa Itu Buchholz Relay Surge?", "id": "Aliran Minyak Gangguan Besar." },
  { "en": "Apa Itu Pressure Relief Device?", "id": "Katup Buang Tekanan Tangki." },
  { "en": "Apa Itu Sudden Pressure Relay?", "id": "Deteksi Tekanan Naik Cepat." },
  { "en": "Apa Itu Oil Temperature Trip?", "id": "Trip Suhu Minyak Tinggi." },
  { "en": "Apa Itu Winding Temperature Trip?", "id": "Trip Suhu Lilitan Tinggi." },
  { "en": "Apa Itu Oil Level Low Trip?", "id": "Trip Minyak Sangat Rendah." },
  { "en": "Apa Itu Fire Protection Trip?", "id": "Trip Deteksi Kebakaran Trafo." },
  { "en": "Apa Itu Busbar Check Zone?", "id": "Verifikasi Keseluruhan Rel Daya." },
  { "en": "Apa Itu Busbar Discriminating Zone?", "id": "Pemilih Bagian Busbar Terganggu." },
  { "en": "Apa Itu CT Supervision Relay?", "id": "Deteksi Kabel CT Putus." },
  { "en": "Apa Itu Circuit Breaker Fail?", "id": "Logika Breaker Macet Buka." },
  { "en": "Apa Itu End Fault Protection?", "id": "Gangguan Antara CT Breaker." },
  { "en": "Apa Itu Blind Spot Protection?", "id": "Area Tak Tercover CT." },
  { "en": "Apa Itu Distance Protection Zone 1?", "id": "Trip Instan 80 Persen." },
  { "en": "Apa Itu Distance Protection Zone 2?", "id": "Trip Tunda Ujung Saluran." },
  { "en": "Apa Itu Distance Protection Zone 3?", "id": "Trip Tunda Jarak Jauh." },
  { "en": "Apa Itu Power Swing Blocking?", "id": "Blokir Trip Ayunan Daya." },
  { "en": "Apa Itu Switch Onto Fault?", "id": "Trip Instan Saat Menutup." },
  { "en": "Apa Itu Fuse Failure Blocking?", "id": "Blokir Trip Sekring Putus." },
  { "en": "Apa Itu Current Reversal Logic?", "id": "Cegah Trip Arus Balik." },
  { "en": "Apa Itu Weak Infeed Logic?", "id": "Logika Trip Sumber Lemah." },
  { "en": "Apa Itu Echo Logic Function?", "id": "Pantulkan Sinyal Trip Pengirim." },
  { "en": "Apa Itu Stub Bus Protection?", "id": "Proteksi Area CT Line." },
  { "en": "Apa Itu Broken Conductor Detection?", "id": "Deteksi Fasa Putus Mengambang." },
  { "en": "Apa Itu Auto Reclose Dead Time?", "id": "Waktu Tunggu Tutup Balik." },
  { "en": "Apa Itu Auto Reclose Reclaim Time?", "id": "Waktu Reset Sukses Tutup." },
  { "en": "Apa Itu Synchrocheck Angle Limit?", "id": "Batas Beda Sudut Tutup." },
  { "en": "Apa Itu Synchrocheck Voltage Limit?", "id": "Batas Beda Tegangan Tutup." },
  { "en": "Apa Itu Synchrocheck Slip Limit?", "id": "Batas Beda Frekuensi Tutup." },
  { "en": "Apa Itu Dead Bus Live Line?", "id": "Bus Mati Saluran Hidup." },
  { "en": "Apa Itu Dead Line Live Bus?", "id": "Saluran Mati Bus Hidup." },
  { "en": "Apa Itu Line Differential 87L?", "id": "Banding Arus Masuk Keluar." },
  { "en": "Apa Itu Fiber Optic Channel?", "id": "Media Komunikasi Diferensial Cepat." },
  { "en": "Apa Itu Pilot Wire Channel?", "id": "Kabel Tembaga Sinyal Diferensial." },
  { "en": "Apa Itu Charge Comparison Protection?", "id": "Bandingkan Fasa Arus Siklus." },
  { "en": "Apa Itu Directional Comparison Blocking?", "id": "Blokir Trip Gangguan Luar." },
  { "en": "Apa Itu Directional Comparison Unblocking?", "id": "Izin Trip Sinyal Hilang." },
  { "en": "Apa Itu Direct Transfer Trip?", "id": "Trip Langsung Tanpa Syarat." },
  { "en": "Apa Itu Intertrip Signal Send?", "id": "Kirim Perintah Trip Lawan." },
  { "en": "Apa Itu Intertrip Signal Receive?", "id": "Terima Perintah Trip Lawan." },
  { "en": "Apa Itu Lockout Relay 86?", "id": "Kunci Sistem Pasca Gangguan." },
  { "en": "Apa Itu Trip Circuit Supervision?", "id": "Monitor Kesiapan Rangkaian Trip." },
  { "en": "Apa Itu DC Supply Supervision?", "id": "Monitor Tegangan Baterai Relay." },
  { "en": "Apa Itu Disturbance Recorder Graph?", "id": "Grafik Gelombang Arus Tegangan." },
  { "en": "Apa Itu Fault Locator Distance?", "id": "Perkiraan Jarak Gangguan Gardu." },
  { "en": "Apa Itu Harmonic Analysis Meter?", "id": "Analisis Kandungan Harmonisa Listrik." },
  { "en": "Apa Itu Voltage Sag Log?", "id": "Catatan Tegangan Turun Sesaat." },
  { "en": "Apa Itu Load Limit Setting?", "id": "Pengaturan Batas Daya Maksimum." },
  { "en": "Apa Itu Relay Latching Valve?", "id": "Kontaktor Pemutus Arus Meter." },
  { "en": "Apa Itu Lithium Battery Meter?", "id": "Baterai Cadangan Jam Meter." },
  { "en": "Apa Itu Supercapacitor Backup RTC?", "id": "Kapasitor Cadangan Jam Padam." },
  { "en": "Apa Itu LCD Display Meter?", "id": "Layar Tampilan Angka Digital." },
  { "en": "Apa Itu Scroll Button Meter?", "id": "Tombol Geser Tampilan Menu." },
  { "en": "Apa Itu Infrared Interface Port?", "id": "Port Komunikasi Data Dekat." },
  { "en": "Apa Itu RS485 Communication Port?", "id": "Port Komunikasi Data Serial." },
  { "en": "Apa Itu Modem Module GPRS?", "id": "Modul Komunikasi Seluler Meter." },
  { "en": "Apa Itu SIM Card Slot?", "id": "Tempat Kartu Seluler Modem." },
  { "en": "Apa Itu Antenna External Meter?", "id": "Antena Penguat Sinyal Modem." },
  { "en": "Apa Itu Signal Strength Indicator?", "id": "Penunjuk Kekuatan Sinyal Modem." },
  { "en": "Apa Itu Mesh Network RF?", "id": "Jaringan Radio Antar Meter." },
  { "en": "Apa Itu Data Concentrator Unit?", "id": "Gerbang Pengumpul Data Meter." },
  { "en": "Apa Itu Backbone Network Metering?", "id": "Jaringan Utama Pengirim Data." },
  { "en": "Apa Itu Meter Firmware Update?", "id": "Pembaruan Perangkat Lunak Meter." },
  { "en": "Apa Itu Remote Disconnect Command?", "id": "Perintah Putus Listrik Pusat." },
  { "en": "Apa Itu Remote Connect Command?", "id": "Perintah Sambung Listrik Pusat." },
  { "en": "Apa Itu Load Shedding Command?", "id": "Perintah Kurangi Beban Pusat." },
  { "en": "Apa Itu Demand Response Signal?", "id": "Sinyal Kontrol Beban Puncak." },
  { "en": "Apa Itu Consumer In Home Display?", "id": "Layar Pemakaian Listrik Rumah." },
  { "en": "Apa Itu Prepayment Interface Unit?", "id": "Keypad Token Terpisah Meter." },
  { "en": "Apa Itu Split Meter Design?", "id": "Meter Tiang Keypad Rumah." },
  { "en": "Apa Itu MCU Metering Unit?", "id": "Unit Ukur Di Tiang." },
  { "en": "Apa Itu CIU Customer Interface?", "id": "Unit Keypad Di Rumah." },
  { "en": "Apa Itu PLC Communication Cable?", "id": "Kabel Listrik Media Data." },
  { "en": "Apa Itu Noise Filter PLC?", "id": "Penyaring Gangguan Sinyal Data." },
  { "en": "Apa Itu Phase Coupler PLC?", "id": "Penghubung Sinyal Antar Fasa." },
  { "en": "Apa Itu Signal Attenuation PLC?", "id": "Pelemahan Sinyal Data Kabel." },
  { "en": "Apa Itu Repeater PLC Signal?", "id": "Penguat Sinyal Data Jauh." },
  { "en": "Apa Itu Transformer Bypass PLC?", "id": "Alat Sinyal Lewati Trafo." },
  { "en": "Apa Itu Optical Probe USB?", "id": "Kabel Data Meter Laptop." },
  { "en": "Apa Itu Meter Validation Editing Estimation? (VEE)", "id": "Proses Validasi Dan Koreksi Data Meter." },
  { "en": "Apa Itu Billing Determinants?", "id": "Faktor Penentu Perhitungan Tagihan Listrik." },
  { "en": "Apa Itu Prorated Billing?", "id": "Tagihan Dihitung Proporsional Waktu Pemakaian." },
  { "en": "Apa Itu Unbilled Energy?", "id": "Energi Terpakai Belum Tertagih (Akhir Bulan)." },
  { "en": "Apa Itu Non-Technical Loss Calculation?", "id": "Perhitungan Susut Akibat Pencurian Atau Error." },
  { "en": "Apa Itu Energy Diversion?", "id": "Pengalihan Arus Listrik Tanpa Melalui Meter." },
  { "en": "Apa Itu Meter Bypass Method?", "id": "Menjamper Kabel Sebelum Masuk Meter." },
  { "en": "Apa Itu Phase Neutral Swap?", "id": "Menukar Kabel Fasa Dan Netral Meter." },
  { "en": "Apa Itu Foreign Ground?", "id": "Menggunakan Tanah Sebagai Netral Ilegal." },
  { "en": "Apa Itu Electro-Mechanical Meter Disk?", "id": "Piringan Aluminium Berputar Pada Meter Lama." },
  { "en": "Apa Itu Brake Magnet Meter?", "id": "Magnet Pengereman Putaran Piringan Meter." },
  { "en": "Apa Itu Current Coil Meter?", "id": "Kumparan Arus Penggerak Piringan Meter." },
  { "en": "Apa Itu Voltage Coil Meter?", "id": "Kumparan Tegangan Penggerak Piringan Meter." },
  { "en": "Apa Itu Cyclometer Register?", "id": "Pencatat Angka Mekanis Model Roda." },
  { "en": "Apa Itu Pulse Initiator?", "id": "Alat Penghasil Pulsa Dari Putaran." },
  { "en": "Apa Itu Solid State Meter?", "id": "Meter Listrik Elektronik Tanpa Bagian Bergerak." },
  { "en": "Apa Itu Hall Effect Current Sensor?", "id": "Sensor Arus Semikonduktor Efek Hall." },
  { "en": "Apa Itu Shunt Resistor Measurement?", "id": "Pengukuran Arus Menggunakan Tahanan Presisi." },
  { "en": "Apa Itu Rogowski Coil Meter?", "id": "Sensor Arus Udara Untuk Meter Elektronik." },
  { "en": "Apa Itu Metering Chip?", "id": "IC Khusus Perhitungan Energi Listrik." },
  { "en": "Apa Itu Metrology LED?", "id": "Lampu Kedip Indikator Kalibrasi Meter." },
  { "en": "Apa Itu Impulse Constant?", "id": "Jumlah Kedipan LED Per KWH." },
  { "en": "Apa Itu Accuracy Class 0.5S?", "id": "Kelas Akurasi Tinggi Industri Besar." },
  { "en": "Apa Itu Accuracy Class 0.2S?", "id": "Kelas Akurasi Sangat Tinggi Pembangkit." },
  { "en": "Apa Itu Burden Voltage Circuit?", "id": "Beban Daya Rangkaian Tegangan Meter." },
  { "en": "Apa Itu Burden Current Circuit?", "id": "Beban Daya Rangkaian Arus Meter." },
  { "en": "Apa Itu Starting Current Ist?", "id": "Arus Terkecil Meter Mulai Mengukur." },
  { "en": "Apa Itu No Load Condition?", "id": "Kondisi Tegangan Ada Tanpa Arus." },
  { "en": "Apa Itu Self-Heating Error?", "id": "Kesalahan Ukur Akibat Panas Internal." },
  { "en": "Apa Itu Temperature Coefficient Meter?", "id": "Perubahan Akurasi Akibat Suhu Lingkungan." },
  { "en": "Apa Itu Frequency Variation Error?", "id": "Kesalahan Akibat Frekuensi Tidak Stabil." },
  { "en": "Apa Itu Voltage Variation Error?", "id": "Kesalahan Akibat Tegangan Naik Turun." },
  { "en": "Apa Itu Harmonic Influence Error?", "id": "Kesalahan Akibat Gelombang Tidak Sinus." },
  { "en": "Apa Itu External Magnetic Field Error?", "id": "Kesalahan Akibat Medan Magnet Luar." },
  { "en": "Apa Itu Induction Type Meter?", "id": "Meter Menggunakan Prinsip Induksi Magnetik." },
  { "en": "Apa Itu Static Type Meter?", "id": "Nama Lain Meter Listrik Elektronik." },
  { "en": "Apa Itu Prepayment Meter Standard (STS)?", "id": "Spesifikasi Transfer Standar Token Listrik." },
  { "en": "Apa Itu Token Carrier?", "id": "Media Pembawa Kode Token (Kertas/SMS)." },
  { "en": "Apa Itu Key Management Centre?", "id": "Pusat Pengelola Kunci Enkripsi Token." },
  { "en": "Apa Itu Vending Unit?", "id": "Terminal Penjualan Token Listrik." },
  { "en": "Apa Itu Credit Dispensing Unit?", "id": "Mesin Server Pembuat Kode Token." },
  { "en": "Apa Itu Token Identifier (TID)?", "id": "Penanda Unik Setiap Transaksi Token." },
  { "en": "Apa Itu TID Rollover Date?", "id": "Tanggal Reset Penomoran Token (2024)." },
  { "en": "Apa Itu Base Date 1993?", "id": "Tahun Awal Perhitungan Waktu STS." },
  { "en": "Apa Itu Encryption Algorithm TEA?", "id": "Tiny Encryption Algorithm Untuk Token." },
  { "en": "Apa Itu Decryption Key?", "id": "Kunci Pembuka Kode Dalam Meter." },
  { "en": "Apa Itu Supply Group Code (SGC)?", "id": "Kode Wilayah Distribusi Listrik." },
  { "en": "Apa Itu Tariff Index?", "id": "Kode Tarif Tertanam Dalam Token." },
  { "en": "Apa Itu Key Revision Number (KRN)?", "id": "Versi Kunci Keamanan Meter STS." },
  { "en": "Apa Itu Manufacturer Code?", "id": "Kode Pabrikan Pembuat Meter Listrik." },
  { "en": "Apa Itu Load Switch Contactor?", "id": "Relay Pemutus Arus Dalam Meter." },
  { "en": "Apa Itu Latching Relay Meter?", "id": "Relay Hemat Energi Dua Posisi." },
  { "en": "Apa Itu UC3 Compliant?", "id": "Standar Kualitas Kontaktor Meter IEC." },
  { "en": "Apa Itu DLMS Blue Book?", "id": "Buku Standar Protokol COSEM Meter." },
  { "en": "Apa Itu DLMS Green Book?", "id": "Buku Standar Arsitektur DLMS." },
  { "en": "Apa Itu COSEM Objects?", "id": "Objek Data Standar Meter Pintar." },
  { "en": "Apa Itu OBIS Code Structure?", "id": "Struktur Kode Identifikasi Data Meter." },
  { "en": "Apa Itu Value Group A (Medium)?", "id": "Kode Jenis Energi (Listrik/Air/Gas)." },
  { "en": "Apa Itu Value Group B (Channel)?", "id": "Kode Kanal Nomor Saluran Meter." },
  { "en": "Apa Itu Value Group C (Physical)?", "id": "Kode Besaran Fisik (Arus/Tegangan)." },
  { "en": "Apa Itu Value Group D (Type)?", "id": "Kode Jenis Pengukuran (Integral/Instant)." },
  { "en": "Apa Itu Value Group E (Rate)?", "id": "Kode Tarif Atau Kategori Indeks." },
  { "en": "Apa Itu Value Group F (Period)?", "id": "Kode Periode Tagihan Data Billing." },
  { "en": "Apa Itu HLS Authentication?", "id": "Keamanan Tingkat Tinggi Meter Pintar." },
  { "en": "Apa Itu LLS Authentication?", "id": "Keamanan Tingkat Rendah Password Sederhana." },
  { "en": "Apa Itu Galois Counter Mode (GCM)?", "id": "Metode Enkripsi Data Meter DLMS." },
  { "en": "Apa Itu Ciphering Meter Data?", "id": "Pengacakan Data Meter Agar Aman." },
  { "en": "Apa Itu Key Wrap?", "id": "Membungkus Kunci Enkripsi Saat Transfer." },
  { "en": "Apa Itu Firmware Upgrade Image?", "id": "File Update Perangkat Lunak Meter." },
  { "en": "Apa Itu Image Activation?", "id": "Mengaktifkan Firmware Baru Setelah Download." },
  { "en": "Apa Itu Broadcast Resume?", "id": "Melanjutkan Kirim Data Ke Semua." },
  { "en": "Apa Itu Unicast Data?", "id": "Kirim Data Ke Satu Tujuan." },
  { "en": "Apa Itu Multicast Data?", "id": "Kirim Data Ke Banyak Tujuan." },
  { "en": "Apa Itu Data Concentrator Poll?", "id": "DCU Meminta Data Dari Meter." },
  { "en": "Apa Itu Meter Discovery?", "id": "Proses Mencari Meter Baru Jaringan." },
  { "en": "Apa Itu Topology Identification?", "id": "Memetakan Posisi Meter Dalam Jaringan." },
  { "en": "Apa Itu PLC Signal Noise?", "id": "Gangguan Frekuensi Pada Kabel Listrik." },
  { "en": "Apa Itu Attenuation Level PLC?", "id": "Tingkat Pelemahan Sinyal Kabel Panjang." },
  { "en": "Apa Itu Impedance Mismatch PLC?", "id": "Ketidakcocokan Impedansi Memantulkan Sinyal." },
  { "en": "Apa Itu Phase Coupling Unit?", "id": "Alat Menyeberangkan Sinyal Antar Fasa." },
  { "en": "Apa Itu Repeater Function?", "id": "Meter Meneruskan Sinyal Meter Lain." },
  { "en": "Apa Itu Routing Table PLC?", "id": "Peta Jalur Pengiriman Data Meter." },
  { "en": "Apa Itu Neighborhood Area Network?", "id": "Jaringan Lokal Meter Dalam Kawasan." },
  { "en": "Apa Itu Home Area Network?", "id": "Jaringan Perangkat Dalam Rumah Pelanggan." },
  { "en": "Apa Itu Wide Area Network?", "id": "Jaringan Jarak Jauh Ke Server." },
  { "en": "Apa Itu Backhaul Communication?", "id": "Komunikasi Dari DCU Ke Pusat." },
  { "en": "Apa Itu Last Mile Communication?", "id": "Komunikasi Dari DCU Ke Meter." },
  { "en": "Apa Itu Head End System (HES)?", "id": "Aplikasi Pusat Pengendali Meter Pintar." },
  { "en": "Apa Itu Meter Data Management (MDM)?", "id": "Sistem Analisis Dan Penyimpanan Data." },
  { "en": "Apa Itu Validation Rule?", "id": "Aturan Cek Kebenaran Data Meter." },
  { "en": "Apa Itu Estimation Rule?", "id": "Aturan Mengisi Data Yang Hilang." },
  { "en": "Apa Itu Editing Rule?", "id": "Aturan Koreksi Data Salah Manual." },
  { "en": "Apa Itu Virtual Metering?", "id": "Menghitung Total Dari Beberapa Meter." },
  { "en": "Apa Itu Net Metering Calculation?", "id": "Hitung Selisih Ekspor Impor Energi." },
  { "en": "Apa Itu Time of Use Schedule?", "id": "Jadwal Tarif Berdasarkan Jam Hari." },
  { "en": "Apa Itu Critical Peak Pricing?", "id": "Tarif Sangat Mahal Saat Kritis." },
  { "en": "Apa Itu Real Time Pricing?", "id": "Tarif Berubah Mengikuti Pasar Listrik." },
  { "en": "Apa Itu Peak Demand Reset?", "id": "Mengembalikan Nilai Beban Puncak Nol." },
  { "en": "Apa Itu DNP3 Object Group 1?", "id": "Data Input Digital Biner Satu Bit." },
  { "en": "Apa Itu DNP3 Object Group 10?", "id": "Data Output Kontrol Digital Biner." },
  { "en": "Apa Itu DNP3 Object Group 30?", "id": "Data Input Analog Nilai Pengukuran." },
  { "en": "Apa Itu DNP3 Object Group 40?", "id": "Data Output Kontrol Setpoint Analog." },
  { "en": "Apa Itu DNP3 Integrity Poll?", "id": "Permintaan Seluruh Data Dari Master." },
  { "en": "Apa Itu DNP3 Event Poll?", "id": "Permintaan Data Yang Berubah Saja." },
  { "en": "Apa Itu DNP3 Unsolicited Response?", "id": "RTU Kirim Data Tanpa Diminta." },
  { "en": "Apa Itu Modbus Function Code 01?", "id": "Membaca Status Output Coil Digital." },
  { "en": "Apa Itu Modbus Function Code 02?", "id": "Membaca Status Input Digital Diskrit." },
  { "en": "Apa Itu Modbus Function Code 03?", "id": "Membaca Nilai Holding Register Analog." },
  { "en": "Apa Itu Modbus Function Code 04?", "id": "Membaca Nilai Input Register Analog." },
  { "en": "Apa Itu Modbus Function Code 05?", "id": "Menulis Satu Output Coil Digital." },
  { "en": "Apa Itu Modbus Function Code 06?", "id": "Menulis Satu Nilai Register Analog." },
  { "en": "Apa Itu Protokol IEC 60870-5-101?", "id": "Komunikasi Telecontrol Melalui Kabel Serial." },
  { "en": "Apa Itu Protokol IEC 60870-5-103?", "id": "Komunikasi Khusus Peralatan Relay Proteksi." },
  { "en": "Apa Itu Protokol IEC 60870-5-104?", "id": "Komunikasi Telecontrol Melalui Jaringan Ethernet." },
  { "en": "Apa Itu Inter Control Center Protocol?", "id": "Pertukaran Data Antar Pusat Kontrol." },
  { "en": "Apa Itu Phasor Data Concentrator?", "id": "Pengumpul Data Fasor Dari PMU." },
  { "en": "Apa Itu Wide Area Monitoring?", "id": "Pemantauan Sistem Grid Area Luas." },
  { "en": "Apa Itu State Estimator SCADA?", "id": "Perhitungan Estimasi Kondisi Sistem Tenaga." },
  { "en": "Apa Itu Topology Processor SCADA?", "id": "Menentukan Status Sambungan Jaringan Listrik." },
  { "en": "Apa Itu Contingency Analysis N-1?", "id": "Simulasi Jika Satu Komponen Rusak." },
  { "en": "Apa Itu Automatic Generation Control?", "id": "Pengaturan Frekuensi Dan Daya Terpusat." },
  { "en": "Apa Itu Economic Dispatch Calculation?", "id": "Hitung Biaya Pembangkitan Paling Murah." },
  { "en": "Apa Itu Unit Commitment Schedule?", "id": "Jadwal Operasi Unit Pembangkit Listrik." },
  { "en": "Apa Itu Load Forecasting SCADA?", "id": "Prediksi Beban Listrik Jangka Pendek." },
  { "en": "Apa Itu Select Before Operate?", "id": "Konfirmasi Perintah Sebelum Eksekusi Kontrol." },
  { "en": "Apa Itu Direct Execute Command?", "id": "Perintah Kontrol Langsung Tanpa Konfirmasi." },
  { "en": "Apa Itu Double Point Indication?", "id": "Status Saklar Menggunakan Dua Bit." },
  { "en": "Apa Itu Single Point Indication?", "id": "Status Alarm Menggunakan Satu Bit." },
  { "en": "Apa Itu Time Tagging Data?", "id": "Pemberian Label Waktu Pada Data." },
  { "en": "Apa Itu Sequence Of Events?", "id": "Daftar Kejadian Urut Waktu Presisi." },
  { "en": "Apa Itu GPS Clock Synchronization?", "id": "Sinkronisasi Waktu Satelit Global Positioning." },
  { "en": "Apa Itu IRIG-B Time Signal?", "id": "Sinyal Waktu Standar Kabel Coaxial." },
  { "en": "Apa Itu Network Time Protocol?", "id": "Sinkronisasi Waktu Lewat Jaringan Komputer." },
  { "en": "Apa Itu Precision Time Protocol?", "id": "Sinkronisasi Waktu Ethernet Sangat Akurat." },
  { "en": "Apa Itu IEC 62351 Standard?", "id": "Standar Keamanan Siber Protokol Listrik." },
  { "en": "Apa Itu Role Based Access?", "id": "Hak Akses Sesuai Jabatan Pengguna." },
  { "en": "Apa Itu Firewall Substation Automation?", "id": "Penyaring Akses Jaringan Gardu Induk." },
  { "en": "Apa Itu VPN Secure Tunnel?", "id": "Jalur Komunikasi Terenkripsi Jarak Jauh." },
  { "en": "Apa Itu Intrusion Detection System?", "id": "Pendeteksi Serangan Hacker Pada Jaringan." },
  { "en": "Apa Itu Security Event Logging?", "id": "Pencatatan Aktivitas Keamanan Sistem SCADA." },
  { "en": "Apa Itu Malware Protection System?", "id": "Perlindungan Terhadap Virus Perangkat Lunak." },
  { "en": "Apa Itu Patch Management System?", "id": "Pengelolaan Pembaruan Keamanan Perangkat Lunak." },
  { "en": "Apa Itu PLC Scan Cycle?", "id": "Siklus Baca Input Proses Output." },
  { "en": "Apa Itu PLC Watchdog Timer?", "id": "Reset PLC Jika Program Macet." },
  { "en": "Apa Itu PLC Redundancy System?", "id": "Sistem PLC Ganda Saling Backup." },
  { "en": "Apa Itu Cold Standby PLC?", "id": "PLC Cadangan Perlu Dihidupkan Manual." },
  { "en": "Apa Itu Remote Input Output?", "id": "Modul IO Terpisah Jarak Jauh." },
  { "en": "Apa Itu HMI Tag Database?", "id": "Daftar Variabel Penghubung HMI PLC." },
  { "en": "Apa Itu Alarm Management HMI?", "id": "Pengaturan Tampilan Dan Prioritas Alarm." },
  { "en": "Apa Itu Trending Graph HMI?", "id": "Grafik Riwayat Data Waktu Nyata." },
  { "en": "Apa Itu Historical Data Storage?", "id": "Penyimpanan Data Jangka Panjang Server." },
  { "en": "Apa Itu SQL Database SCADA?", "id": "Basis Data Standar Penyimpanan SCADA." },
  { "en": "Apa Itu OPC Server Interface?", "id": "Perangkat Lunak Penghubung Protokol Berbeda." },
  { "en": "Apa Itu OPC Client Interface?", "id": "Aplikasi Yang Mengambil Data OPC." },
  { "en": "Apa Itu OPC Unified Architecture?", "id": "Standar OPC Modern Lintas Platform." },
  { "en": "Apa Itu OPC Data Access?", "id": "Standar OPC Lama Berbasis Windows." },
  { "en": "Apa Itu Industrial Ethernet Switch?", "id": "Hub Jaringan Tahan Lingkungan Industri." },
  { "en": "Apa Itu Managed Ethernet Switch?", "id": "Switch Yang Bisa Dikonfigurasi Pengguna." },
  { "en": "Apa Itu Unmanaged Ethernet Switch?", "id": "Switch Plug And Play Sederhana." },
  { "en": "Apa Itu VLAN Network Configuration?", "id": "Pemisahan Jaringan Virtual Dalam Switch." },
  { "en": "Apa Itu Port Mirroring Switch?", "id": "Menyalin Data Port Untuk Analisis." },
  { "en": "Apa Itu Rapid Spanning Tree?", "id": "Protokol Mencegah Loop Jaringan Cepat." },
  { "en": "Apa Itu Ring Network Topology?", "id": "Topologi Jaringan Melingkar Tahan Putus." },
  { "en": "Apa Itu Star Network Topology?", "id": "Topologi Terpusat Ke Satu Switch." },
  { "en": "Apa Itu Bus Network Topology?", "id": "Topologi Perangkat Terhubung Satu Kabel." },
  { "en": "Apa Itu Fiber Optic Singlemode?", "id": "Kabel Optik Jarak Jauh Inti Kecil." },
  { "en": "Apa Itu Fiber Optic Multimode?", "id": "Kabel Optik Jarak Pendek Inti Besar." },
  { "en": "Apa Itu SFP Transceiver Module?", "id": "Modul Optik Plug-in Pada Switch." },
  { "en": "Apa Itu Media Converter LAN?", "id": "Pengubah Sinyal Kabel Tembaga Optik." },
  { "en": "Apa Itu Serial To Ethernet?", "id": "Konverter Perangkat Serial Ke Jaringan." },
  { "en": "Apa Itu Protocol Gateway Device?", "id": "Penerjemah Bahasa Komunikasi Antar Sistem." },
  { "en": "Apa Itu RTU Processing Unit?", "id": "Otak Pemroses Data Terminal Remote." },
  { "en": "Apa Itu RTU Analog Input?", "id": "Saluran Baca Sinyal Sensor Kontinu." },
  { "en": "Apa Itu RTU Digital Input?", "id": "Saluran Baca Status Saklar Kontak." },
  { "en": "Apa Itu RTU Control Output?", "id": "Saluran Perintah Buka Tutup Saklar." },
  { "en": "Apa Itu Smart Grid Architecture?", "id": "Struktur Sistem Tenaga Listrik Cerdas." },
  { "en": "Apa Itu Outage Management System?", "id": "Sistem Penanganan Gangguan Padam Listrik." },
  { "en": "Apa Itu Geographic Information System?", "id": "Peta Digital Aset Jaringan Listrik." },
  { "en": "Apa Itu Fault Location Isolation?", "id": "Otomatisasi Lokalisasi Gangguan Dan Pemulihan." },
  { "en": "Apa Itu Volt Var Optimization?", "id": "Optimasi Tegangan Dan Daya Reaktif." },
  { "en": "Apa Itu Demand Response Program?", "id": "Pengurangan Beban Pelanggan Saat Puncak." },
  { "en": "Apa Itu Virtual Power Plant?", "id": "Pembangkit Tersebar Dikontrol Sebagai Satu." },
  { "en": "Apa Itu Microgrid Controller Unit?", "id": "Pengendali Operasi Pulau Jaringan Kecil." },
  { "en": "Apa Itu Energy Storage System?", "id": "Sistem Penyimpanan Energi Baterai Grid." },
  { "en": "Apa Itu Distributed Energy Resources?", "id": "Sumber Energi Kecil Tersebar Jaringan." },
  { "en": "Apa Itu Renewable Energy Integration?", "id": "Penggabungan Pembangkit Terbarukan Ke Grid." },
  { "en": "Apa Itu Smart Charging Station?", "id": "Stasiun Cas Mobil Listrik Terkoneksi." },
  { "en": "Apa Itu Smart Meter Infrastructure?", "id": "Sistem Meter Listrik Cerdas Terintegrasi." },
  { "en": "Apa Itu AMI Network Communication?", "id": "Jaringan Komunikasi Data Meter Cerdas." },
  { "en": "Apa Itu Head End System?", "id": "Pusat Pengumpul Data Dari Meter." },
  { "en": "Apa Itu Zigbee Communication Protocol?", "id": "Protokol Wireless Jarak Pendek Hemat." },
  { "en": "Apa Itu LoRaWAN Communication Protocol?", "id": "Protokol Wireless Jarak Jauh Hemat." },
  { "en": "Apa Itu NB-IoT Communication Protocol?", "id": "Protokol Seluler Untuk Perangkat IoT." },
  { "en": "Apa Itu Loss Of Load Expectation? (LOLE)", "id": "Perkiraan Lama Waktu Kekurangan Daya." },
  { "en": "Apa Itu Expected Energy Not Supplied? (EENS)", "id": "Perkiraan Total Energi Hilang Setahun." },
  { "en": "Apa Itu Generation Reserve Margin?", "id": "Selisih Kapasitas Pasok Dan Beban Puncak." },
  { "en": "Apa Itu Forced Outage Rate? (FOR)", "id": "Peluang Pembangkit Rusak Tiba-Tiba." },
  { "en": "Apa Itu Maintenance Outage Rate?", "id": "Persentase Waktu Pembangkit Pemeliharaan Terjadwal." },
  { "en": "Apa Itu N-1 Contingency Criterion?", "id": "Sistem Aman Meski Satu Komponen Hilang." },
  { "en": "Apa Itu N-2 Contingency Criterion?", "id": "Sistem Aman Meski Dua Komponen Hilang." },
  { "en": "Apa Itu Grid Inertia Constant?", "id": "Total Energi Kinetik Putar Sistem Grid." },
  { "en": "Apa Itu Rate Of Change Of Frequency?", "id": "Kecepatan Perubahan Frekuensi Saat Gangguan." },
  { "en": "Apa Itu Under Frequency Load Shedding?", "id": "Melepas Beban Bertahap Saat Frekuensi Jatuh." },
  { "en": "Apa Itu Voltage Stability Margin?", "id": "Jarak Operasi Aman Dari Runtuh Tegangan." },
  { "en": "Apa Itu QV Curve Sensitivity?", "id": "Sensitivitas Tegangan Terhadap Injeksi Reaktif." },
  { "en": "Apa Itu Voltage Collapse Mechanism?", "id": "Runtuhnya Tegangan Akibat Kurang Reaktif." },
  { "en": "Apa Itu Load Tap Changer Blocking?", "id": "Mencegah Tap Naik Saat Tegangan Runtuh." },
  { "en": "Apa Itu Automatic Volt-Var Control?", "id": "Pengaturan Tegangan Dan Reaktif Otomatis." },
  { "en": "Apa Itu Corona Extinction Voltage?", "id": "Tegangan Korona Padam Saat Diturunkan." },
  { "en": "Apa Itu Audible Noise Corona?", "id": "Suara Mendesis Akibat Pelepasan Korona." },
  { "en": "Apa Itu Radio Interference Voltage? (RIV)", "id": "Gangguan Frekuensi Radio Akibat Korona." },
  { "en": "Apa Itu Grading Ring Function?", "id": "Meratakan Distribusi Tegangan Isolator Gantung." },
  { "en": "Apa Itu Equivalent Salt Deposit Density?", "id": "Ukuran Kepadatan Garam Permukaan Isolator." },
  { "en": "Apa Itu Non Soluble Deposit Density?", "id": "Ukuran Kepadatan Debu Tak Larut." },
  { "en": "Apa Itu Hydrophobicity Class?", "id": "Tingkat Kemampuan Isolator Menolak Air." },
  { "en": "Apa Itu Leakage Current Monitor?", "id": "Alat Pantau Arus Bocor Isolator." },
  { "en": "Apa Itu Dry Band Arcing?", "id": "Busur Api Kecil Pita Kering Isolator." },
  { "en": "Apa Itu Composite Insulator Aging?", "id": "Penuaan Karet Silikon Akibat Sinar UV." },
  { "en": "Apa Itu Brittle Fracture Rod?", "id": "Patah Getas Batang Fiber Isolator." },
  { "en": "Apa Itu Zero Sequence Compensation?", "id": "Faktor Koreksi Impedansi Tanah Relay Jarak." },
  { "en": "Apa Itu Mutual Coupling Compensation?", "id": "Koreksi Induksi Antar Kabel Paralel." },
  { "en": "Apa Itu Load Encroachment Logic?", "id": "Mencegah Relay Jarak Trip Beban Berat." },
  { "en": "Apa Itu Blinder Impedance Characteristic?", "id": "Garis Batas Samping Karakteristik Mho." },
  { "en": "Apa Itu Switch Onto Fault Logic?", "id": "Trip Seketika Saat Menutup Ke Gangguan." },
  { "en": "Apa Itu Fuse Failure Blocking?", "id": "Blokir Trip Jarak Saat Sekring Putus." },
  { "en": "Apa Itu Current Reversal Guard?", "id": "Cegah Trip Salah Saat Arus Berbalik." },
  { "en": "Apa Itu Echo Logic Protection?", "id": "Memantulkan Sinyal Trip Ke Pengirim." },
  { "en": "Apa Itu Stub Bus Protection?", "id": "Proteksi Area CT Saat Line Terbuka." },
  { "en": "Apa Itu Transformer Vector Group Dyn5?", "id": "Delta Bintang Netral Geser 150 Derajat." },
  { "en": "Apa Itu Transformer Vector YNd11?", "id": "Bintang Netral Delta Geser 330 Derajat." },
  { "en": "Apa Itu Phase Shift 30 Degrees?", "id": "Geseran Fasa Standar Trafo Distribusi." },
  { "en": "Apa Itu Zigzag Transformer Function?", "id": "Trafo Pembuat Titik Netral Buatan." },
  { "en": "Apa Itu Scott-T Connection?", "id": "Konversi Tiga Fasa Menjadi Dua Fasa." },
  { "en": "Apa Itu Open Delta Connection?", "id": "Hubungan V-V Suplai Tiga Fasa." },
  { "en": "Apa Itu Tertiary Winding Function?", "id": "Lilitan Ketiga Untuk Suplai Beban Sendiri." },
  { "en": "Apa Itu Autotransformer Starter?", "id": "Metode Start Motor Kurangi Tegangan Trafo." },
  { "en": "Apa Itu Star-Delta Starter Timer?", "id": "Waktu Jeda Pindah Hubungan Bintang Segitiga." },
  { "en": "Apa Itu Soft Starter Bypass?", "id": "Kontaktor Pintas Setelah Motor Kecepatan Penuh." },
  { "en": "Apa Itu Variable Frequency Drive? (VFD)", "id": "Pengendali Kecepatan Motor Ubah Frekuensi." },
  { "en": "Apa Itu V/Hz Control Mode?", "id": "Kontrol Rasio Tegangan Frekuensi Konstan." },
  { "en": "Apa Itu Vector Control Mode?", "id": "Kontrol Torsi Dan Fluks Terpisah Presisi." },
  { "en": "Apa Itu Direct Torque Control?", "id": "Kontrol Torsi Langsung Tanpa Modulator PWM." },
  { "en": "Apa Itu Regenerative Braking VFD?", "id": "Mengembalikan Energi Rem Motor Ke Jaringan." },
  { "en": "Apa Itu Dynamic Braking Resistor?", "id": "Resistor Pembuang Energi Rem Jadi Panas." },
  { "en": "Apa Itu DC Injection Braking?", "id": "Suntik Arus DC Stator Untuk Mengerem." },
  { "en": "Apa Itu Harmonic Filter Passive?", "id": "Rangkaian LC Penjebak Frekuensi Harmonisa." },
  { "en": "Apa Itu Line Reactor VFD?", "id": "Induktor Input Peredam Harmonisa VFD." },
  { "en": "Apa Itu Load Reactor VFD?", "id": "Induktor Output Lindungi Kabel Motor." },
  { "en": "Apa Itu Motor Bearing Fluting?", "id": "Kerusakan Bantalan Akibat Arus Poros VFD." },
  { "en": "Apa Itu Shaft Grounding Ring?", "id": "Cincin Sikat Grounding Poros Motor." },
  { "en": "Apa Itu Insulated Bearing Motor?", "id": "Bantalan Isolasi Cegah Arus Sirkulasi." },
  { "en": "Apa Itu Polarization Index Test?", "id": "Rasio Megger 10 Menit Per 1 Menit." },
  { "en": "Apa Itu Hi-Pot Test Motor?", "id": "Uji Tahan Tegangan Tinggi Isolasi." },
  { "en": "Apa Itu Vibration Analysis Motor?", "id": "Diagnosa Kerusakan Mekanis Lewat Getaran." },
  { "en": "Apa Itu Thermography Inspection?", "id": "Deteksi Titik Panas Sambungan Listrik." },
  { "en": "Apa Itu Oil Analysis Trafo?", "id": "Uji Kualitas Fisik Kimia Minyak Isolasi." },
  { "en": "Apa Itu Dissolved Gas Analysis?", "id": "Analisis Gas Terlarut Diagnosa Gangguan." },
  { "en": "Apa Itu Furan Analysis?", "id": "Analisis Degradasi Kertas Isolasi Trafo." },
  { "en": "Apa Itu Corrosive Sulfur Oil?", "id": "Sulfur Reaktif Penyebab Korosi Tembaga." },
  { "en": "Apa Itu Interfacial Tension Oil?", "id": "Tegangan Permukaan Minyak Terhadap Air." },
  { "en": "Apa Itu Water Content Oil?", "id": "Kadar Air Dalam Minyak (ppm)." },
  { "en": "Apa Itu Acidity Number Oil?", "id": "Tingkat Keasaman Minyak Isolasi Trafo." },
  { "en": "Apa Itu Partial Discharge Location?", "id": "Menentukan Titik Sumber PD Dalam Trafo." },
  { "en": "Apa Itu Acoustic PD Detection?", "id": "Deteksi Suara Ultrasonik Peluahan Listrik." },
  { "en": "Apa Itu High Frequency CT?", "id": "Sensor Arus Frekuensi Tinggi PD." },
  { "en": "Apa Itu Transient Earth Voltage?", "id": "Sinyal PD Merambat Di Permukaan Panel." },
  { "en": "Apa Itu Cross Bonding Cable?", "id": "Menghilangkan Arus Sirkulasi Sheath Kabel." },
  { "en": "Apa Itu Link Box Cable?", "id": "Kotak Terminal Grounding Sheath Kabel." },
  { "en": "Apa Itu Sheath Voltage Limiter?", "id": "Arrester Pelindung Isolasi Sheath Kabel." },
  { "en": "Apa Itu Cable Fault Locator?", "id": "Alat Cari Lokasi Gangguan Kabel Tanah." },
  { "en": "Apa Itu Cable Thumper?", "id": "Alat Hentakan Tegangan Suara Gangguan." },
  { "en": "Apa Itu VLF Withstand Test?", "id": "Uji Kabel Tegangan Frekuensi Rendah." },
  { "en": "Apa Itu Distributed Temperature Sensing?", "id": "Sensor Suhu Serat Optik Sepanjang Kabel." },
  { "en": "Apa Itu Generator Capability Diagram?", "id": "Batas Operasi Daya Aktif Reaktif." },
  { "en": "Apa Itu Under Excited Limiter?", "id": "Mencegah Generator Lepas Sinkronisasi." },
  { "en": "Apa Itu Over Excited Limiter?", "id": "Mencegah Rotor Overheat Arus Lebih." },
  { "en": "Apa Itu Volts Per Hertz Limiter?", "id": "Mencegah Saturasi Inti Besi Generator." },
  { "en": "Apa Itu Stator Cooling Water Conductivity?", "id": "Ukuran Kemurnian Air Pendingin Stator." },
  { "en": "Apa Itu Hydrogen Seal Oil Pressure?", "id": "Tekanan Minyak Penahan Gas Hidrogen." },
  { "en": "Apa Itu Generator Purging Procedure?", "id": "Mengganti Udara Dengan CO2 Lalu H2." },
  { "en": "Apa Itu Shaft Grounding Brush?", "id": "Sikat Arang Buang Arus Poros." },
  { "en": "Apa Itu Rotor Flux Monitoring?", "id": "Deteksi Hubung Singkat Lilitan Rotor." },
  { "en": "Apa Itu Stator End Winding Vibration?", "id": "Getaran Ujung Lilitan Akibat Resonansi." },
  { "en": "Apa Itu Negative Sequence Current Capability?", "id": "Kemampuan Rotor Tahan Panas Unbalance." },
  { "en": "Apa Itu Generator Motoring Protection?", "id": "Mencegah Generator Menjadi Beban Motor." }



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
