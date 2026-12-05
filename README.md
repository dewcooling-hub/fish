<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>SIAM ROYAL BETTA | Premium Ornamental Betta Marketplace</title>
<meta name="description" content="คัดสรรปลากัดสวยงามคุณภาพเกรดประกวด ถ่ายจากตัวจริง 100% สั่งซื้อง่ายผ่าน LINE">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,600;9..144,700&family=Prompt:wght@400;500;600;700&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
<style>
:root{
  --bg:#071511;
  --bg2:#0c1f19;
  --card:#10251e;
  --card-dark:#0b1a15;
  --border:rgba(241,203,120,.16);
  --border-strong:rgba(241,203,120,.35);
  --gold:#f1cb78;
  --gold-bright:#ffe094;
  --gold-dark:#8d6423;
  --ink:#f5f7f6;
  --dim:#9cb0a8;
  --ok:#16a366;
  --warn:#d97706;
  --bad:#64748b;
  --r:24px;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{
  margin:0;
  font-family:"Prompt",system-ui,"Noto Sans Thai",sans-serif;
  background:radial-gradient(1100px 600px at 50% -10%, #133127 0%, var(--bg) 65%);
  color:var(--ink);
  line-height:1.6;
  min-height:100vh;
}
a{color:inherit;text-decoration:none}
.serif{font-family:"Fraunces","Prompt",Georgia,serif}
.wrap{max-width:1220px;margin:auto;padding:0 22px}

/* Top Navigation (สไตล์ Bettavaro) */
header.topbar{
  position:sticky;
  top:0;
  z-index:40;
  background:rgba(7,21,17,.9);
  backdrop-filter:blur(12px);
  border-bottom:1px solid var(--border);
}
.nav-row{
  display:flex;
  align-items:center;
  justify-content:space-between;
  height:74px;
  gap:16px;
}
.brand{
  display:flex;
  align-items:center;
  gap:12px;
}
.brand-logo{
  font-family:"Fraunces","Prompt",serif;
  font-size:21px;
  font-weight:700;
  color:#fff;
  letter-spacing:-.01em;
}
.brand-sub{
  border-left:1px solid var(--border-strong);
  padding-left:12px;
}
.brand-sub strong{
  display:block;
  font-size:12px;
  color:var(--gold);
  line-height:1.2;
}
.brand-sub span{
  display:block;
  font-size:9.5px;
  letter-spacing:.12em;
  color:var(--dim);
  text-transform:uppercase;
}

.nav-links{
  display:flex;
  align-items:center;
  gap:6px;
}
.nav-links a{
  padding:7px 15px;
  border-radius:999px;
  font-size:13px;
  font-weight:500;
  color:var(--dim);
  transition:all .15s;
}
.nav-links a:hover, .nav-links a.active{
  background:rgba(255,255,255,.08);
  color:#fff;
}

.nav-right{
  display:flex;
  align-items:center;
  gap:10px;
}
.lang-switch{
  display:inline-flex;
  background:var(--card-dark);
  border:1px solid var(--border);
  border-radius:999px;
  padding:3px;
}
.lang-btn{
  border:0;
  background:transparent;
  color:var(--dim);
  font-family:inherit;
  font-size:11.5px;
  font-weight:600;
  padding:4px 10px;
  border-radius:999px;
  cursor:pointer;
}
.lang-btn.on{
  background:var(--gold);
  color:#0a1813;
}
.btn-gold{
  display:inline-flex;
  align-items:center;
  justify-content:center;
  gap:8px;
  background:linear-gradient(135deg, var(--gold-bright), var(--gold));
  color:#091712;
  font-weight:700;
  font-size:13px;
  padding:10px 20px;
  border-radius:999px;
  border:0;
  cursor:pointer;
  font-family:inherit;
  box-shadow:0 8px 24px rgba(241,203,120,.22);
  transition:transform .15s, filter .15s;
}
.btn-gold:hover{transform:translateY(-2px);filter:brightness(1.05)}

/* Hero Container (กรอบใหญ่ครอบแบนเนอร์ทอง + กล่องเลือกด้านขวา ตามภาพตัวอย่าง) */
.hero-wrap{
  padding:26px 0 38px;
}
.hero-shell{
  background:linear-gradient(145deg, #0d231c 0%, #091914 100%);
  border:1px solid var(--border);
  border-radius:28px;
  padding:22px;
  display:grid;
  grid-template-columns:1.45fr .85fr;
  gap:22px;
  box-shadow:0 28px 60px rgba(0,0,0,.45);
}

/* Left Golden Promo Card */
.gold-banner{
  position:relative;
  border-radius:22px;
  padding:36px 34px;
  background:
    radial-gradient(450px 320px at 85% 50%, rgba(255,224,148,.32) 0%, transparent 70%),
    linear-gradient(125deg, #5d4116 0%, #8f6523 48%, #4b3412 100%);
  border:1px solid rgba(255,224,148,.35);
  display:grid;
  grid-template-columns:1.25fr .75fr;
  gap:20px;
  align-items:center;
  overflow:hidden;
}
.banner-eyebrow{
  display:inline-flex;
  align-items:center;
  gap:6px;
  font-size:11px;
  font-weight:700;
  letter-spacing:.14em;
  color:var(--gold-bright);
  text-transform:uppercase;
}
.gold-banner h1{
  font-family:"Fraunces","Prompt",serif;
  font-size:clamp(28px,3.3vw,42px);
  line-height:1.12;
  margin:12px 0 12px;
  color:#fff;
}
.gold-banner p{
  margin:0 0 24px;
  font-size:13.5px;
  color:rgba(255,255,255,.88);
  line-height:1.6;
}

/* Mini Betta Showcase Phone/Card inside Gold Banner */
.banner-preview{
  background:#0a1914;
  border:1px solid rgba(255,224,148,.35);
  border-radius:20px;
  padding:12px;
  box-shadow:0 20px 40px rgba(0,0,0,.55);
  text-align:center;
}
.banner-preview small{
  display:block;
  font-size:10px;
  color:var(--gold);
  font-weight:700;
  letter-spacing:.08em;
  margin-bottom:8px;
}
.banner-preview-img{
  aspect-ratio:4/4.2;
  border-radius:14px;
  overflow:hidden;
  background:#040d0a;
}
.banner-preview-img img{
  width:100%;
  height:100%;
  object-fit:cover;
  display:block;
}
.banner-preview-btn{
  margin-top:10px;
  display:block;
  background:#06c755;
  color:#fff;
  font-size:11px;
  font-weight:700;
  padding:6px 10px;
  border-radius:999px;
}

/* Right Quick Browse Box ("Browse by buying option" สไตล์ภาพตัวอย่าง) */
.quick-browse{
  background:rgba(7,19,15,.65);
  border:1px solid var(--border);
  border-radius:22px;
  padding:26px 24px;
  display:flex;
  flex-direction:column;
  justify-content:center;
}
.quick-browse h3{
  margin:0 0 16px;
  font-size:14px;
  font-weight:600;
  color:#e2ece8;
}
.option-list{
  display:grid;
  gap:10px;
  margin-bottom:14px;
}
.opt-row{
  display:flex;
  align-items:center;
  justify-content:space-between;
  padding:12px 16px;
  border-radius:14px;
  background:rgba(255,255,255,.04);
  border:1px solid var(--border);
  color:#fff;
  font-size:13.5px;
  font-weight:500;
  cursor:pointer;
  transition:all .15s;
}
.opt-row:hover{
  background:rgba(241,203,120,.12);
  border-color:var(--gold);
}
.opt-row span.arrow{color:var(--gold);font-weight:700}

/* Section Headers */
section{padding:36px 0 54px}
.sec-bar{
  display:flex;
  flex-wrap:wrap;
  align-items:flex-end;
  justify-content:space-between;
  gap:16px;
  margin-bottom:22px;
}
.sec-eyebrow{
  font-size:11px;
  font-weight:700;
  letter-spacing:.14em;
  color:var(--gold);
  text-transform:uppercase;
}
h2{
  font-family:"Fraunces","Prompt",serif;
  font-size:clamp(24px,3vw,32px);
  margin:4px 0 0;
  color:#fff;
}

/* Filter Bar */
.filter-strip{
  display:flex;
  flex-wrap:wrap;
  gap:8px;
  align-items:center;
  margin-bottom:24px;
  padding:12px 16px;
  background:var(--card-dark);
  border:1px solid var(--border);
  border-radius:18px;
}
.f-pill{
  padding:7px 15px;
  border-radius:999px;
  border:1px solid var(--border);
  background:rgba(255,255,255,.03);
  color:var(--dim);
  font-family:inherit;
  font-size:12.5px;
  font-weight:500;
  cursor:pointer;
  transition:all .15s;
}
.f-pill:hover{color:#fff;border-color:var(--gold)}
.f-pill.on{
  background:var(--gold);
  color:#091712;
  border-color:var(--gold);
  font-weight:700;
}
.f-select{
  padding:7px 14px;
  border-radius:999px;
  border:1px solid var(--border);
  background:var(--card);
  color:#fff;
  font-family:inherit;
  font-size:12.5px;
}
.f-count{
  margin-left:auto;
  font-size:12.5px;
  color:var(--gold);
  font-weight:600;
}

/* 5-Column Betta Marketplace Cards (เหมือนแถวการ์ดปลาด้านล่างในภาพ) */
.fish-grid{
  display:grid;
  grid-template-columns:repeat(auto-fill,minmax(220px,1fr));
  gap:18px;
}
.f-card{
  background:var(--card-dark);
  border:1px solid var(--border);
  border-radius:20px;
  overflow:hidden;
  cursor:pointer;
  display:flex;
  flex-direction:column;
  transition:transform .2s, border-color .2s, box-shadow .2s;
}
.f-card:hover{
  transform:translateY(-4px);
  border-color:var(--gold);
  box-shadow:0 16px 32px rgba(0,0,0,.45);
}
.f-thumb{
  position:relative;
  aspect-ratio:4/4.3;
  background:#030907;
  overflow:hidden;
}
.f-thumb img{
  width:100%;
  height:100%;
  object-fit:cover;
  display:block;
  transition:transform .35s ease;
}
.f-card:hover .f-thumb img{transform:scale(1.05)}
.badge-id{
  position:absolute;
  top:10px;
  left:10px;
  background:rgba(7,21,17,.85);
  border:1px solid var(--border-strong);
  color:var(--gold);
  font-size:11px;
  font-weight:700;
  padding:3px 10px;
  border-radius:999px;
}
.badge-st{
  position:absolute;
  top:10px;
  right:10px;
  font-size:11px;
  font-weight:700;
  padding:3px 10px;
  border-radius:999px;
  color:#fff;
}
.st-ready{background:var(--ok)}
.st-show{background:linear-gradient(135deg,#f1cb78,#c69135);color:#091712}
.st-sold{background:var(--bad)}

.f-info{
  padding:14px 15px 16px;
  flex:1;
  display:flex;
  flex-direction:column;
  justify-content:space-between;
}
.seller-row{
  display:flex;
  align-items:center;
  gap:6px;
  font-size:11px;
  color:var(--dim);
  margin-bottom:6px;
}
.seller-tag{
  background:var(--gold);
  color:#091712;
  font-size:9.5px;
  font-weight:700;
  padding:2px 7px;
  border-radius:999px;
}
.price-pill-row{
  display:flex;
  align-items:center;
  gap:8px;
  margin-bottom:6px;
}
.discount-pill{
  background:rgba(241,203,120,.18);
  border:1px solid var(--border-strong);
  color:var(--gold-bright);
  font-size:11px;
  font-weight:700;
  padding:2px 8px;
  border-radius:999px;
}
.f-price{
  font-size:18px;
  font-weight:700;
  color:#fff;
}
.f-title{
  margin:0 0 3px;
  font-size:14.5px;
  font-weight:600;
  color:#f3f6f5;
  line-height:1.35;
}
.f-sub{
  font-size:12px;
  color:var(--dim);
  margin-bottom:12px;
}
.f-action{
  display:flex;
  align-items:center;
  justify-content:center;
  gap:6px;
  width:100%;
  padding:8px 12px;
  border-radius:999px;
  background:#06c755;
  color:#fff;
  font-size:12.5px;
  font-weight:700;
  transition:background .15s;
}
.f-action:hover{background:#05b34c}
.f-action.disabled{
  background:rgba(255,255,255,.08);
  color:var(--dim);
  pointer-events:none;
}
.f-card.is-sold .f-thumb img{filter:grayscale(.85) brightness(.75)}

/* Guides & DOA Policy Boxes */
.info-grid{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:18px;
}
.info-box{
  background:var(--card-dark);
  border:1px solid var(--border);
  border-radius:22px;
  padding:24px;
}
.info-box .num{
  display:inline-flex;
  align-items:center;
  justify-content:center;
  width:34px;
  height:34px;
  border-radius:10px;
  background:rgba(241,203,120,.15);
  border:1px solid var(--border-strong);
  color:var(--gold);
  font-weight:700;
  margin-bottom:12px;
}
.info-box h3{
  margin:0 0 8px;
  font-size:16.5px;
  color:var(--gold-bright);
}
.info-box p{
  margin:0;
  font-size:13.5px;
  color:var(--dim);
  line-height:1.65;
}

/* Contact CTA Box */
.contact-banner{
  background:linear-gradient(135deg, #102820 0%, #0a1b15 100%);
  border:1px solid var(--border-strong);
  border-radius:28px;
  padding:42px 28px;
  text-align:center;
}
.contact-banner h2{margin-bottom:8px}
.contact-banner p{color:var(--dim);max-width:540px;margin:0 auto 24px;font-size:14.5px}
.contact-btns{
  display:flex;
  justify-content:center;
  gap:12px;
  flex-wrap:wrap;
  margin-bottom:16px;
}
.btn-line-lg{
  display:inline-flex;
  align-items:center;
  gap:8px;
  background:#06c755;
  color:#fff;
  font-weight:700;
  font-size:14px;
  padding:12px 24px;
  border-radius:999px;
}
.btn-outline-gold{
  display:inline-flex;
  align-items:center;
  gap:8px;
  background:transparent;
  border:1px solid var(--gold);
  color:var(--gold);
  font-weight:600;
  font-size:14px;
  padding:12px 24px;
  border-radius:999px;
  cursor:pointer;
  font-family:inherit;
}

/* Modal */
.modal{
  position:fixed;
  inset:0;
  background:rgba(3,10,8,.84);
  backdrop-filter:blur(8px);
  display:none;
  align-items:center;
  justify-content:center;
  padding:18px;
  z-index:60;
}
.modal.open{display:flex}
.m-box{
  position:relative;
  background:var(--card-dark);
  border:1px solid var(--border-strong);
  border-radius:26px;
  max-width:840px;
  width:100%;
  display:grid;
  grid-template-columns:1.05fr .95fr;
  overflow:hidden;
  box-shadow:0 30px 70px rgba(0,0,0,.65);
}
.m-media{background:#030907;position:relative}
.m-media img{width:100%;height:100%;object-fit:cover;display:block;min-height:360px}
.m-body{padding:28px 26px;display:flex;flex-direction:column;justify-content:space-between}
.m-body h3{font-family:"Fraunces","Prompt",serif;font-size:24px;margin:10px 0 6px;color:#fff}
.m-specs{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:8px;
  background:rgba(255,255,255,.04);
  border:1px solid var(--border);
  border-radius:14px;
  padding:10px;
  text-align:center;
  margin:14px 0;
}
.m-specs small{display:block;font-size:11px;color:var(--dim)}
.m-specs strong{font-size:13px;color:#fff}
.m-desc{font-size:13.5px;color:var(--dim);margin:0 0 16px}
.m-price{font-size:28px;font-weight:700;color:var(--gold);margin-bottom:14px}
.m-close{
  position:absolute;
  top:14px;
  right:14px;
  z-index:5;
  width:38px;
  height:38px;
  border-radius:50%;
  border:1px solid var(--border-strong);
  background:rgba(7,21,17,.9);
  color:#fff;
  font-size:20px;
  cursor:pointer;
}

footer{
  border-top:1px solid var(--border);
  padding:26px 0 36px;
  text-align:center;
  font-size:13px;
  color:var(--dim);
}

@media(max-width:960px){
  .hero-shell{grid-template-columns:1fr}
  .nav-links{display:none}
  .info-grid{grid-template-columns:1fr}
}
@media(max-width:680px){
  .gold-banner{grid-template-columns:1fr;padding:26px 22px}
  .m-box{grid-template-columns:1fr;max-height:92vh;overflow:auto}
  .m-media img{min-height:240px;max-height:280px}
}
</style>
</head>
<body>

<header class="topbar">
  <div class="wrap nav-row">
    <a class="brand" href="#top">
      <div class="brand-logo">SIAM ROYAL</div>
      <div class="brand-sub">
        <strong>SIAM ROYAL BETTA</strong>
        <span>PREMIUM BETTA MARKETPLACE</span>
      </div>
    </a>

    <nav class="nav-links" aria-label="Primary">
      <a href="#top" class="active" data-i18n="navHome">หน้าหลัก</a>
      <a href="#listings" data-i18n="navListings">รายการปลากัด</a>
      <a href="#shipping" data-i18n="navShipping">วิธีจัดส่ง</a>
      <a href="#doa" data-i18n="navDoa">การรับประกัน DOA</a>
      <a href="#contact" data-i18n="navContact">ติดต่อฟาร์ม</a>
    </nav>

    <div class="nav-right">
      <div class="lang-switch">
        <button type="button" class="lang-btn on" id="btnTH" onclick="setLang('th')">TH</button>
        <button type="button" class="lang-btn" id="btnEN" onclick="setLang('en')">EN</button>
      </div>
      <a class="btn-gold" id="topLineBtn" href="https://line.me/ti/p/nQpKqBILm3" target="_blank" rel="noopener">
        <i class="fa-brands fa-line"></i>
        <span data-i18n="navLine">แอดไลน์ร้าน</span>
      </a>
    </div>
  </div>
</header>

<main id="top">
  <!-- HERO SHELL (ตามเลย์เอาต์ภาพตัวอย่าง) -->
  <div class="hero-wrap">
    <div class="wrap">
      <div class="hero-shell">
        <!-- การ์ดแบนเนอร์สีทองซ้าย -->
        <div class="gold-banner">
          <div>
            <span class="banner-eyebrow">✦ <span data-i18n="heroEyebrow">SIAM ROYAL BETTA EXPERIENCE</span></span>
            <h1 id="heroTitle">คัดสรรปลากัดเกรดประกวด<br>ภาพถ่ายจากตัวจริง 100%</h1>
            <p id="heroDesc">เลือกชมปลากัดสายพันธุ์แท้พร้อมรหัสกำกับรายตัว จัดส่งด่วนทั่วไทยและส่งออกต่างประเทศ สั่งซื้อผ่าน LINE ได้ทันที</p>
            <a class="btn-gold" href="#listings">
              <span data-i18n="heroBtn">เลือกชมปลากัดทั้งหมด</span> →
            </a>
          </div>

          <!-- การ์ดตัวอย่างปลาในแบนเนอร์ทอง -->
          <div class="banner-preview">
            <small>FEATURED #BT-01</small>
            <div class="banner-preview-img">
              <img src="https://images.unsplash.com/photo-1520990269312-a3406d38b7f4?auto=format&fit=crop&w=600&q=85" alt="Halfmoon Mustard Gas">
            </div>
            <a class="banner-preview-btn" href="#listings" data-i18n="previewCta">ดูรายละเอียดตัวนี้</a>
          </div>
        </div>

        <!-- กล่องเลือกหมวดหมู่ด่วนด้านขวา (Browse by option) -->
        <div class="quick-browse">
          <h3 data-i18n="browseTitle">เลือกดูตามประเภทและสถานะ</h3>
          <div class="option-list">
            <div class="opt-row" onclick="quickFilter('ALL', 'พร้อมส่ง')">
              <span data-i18n="optReady">พร้อมส่งทันที (Ready to Ship)</span>
              <span class="arrow">→</span>
            </div>
            <div class="opt-row" onclick="quickFilter('ALL', 'เกรดประกวด')">
              <span data-i18n="optShow">เกรดประกวดคัดพิเศษ (Show Grade)</span>
              <span class="arrow">→</span>
            </div>
            <div class="opt-row" onclick="quickFilter('Halfmoon', 'ALL')">
              <span data-i18n="optHm">สายพันธุ์ Halfmoon / Crowntail</span>
              <span class="arrow">→</span>
            </div>
          </div>
          <a class="btn-gold" style="width:100%" href="https://line.me/ti/p/nQpKqBILm3" target="_blank" rel="noopener">
            <span>• <span data-i18n="optLine">ทักแชท LINE สอบถาม / ขอดูคลิป</span></span>
          </a>
        </div>
      </div>
    </div>
  </div>

  <!-- LISTINGS SECTION -->
  <section id="listings">
    <div class="wrap">
      <div class="sec-bar">
        <div>
          <div class="sec-eyebrow">— <span data-i18n="listEyebrow">CURATED COLLECTION</span></div>
          <h2 data-i18n="listTitle">รายการปลากัดพร้อมจำหน่าย</h2>
        </div>
        <button type="button" class="btn-gold" onclick="quickFilter('ALL','ALL')">
          <span data-i18n="resetBtn">แสดงทั้งหมด</span> →
        </button>
      </div>

      <div class="filter-strip" id="filterBar"></div>
      <div class="fish-grid" id="fishGrid"></div>
    </div>
  </section>

  <!-- SHIPPING & DOA POLICY -->
  <section id="shipping">
    <div class="wrap">
      <div class="sec-bar">
        <div>
          <div class="sec-eyebrow">— <span data-i18n="shipEyebrow">SHIPPING &amp; GUARANTEE</span></div>
          <h2 data-i18n="shipTitle">การจัดส่งและการรับประกัน DOA 100%</h2>
        </div>
      </div>
      <div class="info-grid" id="policyCards"></div>
    </div>
  </section>

  <!-- CONTACT SECTION -->
  <section id="contact" style="padding-top:10px">
    <div class="wrap">
      <div class="contact-banner">
        <div class="sec-eyebrow" style="margin-bottom:6px">DIRECT FARM INQUIRY</div>
        <h2 data-i18n="contactTitle">ติดต่อสอบถามและสั่งซื้อกับฟาร์มโดยตรง</h2>
        <p data-i18n="contactDesc">แจ้งรหัสปลาที่สนใจ เช่น #BT-01 เพื่อขอดูคลิปตอนพองเพิ่มเติม หรือสอบถามรอบจัดส่งในประเทศและต่างประเทศ</p>
        <div class="contact-btns">
          <a class="btn-line-lg" href="https://line.me/ti/p/nQpKqBILm3" target="_blank" rel="noopener">
            <i class="fa-brands fa-line text-xl"></i>
            <span data-i18n="contactLineBtn">เปิดแชท LINE (ID: dewcooling)</span>
          </a>
          <button type="button" class="btn-outline-gold" onclick="copyLine()">
            <i class="fa-regular fa-copy"></i>
            <span id="copyBtnText">คัดลอก LINE ID: dewcooling</span>
          </button>
        </div>
        <div style="font-size:12.5px;color:var(--dim)" data-i18n="farmMeta">
          อ.ปากเกร็ด จ.นนทบุรี • เปิดตอบแชททุกวัน 09.00 - 22.00 น. • ค่าจัดส่งเหมาจ่าย 60 บาททั่วประเทศ
        </div>
      </div>
    </div>
  </section>
</main>

<footer>
  <div class="wrap">© <span id="yr"></span> SIAM ROYAL BETTA • Premium Ornamental Betta Farm</div>
</footer>

<!-- MODAL -->
<div class="modal" id="modal" onclick="if(event.target===this)closeModal()">
  <div class="m-box" id="modalContent"></div>
</div>

<script>
const LINE_URL = "https://line.me/ti/p/nQpKqBILm3";
const LINE_ID = "dewcooling";

const FISH_LIST = [
  { id:"BT-01", name:"Halfmoon Mustard Gas", nameTh:"ฮาฟมูน มัสตาร์ดแก๊ส", cat:"Halfmoon", status:"เกรดประกวด", price:890, oldPrice:1150, age:"4.5 เดือน", ageEn:"4.5 mos", size:"2.2 นิ้ว", sizeEn:"2.2 in", img:"https://images.unsplash.com/photo-1520990269312-a3406d38b7f4?auto=format&fit=crop&w=800&q=85", desc:"ลำตัวสีน้ำเงินเข้มตัดครีบเหลืองทองมัสตาร์ดคมชัด หางกางเต็ม 180 องศา ก้านครีบแข็งแรง คึกคักพองสู้มือดีมาก", descEn:"Deep royal blue body contrasted with sharp mustard-gold finnage. Full 180-degree spread and active flaring." },
  { id:"BT-02", name:"HMPK Nemo Galaxy Koi", nameTh:"ปลากัดหม้อ นีโม่กาแล็กซี่", cat:"Koi / Galaxy", status:"พร้อมส่ง", price:650, oldPrice:850, age:"4 เดือน", ageEn:"4 mos", size:"1.8 นิ้ว", sizeEn:"1.8 in", img:"https://images.unsplash.com/photo-1544551763-77ef2d0cfc6c?auto=format&fit=crop&w=800&q=85", desc:"ลวดลายหินอ่อนสลับเกล็ดมุกกาแล็กซี่แวววาวทั่วลำตัว ฟอร์มสั้นกระชับ เครื่องใหญ่ เหมาะทั้งเลี้ยงโชว์และทำพ่อพันธุ์", descEn:"Vibrant marble pattern layered with shimmering galaxy scales across the body. Compact form and strong fins." },
  { id:"BT-03", name:"Super Red Crowntail", nameTh:"คราวน์เทล ซูเปอร์เรด", cat:"Crowntail", status:"เกรดประกวด", price:950, oldPrice:1200, age:"5 เดือน", ageEn:"5 mos", size:"2.1 นิ้ว", sizeEn:"2.1 in", img:"https://images.unsplash.com/photo-1522069169874-c58ec4b76be5?auto=format&fit=crop&w=800&q=85", desc:"สีแดงสดเข้มทั้งตัวตั้งแต่หัวจรดปลายหนาม หนามเรียงเส้นสวยสมมาตร แตกปลายสวยสง่างามเวลาพองสู้กระจก", descEn:"Solid deep crimson red from head to ray tips. Symmetrical webbing reduction with clean fin extensions." },
  { id:"BT-04", name:"Royal Blue HMPK Plakat", nameTh:"ปลากัดหม้อ รอยัลบลู", cat:"Plakat / HMPK", status:"พร้อมส่ง", price:590, oldPrice:750, age:"4 เดือน", ageEn:"4 mos", size:"1.9 นิ้ว", sizeEn:"1.9 in", img:"https://images.unsplash.com/photo-1535591273668-578e31182c4f?auto=format&fit=crop&w=800&q=85", desc:"เกล็ดสีน้ำเงินครามเงางามไร้ตำหนิ ฟอร์มสมส่วน กระโดงตั้งตรง ชายน้ำยาวสวย เลี้ยงง่าย แข็งแรงปราดเปรียว", descEn:"Clean, iridescent royal blue scaling with balanced proportions and hardy, energetic temperament." },
  { id:"BT-05", name:"Avatar Copper Galaxy", nameTh:"อวตาร คอปเปอร์ กาแล็กซี่", cat:"Koi / Galaxy", status:"เกรดประกวด", price:1090, oldPrice:1390, age:"4.5 เดือน", ageEn:"4.5 mos", size:"1.9 นิ้ว", sizeEn:"1.9 in", img:"https://images.unsplash.com/photo-1571752726703-5e7d1f6a986d?auto=format&fit=crop&w=800&q=85", desc:"พื้นลำตัวสีดำสนิทตัดเกล็ดมุกฟ้าอมเขียวและทองแดงระยิบระยับ สวยสะกดตาเมื่อเปิดไฟตู้ปลา", descEn:"Jet-black base body accented with shimmering turquoise and copper galaxy scales." },
  { id:"BT-06", name:"Hellboy Red HMPK", nameTh:"ปลากัดหม้อ เฮลล์บอย", cat:"Plakat / HMPK", status:"พร้อมส่ง", price:750, oldPrice:920, age:"4 เดือน", ageEn:"4 mos", size:"1.85 นิ้ว", sizeEn:"1.85 in", img:"https://images.unsplash.com/photo-1524704796725-9fc3044a58b2?auto=format&fit=crop&w=800&q=85", desc:"สายเลือดเฮลล์บอยแท้ สีแดงเพลิงตัดหน้ากากเข้ม ดุดัน คึกคักตลอดเวลา ฟอร์มสวยพร้อมขึ้นตู้โชว์", descEn:"Authentic Hellboy bloodline with fiery red coloration, bold dark mask, and strong flaring posture." },
  { id:"BT-07", name:"Copper Gold Halfmoon", nameTh:"ฮาฟมูน คอปเปอร์โกลด์", cat:"Halfmoon", status:"จองแล้ว", price:1190, oldPrice:1450, age:"4.5 เดือน", ageEn:"4.5 mos", size:"2.2 นิ้ว", sizeEn:"2.2 in", img:"https://images.unsplash.com/photo-1516683037151-9a17603a8dc7?auto=format&fit=crop&w=800&q=85", desc:"ประกายทองแดงเมทัลลิกสะท้อนไฟตู้ปลาโดดเด่นมาก เครื่องใหญ่กางเต็มวง ขอบหางขาวบางสวยงาม", descEn:"Brilliant metallic copper-gold sheen under aquarium lighting, featuring full caudal spread." },
  { id:"BT-08", name:"Black Orchid Crowntail", nameTh:"คราวน์เทล แบล็กออร์คิด", cat:"Crowntail", status:"พร้อมส่ง", price:690, oldPrice:890, age:"4 เดือน", ageEn:"4 mos", size:"2.0 นิ้ว", sizeEn:"2.0 in", img:"https://images.unsplash.com/photo-1518837695005-2083093ee35b?auto=format&fit=crop&w=800&q=80", desc:"โทนสีดำเหลือบน้ำเงินกล้วยไม้สุดคลาสสิก หนามยาวเรียงเป็นระเบียบ คึกคักพองเก่ง เลี้ยงง่าย", descEn:"Classic obsidian black with metallic blue-orchid highlights, neat fin rays, and lively flaring." }
];

const I18N = {
  th: {
    navHome:"หน้าหลัก", navListings:"รายการปลากัด", navShipping:"วิธีจัดส่ง", navDoa:"การรับประกัน DOA", navContact:"ติดต่อฟาร์ม", navLine:"แอดไลน์ร้าน",
    heroEyebrow:"SIAM ROYAL BETTA EXPERIENCE",
    heroTitle:"คัดสรรปลากัดเกรดประกวด<br>ภาพถ่ายจากตัวจริง 100%",
    heroDesc:"เลือกชมปลากัดสายพันธุ์แท้พร้อมรหัสกำกับรายตัว จัดส่งด่วนทั่วไทยและส่งออกต่างประเทศ สั่งซื้อผ่าน LINE ได้ทันที",
    heroBtn:"เลือกชมปลากัดทั้งหมด", previewCta:"ดูรายละเอียดตัวนี้",
    browseTitle:"เลือกดูตามประเภทและสถานะ",
    optReady:"พร้อมส่งทันที (Ready to Ship)", optShow:"เกรดประกวดคัดพิเศษ (Show Grade)", optHm:"สายพันธุ์ Halfmoon / Crowntail", optLine:"ทักแชท LINE สอบถาม / ขอดูคลิป",
    listEyebrow:"CURATED COLLECTION", listTitle:"รายการปลากัดพร้อมจำหน่าย", resetBtn:"แสดงทั้งหมด",
    allCat:"ทุกสายพันธุ์", allStatus:"ทุกสถานะ", unit:"ตัว",
    orderBtn:"สั่งซื้อผ่าน LINE", soldBtn:"ติดจองแล้ว",
    shipEyebrow:"SHIPPING & GUARANTEE", shipTitle:"การจัดส่งและการรับประกัน DOA 100%",
    policies:[
      { n:"01", t:"แพ็กอัดออกซิเจน 2 ชั้น", d:"งดอาหารล่วงหน้า 1 วัน แพ็กด้วยน้ำหมักใบหูกวางลดความเครียด อัดออกซิเจนบริสุทธิ์พร้อมกล่องกันกระแทกอย่างดี" },
      { n:"02", t:"จัดส่งด่วนทั่วไทย & ส่งออก", d:"ในประเทศจัดส่ง EMS / ขนส่งเอกชน รอบจันทร์–พฤหัสบดี ค่าส่งเหมาจ่าย 60 บาท • ต่างประเทศจัดส่งผ่าน Transhipper" },
      { n:"03", t:"รับประกันการเคลม DOA 100%", d:"หากปลาเสียหายระหว่างจัดส่ง แจ้งภายใน 1 ชั่วโมงพร้อมคลิปวิดีโอต่อเนื่องขณะแกะกล่องโดยไม่ตัดต่อ เคลมฟรีหรือคืนเงินเต็มจำนวน" }
    ],
    contactTitle:"ติดต่อสอบถามและสั่งซื้อกับฟาร์มโดยตรง",
    contactDesc:"แจ้งรหัสปลาที่สนใจ เช่น #BT-01 เพื่อขอดูคลิปตอนพองเพิ่มเติม หรือสอบถามรอบจัดส่งในประเทศและต่างประเทศ",
    contactLineBtn:"เปิดแชท LINE (ID: dewcooling)",
    farmMeta:"อ.ปากเกร็ด จ.นนทบุรี • เปิดตอบแชททุกวัน 09.00 - 22.00 น. • ค่าจัดส่งเหมาจ่าย 60 บาททั่วประเทศ",
    statusMap:{ "พร้อมส่ง":"พร้อมส่ง", "เกรดประกวด":"เกรดประกวด", "จองแล้ว":"จองแล้ว" }
  },
  en: {
    navHome:"Home", navListings:"Listings", navShipping:"Shipping", navDoa:"DOA Guarantee", navContact:"Contact", navLine:"Add LINE",
    heroEyebrow:"SIAM ROYAL BETTA EXPERIENCE",
    heroTitle:"Exceptional Bettas.<br>Always Within Reach.",
    heroDesc:"Individually photographed show-grade ornamental bettas with verified IDs. Fast domestic Thailand delivery & worldwide export via Transhipper.",
    heroBtn:"Explore All Bettas", previewCta:"View Specimen",
    browseTitle:"Browse by buying option",
    optReady:"Ready to Ship Now", optShow:"Show Grade Selection", optHm:"Halfmoon & Crowntail", optLine:"Chat on LINE / Request Video",
    listEyebrow:"CURATED COLLECTION", listTitle:"Special prices available now", resetBtn:"More Fish Listings",
    allCat:"All Strains", allStatus:"All Statuses", unit:"fish",
    orderBtn:"Order via LINE", soldBtn:"Reserved",
    shipEyebrow:"SHIPPING & GUARANTEE", shipTitle:"Safe Packing & 100% DOA Policy",
    policies:[
      { n:"01", t:"Double-Bagged Pure Oxygen", d:"24-hour pre-ship fasting, conditioned in Indian almond leaf extract, double-bagged with pure oxygen in insulated boxes." },
      { n:"02", t:"Domestic & International Export", d:"1–2 day Thailand Express (Mon–Thu) • International shipping coordinated with certified Transhippers worldwide." },
      { n:"03", t:"100% Live Arrival Guarantee", d:"Report any transit loss within 1 hour of delivery with an unedited continuous unboxing video for a full refund or replacement." }
    ],
    contactTitle:"Direct Farm Inquiry & Orders",
    contactDesc:"Message us with the Betta ID (e.g. #BT-01) for flaring videos, export shipping quotes, or instant reservation.",
    contactLineBtn:"Open LINE Chat (ID: dewcooling)",
    farmMeta:"Pak Kret, Nonthaburi, Thailand • Daily Support 09:00 - 22:00 (GMT+7)",
    statusMap:{ "พร้อมส่ง":"Ready", "เกรดประกวด":"Show Grade", "จองแล้ว":"Reserved" }
  }
};

let LANG = "th";
let selCat = "ALL";
let selStatus = "ALL";
const T = () => I18N[LANG];

function setLang(l){
  LANG = l;
  document.documentElement.lang = l;
  document.getElementById("btnTH").classList.toggle("on", l === "th");
  document.getElementById("btnEN").classList.toggle("on", l === "en");
  document.querySelectorAll("[data-i18n]").forEach(el => {
    const k = el.dataset.i18n;
    if (T()[k]) el.textContent = T()[k];
  });
  document.getElementById("heroTitle").innerHTML = T().heroTitle;
  document.getElementById("heroDesc").textContent = T().heroDesc;
  document.getElementById("farmMeta") && (document.getElementById("farmMeta").textContent = T().farmMeta);
  renderPolicies();
  renderAll();
}

function quickFilter(cat, st){
  selCat = cat;
  selStatus = st;
  renderAll();
  document.getElementById("listings").scrollIntoView({ behavior:"smooth" });
}

function renderFilters(){
  const cats = ["ALL", ...new Set(FISH_LIST.map(f => f.cat))];
  const statuses = ["ALL", "พร้อมส่ง", "เกรดประกวด", "จองแล้ว"];
  const bar = document.getElementById("filterBar");
  bar.innerHTML =
    cats.map(c => `<button type="button" class="f-pill ${selCat===c?'on':''}" onclick="selCat='${c}';renderAll()">${c==='ALL'?T().allCat:c}</button>`).join("") +
    `<select class="f-select" onchange="selStatus=this.value;renderAll()">` +
      statuses.map(s => `<option value="${s}" ${selStatus===s?'selected':''}>${s==='ALL'?T().allStatus:(T().statusMap[s]||s)}</option>`).join("") +
    `</select>` +
    `<span class="f-count" id="fishCount"></span>`;
}

function renderAll(){
  renderFilters();
  const filtered = FISH_LIST.filter(f =>
    (selCat === "ALL" || f.cat === selCat) &&
    (selStatus === "ALL" || f.status === selStatus)
  );
  document.getElementById("fishCount").textContent = `${filtered.length} ${T().unit}`;
  const grid = document.getElementById("fishGrid");
  grid.innerHTML = filtered.map(f => {
    const isSold = f.status === "จองแล้ว";
    const stClass = isSold ? "st-sold" : (f.status === "เกรดประกวด" ? "st-show" : "st-ready");
    const stText = T().statusMap[f.status] || f.status;
    const disc = f.oldPrice ? Math.round((1 - f.price / f.oldPrice) * 100) : 0;
    const title = LANG === "th" ? `${f.name} (${f.nameTh})` : f.name;
    const sub = LANG === "th" ? `${f.cat} • อายุ ${f.age} • ${f.size}` : `${f.cat} • ${f.ageEn} • ${f.sizeEn}`;
    return `
      <article class="f-card ${isSold?'is-sold':''}" onclick="openModal('${f.id}')">
        <div class="f-thumb">
          <img src="${f.img}" alt="${f.name}" loading="lazy">
          <span class="badge-id">#${f.id}</span>
          <span class="badge-st ${stClass}">${stText}</span>
        </div>
        <div class="f-info">
          <div>
            <div class="seller-row">
              <span>Siam Royal Betta</span>
              <span class="seller-tag">Verified Farm</span>
            </div>
            <div class="price-pill-row">
              ${disc > 0 ? `<span class="discount-pill">-${disc}%</span>` : ``}
              <span class="f-price">฿${f.price.toLocaleString()}</span>
            </div>
            <h3 class="f-title">${title}</h3>
            <div class="f-sub">${sub}</div>
          </div>
          ${isSold
            ? `<span class="f-action disabled">${T().soldBtn}</span>`
            : `<a class="f-action" href="${LINE_URL}" target="_blank" rel="noopener" onclick="event.stopPropagation()">
                <i class="fa-brands fa-line"></i> ${T().orderBtn}
              </a>`}
        </div>
      </article>
    `;
  }).join("");
}

function renderPolicies(){
  document.getElementById("policyCards").innerHTML = T().policies.map(p => `
    <div class="info-box">
      <div class="num">${p.n}</div>
      <h3>${p.t}</h3>
      <p>${p.d}</p>
    </div>
  `).join("");
}

function openModal(id){
  const f = FISH_LIST.find(x => x.id === id);
  if (!f) return;
  const isSold = f.status === "จองแล้ว";
  const stText = T().statusMap[f.status] || f.status;
  const desc = LANG === "th" ? f.desc : f.descEn;
  const age = LANG === "th" ? f.age : f.ageEn;
  const size = LANG === "th" ? f.size : f.sizeEn;
  document.getElementById("modalContent").innerHTML = `
    <button type="button" class="m-close" onclick="closeModal()">×</button>
    <div class="m-media">
      <img src="${f.img}" alt="${f.name}">
    </div>
    <div class="m-body">
      <div>
        <span class="badge-id" style="position:static">#${f.id}</span>
        <span style="margin-left:8px;font-size:12px;color:var(--gold);font-weight:600">${stText}</span>
        <h3>${f.name}</h3>
        <div style="font-size:13px;color:var(--gold);margin-bottom:8px">${f.nameTh}</div>
        <div class="m-specs">
          <div><small>${LANG==='th'?'สายพันธุ์':'Strain'}</small><strong>${f.cat}</strong></div>
          <div><small>${LANG==='th'?'อายุ':'Age'}</small><strong>${age}</strong></div>
          <div><small>${LANG==='th'?'ขนาด':'Size'}</small><strong>${size}</strong></div>
        </div>
        <p class="m-desc">${desc}</p>
      </div>
      <div>
        <div class="m-price">฿${f.price.toLocaleString()}</div>
        ${isSold
          ? `<span class="f-action disabled">${T().soldBtn}</span>`
          : `<a class="btn-gold" style="width:100%" href="${LINE_URL}" target="_blank" rel="noopener">
              <i class="fa-brands fa-line"></i> ${T().orderBtn} (#${f.id})
            </a>`}
      </div>
    </div>
  `;
  document.getElementById("modal").classList.add("open");
}

function closeModal(){
  document.getElementById("modal").classList.remove("open");
}

function copyLine(){
  navigator.clipboard?.writeText(LINE_ID);
  const btn = document.getElementById("copyBtnText");
  btn.textContent = LANG === "th" ? "คัดลอก LINE ID เรียบร้อยแล้ว!" : "LINE ID Copied!";
  setTimeout(() => { btn.textContent = `คัดลอก LINE ID: ${LINE_ID}`; }, 2500);
}

document.addEventListener("keydown", e => { if (e.key === "Escape") closeModal(); });
document.getElementById("yr").textContent = new Date().getFullYear();
renderPolicies();
renderAll();
</script>
</body>
</html>
