<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Trường THPT Lê Duẩn – Tân Phú, Tây Ninh</title>
<style>
:root {
  --navy: #0a2540;
  --navy-2: #123b6d;
  --blue: #1a66cc;
  --sky: #eaf3ff;
  --gold: #f5b700;
  --gold-soft: #fff8db;
  --bg: #f3f6fa;
  --card: #ffffff;
  --ink: #162235;
  --muted: #5a6a80;
  --line: #e2e8f0;
  --radius: 16px;
  --shadow: 0 10px 30px rgba(10, 37, 64, 0.08);
}
* { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; }
body {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
  background: var(--bg);
  color: var(--ink);
  line-height: 1.7;
  -webkit-font-smoothing: antialiased;
}

/* Top info bar */
.topbar {
  background: #06182c;
  color: #cbd5e1;
  font-size: 0.8rem;
  padding: 7px 16px;
}
.topbar-inner {
  max-width: 1140px;
  margin: 0 auto;
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  gap: 8px;
}
.topbar a { color: #fde68a; text-decoration: none; font-weight: 600; }

/* Hero banner */
.hero {
  background:
    radial-gradient(circle at 85% 20%, rgba(245, 183, 0, 0.22), transparent 36%),
    radial-gradient(circle at 12% 80%, rgba(26, 102, 204, 0.45), transparent 40%),
    linear-gradient(135deg, var(--navy) 0%, var(--navy-2) 58%, #1a5eb8 100%);
  color: #fff;
  padding: 38px 16px 68px;
}
.hero-inner {
  max-width: 1140px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  gap: 22px;
  flex-wrap: wrap;
}
.emblem {
  width: 82px;
  height: 82px;
  border-radius: 22px;
  background: #fff;
  color: var(--navy);
  font-weight: 900;
  font-size: 1.5rem;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 4px solid var(--gold);
  box-shadow: 0 12px 28px rgba(0, 0, 0, 0.22);
  flex-shrink: 0;
}
.hero-kicker {
  display: inline-block;
  font-size: 0.78rem;
  text-transform: uppercase;
  letter-spacing: 1px;
  color: #fde68a;
  font-weight: 700;
  margin-bottom: 4px;
}
.hero h1 { font-size: clamp(1.55rem, 4vw, 2.35rem); line-height: 1.2; letter-spacing: 0.3px; }
.hero p { color: #dbeafe; font-size: 0.98rem; margin-top: 6px; max-width: 680px; }
.hero-chips { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 14px; }
.chip {
  background: rgba(255, 255, 255, 0.13);
  border: 1px solid rgba(255, 255, 255, 0.24);
  padding: 4px 12px;
  border-radius: 999px;
  font-size: 0.82rem;
  font-weight: 600;
}

/* Sticky swipeable nav */
.nav-wrap {
  position: sticky;
  top: 0;
  z-index: 200;
  background: rgba(255, 255, 255, 0.97);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--line);
  box-shadow: 0 4px 14px rgba(10, 37, 64, 0.04);
}
.nav-scroll {
  max-width: 1140px;
  margin: 0 auto;
  padding: 9px 16px;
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
  padding: 7px 14px;
  border-radius: 999px;
  transition: 0.15s;
}
.nav-scroll a:hover { background: var(--sky); color: var(--navy); }
.nav-scroll a.nav-cta {
  background: var(--gold);
  color: #0a2540;
  font-weight: 700;
  margin-left: auto;
}

/* Main */
.container { max-width: 1140px; margin: 0 auto; padding: 0 16px 60px; }

/* Overlapping KPI bar */
.kpi-bar {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 14px;
  margin: -38px 0 26px;
  position: relative;
  z-index: 10;
}
@media (max-width: 820px) { .kpi-bar { grid-template-columns: repeat(2, minmax(0, 1fr)); } }
.kpi {
  background: var(--card);
  border: 1px solid var(--line);
  border-top: 4px solid var(--gold);
  border-radius: 14px;
  padding: 16px 18px;
  box-shadow: var(--shadow);
}
.kpi strong { display: block; font-size: 1.15rem; color: var(--navy); }
.kpi span { font-size: 0.83rem; color: var(--muted); }

/* Section Card */
.section {
  background: var(--card);
  border: 1px solid var(--line);
  border-radius: var(--radius);
  padding: 28px;
  margin-bottom: 22px;
  box-shadow: var(--shadow);
  scroll-margin-top: 66px;
}
@media (max-width: 600px) { .section { padding: 20px 16px; } }
.section-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 18px;
  padding-bottom: 12px;
  border-bottom: 2px solid #edf2f7;
}
.section-head h2 {
  font-size: 1.32rem;
  color: var(--navy);
  display: flex;
  align-items: center;
  gap: 10px;
}
.section-tag {
  font-size: 0.78rem;
  font-weight: 700;
  color: var(--blue);
  background: var(--sky);
  padding: 4px 10px;
  border-radius: 999px;
}

p { margin-bottom: 12px; color: #243447; }
mark { background: var(--gold-soft); color: var(--ink); padding: 1px 6px; border-radius: 4px; font-weight: 600; }
blockquote {
  margin: 16px 0 6px;
  padding: 14px 18px;
  background: linear-gradient(90deg, var(--sky), #f8fbff);
  border-left: 4px solid var(--blue);
  border-radius: 0 12px 12px 0;
  color: var(--navy);
  font-style: italic;
}

/* Info Grid */
.info-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 14px;
  margin-top: 14px;
}
@media (max-width: 740px) { .info-grid { grid-template-columns: 1fr; } }
.info-box {
  background: #f8fafd;
  border: 1px solid var(--line);
  border-radius: 13px;
  padding: 16px 18px;
}
.info-box h3 {
  font-size: 0.98rem;
  color: var(--navy);
  margin-bottom: 8px;
  display: flex;
  align-items: center;
  gap: 8px;
}
ul, ol { padding-left: 20px; }
li { margin-bottom: 7px; color: #243447; font-size: 0.95rem; }

/* Activity colored cards */
.act-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 16px;
}
@media (max-width: 760px) { .act-grid { grid-template-columns: 1fr; } }
.act-card {
  border: 1px solid var(--line);
  border-radius: 14px;
  padding: 18px;
  background: #fff;
  border-left: 5px solid var(--accent, var(--blue));
}
.act-card h3 { font-size: 1.02rem; color: var(--navy); margin-bottom: 10px; }

/* 3 tốt strip */
.tri-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 12px;
  margin-top: 16px;
}
@media (max-width: 720px) { .tri-grid { grid-template-columns: 1fr; } }
.tri-card {
  background: #f8fafd;
  border: 1px solid var(--line);
  border-radius: 12px;
  padding: 14px 16px;
}
.tri-card strong { display: block; color: var(--navy); margin-bottom: 4px; }
.tri-card span { font-size: 0.9rem; color: var(--muted); }

/* Table */
.table-wrap { overflow-x: auto; border: 1px solid var(--line); border-radius: 12px; }
table { width: 100%; border-collapse: collapse; min-width: 580px; font-size: 0.94rem; }
th, td { padding: 13px 15px; text-align: left; border-bottom: 1px solid var(--line); }
thead th { background: var(--navy); color: #fff; font-weight: 600; }
tbody tr:nth-child(even) { background: #f8fbff; }
tbody tr:last-child td { border-bottom: none; }

/* Gallery */
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(225px, 1fr));
  gap: 16px;
}
.photo-card {
  background: #fff;
  border: 1px solid var(--line);
  border-radius: 13px;
  overflow: hidden;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
}
.photo-card:hover { transform: translateY(-4px); box-shadow: 0 12px 26px rgba(10, 37, 64, 0.12); }
.photo-frame {
  position: relative;
  aspect-ratio: 16 / 10;
  background: linear-gradient(135deg, var(--g1, #0a2540), var(--g2, #1a66cc));
  overflow: hidden;
}
.photo-frame img { width: 100%; height: 100%; object-fit: cover; display: block; }
.photo-alt {
  display: none;
  width: 100%;
  height: 100%;
  padding: 16px;
  color: #fff;
  align-items: flex-end;
  font-weight: 700;
  font-size: 0.98rem;
  line-height: 1.3;
}
.photo-frame.missing img { display: none; }
.photo-frame.missing .photo-alt { display: flex; }
.photo-caption { padding: 12px 14px; font-size: 0.9rem; font-weight: 600; color: var(--navy); }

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
  box-shadow: 0 0 0 3px rgba(26, 102, 204, 0.14);
}
.checks { display: flex; flex-wrap: wrap; gap: 10px 18px; }
.checks label { display: inline-flex; align-items: center; gap: 7px; font-size: 0.93rem; cursor: pointer; }
.actions { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 8px; }
.btn-primary, .btn-ghost {
  padding: 11px 22px;
  border-radius: 10px;
  font-size: 0.94rem;
  font-weight: 700;
  border: none;
  cursor: pointer;
  font-family: inherit;
}
.btn-primary { background: var(--navy); color: #fff; }
.btn-primary:hover { background: var(--blue); }
.btn-ghost { background: #eef2f7; color: var(--ink); }
.form-ok {
  display: none;
  margin-top: 14px;
  padding: 12px 15px;
  border-radius: 10px;
  background: #ecfdf5;
  border: 1px solid #86efac;
  color: #166534;
  font-weight: 600;
}

/* Lightbox */
.lightbox {
  display: none;
  position: fixed;
  inset: 0;
  background: rgba(6, 15, 30, 0.92);
  z-index: 500;
  align-items: center;
  justify-content: center;
  padding: 20px;
}
.lightbox.open { display: flex; }
.lightbox img { max-width: 94vw; max-height: 85vh; border-radius: 12px; }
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
  height: 430px;
  border: 1px solid var(--line);
  border-radius: 12px;
  overflow: hidden;
  background: #f1f5f9;
}
.frame-box iframe { width: 100%; height: 100%; border: 0; }
.helper { font-size: 0.87rem; color: var(--muted); margin-top: 10px; }

/* Footer */
footer {
  background: var(--navy);
  color: #cbd5e1;
  padding: 28px 16px;
  font-size: 0.9rem;
}
.footer-inner {
  max-width: 1140px;
  margin: 0 auto;
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  gap: 12px;
}
footer a { color: #fde68a; text-decoration: none; font-weight: 600; word-break: break-all; }
</style>
</head>
<body>

<div class="topbar">
  <div class="topbar-inner">
    <span>Ấp Tân Tây, xã Tân Phú, tỉnh Tây Ninh · Bản đồ: F574+XWG</span>
    <span>MST: 3900831820 · ĐT: 066 3753 348 · <a href="http://thptleduan.giaoductayninh.vn/" target="_blank" rel="noopener noreferrer">thptleduan.giaoductayninh.vn ↗</a></span>
  </div>
</div>

<header class="site-header hero">
  <div class="hero-inner">
    <div class="emblem">LĐ</div>
    <div>
      <span class="hero-kicker">Sở Giáo dục &amp; Đào tạo Tây Ninh</span>
      <h1>TRƯỜNG THPT LÊ DUẨN</h1>
      <p>Tiền thân là Trường THPT Tân Hưng (chính thức đổi tên năm 2026) · Đi vào hoạt động từ ngày 02/10/2009.</p>
      <div class="hero-chips">
        <span class="chip">28 phòng học kiên cố</span>
        <span class="chip">Hơn 700 học sinh</span>
        <span class="chip">3 khối lớp</span>
        <span class="chip">Học sinh 3 tốt</span>
      </div>
    </div>
  </div>
</header>

<div class="nav-wrap">
  <nav class="nav-scroll" aria-label="Điều hướng chính">
    <a href="#tong-quan">Tổng quan</a>
    <a href="#nhan-su">Ban Giám hiệu</a>
    <a href="#doan-truong">Đoàn trường</a>
    <a href="#phong-trao">Phong trào</a>
    <a href="#tuyen-sinh">Tuyển sinh &amp; Học liệu</a>
    <a href="#thu-vien">Thư viện ảnh</a>
    <a href="#dang-ky">Đăng ký</a>
    <a href="#cong-thong-tin">Cổng thông tin</a>
    <a class="nav-cta" href="http://thptleduan.giaoductayninh.vn/" target="_blank" rel="noopener noreferrer">Trang trường ↗</a>
  </nav>
</div>

<main class="container">
  <div class="kpi-bar">
    <div class="kpi"><strong>Thầy Lê Huy Hồng</strong><span>Hiệu trưởng (từ 01/10/2026)</span></div>
    <div class="kpi"><strong>28 phòng học</strong><span>Đầy đủ phòng thực hành</span></div>
    <div class="kpi"><strong>&gt; 700 học sinh</strong><span>Phục vụ cả 3 khối lớp</span></div>
    <div class="kpi"><strong>02/10/2009</strong><span>Ngày đi vào hoạt động</span></div>
  </div>

  <section class="section" id="tong-quan">
    <div class="section-head">
      <h2>1. Giới thiệu chung về nhà trường</h2>
      <span class="section-tag">Lịch sử &amp; Liên hệ</span>
    </div>
    <p>
      <strong>Trường THPT Lê Duẩn</strong> (được liệt kê trong danh sách Sở GD&amp;ĐT Tây Ninh tại <mark>ấp Tân Tây, xã Tân Phú, tỉnh Tây Ninh</mark>,
      trên bản đồ là Trường THPT Lê Duẩn tại <strong>F574+XWG, Tân Tây, Tân Phú, Tây Ninh</strong>) là cơ sở giáo dục công lập trọng điểm
      phục vụ nhu cầu học tập bậc trung học phổ thông của học sinh khu vực xã Tân Phú và các vùng lân cận thuộc tỉnh Tây Ninh.
    </p>
    <div class="info-grid">
      <div class="info-box">
        <h3>Thông tin pháp lý &amp; liên hệ</h3>
        <ul>
          <li><strong>Địa chỉ Sở GD&amp;ĐT:</strong> Ấp Tân Tây, xã Tân Phú, tỉnh Tây Ninh.</li>
          <li><strong>Địa chỉ bản đồ:</strong> F574+XWG, Tân Tây, Tân Phú, Tây Ninh (tham khảo khoảng 36 phút lái xe từ vị trí yêu cầu).</li>
          <li><strong>Mã số thuế:</strong> 3900831820 (đơn vị sự nghiệp/hành chính, hoạt động 02/10/2009, quản lý bởi Thuế cơ sở 10 tỉnh Tây Ninh).</li>
          <li><strong>Điện thoại:</strong> 066 3753 348.</li>
        </ul>
      </div>
      <div class="info-box">
        <h3>Lịch sử, quy mô &amp; tổ chức</h3>
        <ul>
          <li><strong>Tiền thân:</strong> Trường THPT Tân Hưng, chính thức đổi tên thành Trường THPT Lê Duẩn năm 2026.</li>
          <li><strong>Cơ sở vật chất:</strong> Khuôn viên khang trang với 28 phòng học kiên cố, đầy đủ phòng chức năng, phòng thực hành bộ môn phục vụ dạy – học và thi cử cho hơn 700 học sinh.</li>
          <li><strong>Tổ chức đoàn thể:</strong> Chi bộ Đảng, Công đoàn, Đoàn thanh niên, Hội Chữ Thập Đỏ và các tổ chuyên môn.</li>
          <li><strong>Tổ chuyên môn:</strong> Tổ Toán – Tin học, Tổ Sinh – Ngữ văn – Lịch sử – Địa lí... nâng cao chất lượng ôn thi tốt nghiệp THPT và bồi dưỡng học sinh giỏi.</li>
        </ul>
      </div>
    </div>
    <blockquote>“Vì lợi ích mười năm thì phải trồng cây, vì lợi ích trăm năm thì phải trồng người.” — Hồ Chí Minh</blockquote>
  </section>

  <section class="section" id="nhan-su">
    <div class="section-head">
      <h2>2. Bộ máy lãnh đạo &amp; Ban Chấp hành Đoàn trường</h2>
      <span class="section-tag">Đương nhiệm</span>
    </div>
    <div class="table-wrap">
      <table>
        <thead>
          <tr><th>STT</th><th>Chức vụ</th><th>Họ và tên</th><th>Ghi chú</th></tr>
        </thead>
        <tbody>
          <tr><td>1</td><td>Hiệu trưởng</td><td>Thầy Lê Huy Hồng</td><td>Nhận quyết định điều động từ ngày 01/10/2026, thay thầy Nguyễn Hải Nguyên (chuyển sang làm Hiệu trưởng Trường THPT Tân Châu)</td></tr>
          <tr><td>2</td><td>Phó Hiệu trưởng</td><td>Thầy Nguyễn Thịnh Hùng</td><td>Ban Giám hiệu đương nhiệm</td></tr>
          <tr><td>3</td><td>Phó Hiệu trưởng</td><td>Cô Hoàng Thị Thanh Vân</td><td>Ban Giám hiệu đương nhiệm</td></tr>
          <tr><td>4</td><td>Bí thư Đoàn trường</td><td>Thầy Nguyễn Tuấn Tuyến</td><td>Ban Chấp hành Đoàn trường</td></tr>
          <tr><td>5</td><td>Phó Bí thư Đoàn trường</td><td>Cô Trần Thị Thùy Dương</td><td>Ban Chấp hành Đoàn trường</td></tr>
        </tbody>
      </table>
    </div>
    <p class="helper">Hồ sơ giới thiệu/đăng ký thuế cũ từng ghi nhận thầy Nguyễn Hải Nguyên là người đại diện theo đăng ký thuế và cô Hoàng Thị Thanh Vân giữ chức Phó Hiệu trưởng.</p>
  </section>

  <section class="section" id="doan-truong">
    <div class="section-head">
      <h2>3. Tổ chức Đoàn TNCS Hồ Chí Minh nhà trường</h2>
      <span class="section-tag">Nòng cốt phong trào</span>
    </div>
    <div class="info-grid">
      <div class="info-box">
        <h3>Vai trò &amp; nhiệm vụ</h3>
        <ul>
          <li>Là cầu nối trực tiếp giữa Ban Giám hiệu với đoàn viên, thanh niên học sinh.</li>
          <li>Phụ trách công tác giáo dục tư tưởng, nề nếp tác phong học đường.</li>
          <li>Quản lý các câu lạc bộ sở thích và điều phối toàn bộ hoạt động ngoại khóa.</li>
        </ul>
      </div>
      <div class="info-box">
        <h3>Kênh thông tin chính thức</h3>
        <ul>
          <li>Ban Chấp hành gồm thầy <strong>Nguyễn Tuấn Tuyến</strong> (Bí thư) và cô <strong>Trần Thị Thùy Dương</strong> (Phó Bí thư).</li>
          <li>Các kế hoạch, thông báo lịch thi, kết quả phong trào và tin tức học đường được cập nhật thường xuyên trên <strong>Fanpage Đoàn Trường THPT Lê Duẩn - Tân Phú - Tây Ninh</strong>.</li>
        </ul>
      </div>
    </div>
  </section>

  <section class="section" id="phong-trao">
    <div class="section-head">
      <h2>4. Các hoạt động phong trào tiêu biểu</h2>
      <span class="section-tag">4 mảng chính</span>
    </div>
    <div class="act-grid">
      <div class="act-card" style="--accent:#1a66cc">
        <h3>Văn hóa – Văn nghệ &amp; Câu lạc bộ</h3>
        <ul>
          <li>Duy trì hoạt động của Câu lạc bộ Âm nhạc và các đội nhóm năng khiếu, tích cực tham gia sân chơi cấp tỉnh (tiêu biểu là góp mặt tại đêm Gala Chung kết Liên hoan nghệ thuật <em>“Sóng Xanh”</em> tỉnh Tây Ninh lần thứ II vào tháng 12/2026).</li>
          <li>Tổ chức các hội thi văn nghệ, làm báo tường, thiết kế sản phẩm sáng tạo chào mừng ngày Nhà giáo Việt Nam 20/11, ngày thành lập Đoàn 26/3 và các ngày lễ lớn.</li>
        </ul>
      </div>
      <div class="act-card" style="--accent:#0f766e">
        <h3>Tình nguyện vì cộng đồng &amp; An sinh xã hội</h3>
        <ul>
          <li>Triển khai chiến dịch <strong>Tiếp sức mùa thi</strong> hằng năm để hỗ trợ thí sinh và phụ huynh trong kỳ thi tuyển sinh lớp 10 và thi tốt nghiệp THPT.</li>
          <li>Phối hợp chặt chẽ với Đoàn xã Tân Phú thực hiện các đợt ra quân vệ sinh môi trường, phòng chống dịch bệnh (hưởng ứng ngày ASEAN phòng, chống sốt xuất huyết) và hoạt động đền ơn đáp nghĩa tại địa phương.</li>
        </ul>
      </div>
      <div class="act-card" style="--accent:#b45309">
        <h3>Khuyến học – Khuyến tài &amp; Hướng nghiệp</h3>
        <ul>
          <li>Phối hợp với các đơn vị tài trợ như <strong>Quỹ học bổng Ánh Sáng Tân Hưng</strong> và <strong>Vietcombank</strong> trao học bổng tiếp sức đến trường cho học sinh có hoàn cảnh khó khăn đạt thành tích tốt.</li>
          <li>Tổ chức các buổi tư vấn tuyển sinh, định hướng nghề nghiệp và giáo dục kỹ năng sống cho học sinh khối 10, 11, 12.</li>
        </ul>
      </div>
      <div class="act-card" style="--accent:#be123c">
        <h3>Học tập &amp; Rèn luyện kỹ năng</h3>
        <ul>
          <li>Phát động phong trào thi đua “Học tốt – Rèn luyện chăm”, tuyên dương danh hiệu <strong>“Học sinh 3 tốt”</strong> các cấp.</li>
          <li>Tổ chức các giải thể thao học đường (bóng đá, bóng chuyền, cầu lông) và các hoạt động trải nghiệm gắn với truyền thống nhà trường.</li>
        </ul>
      </div>
    </div>

    <div class="tri-grid">
      <div class="tri-card"><strong>1. Đạo đức tốt</strong><span>Rèn luyện tốt, tích cực tham gia hoạt động Đoàn – Hội.</span></div>
      <div class="tri-card"><strong>2. Học tập tốt</strong><span>Kết quả học tập cao, chủ động, sáng tạo trong học tập.</span></div>
      <div class="tri-card"><strong>3. Thể lực tốt</strong><span>Đạt chuẩn rèn luyện thể chất hoặc có giải thể thao.</span></div>
    </div>
  </section>

  <section class="section" id="tuyen-sinh">
    <div class="section-head">
      <h2>5. Tuyển sinh &amp; Học liệu</h2>
      <span class="section-tag">Thông tin công khai</span>
    </div>
    <div class="info-grid">
      <div class="info-box">
        <h3>Tuyển sinh lớp 10</h3>
        <p>Nhà trường cập nhật các thông báo kết quả tuyển sinh, trả hồ sơ và làm thủ tục nhập học lớp 10 (bao gồm đợt năm học 2026–2027) trên cổng thông tin nhà trường và fanpage Đoàn trường.</p>
      </div>
      <div class="info-box">
        <h3>Báo cáo &amp; Tài nguyên học tập</h3>
        <p>Cung cấp các mục hướng nghiệp, học bổng Ánh Sáng Tân Hưng, báo cáo <strong>3 công khai</strong>, thư viện đề/tài nguyên học tập và kết quả thi tốt nghiệp THPT.</p>
      </div>
    </div>
  </section>

  <section class="section" id="thu-vien">
    <div class="section-head">
      <h2>6. Thư viện hình ảnh</h2>
      <span class="section-tag">10 tư liệu</span>
    </div>
    <div class="gallery">
      <figure class="photo-card" style="--g1:#0a2540;--g2:#1a66cc">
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

  <section class="section" id="dang-ky">
    <div class="section-head">
      <h2>7. Phiếu đăng ký tham gia hoạt động Đoàn</h2>
      <span class="section-tag">Biểu mẫu</span>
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
        <span class="lbl">Mảng hoạt động muốn tham gia</span>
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
      <div class="form-ok" id="regOk">Đã ghi nhận đăng ký. Cảm ơn bạn đã gửi thông tin!</div>
    </form>
  </section>

  <section class="section" id="cong-thong-tin">
    <div class="section-head">
      <h2>8. Cổng thông tin nhà trường</h2>
      <span class="section-tag">Iframe</span>
    </div>
    <div class="frame-box">
      <iframe src="http://thptleduan.giaoductayninh.vn/" title="Cổng thông tin Trường THPT Lê Duẩn"></iframe>
    </div>
    <p class="helper">Nếu khung không hiển thị do khác giao thức HTTPS/HTTP, mở trực tiếp tại <a href="http://thptleduan.giaoductayninh.vn/" target="_blank" rel="noopener noreferrer">http://thptleduan.giaoductayninh.vn/</a>.</p>
  </section>
</main>

<footer>
  <div class="footer-inner">
    <span>© 2026 Trường THPT Lê Duẩn – Ấp Tân Tây, xã Tân Phú, Tây Ninh · MST: 3900831820 · ĐT: 066 3753 348</span>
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
