<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sistem Verifikasi Tiket</title>
    <!-- Library untuk Scanner QR/Barcode -->
    <script src="https://unpkg.com/html5-qrcode"></script>
    <!-- Library Tailwind CSS untuk styling yang rapi dan responsif -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        /* Styling tambahan untuk scanner box agar lebih rapi */
        #reader {
            width: 100%;
            border-radius: 0.5rem;
            overflow: hidden;
            border: 2px solid #e5e7eb !important;
        }
        #reader__scan_region {
            background-color: white;
        }
        #reader__dashboard_section_csr span {
            color: red !important;
        }
    </style>
</head>
<body class="bg-gray-100 text-gray-800 font-sans min-h-screen p-4 md:p-8">

    <div class="max-w-2xl mx-auto bg-white rounded-xl shadow-lg overflow-hidden">
        
        <!-- Header -->
        <div class="bg-blue-600 p-4 text-center">
            <h1 class="text-2xl font-bold text-white">Verifikasi Tiket Masuk</h1>
            <p class="text-blue-100 text-sm">Arahkan kamera ke Barcode/QR Code tiket</p>
        </div>

        <div class="p-6">
            <!-- Container Kamera Scanner -->
            <div id="reader" class="mb-6"></div>

            <!-- Alternatif: Input Manual untuk Testing -->
            <div class="mb-6 p-4 bg-gray-50 border border-gray-200 rounded-lg">
                <label class="block text-sm font-medium text-gray-700 mb-2">Atau Cek Manual (Untuk Testing):</label>
                <div class="flex gap-2">
                    <input type="text" id="manual-input" placeholder="Contoh: TIKET-001" class="flex-1 px-4 py-2 border border-gray-300 rounded-lg focus:ring-blue-500 focus:border-blue-500 uppercase">
                    <button onclick="checkManual()" class="bg-gray-800 text-white px-4 py-2 rounded-lg hover:bg-gray-700 transition">Cek</button>
                </div>
                <p class="text-xs text-gray-500 mt-2">Daftar tiket valid: TIKET-001, TIKET-002, TIKET-003, VIP-999</p>
            </div>

            <!-- Container Hasil Scan -->
            <div id="result-container" class="hidden p-4 rounded-lg text-center mb-6 border-2">
                <div id="result-icon" class="text-4xl mb-2"></div>
                <h2 id="result-title" class="text-xl font-bold mb-1"></h2>
                <p id="result-text" class="text-gray-700 mb-4"></p>
                <button onclick="resumeScan()" class="bg-blue-600 text-white px-6 py-2 rounded-lg font-semibold hover:bg-blue-700 shadow-md transition">
                    Scan Tiket Selanjutnya
                </button>
            </div>

            <!-- Tabel Riwayat (History) -->
            <div class="mt-8">
                <h3 class="text-lg font-bold text-gray-800 mb-3 border-b pb-2">Riwayat Pengunjung Masuk</h3>
                <div class="overflow-x-auto">
                    <table class="w-full text-left border-collapse">
                        <thead>
                            <tr class="bg-gray-100 text-gray-600 text-sm">
                                <th class="p-3 border-b">No</th>
                                <th class="p-3 border-b">Kode Tiket</th>
                                <th class="p-3 border-b">Waktu Masuk</th>
                            </tr>
                        </thead>
                        <tbody id="history-body">
                            <!-- Data riwayat akan muncul di sini -->
                            <tr>
                                <td colspan="3" class="p-4 text-center text-gray-400 italic">Belum ada tiket yang di-scan</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>

        </div>
    </div>

    <script>
        // --- 1. DATABASE & STATE ---
        // Daftar tiket yang dicetak dan dijual (Valid)
        const validTickets = new Set([
            "TIKET-001",
            "TIKET-002",
            "TIKET-003",
            "VIP-999"
        ]);

        // Menyimpan tiket yang sudah dipakai beserta waktu masuknya
        // Format: Key = Kode Tiket, Value = Waktu Scan
        const scannedTickets = new Map();

        // Menyimpan instance scanner kamera
        let html5QrcodeScanner;


        // --- 2. LOGIKA UTAMA VERIFIKASI ---
        function processTicketCode(decodedText) {
            // Ubah teks menjadi huruf besar semua agar tidak sensitif huruf besar/kecil
            const ticketCode = decodedText.trim().toUpperCase();

            const resultContainer = document.getElementById('result-container');
            const resultIcon = document.getElementById('result-icon');
            const resultTitle = document.getElementById('result-title');
            const resultText = document.getElementById('result-text');

            // Tampilkan container hasil
            resultContainer.classList.remove('hidden');

            // SKENARIO 1: Tiket Palsu / Tidak terdaftar
            if (!validTickets.has(ticketCode)) {
                resultContainer.className = "p-4 rounded-lg text-center mb-6 border-2 bg-red-50 border-red-300 text-red-800";
                resultIcon.innerHTML = "❌";
                resultTitle.innerText = "TIKET TIDAK VALID!";
                resultText.innerHTML = `Kode <b>${ticketCode}</b> tidak terdaftar di sistem.`;
                playSound('error');
                return;
            }

            // SKENARIO 2: Tiket Valid tapi SUDAH DIPAKAI
            if (scannedTickets.has(ticketCode)) {
                const scanTime = scannedTickets.get(ticketCode);
                resultContainer.className = "p-4 rounded-lg text-center mb-6 border-2 bg-yellow-50 border-yellow-300 text-yellow-800";
                resultIcon.innerHTML = "⚠️";
                resultTitle.innerText = "TIKET SUDAH DIGUNAKAN!";
                resultText.innerHTML = `Kode <b>${ticketCode}</b> sudah masuk pada:<br>${scanTime}`;
                playSound('warning');
                return;
            }

            // SKENARIO 3: Tiket Valid dan BARU
            // Dapatkan waktu saat ini
            const now = new Date();
            const timestamp = now.toLocaleTimeString('id-ID', { hour: '2-digit', minute: '2-digit', second: '2-digit' }) + ' WIB, ' + 
                              now.toLocaleDateString('id-ID', { day: 'numeric', month: 'short', year: 'numeric' });

            // Simpan ke database tiket yang sudah dipakai
            scannedTickets.set(ticketCode, timestamp);
            
            // Update UI Berhasil
            resultContainer.className = "p-4 rounded-lg text-center mb-6 border-2 bg-green-50 border-green-300 text-green-800";
            resultIcon.innerHTML = "✅";
            resultTitle.innerText = "AKSES DITERIMA!";
            resultText.innerHTML = `Kode <b>${ticketCode}</b> berhasil diverifikasi.<br><span class="text-sm text-green-600">Waktu: ${timestamp}</span>`;
            
            playSound('success');
            
            // Perbarui tabel riwayat di layar
            updateHistoryTable();
        }


        // --- 3. FUNGSI UNTUK KAMERA SCANNER ---
        function onScanSuccess(decodedText, decodedResult) {
            // Hentikan scanner sementara saat menampilkan hasil
            if (html5QrcodeScanner) {
                html5QrcodeScanner.pause(true);
            }
            // Sembunyikan div kamera agar fokus ke hasil
            document.getElementById('reader').style.display = 'none';
            
            processTicketCode(decodedText);
        }

        function onScanFailure(error) {
            // Berjalan terus-menerus saat kamera mencari barcode, abaikan saja errornya
        }

        function resumeScan() {
            // Sembunyikan hasil
            document.getElementById('result-container').classList.add('hidden');
            // Kosongkan input manual
            document.getElementById('manual-input').value = '';
            // Tampilkan kembali kamera dan lanjutkan scan
            document.getElementById('reader').style.display = 'block';
            if (html5QrcodeScanner) {
                html5QrcodeScanner.resume();
            }
        }

        // --- 4. FUNGSI TAMBAHAN (Manual Input & Tabel UI) ---
        function checkManual() {
            const input = document.getElementById('manual-input').value;
            if (input === '') {
                alert("Masukkan kode tiket terlebih dahulu!");
                return;
            }
            if (html5QrcodeScanner) {
                html5QrcodeScanner.pause(true);
            }
            document.getElementById('reader').style.display = 'none';
            processTicketCode(input);
        }

        function updateHistoryTable() {
            const tbody = document.getElementById('history-body');
            tbody.innerHTML = ''; // Bersihkan tabel

            if (scannedTickets.size === 0) {
                tbody.innerHTML = '<tr><td colspan="3" class="p-4 text-center text-gray-400 italic">Belum ada tiket yang di-scan</td></tr>';
                return;
            }

            let counter = 1;
            // Loop data tiket yang sudah dipakai dari belakang (terbaru di atas)
            const reversedKeys = Array.from(scannedTickets.keys()).reverse();
            
            for (const ticketCode of reversedKeys) {
                const timestamp = scannedTickets.get(ticketCode);
                const tr = document.createElement('tr');
                tr.className = "border-b hover:bg-gray-50";
                tr.innerHTML = `
                    <td class="p-3 text-sm">${counter}</td>
                    <td class="p-3 text-sm font-semibold text-blue-600">${ticketCode}</td>
                    <td class="p-3 text-sm text-gray-600">${timestamp}</td>
                `;
                tbody.appendChild(tr);
                counter++;
            }
        }

        // Fungsi efek suara sederhana menggunakan AudioContext API bawaan browser
        function playSound(type) {
            try {
                const ctx = new (window.AudioContext || window.webkitAudioContext)();
                const osc = ctx.createOscillator();
                const gain = ctx.createGain();
                
                osc.connect(gain);
                gain.connect(ctx.destination);
                
                if (type === 'success') {
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(800, ctx.currentTime);
                    osc.frequency.exponentialRampToValueAtTime(1200, ctx.currentTime + 0.1);
                    gain.gain.setValueAtTime(0.5, ctx.currentTime);
                    gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.2);
                    osc.start(ctx.currentTime);
                    osc.stop(ctx.currentTime + 0.2);
                } else {
                    osc.type = 'sawtooth';
                    osc.frequency.setValueAtTime(300, ctx.currentTime);
                    osc.frequency.exponentialRampToValueAtTime(150, ctx.currentTime + 0.2);
                    gain.gain.setValueAtTime(0.5, ctx.currentTime);
                    gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.3);
                    osc.start(ctx.currentTime);
                    osc.stop(ctx.currentTime + 0.3);
                }
            } catch (e) {
                console.log("Audio tidak didukung atau diblokir browser");
            }
        }

        // --- 5. INISIALISASI SAAT HALAMAN DIMUAT ---
        window.onload = function() {
            // Memulai kamera scanner
            html5QrcodeScanner = new Html5QrcodeScanner(
                "reader", 
                { 
                    fps: 10, 
                    qrbox: {width: 250, height: 250},
                    supportedScanTypes: [Html5QrcodeScanType.SCAN_TYPE_CAMERA]
                }, 
                false
            );
            html5QrcodeScanner.render(onScanSuccess, onScanFailure);

            // Menambahkan deteksi tombol "Enter" pada input manual
            document.getElementById('manual-input').addEventListener('keypress', function (e) {
                if (e.key === 'Enter') {
                    checkManual();
                }
            });
        };
    </script>
</body>
</html>

