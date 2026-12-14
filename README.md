<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Inventaris Perangkat Lab TKJ</title>
  <style>
    /* =========================================================
       1. DESAIN STYLESHEET (CSS NATIVE)
       Tema: Soft Pastel Pink Terang (Bright & Clean)
       ========================================================= */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      background-color: #fff1f2;
      color: #881337;
      padding: 20px;
      line-height: 1.5;
    }

    .container {
      max-width: 1100px;
      margin: 0 auto;
    }

    /* HEADER */
    header {
      background: linear-gradient(135deg, #ffe4e6, #fbcfe8);
      border: 1px solid #f472b6;
      padding: 25px;
      border-radius: 12px;
      margin-bottom: 25px;
      box-shadow: 0 4px 15px rgba(244, 114, 182, 0.15);
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 15px;
    }

    header h1 {
      font-size: 24px;
      color: #be185d;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    header p {
      color: #9d174d;
      font-size: 14px;
      margin-top: 5px;
    }

    /* DASHBOARD / CARD STATISTIK */
    .dashboard {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 15px;
      margin-bottom: 25px;
    }

    .card {
      background-color: #ffffff;
      border: 1px solid #fbcfe8;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 4px 12px rgba(251, 207, 232, 0.5);
    }

    .card h3 {
      font-size: 14px;
      color: #9d174d;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      margin-bottom: 10px;
    }

    .card .angka {
      font-size: 32px;
      font-weight: bold;
      color: #be185d;
    }

    .card-total { border-left: 4px solid #db2777; }
    .card-baik { border-left: 4px solid #059669; }
    .card-baik .angka { color: #047857; }
    .card-rusak { border-left: 4px solid #e11d48; }
    .card-rusak .angka { color: #be123c; }
    .card-persen { border-left: 4px solid #9333ea; }
    .card-persen .angka { color: #7e22ce; }

    /* TOOLBAR (SEARCH, FILTER, TOMBOL TAMBAH) */
    .toolbar {
      background-color: #ffffff;
      border: 1px solid #fbcfe8;
      padding: 15px 20px;
      border-radius: 10px;
      margin-bottom: 20px;
      display: flex;
      gap: 12px;
      flex-wrap: wrap;
      align-items: center;
      box-shadow: 0 2px 8px rgba(251, 207, 232, 0.4);
    }

    .search-box, .filter-box {
      flex: 1;
      min-width: 180px;
    }

    input, select {
      width: 100%;
      padding: 10px 14px;
      background-color: #fff1f2;
      border: 1px solid #f472b6;
      border-radius: 6px;
      color: #881337;
      font-size: 14px;
      outline: none;
    }

    input:focus, select:focus {
      border-color: #db2777;
      box-shadow: 0 0 0 2px rgba(219, 39, 119, 0.2);
    }

    /* TOMBOL (BUTTONS) */
    .btn {
      padding: 10px 18px;
      border: none;
      border-radius: 6px;
      font-weight: 600;
      font-size: 14px;
      cursor: pointer;
      transition: all 0.2s ease;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .btn-primary { background-color: #db2777; color: white; }
    .btn-primary:hover { background-color: #be185d; }
    .btn-reset { background-color: #f472b6; color: #ffffff; }
    .btn-reset:hover { background-color: #db2777; color: white; }
    .btn-edit { background-color: #f59e0b; color: white; padding: 6px 10px; font-size: 12px; }
    .btn-edit:hover { background-color: #d97706; }
    .btn-hapus { background-color: #e11d48; color: white; padding: 6px 10px; font-size: 12px; }
    .btn-hapus:hover { background-color: #be123c; }

    /* TABEL DATA */
    .table-responsive {
      overflow-x: auto;
      background-color: #ffffff;
      border: 1px solid #fbcfe8;
      border-radius: 10px;
      box-shadow: 0 4px 12px rgba(251, 207, 232, 0.5);
    }

    table {
      width: 100%;
      border-collapse: collapse;
      text-align: left;
    }

    th {
      background-color: #ffe4e6;
      color: #be185d;
      padding: 14px 16px;
      font-size: 13px;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      border-bottom: 2px solid #f472b6;
    }

    td {
      padding: 12px 16px;
      border-bottom: 1px solid #ffe4e6;
      font-size: 14px;
      color: #881337;
    }

    tr:hover {
      background-color: #fff1f2;
    }

    /* BADGE KONDISI */
    .badge {
      padding: 4px 10px;
      border-radius: 20px;
      font-size: 12px;
      font-weight: 600;
      display: inline-block;
    }
    .badge-baik { background-color: #d1fae5; color: #047857; border: 1px solid #10b981; }
    .badge-rusak { background-color: #ffe4e6; color: #e11d48; border: 1px solid #f43f5e; }

    /* FOOTER */
    footer {
      margin-top: 30px;
      background: linear-gradient(135deg, #ffe4e6, #fbcfe8);
      border: 1px solid #f472b6;
      padding: 18px;
      border-radius: 10px;
      text-align: center;
      color: #9d174d;
      font-size: 14px;
      box-shadow: 0 2px 10px rgba(251, 207, 232, 0.4);
    }

    footer p {
      margin: 3px 0;
    }

    footer strong {
      color: #be185d;
    }

    /* MODAL FORM (POPUP) */
    .modal-overlay {
      position: fixed;
      top: 0; left: 0; width: 100%; height: 100%;
      background-color: rgba(136, 19, 55, 0.25);
      backdrop-filter: blur(4px);
      display: flex;
      justify-content: center;
      align-items: center;
      z-index: 1000;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.3s ease;
    }

    .modal-overlay.active {
      opacity: 1;
      pointer-events: auto;
    }

    .modal {
      background-color: #ffffff;
      border: 1px solid #f472b6;
      width: 90%;
      max-width: 480px;
      padding: 25px;
      border-radius: 12px;
      box-shadow: 0 10px 25px rgba(219, 39, 119, 0.2);
    }

    .modal h2 {
      color: #be185d;
      font-size: 18px;
      margin-bottom: 15px;
      border-bottom: 1px solid #fbcfe8;
      padding-bottom: 10px;
    }

    .form-group {
      margin-bottom: 15px;
    }

    .form-group label {
      display: block;
      font-size: 13px;
      color: #9d174d;
      margin-bottom: 6px;
    }

    .modal-actions {
      display: flex;
      justify-content: flex-end;
      gap: 10px;
      margin-top: 20px;
    }

    .pesan-kosong {
      text-align: center;
      padding: 30px;
      color: #db2777;
      font-style: italic;
    }
  </style>
</head>
<body>

  <div class="container">
    <!-- HEADER PROYEK -->
    <header>
      <div>
        <h1>🖥️ Inventaris Lab TKJ</h1>
        <p>Sistem Pengelolaan Perangkat Jaringan & Komputer</p>
      </div>
      <button class="btn btn-reset" onclick="resetDataAwal()">🔄 Reset ke JSON Awal</button>
    </header>

    <!-- 1. DASHBOARD STATISTIK -->
    <div class="dashboard">
      <div class="card card-total">
        <h3>Total Perangkat</h3>
        <div class="angka" id="totalPerangkat">0</div>
      </div>
      <div class="card card-baik">
        <h3>Kondisi Baik</h3>
        <div class="angka" id="totalBaik">0</div>
      </div>
      <div class="card card-rusak">
        <h3>Kondisi Rusak</h3>
        <div class="angka" id="totalRusak">0</div>
      </div>
      <div class="card card-persen">
        <h3>Rasio Layak Pakai</h3>
        <div class="angka" id="persenBaik">0%</div>
      </div>
    </div>

    <!-- PENCARIAN, FILTER, DAN TOMBOL TAMBAH -->
    <div class="toolbar">
      <div class="search-box">
        <input type="text" id="inputCari" placeholder="🔍 Cari nama perangkat..." oninput="tampilkanData()">
      </div>
      <div class="filter-box">
        <select id="filterKategori" onchange="tampilkanData()">
          <option value="">Semua Kategori</option>
          <option value="Komputer">Komputer</option>
          <option value="Router">Router</option>
          <option value="Switch">Switch</option>
          <option value="Access Point">Access Point</option>
        </select>
      </div>
      <div class="filter-box">
        <select id="filterKondisi" onchange="tampilkanData()">
          <option value="">Semua Kondisi</option>
          <option value="Baik">Baik</option>
          <option value="Rusak">Rusak</option>
        </select>
      </div>
      <button class="btn btn-primary" onclick="bukaModalTambah()">➕ Tambah Data</button>
    </div>

    <!-- 2. TABEL DATA INVENTARIS -->
    <div class="table-responsive">
      <table>
        <thead>
          <tr>
            <th>No</th>
            <th>Nama Perangkat</th>
            <th>Kategori</th>
            <th>Jumlah</th>
            <th>Kondisi</th>
            <th>Aksi</th>
          </tr>
        </thead>
        <tbody id="tabelInventaris">
          <!-- Data dari JavaScript akan dimasukkan ke sini -->
        </tbody>
      </table>
    </div>

    <!-- FOOTER IDENTITAS SISWA -->
    <footer>
      <p>Nama: <strong>Alya Manaira</strong></p>
      <p>Kelas: <strong>12 TKJ 2</strong> | No. Absen: <strong>02</strong></p>
    </footer>
  </div>

  <!-- MODAL FORM (TAMBAH / EDIT) -->
  <div class="modal-overlay" id="modalForm">
    <div class="modal">
      <h2 id="judulModal">Tambah Perangkat</h2>
      <form id="formPerangkat" onsubmit="simpanData(event)">
        <input type="hidden" id="idEdit">
        
        <div class="form-group">
          <label>Nama Perangkat</label>
          <input type="text" id="namaInput" placeholder="Contoh: Router MikroTik RB951" required>
        </div>

        <div class="form-group">
          <label>Kategori</label>
          <select id="kategoriInput" required>
            <option value="Komputer">Komputer</option>
            <option value="Router">Router</option>
            <option value="Switch">Switch</option>
            <option value="Access Point">Access Point</option>
          </select>
        </div>

        <div class="form-group">
          <label>Jumlah Unit</label>
          <input type="number" id="jumlahInput" min="1" value="1" required>
        </div>

        <div class="form-group">
          <label>Kondisi</label>
          <select id="kondisiInput" required>
            <option value="Baik">Baik</option>
            <option value="Rusak">Rusak</option>
          </select>
        </div>

        <div class="modal-actions">
          <button type="button" class="btn btn-reset" onclick="tutupModal()">Batal</button>
          <button type="submit" class="btn btn-primary">Simpan</button>
        </div>
      </form>
    </div>
  </div>

  <!-- =========================================================
       2. LOGIKA JAVASCRIPT PEMULA (MEMENUHI SYARAT KURIKULUM)
       ========================================================= -->
  <script>
    // 1. VARIABEL GLOBAL (Array & State)
    var dataInventaris = [];

    // Data JSON Awal (Simulasi mengambil dari file JSON)
    var dataAwalJSON = [
      { id: 1, nama: "PC Client Core i3", kategori: "Komputer", jumlah: 15, kondisi: "Baik" },
      { id: 2, nama: "MikroTik RB951Ui-2HnD", kategori: "Router", jumlah: 8, kondisi: "Baik" },
      { id: 3, nama: "Cisco Switch 24 Port", kategori: "Switch", jumlah: 2, kondisi: "Rusak" },
      { id: 4, nama: "TP-Link TL-WA901ND", kategori: "Access Point", jumlah: 5, kondisi: "Baik" }
    ];

    // 2. INISIALISASI SAAT HALAMAN DIMUAT (Event onLoad / DOMContentLoaded)
    document.addEventListener("DOMContentLoaded", function() {
      muatData();
    });

    // 3. FUNGSI MUAT DATA (LocalStorage & Fetch Fallback)
    function muatData() {
      var dataLokal = localStorage.getItem("data_inventaris_tkj");

      if (dataLokal) {
        // Mengubah string JSON dari localStorage menjadi Array Objek
        dataInventaris = JSON.parse(dataLokal);
        tampilkanData();
        hitungStatistik();
      } else {
        // Menggunakan Fetch API untuk mengambil data awal (simulasi)
        fetchDataAwal();
      }
    }

    function fetchDataAwal() {
      // Menggunakan fetch dengan Data URL JSON
      var jsonString = JSON.stringify(dataAwalJSON);
      var blob = new Blob([jsonString], { type: 'application/json' });
      var url = URL.createObjectURL(blob);

      fetch(url)
        .then(function(response) {
          return response.json();
        })
        .then(function(data) {
          dataInventaris = data;
          simpanKeLocalStorage();
          tampilkanData();
          hitungStatistik();
        })
        .catch(function(error) {
          console.log("Gagal mengambil data JSON:", error);
        });
    }

    // 4. FUNGSI SIMPAN KE LOCALSTORAGE
    function simpanKeLocalStorage() {
      localStorage.setItem("data_inventaris_tkj", JSON.stringify(dataInventaris));
    }

    // 5. FUNGSI TAMPILKAN DATA KE TABEL (DOM Manipulation, Perulangan & Percabangan)
    function tampilkanData() {
      var tabel = document.getElementById("tabelInventaris");
      var kataKunci = document.getElementById("inputCari").value.toLowerCase();
      var filterKat = document.getElementById("filterKategori").value;
      var filterKon = document.getElementById("filterKondisi").value;

      tabel.innerHTML = ""; // Bersihkan tabel terlebih dahulu

      var barisDibuat = 0;

      // Perulangan FOR biasa (Mudah dipahami pemula)
      for (var i = 0; i < dataInventaris.length; i++) {
        var item = dataInventaris[i];

        // Percabangan Filter (Check apakah sesuai pencarian dan dropdown)
        var cocokNama = item.nama.toLowerCase().indexOf(kataKunci) !== -1;
        var cocokKategori = (filterKat === "") || (item.kategori === filterKat);
        var cocokKondisi = (filterKon === "") || (item.kondisi === filterKon);

        if (cocokNama && cocokKategori && cocokKondisi) {
          barisDibuat++;
          
          var badgeClass = item.kondisi === "Baik" ? "badge-baik" : "badge-rusak";

          var tr = document.createElement("tr");
          tr.innerHTML = `
            <td>${barisDibuat}</td>
            <td><strong>${item.nama}</strong></td>
            <td>${item.kategori}</td>
            <td>${item.jumlah} unit</td>
            <td><span class="badge ${badgeClass}">${item.kondisi}</span></td>
            <td>
              <button class="btn btn-edit" onclick="bukaModalEdit(${item.id})">✏️ Edit</button>
              <button class="btn btn-hapus" onclick="hapusData(${item.id})">🗑️ Hapus</button>
            </td>
          `;
          tabel.appendChild(tr);
        }
      }

      if (barisDibuat === 0) {
        tabel.innerHTML = `<tr><td colspan="6" class="pesan-kosong">Tidak ada data perangkat yang ditemukan.</td></tr>`;
      }
    }

    // 6. FUNGSI HITUNG STATISTIK (Math, Operator & Perulangan)
    function hitungStatistik() {
      var total = 0;
      var totalBaik = 0;
      var totalRusak = 0;

      for (var i = 0; i < dataInventaris.length; i++) {
        var item = dataInventaris[i];
        total += Number(item.jumlah);

        if (item.kondisi === "Baik") {
          totalBaik += Number(item.jumlah);
        } else if (item.kondisi === "Rusak") {
          totalRusak += Number(item.jumlah);
        }
      }

      // Penggunaan Objek Math (Math.round untuk pembulatan persentase)
      var persentase = total > 0 ? Math.round((totalBaik / total) * 100) : 0;

      // Update DOM
      document.getElementById("totalPerangkat").innerText = total;
      document.getElementById("totalBaik").innerText = totalBaik;
      document.getElementById("totalRusak").innerText = totalRusak;
      document.getElementById("persenBaik").innerText = persentase + "%";
    }

    // 7. FUNGSI MODAL FORM (TAMBAH & EDIT)
    function bukaModalTambah() {
      document.getElementById("judulModal").innerText = "Tambah Perangkat Baru";
      document.getElementById("idEdit").value = "";
      document.getElementById("formPerangkat").reset();
      document.getElementById("modalForm").classList.add("active");
    }

    function bukaModalEdit(id) {
      document.getElementById("judulModal").innerText = "Edit Data Perangkat";
      
      // Cari data berdasarkan ID
      var item = null;
      for (var i = 0; i < dataInventaris.length; i++) {
        if (dataInventaris[i].id === id) {
          item = dataInventaris[i];
          break;
        }
      }

      if (item) {
        document.getElementById("idEdit").value = item.id;
        document.getElementById("namaInput").value = item.nama;
        document.getElementById("kategoriInput").value = item.kategori;
        document.getElementById("jumlahInput").value = item.jumlah;
        document.getElementById("kondisiInput").value = item.kondisi;
        document.getElementById("modalForm").classList.add("active");
      }
    }

    function tutupModal() {
      document.getElementById("modalForm").classList.remove("active");
    }

    // 8. FUNGSI SIMPAN DATA (CREATE / UPDATE)
    function simpanData(event) {
      event.preventDefault(); // Mencegah reload halaman

      var idEdit = document.getElementById("idEdit").value;
      var nama = document.getElementById("namaInput").value;
      var kategori = document.getElementById("kategoriInput").value;
      var jumlah = parseInt(document.getElementById("jumlahInput").value);
      var kondisi = document.getElementById("kondisiInput").value;

      if (idEdit === "") {
        // Aksi Tambah Data Baru (Create)
        var idBaru = new Date().getTime(); // Generate ID unik menggunakan timestamp
        var perangkatBaru = {
          id: idBaru,
          nama: nama,
          kategori: kategori,
          jumlah: jumlah,
          kondisi: kondisi
        };
        dataInventaris.push(perangkatBaru);
      } else {
        // Aksi Edit Data (Update)
        for (var i = 0; i < dataInventaris.length; i++) {
          if (dataInventaris[i].id == idEdit) {
            dataInventaris[i].nama = nama;
            dataInventaris[i].kategori = kategori;
            dataInventaris[i].jumlah = jumlah;
            dataInventaris[i].kondisi = kondisi;
            break;
          }
        }
      }

      simpanKeLocalStorage();
      tampilkanData();
      hitungStatistik();
      tutupModal();
    }

    // 9. FUNGSI HAPUS DATA (DELETE)
    function hapusData(id) {
      if (confirm("Apakah Anda yakin ingin menghapus data perangkat ini?")) {
        var dataBaru = [];
        for (var i = 0; i < dataInventaris.length; i++) {
          if (dataInventaris[i].id !== id) {
            dataBaru.push(dataInventaris[i]);
          }
        }
        dataInventaris = dataBaru;

        simpanKeLocalStorage();
        tampilkanData();
        hitungStatistik();
      }
    }

    // 10. FUNGSI RESET DATA KE AWAL
    function resetDataAwal() {
      if (confirm("Kembalikan data ke JSON awal? Data yang Anda ubah/tambah akan terhapus.")) {
        localStorage.removeItem("data_inventaris_tkj");
        fetchDataAwal();
      }
    }
  </script>
</body>
</html>
