<!DOCTYPE html>
<html lang="id">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DATA MAHASISWA</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #c1c2c6 0%, #100a17 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            background: rgb(170, 73, 73);
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(255, 249, 249, 0.3);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 30px;
            text-align: center;
        }

        .header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
        }

        .header p {
            font-size: 1.1em;
            opacity: 0.9;
        }

        .content {
            padding: 40px;
        }

        .form-section {
            background: #f8f9fa;
            padding: 30px;
            border-radius: 15px;
            margin-bottom: 30px;
        }

        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            margin-bottom: 20px;
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group.full-width {
            grid-column: 1 / -1;
        }

        .form-group label {
            display: block;
            font-weight: 600;
            margin-bottom: 8px;
            color: #333;
            font-size: 1em;
        }

        .form-group input {
            width: 100%;
            padding: 12px 15px;
            border: 2px solid #e0e0e0;
            border-radius: 10px;
            font-size: 1em;
            transition: all 0.3s;
        }

        .form-group input:focus {
            outline: none;
            border-color: #667eea;
            box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
        }

        .error {
            color: #e74c3c;
            font-size: 0.9em;
            margin-top: 5px;
            display: none;
        }

        .btn-group {
            display: flex;
            gap: 15px;
            margin-top: 20px;
        }

        button {
            padding: 15px 30px;
            border: none;
            border-radius: 10px;
            font-size: 1.1em;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
        }

        .btn-submit {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            flex: 1;
        }

        .btn-submit:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 20px rgba(102, 126, 234, 0.3);
        }

        .btn-reset {
            background: #f8f9fa;
            color: #333;
            border: 2px solid #e0e0e0;
        }

        .btn-reset:hover {
            background: #e9ecef;
        }

        .table-section {
            margin-top: 30px;
        }

        .table-section h2 {
            color: #667eea;
            margin-bottom: 20px;
            font-size: 1.8em;
        }

        .table-container {
            overflow-x: auto;
            border-radius: 15px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }

        table {
            width: 100%;
            border-collapse: collapse;
            background: white;
        }

        thead {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
        }

        th {
            padding: 15px;
            text-align: left;
            font-weight: 600;
            font-size: 1em;
        }

        tbody tr {
            border-bottom: 1px solid #e0e0e0;
            transition: all 0.3s;
        }

        tbody tr:hover {
            background: #f8f9fa;
        }

        tbody tr:last-child {
            border-bottom: none;
        }

        td {
            padding: 15px;
            color: #333;
        }

        .no-data {
            text-align: center;
            padding: 40px;
            color: #999;
            font-style: italic;
        }

        .btn-action {
            padding: 8px 15px;
            font-size: 0.9em;
            border-radius: 5px;
            cursor: pointer;
            border: none;
            margin-right: 5px;
        }

        .btn-edit {
            background: #ffc107;
            color: #333;
        }

        .btn-delete {
            background: #dc3545;
            color: white;
        }

        .btn-edit:hover,
        .btn-delete:hover {
            opacity: 0.8;
        }

        .success-alert {
            background: #d4edda;
            color: #155724;
            padding: 15px;
            border-radius: 10px;
            margin-bottom: 20px;
            border-left: 4px solid #28a745;
            display: none;
        }

        @media (max-width: 768px) {
            .form-row {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>

<body>
    <div class="container">
        <div class="header">
            <h1>📚 DATA MAHASISWA</h1>
            <h1>UNIVERSITAS PELITA BANGSA</h1>
        </div>

        <div class="content">
            <div class="success-alert" id="successAlert">
                ✓ Data berhasil ditambahkan!
            </div>

            <div class="form-section">
                <form id="mainForm">
                    <div class="form-row">
                        <div class="form-group">
                            <label for="nama">Nama Lengkap *</label>
                            <input type="text" id="nama" placeholder="Masukkan nama lengkap">
                            <div class="error" id="namaError">Nama harus diisi minimal 3 karakter</div>
                        </div>

                        <div class="form-group">
                            <label for="nim">NIM *</label>
                            <input type="text" id="nim" placeholder="Masukkan NIM">
                            <div class="error" id="nimError">NIM harus diisi dengan angka (minimal 5 digit)</div>
                        </div>
                    </div>

                    <div class="form-row">
                        <div class="form-group">
                            <label for="email">Email *</label>
                            <input type="email" id="email" placeholder="contoh@email.com">
                            <div class="error" id="emailError">Format email tidak valid</div>
                        </div>

                        <div class="form-group">
                            <label for="jurusan">Jurusan *</label>
                            <input type="text" id="jurusan" placeholder="Masukkan jurusan">
                            <div class="error" id="jurusanError">Jurusan harus diisi</div>
                        </div>
                    </div>

                    <div class="form-row">
                        <div class="form-group">
                            <label for="kelas">Kelas *</label>
                            <input type="text" id="kelas" placeholder="Contoh: 3A, 2B">
                            <div class="error" id="kelasError">Kelas harus diisi</div>
                        </div>

                        <div class="form-group">
                            <label for="nilai">Nilai *</label>
                            <input type="number" id="nilai" placeholder="Masukkan nilai (0-100)" min="0" max="100">
                            <div class="error" id="nilaiError">Nilai harus diisi antara 0-100</div>
                        </div>
                    </div>

                    <div class="form-row">
                        <div class="form-group full-width">
                            <label for="alamat">Alamat *</label>
                            <input type="text" id="alamat" placeholder="Masukkan alamat lengkap">
                            <div class="error" id="alamatError">Alamat harus diisi minimal 10 karakter</div>
                        </div>
                    </div>

                    <div class="btn-group">
                        <button type="submit" class="btn-submit">Tambah Data</button>
                        <button type="button" class="btn-reset" onclick="resetForm()">Reset Form</button>
                    </div>
                </form>
            </div>

            <div class="table-section">
                <h2>📋 Daftar Mahasiswa</h2>
                <div class="table-container">
                    <table id="dataTable">
                        <thead>
                            <tr>
                                <th>No</th>
                                <th>Nama</th>
                                <th>NIM</th>
                                <th>Email</th>
                                <th>Jurusan</th>
                                <th>Kelas</th>
                                <th>Nilai</th>
                                <th>Grade</th>
                                <th>Alamat</th>
                                <th>Aksi</th>
                            </tr>
                        </thead>
                        <tbody id="tableBody">
                            <tr>
                                <td colspan="10" class="no-data">Belum ada data mahasiswa. Silakan tambahkan data
                                    menggunakan form di atas.</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </div>
    </div>

    <script>
        // CLASS DATA - Mengelola data mahasiswa
        class MahasiswaData {
            constructor(nama, nim, email, jurusan, kelas, nilai, alamat) {
                this.id = Date.now();
                this.nama = nama;
                this.nim = nim;
                this.email = email;
                this.jurusan = jurusan;
                this.kelas = kelas;
                this.nilai = nilai;
                this.grade = this.calculateGrade(nilai);
                this.alamat = alamat;
                this.tanggalInput = new Date().toLocaleString('id-ID');
            }

            calculateGrade(nilai) {
                if (nilai >= 85) return 'A';
                if (nilai >= 70) return 'B';
                if (nilai >= 60) return 'C';
                if (nilai >= 50) return 'D';
                if (nilai >= 40) return 'E';
                return 'E';
            }

            getData() {
                return {
                    id: this.id,
                    nama: this.nama,
                    nim: this.nim,
                    email: this.email,
                    jurusan: this.jurusan,
                    kelas: this.kelas,
                    nilai: this.nilai,
                    grade: this.grade,
                    alamat: this.alamat,
                    tanggalInput: this.tanggalInput
                };
            }
        }

        // CLASS VIEW - Mengelola tampilan
        class MahasiswaView {
            showError(fieldId, show) {
                const errorElement = document.getElementById(fieldId + 'Error');
                const inputElement = document.getElementById(fieldId);

                if (show) {
                    errorElement.style.display = 'block';
                    inputElement.style.borderColor = '#e74c3c';
                } else {
                    errorElement.style.display = 'none';
                    inputElement.style.borderColor = '#e0e0e0';
                }
            }

            displayTable(dataArray) {
                const tableBody = document.getElementById('tableBody');

                if (dataArray.length === 0) {
                    tableBody.innerHTML = '<tr><td colspan="10" class="no-data">Belum ada data mahasiswa. Silakan tambahkan data menggunakan form di atas.</td></tr>';
                    return;
                }

                tableBody.innerHTML = '';
                dataArray.forEach((data, index) => {
                    const gradeColor = this.getGradeColor(data.grade);
                    const row = document.createElement('tr');
                    row.innerHTML = `
                        <td>${index + 1}</td>
                        <td>${data.nama}</td>
                        <td>${data.nim}</td>
                        <td>${data.email}</td>
                        <td>${data.jurusan}</td>
                        <td>${data.kelas}</td>
                        <td>${data.nilai}</td>
                        <td style="font-weight: bold; color: ${gradeColor}">${data.grade}</td>
                        <td>${data.alamat}</td>
                        <td>
                            <button class="btn-action btn-delete" onclick="deleteData(${data.id})">Hapus</button>
                        </td>
                    `;
                    tableBody.appendChild(row);
                });
            }

            getGradeColor(grade) {
                const colors = {
                    'A': '#28a745',
                    'B': '#17a2b8',
                    'C': '#ffc107',
                    'D': '#fd7e14',
                    'E': '#dc3545'
                };
                return colors[grade] || '#333';
            }

            showSuccessAlert() {
                const alert = document.getElementById('successAlert');
                alert.style.display = 'block';
                setTimeout(() => {
                    alert.style.display = 'none';
                }, 3000);
            }
        }

        // CLASS PROCESS - Mengelola validasi dan proses
        class MahasiswaProcess {
            constructor() {
                this.dataList = [];
            }

            validateNama(nama) {
                return nama.trim().length >= 3;
            }

            validateNIM(nim) {
                return /^\d{5,}$/.test(nim.trim());
            }

            validateEmail(email) {
                const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
                return emailRegex.test(email.trim());
            }

            validateJurusan(jurusan) {
                return jurusan.trim().length > 0;
            }

            validateKelas(kelas) {
                return kelas.trim().length > 0;
            }

            validateNilai(nilai) {
                const nilaiNum = parseFloat(nilai);
                return !isNaN(nilaiNum) && nilaiNum >= 0 && nilaiNum <= 100;
            }

            validateAlamat(alamat) {
                return alamat.trim().length >= 10;
            }

            validateAll(nama, nim, email, jurusan, kelas, nilai, alamat) {
                const errors = {};

                if (!this.validateNama(nama)) errors.nama = true;
                if (!this.validateNIM(nim)) errors.nim = true;
                if (!this.validateEmail(email)) errors.email = true;
                if (!this.validateJurusan(jurusan)) errors.jurusan = true;
                if (!this.validateKelas(kelas)) errors.kelas = true;
                if (!this.validateNilai(nilai)) errors.nilai = true;
                if (!this.validateAlamat(alamat)) errors.alamat = true;

                return errors;
            }

            addData(mahasiswaData) {
                this.dataList.push(mahasiswaData.getData());
            }

            deleteData(id) {
                this.dataList = this.dataList.filter(data => data.id !== id);
            }

            getAllData() {
                return this.dataList;
            }
        }

        // Inisialisasi objek
        const view = new MahasiswaView();
        const process = new MahasiswaProcess();

        // Event handler untuk form submit
        document.getElementById('mainForm').addEventListener('submit', function (e) {
            e.preventDefault();

            // Ambil nilai input
            const nama = document.getElementById('nama').value;
            const nim = document.getElementById('nim').value;
            const email = document.getElementById('email').value;
            const jurusan = document.getElementById('jurusan').value;
            const kelas = document.getElementById('kelas').value;
            const nilai = document.getElementById('nilai').value;
            const alamat = document.getElementById('alamat').value;

            // Validasi
            const errors = process.validateAll(nama, nim, email, jurusan, kelas, nilai, alamat);

            // Tampilkan/sembunyikan error
            view.showError('nama', errors.nama);
            view.showError('nim', errors.nim);
            view.showError('email', errors.email);
            view.showError('jurusan', errors.jurusan);
            view.showError('kelas', errors.kelas);
            view.showError('nilai', errors.nilai);
            view.showError('alamat', errors.alamat);

            // Jika tidak ada error, proses data
            if (Object.keys(errors).length === 0) {
                const mahasiswa = new MahasiswaData(nama, nim, email, jurusan, kelas, nilai, alamat);
                process.addData(mahasiswa);
                view.displayTable(process.getAllData());
                view.showSuccessAlert();
                document.getElementById('mainForm').reset();
            }
        });

        // Fungsi reset form
        function resetForm() {
            document.getElementById('mainForm').reset();
            view.showError('nama', false);
            view.showError('nim', false);
            view.showError('email', false);
            view.showError('jurusan', false);
            view.showError('kelas', false);
            view.showError('nilai', false);
            view.showError('alamat', false);
        }

        // Fungsi hapus data
        function deleteData(id) {
            if (confirm('Apakah Anda yakin ingin menghapus data ini?')) {
                process.deleteData(id);
                view.displayTable(process.getAllData());
            }
        }

        // Real-time validation
        document.getElementById('nama').addEventListener('input', function () {
            view.showError('nama', !process.validateNama(this.value));
        });

        document.getElementById('nim').addEventListener('input', function () {
            view.showError('nim', !process.validateNIM(this.value));
        });

        document.getElementById('email').addEventListener('input', function () {
            view.showError('email', !process.validateEmail(this.value));
        });

        document.getElementById('jurusan').addEventListener('input', function () {
            view.showError('jurusan', !process.validateJurusan(this.value));
        });

        document.getElementById('kelas').addEventListener('input', function () {
            view.showError('kelas', !process.validateKelas(this.value));
        });

        document.getElementById('nilai').addEventListener('input', function () {
            view.showError('nilai', !process.validateNilai(this.value));
        });

        document.getElementById('alamat').addEventListener('input', function () {
            view.showError('alamat', !process.validateAlamat(this.value));
        });
    </script>
</body>

</html>
