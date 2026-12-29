<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Trường THPT Lê Duẩn – Tây Ninh</title>
<style>
:root {
  --navy: #0b2c59;
  --navy-2: #123e7a;
  --blue: #1d6fd6;
  --gold: #f5b700;
  --gold-soft: #fff6d6;
  --bg: #f4f7fb;
  --surface: #ffffff;
  --ink: #132238;
  --muted: #5b6b82;
  --line: #e2e8f0;
  --radius: 14px;
  --shadow: 0 6px 22px rgba(11, 44, 89, 0.06);
}
* { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; }
body {
  font-family: "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
  background: var(--bg);
  color: var(--ink);
  line-height: 1.65;
  -webkit-font-smoothing: antialiased;
}

/* Top bar */
.topbar {
  background: var(--navy);
  color: #dbeafe;
  font-size: 0.82rem;
  padding: 6px 16px;
}
.topbar-inner {
  max-width: 1120px;
  margin: 0 auto;
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  gap: 8px;
}
.topbar a { color: #fde68a; text-decoration: none; font-weight: 600; }

/* Header */
.site-header {
  background: linear-gradient(135deg, var(--navy) 0%, var(--navy-2) 55%, var(--blue) 100%);
  color: #fff;
  padding: 28px 16px 24px;
  border-bottom: 4px solid var(--gold);
}
.header-inner {
  max-width: 1120px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  gap: 18px;
  flex-wrap: wrap;
}
.emblem {
  width: 68px;
  height: 68px;
  border-radius: 16px;
  background: #fff;
  color: var(--navy);
  font-weight: 900;
  font-size: 1.25rem;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 3px solid var(--gold);
  flex-shrink: 0;
}
.header-text h1 { font-size: clamp(1.35rem, 3.2vw, 2rem); letter-spacing: 0.3px; }
.header-text p { color: #e2e8f0; font-size: 0.95rem; margin-top: 4px; }
.header-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 10px;
}
.pill {
  background: rgba(255, 255, 255, 0.14);
  border: 1px solid rgba(255, 255, 255, 0.24);
  padding: 3px 11px;
  border-radius: 999px;
  font-size: 0.8rem;
  color: #fff;
}

/* Sticky 1-row swipeable nav */
.nav-wrap {
  position: sticky;
  top: 0;
  z-index: 120;
  background: rgba(255, 255, 255, 0.96);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--line);
}
.nav-scroll {
  max-width: 1120px;
  margin: 0 auto;
  padding: 8px 16px;
  display: flex;
  align-items: center;
  gap: 6px;
  overflow-x: auto;
  scrollbar-width: none;
  -webkit-overflow-scrolling: touch;
}
.nav-scroll::-webkit-scrollbar { display: none; }
.nav-scroll a {
  white-space: nowrap;
  flex-shrink: 0;
  text-decoration: none;
  color: var(--ink);
  font-size: 0.88rem;
  font-weight: 600;
  padding: 7px 13px;
  border-radius: 999px;
  transition: background 0.15s, color 0.15s;
}
.nav-scroll a:hover { background: #eaf2fc; color: var(--navy); }
.nav-scroll a.cta {
  background: var(--gold);
  color: #0f172a;
  margin-left: auto;
}

/* Main container */
.container {
  max-width: 1120px;
  margin: 0 auto;
  padding: 22px 16px 56px;
}

/* KPI strip */
.kpi-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 12px;
  margin-bottom: 22px;
}
@media (max-width: 820px) { .kpi-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); } }
.kpi {
  background: var(--surface);
  border: 1px solid var(--line);
  border-radius: var(--radius);
  padding: 15px 16px;
  box-shadow: var(--shadow);
}
.kpi strong { display: block; font-size: 1.15rem; color: var(--navy); }
.kpi span { font-size: 0.84rem; color: var(--muted); }

/* Cards / Sections */
.card {
  background: var(--surface);
  border: 1px solid var(--line);
  border-radius: var(--radius);
  padding: 24px;
  margin-bottom: 20px;
  box-shadow: var(--shadow);
  scroll-margin-top: 66px;
}
@media (max-width: 600px) { .card { padding: 18px 16px; } }
.card-head {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 16px;
  padding-bottom: 10px;
  border-bottom: 2px solid #edf2f7;
}
.card-head h2 {
  font-size: 1.25rem;
  color: var(--navy);
  display: flex;
  align-items: center;
  gap: 10px;
}
.card-head h2::before {
  content: "";
  width: 5px;
  height: 20px;
  border-radius: 3px;
  background: var(--gold);
}
.card-sub { font-size: 0.85rem; color: var(--muted); }

p { margin-bottom: 11px; }
mark { background: var(--gold-soft); color: var(--ink); padding: 1px 6px; border-radius: 4px; }
blockquote {
  margin: 14px 0;
  padding: 12px 16px;
  background: #f4f8fd;
  border-left: 4px solid var(--blue);
  border-radius: 0 10px 10px 0;
  color: var(--navy);
  font-style: italic;
}

/* 2-col info layout */
.two-col { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 16px; }
@media (max-width: 760px) { .two-col { grid-template-columns: 1fr; } }
.sub-box {
  background: #f8fafd;
  border: 1px solid var(--line);
  border-radius: 12px;
  padding: 16px;
}
.sub-box h3 { font-size: 1rem; color: var(--navy); margin-bottom: 8px; }
ul, ol { padding-left: 20px; }
li { margin-bottom: 6px; }

/* Table */
.table-wrap { overflow-x: auto; border: 1px solid var(--line); border-radius: 12px; }
table { width: 100%; border-collapse: collapse; min-width: 540px; font-size: 0.94rem; }
th, td { padding: 12px 14px; text-align: left; border-bottom: 1px solid var(--line); }
th { background: var(--navy); color: #fff; font-weight: 600; }
tbody tr:nth-child(even) { background: #f8fbff; }
tbody tr:last-child td { border-bottom: none; }

/* Form */
.form-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 14px; }
@media (max-width: 640px) { .form-grid { grid-template-columns: 1fr; } }
.field { margin-bottom: 14px; }
.field label.lbl { display: block; font-size: 0.9rem; font-weight: 600; color: var(--navy); margin-bottom: 6px; }
input[type="text"], input[type="email"], input[type="date"], select, textarea {
  width: 100%;
  padding: 11px 13px;
  border: 1px solid #cbd5e1;
  border-radius: 10px;
  font-size: 0.95rem;
  font-family: inherit;
  background: #fff;
}
input:focus, select:focus, textarea:focus {
  outline: none;
  border-color: var(--blue);
  box-shadow: 0 0 0 3px rgba(29, 111, 214, 0.14);
}
.checks { display: flex; flex-wrap: wrap; gap: 10px 18px; }
.checks label { display: inline-flex; align-items: center; gap: 7px; font-size: 0.92rem; cursor: pointer; }
.actions { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 6px; }
.btn-primary, .btn-ghost {
  padding: 11px 20px;
  border-radius: 10px;
  font-size: 0.94rem;
  font-weight: 700;
  cursor: pointer;
  border: none;
  font-family: inherit;
}
.btn-primary { background: var(--navy); color: #fff; }
.btn-primary:hover { background: var(--blue); }
.btn-ghost { background: #eef2f7; color: var(--ink); }
.form-ok {
  display: none;
  margin-top: 14px;
  padding: 12px 14px;
  border-radius: 10px;
  background: #ecfdf5;
  border: 1px solid #86efac;
  color: #166534;
  font-weight: 600;
}

/* Gallery */
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(225px, 1fr));
  gap: 16px;
}
.photo-card {
  background: #fff;
  border: 1px solid var(--line);
  border-radius: 12px;
  overflow: hidden;
  cursor: pointer;
  transition: transform 0.18s, box-shadow 0.18s;
}
.photo-card:hover { transform: translateY(-3px); box-shadow: 0 10px 24px rgba(11, 44, 89, 0.12); }
.photo-frame {
  position: relative;
  aspect-ratio: 16 / 10;
  background: linear-gradient(135deg, var(--g1, #0b2c59), var(--g2, #1d6fd6));
  overflow: hidden;
}
.photo-frame img { width: 100%; height: 100%; object-fit: cover; display: block; }
.photo-alt {
  display: none;
  width: 100%;
  height: 100%;
  padding: 14px;
  color: #fff;
  align-items: flex-end;
  font-weight: 700;
  font-size: 0.98rem;
}
.photo-frame.missing img { display: none; }
.photo-frame.missing .photo-alt { display: flex; }
.photo-caption { padding: 11px 13px; font-size: 0.89rem; font-weight: 600; color: var(--navy); }

/* Lightbox */
.lightbox {
  display: none;
  position: fixed;
  inset: 0;
  background: rgba(6, 15, 30, 0.9);
  z-index: 500;
  align-items: center;
  justify-content: center;
  padding: 20px;
}
.lightbox.open { display: flex; }
.lightbox img { max-width: 94vw; max-height: 84vh; border-radius: 12px; }
.lightbox-x {
  position: fixed;
  top: 16px;
  right: 20px;
  width: 42px;
  height: 42px;
  border-radius: 50%;
  border: none;
  background: rgba(255, 255, 255, 0.16);
  color: #fff;
  font-size: 1.6rem;
  cursor: pointer;
}

/* Iframe */
.frame-box {
  height: 420px;
  border: 1px solid var(--line);
  border-radius: 12px;
  overflow: hidden;
  background: #f1f5f9;
}
.frame-box iframe { width: 100%; height: 100%; border: 0; }
.helper { font-size: 0.86rem; color: var(--muted); margin-top: 10px; }

/* Footer */
footer {
  background: var(--navy);
  color: #cbd5e1;
  padding: 26px 16px;
  font-size: 0.9rem;
}
.footer-inner {
  max-width: 1120px;
  margin: 0 auto;
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  gap: 12px;
}
footer a { color: #fde68a; text-decoration: none; word-break: break-all; }
</style>
</head>
<body>

<div class="topbar">
  <div class="topbar-inner">
    <span>Ấp Tân Tây, xã Tân Phú, tỉnh Tây Ninh · Mã Plus: F574+XWG</span>
    <span>MST: 3900831820 · ĐT: 066 3753 348 · <a href="http://thptleduan.giaoductayninh.vn/" target="_blank" rel="noopener noreferrer">Cổng trường ↗</a></span>
  </div>
</div>

<header class="site-header">
  <div class="header-inner">
    <div class="emblem">LĐ</div>
    <div class="header-text">
      <h1>TRƯỜNG THPT LÊ DUẨN</h1>
      <p>Tiền thân: Trường THPT Tân Hưng (đổi tên năm 2026) · Hoạt động từ 02/10/2009</p>
      <div class="header-meta">
        <span class="pill">28 phòng học kiên cố</span>
        <span class="pill">&gt; 700 học sinh</span>
        <span class="pill">Học sinh 3 tốt</span>
      </div>
    </div>
  </div>
</header>

<div class="nav-wrap">
  <nav class="nav-scroll" aria-label="Điều hướng chính">
    <a href="#gioi-thieu">Giới thiệu</a>
    <a href="#nhan-su">Ban Giám hiệu &amp; Đoàn</a>
    <a href="#hoat-dong">Phong trào</a>
    <a href="#thu-vien">Thư viện ảnh</a>
    <a href="#dang-ky">Đăng ký</a>
    <a href="#cong-thong-tin">Cổng thông tin</a>
    <a class="cta" href="http://thptleduan.giaoductayninh.vn/" target="_blank" rel="noopener noreferrer">Website Sở/Trường ↗</a>
  </nav>
</div>

<main class="container">
  <div class="kpi-grid">
    <div class="kpi"><strong>Thầy Lê Huy Hồng</strong><span>Hiệu trưởng (từ 10/2026)</span></div>
    <div class="kpi"><strong>28 phòng học</strong><span>Quy mô &gt; 700 học sinh</span></div>
    <div class="kpi"><strong>4 mảng lớn</strong><span>Đoàn &amp; phong trào</span></div>
    <div class="kpi"><strong>10 tư liệu</strong><span>Kho ảnh hoạt động</span></div>
  </div>

  <section class="card" id="gioi-thieu">
    <div class="card-head">
      <h2>Giới thiệu chung</h2>
      <span class="card-sub">Sở GD&amp;ĐT Tây Ninh</span>
    </div>
    <p>
      <strong>Trường THPT Lê Duẩn</strong> (tiền thân là Trường THPT Tân Hưng, đổi tên năm 2026) đi vào hoạt động từ
      <strong>02/10/2009</strong>, tọa lạc tại <mark>ấp Tân Tây, xã Tân Phú, tỉnh Tây Ninh</mark> (mã bản đồ
      <strong>F574+XWG</strong>, tham khảo khoảng 36 phút lái xe).
    </p>
    <p>
      Nhà trường có <strong>28 phòng học kiên cố</strong>, phòng chức năng, phòng thực hành bộ môn phục vụ hơn
      <strong>700 học sinh</strong> ở cả 3 khối. Các tổ chuyên môn (Toán – Tin học, Sinh – Ngữ văn – Lịch sử – Địa lí...)
      tập trung ôn thi THPT và bồi dưỡng học sinh giỏi.
    </p>
    <blockquote>“Vì lợi ích mười năm thì phải trồng cây, vì lợi ích trăm năm thì phải trồng người.” — Hồ Chí Minh</blockquote>
  </section>

  <section class="card" id="nhan-su">
    <div class="card-head">
      <h2>Ban Giám hiệu &amp; Đoàn trường</h2>
      <span class="card-sub">Nhiệm kỳ hiện tại</span>
    </div>
    <div class="table-wrap">
      <table>
        <thead>
          <tr><th>STT</th><th>Chức vụ</th><th>Họ và tên</th><th>Ghi chú</th></tr>
        </thead>
        <tbody>
          <tr><td>1</td><td>Hiệu trưởng</td><td>Thầy Lê Huy Hồng</td><td>Điều động từ 10/2026 (thay thầy Nguyễn Hải Nguyên)</td></tr>
          <tr><td>2</td><td>Phó Hiệu trưởng</td><td>Thầy Nguyễn Thịnh Hùng</td><td>Ban Giám hiệu đương nhiệm</td></tr>
          <tr><td>3</td><td>Phó Hiệu trưởng</td><td>Cô Hoàng Thị Thanh Vân</td><td>Ban Giám hiệu đương nhiệm</td></tr>
          <tr><td>4</td><td>Bí thư Đoàn trường</td><td>Thầy Nguyễn Tuấn Tuyến</td><td>Đoàn TNCS Hồ Chí Minh</td></tr>
          <tr><td>5</td><td>Phó Bí thư Đoàn trường</td><td>Cô Trần Thị Thùy Dương</td><td>Đoàn TNCS Hồ Chí Minh</td></tr>
        </tbody>
      </table>
    </div>
    <p class="helper" style="margin-top:12px">
      Kênh thông tin chính thức: <strong>Fanpage Đoàn Trường THPT Lê Duẩn - Tân Phú - Tây Ninh</strong> (tuyển sinh lớp 10 năm học 2026–2027, 3 công khai, lịch thi).
    </p>
  </section>

  <section class="card" id="hoat-dong">
    <div class="card-head">
      <h2>Hoạt động phong trào tiêu biểu</h2>
      <span class="card-sub">4 mảng chính</span>
    </div>
    <div class="two-col">
      <div class="sub-box">
        <h3>Văn hóa – Văn nghệ &amp; CLB</h3>
        <ul>
          <li>CLB Âm nhạc &amp; đội năng khiếu, góp mặt tại Gala Chung kết Liên hoan nghệ thuật <em>“Sóng Xanh”</em> tỉnh Tây Ninh lần thứ II (12/2026).</li>
          <li>Hội thi văn nghệ, báo tường, sản phẩm sáng tạo dịp 20/11 và 26/3.</li>
        </ul>
      </div>
      <div class="sub-box">
        <h3>Tình nguyện &amp; An sinh</h3>
        <ul>
          <li>Tiếp sức mùa thi cho tuyển sinh lớp 10 và tốt nghiệp THPT.</li>
          <li>Phối hợp Đoàn xã Tân Phú vệ sinh môi trường, hưởng ứng ASEAN phòng chống sốt xuất huyết, đền ơn đáp nghĩa.</li>
        </ul>
      </div>
      <div class="sub-box">
        <h3>Khuyến học &amp; Hướng nghiệp</h3>
        <ul>
          <li>Quỹ học bổng <em>Ánh Sáng Tân Hưng</em> phối hợp Vietcombank.</li>
          <li>Tư vấn tuyển sinh, định hướng nghề nghiệp, kỹ năng sống cho khối 10, 11, 12.</li>
        </ul>
      </div>
      <div class="sub-box">
        <h3>Học tập &amp; Thể thao</h3>
        <ul>
          <li>Thi đua “Học tốt – Rèn luyện chăm”, xét danh hiệu <strong>Học sinh 3 tốt</strong> (Đạo đức – Học tập – Thể lực).</li>
          <li>Giải bóng đá, bóng chuyền, cầu lông và trải nghiệm truyền thống.</li>
        </ul>
      </div>
    </div>
  </section>

  <section class="card" id="thu-vien">
    <div class="card-head">
      <h2>Thư viện hình ảnh</h2>
      <span class="card-sub">Chạm để phóng to</span>
    </div>
    <div class="gallery">
      <figure class="photo-card" style="--g1:#0b2c59;--g2:#1d6fd6">
        <div class="photo-frame"><img src="IMG_7407.jpeg" alt="Lễ Khai giảng năm học 2026 – 2027" /><div class="photo-alt">Lễ Khai giảng 2026 – 2027</div></div>
        <figcaption class="photo-caption">Lễ Khai giảng năm học 2026 – 2027</figcaption>
      </figure>
      <figure class="photo-card" style="--g1:#9d174d;--g2:#f43f5e">
        <div class="photo-frame"><img src="IMG_7406.jpeg" alt="Ánh Sáng Tân Hưng" /><div class="photo-alt">Ánh Sáng Tân Hưng</div></div>
        <figcaption class="photo-caption">Hướng nghiệp &amp; Học bổng “Ánh Sáng Tân Hưng”</figcaption>
      </figure>
      <figure class="photo-card" style="--g1:#065f46;--g2:#10b981">
        <div class="photo-frame"><img src="IMG_7403.jpeg" alt="Tuyên truyền pháp luật" /><div class="photo-alt">Tuyên truyền pháp luật</div></div>
        <figcaption class="photo-caption">Sinh hoạt tuyên truyền pháp luật tại sân trường</figcaption>
      </figure>
      <figure class="photo-card" style="--g1:#1e3a8a;--g2:#06b6d4">
        <div class="photo-frame"><img src="IMG_7402.jpeg" alt="Chọn ngành nghề" /><div class="photo-alt">Chọn ngành nghề</div></div>
        <figcaption class="photo-caption">Tư vấn chọn ngành nghề trong kỷ nguyên số</figcaption>
      </figure>
      <figure class="photo-card" style="--g1:#7c2d12;--g2:#f59e0b">
        <div class="photo-frame"><img src="IMG_7401.jpeg" alt="Giai Điệu Tuổi Hồng" /><div class="photo-alt">Giai Điệu Tuổi Hồng</div></div>
        <figcaption class="photo-caption">Văn nghệ “Giai Điệu Tuổi Hồng” 20/11</figcaption>
      </figure>
      <figure class="photo-card" style="--g1:#1d4ed8;--g2:#38bdf8">
        <div class="photo-frame"><img src="IMG_7400.jpeg" alt="Tiếp sức mùa thi 2026" /><div class="photo-alt">Tiếp sức mùa thi 2026</div></div>
        <figcaption class="photo-caption">Chiến dịch Tiếp sức mùa thi 2026</figcaption>
      </figure>
      <figure class="photo-card" style="--g1:#312e81;--g2:#6366f1">
        <div class="photo-frame"><img src="IMG_7399.jpeg" alt="Đại hội Đoàn trường" /><div class="photo-alt">Đại hội Đoàn trường</div></div>
        <figcaption class="photo-caption">Đại hội Đại biểu Đoàn trường</figcaption>
      </figure>
      <figure class="photo-card" style="--g1:#14532d;--g2:#22c55e">
        <div class="photo-frame"><img src="IMG_7398.jpeg" alt="Sinh hoạt giao lưu" /><div class="photo-alt">Sinh hoạt giao lưu</div></div>
        <figcaption class="photo-caption">Sinh hoạt giao lưu cùng lực lượng vũ trang</figcaption>
      </figure>
      <figure class="photo-card" style="--g1:#0f172a;--g2:#475569">
        <div class="photo-frame"><img src="IMG_7067.jpg" alt="Lưu niệm tập thể lớp" /><div class="photo-alt">Lưu niệm tập thể lớp</div></div>
        <figcaption class="photo-caption">Lưu niệm tập thể lớp &amp; khen thưởng</figcaption>
      </figure>
      <figure class="photo-card" style="--g1:#991b1b;--g2:#ef4444">
        <div class="photo-frame"><img src="IMG_6111.jpeg" alt="Hội thao kéo co" /><div class="photo-alt">Hội thao kéo co</div></div>
        <figcaption class="photo-caption">Hội thao kéo co tại sân trường</figcaption>
      </figure>
    </div>
  </section>

  <section class="card" id="dang-ky">
    <div class="card-head">
      <h2>Đăng ký tham gia hoạt động</h2>
      <span class="card-sub">Đoàn trường</span>
    </div>
    <form id="regForm">
      <div class="form-grid">
        <div class="field">
          <label class="lbl" for="hoten">Họ và tên</label>
          <input type="text" id="hoten" name="hoten" placeholder="Nhập họ và tên" required />
        </div>
        <div class="field">
          <label class="lbl" for="email">Email liên hệ</label>
          <input type="email" id="email" name="email" placeholder="example@gmail.com" required />
        </div>
        <div class="field">
          <label class="lbl" for="ngaysinh">Ngày sinh</label>
          <input type="date" id="ngaysinh" name="ngaysinh" />
        </div>
        <div class="field">
          <label class="lbl" for="lop">Khối lớp</label>
          <select id="lop" name="lop">
            <option value="10">Khối 10</option>
            <option value="11">Khối 11</option>
            <option value="12" selected>Khối 12</option>
          </select>
        </div>
      </div>
      <div class="field">
        <span class="lbl">Giới tính</span>
        <div class="checks">
          <label><input type="radio" name="gt" value="nam" /> Nam</label>
          <label><input type="radio" name="gt" value="nu" checked /> Nữ</label>
        </div>
      </div>
      <div class="field">
        <span class="lbl">Mảng muốn tham gia</span>
        <div class="checks">
          <label><input type="checkbox" name="hd" value="vannghe" /> Văn nghệ / Sóng Xanh</label>
          <label><input type="checkbox" name="hd" value="thethao" /> Bóng đá / Bóng chuyền / Cầu lông</label>
          <label><input type="checkbox" name="hd" value="tinhnguyen" /> Tiếp sức mùa thi</label>
          <label><input type="checkbox" name="hd" value="hocbong" /> Hướng nghiệp &amp; Học bổng</label>
        </div>
      </div>
      <div class="field">
        <label class="lbl" for="ghichu">Ghi chú / Đề xuất</label>
        <textarea id="ghichu" name="ghichu" rows="3" placeholder="Nhập lời nhắn hoặc câu hỏi..."></textarea>
      </div>
      <div class="actions">
        <button type="submit" class="btn-primary">Gửi đăng ký</button>
        <button type="reset" class="btn-ghost">Nhập lại</button>
      </div>
      <div class="form-ok" id="regOk">Đã ghi nhận đăng ký. Cảm ơn bạn!</div>
    </form>
  </section>

  <section class="card" id="cong-thong-tin">
    <div class="card-head">
      <h2>Cổng thông tin nhà trường</h2>
      <span class="card-sub">Iframe</span>
    </div>
    <div class="frame-box">
      <iframe src="http://thptleduan.giaoductayninh.vn/" title="Cổng thông tin Trường THPT Lê Duẩn"></iframe>
    </div>
    <p class="helper">Nếu khung không tải do khác giao thức HTTPS/HTTP, mở trực tiếp tại <a href="http://thptleduan.giaoductayninh.vn/" target="_blank" rel="noopener noreferrer">thptleduan.giaoductayninh.vn</a>.</p>
  </section>
</main>

<footer>
  <div class="footer-inner">
    <span>© 2026 Trường THPT Lê Duẩn – Tân Phú, Tây Ninh · MST: 3900831820</span>
    <a href="http://thptleduan.giaoductayninh.vn/" target="_blank" rel="noopener noreferrer">http://thptleduan.giaoductayninh.vn/</a>
  </div>
</footer>

<div class="lightbox" id="lightbox" role="dialog" aria-modal="true" aria-label="Xem ảnh phóng to">
  <button class="lightbox-x" id="lbClose" aria-label="Đóng">&times;</button>
  <img id="lbImg" src="" alt="Ảnh phóng to" />
</div>

<script>
document.querySelectorAll(".photo-frame img").forEach(function (img) {
  img.addEventListener("error", function () {
    var frame = img.closest(".photo-frame");
    if (frame) frame.classList.add("missing");
  });
});

var form = document.getElementById("regForm");
var ok = document.getElementById("regOk");
form.addEventListener("submit", function (e) { e.preventDefault(); ok.style.display = "block"; });
form.addEventListener("reset", function () { ok.style.display = "none"; });

var lb = document.getElementById("lightbox");
var lbImg = document.getElementById("lbImg");
document.querySelectorAll(".photo-card").forEach(function (card) {
  card.addEventListener("click", function () {
    var frame = card.querySelector(".photo-frame");
    var img = card.querySelector("img");
    if (!frame || frame.classList.contains("missing") || !img || !img.complete || !img.naturalWidth) return;
    lbImg.src = img.currentSrc || img.src;
    lb.classList.add("open");
  });
});
function closeLb() { lb.classList.remove("open"); lbImg.src = ""; }
document.getElementById("lbClose").addEventListener("click", closeLb);
lb.addEventListener("click", function (e) { if (e.target === lb) closeLb(); });
document.addEventListener("keydown", function (e) { if (e.key === "Escape") closeLb(); });
</script>
</body>
</html>
