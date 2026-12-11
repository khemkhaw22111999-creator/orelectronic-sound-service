<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<meta name="theme-color" content="#111111">
<title>Orelectronic sound &amp; service | จำหน่ายเครื่องเสียง อิเล็กทรอนิกส์ และบริการซ่อม</title>
<style>
:root{
  --ink:#1a1a1a;
  --muted:#686661;
  --dark:#111111;
  --dark-soft:#1e1d1b;
  --gold:#c59038;
  --gold-bright:#e0ae53;
  --gold-soft:#faf3e6;
  --paper:#f8f7f4;
  --line:#e5e0d5;
  --white:#ffffff;
  --danger:#c8433b;
}
*{box-sizing:border-box}
body{margin:0;font-family:Tahoma,"Noto Sans Thai",Arial,sans-serif;color:var(--ink);background:var(--paper);line-height:1.55}
button,input,select,textarea{font:inherit}
button{cursor:pointer}
.topbar{background:var(--dark);color:var(--gold-bright);text-align:center;padding:8px 16px;font-size:13px;border-bottom:1px solid #2b2720;letter-spacing:.3px}
header{background:rgba(17,17,17,.96);border-bottom:1px solid #2e2a22;position:sticky;top:0;z-index:10;backdrop-filter:blur(10px);color:#fff}
.header-inner{max-width:1280px;margin:auto;padding:12px 22px;display:flex;align-items:center;gap:14px;justify-content:space-between}
.brand{display:flex;align-items:center;gap:12px;font-family:Georgia,serif;font-size:22px;line-height:1.15;min-width:230px;color:#fff;font-weight:bold;text-decoration:none;cursor:pointer}
.brand-logo{width:54px;height:54px;object-fit:cover;border-radius:50%;flex-shrink:0;border:2px solid var(--gold);background:#000}
.brand-fallback-icon{width:54px;height:54px;border-radius:50%;background:#000;color:var(--gold-bright);display:none;place-items:center;font-size:22px;flex-shrink:0;border:2px solid var(--gold)}
.brand small{display:block;font:11px Tahoma,sans-serif;letter-spacing:1.6px;color:var(--gold-bright);margin-top:3px;font-weight:normal;text-transform:uppercase}

nav{display:flex;gap:4px;flex-wrap:nowrap;justify-content:center;flex:1;min-width:0}
nav button{position:relative;border:0;background:transparent;padding:10px 12px;border-radius:8px;color:#e6e2d8;display:inline-flex;align-items:center;gap:6px;white-space:nowrap;flex-shrink:0;font-size:14px}
nav button:hover,nav button.active{background:rgba(197,144,56,.18);color:var(--gold-bright)}
.nav-badge{min-width:18px;height:18px;padding:0 5px;border-radius:999px;background:#d6453d;color:#fff;font-size:11px;font-weight:bold;display:none;align-items:center;justify-content:center;line-height:1}
.nav-badge.show{display:inline-flex}

.auth-box{display:flex;align-items:center;gap:8px;flex-wrap:nowrap;position:relative;flex-shrink:0}
.user-chip{background:#22201c;color:var(--gold-bright);border:1px solid #4a3b22;padding:6px 12px 6px 6px;border-radius:999px;font-size:13px;font-weight:bold;cursor:pointer;display:inline-flex;align-items:center;gap:8px}
.user-chip-avatar{width:26px;height:26px;border-radius:50%;background:#111;display:grid;place-items:center;font-size:13px;overflow:hidden;border:1px solid var(--gold)}
.user-chip-avatar img{width:100%;height:100%;object-fit:cover}
.admin-pill{background:var(--gold);color:#111;font-size:10px;padding:2px 6px;border-radius:999px;font-weight:bold}

.btn{border:0;border-radius:10px;background:linear-gradient(135deg,#c9943a,#a87422);color:#fff;padding:11px 16px;font-weight:bold;transition:.15s}
.btn:hover{filter:brightness(1.08)}
.btn:disabled{opacity:.6;cursor:not-allowed}
.btn.outline{background:#fff;color:var(--ink);border:1px solid var(--gold)}
header .btn.outline{background:transparent;color:var(--gold-bright);border:1px solid var(--gold)}
.btn.soft{background:var(--gold-soft);color:#7e5514;border:1px solid #ebd7b2}
.btn.dark{background:var(--dark);color:var(--gold-bright);border:1px solid #383124}
.btn.danger{background:#fff;color:var(--danger);border:1px solid #e7b8b5}
.btn.danger:hover{background:#fdf1f0}
.btn.sm{padding:8px 12px;font-size:13px}

main{max-width:1200px;margin:0 auto;padding:28px 22px 70px}
.hero{display:grid;grid-template-columns:1.1fr .9fr;gap:26px;align-items:center;background:radial-gradient(circle at top right,#262118,#0d0d0d 70%);color:#fff;border-radius:22px;padding:42px;overflow:hidden;border:1px solid #362d1e;box-shadow:0 16px 40px rgba(0,0,0,.16)}
.eyebrow{color:var(--gold);font-size:13px;font-weight:bold;letter-spacing:1.2px;text-transform:uppercase}
.hero .eyebrow{color:var(--gold-bright)}
.hero h1{font-family:Georgia,"Noto Sans Thai",serif;font-size:clamp(28px,4vw,46px);line-height:1.22;margin:12px 0;color:#fff}
.hero p{color:#cfc9bd;max-width:520px}
.hero-actions{display:flex;gap:10px;flex-wrap:wrap;margin-top:22px}
.hero-art{min-height:260px;border-radius:18px;background:transparent;display:flex;align-items:center;justify-content:center;position:relative}
.hero-art img{display:block;width:270px;height:270px;max-width:100%;object-fit:contain;border-radius:50%;box-shadow:0 0 40px rgba(224,174,83,.22)}
.hero-fallback{display:none;flex-direction:column;align-items:center;justify-content:center;background:#181715;border:2px solid var(--gold);border-radius:50%;width:250px;height:250px;padding:24px;text-align:center;color:var(--gold-bright)}

.searchbar{display:flex;gap:10px;margin:24px 0 28px}
.searchbar input{flex:1;border:1px solid var(--line);border-radius:12px;padding:14px 16px;background:#fff;min-width:0}
.section-head{display:flex;justify-content:space-between;align-items:end;gap:12px;margin:32px 0 16px}
.section-head h2{font-size:24px;margin:0}
.section-head p{color:var(--muted);margin:3px 0 0;font-size:14px}

.categories{display:grid;grid-template-columns:repeat(4,1fr);gap:14px}
.category{background:white;border:1px solid var(--line);border-radius:15px;padding:20px 12px;text-align:center;transition:.2s}
.category:hover{transform:translateY(-3px);border-color:var(--gold);box-shadow:0 8px 22px rgba(197,144,56,.12)}
.category .emoji{font-size:32px;display:block;margin-bottom:8px}
.category strong{display:block;color:var(--ink)}
.category span:last-child{font-size:12px;color:var(--muted)}

.filters{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:15px}
.filter{border:1px solid var(--line);background:#fff;border-radius:30px;padding:8px 14px;color:#4e4b45}
.filter.active{background:var(--dark);color:var(--gold-bright);border-color:var(--gold)}

.products{display:grid;grid-template-columns:repeat(4,1fr);gap:16px}
.product{background:white;border:1px solid var(--line);border-radius:16px;overflow:hidden;transition:.2s;display:flex;flex-direction:column}
.product:hover{transform:translateY(-3px);box-shadow:0 10px 26px rgba(0,0,0,.09);border-color:#d6be92}
.product-img{height:220px;width:100%;display:flex;align-items:center;justify-content:center;font-size:68px;background:#1c1b19;color:var(--gold-bright);position:relative;overflow:hidden}
.product-img img{width:100%;height:100%;object-fit:cover;object-position:center;display:block}
.tag{position:absolute;top:10px;left:10px;font-size:11px;background:rgba(17,17,17,.88);color:var(--gold-bright);border:1px solid rgba(224,174,83,.45);padding:4px 10px;border-radius:20px;z-index:2}
.product-body{padding:14px;display:flex;flex-direction:column;flex:1}
.product-title{font-weight:bold;margin-bottom:5px;color:var(--ink)}
.price{font-weight:bold;color:#9e6b19;font-size:19px}
.meta{font-size:12px;color:var(--muted);margin:6px 0 12px}
.product-bottom{display:flex;justify-content:space-between;align-items:center;gap:8px;margin-top:auto}
.small-btn{border:1px solid var(--line);background:white;border-radius:8px;padding:7px 10px;color:var(--ink);font-weight:bold;font-size:13px}
.small-btn:hover{border-color:var(--gold);background:var(--gold-soft)}

.promo{margin-top:34px;border-radius:18px;background:linear-gradient(135deg,#181715,#262118);color:white;padding:28px;display:flex;align-items:center;justify-content:space-between;gap:18px;border:1px solid #3d3322}
.promo h2{margin:0 0 5px;color:var(--gold-bright)}
.promo p{margin:0;color:#d6cfc2}

.page{display:none}.page.active{display:block}
.panel{background:white;border:1px solid var(--line);border-radius:18px;padding:26px}
.page-title{margin:4px 0 8px;font-size:30px}
.lead{color:var(--muted);margin-top:0}
.form-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:15px}
.field{display:flex;flex-direction:column;gap:6px}.field.full{grid-column:1/-1}
.field label{font-size:14px;font-weight:bold}
.field input,.field select,.field textarea{width:100%;padding:12px;border:1px solid var(--line);border-radius:10px;background:#fff}
.field input:disabled{background:#f4f3ef;color:#666}
.field textarea{min-height:110px;resize:vertical}
.form-actions{display:flex;gap:10px;margin-top:18px;flex-wrap:wrap}

.upload-preview{margin-top:8px;border:1px dashed #c8bfa8;border-radius:10px;background:#faf8f3;padding:10px;display:none;align-items:center;gap:12px}
.upload-preview.show{display:flex}
.upload-preview img{width:110px;height:110px;object-fit:cover;border-radius:8px;border:1px solid var(--line)}
.upload-preview img.avatar-img{border-radius:50%;width:64px;height:64px}

.steps{display:grid;grid-template-columns:repeat(3,1fr);gap:14px;margin-top:18px}
.step{background:#faf8f3;border:1px solid var(--line);border-radius:14px;padding:18px;display:flex;flex-direction:column;justify-content:space-between}
.step b{display:block;font-size:18px;margin:8px 0}
.step .num{width:34px;height:34px;background:var(--dark);color:var(--gold-bright);border:1px solid var(--gold);border-radius:50%;display:grid;place-items:center;font-weight:bold}

.profile-grid{display:grid;grid-template-columns:250px 1fr;gap:18px}
.profile-side{text-align:center}
.avatar{width:84px;height:84px;border-radius:50%;background:var(--dark);color:var(--gold-bright);display:grid;place-items:center;font-size:38px;margin:0 auto 12px;overflow:hidden;border:2px solid var(--gold)}
.avatar img{width:100%;height:100%;object-fit:cover}
.profile-menu{display:grid;gap:8px;margin-top:18px}
.profile-menu button{border:1px solid var(--line);background:white;border-radius:9px;padding:10px;text-align:left}
.profile-menu button.active{background:var(--dark);color:var(--gold-bright);border-color:var(--gold)}

.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin:16px 0}
.stat{background:#faf8f3;border:1px solid var(--line);border-radius:12px;padding:15px;text-align:left;transition:.15s;display:block;width:100%}
button.stat:hover{border-color:var(--gold);background:var(--gold-soft);transform:translateY(-2px)}
button.stat.active-stat{border-color:var(--gold);background:var(--gold-soft)}
.stat strong{display:block;font-size:24px;color:#9e6b19}
.stat span{font-size:12px;color:var(--muted)}
.stat-hint{display:block;font-size:11px;color:#8f5e12;margin-top:4px;font-weight:bold}

.sub-section{margin-top:20px;border-top:1px solid var(--line);padding-top:18px}
.sub-card{border:1px solid var(--line);border-radius:12px;padding:14px;background:#faf8f3;margin-bottom:10px;display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap}
.sub-card-title{font-weight:bold;color:var(--ink)}
.sub-card-meta{font-size:12px;color:var(--muted);margin-top:2px}
.badge-status{display:inline-block;padding:2px 8px;border-radius:999px;font-size:11px;font-weight:bold;margin-left:6px}
.badge-status.avail{background:var(--gold-soft);color:#8a5a10;border:1px solid #e4cb9b}
.badge-status.closed{background:#eceae4;color:#555}
.review-item{border:1px solid var(--line);border-radius:12px;padding:12px 14px;background:#faf8f3;margin-bottom:10px}
.review-top{display:flex;justify-content:space-between;align-items:center;gap:8px;font-size:13px;font-weight:bold}
.stars{color:#d4881e;letter-spacing:1px}
.review-box{margin-top:16px;border-top:1px solid var(--line);padding-top:14px}

.contact-layout{display:grid;grid-template-columns:.85fr 1.15fr;gap:18px}
.contact-card{background:var(--dark);color:#fff;border-radius:15px;padding:24px;border:1px solid #383124}
.contact-card p{color:#d6cfc2}
.bank-box{background:#1c1a16;border:1px solid var(--gold);border-radius:12px;padding:14px;margin-top:14px;font-size:13px;color:#f5ebd6}
.notice{background:var(--gold-soft);border:1px solid #e6cfa3;border-radius:10px;padding:12px;color:#734e12;font-size:13px;margin-top:14px}

footer{border-top:1px solid #2b2720;background:var(--dark);padding:28px 22px;color:#bfb8aa;font-size:13px}
footer strong{color:var(--gold-bright)}
.footer-inner{max-width:1200px;margin:auto;display:flex;justify-content:space-between;gap:18px;flex-wrap:wrap}
.toast{position:fixed;bottom:20px;right:20px;background:var(--dark);color:var(--gold-bright);border:1px solid var(--gold);padding:13px 18px;border-radius:12px;box-shadow:0 10px 30px rgba(0,0,0,.3);display:none;z-index:50;max-width:380px}
.empty{padding:35px;text-align:center;color:var(--muted);grid-column:1/-1}

/* Inbox Layout */
.inbox-layout{display:grid;grid-template-columns:320px 1fr;gap:18px;min-height:460px}
.inbox-list{display:flex;flex-direction:column;gap:8px;max-height:520px;overflow-y:auto}
.inbox-item{border:1px solid var(--line);background:#fff;border-radius:12px;padding:12px;text-align:left;transition:.15s;display:flex;align-items:center;gap:10px}
.inbox-item:hover,.inbox-item.active{background:var(--gold-soft);border-color:var(--gold)}
.inbox-item-avatar{width:40px;height:40px;border-radius:50%;background:#1c1a16;color:var(--gold-bright);display:grid;place-items:center;font-size:18px;flex-shrink:0;overflow:hidden;border:1px solid var(--gold)}
.inbox-item-avatar img{width:100%;height:100%;object-fit:cover}
.inbox-item-body{flex:1;min-width:0}
.inbox-item-title{font-weight:bold;color:var(--ink);font-size:14px}
.inbox-item-sub{font-size:12px;color:var(--muted);margin-top:2px}
.inbox-thread{display:flex;flex-direction:column;border:1px solid var(--line);border-radius:16px;background:#faf8f3;padding:16px;min-height:440px}
.inbox-thread-head{border-bottom:1px solid var(--line);padding-bottom:10px;margin-bottom:12px;display:flex;justify-content:space-between;align-items:flex-start;gap:12px;flex-wrap:wrap}
.inbox-partner-row{display:flex;align-items:center;gap:10px;margin-top:4px}
.inbox-partner-pic{width:34px;height:34px;border-radius:50%;background:#1c1a16;color:var(--gold-bright);display:grid;place-items:center;font-size:16px;overflow:hidden;border:1px solid var(--gold);flex-shrink:0}
.inbox-partner-pic img{width:100%;height:100%;object-fit:cover}
.inbox-messages{flex:1;max-height:300px;overflow-y:auto;display:flex;flex-direction:column;gap:8px;margin-bottom:12px;padding-right:4px}
.chat-img-attach{max-width:240px;max-height:240px;border-radius:10px;margin-top:6px;display:block;border:1px solid rgba(0,0,0,.08);cursor:zoom-in;object-fit:contain}
.inbox-attach-preview{display:none;align-items:center;gap:10px;background:#fff;border:1px solid var(--line);border-radius:10px;padding:6px 10px;margin-bottom:8px;font-size:12px}
.inbox-attach-preview.show{display:flex}
.inbox-attach-preview img{width:44px;height:44px;object-fit:cover;border-radius:6px}
.chat-msg{background:#fff;border:1px solid var(--line);border-radius:12px;padding:10px 12px;font-size:13px;max-width:88%;word-break:break-word}
.chat-msg.mine{align-self:flex-end;background:var(--gold-soft);border-color:#dfc28c}
.chat-meta{font-size:11px;color:var(--muted);margin-bottom:3px}

/* Modal & Lightbox */
.modal-backdrop{position:fixed;inset:0;background:rgba(12,12,12,.68);display:none;align-items:center;justify-content:center;padding:18px;z-index:30;backdrop-filter:blur(3px)}
.modal-backdrop.open{display:flex}
.modal-card{background:#fff;border:1px solid var(--line);border-radius:20px;max-width:680px;width:100%;max-height:92vh;overflow-y:auto;padding:24px;box-shadow:0 20px 50px rgba(0,0,0,.3);position:relative}
.modal-top{display:flex;justify-content:space-between;align-items:flex-start;gap:12px;margin-bottom:14px}
.modal-close{border:1px solid var(--line);background:#f6f5f2;color:var(--ink);border-radius:999px;width:36px;height:36px;display:grid;place-items:center;font-weight:bold;flex-shrink:0}
.detail-hero{width:100%;min-height:240px;max-height:70vh;border-radius:14px;display:flex;align-items:center;justify-content:center;font-size:76px;margin-bottom:16px;position:relative;overflow:auto;background:#1a1917;color:var(--gold-bright);padding:12px;border:1px solid var(--line)}
.detail-hero img{width:auto;height:auto;max-width:100%;max-height:64vh;object-fit:contain;display:block;border-radius:10px;cursor:zoom-in}
.detail-hero-hint{position:absolute;right:10px;bottom:10px;background:rgba(17,17,17,.85);color:var(--gold-bright);font-size:11px;padding:4px 9px;border-radius:999px;pointer-events:none}
.detail-price{font-size:26px;font-weight:bold;color:#9e6b19;margin:6px 0 12px}
.detail-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px;background:#faf8f3;padding:14px;border-radius:12px;font-size:13px;margin-bottom:14px;border:1px solid var(--line)}
.detail-desc{background:#fff;border:1px solid var(--line);border-radius:12px;padding:14px;font-size:14px;white-space:pre-line;min-height:64px}

.lightbox-backdrop{position:fixed;inset:0;background:rgba(10,10,10,.94);display:none;align-items:center;justify-content:center;flex-direction:column;padding:16px;z-index:60}
.lightbox-backdrop.open{display:flex}
.lightbox-close{position:fixed;top:14px;right:16px;width:42px;height:42px;border-radius:50%;border:1px solid var(--gold);background:#111;color:var(--gold-bright);font-size:18px;font-weight:bold;display:grid;place-items:center;z-index:62}
.lightbox-img{max-width:96vw;max-height:86vh;object-fit:contain;border-radius:10px;cursor:zoom-out}
.lightbox-caption{color:#e8e2d5;font-size:13px;margin-top:10px;text-align:center}

/* Mobile Tabbar */
.tabbar,.mobile-back{display:none}
.menu-list{display:grid;gap:8px}
.menu-list button{display:flex;align-items:center;gap:12px;width:100%;text-align:left;border:1px solid var(--line);background:#fff;border-radius:12px;padding:13px 14px;font-size:15px;min-height:50px}
.menu-list button span{font-size:20px;width:26px;text-align:center}
.menu-list button.danger{color:var(--danger);border-color:#e7b8b5}

@media(max-width:900px){
  .hero{padding:28px;grid-template-columns:1fr}
  .products{grid-template-columns:repeat(2,1fr)}
  .profile-grid,.contact-layout,.inbox-layout{grid-template-columns:1fr}
  .categories{grid-template-columns:repeat(2,1fr)}
}
@media(max-width:768px){
  :root{--tabbar-h:64px}
  body{padding-bottom:calc(var(--tabbar-h) + env(safe-area-inset-bottom,0px))}
  header .header-inner{padding:9px 14px}
  header nav{display:none}
  .brand{flex:1;min-width:0;font-size:17px}
  .brand-logo,.brand-fallback-icon{width:42px;height:42px}
  .auth-box .btn.outline{display:none}
  .user-chip>span:last-child{display:none}
  .tabbar{display:flex;position:fixed;left:0;right:0;bottom:0;z-index:20;background:rgba(17,17,17,.98);border-top:1px solid #2e2a22;padding:6px;align-items:flex-end}
  .tabbar button{flex:1;border:0;background:none;display:flex;flex-direction:column;align-items:center;gap:2px;font-size:11px;color:#a8a296;padding:4px 2px;min-height:48px;position:relative}
  .tabbar .ti{font-size:20px;line-height:1}
  .tabbar button.active{color:var(--gold-bright);font-weight:bold}
  .tabbar .tb-badge{position:absolute;top:0;left:calc(50% + 4px);min-width:17px;height:17px;padding:0 4px;border-radius:999px;background:#d6453d;color:#fff;font-size:10px;font-weight:bold;display:none;align-items:center;justify-content:center}
  .tabbar .tb-badge.show{display:inline-flex}
  .form-grid,.steps,.detail-grid{grid-template-columns:1fr}
  .field.full{grid-column:auto}
  .promo{flex-direction:column;align-items:flex-start}
  .modal-backdrop{align-items:flex-end;padding:0}
  .modal-card{max-width:none;border-radius:22px 22px 0 0;padding:18px 16px}
  .inbox-layout{display:block}
  .inbox-layout .inbox-thread{display:none}
  .inbox-layout.thread-open>div:first-child{display:none}
  .inbox-layout.thread-open .inbox-thread{display:flex;height:72vh}
  .mobile-back{display:inline-flex;align-items:center;gap:6px;width:100%;border:0;background:none;color:#9e6b19;font-weight:bold;padding:2px 0 8px}
}
</style>
</head>
<body>
<div class="topbar">Orelectronic sound &amp; service • ศูนย์จำหน่ายเครื่องเสียง อุปกรณ์อิเล็กทรอนิกส์ และบริการงานซ่อมครบวงจร 🔊</div>

<header>
  <div class="header-inner">
    <a class="brand" href="#home" onclick="showPage('home');return false;">
      <img id="headerLogoImg" src="logo.webp" alt="Orelectronic sound & service" class="brand-logo" onerror="this.style.display='none';document.getElementById('brandFallbackIcon').style.display='grid';">
      <div class="brand-fallback-icon" id="brandFallbackIcon">🔊</div>
      <div>Orelectronic <small>sound &amp; service</small></div>
    </a>
    <nav id="nav">
      <button class="active" data-page="home">หน้าแรก</button>
      <button data-page="market">สินค้าทั้งหมด</button>
      <button data-page="service">บริการงานซ่อม</button>
      <button data-page="post" id="navPostBtn" style="display:none">＋ ลงขายสินค้า (ร้านค้า)</button>
      <button data-page="inbox">แชทกับร้าน <span class="nav-badge" id="inboxNavBadge">0</span></button>
      <button data-page="contact">ติดต่อร้าน</button>
    </nav>
    <div class="auth-box" id="authHeaderArea">
      <button class="btn" onclick="showPage('login')">เข้าสู่ระบบ</button>
    </div>
  </div>
</header>

<main>
<!-- หน้าแรก -->
<section class="page active" id="home">
  <div class="hero">
    <div>
      <div class="eyebrow">Orelectronic sound &amp; service</div>
      <h1>ระบบเสียงคุณภาพ<br>และอุปกรณ์อิเล็กทรอนิกส์</h1>
      <p>คัดสรรเครื่องเสียง ลำโพง เพาเวอร์แอมป์ อะไหล่อิเล็กทรอนิกส์ พร้อมบริการตรวจเช็คและซ่อมบำรุงโดยช่างผู้เชี่ยวชาญ มั่นใจได้ทุกชิ้นงาน</p>
      <div class="hero-actions">
        <button class="btn" onclick="showPage('market')">เลือกชมสินค้าทั้งหมด</button>
        <button class="btn outline" id="heroAdminPostBtn" style="display:none" onclick="showPage('post')">＋ เพิ่มสินค้าเข้าร้าน</button>
        <button class="btn outline" onclick="showPage('service')">รายละเอียดงานซ่อม</button>
      </div>
    </div>
    <div class="hero-art">
      <img id="heroLogoImg" src="logo.webp" alt="Orelectronic sound & service" onerror="this.style.display='none';document.getElementById('heroFallbackBox').style.display='flex';">
      <div class="hero-fallback" id="heroFallbackBox">
        <strong style="font-size:24px;color:#fff;font-family:Georgia,serif">Orelectronic</strong>
        <span style="font-size:12px;letter-spacing:2px;margin-top:6px">SOUND &amp; SERVICE</span>
      </div>
    </div>
  </div>

  <div class="searchbar">
    <input id="searchInput" placeholder="ค้นหาสินค้า เช่น ลำโพง เพาเวอร์แอมป์ ไมโครโฟน อะไหล่..." oninput="renderProducts()">
    <button class="btn" onclick="renderProducts()">ค้นหาสินค้า</button>
  </div>

  <div class="section-head">
    <div><h2>หมวดหมู่สินค้าและบริการ</h2><p>เลือกดูรายการตามประเภทอุปกรณ์</p></div>
  </div>
  <div class="categories">
    <button class="category" onclick="setCategory('เครื่องเสียงและลำโพง')"><span class="emoji">🔊</span><strong>เครื่องเสียงและลำโพง</strong><span>ลำโพง ตู้ซับ ชุดเครื่องเสียง</span></button>
    <button class="category" onclick="setCategory('แอมป์และมิกเซอร์')"><span class="emoji">🎛️</span><strong>แอมป์และมิกเซอร์</strong><span>เพาเวอร์แอมป์ มิกเซอร์ ไมค์</span></button>
    <button class="category" onclick="setCategory('อุปกรณ์อิเล็กทรอนิกส์')"><span class="emoji">🔌</span><strong>อุปกรณ์อิเล็กทรอนิกส์</strong><span>สายสัญญาณ ปลั๊ก อะไหล่</span></button>
    <button class="category" onclick="setCategory('งานซ่อมและบริการ')"><span class="emoji">🛠️</span><strong>งานซ่อมและบริการ</strong><span>ซ่อมเครื่องเสียง ตรวจเช็คระบบ</span></button>
  </div>

  <div class="section-head">
    <div><h2>สินค้าแนะนำจากทางร้าน</h2><p>อัปเดตสินค้าพร้อมจำหน่ายล่าสุด</p></div>
    <button class="small-btn" onclick="showPage('market')">ดูสินค้าทั้งหมด →</button>
  </div>
  <div class="filters">
    <button class="filter active" data-filter="ทั้งหมด" onclick="setFilter('ทั้งหมด',this)">ทั้งหมด</button>
    <button class="filter" data-filter="เครื่องเสียงและลำโพง" onclick="setFilter('เครื่องเสียงและลำโพง',this)">เครื่องเสียง/ลำโพง</button>
    <button class="filter" data-filter="แอมป์และมิกเซอร์" onclick="setFilter('แอมป์และมิกเซอร์',this)">แอมป์/มิกเซอร์</button>
    <button class="filter" data-filter="อุปกรณ์อิเล็กทรอนิกส์" onclick="setFilter('อุปกรณ์อิเล็กทรอนิกส์',this)">อิเล็กทรอนิกส์</button>
    <button class="filter" data-filter="งานซ่อมและบริการ" onclick="setFilter('งานซ่อมและบริการ',this)">งานซ่อม/บริการ</button>
  </div>
  <div class="products" id="productGrid"></div>

  <div class="promo">
    <div>
      <h2>ต้องการสอบถามสเปกสินค้า หรือส่งซ่อมเครื่องเสียง?</h2>
      <p>ทักแชทพูดคุยกับทางร้านโดยตรง พร้อมให้คำแนะนำและประเมินราคาเบื้องต้น</p>
    </div>
    <button class="btn" onclick="showPage('contact')">ติดต่อร้านค้า</button>
  </div>
</section>

<!-- สินค้าทั้งหมด -->
<section class="page" id="market">
  <div class="panel">
    <div class="eyebrow">Orelectronic Catalog</div>
    <h1 class="page-title">สินค้าทั้งหมดของทางร้าน</h1>
    <p class="lead">เลือกชมรายละเอียดสินค้า สเปก การรับประกัน และกดสั่งซื้อหรือทักแชทสอบถามร้านได้ทันที</p>
    <div class="searchbar">
      <input id="marketSearch" placeholder="ค้นหาชื่อสินค้า รุ่น หรือหมวดหมู่..." oninput="renderMarket()">
      <button class="btn" onclick="renderMarket()">ค้นหา</button>
    </div>
    <div class="products" id="marketGrid"></div>
  </div>
</section>

<!-- บริการงานซ่อม (Sound & Service) -->
<section class="page" id="service">
  <div class="panel">
    <div class="eyebrow">Sound &amp; Service</div>
    <h1 class="page-title">บริการงานซ่อมและติดตั้งระบบเสียง</h1>
    <p class="lead">รับซ่อมเครื่องเสียง เพาเวอร์แอมป์ ลำโพง มิกเซอร์ และอุปกรณ์อิเล็กทรอนิกส์ทุกอาการ พร้อมรับประกันงานซ่อม</p>
    <div class="steps">
      <div class="step">
        <span class="num">1</span>
        <b>แจ้งอาการเสีย / ปรึกษาช่าง</b>
        <p>ทักแชทส่งรูปหรือคลิปอาการเสียของอุปกรณ์ให้ทางร้านประเมินเบื้องต้น</p>
      </div>
      <div class="step">
        <span class="num">2</span>
        <b>ตรวจเช็คและเสนอราคา</b>
        <p>ทางร้านแจ้งรายการอะไหล่และค่าบริการชัดเจนก่อนเริ่มลงมือซ่อมทุกครั้ง</p>
      </div>
      <div class="step">
        <span class="num">3</span>
        <b>ทดสอบคุณภาพและส่งมอบ</b>
        <p>ทดสอบเสียงและการทำงานจริงอย่างละเอียดก่อนส่งคืนลูกค้าพร้อมประกันงานซ่อม</p>
      </div>
    </div>
    <div class="notice">คำแนะนำ: ลูกค้าสามารถกดปุ่ม "ติดต่อร้าน" หรือเปิดหน้า "แชทกับร้าน" เพื่อส่งรูปภาพและรายละเอียดอุปกรณ์ที่ต้องการซ่อมได้ทันที</div>
  </div>
</section>

<!-- ลงขายสินค้า (เฉพาะเจ้าของร้าน / Admin เท่านั้น) -->
<section class="page" id="post">
  <div class="panel" id="adminOnlyPostPanel">
    <div class="eyebrow">ระบบจัดการร้านค้า (Admin Only)</div>
    <h1 class="page-title">เพิ่มสินค้าลงหน้าร้าน</h1>
    <p class="lead">เฉพาะบัญชีเจ้าของร้าน Orelectronic sound &amp; service เท่านั้นที่สามารถลงขายสินค้าได้</p>
    <form id="postForm" onreset="resetProductImagePreview()">
      <div class="form-grid">
        <div class="field"><label>ชื่อสินค้า / รุ่น *</label><input required id="pName" placeholder="เช่น เพาเวอร์แอมป์ 4 ชาแนล รุ่น..."></div>
        <div class="field"><label>หมวดหมู่ *</label>
          <select id="pCategory" required>
            <option value="">เลือกหมวดหมู่</option>
            <option>เครื่องเสียงและลำโพง</option>
            <option>แอมป์และมิกเซอร์</option>
            <option>อุปกรณ์อิเล็กทรอนิกส์</option>
            <option>งานซ่อมและบริการ</option>
          </select>
        </div>
        <div class="field"><label>ราคาขาย (บาท) *</label><input id="pPrice" required type="number" min="1" placeholder="ระบุราคาสินค้า"></div>
        <div class="field"><label>สภาพสินค้า / การรับประกัน</label>
          <select id="pCondition">
            <option>สินค้ามือหนึ่ง (ประกันร้าน 1 ปี)</option>
            <option>สินค้ามือหนึ่ง (ประกันร้าน 30 วัน)</option>
            <option>สินค้ามือสองสภาพดี (ประกันร้าน 15 วัน)</option>
            <option>งานซ่อม / บริการ</option>
          </select>
        </div>
        <div class="field"><label>การจัดส่ง / การรับสินค้า</label><input id="pLocation" value="จัดส่งพัสดุทั่วประเทศ / รับที่หน้าร้าน"></div>
        <div class="field"><label>ชื่อร้านค้า</label><input id="pSeller" value="Orelectronic sound & service"></div>
        <div class="field full">
          <label>รูปภาพสินค้า *</label>
          <input id="pImageFile" type="file" accept="image/*" onchange="handleProductImageChange(this)">
          <div class="upload-preview" id="pImagePreviewBox">
            <img id="pImagePreviewImg" src="" alt="ตัวอย่างรูปสินค้า">
            <div>
              <div style="font-size:13px;font-weight:bold" id="pImageFileName">รูปภาพที่เลือก</div>
              <button type="button" class="small-btn" style="margin-top:6px" onclick="clearProductImage()">ลบรูปที่เลือก</button>
            </div>
          </div>
        </div>
        <div class="field full"><label>รายละเอียดสเปกสินค้า</label><textarea id="pDesc" placeholder="ระบุกำลังวัตต์ ขนาดดอกลำโพง อุปกรณ์ในกล่อง และเงื่อนไขการรับประกัน..."></textarea></div>
      </div>
      <div class="form-actions">
        <button class="btn" type="submit" id="postSubmitBtn">เผยแพร่สินค้าขึ้นหน้าร้าน</button>
        <button class="btn outline" type="reset">ล้างข้อมูล</button>
      </div>
    </form>
  </div>
</section>

<!-- กล่องข้อความ (แชทระหว่างลูกค้า กับ ร้านค้า) -->
<section class="page" id="inbox">
  <div class="panel">
    <div class="section-head" style="margin-top:0">
      <div>
        <div class="eyebrow">พูดคุยโดยตรง</div>
        <h1 class="page-title" style="margin-bottom:2px">แชทกับร้าน Orelectronic</h1>
        <p class="lead" style="margin-bottom:0">สอบถามรายละเอียดสินค้า แจ้งที่อยู่จัดส่ง หรือส่งสลิปโอนเงินได้แบบเรียลไทม์</p>
      </div>
      <button class="btn sm outline" onclick="loadInboxConversations()">รีเฟรชแชท</button>
    </div>
    <div class="inbox-layout">
      <div>
        <div class="inbox-list" id="inboxList">
          <div class="empty">กำลังโหลดรายการสนทนา...</div>
        </div>
      </div>
      <div class="inbox-thread" id="inboxThreadPanel">
        <div class="inbox-thread-head">
          <button type="button" class="mobile-back" onclick="closeInboxThread()">← กลับไปรายการแชท</button>
          <div>
            <div class="eyebrow" id="inboxThreadTag">ห้องสนทนา</div>
            <h2 style="margin:2px 0 0;font-size:20px" id="inboxThreadTitle">เลือกห้องสนทนาทางซ้าย</h2>
            <div class="inbox-partner-row">
              <div class="inbox-partner-pic" id="inboxPartnerAvatar">🔊</div>
              <p class="lead" style="font-size:12px;margin:0" id="inboxThreadSub">ข้อความอัปเดตแบบเรียลไทม์</p>
            </div>
          </div>
          <div style="display:flex;gap:6px;flex-wrap:wrap" id="inboxActionButtons">
            <button type="button" class="btn sm soft" id="sendBankInfoBtn" onclick="sendStoreBankInfoToChat()" style="display:none">🏦 ส่งเลขบัญชีร้าน</button>
            <button type="button" class="btn sm danger" id="deleteChatHistoryBtn" onclick="deleteCurrentConversationHistory()" style="display:none">🗑️ ลบประวัติแชท</button>
          </div>
        </div>
        <div class="inbox-messages" id="inboxMessagesBox">
          <div class="empty">ยังไม่ได้เลือกห้องสนทนา</div>
        </div>
        <div class="inbox-attach-preview" id="inboxAttachPreview">
          <img id="inboxAttachImg" src="" alt="รูปแนบในแชท">
          <span style="flex:1" id="inboxAttachName">รูปภาพที่เลือก</span>
          <button type="button" class="small-btn" onclick="clearInboxAttachment()">ลบ</button>
        </div>
        <form id="inboxReplyForm" style="display:flex;gap:8px;align-items:center">
          <input type="file" id="inboxImageFile" accept="image/*" style="display:none" onchange="handleInboxImageSelect(this)">
          <button type="button" class="btn sm outline" title="แนบรูปภาพ / สลิปโอนเงิน" onclick="document.getElementById('inboxImageFile').click()">📷</button>
          <div class="field" style="flex:1;margin:0">
            <input id="inboxReplyInput" placeholder="พิมพ์ข้อความ หรือกด 📷 เพื่อแนบสลิปโอนเงิน..." autocomplete="off">
          </div>
          <button class="btn" type="submit" id="inboxReplyBtn">ส่ง</button>
        </form>
      </div>
    </div>
  </div>
</section>

<!-- เข้าสู่ระบบ -->
<section class="page" id="login">
  <div class="panel" style="max-width:560px;margin:auto">
    <div class="eyebrow">บัญชีลูกค้า &amp; ร้านค้า</div>
    <h1 class="page-title">เข้าสู่ระบบ</h1>
    <p class="lead">เข้าสู่ระบบเพื่อสั่งซื้อสินค้า ติดตามสถานะคำสั่งซื้อ และแชทกับทางร้าน</p>
    <form id="loginForm">
      <div class="form-grid">
        <div class="field full"><label>อีเมล *</label><input id="loginEmail" type="email" required placeholder="กรอกอีเมลของคุณ"></div>
        <div class="field full"><label>รหัสผ่าน *</label><input id="loginPassword" type="password" required placeholder="กรอกรหัสผ่าน"></div>
      </div>
      <div class="form-actions">
        <button class="btn" type="submit" id="loginSubmitBtn">เข้าสู่ระบบ</button>
        <button type="button" class="btn outline" onclick="showPage('register')">สมัครสมาชิกใหม่</button>
        <button type="button" class="btn soft" onclick="requestPasswordReset()">ลืมรหัสผ่าน?</button>
      </div>
    </form>
  </div>
</section>

<!-- สมัครสมาชิก -->
<section class="page" id="register">
  <div class="panel" style="max-width:680px;margin:auto">
    <div class="eyebrow">สมัครสมาชิก</div>
    <h1 class="page-title">สร้างบัญชีลูกค้า</h1>
    <p class="lead">สมัครสมาชิกฟรี เพื่อสั่งซื้อสินค้า บันทึกที่อยู่จัดส่ง และรีวิวสินค้า</p>
    <form id="registerForm">
      <div class="form-grid">
        <div class="field"><label>ชื่อ-นามสกุล / ชื่อที่แสดง *</label><input id="regDisplayName" required placeholder="เช่น คุณสมชาย ใจดี"></div>
        <div class="field"><label>อีเมล *</label><input id="regEmail" required type="email" placeholder="name@example.com"></div>
        <div class="field"><label>เบอร์โทรศัพท์ *</label><input id="regPhone" required type="tel" placeholder="08X-XXX-XXXX"></div>
        <div class="field"><label>ที่อยู่จัดส่งสินค้า</label><input id="regDistrict" placeholder="บ้านเลขที่ ตำบล อำเภอ จังหวัด รหัสไปรษณีย์"></div>
        <div class="field full">
          <label>รูปโปรไฟล์ (ไม่บังคับ)</label>
          <input id="regAvatarFile" type="file" accept="image/*" onchange="handleAvatarInputChange(this,'regAvatarPreviewBox','regAvatarPreviewImg','regAvatarName')">
          <div class="upload-preview" id="regAvatarPreviewBox">
            <img id="regAvatarPreviewImg" class="avatar-img" src="" alt="ตัวอย่างรูปโปรไฟล์">
            <div>
              <div style="font-size:13px;font-weight:bold" id="regAvatarName">รูปโปรไฟล์</div>
              <button type="button" class="small-btn" style="margin-top:6px" onclick="clearAvatarInput('regAvatarFile','regAvatarPreviewBox','regAvatarPreviewImg')">ลบรูปโปรไฟล์</button>
            </div>
          </div>
        </div>
        <div class="field full"><label>รหัสผ่าน *</label><input id="regPassword" required type="password" minlength="6" placeholder="อย่างน้อย 6 ตัวอักษร"></div>
      </div>
      <div class="form-actions">
        <button class="btn" type="submit" id="regSubmitBtn">สร้างบัญชี</button>
        <button type="button" class="btn outline" onclick="showPage('login')">มีบัญชีแล้ว? เข้าสู่ระบบ</button>
      </div>
    </form>
  </div>
</section>

<!-- โปรไฟล์ & จัดการหลังบ้าน -->
<section class="page" id="profile">
  <h1 class="page-title" id="profilePageMainTitle">บัญชีของฉัน</h1>
  <p class="lead" id="profilePageMainLead">จัดการข้อมูลส่วนตัว ที่อยู่จัดส่ง และประวัติคำสั่งซื้อ</p>
  <div class="profile-grid">
    <div class="panel profile-side">
      <div class="avatar" id="profileSidebarAvatar">👤</div>
      <b id="profileSidebarName">สมาชิก</b>
      <p class="lead" id="profileSidebarSub" style="font-size:13px;margin-top:4px">ยังไม่ได้เข้าสู่ระบบ</p>
      <div class="profile-menu">
        <button class="active" data-tab="ข้อมูลส่วนตัว" onclick="profileTab('ข้อมูลส่วนตัว',this)">ข้อมูลส่วนตัว &amp; ที่อยู่</button>
        <button data-tab="จัดการสินค้าของร้าน" id="menuAdminListingsBtn" style="display:none" onclick="profileTab('จัดการสินค้าของร้าน',this)">จัดการสินค้าของร้าน (แอดมิน)</button>
        <button data-tab="รายการสั่งซื้อ" onclick="profileTab('รายการสั่งซื้อ',this)">รายการสั่งซื้อ / สถานะจัดส่ง</button>
        <button data-tab="รีวิวสินค้า" onclick="profileTab('รีวิวสินค้า',this)">รีวิวสินค้า</button>
      </div>
    </div>
    <div class="panel">
      <h2 id="profileHeading">ข้อมูลส่วนตัว</h2>
      <div class="stats" id="profileStats">
        <button type="button" class="stat" id="statCardListings" style="display:none" onclick="openProfileSectionFromStat('listings')">
          <strong id="statListingsCount">0</strong>
          <span>สินค้าที่เปิดขาย</span>
          <span class="stat-hint">จัดการสินค้าหน้าร้าน →</span>
        </button>
        <button type="button" class="stat" id="statCardOrders" onclick="openProfileSectionFromStat('orders')">
          <strong id="statOrdersCount">0</strong>
          <span>รายการคำสั่งซื้อ</span>
          <span class="stat-hint">เช็คสถานะคำสั่งซื้อ →</span>
        </button>
        <button type="button" class="stat" id="statCardReviews" onclick="openProfileSectionFromStat('reviews')">
          <strong id="statRatingAvg">—</strong>
          <span id="statRatingCountLabel">คะแนนรีวิวร้าน (0)</span>
          <span class="stat-hint">ดูรีวิวลูกค้าทั้งหมด →</span>
        </button>
      </div>

      <div id="profilePersonalFormWrap">
        <form id="profileForm">
          <div class="form-grid">
            <div class="field"><label>ชื่อ-นามสกุล / ชื่อที่แสดง</label><input id="profDisplayName" placeholder="ชื่อที่ใช้แสดง"></div>
            <div class="field"><label>เบอร์โทรศัพท์</label><input id="profPhone" placeholder="เบอร์โทรศัพท์ติดต่อ"></div>
            <div class="field full"><label>ที่อยู่จัดส่งสินค้า</label><input id="profDistrict" placeholder="กรอกที่อยู่สำหรับจัดส่งพัสดุ"></div>
            <div class="field full"><label>อีเมลบัญชี</label><input id="profEmail" type="email" disabled></div>
            <div class="field full">
              <label>เปลี่ยนรูปโปรไฟล์</label>
              <input id="profAvatarFile" type="file" accept="image/*" onchange="handleAvatarInputChange(this,'profAvatarPreviewBox','profAvatarPreviewImg','profAvatarName')">
              <div class="upload-preview" id="profAvatarPreviewBox">
                <img id="profAvatarPreviewImg" class="avatar-img" src="" alt="ตัวอย่างรูปโปรไฟล์">
                <div>
                  <div style="font-size:13px;font-weight:bold" id="profAvatarName">รูปโปรไฟล์ปัจจุบัน</div>
                </div>
              </div>
            </div>
          </div>
          <div class="form-actions">
            <button class="btn" type="submit" id="profileSaveBtn">บันทึกข้อมูล</button>
            <button class="btn outline" type="button" onclick="logoutUser()">ออกจากระบบ</button>
          </div>
        </form>
      </div>

      <div id="profileExtra"></div>
    </div>
  </div>
</section>

<!-- ติดต่อร้าน -->
<section class="page" id="contact">
  <div class="contact-layout">
    <div class="contact-card">
      <div class="eyebrow" style="color:var(--gold-bright)">ติดต่อร้านค้าโดยตรง</div>
      <h1 class="page-title" style="color:#fff">Orelectronic<br>sound &amp; service</h1>
      <p>📞 โทรศัพท์: <span id="storePhoneDisplay">08X-XXX-XXXX (แก้ไขได้ในโค้ด)</span></p>
      <p>💬 LINE ID: <span id="storeLineDisplay">@orelectronic (แก้ไขได้ในโค้ด)</span></p>
      <p>📍 ที่ตั้งร้าน: <span id="storeAddressDisplay">อ.มวกเหล็ก จ.สระบุรี (แก้ไขรายละเอียดที่ตั้งร้านได้)</span></p>
      <p>🕘 เวลาเปิดบริการ: ทุกวัน 09.00 – 18.00 น.</p>
      <div class="bank-box">
        <strong style="color:var(--gold-bright)">🏦 ช่องทางชำระเงิน / โอนเงินค่าสินค้า</strong><br>
        ธนาคาร: <span id="storeBankName">ธนาคารกสิกรไทย (แก้ไขได้)</span><br>
        เลขที่บัญชี: <span id="storeBankAcc">XXX-X-XXXXX-X</span><br>
        ชื่อบัญชี: <span id="storeBankOwner">ร้าน อ อิเล็กทรอนิกส์ (Orelectronic)</span>
      </div>
    </div>
    <div class="panel">
      <h2>ส่งข้อความสอบถาม / แจ้งงานซ่อม</h2>
      <form id="contactForm">
        <div class="form-grid">
          <div class="field"><label>ชื่อของคุณ *</label><input required placeholder="ชื่อผู้ติดต่อ"></div>
          <div class="field"><label>เบอร์โทร / อีเมลติดต่อกลับ *</label><input required placeholder="เบอร์โทร หรือ อีเมล"></div>
          <div class="field full"><label>เรื่องที่ต้องการติดต่อ *</label>
            <select required>
              <option value="">เลือกหัวข้อ</option>
              <option>สอบถามสเปกสินค้า / สั่งซื้อ</option>
              <option>สอบถามอาการเสีย / ส่งซ่อมเครื่องเสียง</option>
              <option>แจ้งโอนเงิน / ติดตามพัสดุ</option>
              <option>เคลมประกันสินค้า</option>
            </select>
          </div>
          <div class="field full"><label>รายละเอียด *</label><textarea required placeholder="พิมพ์ชื่อรุ่นสินค้า หรืออาการเสียที่ต้องการสอบถาม..."></textarea></div>
        </div>
        <div class="form-actions"><button class="btn">ส่งข้อความถึงร้าน</button></div>
      </form>
    </div>
  </div>
</section>
</main>

<footer>
  <div class="footer-inner">
    <div><strong>Orelectronic sound &amp; service</strong><br>จำหน่ายเครื่องเสียง อุปกรณ์อิเล็กทรอนิกส์ และบริการซ่อมครบวงจร</div>
    <div>สินค้าคัดคุณภาพ • รับประกันงานซ่อม • บริการด้วยใจ</div>
    <div>© 2026 Orelectronic sound &amp; service</div>
  </div>
</footer>

<!-- Modal ดูรายละเอียดสินค้า + สั่งซื้อ + รีวิว -->
<div class="modal-backdrop" id="detailModal" onclick="if(event.target===this)closeModal('detailModal')">
  <div class="modal-card">
    <div class="modal-top">
      <div>
        <div class="eyebrow" id="detailCategory">หมวดหมู่</div>
        <h2 style="margin:4px 0 0" id="detailTitle">ชื่อสินค้า</h2>
      </div>
      <button class="modal-close" onclick="closeModal('detailModal')">✕</button>
    </div>
    <div class="detail-hero" id="detailHero">🔊</div>
    <div class="detail-price" id="detailPrice">฿0</div>
    <div class="detail-grid">
      <div><strong>สภาพ / การรับประกัน:</strong> <span id="detailCondition">-</span></div>
      <div><strong>การจัดส่ง:</strong> <span id="detailLocation">-</span></div>
      <div><strong>จัดจำหน่ายโดย:</strong> <span id="detailSeller">Orelectronic sound &amp; service</span></div>
      <div><strong>คะแนนรีวิว:</strong> <span id="detailRatingSummary">ยังไม่มีรีวิว</span></div>
    </div>
    <div class="field">
      <label>รายละเอียดและสเปกสินค้า</label>
      <div class="detail-desc" id="detailDesc">-</div>
    </div>
    <div class="form-actions">
      <button class="btn" id="detailBuyBtn">🛒 สั่งซื้อสินค้านี้</button>
      <button class="btn outline" id="detailChatBtn">💬 ทักแชทสอบถามร้าน</button>
      <button class="btn soft" onclick="closeModal('detailModal')">ปิด</button>
    </div>

    <div class="review-box">
      <h3 style="margin:0 0 10px;font-size:17px">รีวิวจากลูกค้าที่สั่งซื้อ</h3>
      <div id="detailReviewList">กำลังโหลดรีวิว...</div>
      <div id="reviewEligibilityNotice" class="notice" style="display:none;margin-top:10px"></div>
      <form id="productReviewForm" style="margin-top:12px">
        <div class="form-grid">
          <div class="field">
            <label>ให้คะแนนสินค้า *</label>
            <select id="reviewRatingInput" required>
              <option value="5">★★★★★ (5 ดาว - เสียงดี คุณภาพเยี่ยม)</option>
              <option value="4">★★★★☆ (4 ดาว - สินค้าตรงปก ส่งไว)</option>
              <option value="3">★★★☆☆ (3 ดาว - พอใช้)</option>
              <option value="2">★★☆☆☆ (2 ดาว - ควรปรับปรุง)</option>
              <option value="1">★☆☆☆☆ (1 ดาว - ไม่ประทับใจ)</option>
            </select>
          </div>
          <div class="field full">
            <label>ความคิดเห็น / รีวิวการใช้งาน *</label>
            <textarea id="reviewCommentInput" required style="min-height:72px" placeholder="รีวิวคุณภาพเสียง การแพ็คของ หรือบริการของทางร้าน..."></textarea>
          </div>
        </div>
        <div class="form-actions" style="margin-top:10px">
          <button class="btn sm" type="submit" id="reviewSubmitBtn">ส่งรีวิวสินค้า</button>
        </div>
      </form>
    </div>
  </div>
</div>

<!-- Modal ยืนยันคำสั่งซื้อ + กรอกที่อยู่จัดส่ง (สำหรับลูกค้า) -->
<div class="modal-backdrop" id="orderConfirmModal" onclick="if(event.target===this)closeModal('orderConfirmModal')">
  <div class="modal-card" style="max-width:520px">
    <div class="modal-top">
      <div>
        <div class="eyebrow">ยืนยันการสั่งซื้อ</div>
        <h2 style="margin:4px 0 0" id="orderModalProductTitle">ชื่อสินค้า</h2>
        <div class="price" id="orderModalProductPrice" style="margin-top:4px">฿0</div>
      </div>
      <button class="modal-close" onclick="closeModal('orderConfirmModal')">✕</button>
    </div>
    <form id="confirmOrderForm">
      <div class="field">
        <label>วิธีรับสินค้า *</label>
        <select id="orderDeliveryMethod" onchange="toggleShippingAddressField()">
          <option value="จัดส่งพัสดุ">จัดส่งพัสดุถึงบ้าน</option>
          <option value="รับที่หน้าร้าน">รับสินค้าด้วยตนเองที่หน้าร้าน</option>
        </select>
      </div>
      <div class="field" id="orderAddressWrap" style="margin-top:12px">
        <label>ชื่อผู้รับ เบอร์โทร และที่อยู่จัดส่ง *</label>
        <textarea id="orderShippingAddress" required style="min-height:85px" placeholder="ระบุชื่อ-นามสกุล เบอร์โทรศัพท์ และที่อยู่จัดส่งให้ครบถ้วน"></textarea>
      </div>
      <div class="notice">
        หลังกดยืนยันคำสั่งซื้อ ระบบจะเปิดห้องแชทกับทางร้านพร้อมแจ้งเลขบัญชีสำหรับโอนเงิน และคุณสามารถแนบสลิปโอนเงินในแชทได้ทันที
      </div>
      <div class="form-actions">
        <button class="btn" type="submit" id="submitOrderBtn">ยืนยันสั่งซื้อสินค้า</button>
        <button class="btn outline" type="button" onclick="closeModal('orderConfirmModal')">ยกเลิก</button>
      </div>
    </form>
  </div>
</div>

<!-- Modal แก้ไขสินค้า (เฉพาะเจ้าของร้าน) -->
<div class="modal-backdrop" id="editListingModal" onclick="if(event.target===this)closeModal('editListingModal')">
  <div class="modal-card">
    <div class="modal-top">
      <div>
        <div class="eyebrow">จัดการสินค้าหน้าร้าน</div>
        <h2 style="margin:4px 0 0">แก้ไขรายละเอียดสินค้า</h2>
      </div>
      <button class="modal-close" onclick="closeModal('editListingModal')">✕</button>
    </div>
    <form id="editListingForm">
      <input type="hidden" id="editListingId">
      <div class="form-grid">
        <div class="field"><label>ชื่อสินค้า *</label><input required id="editPName"></div>
        <div class="field"><label>หมวดหมู่ *</label>
          <select id="editPCategory" required>
            <option>เครื่องเสียงและลำโพง</option>
            <option>แอมป์และมิกเซอร์</option>
            <option>อุปกรณ์อิเล็กทรอนิกส์</option>
            <option>งานซ่อมและบริการ</option>
          </select>
        </div>
        <div class="field"><label>ราคา (บาท) *</label><input id="editPPrice" required type="number" min="1"></div>
        <div class="field"><label>สภาพ / การรับประกัน</label><input id="editPCondition"></div>
        <div class="field"><label>การจัดส่ง</label><input id="editPLocation"></div>
        <div class="field"><label>สถานะสินค้า</label>
          <select id="editPStatus">
            <option value="available">พร้อมจำหน่าย (แสดงหน้าร้าน)</option>
            <option value="claimed">สินค้าหมด / ปิดการขาย</option>
          </select>
        </div>
        <div class="field full"><label>รายละเอียดสินค้า</label><textarea id="editPDesc"></textarea></div>
      </div>
      <div class="form-actions">
        <button class="btn" type="submit" id="editListingSaveBtn">บันทึกการแก้ไข</button>
        <button class="btn outline" type="button" onclick="closeModal('editListingModal')">ยกเลิก</button>
      </div>
    </form>
  </div>
</div>

<!-- Modal ทักแชทเริ่มต้น -->
<div class="modal-backdrop" id="chatModal" onclick="if(event.target===this)closeModal('chatModal')">
  <div class="modal-card">
    <div class="modal-top">
      <div>
        <div class="eyebrow">สอบถามร้าน Orelectronic sound &amp; service</div>
        <h2 style="margin:4px 0 0" id="chatProductTitle">ชื่อสินค้า</h2>
      </div>
      <button class="modal-close" onclick="closeModal('chatModal')">✕</button>
    </div>
    <form id="chatForm">
      <div class="field">
        <label>พิมพ์ข้อความสอบถามทางร้าน *</label>
        <textarea id="chatMessageInput" required style="min-height:95px" placeholder="เช่น สอบถามสินค้าชิ้นนี้มีของพร้อมส่งไหมครับ / ขอรายละเอียดเพิ่มเติม"></textarea>
      </div>
      <div class="form-actions">
        <button class="btn" type="submit" id="chatSendBtn">ส่งข้อความหาร้าน</button>
        <button class="btn outline" type="button" onclick="closeModal('chatModal')">ปิด</button>
      </div>
    </form>
  </div>
</div>

<!-- Modal ตั้งรหัสผ่านใหม่ -->
<div class="modal-backdrop" id="resetPasswordModal" onclick="if(event.target===this)closeModal('resetPasswordModal')">
  <div class="modal-card" style="max-width:460px">
    <div class="modal-top">
      <div>
        <div class="eyebrow">กู้คืนบัญชี</div>
        <h2 style="margin:4px 0 0">ตั้งรหัสผ่านใหม่</h2>
      </div>
      <button class="modal-close" onclick="closeModal('resetPasswordModal')">✕</button>
    </div>
    <form id="resetPasswordForm">
      <div class="field"><label>รหัสผ่านใหม่ *</label><input id="newPasswordInput" type="password" required minlength="6"></div>
      <div class="field" style="margin-top:12px"><label>ยืนยันรหัสผ่านใหม่ *</label><input id="confirmPasswordInput" type="password" required minlength="6"></div>
      <div class="form-actions">
        <button class="btn" type="submit" id="resetPasswordSubmitBtn">บันทึกรหัสผ่านใหม่</button>
      </div>
    </form>
  </div>
</div>

<!-- Lightbox ดูภาพเต็มจอ -->
<div class="lightbox-backdrop" id="imageLightbox" onclick="if(event.target===this)closeImageLightbox()">
  <button type="button" class="lightbox-close" onclick="closeImageLightbox()">✕</button>
  <img id="lightboxImg" class="lightbox-img" src="" alt="ภาพเต็มขนาด" onclick="closeImageLightbox()">
  <div id="lightboxCaption" class="lightbox-caption">แตะที่ภาพหรือกด ✕ เพื่อปิด</div>
</div>

<!-- Mobile Tabbar -->
<div class="tabbar" role="navigation">
  <button type="button" data-page="home" class="active" onclick="showPage('home')"><span class="ti">🏠</span><span>หน้าแรก</span></button>
  <button type="button" data-page="market" onclick="showPage('market')"><span class="ti">🔊</span><span>สินค้า</span></button>
  <button type="button" data-page="service" onclick="showPage('service')"><span class="ti">🛠️</span><span>งานซ่อม</span></button>
  <button type="button" data-page="inbox" onclick="showPage('inbox')"><span class="ti">💬</span><span>แชทร้าน</span><span class="tb-badge" id="tabInboxBadge">0</span></button>
  <button type="button" id="tabMenu" onclick="openModal('menuSheet')"><span class="ti">☰</span><span>เมนู</span></button>
</div>

<div class="modal-backdrop" id="menuSheet" onclick="if(event.target===this)closeModal('menuSheet')">
  <div class="modal-card">
    <div class="modal-top">
      <div><div class="eyebrow">เมนูร้านค้า</div><h2 style="margin:4px 0 0;font-size:20px" id="menuSheetUser">Orelectronic</h2></div>
      <button class="modal-close" onclick="closeModal('menuSheet')">✕</button>
    </div>
    <div class="menu-list">
      <button type="button" id="menuAccountBtn" onclick="menuGo(currentUser?'profile':'login')"><span>👤</span><b>เข้าสู่ระบบ / สมัครสมาชิก</b></button>
      <button type="button" id="menuMobileAdminPostBtn" style="display:none" onclick="menuGo('post')"><span>➕</span><b>เพิ่มสินค้าลงร้าน (แอดมิน)</b></button>
      <button type="button" onclick="menuGo('contact')"><span>📞</span>ติดต่อร้าน &amp; เลขบัญชีโอนเงิน</button>
      <button type="button" id="menuLogoutBtn" class="danger" style="display:none" onclick="closeModal('menuSheet');logoutUser()"><span>🚪</span>ออกจากระบบ</button>
    </div>
  </div>
</div>

<div class="toast" id="toast"></div>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
// =========================================================================
// 1. ตั้งค่าการเชื่อมต่อ SUPABASE ตัวใหม่ (เชื่อมต่อเรียบร้อยแล้ว)
// =========================================================================
const SUPABASE_URL = 'https://oonixjbmxjmmtygbctct.supabase.co';
const SUPABASE_PUBLISHABLE_KEY = 'sb_publishable_RQpcyx8P4eI4DVSpLAcFbw_hhJBJh57';
const STORAGE_BUCKET = 'store-media';

// =========================================================================
// 2. ข้อมูลร้านค้า (แก้ไขรายละเอียดร้าน / โลโก้ / อีเมลแอดมิน ได้ตรงนี้)
// =========================================================================
const STORE_CONFIG = {
  name: 'Orelectronic sound & service',
  logoFile: 'logo.webp', // ชื่อไฟล์รูปโลโก้ที่อัปขึ้น GitHub
  adminEmails: ['admin@orelectronic.com'], // ใส่อีเมลเจ้าของร้าน (หรือตั้ง is_admin = true ในตาราง profiles)
  phone: '08X-XXX-XXXX',
  lineId: '@orelectronic',
  address: 'อ.มวกเหล็ก จ.สระบุรี',
  bankName: 'ธนาคารกสิกรไทย',
  bankAccount: 'XXX-X-XXXXX-X',
  bankOwner: 'ร้าน อ อิเล็กทรอนิกส์ (Orelectronic)'
};

const sb = (window.supabase && SUPABASE_URL.startsWith('http') && SUPABASE_PUBLISHABLE_KEY.startsWith('sb_publishable_'))
  ? window.supabase.createClient(SUPABASE_URL, SUPABASE_PUBLISHABLE_KEY, {
      auth: { storage: window.localStorage, persistSession: true, autoRefreshToken: true, detectSessionInUrl: true }
    })
  : null;

let currentUser = null;
let currentProfile = null;
let products = [];
let ordersList = [];
let reviewsList = [];
let profilesMap = new Map();
let activeFilter = 'ทั้งหมด';
let activeDetailProduct = null;
let activeOrderProduct = null;
let activeChatProduct = null;
let inboxConversations = [];
let selectedInboxConvId = null;
let pendingProductImageDataUrl = '';
let pendingRegAvatarDataUrl = '';
let pendingProfAvatarDataUrl = null;
let pendingInboxAttachDataUrl = '';
let activeProfileSection = 'ข้อมูลส่วนตัว';

function esc(s){ return String(s ?? '').replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c])); }
function toast(msg){ const t = document.getElementById('toast'); t.textContent = msg; t.style.display = 'block'; clearTimeout(window.toastTimer); window.toastTimer = setTimeout(() => t.style.display = 'none', 3600); }

function isStoreAdmin(){
  if(!currentUser) return false;
  if(currentProfile?.is_admin === true) return true;
  const email = String(currentUser.email || '').toLowerCase().trim();
  return STORE_CONFIG.adminEmails.map(e => e.toLowerCase().trim()).includes(email);
}

function applyStoreConfigUI(){
  const hLogo = document.getElementById('headerLogoImg');
  const heroLogo = document.getElementById('heroLogoImg');
  if(hLogo) hLogo.src = STORE_CONFIG.logoFile;
  if(heroLogo) heroLogo.src = STORE_CONFIG.logoFile;

  const mapText = {
    storePhoneDisplay: STORE_CONFIG.phone,
    storeLineDisplay: STORE_CONFIG.lineId,
    storeAddressDisplay: STORE_CONFIG.address,
    storeBankName: STORE_CONFIG.bankName,
    storeBankAcc: STORE_CONFIG.bankAccount,
    storeBankOwner: STORE_CONFIG.bankOwner
  };
  Object.entries(mapText).forEach(([id, val]) => {
    const el = document.getElementById(id);
    if(el) el.textContent = val;
  });
}

function updateAdminVisibility(){
  const admin = isStoreAdmin();
  const navPost = document.getElementById('navPostBtn');
  const heroPost = document.getElementById('heroAdminPostBtn');
  const mobilePost = document.getElementById('menuMobileAdminPostBtn');
  const menuAdminList = document.getElementById('menuAdminListingsBtn');
  const statListings = document.getElementById('statCardListings');
  const bankBtn = document.getElementById('sendBankInfoBtn');

  if(navPost) navPost.style.display = admin ? 'inline-flex' : 'none';
  if(heroPost) heroPost.style.display = admin ? 'inline-block' : 'none';
  if(mobilePost) mobilePost.style.display = admin ? 'flex' : 'none';
  if(menuAdminList) menuAdminList.style.display = admin ? 'block' : 'none';
  if(statListings) statListings.style.display = admin ? 'block' : 'none';
  if(bankBtn) bankBtn.style.display = (admin && selectedInboxConvId) ? 'inline-flex' : 'none';
}

function openModal(id){ document.getElementById(id)?.classList.add('open'); document.body.style.overflow = 'hidden'; }
function closeModal(id){ document.getElementById(id)?.classList.remove('open'); if(!document.querySelector('.modal-backdrop.open')) document.body.style.overflow = ''; }
function openImageLightbox(src, title = ''){
  if(!src) return;
  document.getElementById('lightboxImg').src = src;
  document.getElementById('lightboxCaption').textContent = (title ? title + ' • ' : '') + 'แตะที่ภาพหรือกด ✕ เพื่อปิด';
  document.getElementById('imageLightbox').classList.add('open');
}
function closeImageLightbox(){ document.getElementById('imageLightbox').classList.remove('open'); }

const isMobileView = () => window.matchMedia('(max-width:768px)').matches;
function menuGo(id){ closeModal('menuSheet'); showPage(id); }

function mapCategoryEmoji(cat){
  if(cat === 'เครื่องเสียงและลำโพง') return '🔊';
  if(cat === 'แอมป์และมิกเซอร์') return '🎛️';
  if(cat === 'งานซ่อมและบริการ') return '🛠️';
  return '🔌';
}

function isListingClosed(row){
  const st = String(row.status || '').toLowerCase();
  return st === 'claimed' || st === 'sold' || st === 'ปิดการขาย';
}

function normalizeListingRow(row){
  const category = row.category || 'เครื่องเสียงและลำโพง';
  return {
    id: row.id,
    seller_id: row.seller_id || null,
    name: row.title || row.name || 'สินค้า Orelectronic',
    category,
    price: Number(row.price ?? 0),
    condition: row.condition || 'สินค้ามือหนึ่ง',
    location: row.location || 'จัดส่งทั่วประเทศ / รับหน้าร้าน',
    seller: row.seller_name || STORE_CONFIG.name,
    desc: row.description || '',
    imageUrl: row.image_url || '',
    status: row.status || 'available',
    emoji: mapCategoryEmoji(category)
  };
}

function renderProductMedia(p){
  if(p.imageUrl && String(p.imageUrl).trim()) return `<img src="${esc(p.imageUrl)}" alt="${esc(p.name)}">`;
  return esc(p.emoji || '🔊');
}

function renderDetailMedia(p){
  if(p.imageUrl && String(p.imageUrl).trim()){
    return `<img src="${esc(p.imageUrl)}" alt="${esc(p.name)}" onclick="openImageLightbox(this.src, this.alt)"><span class="detail-hero-hint">แตะรูปเพื่อขยายเต็มจอ</span>`;
  }
  return esc(p.emoji || '🔊');
}

function card(p){
  const admin = isStoreAdmin();
  const actionBtn = admin
    ? `<button class="small-btn" onclick="openEditListingModal('${esc(p.id)}')">✏️ แก้ไข</button>`
    : `<button class="btn sm" onclick="openOrderModal('${esc(p.id)}')">สั่งซื้อ</button>`;
  return `<article class="product">
    <div class="product-img" onclick="showProduct('${esc(p.id)}')" style="cursor:pointer">
      <span class="tag">${esc(p.condition)}</span>
      ${renderProductMedia(p)}
    </div>
    <div class="product-body">
      <div class="product-title">${esc(p.name)}</div>
      <div class="price">฿${Number(p.price).toLocaleString('th-TH')}</div>
      <div class="meta">หมวด: ${esc(p.category)}<br>📦 ${esc(p.location)}</div>
      <div class="product-bottom">
        <button class="small-btn" onclick="showProduct('${esc(p.id)}')">รายละเอียด</button>
        ${actionBtn}
      </div>
    </div>
  </article>`;
}

function renderProducts(){
  const q = (document.getElementById('searchInput')?.value || '').toLowerCase();
  const available = products.filter(p => !isListingClosed(p));
  const list = available.filter(p =>
    (activeFilter === 'ทั้งหมด' || p.category === activeFilter) &&
    (`${p.name} ${p.category} ${p.desc || ''}`).toLowerCase().includes(q)
  );
  document.getElementById('productGrid').innerHTML = list.length ? list.slice(0, 8).map(card).join('') : '<div class="empty">ยังไม่มีสินค้าในหมวดนี้</div>';
}

function renderMarket(){
  const q = (document.getElementById('marketSearch')?.value || '').toLowerCase();
  const available = products.filter(p => !isListingClosed(p));
  const list = available.filter(p => (`${p.name} ${p.category} ${p.desc || ''}`).toLowerCase().includes(q));
  document.getElementById('marketGrid').innerHTML = list.length ? list.map(card).join('') : '<div class="empty">ไม่พบสินค้าที่ค้นหา</div>';
}

function setFilter(f, el){ activeFilter = f; document.querySelectorAll('.filter').forEach(b => b.classList.toggle('active', b === el)); renderProducts(); }
function setCategory(c){ activeFilter = c; document.querySelectorAll('.filter').forEach(b => b.classList.toggle('active', b.dataset.filter === c)); renderProducts(); document.getElementById('productGrid').scrollIntoView({behavior:'smooth'}); }

function showPage(id){
  if(id === 'post' && !isStoreAdmin()){
    toast('เมนูนี้สงวนสิทธิ์เฉพาะเจ้าของร้าน Orelectronic เท่านั้น');
    return;
  }
  document.querySelectorAll('.page').forEach(p => p.classList.toggle('active', p.id === id));
  document.querySelectorAll('nav button, .tabbar [data-page]').forEach(b => b.classList.toggle('active', b.dataset.page === id));
  closeModal('menuSheet');
  if(id === 'market') renderMarket();
  if(id === 'inbox') loadInboxConversations();
  if(id === 'profile'){ syncProfileForm(); fetchOrdersAndReviews().then(() => renderProfileSubSection()); }
  window.scrollTo({top:0, behavior:'smooth'});
}
document.querySelectorAll('nav button').forEach(b => b.addEventListener('click', () => showPage(b.dataset.page)));

function readImageAsCompressedDataUrl(file, maxWidth = 1280, quality = 0.85){
  return new Promise((resolve, reject) => {
    const reader = new FileReader();
    reader.onload = () => {
      const img = new Image();
      img.onload = () => {
        const scale = img.width > maxWidth ? (maxWidth / img.width) : 1;
        const canvas = document.createElement('canvas');
        canvas.width = Math.max(1, Math.round(img.width * scale));
        canvas.height = Math.max(1, Math.round(img.height * scale));
        canvas.getContext('2d').drawImage(img, 0, 0, canvas.width, canvas.height);
        resolve(canvas.toDataURL('image/jpeg', quality));
      };
      img.onerror = reject;
      img.src = reader.result;
    };
    reader.onerror = reject;
    reader.readAsDataURL(file);
  });
}

async function uploadMediaAsset(file, folder, fallbackDataUrl){
  if(!sb || !currentUser || !file) return fallbackDataUrl || '';
  const ext = (file.name.split('.').pop() || 'jpg').toLowerCase().replace(/[^a-z0-9]/g, '') || 'jpg';
  const path = `${folder}/${currentUser.id}/${Date.now()}_${Math.random().toString(36).slice(2,7)}.${ext}`;
  try {
    const { error } = await sb.storage.from(STORAGE_BUCKET).upload(path, file, { upsert: true });
    if(error) throw error;
    const { data } = sb.storage.from(STORAGE_BUCKET).getPublicUrl(path);
    return data?.publicUrl || fallbackDataUrl || '';
  } catch {
    return fallbackDataUrl || '';
  }
}

function handleProductImageChange(input){
  const file = input.files?.[0];
  if(!file) return resetProductImagePreview();
  readImageAsCompressedDataUrl(file).then(url => {
    pendingProductImageDataUrl = url;
    document.getElementById('pImagePreviewImg').src = url;
    document.getElementById('pImageFileName').textContent = file.name;
    document.getElementById('pImagePreviewBox').classList.add('show');
  });
}
function clearProductImage(){ pendingProductImageDataUrl = ''; document.getElementById('pImageFile').value = ''; resetProductImagePreview(); }
function resetProductImagePreview(){ pendingProductImageDataUrl = ''; document.getElementById('pImagePreviewBox')?.classList.remove('show'); }

function handleAvatarInputChange(input, boxId, imgId, labelId){
  const file = input.files?.[0];
  if(!file) return;
  readImageAsCompressedDataUrl(file, 360).then(url => {
    if(input.id === 'regAvatarFile') pendingRegAvatarDataUrl = url;
    if(input.id === 'profAvatarFile') pendingProfAvatarDataUrl = url;
    document.getElementById(imgId).src = url;
    document.getElementById(labelId).textContent = file.name;
    document.getElementById(boxId).classList.add('show');
  });
}
function clearAvatarInput(inputId, boxId, imgId){
  if(inputId === 'regAvatarFile') pendingRegAvatarDataUrl = '';
  document.getElementById(inputId).value = '';
  document.getElementById(boxId).classList.remove('show');
}

async function fetchListings(){
  if(!sb){ renderProducts(); renderMarket(); return; }
  const { data, error } = await sb.from('listings').select('*').order('id', { ascending: false });
  if(error) return toast('ดึงรายการสินค้าไม่สำเร็จ: ' + error.message);
  products = (data || []).map(normalizeListingRow);
  renderProducts();
  renderMarket();
  updateProfileStats();
}

async function fetchOrdersAndReviews(){
  if(!sb) return;
  const { data: revData } = await sb.from('reviews').select('*').order('created_at', { ascending: false });
  reviewsList = revData || [];

  if(currentUser){
    let query = sb.from('orders').select('*').order('created_at', { ascending: false });
    if(!isStoreAdmin()){
      query = query.eq('buyer_id', currentUser.id);
    }
    const { data: ordData } = await query;
    ordersList = ordData || [];
  } else {
    ordersList = [];
  }
  updateProfileStats();
}

function updateProfileStats(){
  const activeCount = products.filter(p => !isListingClosed(p)).length;
  if(document.getElementById('statListingsCount')) document.getElementById('statListingsCount').textContent = String(activeCount);
  if(document.getElementById('statOrdersCount')) document.getElementById('statOrdersCount').textContent = String(ordersList.length);
  if(document.getElementById('statRatingCountLabel')) document.getElementById('statRatingCountLabel').textContent = `คะแนนรีวิวร้าน (${reviewsList.length})`;
  if(document.getElementById('statRatingAvg')){
    document.getElementById('statRatingAvg').textContent = reviewsList.length
      ? (reviewsList.reduce((s, r) => s + Number(r.rating || 5), 0) / reviewsList.length).toFixed(1) + ' ★'
      : '—';
  }
}

function showProduct(id){
  const p = products.find(x => String(x.id) === String(id));
  if(!p) return;
  activeDetailProduct = p;
  const closed = isListingClosed(p);
  const admin = isStoreAdmin();

  document.getElementById('detailCategory').textContent = p.category + (closed ? ' • สินค้าหมด' : '');
  document.getElementById('detailTitle').textContent = p.name;
  document.getElementById('detailHero').innerHTML = renderDetailMedia(p);
  document.getElementById('detailPrice').textContent = closed ? 'สินค้าหมด / ปิดการขาย' : '฿' + Number(p.price).toLocaleString('th-TH');
  document.getElementById('detailCondition').textContent = p.condition;
  document.getElementById('detailLocation').textContent = p.location;
  document.getElementById('detailSeller').textContent = STORE_CONFIG.name;
  document.getElementById('detailDesc').textContent = p.desc || 'สอบถามรายละเอียดเพิ่มเติมกับทางร้านได้โดยตรง';

  const buyBtn = document.getElementById('detailBuyBtn');
  const chatBtn = document.getElementById('detailChatBtn');
  if(admin){
    buyBtn.style.display = 'inline-block';
    buyBtn.textContent = '✏️ แก้ไขสินค้านี้';
    buyBtn.onclick = () => { closeModal('detailModal'); openEditListingModal(p.id); };
    chatBtn.textContent = '💬 เปิดกล่องข้อความลูกค้า';
    chatBtn.onclick = () => { closeModal('detailModal'); showPage('inbox'); };
  } else if(closed){
    buyBtn.style.display = 'none';
    chatBtn.textContent = '💬 สอบถามสินค้าล็อตถัดไป';
    chatBtn.onclick = () => { closeModal('detailModal'); openChatModal(p.id); };
  } else {
    buyBtn.style.display = 'inline-block';
    buyBtn.textContent = '🛒 สั่งซื้อสินค้านี้';
    buyBtn.onclick = () => { closeModal('detailModal'); openOrderModal(p.id); };
    chatBtn.textContent = '💬 ทักแชทสอบถามร้าน';
    chatBtn.onclick = () => { closeModal('detailModal'); openChatModal(p.id); };
  }

  renderDetailReviews(p);
  openModal('detailModal');
}

function openOrderModal(productId){
  const p = products.find(x => String(x.id) === String(productId));
  if(!p) return;
  if(!currentUser){
    toast('กรุณาเข้าสู่ระบบก่อนสั่งซื้อสินค้า');
    showPage('login');
    return;
  }
  if(isStoreAdmin()){
    toast('บัญชีเจ้าของร้านไม่สามารถกดสั่งซื้อสินค้าของร้านเองได้');
    return;
  }
  activeOrderProduct = p;
  document.getElementById('orderModalProductTitle').textContent = p.name;
  document.getElementById('orderModalProductPrice').textContent = '฿' + Number(p.price).toLocaleString('th-TH');
  const savedAddr = [getDisplayName(), currentProfile?.phone || '', currentProfile?.district || ''].filter(Boolean).join(' • ');
  document.getElementById('orderShippingAddress').value = savedAddr;
  openModal('orderConfirmModal');
}

function toggleShippingAddressField(){
  const method = document.getElementById('orderDeliveryMethod').value;
  const addrInput = document.getElementById('orderShippingAddress');
  addrInput.placeholder = method === 'รับที่หน้าร้าน'
    ? 'ระบุชื่อ-นามสกุล เบอร์โทร และวันเวลาที่สะดวกรับที่หน้าร้าน'
    : 'ระบุชื่อ-นามสกุล เบอร์โทรศัพท์ และที่อยู่จัดส่งให้ครบถ้วน';
}

document.getElementById('confirmOrderForm').addEventListener('submit', async e => {
  e.preventDefault();
  if(!sb || !currentUser || !activeOrderProduct) return;
  const btn = document.getElementById('submitOrderBtn');
  btn.disabled = true;

  const p = activeOrderProduct;
  const method = document.getElementById('orderDeliveryMethod').value;
  const addr = document.getElementById('orderShippingAddress').value.trim();
  const buyerName = getDisplayName();

  try {
    let storeOwnerId = p.seller_id;
    if(!storeOwnerId){
      const { data: adminRow } = await sb.from('profiles').select('id').eq('is_admin', true).limit(1).maybeSingle();
      storeOwnerId = adminRow?.id || null;
    }

    const { error: ordErr } = await sb.from('orders').insert({
      listing_id: String(p.id),
      listing_title: p.name,
      price: Number(p.price),
      buyer_id: currentUser.id,
      buyer_name: buyerName,
      seller_id: storeOwnerId,
      seller_name: STORE_CONFIG.name,
      shipping_address: `[${method}] ${addr}`,
      status: 'รอร้านค้ายืนยัน / รอแจ้งโอน'
    });
    if(ordErr) throw ordErr;

    let convId = null;
    if(storeOwnerId){
      const { data: exConv } = await sb.from('conversations').select('id').eq('listing_id', p.id).eq('buyer_id', currentUser.id).limit(1).maybeSingle();
      if(exConv?.id) convId = exConv.id;
      else {
        const { data: newConv } = await sb.from('conversations').insert({
          listing_id: p.id, buyer_id: currentUser.id, seller_id: storeOwnerId
        }).select('id').single();
        convId = newConv?.id;
      }
      if(convId){
        const orderMsg = `🛒 คำสั่งซื้อใหม่จากคุณ ${buyerName}\nสินค้า: ${p.name} (฿${Number(p.price).toLocaleString('th-TH')})\nวิธีรับสินค้า: ${method}\nข้อมูลจัดส่ง: ${addr}\n\n🏦 โอนชำระเงินได้ที่: ${STORE_CONFIG.bankName} เลขบัญชี ${STORE_CONFIG.bankAccount} (${STORE_CONFIG.bankOwner}) แล้วส่งสลิปในแชทนี้ได้เลยครับ`;
        await sb.from('messages').insert({ conversation_id: convId, sender_id: currentUser.id, body: orderMsg, content: orderMsg });
      }
    }

    closeModal('orderConfirmModal');
    await fetchOrdersAndReviews();
    toast('สั่งซื้อสำเร็จ! ส่งรายละเอียดเข้าห้องแชทกับทางร้านเรียบร้อยแล้ว');
    if(convId){
      showPage('inbox');
      await loadInboxConversations();
      await selectInboxConversation(convId);
    }
  } catch (err) {
    toast('สั่งซื้อไม่สำเร็จ: ' + (err.message || err));
  } finally {
    btn.disabled = false;
  }
});

document.getElementById('postForm').addEventListener('submit', async e => {
  e.preventDefault();
  if(!sb || !currentUser || !isStoreAdmin()) return toast('เฉพาะเจ้าของร้านเท่านั้นที่ลงสินค้าได้');
  const btn = document.getElementById('postSubmitBtn');
  btn.disabled = true;

  const imageFile = document.getElementById('pImageFile')?.files?.[0] || null;
  let imageUrl = '';
  if(imageFile) imageUrl = await uploadMediaAsset(imageFile, 'listings', pendingProductImageDataUrl);

  try {
    const { error } = await sb.from('listings').insert({
      seller_id: currentUser.id,
      title: document.getElementById('pName').value.trim(),
      category: document.getElementById('pCategory').value,
      price: Math.max(1, Number(document.getElementById('pPrice').value || 0)),
      condition: document.getElementById('pCondition').value,
      location: document.getElementById('pLocation').value.trim(),
      seller_name: document.getElementById('pSeller').value.trim() || STORE_CONFIG.name,
      description: document.getElementById('pDesc').value.trim(),
      image_url: imageUrl,
      status: 'available'
    });
    if(error) throw error;
    e.target.reset();
    resetProductImagePreview();
    await fetchListings();
    toast('เพิ่มสินค้าขึ้นหน้าร้านเรียบร้อยแล้ว');
    showPage('market');
  } catch (err) {
    toast('ลงสินค้าไม่สำเร็จ: ' + (err.message || err));
  } finally {
    btn.disabled = false;
  }
});

function openEditListingModal(id){
  if(!isStoreAdmin()) return;
  const item = products.find(p => String(p.id) === String(id));
  if(!item) return;
  document.getElementById('editListingId').value = item.id;
  document.getElementById('editPName').value = item.name;
  document.getElementById('editPCategory').value = item.category;
  document.getElementById('editPPrice').value = item.price;
  document.getElementById('editPCondition').value = item.condition;
  document.getElementById('editPLocation').value = item.location;
  document.getElementById('editPStatus').value = isListingClosed(item) ? 'claimed' : 'available';
  document.getElementById('editPDesc').value = item.desc;
  openModal('editListingModal');
}

document.getElementById('editListingForm').addEventListener('submit', async e => {
  e.preventDefault();
  if(!sb || !isStoreAdmin()) return;
  const id = document.getElementById('editListingId').value;
  try {
    const { error } = await sb.from('listings').update({
      title: document.getElementById('editPName').value.trim(),
      category: document.getElementById('editPCategory').value,
      price: Math.max(1, Number(document.getElementById('editPPrice').value || 0)),
      condition: document.getElementById('editPCondition').value,
      location: document.getElementById('editPLocation').value.trim(),
      status: document.getElementById('editPStatus').value,
      description: document.getElementById('editPDesc').value.trim()
    }).eq('id', id);
    if(error) throw error;
    closeModal('editListingModal');
    await fetchListings();
    renderProfileSubSection();
    toast('อัปเดตข้อมูลสินค้าเรียบร้อยแล้ว');
  } catch (err) {
    toast('แก้ไขไม่สำเร็จ: ' + (err.message || err));
  }
});

async function deleteMyListing(id){
  if(!sb || !isStoreAdmin()) return;
  if(!confirm('ต้องการลบสินค้ารายการนี้ออกจากร้านใช่หรือไม่?')) return;
  const { error } = await sb.from('listings').delete().eq('id', id);
  if(error) return toast('ลบไม่สำเร็จ: ' + error.message);
  await fetchListings();
  renderProfileSubSection();
  toast('ลบสินค้าเรียบร้อยแล้ว');
}

function isOrderConfirmed(o){ return String(o.status || '').includes('ยืนยัน'); }

function renderDetailReviews(p){
  const listEl = document.getElementById('detailReviewList');
  const sumEl = document.getElementById('detailRatingSummary');
  const formEl = document.getElementById('productReviewForm');
  const noticeEl = document.getElementById('reviewEligibilityNotice');

  const pReviews = reviewsList.filter(r => String(r.listing_id) === String(p.id));
  if(sumEl){
    sumEl.textContent = pReviews.length
      ? (pReviews.reduce((s, r) => s + Number(r.rating || 5), 0) / pReviews.length).toFixed(1) + ` ★ (${pReviews.length} รีวิว)`
      : 'ยังไม่มีรีวิว';
  }
  listEl.innerHTML = pReviews.length
    ? pReviews.map(r => `<div class="review-item"><div class="review-top"><span>${esc(r.reviewer_name || 'ลูกค้า')}</span><span class="stars">${'★'.repeat(r.rating)} (${r.rating}/5)</span></div><div style="margin-top:6px;font-size:13px">${esc(r.comment)}</div></div>`).join('')
    : '<div class="sub-card-meta">ยังไม่มีรีวิวสำหรับสินค้านี้</div>';

  const canReview = currentUser && !isStoreAdmin() &&
    ordersList.some(o => String(o.buyer_id) === String(currentUser.id) && String(o.listing_id) === String(p.id) && isOrderConfirmed(o)) &&
    !reviewsList.some(r => String(r.reviewer_id) === String(currentUser.id) && String(r.listing_id) === String(p.id));

  formEl.style.display = canReview ? 'block' : 'none';
  noticeEl.style.display = (!canReview && !isStoreAdmin()) ? 'block' : 'none';
  if(!canReview && !isStoreAdmin()){
    noticeEl.textContent = 'ลูกค้าที่สั่งซื้อและได้รับการยืนยันจัดส่งจากทางร้านแล้ว สามารถเขียนรีวิวสินค้าได้ตรงนี้ครับ';
  }
}

document.getElementById('productReviewForm').addEventListener('submit', async e => {
  e.preventDefault();
  if(!sb || !currentUser || !activeDetailProduct) return;
  const { error } = await sb.from('reviews').insert({
    listing_id: String(activeDetailProduct.id),
    seller_id: activeDetailProduct.seller_id,
    seller_name: STORE_CONFIG.name,
    reviewer_id: currentUser.id,
    reviewer_name: getDisplayName(),
    rating: Number(document.getElementById('reviewRatingInput').value || 5),
    comment: document.getElementById('reviewCommentInput').value.trim()
  });
  if(error) return toast('ส่งรีวิวไม่สำเร็จ: ' + error.message);
  e.target.reset();
  await fetchOrdersAndReviews();
  renderDetailReviews(activeDetailProduct);
  toast('ขอบคุณสำหรับรีวิวสินค้าครับ!');
});

async function openChatModal(productId){
  const p = products.find(x => String(x.id) === String(productId));
  if(!p) return;
  if(!currentUser){ toast('กรุณาเข้าสู่ระบบก่อนทักแชทกับร้าน'); showPage('login'); return; }
  activeChatProduct = p;
  document.getElementById('chatProductTitle').textContent = 'สอบถามสินค้า: ' + p.name;
  document.getElementById('chatMessageInput').value = '';
  openModal('chatModal');
}

document.getElementById('chatForm').addEventListener('submit', async e => {
  e.preventDefault();
  if(!sb || !currentUser || !activeChatProduct) return;
  const text = document.getElementById('chatMessageInput').value.trim();
  if(!text) return;

  let storeOwnerId = activeChatProduct.seller_id;
  if(!storeOwnerId){
    const { data: adminRow } = await sb.from('profiles').select('id').eq('is_admin', true).limit(1).maybeSingle();
    storeOwnerId = adminRow?.id;
  }
  if(!storeOwnerId) return toast('ยังไม่พบบัญชีเจ้าของร้านในระบบ');

  let convId = null;
  const { data: ex } = await sb.from('conversations').select('id').eq('listing_id', activeChatProduct.id).eq('buyer_id', currentUser.id).limit(1).maybeSingle();
  if(ex?.id) convId = ex.id;
  else {
    const { data: created, error } = await sb.from('conversations').insert({
      listing_id: activeChatProduct.id, buyer_id: currentUser.id, seller_id: storeOwnerId
    }).select('id').single();
    if(error) return toast('สร้างห้องแชทไม่สำเร็จ: ' + error.message);
    convId = created.id;
  }

  await sb.from('messages').insert({ conversation_id: convId, sender_id: currentUser.id, body: text, content: text });
  closeModal('chatModal');
  showPage('inbox');
  await loadInboxConversations();
  await selectInboxConversation(convId);
});

async function sendStoreBankInfoToChat(){
  if(!sb || !selectedInboxConvId) return;
  const text = `🏦 ช่องทางชำระเงินร้าน ${STORE_CONFIG.name}\nธนาคาร: ${STORE_CONFIG.bankName}\nเลขที่บัญชี: ${STORE_CONFIG.bankAccount}\nชื่อบัญชี: ${STORE_CONFIG.bankOwner}\nโอนแล้วรบกวนส่งสลิปในแชทนี้ได้เลยครับ`;
  await sb.from('messages').insert({ conversation_id: selectedInboxConvId, sender_id: currentUser.id, body: text, content: text });
  await loadInboxThread(selectedInboxConvId);
  toast('ส่งข้อมูลเลขบัญชีให้ลูกค้าแล้ว');
}

async function loadInboxConversations(){
  const listEl = document.getElementById('inboxList');
  if(!sb || !currentUser){
    if(listEl) listEl.innerHTML = '<div class="empty">กรุณาเข้าสู่ระบบเพื่อแชทกับทางร้าน</div>';
    return;
  }
  const { data: convs } = await sb.from('conversations').select('*').or(`buyer_id.eq.${currentUser.id},seller_id.eq.${currentUser.id}`);
  const { data: profs } = await sb.from('profiles').select('id, display_name, avatar_url');
  profilesMap = new Map((profs || []).map(p => [String(p.id), p]));

  const mapped = [];
  for(const c of (convs || [])){
    const prod = products.find(p => String(p.id) === String(c.listing_id));
    const amBuyer = String(c.buyer_id) === String(currentUser.id);
    const partnerId = amBuyer ? c.seller_id : c.buyer_id;
    const partnerProf = profilesMap.get(String(partnerId));
    mapped.push({
      ...c,
      listingTitle: prod ? prod.name : 'สอบถามร้านค้า',
      partnerName: amBuyer ? STORE_CONFIG.name : (partnerProf?.display_name || 'ลูกค้า'),
      partnerAvatar: amBuyer ? STORE_CONFIG.logoFile : (partnerProf?.avatar_url || '')
    });
  }
  inboxConversations = mapped;
  listEl.innerHTML = mapped.length
    ? mapped.map(c => `<button class="inbox-item ${String(c.id) === String(selectedInboxConvId) ? 'active' : ''}" onclick="selectInboxConversation('${c.id}')">
        <div class="inbox-item-avatar">${c.partnerAvatar ? `<img src="${esc(c.partnerAvatar)}">` : '🔊'}</div>
        <div class="inbox-item-body">
          <div class="inbox-item-title">${esc(c.listingTitle)}</div>
          <div class="inbox-item-sub">${esc(c.partnerName)}</div>
        </div>
      </button>`).join('')
    : '<div class="empty">ยังไม่มีข้อความสนทนา</div>';

  if(mapped.length && !selectedInboxConvId && !isMobileView()){
    await selectInboxConversation(mapped[0].id);
  }
}

async function selectInboxConversation(convId){
  selectedInboxConvId = convId;
  updateAdminVisibility();
  await loadInboxThread(convId);
  if(isMobileView()) document.querySelector('.inbox-layout')?.classList.add('thread-open');
}

function closeInboxThread(){ document.querySelector('.inbox-layout')?.classList.remove('thread-open'); selectedInboxConvId = null; }

async function loadInboxThread(convId){
  const conv = inboxConversations.find(c => String(c.id) === String(convId));
  const box = document.getElementById('inboxMessagesBox');
  if(!conv || !box) return;
  document.getElementById('inboxThreadTitle').textContent = conv.listingTitle;
  document.getElementById('inboxThreadSub').textContent = 'คู่สนทนา: ' + conv.partnerName;
  document.getElementById('deleteChatHistoryBtn').style.display = 'inline-flex';

  const { data: msgs } = await sb.from('messages').select('*').eq('conversation_id', convId).order('id', { ascending: true });
  box.innerHTML = (msgs || []).length ? (msgs || []).map(m => {
    const mine = String(m.sender_id) === String(currentUser.id);
    const raw = String(m.body || m.content || '');
    const htmlBody = raw.startsWith('[IMG]')
      ? `<img src="${esc(raw.split('\n')[0].slice(5))}" class="chat-img-attach" onclick="openImageLightbox(this.src)"><div>${esc(raw.split('\n').slice(1).join('\n'))}</div>`
      : `<div>${esc(raw)}</div>`;
    return `<div class="chat-msg ${mine ? 'mine' : ''}"><div class="chat-meta">${mine ? 'คุณ' : esc(conv.partnerName)}</div>${htmlBody}</div>`;
  }).join('') : '<div class="empty">เริ่มพิมพ์ข้อความด้านล่างได้เลย</div>';
  box.scrollTop = box.scrollHeight;
}

function handleInboxImageSelect(input){
  const file = input.files?.[0];
  if(!file) return;
  readImageAsCompressedDataUrl(file).then(url => {
    pendingInboxAttachDataUrl = url;
    document.getElementById('inboxAttachImg').src = url;
    document.getElementById('inboxAttachPreview').classList.add('show');
  });
}
function clearInboxAttachment(){ pendingInboxAttachDataUrl = ''; document.getElementById('inboxImageFile').value = ''; document.getElementById('inboxAttachPreview').classList.remove('show'); }

document.getElementById('inboxReplyForm').addEventListener('submit', async e => {
  e.preventDefault();
  if(!sb || !currentUser || !selectedInboxConvId) return;
  const input = document.getElementById('inboxReplyInput');
  const text = input.value.trim();
  const file = document.getElementById('inboxImageFile')?.files?.[0];
  if(!text && !file) return;

  let payload = text;
  if(file){
    const url = await uploadMediaAsset(file, 'chat', pendingInboxAttachDataUrl);
    payload = `[IMG]${url}` + (text ? `\n${text}` : '');
  }
  await sb.from('messages').insert({ conversation_id: selectedInboxConvId, sender_id: currentUser.id, body: payload, content: payload });
  input.value = '';
  clearInboxAttachment();
  await loadInboxThread(selectedInboxConvId);
});

async function deleteCurrentConversationHistory(){
  if(!selectedInboxConvId || !confirm('ต้องการลบข้อความในห้องสนทนานี้ใช่หรือไม่?')) return;
  await sb.from('messages').delete().eq('conversation_id', selectedInboxConvId);
  await loadInboxThread(selectedInboxConvId);
  toast('ล้างข้อความเรียบร้อยแล้ว');
}

function getDisplayName(){
  return currentProfile?.display_name || currentUser?.user_metadata?.display_name || currentUser?.email?.split('@')[0] || 'สมาชิก';
}

function renderAuthHeader(){
  const box = document.getElementById('authHeaderArea');
  updateAdminVisibility();
  if(currentUser){
    const badge = isStoreAdmin() ? '<span class="admin-pill">เจ้าของร้าน</span>' : '';
    box.innerHTML = `<button class="user-chip" onclick="showPage('profile')"><span class="user-chip-avatar">👤</span><span>${esc(getDisplayName())}</span>${badge}</button><button class="btn sm outline" onclick="logoutUser()">ออก</button>`;
  } else {
    box.innerHTML = `<button class="btn" onclick="showPage('login')">เข้าสู่ระบบ</button>`;
  }
}

function syncProfileForm(){
  if(!currentUser) return;
  document.getElementById('profileSidebarName').textContent = getDisplayName();
  document.getElementById('profileSidebarSub').textContent = (isStoreAdmin() ? 'บัญชีเจ้าของร้าน • ' : 'ลูกค้าสมาชิก • ') + (currentUser.email || '');
  document.getElementById('profDisplayName').value = getDisplayName();
  document.getElementById('profPhone').value = currentProfile?.phone || '';
  document.getElementById('profDistrict').value = currentProfile?.district || '';
  document.getElementById('profEmail').value = currentUser.email || '';
}

function profileTab(title, btn){
  activeProfileSection = title;
  document.getElementById('profileHeading').textContent = title;
  document.querySelectorAll('.profile-menu button').forEach(b => b.classList.toggle('active', b === btn));
  renderProfileSubSection();
}

function openProfileSectionFromStat(kind){
  const map = { listings: 'จัดการสินค้าของร้าน', orders: 'รายการสั่งซื้อ', reviews: 'รีวิวสินค้า' };
  profileTab(map[kind] || 'ข้อมูลส่วนตัว', document.querySelector(`.profile-menu button[data-tab="${map[kind]}"]`));
}

function renderProfileSubSection(){
  const formWrap = document.getElementById('profilePersonalFormWrap');
  const extra = document.getElementById('profileExtra');
  if(activeProfileSection === 'ข้อมูลส่วนตัว'){
    formWrap.style.display = 'block';
    extra.innerHTML = '';
    return;
  }
  formWrap.style.display = 'none';

  if(activeProfileSection === 'จัดการสินค้าของร้าน' && isStoreAdmin()){
    extra.innerHTML = `<div class="sub-section" style="border-top:0;padding-top:0">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:12px">
        <h3 style="margin:0">สินค้าทั้งหมดในร้าน (${products.length} รายการ)</h3>
        <button class="btn sm" onclick="showPage('post')">＋ เพิ่มสินค้าใหม่</button>
      </div>
      ${products.map(item => `<div class="sub-card">
        <div>
          <div class="sub-card-title">${esc(item.name)} • <span style="color:#9e6b19">฿${Number(item.price).toLocaleString('th-TH')}</span>
            <span class="badge-status ${isListingClosed(item) ? 'closed' : 'avail'}">${isListingClosed(item) ? 'สินค้าหมด' : 'เปิดขาย'}</span>
          </div>
          <div class="sub-card-meta">หมวด: ${esc(item.category)} • ${esc(item.condition)}</div>
        </div>
        <div style="display:flex;gap:6px">
          <button class="btn sm soft" onclick="openEditListingModal('${item.id}')">✏️ แก้ไข</button>
          <button class="btn sm danger" onclick="deleteMyListing('${item.id}')">ลบ</button>
        </div>
      </div>`).join('')}
    </div>`;
    return;
  }

  if(activeProfileSection === 'รายการสั่งซื้อ'){
    const admin = isStoreAdmin();
    extra.innerHTML = `<div class="sub-section" style="border-top:0;padding-top:0">
      <h3 style="margin:0 0 12px">${admin ? 'คำสั่งซื้อจากลูกค้าทั้งหมด' : 'ประวัติการสั่งซื้อของคุณ'} (${ordersList.length} รายการ)</h3>
      ${ordersList.length ? ordersList.map(o => `<div class="sub-card">
        <div>
          <div class="sub-card-title">${esc(o.listing_title)} • <span style="color:#9e6b19">฿${Number(o.price).toLocaleString('th-TH')}</span></div>
          <div class="sub-card-meta">ลูกค้า: ${esc(o.buyer_name || '-')} • สถานะ: <b>${esc(o.status)}</b></div>
          ${o.shipping_address ? `<div class="sub-card-meta">ที่อยู่/วิธีรับ: ${esc(o.shipping_address)}</div>` : ''}
        </div>
        <div style="display:flex;gap:6px;flex-wrap:wrap">
          ${admin && !isOrderConfirmed(o) ? `<button class="btn sm" onclick="adminConfirmOrder('${o.id}')">✅ ยืนยันรับยอด / จัดส่งแล้ว</button>` : ''}
        </div>
      </div>`).join('') : '<p class="lead">ยังไม่มีรายการคำสั่งซื้อ</p>'}
    </div>`;
    return;
  }

  if(activeProfileSection === 'รีวิวสินค้า'){
    extra.innerHTML = `<div class="sub-section" style="border-top:0;padding-top:0">
      <h3 style="margin:0 0 12px">รีวิวจากลูกค้าทั้งหมด (${reviewsList.length} รีวิว)</h3>
      ${reviewsList.length ? reviewsList.map(r => `<div class="review-item">
        <div class="review-top"><span>${esc(r.reviewer_name)}</span><span class="stars">${'★'.repeat(r.rating)}</span></div>
        <div style="margin-top:6px;font-size:13px">${esc(r.comment)}</div>
      </div>`).join('') : '<p class="lead">ยังไม่มีรีวิวสินค้า</p>'}
    </div>`;
  }
}

async function adminConfirmOrder(orderId){
  if(!sb || !isStoreAdmin()) return;
  const tracking = prompt('กรอกเลขพัสดุ (หรือพิมพ์ "รับหน้าร้านเรียบร้อย"):') || 'ยืนยันคำสั่งซื้อและจัดส่งแล้ว';
  const { error } = await sb.from('orders').update({ status: `ยืนยันแล้ว (${tracking})` }).eq('id', orderId);
  if(error) return toast('อัปเดตสถานะไม่สำเร็จ: ' + error.message);
  await fetchOrdersAndReviews();
  renderProfileSubSection();
  toast('ยืนยันคำสั่งซื้อเรียบร้อยแล้ว ลูกค้าสามารถกดรีวิวสินค้าได้ทันที');
}

document.getElementById('registerForm').addEventListener('submit', async e => {
  e.preventDefault();
  if(!sb) return toast('ไม่พบการเชื่อมต่อ Supabase');
  const displayName = document.getElementById('regDisplayName').value.trim();
  const email = document.getElementById('regEmail').value.trim();
  const phone = document.getElementById('regPhone').value.trim();
  const district = document.getElementById('regDistrict').value.trim();
  const password = document.getElementById('regPassword').value;

  const { data, error } = await sb.auth.signUp({ email, password, options: { data: { display_name: displayName } } });
  if(error) return toast('สมัครไม่สำเร็จ: ' + error.message);
  if(data?.user){
    const autoAdmin = STORE_CONFIG.adminEmails.map(x => x.toLowerCase()).includes(email.toLowerCase());
    await sb.from('profiles').upsert({
      id: data.user.id, display_name: displayName, phone, district, is_admin: autoAdmin
    });
  }
  toast('สมัครสมาชิกสำเร็จ!');
  showPage('home');
});

document.getElementById('loginForm').addEventListener('submit', async e => {
  e.preventDefault();
  if(!sb) return toast('ไม่พบการเชื่อมต่อ Supabase');
  const { error } = await sb.auth.signInWithPassword({
    email: document.getElementById('loginEmail').value.trim(),
    password: document.getElementById('loginPassword').value
  });
  if(error) return toast('เข้าสู่ระบบไม่สำเร็จ: ' + error.message);
  toast('ยินดีต้อนรับเข้าสู่ Orelectronic sound & service');
  showPage('home');
});

async function logoutUser(){
  if(sb) await sb.auth.signOut();
  currentUser = null; currentProfile = null;
  renderAuthHeader();
  toast('ออกจากระบบแล้ว');
  showPage('home');
}

document.getElementById('profileForm').addEventListener('submit', async e => {
  e.preventDefault();
  if(!sb || !currentUser) return;
  const payload = {
    id: currentUser.id,
    display_name: document.getElementById('profDisplayName').value.trim(),
    phone: document.getElementById('profPhone').value.trim(),
    district: document.getElementById('profDistrict').value.trim(),
    updated_at: new Date().toISOString()
  };
  const { data, error } = await sb.from('profiles').upsert(payload).select().maybeSingle();
  if(error) return toast('บันทึกไม่สำเร็จ: ' + error.message);
  currentProfile = data || payload;
  renderAuthHeader(); syncProfileForm();
  toast('บันทึกข้อมูลเรียบร้อยแล้ว');
});

async function requestPasswordReset(){
  const email = document.getElementById('loginEmail').value.trim();
  if(!email || !sb) return toast('กรุณากรอกอีเมลก่อนกดลืมรหัสผ่าน');
  const { error } = await sb.auth.resetPasswordForEmail(email, { redirectTo: window.location.origin + window.location.pathname });
  toast(error ? error.message : 'ส่งลิงก์รีเซ็ตรหัสผ่านไปที่อีเมลแล้ว');
}

document.getElementById('contactForm').addEventListener('submit', e => {
  e.preventDefault();
  toast('ส่งข้อความถึงร้าน Orelectronic เรียบร้อยแล้ว');
  e.target.reset();
});

async function initApp(){
  applyStoreConfigUI();
  if(!sb){
    toast('ไม่สามารถเชื่อมต่อ Supabase ได้');
    renderAuthHeader();
    return;
  }
  const { data } = await sb.auth.getSession();
  currentUser = data?.session?.user || null;
  if(currentUser){
    const { data: prof } = await sb.from('profiles').select('*').eq('id', currentUser.id).maybeSingle();
    currentProfile = prof;
  }
  renderAuthHeader();
  syncProfileForm();
  await fetchListings();
  await fetchOrdersAndReviews();

  sb.auth.onAuthStateChange(async (_event, session) => {
    currentUser = session?.user || null;
    if(currentUser){
      const { data: prof } = await sb.from('profiles').select('*').eq('id', currentUser.id).maybeSingle();
      currentProfile = prof;
    } else {
      currentProfile = null;
    }
    renderAuthHeader();
    syncProfileForm();
    renderProducts();
    renderMarket();
    await fetchOrdersAndReviews();
  });
}

initApp();
</script>
</body>
</html>
