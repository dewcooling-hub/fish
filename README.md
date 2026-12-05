<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Betta &amp; Pantry | Curated Ornamental Betta Fish</title>
<meta name="description" content="คัดสรรปลากัดสวยงามคุณภาพ ตรวจสอบรูปและคลิปก่อนตัดสินใจ สั่งซื้อง่ายผ่าน LINE และ WhatsApp">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,600;9..144,700&family=Prompt:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
:root{
  --cream:#f9f4eb;
  --cream2:#f2eadc;
  --teal:#0e3e49;
  --teal-dark:#092c34;
  --teal-box:#1a4d58;
  --coral:#f3735e;
  --coral-hover:#e2604b;
  --sage:#e3eee7;
  --sage-ink:#2f684e;
  --ink:#14282e;
  --dim:#596b70;
  --card:#ffffff;
  --line:#e6dfd3;
  --ok:#158058;
  --warn:#d97706;
  --bad:#8c989c;
  --r:28px;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{
  margin:0;
  font-family:"Prompt",system-ui,"Noto Sans Thai",sans-serif;
  color:var(--ink);
  background-color:var(--cream);
  background-image:radial-gradient(#dfd5c5 1.15px, transparent 1.15px);
  background-size:26px 26px;
  line-height:1.65;
}
a{color:inherit;text-decoration:none}
.serif{font-family:"Fraunces","Prompt",Georgia,serif}
.wrap{max-width:1120px;margin:auto;padding:0 22px}

/* Top Header (สไตล์ตามภาพตัวอย่าง) */
header.topbar{
  position:sticky;
  top:0;
  z-index:30;
  background:rgba(249,244,235,.88);
  backdrop-filter:blur(10px);
  padding:16px 0;
}
.nav-row{
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:14px;
}
.brand{
  display:flex;
  align-items:center;
  gap:12px;
}
.brand-badge{
  width:42px;
  height:42px;
  border-radius:14px;
  background:var(--teal);
  color:#fff;
  display:grid;
  place-items:center;
  font-size:19px;
  box-shadow:0 6px 16px rgba(14,62,73,.18);
}
.brand-text strong{
  display:block;
  font-family:"Fraunces","Prompt",serif;
  font-size:18px;
  line-height:1.15;
  color:var(--ink);
}
.brand-text span{
  display:block;
  font-size:10px;
  font-weight:600;
  letter-spacing:.14em;
  color:var(--dim);
  text-transform:uppercase;
  margin-top:2px;
}

/* Center Pill Menu */
.nav-pill{
  display:flex;
  align-items:center;
  gap:6px;
  background:#fff;
  border:1px solid var(--line);
  padding:6px 10px;
  border-radius:999px;
  box-shadow:0 6px 20px rgba(20,40,46,.04);
}
.nav-pill a{
  padding:6px 16px;
  border-radius:999px;
  font-size:13.5px;
  font-weight:500;
  color:var(--dim);
  transition:all .15s;
}
.nav-pill a:hover{
  background:var(--cream2);
  color:var(--ink);
}

/* Right Action Pills */
.nav-actions{
  display:flex;
  align-items:center;
  gap:10px;
}
.lang-pill{
  display:inline-flex;
  background:#fff;
  border:1px solid var(--line);
  padding:4px;
  border-radius:999px;
}
.lang-btn{
  border:0;
  background:transparent;
  padding:5px 11px;
  border-radius:999px;
  font-family:inherit;
  font-size:12px;
  font-weight:600;
  color:var(--dim);
  cursor:pointer;
  transition:all .15s;
}
.lang-btn.on{
  background:var(--teal);
  color:#fff;
}
.btn-pill{
  display:inline-flex;
  align-items:center;
  justify-content:center;
  gap:8px;
  padding:10px 20px;
  border-radius:999px;
  font-size:13.5px;
  font-weight:600;
  border:0;
  cursor:pointer;
  font-family:inherit;
  transition:transform .15s,box-shadow .15s,background .15s;
}
.btn-pill:hover{transform:translateY(-2px)}
.btn-white{
  background:#fff;
  color:var(--ink);
  border:1px solid var(--line);
}
.btn-teal{
  background:var(--teal);
  color:#fff;
  box-shadow:0 8px 20px rgba(14,62,73,.2);
}
.btn-coral{
  background:var(--coral);
  color:#fff;
  box-shadow:0 10px 24px rgba(243,115,94,.3);
}
.btn-coral:hover{background:var(--coral-hover)}
.btn-glass{
  background:var(--teal-box);
  color:#fff;
  border:1px solid rgba(255,255,255,.15);
}
.btn-line{
  background:#06c755;
  color:#fff;
  box-shadow:0 8px 20px rgba(6,199,85,.22);
}

/* Hero Two-Card Bento Layout (เหมือนภาพตัวอย่าง) */
.hero{
  padding:20px 0 46px;
}
.hero-grid{
  display:grid;
  grid-template-columns:1fr 1.08fr;
  gap:24px;
  align-items:stretch;
}

/* Left Teal Card */
.hero-left{
  background:var(--teal);
  color:#fff;
  border-radius:var(--r);
  padding:42px 38px;
  display:flex;
  flex-direction:column;
  justify-content:space-between;
  box-shadow:0 22px 45px rgba(14,62,73,.18);
}
.eyebrow-pill{
  display:inline-flex;
  align-items:center;
  gap:8px;
  background:var(--teal-box);
  border:1px solid rgba(255,255,255,.14);
  padding:6px 14px;
  border-radius:999px;
  font-size:11.5px;
  font-weight:600;
  letter-spacing:.1em;
  color:#dcebed;
  width:fit-content;
}
.eyebrow-pill i{
  width:8px;
  height:8px;
  border-radius:50%;
  background:var(--coral);
  display:inline-block;
}
.hero-left h1{
  font-family:"Fraunces","Prompt",serif;
  font-size:clamp(34px,4.2vw,48px);
  line-height:1.12;
  margin:22px 0 16px;
  font-weight:700;
  color:#fff;
}
.hero-left p{
  margin:0 0 28px;
  color:#c8dde1;
  font-size:15px;
  line-height:1.7;
}
.hero-cta{
  display:flex;
  gap:12px;
  flex-wrap:wrap;
  margin-bottom:32px;
}
.stats-row{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:12px;
}
.stat-box{
  background:var(--teal-box);
  border:1px solid rgba(255,255,255,.12);
  border-radius:18px;
  padding:14px 12px;
  text-align:center;
}
.stat-box strong{
  display:block;
  font-family:"Fraunces","Prompt",serif;
  font-size:21px;
  font-weight:700;
  color:#fff;
  line-height:1.2;
}
.stat-box span{
  display:block;
  font-size:11.5px;
  color:#b6d0d5;
  margin-top:3px;
}

/* Right White Showcase Card */
.hero-right{
  position:relative;
  background:#fff;
  border:1px solid var(--line);
  border-radius:var(--r);
  padding:24px;
  display:flex;
  flex-direction:column;
  justify-content:space-between;
  box-shadow:0 20px 42px rgba(20,40,46,.06);
  overflow:hidden;
}
.spotlight-tag{
  position:absolute;
  top:22px;
  left:22px;
  z-index:2;
  background:var(--cream);
  border:1px solid var(--line);
  padding:10px 18px;
  border-radius:18px;
  box-shadow:0 8px 20px rgba(20,40,46,.05);
}
.spotlight-tag small{
  display:block;
  font-size:10px;
  font-weight:700;
  letter-spacing:.12em;
  color:#b46a3e;
  text-transform:uppercase;
}
.spotlight-tag strong{
  display:block;
  font-family:"Fraunces","Prompt",serif;
  font-size:18px;
  color:var(--ink);
  margin-top:1px;
}
.hero-photo{
  position:relative;
  width:100%;
  height:100%;
  min-height:370px;
  border-radius:20px;
  overflow:hidden;
  background:linear-gradient(180deg,#f5f7f8,#e9eef0);
  display:flex;
  align-items:center;
  justify-content:center;
  cursor:pointer;
}
.hero-photo img{
  width:100%;
  height:100%;
  object-fit:cover;
  display:block;
  transition:transform .4s ease;
}
.hero-right:hover .hero-photo img{transform:scale(1.03)}

/* Floating Note Card Bottom-Right (เหมือนการ์ด Omega-rich recipe ในภาพ) */
.floating-note{
  position:absolute;
  right:22px;
  bottom:22px;
  z-index:2;
  max-width:255px;
  background:#fff;
  border:1px solid var(--line);
  border-radius:20px;
  padding:14px 16px;
  box-shadow:0 14px 32px rgba(20,40,46,.12);
}
.note-badge{
  display:inline-block;
  background:var(--sage);
  color:var(--sage-ink);
  font-size:11px;
  font-weight:600;
  padding:3px 10px;
  border-radius:999px;
  margin-bottom:6px;
}
.floating-note p{
  margin:0;
  font-size:12.5px;
  color:var(--ink);
  line-height:1.5;
}

/* Sections */
section{padding:56px 0}
.sec-head{
  display:flex;
  flex-wrap:wrap;
  align-items:flex-end;
  justify-content:space-between;
  gap:16px;
  margin-bottom:26px;
}
.eyebrow{
  font-size:11.5px;
  font-weight:700;
  letter-spacing:.14em;
  color:#b46a3e;
  text-transform:uppercase;
}
h2{
  font-family:"Fraunces","Prompt",serif;
  font-size:clamp(26px,3.2vw,36px);
  margin:4px 0 6px;
  color:var(--ink);
}
.sub{color:var(--dim);margin:0;font-size:14.5px}

/* Filter Bar */
.filters{
  display:flex;
  gap:10px;
  flex-wrap:wrap;
  align-items:center;
  margin-bottom:26px;
  background:#fff;
  padding:12px 16px;
  border-radius:22px;
  border:1px solid var(--line);
}
.pill{
  padding:7px 16px;
  border-radius:999px;
  border:1px solid var(--line);
  background:var(--cream);
  cursor:pointer;
  font-family:inherit;
  font-size:13px;
  font-weight:500;
  color:var(--ink);
  transition:all .15s;
}
.pill.on{
  background:var(--teal);
  color:#fff;
  border-color:var(--teal);
}
select{
  padding:8px 14px;
  border-radius:999px;
  border:1px solid var(--line);
  background:var(--cream);
  font-family:inherit;
  font-size:13px;
  color:var(--ink);
}
.count{margin-left:auto;color:var(--dim);font-size:13px;font-weight:600}

/* Fish Cards */
.grid{
  display:grid;
  grid-template-columns:repeat(auto-fill,minmax(255px,1fr));
  gap:22px;
}
.card{
  background:#fff;
  border:1px solid var(--line);
  border-radius:24px;
  overflow:hidden;
  cursor:pointer;
  transition:transform .2s,box-shadow .2s;
}
.card:hover{
  transform:translateY(-4px);
  box-shadow:0 18px 34px rgba(20,40,46,.1);
}
.art{
  position:relative;
  aspect-ratio:4/3;
  background:linear-gradient(180deg,#124956,#0a2b33);
}
.art svg,.art img{width:100%;height:100%;object-fit:cover;display:block}
.tag{
  position:absolute;
  top:12px;
  padding:4px 12px;
  border-radius:999px;
  font-size:11.5px;
  font-weight:600;
}
.tag.code{left:12px;background:rgba(255,255,255,.94);color:var(--ink)}
.tag.st{right:12px;color:#fff}
.st.ว่าง{background:var(--ok)}.st.จอง{background:var(--warn)}.st.ขายแล้ว{background:var(--bad)}
.body{padding:18px}
.body h3{margin:0 0 3px;font-size:18px;font-weight:700}
.meta{color:var(--dim);font-size:13px;margin-bottom:14px}
.row{display:flex;align-items:center;justify-content:space-between;gap:8px}
.price{font-size:21px;font-weight:700;color:var(--teal)}
.ask{
  padding:8px 16px;
  border-radius:999px;
  background:var(--coral);
  color:#fff;
  font-weight:600;
  font-size:13px;
}
.ask:hover{background:var(--coral-hover)}
.ask.off{background:#ebe6dc;color:#98a1a4;pointer-events:none}
.sold .art{filter:grayscale(.85) brightness(.88)}
.empty{grid-column:1/-1;text-align:center;color:var(--dim);padding:42px 0;background:#fff;border-radius:24px;border:1px solid var(--line)}

/* Steps & Policy Cards */
.steps{display:grid;grid-template-columns:repeat(4,1fr);gap:18px}
.step{
  background:#fff;
  border:1px solid var(--line);
  border-radius:24px;
  padding:24px;
}
.step b{
  display:grid;
  place-items:center;
  width:38px;
  height:38px;
  border-radius:14px;
  background:var(--teal);
  color:#fff;
  margin-bottom:14px;
  font-size:15px;
}
.step h3{margin:0 0 6px;font-size:16.5px}
.step p{margin:0;color:var(--dim);font-size:14px}

.policy{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
.pol{
  background:#fff;
  border:1px solid var(--line);
  border-radius:24px;
  padding:24px;
}
.pol h3{margin:0 0 8px;font-size:16.5px;color:var(--teal)}
.pol p{margin:0;color:var(--dim);font-size:14px}

/* Contact Box */
.contact-card{
  background:var(--teal);
  color:#fff;
  border-radius:var(--r);
  padding:48px 26px;
  text-align:center;
  box-shadow:0 22px 45px rgba(14,62,73,.16);
}
.contact-card h2{color:#fff;margin-top:0}
.contact-card p{color:#c8dde1;max-width:520px;margin:0 auto 24px}
.chan{display:flex;gap:12px;justify-content:center;flex-wrap:wrap;margin-bottom:18px}
.chbtn{padding:11px 22px;border-radius:999px;color:#fff;font-weight:600;font-size:14px;transition:transform .15s}
.chbtn:hover{transform:translateY(-2px)}
.info{color:#c8dde1;font-size:13.5px;display:grid;gap:4px}

/* Modal */
.modal{position:fixed;inset:0;background:rgba(14,34,40,.72);backdrop-filter:blur(6px);display:none;align-items:center;justify-content:center;padding:20px;z-index:50}
.modal.open{display:flex}
.mbox{position:relative;background:#fff;border-radius:28px;max-width:860px;width:100%;display:grid;grid-template-columns:1.1fr .9fr;overflow:hidden;border:1px solid var(--line)}
.mart{background:linear-gradient(180deg,#124956,#0a2b33)}
.mart svg,.mart img{width:100%;height:100%;object-fit:cover;display:block;min-height:340px}
.mbody{padding:30px 28px}
.mbody h3{font-family:"Fraunces","Prompt",serif;font-size:26px;margin:10px 0 14px}
.mcode{color:var(--dim);font-weight:600;margin-left:8px}
.mbody dl{display:grid;grid-template-columns:auto 1fr;gap:6px 18px;margin:0 0 18px;font-size:14.5px}
.mbody dt{color:var(--dim)}.mbody dd{margin:0;font-weight:500}
.mprice{font-size:30px;font-weight:700;color:var(--teal);margin-bottom:16px}
.macts{display:flex;gap:10px;flex-wrap:wrap}
.btn.wa{background:#25d366;color:#fff}
.btn.off{background:#ebe6dc;color:#98a1a4;pointer-events:none}
.mx,.mn{position:absolute;z-index:3;width:40px;height:40px;border-radius:50%;border:1px solid var(--line);background:rgba(255,255,255,.95);font-size:22px;cursor:pointer;line-height:1}
.mx{top:14px;right:14px}.mn{top:170px}.mn.l{left:14px}.mn.r{left:calc(55% - 54px)}

footer{padding:32px 0 42px;color:var(--dim);font-size:13.5px;text-align:center}

@media(max-width:900px){
  .hero-grid{grid-template-columns:1fr}
  .nav-pill{display:none}
  .steps,.policy{grid-template-columns:1fr 1fr}
}
@media(max-width:680px){
  .mbox{grid-template-columns:1fr;max-height:92vh;overflow:auto}
  .mart svg,.mart img{min-height:220px;max-height:260px}
  .mn{top:110px}.mn.r{left:auto;right:14px}
  .hero-left{padding:30px 24px}
  .floating-note{position:static;max-width:100%;margin-top:14px}
  .spotlight-tag{position:static;margin-bottom:12px;width:fit-content}
  .hero-photo{min-height:250px}
}
@media(max-width:520px){
  .steps,.policy{grid-template-columns:1fr}
}
</style>
</head>
<body>

<header class="topbar">
  <div class="wrap nav-row">
    <a class="brand" href="#top">
      <div class="brand-badge">🐟</div>
      <div class="brand-text">
        <strong id="shopName">Betta &amp; Studio</strong>
        <span data-i18n="brandTag">CURATED BETTA • DOMESTIC &amp; EXPORT</span>
      </div>
    </a>

    <nav class="nav-pill" aria-label="Main menu">
      <a href="#top" data-i18n="navHome">หน้าหลัก</a>
      <a href="#fish" data-i18n="navFish">เลือกชมปลา</a>
      <a href="#order" data-i18n="navOrder">วิธีสั่งซื้อ</a>
      <a href="#policy" data-i18n="navPolicy">นโยบายร้าน</a>
    </nav>

    <div class="nav-actions">
      <div class="lang-pill" role="group" aria-label="Language">
        <button type="button" class="lang-btn on" id="btnTH" onclick="setLang('th')">TH</button>
        <button type="button" class="lang-btn" id="btnEN" onclick="setLang('en')">EN</button>
      </div>
      <a class="btn-pill btn-white" href="#fish" data-i18n="navCatalogBtn">รายการปลา</a>
      <a class="btn-pill btn-teal" id="navLine" href="#" target="_blank" rel="noopener">
        <span data-i18n="lineCta">ทัก LINE</span>
      </a>
    </div>
  </div>
</header>

<main id="top">
  <!-- HERO TWO-CARD BENTO -->
  <div class="hero">
    <div class="wrap hero-grid">
      <!-- การ์ดซ้ายสีเขียวน้ำทะเลเข้ม -->
      <div class="hero-left">
        <div>
          <span class="eyebrow-pill"><i></i><span data-i18n="heroEyebrow">CURATED ORNAMENTAL BETTA</span></span>
          <h1 id="heroTitle">คัดสรรปลากัด<br>คุณภาพทุกตัว</h1>
          <p id="heroDesc">
            ปลากัดสวยงามคัดเกรดพร้อมรูปถ่ายและคลิปจริงรายตัว รองรับทั้งจัดส่งในประเทศและส่งออกต่างประเทศ สอบถามรายละเอียดได้โดยตรง
          </p>
          <div class="hero-cta">
            <a class="btn-pill btn-coral" href="#fish" data-i18n="heroBtnPrimary">เลือกชมปลาทั้งหมด</a>
            <a class="btn-pill btn-glass" href="#policy" data-i18n="heroBtnSecondary">เงื่อนไขและการเคลม</a>
          </div>
        </div>

        <div class="stats-row">
          <div class="stat-box">
            <strong id="statCount">8</strong>
            <span data-i18n="stat1">ตัวพร้อมคัดเลือก</span>
          </div>
          <div class="stat-box">
            <strong>24h</strong>
            <span data-i18n="stat2">สิทธิ์จองหลังทัก</span>
          </div>
          <div class="stat-box">
            <strong>100%</strong>
            <span data-i18n="stat3">ถ่ายจากปลาตัวจริง</span>
          </div>
        </div>
      </div>

      <!-- การ์ดขวาพื้นขาวโชว์ปลากัดไฮไลต์ -->
      <div class="hero-right">
        <div class="spotlight-tag">
          <small data-i18n="spotEyebrow">FEATURED SPECIMEN</small>
          <strong id="spotName">Halfmoon Indigo #B-001</strong>
        </div>

        <div class="hero-photo" onclick="openFish(0)">
          <img id="spotImg" src="https://images.unsplash.com/photo-1520990269312-a3406d38b7f4?auto=format&fit=crop&w=900&q=85" alt="Featured Betta">
        </div>

        <div class="floating-note">
          <span class="note-badge" data-i18n="noteBadge">Verified Media</span>
          <p id="noteText">ตรวจสอบรูปถ่ายและวิดีโอตอนพองจริงก่อนตัดสินใจสั่งซื้อทุกรายการ</p>
        </div>
      </div>
    </div>
  </div>

  <!-- COLLECTION SECTION -->
  <section id="fish">
    <div class="wrap">
      <div class="sec-head">
        <div>
          <div class="eyebrow">COLLECTION</div>
          <h2 data-i18n="fishTitle">รายการปลากัดทั้งหมด</h2>
          <p class="sub" data-i18n="fishSub">ปลาแต่ละตัวมีรหัสเฉพาะตัวเดียว กดที่การ์ดเพื่อขยายดูรายละเอียดและสั่งซื้อ</p>
        </div>
      </div>
      <div class="filters" id="filters"></div>
      <div class="grid" id="grid"></div>
    </div>
  </section>

  <!-- HOW TO ORDER -->
  <section id="order">
    <div class="wrap">
      <div class="sec-head">
        <div>
          <div class="eyebrow">HOW TO ORDER</div>
          <h2 data-i18n="orderTitle">ขั้นตอนการสั่งซื้อ</h2>
          <p class="sub" data-i18n="orderSub">ขั้นตอนง่าย ๆ สำหรับการยืนยันตัวปลาและการจัดส่ง</p>
        </div>
      </div>
      <div class="steps" id="stepsGrid"></div>
    </div>
  </section>

  <!-- STORE POLICY -->
  <section id="policy">
    <div class="wrap">
      <div class="sec-head">
        <div>
          <div class="eyebrow">FRESHNESS &amp; DOA POLICY</div>
          <h2 data-i18n="policyTitle">นโยบายการจอง การจัดส่ง และการเคลม</h2>
          <p class="sub" data-i18n="policySub">ปรับรายละเอียดในวงเล็บ [...] ให้ตรงกับเงื่อนไขจริงของร้านก่อนใช้งาน</p>
        </div>
      </div>
      <div class="policy" id="policyGrid"></div>
    </div>
  </section>

  <!-- CONTACT -->
  <section id="contact" style="padding-top:16px">
    <div class="wrap">
      <div class="contact-card">
        <h2 data-i18n="contactTitle">ติดต่อสอบถามและสั่งซื้อโดยตรง</h2>
        <p data-i18n="contactSub">แจ้งรหัสปลาที่สนใจ ขอดูคลิปเพิ่มเติม หรือแจ้งจังหวัด/ประเทศปลายทางเพื่อเช็กค่าจัดส่ง</p>
        <div class="chan" id="chan"></div>
        <div class="info" id="info"></div>
      </div>
    </div>
  </section>
</main>

<footer>
  <div class="wrap">© <span id="yr"></span> <span id="shopName2">Betta &amp; Studio</span> • <span id="footerNote">ข้อมูลและราคาตัวอย่าง กรุณาแก้ไขในโค้ดก่อนใช้งานจริง</span></div>
</footer>

<script>
/* ===== แก้ข้อมูลร้านและรายการปลาตรงนี้ ===== */
const SHOP = {
  name: "Betta & Studio",
  line: "@yourshop",                              // ใส่ LINE OA ID ของร้าน (ขึ้นต้นด้วย @)
  phone: "0800000000",                            // เบอร์โทร (เว้นว่าง "" ถ้าไม่แสดง)
  whatsapp: "66800000000",                        // WhatsApp รหัสประเทศ+เบอร์ ไม่ใส่ + หรือ 0 นำหน้า
  facebook: "https://facebook.com/yourpage",
  instagram: "https://instagram.com/yourshop",
  hoursTh: "ตอบแชททุกวัน 09:00 - 20:00 น.",
  hoursEn: "Daily Support: 09:00 - 20:00 (GMT+7)",
  addressTh: "จัดส่งทั่วไทย & ส่งออกต่างประเทศ",
  addressEn: "Domestic Thailand & Worldwide Export",
  spotlightImg: "https://images.unsplash.com/photo-1520990269312-a3406d38b7f4?auto=format&fit=crop&w=900&q=85"
};

const FISH = [
  { id:"B-001", name:"น้ำเงินหมึก", nameEn:"Deep Indigo", tail:"ฮาล์ฟมูน", tailEn:"Halfmoon", color:"น้ำเงิน", colorEn:"Blue", sex:"ผู้", sexEn:"Male", size:"2.5 นิ้ว", sizeEn:"2.5 in", price:450, status:"ว่าง", c1:"#1e40af", c2:"#60a5fa", img:"https://images.unsplash.com/photo-1520990269312-a3406d38b7f4?auto=format&fit=crop&w=800&q=80" },
  { id:"B-002", name:"แดงสด", nameEn:"Crimson Red", tail:"คราวน์เทล", tailEn:"Crowntail", color:"แดง", colorEn:"Red", sex:"ผู้", sexEn:"Male", size:"2.4 นิ้ว", sizeEn:"2.4 in", price:380, status:"ว่าง", c1:"#b91c1c", c2:"#f87171", img:"https://images.unsplash.com/photo-1522069169874-c58ec4b76be5?auto=format&fit=crop&w=800&q=80" },
  { id:"B-003", name:"ลายหินอ่อน", nameEn:"Red Marble", tail:"ดับเบิลเทล", tailEn:"Doubletail", color:"ลายหินอ่อน", colorEn:"Marble", sex:"ผู้", sexEn:"Male", size:"2.6 นิ้ว", sizeEn:"2.6 in", price:650, status:"จอง", c1:"#f1f5f9", c2:"#ef4444", img:"https://images.unsplash.com/photo-1544551763-77ef2d0cfc6c?auto=format&fit=crop&w=800&q=80" },
  { id:"B-004", name:"ม่วงนิล", nameEn:"Royal Violet", tail:"ฮาล์ฟมูน", tailEn:"Halfmoon", color:"ม่วง", colorEn:"Purple", sex:"ผู้", sexEn:"Male", size:"2.5 นิ้ว", sizeEn:"2.5 in", price:520, status:"ว่าง", c1:"#6d28d9", c2:"#c084fc", img:"https://images.unsplash.com/photo-1535591273668-578e31182c4f?auto=format&fit=crop&w=800&q=80" },
  { id:"B-005", name:"ทองเหลือง", nameEn:"Golden Mustard", tail:"พลาคัด", tailEn:"Plakat", color:"เหลือง", colorEn:"Yellow", sex:"เมีย", sexEn:"Female", size:"2.2 นิ้ว", sizeEn:"2.2 in", price:250, status:"ว่าง", c1:"#ca8a04", c2:"#fde047", img:"" },
  { id:"B-006", name:"ฟ้าเมทัลลิก", nameEn:"Metallic Sky", tail:"พลาคัด", tailEn:"Plakat", color:"ฟ้า", colorEn:"Sky Blue", sex:"ผู้", sexEn:"Male", size:"2.3 นิ้ว", sizeEn:"2.3 in", price:300, status:"ว่าง", c1:"#0e7490", c2:"#67e8f9", img:"" },
  { id:"B-007", name:"ส้มไฟ", nameEn:"Flame Orange", tail:"คราวน์เทล", tailEn:"Crowntail", color:"ส้ม", colorEn:"Orange", sex:"ผู้", sexEn:"Male", size:"2.4 นิ้ว", sizeEn:"2.4 in", price:420, status:"ขายแล้ว", c1:"#c2410c", c2:"#fdba74", img:"" },
  { id:"B-008", name:"ขาวหิมะ", nameEn:"Snow White", tail:"ดับเบิลเทล", tailEn:"Doubletail", color:"ขาว", colorEn:"White", sex:"ผู้", sexEn:"Male", size:"2.5 นิ้ว", sizeEn:"2.5 in", price:700, status:"ว่าง", c1:"#e2e8f0", c2:"#bae6fd", img:"" }
];
/* ========================================== */

const I18N = {
  th: {
    brandTag: "CURATED BETTA • DOMESTIC & EXPORT",
    navHome: "หน้าหลัก",
    navFish: "เลือกชมปลา",
    navOrder: "วิธีสั่งซื้อ",
    navPolicy: "นโยบายร้าน",
    navCatalogBtn: "รายการปลา",
    lineCta: "ทัก LINE",
    heroEyebrow: "CURATED ORNAMENTAL BETTA",
    heroTitle: "คัดสรรปลากัด<br>คุณภาพทุกตัว",
    heroDesc: "ปลากัดสวยงามคัดเกรดพร้อมรูปถ่ายและคลิปจริงรายตัว รองรับทั้งจัดส่งในประเทศและส่งออกต่างประเทศ สอบถามรายละเอียดได้โดยตรง",
    heroBtnPrimary: "เลือกชมปลาทั้งหมด",
    heroBtnSecondary: "เงื่อนไขและการเคลม",
    stat1: "ตัวพร้อมคัดเลือก",
    stat2: "สิทธิ์จองหลังทัก",
    stat3: "ถ่ายจากปลาตัวจริง",
    spotEyebrow: "FEATURED SPECIMEN",
    noteBadge: "Verified Media",
    noteText: "ตรวจสอบรูปถ่ายและวิดีโอตอนพองจริงก่อนตัดสินใจสั่งซื้อทุกรายการ",
    fishTitle: "รายการปลากัดทั้งหมด",
    fishSub: "ปลาแต่ละตัวมีรหัสเฉพาะตัวเดียว กดที่การ์ดเพื่อขยายดูรายละเอียดและสั่งซื้อ",
    allLabel: "ทั้งหมด",
    allColor: "ทุกสี",
    allStatus: "ทุกสถานะ",
    unitCount: "ตัว",
    empty: "ไม่พบรายการปลาตามตัวกรองที่เลือก ลองเปลี่ยนตัวกรองหรือทัก LINE สอบถามเพิ่มเติม",
    askBtn: "สอบถาม",
    queueBtn: "ถามคิว",
    soldBtn: "ขายแล้ว",
    orderTitle: "ขั้นตอนการสั่งซื้อ",
    orderSub: "ขั้นตอนง่าย ๆ สำหรับการยืนยันตัวปลาและการจัดส่ง",
    steps: [
      { n:"1", t:"เลือกรหัสปลา", d:"เลือกตัวที่ต้องการและจดรหัสปลา เช่น B-001" },
      { n:"2", t:"ส่งข้อความสอบถาม", d:"กดปุ่มสอบถามใต้ตัวปลา ข้อความรหัสจะถูกเตรียมไว้ให้อัตโนมัติ" },
      { n:"3", t:"ยืนยันและชำระเงิน", d:"แจ้งปลายทางเพื่อคำนวณค่าจัดส่ง แล้วชำระเงินเพื่อล็อกตัวปลา" },
      { n:"4", t:"แพ็กและแจ้งเลขพัสดุ", d:"แพ็กอัดออกซิเจนตามรอบจัดส่ง พร้อมแจ้งเลขติดตามให้ทันที" }
    ],
    policyTitle: "นโยบายการจอง การจัดส่ง และการเคลม",
    policySub: "ปรับรายละเอียดในวงเล็บ [...] ให้ตรงกับเงื่อนไขจริงของร้านก่อนใช้งาน",
    policies: [
      { t:"การจองสินค้า", d:"สำรองสิทธิ์ได้ [24] ชั่วโมง หากไม่ชำระเงินตามกำหนด สถานะจะกลับเป็นว่าง" },
      { t:"การจัดส่ง", d:"ในประเทศส่งด่วนผ่าน [EMS / เอกชน] • ต่างประเทศจัดส่งตามรอบ [Transhipper]" },
      { t:"การรับประกันและการเคลม", d:"หากเกิดความเสียหายระหว่างขนส่ง กรุณาแจ้งภายใน [1] ชั่วโมงพร้อมคลิปต่อเนื่องขณะเปิดกล่อง" }
    ],
    contactTitle: "ติดต่อสอบถามและสั่งซื้อโดยตรง",
    contactSub: "แจ้งรหัสปลาที่สนใจ ขอดูคลิปเพิ่มเติม หรือแจ้งจังหวัด/ประเทศปลายทางเพื่อเช็กค่าจัดส่ง",
    footerNote: "ข้อมูลและราคาตัวอย่าง กรุณาแก้ไขในโค้ดก่อนใช้งานจริง",
    statusMap: { "ว่าง":"ว่าง", "จอง":"จองแล้ว", "ขายแล้ว":"ขายแล้ว" },
    dtTail: "สายพันธุ์หาง", dtColor: "สี", dtSex: "เพศ", dtSize: "ขนาด",
    lineMsg: f => `สวัสดีครับ สนใจสอบถามปลากัดรหัส ${f.id} (${f.name}) ราคา ฿${f.price.toLocaleString("th-TH")} ครับ`
  },
  en: {
    brandTag: "CURATED BETTA • DOMESTIC & EXPORT",
    navHome: "Home",
    navFish: "Shop Betta",
    navOrder: "How to Order",
    navPolicy: "DOA Policy",
    navCatalogBtn: "All Fish",
    lineCta: "Chat LINE",
    heroEyebrow: "CURATED ORNAMENTAL BETTA",
    heroTitle: "Better Care<br>for Every Betta",
    heroDesc: "Individually selected show-grade betta fish with real photos and flaring videos. Domestic Thailand delivery and international export inquiries welcome.",
    heroBtnPrimary: "Shop Available Betta",
    heroBtnSecondary: "Freshness & DOA Policy",
    stat1: "curated specimens",
    stat2: "reservation hold",
    stat3: "actual fish media",
    spotEyebrow: "FEATURED SPECIMEN",
    noteBadge: "Verified Media",
    noteText: "Real photos and flaring video verification provided prior to purchase.",
    fishTitle: "Available Collection",
    fishSub: "Each betta is a one-of-a-kind specimen. Click any card for full details and direct inquiry.",
    allLabel: "All",
    allColor: "All Colors",
    allStatus: "All Statuses",
    unitCount: "fish",
    empty: "No specimens match your current filter. Reset filters or message us directly.",
    askBtn: "Inquire",
    queueBtn: "Waitlist",
    soldBtn: "Sold",
    orderTitle: "How to Order",
    orderSub: "Simple steps to confirm availability, shipping, and payment",
    steps: [
      { n:"1", t:"Select Betta ID", d:"Browse the collection and note the specimen ID, e.g. B-001." },
      { n:"2", t:"Send Inquiry", d:"Click Inquire on the card to open chat with the ID pre-filled." },
      { n:"3", t:"Confirm & Pay", d:"Share your destination for shipping rates and complete payment." },
      { n:"4", t:"Packing & Dispatch", d:"Oxygen-packed securely with tracking details sent upon dispatch." }
    ],
    policyTitle: "Reservation, Shipping & DOA Policy",
    policySub: "Update bracketed details [...] to match your farm's official terms before live use.",
    policies: [
      { t:"Reservation Hold", d:"Specimens are held for [24] hours. Unpaid reservations return to available status." },
      { t:"Shipping", d:"Domestic courier: [EMS / Express] • International export via [Transhipper schedule]." },
      { t:"DOA Guarantee", d:"Report transit issues within [1] hour with an unedited unboxing video of the sealed bag." }
    ],
    contactTitle: "Contact & Direct Inquiry",
    contactSub: "Share the betta ID you are interested in, request extra videos, or ask for shipping quotes.",
    footerNote: "Sample listings and prices shown. Please customize before publishing.",
    statusMap: { "ว่าง":"Available", "จอง":"Reserved", "ขายแล้ว":"Sold" },
    dtTail: "Tail Type", dtColor: "Color", dtSex: "Sex", dtSize: "Size",
    lineMsg: f => `Hello, I would like to inquire about Betta ID ${f.id} (${f.nameEn || f.name}) - THB ${f.price.toLocaleString("en-US")}.`
  }
};

let LANG = "th";
const $ = s => document.querySelector(s);
const T = () => I18N[LANG];
const lineUrl = t => "https://line.me/R/oaMessage/" + encodeURIComponent(SHOP.line) + "/?" + encodeURIComponent(t || (LANG === "en" ? "Hello, I am interested in your betta fish." : "สวัสดีครับ สอบถามข้อมูลปลากัดครับ"));

const TAILS = {
  "ฮาล์ฟมูน":   "M112 75 C150 8,196 22,198 75 C196 128,150 142,112 75Z",
  "คราวน์เทล":  "M112 75 L192 18 L172 48 L198 40 L174 68 L200 75 L174 82 L198 110 L172 102 L192 132Z",
  "ดับเบิลเทล": "M112 75 C140 18,185 6,192 44 C172 56,150 66,112 75 C150 84,172 94,192 106 C185 144,140 132,112 75Z",
  "พลาคัด":     "M112 75 C135 48,166 54,170 75 C166 96,135 102,112 75Z"
};

function fishTitle(f){ return LANG === "en" ? (f.nameEn || f.name) : f.name; }
function fishTail(f){ return LANG === "en" ? (f.tailEn || f.tail) : f.tail; }
function fishColor(f){ return LANG === "en" ? (f.colorEn || f.color) : f.color; }
function fishSex(f){ return LANG === "en" ? (f.sexEn || f.sex) : f.sex; }
function fishSize(f){ return LANG === "en" ? (f.sizeEn || f.size) : f.size; }
function statusText(st){ return T().statusMap[st] || st; }

function fishSVG(f){
  const g = "g" + f.id.replace(/\W/g,"");
  return `<svg viewBox="0 0 220 150" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="${fishTitle(f)}">
  <defs><linearGradient id="${g}" x1="0" x2="1"><stop offset="0" stop-color="${f.c1}"/><stop offset="1" stop-color="${f.c2}"/></linearGradient></defs>
  <path d="${TAILS[f.tail] || TAILS["ฮาล์ฟมูน"]}" fill="url(#${g})" opacity=".92"/>
  <path d="M68 58 C72 26,102 28,108 60Z" fill="${f.c2}" opacity=".9"/>
  <path d="M72 92 C58 128,96 130,102 94Z" fill="${f.c2}" opacity=".85"/>
  <ellipse cx="82" cy="75" rx="40" ry="21" fill="url(#${g})"/>
  <circle cx="58" cy="70" r="5" fill="#fff"/><circle cx="57" cy="70" r="2.6" fill="#0a2b33"/></svg>`;
}

let LIST = [], cur = 0;

function openFish(i){
  cur = i;
  const f = LIST[i] || FISH[0];
  const digits = (SHOP.whatsapp || "").replace(/\D/g, "");
  const msg = T().lineMsg(f);
  const title = fishTitle(f);
  let m = $("#modal");
  if (!m) {
    m = document.createElement("div"); m.id = "modal"; m.className = "modal"; document.body.appendChild(m);
    m.addEventListener("click", e => {
      const n = e.target.closest("[data-n]");
      if (e.target === m || e.target.closest("[data-x]")) closeFish();
      else if (n) openFish((cur + +n.dataset.n + LIST.length) % LIST.length);
    });
  }
  m.innerHTML = `<div class="mbox" role="dialog" aria-label="${title}">
    <button class="mx" data-x aria-label="Close">×</button>
    <button class="mn l" data-n="-1" aria-label="Previous">‹</button>
    <button class="mn r" data-n="1" aria-label="Next">›</button>
    <div class="mart">${f.img ? `<img src="${f.img}" alt="${title}">` : fishSVG(f)}</div>
    <div class="mbody">
      <span class="tag st ${f.status}" style="position:static">${statusText(f.status)}</span>
      <span class="mcode">${f.id}</span>
      <h3>${title}</h3>
      <dl>
        <dt>${T().dtTail}</dt><dd>${fishTail(f)}</dd>
        <dt>${T().dtColor}</dt><dd>${fishColor(f)}</dd>
        <dt>${T().dtSex}</dt><dd>${fishSex(f)}</dd>
        <dt>${T().dtSize}</dt><dd>${fishSize(f)}</dd>
      </dl>
      <div class="mprice">฿${f.price.toLocaleString("th-TH")}</div>
      <div class="macts">${f.status === "ขายแล้ว"
        ? `<span class="btn-pill off">${T().soldBtn}</span>`
        : `<a class="btn-pill btn-line" target="_blank" rel="noopener" href="${lineUrl(msg)}">${T().lineCta}</a>` + (digits ? `<a class="btn-pill btn-teal" target="_blank" rel="noopener" href="https://wa.me/${digits}?text=${encodeURIComponent(msg)}">WhatsApp</a>` : "")}</div>
    </div>
  </div>`;
  m.classList.add("open");
  document.body.style.overflow = "hidden";
}
function closeFish(){ const m = $("#modal"); if (m) { m.classList.remove("open"); document.body.style.overflow = ""; } }

document.addEventListener("keydown", e => {
  const m = $("#modal"); if (!m || !m.classList.contains("open")) return;
  if (e.key === "Escape") closeFish();
  if (e.key === "ArrowRight") openFish((cur + 1) % LIST.length);
  if (e.key === "ArrowLeft") openFish((cur - 1 + LIST.length) % LIST.length);
});

$("#grid").addEventListener("click", e => { if (e.target.closest("a")) return; const c = e.target.closest(".card"); if (c) openFish(+c.dataset.i); });

let tail = "ทั้งหมด", color = "ทั้งหมด", status = "ทั้งหมด";

function renderFilters(){
  const rawTails = [...new Set(FISH.map(f => f.tail))];
  const rawColors = [...new Set(FISH.map(f => f.color))];
  const tailLabel = t => {
    if (t === "ทั้งหมด") return T().allLabel;
    const s = FISH.find(f => f.tail === t);
    return s ? fishTail(s) : t;
  };
  const colorLabel = c => {
    if (c === "ทั้งหมด") return T().allColor;
    const s = FISH.find(f => f.color === c);
    return s ? fishColor(s) : c;
  };
  $("#filters").innerHTML =
    ["ทั้งหมด", ...rawTails].map(t => `<button class="pill ${t===tail?"on":""}" data-t="${t}">${tailLabel(t)}</button>`).join("") +
    `<select id="selColor" aria-label="Color">${["ทั้งหมด", ...rawColors].map(c => `<option value="${c}" ${c===color?"selected":""}>${colorLabel(c)}</option>`).join("")}</select>` +
    `<select id="selStatus" aria-label="Status">${["ทั้งหมด","ว่าง","จอง","ขายแล้ว"].map(s => `<option value="${s}" ${s===status?"selected":""}>${s==="ทั้งหมด"?T().allStatus:statusText(s)}</option>`).join("")}</select>` +
    `<span class="count" id="count"></span>`;
  document.querySelectorAll(".pill").forEach(b => b.onclick = () => { tail = b.dataset.t; render(); });
  $("#selColor").onchange = e => { color = e.target.value; render(); };
  $("#selStatus").onchange = e => { status = e.target.value; render(); };
}

function renderStepsAndPolicy(){
  $("#stepsGrid").innerHTML = T().steps.map(s => `<div class="step"><b>${s.n}</b><h3>${s.t}</h3><p>${s.d}</p></div>`).join("");
  $("#policyGrid").innerHTML = T().policies.map(p => `<div class="pol"><h3>${p.t}</h3><p>${p.d}</p></div>`).join("");
}

function renderContacts(){
  const C = [
    ["#06c755", lineUrl(), "LINE " + SHOP.line],
    ["#25d366", SHOP.whatsapp && "https://wa.me/" + SHOP.whatsapp.replace(/\D/g,""), "WhatsApp"],
    ["#f3735e", SHOP.phone && "tel:" + SHOP.phone.replace(/\D/g,""), (LANG === "en" ? "Tel " : "โทร ") + SHOP.phone],
    ["#1877f2", SHOP.facebook, "Facebook"],
    ["#c13584", SHOP.instagram, "Instagram"]
  ];
  $("#chan").innerHTML = C.filter(c => c[1]).map(c => `<a class="chbtn" style="background:${c[0]}" href="${c[1]}" target="_blank" rel="noopener">${c[2]}</a>`).join("");
  const hours = LANG === "en" ? SHOP.hoursEn : SHOP.hoursTh;
  const addr = LANG === "en" ? SHOP.addressEn : SHOP.addressTh;
  $("#info").innerHTML = [hours, addr].filter(Boolean).map(t => `<div>${t}</div>`).join("");
}

function applyStaticLang(){
  document.documentElement.lang = LANG;
  $("#btnTH").classList.toggle("on", LANG === "th");
  $("#btnEN").classList.toggle("on", LANG === "en");
  document.querySelectorAll("[data-i18n]").forEach(el => {
    const k = el.dataset.i18n;
    if (T()[k]) el.textContent = T()[k];
  });
  $("#heroTitle").innerHTML = T().heroTitle;
  $("#heroDesc").textContent = T().heroDesc;
  $("#noteText").textContent = T().noteText;
  $("#footerNote").textContent = T().footerNote;
  $("#navLine").href = lineUrl();
  const first = FISH[0];
  if (first) {
    $("#spotName").textContent = `${fishTitle(first)} #${first.id}`;
  }
  renderStepsAndPolicy();
  renderContacts();
}

function render(){
  renderFilters();
  const order = { "ว่าง":0, "จอง":1, "ขายแล้ว":2 };
  const list = FISH.filter(f => (tail==="ทั้งหมด"||f.tail===tail) && (color==="ทั้งหมด"||f.color===color) && (status==="ทั้งหมด"||f.status===status))
    .sort((a,b) => order[a.status] - order[b.status]);
  $("#count").textContent = `${list.length} ${T().unitCount}`;
  LIST = list;
  $("#grid").innerHTML = list.length ? list.map((f, i) => {
    const title = fishTitle(f);
    const meta = `${fishTail(f)} • ${fishColor(f)} • ${fishSex(f)} • ${fishSize(f)}`;
    const ctaLabel = f.status === "จอง" ? T().queueBtn : T().askBtn;
    return `
      <article class="card ${f.status==="ขายแล้ว"?"sold":""}" data-i="${i}">
        <div class="art">${f.img ? `<img src="${f.img}" alt="${title}" loading="lazy">` : fishSVG(f)}
          <span class="tag code">${f.id}</span><span class="tag st ${f.status}">${statusText(f.status)}</span></div>
        <div class="body">
          <h3>${title}</h3>
          <div class="meta">${meta}</div>
          <div class="row">
            <div class="price">฿${f.price.toLocaleString("th-TH")}</div>
            ${f.status==="ขายแล้ว"
              ? `<span class="ask off">${T().soldBtn}</span>`
              : `<a class="ask" target="_blank" rel="noopener" href="${lineUrl(T().lineMsg(f))}">${ctaLabel}</a>`}
          </div>
        </div>
      </article>`;
  }).join("") : `<div class="empty">${T().empty}</div>`;
}

function setLang(l){
  LANG = l;
  applyStaticLang();
  render();
}

$("#shopName").textContent = $("#shopName2").textContent = SHOP.name;
$("#statCount").textContent = FISH.filter(f => f.status === "ว่าง").length;
$("#spotImg").src = SHOP.spotlightImg;
$("#yr").textContent = new Date().getFullYear();
applyStaticLang();
render();
</script>
</body>
</html>
