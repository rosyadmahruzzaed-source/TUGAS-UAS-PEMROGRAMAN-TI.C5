<!DOCTYPE html>
<html lang="id">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ZAED ROSYAD MAHRUZ</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            background: white;
            border-radius: 15px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 20px 30px;
            text-align: center;
        }

        .header-logo {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 20px;
            margin-bottom: 15px;
        }

        .header-logo img {
            width: 80px;
            height: 80px;
            object-fit: contain;
            background: white;
            padding: 5px;
            border-radius: 10px;
        }

        .header h1 {
            font-size: 2em;
            margin-bottom: 5px;
        }

        .header .subtitle {
            font-size: 0.9em;
            opacity: 0.95;
        }

        .content {
            padding: 30px;
        }

        .form-section {
            background: #f8f9fa;
            padding: 25px;
            border-radius: 10px;
            margin-bottom: 30px;
        }

        .form-section h2 {
            color: #667eea;
            margin-bottom: 20px;
            font-size: 1.5em;
        }

        .form-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 15px;
        }

        .form-group {
            margin-bottom: 15px;
        }

        label {
            display: block;
            margin-bottom: 5px;
            color: #333;
            font-weight: 600;
        }

        input,
        textarea {
            width: 100%;
            padding: 12px;
            border: 2px solid #ddd;
            border-radius: 8px;
            font-size: 16px;
            transition: border-color 0.3s;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        input[type="file"] {
            padding: 8px;
            cursor: pointer;
        }

        textarea {
            resize: vertical;
            min-height: 80px;
        }

        input:focus,
        textarea:focus {
            outline: none;
            border-color: #667eea;
        }

        .btn {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 12px 30px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-size: 16px;
            font-weight: 600;
            transition: transform 0.2s;
            margin-top: 10px;
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(102, 126, 234, 0.4);
        }

        .error {
            color: #e74c3c;
            font-size: 14px;
            margin-top: 5px;
        }

        .success {
            background: #d4edda;
            color: #155724;
            padding: 15px;
            border-radius: 8px;
            margin-bottom: 20px;
            border-left: 4px solid #28a745;
        }

        .table-wrapper {
            overflow-x: auto;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
            background: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
            min-width: 800px;
        }

        thead {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
        }

        th,
        td {
            padding: 15px;
            text-align: left;
        }

        tbody tr {
            border-bottom: 1px solid #eee;
            transition: background 0.2s;
        }

        tbody tr:hover {
            background: #f8f9fa;
        }

        .badge {
            padding: 5px 12px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: 600;
            display: inline-block;
        }

        .badge-a {
            background: #28a745;
            color: white;
        }

        .badge-b {
            background: #17a2b8;
            color: white;
        }

        .badge-c {
            background: #ffc107;
            color: #333;
        }

        .badge-d {
            background: #fd7e14;
            color: white;
        }

        .badge-e {
            background: #dc3545;
            color: white;
        }

        .stats {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-top: 30px;
        }

        .stat-card {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 20px;
            border-radius: 10px;
            text-align: center;
        }

        .stat-card h3 {
            font-size: 2em;
            margin-bottom: 10px;
        }

        .stat-card p {
            opacity: 0.9;
        }

        .empty-state {
            text-align: center;
            padding: 40px;
            color: #999;
        }

        .photo-cell {
            text-align: center;
        }

        .photo-cell img {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            object-fit: cover;
            border: 2px solid #667eea;
        }

        .no-photo {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            background: #e0e0e0;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            color: #999;
            font-size: 24px;
        }

        @media (max-width: 768px) {
            .form-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>

<body>
    <div class="container">
        <div class="header">
            <div class="header-logo">
                <img src="https://i.postimg.cc/k5MQPWVn/logo-upb.png" alt="Logo Universitas Pelita Bangsa">
                <div>
                    <h1> SISTEM PENDATAAN MAHASISWA</h1>
                    <p class="subtitle">Universitas Pelita Bangsa</p>
                </div>
            </div>
        </div>

        <div class="content">
            <!-- Form Input -->
            <div class="form-section">
                <h2>DATA MAHASISWA</h2>
                <div id="successMsg"></div>

                <form id="mahasiswaForm">
                    <div class="form-grid">
                        <div class="form-group">
                            <label for="nim">NIM *</label>
                            <input type="text" id="nim" placeholder="Masukkan NIM (min. 5 karakter)">
                            <div id="nimError" class="error"></div>
                        </div>

                        <div class="form-group">
                            <label for="nama">Nama Lengkap *</label>
                            <input type="text" id="nama" placeholder="Masukkan nama lengkap (min. 3 karakter)">
                            <div id="namaError" class="error"></div>
                        </div>

                        <div class="form-group">
                            <label for="umur">Umur *</label>
                            <input type="number" id="umur" min="15" max="100" placeholder="Masukkan umur">
                            <div id="umurError" class="error"></div>
                        </div>

                        <div class="form-group">
                            <label for="nilai">Nilai (0-100) *</label>
                            <input type="number" id="nilai" min="0" max="100" placeholder="Masukkan nilai">
                            <div id="nilaiError" class="error"></div>
                        </div>
                    </div>

                    <div class="form-group">
                        <label for="alamat">Alamat *</label>
                        <textarea id="alamat" placeholder="Masukkan alamat lengkap (min. 10 karakter)"></textarea>
                        <div id="alamatError" class="error"></div>
                    </div>

                    <div class="form-group">
                        <label for="foto">Foto Mahasiswa</label>
                        <input type="file" id="foto" accept="image/*">
                        <div id="fotoError" class="error"></div>
                    </div>

                    <button type="submit" class="btn">TAMBAH</button>
                </form>
            </div>

            <!-- Statistik -->
            <div class="stats">
                <div class="stat-card">
                    <h3 id="totalMahasiswa">0</h3>
                    <p>Total Mahasiswa</p>
                </div>
                <div class="stat-card">
                    <h3 id="rataRata">0</h3>
                    <p>Rata-rata Nilai</p>
                </div>
                <div class="stat-card">
                    <h3 id="rataUmur">0</h3>
                    <p>Rata-rata Umur</p>
                </div>
            </div>

            <!-- Tabel Data -->
            <div class="form-section" style="margin-top: 30px;">
                <h2>Daftar Mahasiswa</h2>
                <div class="table-wrapper">
                    <div id="tableContainer"></div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // CLASS DATA: Mahasiswa
        class Mahasiswa {
            constructor(nim, nama, umur, alamat, nilai, foto = null) {
                this.nim = nim;
                this.nama = nama;
                this.umur = umur;
                this.alamat = alamat;
                this.nilai = nilai;
                this.foto = foto;
            }

            getStatus() {
                if (this.nilai >= 80) return { grade: 'A', label: 'Sangat Baik', class: 'badge-a' };
                if (this.nilai >= 70) return { grade: 'B', label: 'Baik', class: 'badge-b' };
                if (this.nilai >= 60) return { grade: 'C', label: 'Cukup', class: 'badge-c' };
                if (this.nilai >= 50) return { grade: 'D', label: 'Kurang', class: 'badge-d' };
                return { grade: 'E', label: 'Gagal', class: 'badge-e' };
            }
        }

        // CLASS PROCESS: Proses Mahasiswa
        class ProsesMahasiswa {
            constructor() {
                this.daftarMahasiswa = [];
            }

            tambahMahasiswa(mahasiswa) {
                this.daftarMahasiswa.push(mahasiswa);
            }

            getDaftarMahasiswa() {
                return this.daftarMahasiswa;
            }

            hitungRataRata() {
                if (this.daftarMahasiswa.length === 0) return 0;
                const total = this.daftarMahasiswa.reduce((sum, mhs) => sum + mhs.nilai, 0);
                return (total / this.daftarMahasiswa.length).toFixed(2);
            }

            hitungRataUmur() {
                if (this.daftarMahasiswa.length === 0) return 0;
                const total = this.daftarMahasiswa.reduce((sum, mhs) => sum + mhs.umur, 0);
                return (total / this.daftarMahasiswa.length).toFixed(1);
            }

            getTotalMahasiswa() {
                return this.daftarMahasiswa.length;
            }
        }

        // CLASS VIEW: Tampilan
        class TampilanMahasiswa {
            static tampilkanTabel(daftarMahasiswa) {
                const container = document.getElementById('tableContainer');

                if (daftarMahasiswa.length === 0) {
                    container.innerHTML = '<div class="empty-state"><p>Belum ada data mahasiswa</p></div>';
                    return;
                }

                let html = `
                    <table>
                        <thead>
                            <tr>
                                <th>No</th>
                                <th>Foto</th>
                                <th>NIM</th>
                                <th>Nama</th>
                                <th>Umur</th>
                                <th>Alamat</th>
                                <th>Nilai</th>
                                <th>Status</th>
                            </tr>
                        </thead>
                        <tbody>
                `;

                daftarMahasiswa.forEach((mhs, index) => {
                    const status = mhs.getStatus();
                    const fotoHTML = mhs.foto
                        ? `<img src="${mhs.foto}" alt="Foto ${mhs.nama}">`
                        : `<div class="no-photo">👤</div>`;

                    html += `
                        <tr>
                            <td>${index + 1}</td>
                            <td class="photo-cell">${fotoHTML}</td>
                            <td>${mhs.nim}</td>
                            <td>${mhs.nama}</td>
                            <td>${mhs.umur} tahun</td>
                            <td>${mhs.alamat}</td>
                            <td>${mhs.nilai}</td>
                            <td><span class="badge ${status.class}">${status.grade} - ${status.label}</span></td>
                        </tr>
                    `;
                });

                html += '</tbody></table>';
                container.innerHTML = html;
            }

            static tampilkanStatistik(total, rataRata, rataUmur) {
                document.getElementById('totalMahasiswa').textContent = total;
                document.getElementById('rataRata').textContent = rataRata;
                document.getElementById('rataUmur').textContent = rataUmur;
            }

            static tampilkanPesanSukses(pesan) {
                const successMsg = document.getElementById('successMsg');
                successMsg.innerHTML = `<div class="success">${pesan}</div>`;
                setTimeout(() => {
                    successMsg.innerHTML = '';
                }, 3000);
            }
        }

        // CLASS VALIDASI: Validasi Input dengan Exception
        class Validasi {
            static validasiNIM(nim) {
                if (!nim.trim()) {
                    throw new Error('NIM tidak boleh kosong!');
                }
                if (nim.trim().length < 5) {
                    throw new Error('NIM minimal 5 karakter!');
                }
                return nim.trim();
            }

            static validasiNama(nama) {
                if (!nama.trim()) {
                    throw new Error('Nama tidak boleh kosong!');
                }
                if (nama.trim().length < 3) {
                    throw new Error('Nama minimal 3 karakter!');
                }
                return nama.trim();
            }

            static validasiUmur(umur) {
                const umurNum = parseInt(umur);
                if (isNaN(umurNum)) {
                    throw new Error('Umur harus berupa angka!');
                }
                if (umurNum < 15 || umurNum > 100) {
                    throw new Error('Umur harus antara 15-100 tahun!');
                }
                return umurNum;
            }

            static validasiAlamat(alamat) {
                if (!alamat.trim()) {
                    throw new Error('Alamat tidak boleh kosong!');
                }
                if (alamat.trim().length < 10) {
                    throw new Error('Alamat minimal 10 karakter!');
                }
                return alamat.trim();
            }

            static validasiNilai(nilai) {
                const nilaiNum = parseFloat(nilai);
                if (isNaN(nilaiNum)) {
                    throw new Error('Nilai harus berupa angka!');
                }
                if (nilaiNum < 0 || nilaiNum > 100) {
                    throw new Error('Nilai harus antara 0-100!');
                }
                return nilaiNum;
            }

            static validasiFoto(file) {
                if (!file) return null;

                const allowedTypes = ['image/jpeg', 'image/jpg', 'image/png', 'image/gif'];
                if (!allowedTypes.includes(file.type)) {
                    throw new Error('Format foto harus JPG, PNG, atau GIF!');
                }

                const maxSize = 2 * 1024 * 1024; // 2MB
                if (file.size > maxSize) {
                    throw new Error('Ukuran foto maksimal 2MB!');
                }

                return file;
            }
        }

        // Inisialisasi Program
        const proses = new ProsesMahasiswa();

        // Event Listener untuk Form
        document.getElementById('mahasiswaForm').addEventListener('submit', function (e) {
            e.preventDefault();

            // Reset error messages
            document.getElementById('nimError').textContent = '';
            document.getElementById('namaError').textContent = '';
            document.getElementById('umurError').textContent = '';
            document.getElementById('alamatError').textContent = '';
            document.getElementById('nilaiError').textContent = '';
            document.getElementById('fotoError').textContent = '';

            try {
                // Ambil nilai input
                const nimInput = document.getElementById('nim').value;
                const namaInput = document.getElementById('nama').value;
                const umurInput = document.getElementById('umur').value;
                const alamatInput = document.getElementById('alamat').value;
                const nilaiInput = document.getElementById('nilai').value;
                const fotoInput = document.getElementById('foto').files[0];

                // Validasi dengan exception handling
                const nim = Validasi.validasiNIM(nimInput);
                const nama = Validasi.validasiNama(namaInput);
                const umur = Validasi.validasiUmur(umurInput);
                const alamat = Validasi.validasiAlamat(alamatInput);
                const nilai = Validasi.validasiNilai(nilaiInput);
                const fotoFile = Validasi.validasiFoto(fotoInput);

                // Konversi foto ke Base64 jika ada
                if (fotoFile) {
                    const reader = new FileReader();
                    reader.onload = function (e) {
                        const foto = e.target.result;

                        // Buat objek mahasiswa baru dengan foto
                        const mahasiswa = new Mahasiswa(nim, nama, umur, alamat, nilai, foto);

                        // Tambahkan ke proses
                        proses.tambahMahasiswa(mahasiswa);

                        // Update tampilan
                        updateTampilan();
                    };
                    reader.readAsDataURL(fotoFile);
                } else {
                    // Buat objek mahasiswa baru tanpa foto
                    const mahasiswa = new Mahasiswa(nim, nama, umur, alamat, nilai);

                    // Tambahkan ke proses
                    proses.tambahMahasiswa(mahasiswa);

                    // Update tampilan
                    updateTampilan();
                }

                // Reset form
                document.getElementById('mahasiswaForm').reset();

            } catch (error) {
                // Tangani error validasi
                if (error.message.includes('NIM')) {
                    document.getElementById('nimError').textContent = error.message;
                } else if (error.message.includes('Nama')) {
                    document.getElementById('namaError').textContent = error.message;
                } else if (error.message.includes('Umur')) {
                    document.getElementById('umurError').textContent = error.message;
                } else if (error.message.includes('Alamat')) {
                    document.getElementById('alamatError').textContent = error.message;
                } else if (error.message.includes('Nilai')) {
                    document.getElementById('nilaiError').textContent = error.message;
                } else if (error.message.includes('foto') || error.message.includes('Format') || error.message.includes('Ukuran')) {
                    document.getElementById('fotoError').textContent = error.message;
                }
            }
        });

        // Fungsi untuk update tampilan
        function updateTampilan() {
            TampilanMahasiswa.tampilkanTabel(proses.getDaftarMahasiswa());
            TampilanMahasiswa.tampilkanStatistik(
                proses.getTotalMahasiswa(),
                proses.hitungRataRata(),
                proses.hitungRataUmur()
            );
            TampilanMahasiswa.tampilkanPesanSukses('✓ Data mahasiswa berhasil ditambahkan!');
        }

        // Inisialisasi tampilan awal
        TampilanMahasiswa.tampilkanTabel(proses.getDaftarMahasiswa());
        TampilanMahasiswa.tampilkanStatistik(0, 0, 0);
    </script>
</body>

</html># TUGAS-UAS-PEMROGRAMAN-TI.C5
