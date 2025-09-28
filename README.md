<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Muhammad Syarifudin — Web Developer</title>
  <meta name="description" content="Portofolio Muhammad Syarifudin — Web Developer. Lulusan Agroekoteknologi, berpengalaman organisasi, kreatif dan modern." />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg:#0f172a;
      --accent1:#7c3aed;
      --accent2:#06b6d4;
      --card:#0b1220;
      --muted: #94a3b8;
      --glass: rgba(255,255,255,0.04);
      --radius: 14px;
      --container: 1100px;
      font-family: 'Inter', system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
    }
    *{box-sizing:border-box}
    body{margin:0; background:linear-gradient(180deg,var(--bg),#071027); color:#e6eef8; -webkit-font-smoothing:antialiased;}
    .wrap{max-width:var(--container); margin:36px auto; padding:28px;}
    .hero{display:grid; grid-template-columns: 340px 1fr; gap:28px; align-items:center;}
    .card{background:linear-gradient(180deg, rgba(255,255,255,0.02), transparent); padding:22px; border-radius:var(--radius); box-shadow: 0 6px 30px rgba(2,6,23,0.6);}
    .profile-photo{width:280px; height:360px; border-radius:12px; overflow:hidden; background:var(--glass); border:1px solid rgba(255,255,255,0.04); display:flex; align-items:center; justify-content:center}
    .profile-photo img{width:100%; height:100%; object-fit:cover; display:block}
    .name{font-size:28px; font-weight:700; margin:0 0 6px}
    .role{color:var(--accent2); font-weight:600; letter-spacing:0.4px}
    .intro{color:var(--muted); margin-top:10px; line-height:1.55}
    .cta{margin-top:18px; display:flex; gap:12px}
    .btn{padding:10px 14px; border-radius:10px; font-weight:600; text-decoration:none; display:inline-flex; gap:10px; align-items:center}
    .btn-primary{background:linear-gradient(90deg,var(--accent1),var(--accent2)); color:white; box-shadow:0 6px 20px rgba(124,58,237,0.18)}
    .btn-ghost{background:transparent; border:1px solid rgba(255,255,255,0.06); color:var(--muted)}
    .summary{padding:18px}
    .kpis{display:flex; gap:18px; margin-top:6px}
    .kpi{background:rgba(255,255,255,0.02); padding:12px; border-radius:10px; min-width:110px}
    .kpi strong{display:block; font-size:18px}
    .section{margin-top:22px}
    .section h3{margin:0 0 12px; font-size:18px}
    .skills{display:flex; gap:12px; flex-wrap:wrap}
    .skill{background:rgba(255,255,255,0.03); padding:8px 12px; border-radius:999px; color:var(--muted); font-weight:600}
    .grid{display:grid; grid-template-columns:repeat(3,1fr); gap:14px}
    .project{background:linear-gradient(180deg, rgba(255,255,255,0.015), transparent); padding:12px; border-radius:12px; min-height:120px}
    .project h4{margin:6px 0 8px}
    .tags{display:flex; gap:8px; flex-wrap:wrap}
    .tag{font-size:12px; padding:6px 8px; border-radius:8px; background:rgba(255,255,255,0.02); color:var(--muted)}
    .two-col{display:grid; grid-template-columns:1fr 1fr; gap:18px}
    .contact-card{padding:18px; border-radius:12px}
    .contact-card p{margin:8px 0}
    footer{margin-top:36px; text-align:center; color:var(--muted); font-size:13px}
    @media (max-width:980px){
      .hero{grid-template-columns:1fr;}
      .grid{grid-template-columns:repeat(2,1fr)}
      .profile-photo{width:100%; height:420px}
    }
    @media (max-width:600px){
      .grid{grid-template-columns:1fr}
      .two-col{grid-template-columns:1fr}
      .profile-photo{height:360px}
    }
  </style>
</head>
<body>
  <div class="wrap">
    <div class="hero">
      <div class="card">
        <div class="profile-photo">
          <img src="/mnt/data/Screenshot_2025-09-01-09-40-34-61_99c04817c0de5652397fc8b56c3b3817.jpg" alt="Foto Muhammad Syarifudin">
        </div>
        <div style="margin-top:14px; text-align:center">
          <h1 class="name">Muhammad Syarifudin</h1>
          <div class="role">Web Developer</div>
          <p class="intro">Lulusan Universitas Sriwijaya, jurusan Agroekoteknologi. Aktif organisasi (Ketua Umum UKM HARMONI) dan mencari pengalaman dalam dunia kerja. Mampu bekerja di luar bidang pertanian dan adaptif pada tugas baru.</p>
          <div class="cta">
            <a class="btn btn-primary" href="#contact">Hubungi Saya</a>
            <a class="btn btn-ghost" href="#portfolio">Lihat Portofolio</a>
          </div>
        </div>
      </div>

      <div class="card summary">
        <div style="display:flex; justify-content:space-between; align-items:center">
          <div>
            <h2 style="margin:0">Ringkasan</h2>
            <div style="color:var(--muted); margin-top:6px">Web Developer • Lulusan Agroekoteknologi • Kreatif & Modern</div>
          </div>
        </div>

        <div class="kpis" style="margin-top:16px">
          <div class="kpi">
            <strong>1+</strong>
            Pengalaman Organisasi
          </div>
          <div class="kpi">
            <strong>MS Office</strong>
            Productive
          </div>
          <div class="kpi">
            <strong>Teamwork</strong>
            Kolaboratif
          </div>
        </div>

        <div class="section">
          <h3>Keahlian</h3>
          <div class="skills">
            <div class="skill">HTML</div>
            <div class="skill">CSS</div>
            <div class="skill">JavaScript (dasar)</div>
            <div class="skill">MS Office</div>
            <div class="skill">Teamwork</div>
            <div class="skill">Manajemen Organisasi</div>
          </div>
        </div>

        <div class="section">
          <h3>Pengalaman & Kepemimpinan</h3>
          <p style="color:var(--muted); margin:0">Ketua Umum UKM HARMONI — Memimpin organisasi tingkat universitas selama satu periode. Pengalaman koordinasi acara dan manajemen tim.</p>
        </div>

        <div class="section">
          <h3>Sertifikat & Prestasi</h3>
          <p style="color:var(--muted); margin:0">(Tambahkan sertifikat seperti: Pelatihan, workshop, atau lomba — jika ada, akan ditampilkan di sini.)</p>
        </div>
      </div>
    </div>

    <div id="portfolio" class="section card" style="margin-top:22px">
      <h3>Portofolio</h3>
      <p style="color:var(--muted); margin-top:6px">Berikut contoh proyek, penelitian, dan pengalaman yang relevan. Klik "Detail" untuk keterangan singkat.
      </p>

      <div class="grid" style="margin-top:12px">
        <div class="project">
          <img src="" alt="thumbnail" style="width:100%; height:84px; object-fit:cover; border-radius:8px; background:linear-gradient(90deg,var(--accent1),var(--accent2)); opacity:0.08">
          <h4>Proyek Website Pribadi</h4>
          <div class="tags"><span class="tag">HTML</span><span class="tag">CSS</span><span class="tag">Responsive</span></div>
          <p style="color:var(--muted); font-size:13px">Deskripsi singkat: Membuat landing page sederhana untuk menampilkan profil dan kontak.</p>
        </div>

        <div class="project">
          <img src="" alt="thumbnail" style="width:100%; height:84px; object-fit:cover; border-radius:8px; background:linear-gradient(90deg,var(--accent2),var(--accent1)); opacity:0.08">
          <h4>Dokumentasi Penelitian (Akademik)</h4>
          <div class="tags"><span class="tag">Penelitian</span><span class="tag">Agroekoteknologi</span></div>
          <p style="color:var(--muted); font-size:13px">Deskripsi singkat: Laporan praktikum dan penelitian terkait budidaya dan hama tanaman.</p>
        </div>

        <div class="project">
          <img src="" alt="thumbnail" style="width:100%; height:84px; object-fit:cover; border-radius:8px; background:linear-gradient(90deg,#f97316,#ef4444); opacity:0.08">
          <h4>Organisasi & Kepemimpinan</h4>
          <div class="tags"><span class="tag">Leadership</span><span class="tag">Event</span></div>
          <p style="color:var(--muted); font-size:13px">Deskripsi singkat: Memimpin UKM HARMONI, koordinasi event tingkat universitas.</p>
        </div>
      </div>

    </div>

    <div class="section two-col" style="margin-top:18px">
      <div class="card contact-card">
        <h3>Tentang Saya</h3>
        <p style="color:var(--muted)">Saya adalah lulusan Agroekoteknologi Universitas Sriwijaya yang tertarik mengembangkan kemampuan di bidang Web Development. Saya cepat belajar, dapat beradaptasi, dan terbiasa bekerja dalam tim.</p>

        <h4 style="margin-top:12px">Nilai yang saya bawa</h4>
        <ul style="color:var(--muted); margin:8px 0 0 18px">
          <li>Mampu bekerja sama dalam tim</li>
          <li>Menguasai Microsoft Office</li>
          <li>Kepemimpinan organisasi</li>
        </ul>

        <div style="margin-top:12px">
          <a class="btn btn-primary" href="mailto:muhammadsyarif0205@gmail.com">Kirim Email</a>
          <a class="btn btn-ghost" href="#" style="margin-left:8px">Download CV</a>
        </div>
      </div>

      <div class="card contact-card">
        <h3 id="contact">Kontak</h3>
        <p style="color:var(--muted); margin:6px 0">Email: <strong>muhammadsyarif0205@gmail.com</strong></p>
        <p style="color:var(--muted); margin:6px 0">Telepon: <strong>085212629743</strong></p>
        <p style="color:var(--muted); margin:6px 0">Lokasi: <strong>Indonesia</strong></p>

        <h4 style="margin-top:10px">Social</h4>
        <p style="color:var(--muted); margin:6px 0">
          <a href="https://www.linkedin.com/in/MuhammadSyarifudin" style="color:var(--accent2)">LinkedIn</a> •
          <a href="https://www.instagram.com/syarr_f" style="color:var(--accent2)">Instagram</a> •
          <a href="https://muhammadsyarifudin.com" style="color:var(--accent2)">Website</a>
        </p>

        <form onsubmit="event.preventDefault(); alert('Form kontak hanya contoh — ganti link mailto atau integrasikan dengan backend.');" style="margin-top:10px">
          <input placeholder="Nama" required style="width:100%; padding:10px; border-radius:10px; border:1px solid rgba(255,255,255,0.04); background:transparent; color:inherit; margin-bottom:8px">
          <input placeholder="Email" type="email" required style="width:100%; padding:10px; border-radius:10px; border:1px solid rgba(255,255,255,0.04); background:transparent; color:inherit; margin-bottom:8px">
          <textarea placeholder="Pesan" required style="width:100%; padding:10px; border-radius:10px; border:1px solid rgba(255,255,255,0.04); background:transparent; color:inherit; margin-bottom:8px"></textarea>
          <button class="btn btn-primary" type="submit">Kirim</button>
        </form>
      </div>
    </div>

    <footer>
      © <span id="year"></span> Muhammad Syarifudin — Dibuat dengan desain kreatif & modern.
    </footer>
  </div>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>
