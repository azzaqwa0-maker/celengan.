<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Celengan Digital</title>
  <style>
    :root {
      --bg: #f2f2f2;
      --card: #ffffff;
      --text: #000000;
      --primary: #4CAF50;
      --danger: #f44336;
      --info: #2196F3;
    }

    body.dark {
      --bg: #121212;
      --card: #1e1e1e;
      --text: #ffffff;
    }

    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
    }

    .box {
      background: var(--card);
      padding: 20px;
      border-radius: 16px;
      width: 100%;
      max-width: 360px;
      text-align: center;
      box-shadow: 0 6px 15px rgba(0,0,0,0.15);
    }

    h2 { margin-bottom: 10px; }

    input {
      width: 100%;
      padding: 10px;
      margin: 6px 0;
      border-radius: 8px;
      border: 1px solid #ccc;
      font-size: 16px;
    }

    button {
      width: 100%;
      padding: 12px;
      margin-top: 6px;
      border: none;
      border-radius: 10px;
      font-size: 16px;
      cursor: pointer;
    }

    .tambah { background: var(--primary); color: white; }
    .kurang { background: var(--danger); color: white; }
    .target { background: var(--info); color: white; }
    .reset { background: #555; color: white; }

    .saldo {
      font-size: 20px;
      margin: 10px 0;
      font-weight: bold;
    }

    .info { font-size: 14px; }

    .progress {
      background: #ddd;
      border-radius: 10px;
      overflow: hidden;
      height: 18px;
      margin: 10px 0;
    }

    .progress-bar {
      height: 100%;
      width: 0%;
      background: var(--primary);
      transition: width 0.3s;
    }

    .toggle {
      text-align: right;
      font-size: 14px;
      cursor: pointer;
      margin-bottom: 5px;
    }

    @media (max-width: 480px) {
      .box { margin: 10px; }
    }
  </style>
</head>
<body>
  <div class="box">
    <div class="toggle" onclick="toggleDark()">🌙 Dark Mode</div>

    <h2>Celengan Digital</h2>

    <div class="saldo">Saldo: Rp <span id="saldo">0</span></div>
    <div class="info">Target: Rp <span id="targetText">0</span></div>

    <div class="progress">
      <div class="progress-bar" id="progressBar"></div>
    </div>

    <input type="number" id="jumlah" placeholder="Masukkan jumlah" />
    <input type="number" id="target" placeholder="Set target tabungan" />

    <button class="tambah" onclick="tambah()">Tambah Tabungan</button>
    <button class="kurang" onclick="kurang()">Ambil Tabungan</button>
    <button class="target" onclick="setTarget()">Simpan Target</button>
    <button class="reset" onclick="resetSaldo()">Reset</button>
  </div>

  <script>
    let saldo = parseInt(localStorage.getItem("saldo")) || 0;
    let target = parseInt(localStorage.getItem("target")) || 0;
    let dark = localStorage.getItem("dark") === "true";

    const saldoEl = document.getElementById("saldo");
    const targetEl = document.getElementById("targetText");
    const progressBar = document.getElementById("progressBar");

    if (dark) document.body.classList.add("dark");

    function formatRupiah(angka) {
      return angka.toLocaleString('id-ID');
    }

    function updateUI() {
      saldoEl.innerText = formatRupiah(saldo);
      targetEl.innerText = formatRupiah(target);

      if (target > 0) {
        let persen = Math.min((saldo / target) * 100, 100);
        progressBar.style.width = persen + "%";
        if (saldo >= target) {
          alert("🎉 Target tercapai! 🎉");
        }
      } else {
        progressBar.style.width = "0%";
      }
    }

    function tambah() {
      let jumlah = parseInt(document.getElementById("jumlah").value);
      if (!jumlah || jumlah <= 0) return alert("Masukkan angka yang benar");
      saldo += jumlah;
      simpan();
    }

    function kurang() {
      let jumlah = parseInt(document.getElementById("jumlah").value);
      if (!jumlah || jumlah <= 0) return alert("Masukkan angka yang benar");
      if (jumlah > saldo) return alert("Saldo tidak cukup");
      saldo -= jumlah;
      simpan();
    }

    function setTarget() {
      let t = parseInt(document.getElementById("target").value);
      if (!t || t <= 0) return alert("Target harus lebih dari 0");
      target = t;
      localStorage.setItem("target", target);
      updateUI();
      document.getElementById("target").value = "";
    }

    function resetSaldo() {
      if (confirm("Yakin mau reset semua?")) {
        saldo = 0;
        target = 0;
        localStorage.clear();
        updateUI();
      }
    }

    function simpan() {
      localStorage.setItem("saldo", saldo);
      updateUI();
      document.getElementById("jumlah").value = "";
    }

    function toggleDark() {
      dark = !dark;
      document.body.classList.toggle("dark");
      localStorage.setItem("dark", dark);
    }

    updateUI();
  </script>
</body>
</html>
