<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ParaOkulu</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@700;800&family=DM+Sans:ital,wght@0,300;0,400;0,500;1,400&display=swap" rel="stylesheet">
<style>
:root {
  --navy:       #1a3a6b;
  --navy-mid:   #1f4580;
  --navy-light: #264f94;
  --gold:       #FFFFFF;
  --gold-a:     rgba(255,255,255,0.10);
  --text:       #E8EDF2;
  --muted:      #8A9BB0;
  --border:     rgba(255,255,255,0.08);
}
* { margin:0; padding:0; box-sizing:border-box; }
body { font-family:'DM Sans',sans-serif; background:var(--navy); color:var(--text); min-height:100vh; overflow-x:hidden; }
body::before {
  content:''; position:fixed; inset:0; z-index:0; pointer-events:none;
  background-image: linear-gradient(rgba(255,255,255,0.015) 1px,transparent 1px), linear-gradient(90deg,rgba(255,255,255,0.015) 1px,transparent 1px);
  background-size:60px 60px;
}

/* ══ PAGES ══ */
.page { display:none; position:relative; z-index:1; min-height:100vh; }
#page-avatar { z-index:5; }
.page.active { display:flex; }

/* ══ AVATAR ══ */
#page-avatar { flex-direction:column; align-items:center; justify-content:center; padding:40px 24px; text-align:center; }
.av-logo { font-family:'Syne',sans-serif; font-size:.9rem; font-weight:800; letter-spacing:4px; color:var(--gold); text-transform:uppercase; margin-bottom:56px; }
.av-title { font-family:'Syne',sans-serif; font-size:clamp(2rem,5vw,3.6rem); font-weight:800; letter-spacing:-2px; line-height:1.1; margin-bottom:14px; }
.av-title span { color:var(--gold); }
.av-sub { color:var(--muted); font-size:1rem; line-height:1.8; max-width:400px; margin-bottom:48px; }
.av-avatars { display:flex; gap:14px; justify-content:center; flex-wrap:wrap; margin-bottom:40px; }
.av-item { width:76px; height:76px; border-radius:18px; background:var(--navy-mid); border:2px solid var(--border); font-size:2.1rem; display:flex; align-items:center; justify-content:center; cursor:pointer; transition:all .25s cubic-bezier(.34,1.56,.64,1); position:relative; z-index:10; user-select:none; }
.av-item:hover { transform:scale(1.1); border-color:var(--gold); }
.av-item.picked { border-color:var(--gold); background:var(--gold-a); box-shadow:0 0 0 3px rgba(255,255,255,.2); }
.av-input-wrap { display:flex; flex-direction:column; align-items:center; gap:14px; width:100%; max-width:340px; }
.av-input { width:100%; padding:16px 20px; background:var(--navy-mid); border:1px solid var(--border); border-radius:14px; color:var(--text); font-family:'DM Sans',sans-serif; font-size:1rem; outline:none; transition:border-color .2s; text-align:center; }
.av-input::placeholder { color:var(--muted); }
.av-input:focus { border-color:var(--gold); }
.av-btn { width:100%; padding:16px; background:#4A90D9; color:#ffffff; font-family:'Syne',sans-serif; font-size:.9rem; font-weight:800; letter-spacing:1px; text-transform:uppercase; border:none; border-radius:14px; cursor:pointer; transition:opacity .2s; opacity:.35; pointer-events:none; }
.av-btn.ready { opacity:1; pointer-events:all; }
.av-btn.ready:hover { opacity:.88; }

/* ══ HOME ══ */
#page-home { flex-direction:column; align-items:center; justify-content:center; padding:60px 24px 40px; text-align:center; position:relative; }
.home-logo { font-family:'Syne',sans-serif; font-size:.9rem; font-weight:800; letter-spacing:4px; color:var(--gold); text-transform:uppercase; margin-bottom:40px; }
.home-greeting { font-size:.92rem; color:var(--muted); margin-bottom:10px; font-style:italic; }
.home-title { font-family:'Syne',sans-serif; font-size:clamp(2rem,5vw,3.6rem); font-weight:800; letter-spacing:-2px; line-height:1.1; margin-bottom:16px; }
.home-title span { color:var(--gold); }
.home-sub { color:var(--muted); font-size:1rem; line-height:1.8; max-width:420px; margin-bottom:56px; }
.level-row { display:flex; gap:20px; flex-wrap:wrap; justify-content:center; }
.level-card { width:220px; padding:32px 24px; background:var(--navy-mid); border:1px solid var(--border); border-radius:22px; text-align:left; transition:all .35s cubic-bezier(.34,1.56,.64,1); }
.level-card.active { cursor:pointer; }
.level-card.coming { cursor:default; opacity:.4; }
.level-card.active:hover { transform:translateY(-8px); border-color:var(--gold); box-shadow:0 20px 50px rgba(255,255,255,.12); }
.lc-emoji { font-size:2rem; display:block; margin-bottom:14px; }
.lc-label { font-family:'Syne',sans-serif; font-size:1.2rem; font-weight:700; display:block; margin-bottom:6px; }
.lc-desc  { color:var(--muted); font-size:.82rem; line-height:1.6; }
.lc-go    { margin-top:18px; font-size:.78rem; font-weight:600; color:var(--gold); }
.lc-soon  { margin-top:18px; font-size:.7rem; font-weight:700; letter-spacing:1px; text-transform:uppercase; color:var(--muted); display:inline-block; padding:4px 10px; border:1px solid var(--border); border-radius:100px; }
.home-av-chip { position:absolute; top:24px; right:28px; display:flex; align-items:center; gap:8px; background:var(--navy-mid); border:1px solid var(--border); border-radius:100px; padding:7px 14px 7px 10px; font-size:.82rem; color:var(--muted); cursor:pointer; transition:border-color .2s; }
.home-av-chip:hover { border-color:rgba(255,255,255,.2); color:var(--text); }

/* ══ SHARED NAV ══ */
.top-nav { position:fixed; top:0; left:0; right:0; z-index:100; height:56px; display:flex; align-items:center; gap:16px; padding:0 32px; background:rgba(26,58,107,.92); backdrop-filter:blur(20px); border-bottom:1px solid var(--border); }
.top-back { background:none; border:1px solid var(--border); color:var(--muted); font-family:'DM Sans',sans-serif; font-size:.82rem; padding:7px 16px; border-radius:8px; cursor:pointer; transition:all .2s; }
.top-back:hover { border-color:rgba(255,255,255,.2); color:var(--text); }
.top-logo { font-family:'Syne',sans-serif; font-size:.8rem; font-weight:800; letter-spacing:3px; color:var(--gold); }
.score-chip {
  margin-left:auto; display:flex; align-items:center; gap:6px;
  background:var(--gold-a); border:1px solid rgba(255,255,255,.25);
  border-radius:100px; padding:5px 14px;
  font-family:'Syne',sans-serif; font-size:.82rem; font-weight:700;
  color:var(--gold); white-space:nowrap;
}
.score-chip.bump { animation: scoreBump .35s ease; }
@keyframes scoreBump {
  0%   { transform:scale(1); }
  50%  { transform:scale(1.18); }
  100% { transform:scale(1); }
}

/* ══ ROADMAP ══ */
#page-roadmap { flex-direction:column; }
.rm-outer { padding-top:56px; flex:1; display:flex; justify-content:center; }
.rm-inner { width:100%; max-width:860px; padding:60px 20px 120px; }
svg.roadmap { width:100%; overflow:visible; display:block; }

/* ══ SECTION ══ */
#page-section { flex-direction:column; }
.sec-body { padding-top:56px; flex:1; display:flex; flex-direction:column; align-items:center; }
.sec-wrap { width:100%; max-width:720px; padding:60px 32px 100px; }
.sec-badge { display:inline-flex; align-items:center; gap:6px; font-size:.7rem; font-weight:700; letter-spacing:1px; text-transform:uppercase; padding:5px 14px; border-radius:100px; background:var(--gold-a); color:var(--gold); border:1px solid rgba(255,255,255,.25); margin-bottom:20px; }
.sec-title { font-family:'Syne',sans-serif; font-size:clamp(1.8rem,4vw,2.8rem); font-weight:800; letter-spacing:-1px; line-height:1.15; margin-bottom:12px; }
.sec-title .name-hl { color:var(--gold); }
.sec-divider { width:100%; height:1px; background:var(--border); margin:32px 0; }
.sec-text { color:var(--muted); font-size:.95rem; line-height:1.95; margin-bottom:20px; }
.sec-text strong { color:var(--text); font-weight:600; }
.sec-info { padding:20px 24px; border-radius:14px; background:var(--gold-a); border:1px solid rgba(255,255,255,.2); margin-bottom:20px; }
.sec-info-label { font-size:.7rem; font-weight:700; letter-spacing:1px; text-transform:uppercase; color:var(--gold); margin-bottom:8px; }
.sec-info p { font-size:.88rem; line-height:1.8; color:var(--text); }
.sec-choice-label { font-size:.75rem; font-weight:700; letter-spacing:1.5px; text-transform:uppercase; color:var(--gold); display:block; margin-bottom:16px; }
.sec-choices { display:flex; flex-direction:column; gap:14px; }
.sec-choice { padding:22px 26px; border-radius:16px; border:1px solid var(--border); background:var(--navy-mid); cursor:pointer; text-align:left; transition:all .25s; color:var(--text); font-family:'DM Sans',sans-serif; }
.sec-choice:hover { border-color:var(--gold); background:var(--gold-a); transform:translateX(8px); }
.sc-top { display:flex; align-items:center; gap:12px; }
.sc-icon { font-size:1.5rem; }
.sc-name { font-family:'Syne',sans-serif; font-size:1rem; font-weight:700; }
.sec-tabs {
  display:flex; gap:8px; margin-bottom:28px;
  background:var(--navy-light); border-radius:14px; padding:6px;
}
.sec-tab {
  flex:1; padding:10px; border:none; border-radius:10px;
  background:transparent; color:var(--muted);
  font-family:'DM Sans',sans-serif; font-size:.85rem; font-weight:600;
  cursor:pointer; transition:all .2s;
}
.sec-tab.active { background:var(--navy-mid); color:var(--text); box-shadow:0 2px 8px rgba(0,0,0,.2); }
.sec-tab:hover:not(.active) { color:var(--text); }
.sec-tab-content { display:none; }
.sec-tab-content.active { display:block; }

.sec-placeholder { min-height:200px; border:1.5px dashed rgba(255,255,255,.08); border-radius:14px; padding:32px; display:flex; align-items:center; justify-content:center; color:rgba(255,255,255,.15); font-style:italic; font-size:.9rem; margin-bottom:20px; }
.next-btn-wrap { margin-top:60px; padding-top:32px; border-top:1px solid var(--border); display:flex; justify-content:center; }
.next-btn { padding:16px 40px; background:#4A90D9; color:#ffffff; font-family:'Syne',sans-serif; font-size:.9rem; font-weight:800; letter-spacing:1px; text-transform:uppercase; border:none; border-radius:14px; cursor:pointer; transition:opacity .2s; }
.next-btn:hover { opacity:.85; }

/* ══ GAMES PAGE ══ */
#page-games { flex-direction:column; }
.games-body { padding-top:56px; flex:1; display:flex; flex-direction:column; align-items:center; }
.games-wrap { width:100%; max-width:720px; padding:60px 32px 100px; }

.game-cards { display:flex; flex-direction:column; gap:14px; margin-top:24px; }
.game-card { padding:22px 26px; border-radius:16px; border:1px solid var(--border); background:var(--navy-mid); cursor:pointer; display:flex; align-items:center; gap:20px; transition:all .25s; }
.game-card:hover { border-color:var(--gold); background:var(--gold-a); transform:translateX(8px); }
.game-card-icon { font-size:2rem; flex-shrink:0; }
.game-card-name { font-family:'Syne',sans-serif; font-size:1rem; font-weight:700; }
.game-card-desc { color:var(--muted); font-size:.82rem; margin-top:4px; }

/* Oyun UI */
.game-back-btn { background:none; border:1px solid var(--border); color:var(--muted); font-family:'DM Sans',sans-serif; font-size:.82rem; padding:7px 16px; border-radius:8px; cursor:pointer; margin-bottom:24px; transition:all .2s; }
.game-back-btn:hover { border-color:rgba(255,255,255,.2); color:var(--text); }
.game-title { font-family:'Syne',sans-serif; font-size:1.6rem; font-weight:800; margin-bottom:16px; }
.game-score-row { display:flex; gap:24px; margin-bottom:16px; }
.game-score-label { font-size:.9rem; color:var(--muted); }
.game-score-label strong { color:var(--gold); }
.game-msg { margin-top:16px; font-size:1rem; font-weight:600; color:var(--gold); min-height:28px; text-align:center; }

/* Hafıza */
.mem-grid { display:grid; grid-template-columns:repeat(4,1fr); gap:10px; max-width:340px; margin:0 auto; }
.mem-card { aspect-ratio:1; border-radius:12px; background:var(--navy-light); border:1px solid var(--border); cursor:pointer; position:relative; perspective:600px; transition:transform .3s; }
.mem-card .mem-front, .mem-card .mem-back { position:absolute; inset:0; display:flex; align-items:center; justify-content:center; border-radius:12px; backface-visibility:hidden; transition:transform .35s; font-size:1.4rem; }
.mem-card .mem-front { background:var(--navy-light); color:var(--muted); font-size:1.2rem; }
.mem-card .mem-back { background:var(--gold-a); border:1px solid rgba(255,255,255,.2); transform:rotateY(180deg); }
.mem-card.flipped .mem-front { transform:rotateY(180deg); }
.mem-card.flipped .mem-back { transform:rotateY(0); }
.mem-card.matched { opacity:.6; cursor:default; }

/* Yılan butonları */
.snake-btn { background:var(--navy-mid); border:1px solid var(--border); color:var(--text); width:48px; height:48px; border-radius:10px; font-size:1rem; cursor:pointer; transition:background .2s; }
.snake-btn:hover { background:var(--navy-light); }

/* XOX */
.ttt-grid { display:grid; grid-template-columns:repeat(3,1fr); gap:8px; max-width:260px; margin:16px auto; }
.ttt-cell { aspect-ratio:1; background:var(--navy-light); border:1px solid var(--border); border-radius:12px; display:flex; align-items:center; justify-content:center; font-family:'Syne',sans-serif; font-size:1.8rem; font-weight:800; cursor:pointer; transition:background .2s; }
.ttt-cell:hover:not(.taken) { background:var(--navy-mid); border-color:rgba(255,255,255,.15); }
.ttt-cell.taken { cursor:default; }
.ttt-reset { display:block; margin:16px auto 0; background:none; border:1px solid var(--border); color:var(--muted); font-family:'DM Sans',sans-serif; font-size:.82rem; padding:8px 20px; border-radius:8px; cursor:pointer; transition:all .2s; }
.ttt-reset:hover { border-color:var(--gold); color:var(--gold); }

/* ══ İŞLEM ONAYI ══ */
.islem-overlay {
  display:none; position:fixed; inset:0; z-index:350;
  background:rgba(0,0,0,0.75); backdrop-filter:blur(10px);
  align-items:center; justify-content:center; padding:24px;
}
.islem-overlay.open { display:flex; }
.islem-box {
  background:var(--navy-mid); border:1px solid rgba(255,255,255,.2);
  border-radius:22px; width:100%; max-width:360px;
  padding:36px 32px; position:relative;
  animation:popIn .3s cubic-bezier(.34,1.56,.64,1) both;
}
.islem-close {
  position:absolute; top:16px; right:16px;
  background:rgba(255,255,255,.06); border:none; color:var(--muted);
  width:32px; height:32px; border-radius:8px; cursor:pointer;
  font-size:1rem; display:flex; align-items:center; justify-content:center;
  transition:background .2s;
}
.islem-close:hover { background:rgba(255,255,255,.13); }
.islem-type-badge {
  display:inline-flex; align-items:center; gap:6px;
  font-size:.7rem; font-weight:700; letter-spacing:1px;
  text-transform:uppercase; padding:4px 12px; border-radius:100px;
  margin-bottom:14px;
}
.islem-type-badge.buy  { background:rgba(46,204,113,.12); color:#2ECC71; border:1px solid rgba(46,204,113,.25); }
.islem-type-badge.sell { background:rgba(231,76,60,.12);  color:#E74C3C; border:1px solid rgba(231,76,60,.25); }
.islem-title { font-family:'Syne',sans-serif; font-size:1.3rem; font-weight:800; margin-bottom:6px; }
.islem-price { color:var(--muted); font-size:.85rem; margin-bottom:24px; }
.islem-price strong { color:var(--text); }
.islem-adet-label { font-size:.75rem; font-weight:700; letter-spacing:1px; text-transform:uppercase; color:var(--muted); margin-bottom:10px; display:block; }
.islem-adet-row { display:flex; align-items:center; gap:10px; margin-bottom:20px; }
.islem-adet-btn { width:38px; height:38px; border-radius:10px; border:1px solid var(--border); background:var(--navy-light); color:var(--text); font-size:1.2rem; cursor:pointer; display:flex; align-items:center; justify-content:center; transition:background .2s; flex-shrink:0; }
.islem-adet-btn:hover { background:var(--navy-mid); border-color:rgba(255,255,255,.2); }
.islem-adet-input { flex:1; padding:10px 14px; background:var(--navy-light); border:1px solid var(--border); border-radius:10px; color:var(--text); font-family:'Syne',sans-serif; font-size:1.1rem; font-weight:700; text-align:center; outline:none; transition:border-color .2s; }
.islem-adet-input:focus { border-color:var(--gold); }
.islem-summary { background:var(--navy-light); border:1px solid var(--border); border-radius:12px; padding:14px 18px; margin-bottom:22px; display:flex; justify-content:space-between; align-items:center; }
.islem-summary-label { font-size:.8rem; color:var(--muted); }
.islem-summary-val { font-family:'Syne',sans-serif; font-size:1.1rem; font-weight:700; color:var(--gold); }
.islem-confirm-btn {
  width:100%; padding:14px; border:none; border-radius:13px;
  font-family:'Syne',sans-serif; font-size:.9rem; font-weight:800;
  letter-spacing:1px; text-transform:uppercase; cursor:pointer; transition:opacity .2s;
}
.islem-confirm-btn.buy  { background:#2ECC71; color:#1a3a6b; }
.islem-confirm-btn.sell { background:#E74C3C; color:#fff; }
.islem-confirm-btn:hover { opacity:.88; }
.islem-confirm-btn:disabled { opacity:.35; cursor:default; }
.islem-warn { font-size:.78rem; color:#E74C3C; margin-top:10px; text-align:center; min-height:18px; }

/* ══ AI ASİSTAN ══ */
.ai-overlay {
  display:none; position:fixed; inset:0; z-index:250;
  background:rgba(0,0,0,0.82); backdrop-filter:blur(14px);
  align-items:flex-end; justify-content:center; padding:0;
}
.ai-overlay.open { display:flex; }
.ai-panel {
  background:var(--navy-mid); border:1px solid rgba(255,255,255,.12);
  border-radius:24px 24px 0 0; width:100%; max-width:560px;
  height:78vh; display:flex; flex-direction:column;
  animation:slideUp .35s cubic-bezier(.34,1.56,.64,1) both;
}
.ai-header {
  display:flex; align-items:center; justify-content:space-between;
  padding:20px 24px; border-bottom:1px solid var(--border); flex-shrink:0;
}
.ai-header-left { display:flex; align-items:center; gap:10px; }
.ai-avatar { width:36px; height:36px; border-radius:10px; background:rgba(255,255,255,.1); display:flex; align-items:center; justify-content:center; font-size:1.1rem; }
.ai-name { font-family:'Syne',sans-serif; font-size:.95rem; font-weight:700; }
.ai-status { font-size:.72rem; color:#2ECC71; margin-top:2px; }
.ai-close { background:rgba(255,255,255,.06); border:none; color:var(--muted); width:32px; height:32px; border-radius:8px; cursor:pointer; font-size:1rem; display:flex; align-items:center; justify-content:center; transition:background .2s; }
.ai-close:hover { background:rgba(255,255,255,.13); }
.ai-messages { flex:1; overflow-y:auto; padding:20px 24px; display:flex; flex-direction:column; gap:14px; }
.ai-msg { max-width:85%; padding:12px 16px; border-radius:14px; font-size:.88rem; line-height:1.7; }
.ai-msg.user { align-self:flex-end; background:rgba(255,255,255,.1); border:1px solid rgba(255,255,255,.1); color:var(--text); border-bottom-right-radius:4px; }
.ai-msg.assistant { align-self:flex-start; background:var(--navy-light); border:1px solid var(--border); color:var(--text); border-bottom-left-radius:4px; }
.ai-msg.thinking { color:var(--muted); font-style:italic; }
.ai-input-row { display:flex; gap:10px; padding:16px 24px; border-top:1px solid var(--border); flex-shrink:0; }
.ai-input { flex:1; padding:12px 16px; background:var(--navy-light); border:1px solid var(--border); border-radius:12px; color:var(--text); font-family:'DM Sans',sans-serif; font-size:.88rem; outline:none; transition:border-color .2s; resize:none; height:44px; }
.ai-input:focus { border-color:rgba(255,255,255,.3); }
.ai-send { padding:0 18px; background:#4A90D9; color:#fff; border:none; border-radius:12px; font-family:'Syne',sans-serif; font-size:.8rem; font-weight:700; cursor:pointer; transition:opacity .2s; flex-shrink:0; }
.ai-send:hover { opacity:.88; }
.ai-send:disabled { opacity:.35; cursor:default; }
.ai-chip { cursor:pointer; }
.ai-chip:hover { opacity:.85; }

/* ══ TOAST BİLDİRİM ══ */
.toast-wrap {
  position:fixed; top:70px; right:20px; z-index:400;
  display:flex; flex-direction:column; gap:8px; pointer-events:none;
}
.toast {
  background:var(--navy-mid); border:1px solid var(--border);
  border-radius:12px; padding:12px 18px;
  display:flex; align-items:center; gap:10px;
  font-size:.85rem; font-weight:500;
  box-shadow:0 8px 32px rgba(0,0,0,.4);
  animation:toastIn .3s cubic-bezier(.34,1.56,.64,1) both;
  pointer-events:none;
}
.toast.removing { animation:toastOut .3s ease forwards; }
@keyframes toastIn  { from{opacity:0;transform:translateX(40px)} to{opacity:1;transform:translateX(0)} }
@keyframes toastOut { from{opacity:1;transform:translateX(0)} to{opacity:0;transform:translateX(40px)} }
.toast-icon { font-size:1.1rem; }
.toast.expense .toast-amount { color:#E74C3C; font-family:'Syne',sans-serif; font-weight:700; }
.toast.income  .toast-amount { color:#2ECC71; font-family:'Syne',sans-serif; font-weight:700; }

/* ══ HESAP HAREKETLERİ ══ */
.hareketler-overlay {
  display:none; position:fixed; inset:0; z-index:250;
  background:rgba(0,0,0,0.82); backdrop-filter:blur(14px);
  align-items:flex-end; justify-content:center; padding:0;
}
.hareketler-overlay.open { display:flex; }
.hareketler-panel {
  background:var(--navy-mid); border:1px solid rgba(255,255,255,.15);
  border-radius:24px 24px 0 0; width:100%; max-width:480px;
  max-height:80vh; overflow-y:auto;
  padding:32px 28px 48px;
  animation:slideUp .35s cubic-bezier(.34,1.56,.64,1) both;
}
.hareketler-header { display:flex; align-items:center; justify-content:space-between; margin-bottom:24px; }
.hareketler-title { font-family:'Syne',sans-serif; font-size:1.2rem; font-weight:800; }
.hareketler-close { background:rgba(255,255,255,.06); border:none; color:var(--muted); width:34px; height:34px; border-radius:9px; cursor:pointer; font-size:1rem; display:flex; align-items:center; justify-content:center; transition:background .2s; }
.hareketler-close:hover { background:rgba(255,255,255,.13); color:var(--text); }
.hareket-list { display:flex; flex-direction:column; gap:8px; }
.hareket-item { display:flex; align-items:center; justify-content:space-between; padding:12px 16px; background:var(--navy-light); border:1px solid var(--border); border-radius:12px; }
.hareket-left { display:flex; align-items:center; gap:12px; }
.hareket-icon { width:34px; height:34px; border-radius:9px; display:flex; align-items:center; justify-content:center; font-size:1rem; flex-shrink:0; }
.hareket-icon.income { background:rgba(46,204,113,.12); }
.hareket-icon.expense { background:rgba(231,76,60,.12); }
.hareket-desc { font-size:.88rem; font-weight:500; }
.hareket-time { font-size:.72rem; color:var(--muted); margin-top:2px; }
.hareket-amount { font-family:'Syne',sans-serif; font-size:.95rem; font-weight:700; }
.hareket-amount.income { color:#2ECC71; }
.hareket-amount.expense { color:#E74C3C; }
.hareket-empty { text-align:center; color:var(--muted); font-size:.9rem; padding:40px 0; font-style:italic; }

/* ══ BORSA PANELİ ══ */
.borsa-overlay {
  display:none; position:fixed; inset:0; z-index:250;
  background:rgba(0,0,0,0.82); backdrop-filter:blur(14px);
  align-items:flex-end; justify-content:center; padding:0;
}
.borsa-overlay.open { display:flex; }
.borsa-panel {
  background:var(--navy-mid); border:1px solid rgba(255,255,255,.15);
  border-radius:24px 24px 0 0; width:100%; max-width:640px;
  max-height:88vh; overflow-y:auto;
  padding:32px 28px 48px;
  animation:slideUp .35s cubic-bezier(.34,1.56,.64,1) both;
}
@keyframes slideUp {
  from { transform:translateY(60px); opacity:0; }
  to   { transform:translateY(0);    opacity:1; }
}
.borsa-header { display:flex; align-items:center; justify-content:space-between; margin-bottom:24px; }
.borsa-title { font-family:'Syne',sans-serif; font-size:1.3rem; font-weight:800; letter-spacing:-0.5px; }
.borsa-close { background:rgba(255,255,255,.06); border:none; color:var(--muted); width:34px; height:34px; border-radius:9px; cursor:pointer; font-size:1rem; display:flex; align-items:center; justify-content:center; transition:background .2s; }
.borsa-close:hover { background:rgba(255,255,255,.13); color:var(--text); }
.borsa-portfolio { display:flex; gap:12px; margin-bottom:24px; flex-wrap:wrap; }
.borsa-stat { background:var(--navy-light); border:1px solid var(--border); border-radius:12px; padding:12px 16px; flex:1; min-width:120px; }
.borsa-stat-label { font-size:.7rem; color:var(--muted); letter-spacing:.5px; text-transform:uppercase; margin-bottom:4px; }
.borsa-stat-val { font-family:'Syne',sans-serif; font-size:1.1rem; font-weight:700; color:var(--gold); }
.stock-list { display:flex; flex-direction:column; gap:10px; margin-bottom:28px; }
.stock-item { background:var(--navy-light); border:1px solid var(--border); border-radius:14px; padding:14px 18px; }
.stock-top { display:flex; align-items:center; justify-content:space-between; margin-bottom:10px; }
.stock-name { font-family:'Syne',sans-serif; font-size:.95rem; font-weight:700; }
.stock-tag { font-size:.68rem; color:var(--muted); background:var(--navy-mid); padding:3px 8px; border-radius:6px; }
.stock-price { font-family:'Syne',sans-serif; font-size:1rem; font-weight:700; }
.stock-change { font-size:.78rem; font-weight:600; margin-left:6px; }
.stock-change.up { color:#2ECC71; }
.stock-change.down { color:#E74C3C; }
.stock-canvas { width:100%; height:48px; display:block; margin-bottom:10px; border-radius:8px; }
.stock-actions { display:flex; gap:8px; align-items:center; }
.stock-qty { font-size:.78rem; color:var(--muted); margin-left:auto; }
.btn-buy  { padding:7px 18px; border-radius:9px; border:none; background:rgba(46,204,113,.15); color:#2ECC71; font-family:'Syne',sans-serif; font-size:.78rem; font-weight:700; cursor:pointer; transition:background .2s; }
.btn-buy:hover  { background:rgba(46,204,113,.28); }
.btn-sell { padding:7px 18px; border-radius:9px; border:none; background:rgba(231,76,60,.12); color:#E74C3C; font-family:'Syne',sans-serif; font-size:.78rem; font-weight:700; cursor:pointer; transition:background .2s; }
.btn-sell:hover { background:rgba(231,76,60,.25); }
.btn-buy:disabled, .btn-sell:disabled { opacity:.3; cursor:default; }
.borsa-msg { text-align:center; font-size:.85rem; color:var(--gold); min-height:22px; margin-top:4px; }

/* Borsa chip hover */
.score-chip[onclick]:hover { opacity:.85; }

/* ══ INTRO MODAL ══ */
.intro-overlay {
  display:none; position:fixed; inset:0; z-index:300;
  background:rgba(0,0,0,0.8); backdrop-filter:blur(12px);
  align-items:center; justify-content:center; padding:24px;
}
.intro-overlay.open { display:flex; }
.intro-box {
  background:var(--navy-mid); border:1px solid rgba(255,255,255,.2);
  border-radius:24px; width:100%; max-width:520px;
  padding:48px 40px; position:relative;
  animation:popIn .35s cubic-bezier(.34,1.56,.64,1) both;
}
.intro-close {
  position:absolute; top:18px; right:18px;
  background:rgba(255,255,255,.06); border:none;
  color:var(--muted); width:36px; height:36px;
  border-radius:10px; cursor:pointer; font-size:1.1rem;
  display:flex; align-items:center; justify-content:center;
  transition:background .2s;
}
.intro-close:hover { background:rgba(255,255,255,.14); color:var(--text); }
.intro-emoji { font-size:3rem; display:block; margin-bottom:20px; }
.intro-badge {
  display:inline-flex; align-items:center; gap:6px;
  font-size:.7rem; font-weight:700; letter-spacing:1px;
  text-transform:uppercase; padding:5px 14px; border-radius:100px;
  background:var(--gold-a); color:var(--gold);
  border:1px solid rgba(255,255,255,.25); margin-bottom:16px;
}
.intro-title {
  font-family:'Syne',sans-serif; font-size:1.8rem; font-weight:800;
  letter-spacing:-1px; line-height:1.15; margin-bottom:16px;
}
.intro-title span { color:var(--gold); }
.intro-body {
  color:var(--muted); font-size:.9rem; line-height:1.9;
  border-top:1px solid var(--border); padding-top:20px;
}
.intro-body p { margin-bottom:12px; }
.intro-body strong { color:var(--text); }
</style>
</head>
<body>

<!-- ══ İŞLEM ONAYI ══ -->
<div class="islem-overlay" id="islemOverlay" onclick="closeIslemOutside(event)">
  <div class="islem-box">
    <button class="islem-close" onclick="closeIslem()">✕</button>
    <div class="islem-type-badge" id="islemBadge">AL</div>
    <div class="islem-title" id="islemTitle">Averin</div>
    <div class="islem-price" id="islemPrice">Birim fiyat: <strong>120 🪙</strong></div>
    <span class="islem-adet-label">Adet</span>
    <div class="islem-adet-row">
      <button class="islem-adet-btn" onclick="changeAdet(-1)">−</button>
      <input class="islem-adet-input" id="islemAdet" type="number" min="1" value="1" oninput="updateIslemSummary()">
      <button class="islem-adet-btn" onclick="changeAdet(1)">+</button>
    </div>
    <div class="islem-summary">
      <span class="islem-summary-label">Toplam Tutar</span>
      <span class="islem-summary-val" id="islemToplam">120 🪙</span>
    </div>
    <button class="islem-confirm-btn buy" id="islemConfirmBtn" onclick="confirmIslem()">Onayla</button>
    <div class="islem-warn" id="islemWarn"></div>
  </div>
</div>

<!-- ══ TOAST ══ -->
<div class="toast-wrap" id="toastWrap"></div>

<!-- ══ AI ASİSTAN ══ -->
<div class="ai-overlay" id="aiOverlay" onclick="closeAiOutside(event)">
  <div class="ai-panel">
    <div class="ai-header">
      <div class="ai-header-left">
        <div class="ai-avatar">🤖</div>
        <div>
          <div class="ai-name">FinansBot</div>
          <div class="ai-status">● Çevrimiçi</div>
        </div>
      </div>
      <button class="ai-close" onclick="closeAi()">✕</button>
    </div>
    <div class="ai-messages" id="aiMessages">
      <div class="ai-msg assistant">Merhaba! Ben FinansBot 🤖 Finans, yatırım, birikim veya para yönetimi hakkında her soruyu yanıtlayabilirim. Ne öğrenmek istersin?</div>
    </div>
    <div class="ai-input-row">
      <input class="ai-input" id="aiInput" type="text" placeholder="Bir soru sor…" maxlength="300"
        onkeydown="if(event.key==='Enter')sendAiMessage()">
      <button class="ai-send" id="aiSendBtn" onclick="sendAiMessage()">Gönder</button>
    </div>
  </div>
</div>

<!-- ══ HESAP HAREKETLERİ ══ -->
<div class="hareketler-overlay" id="hareketlerOverlay" onclick="closeHareketlerOutside(event)">
  <div class="hareketler-panel">
    <div class="hareketler-header">
      <div class="hareketler-title">🪙 Hesap Hareketleri</div>
      <button class="hareketler-close" onclick="closeHareketler()">✕</button>
    </div>
    <div class="hareket-list" id="hareketList">
      <div class="hareket-empty">Henüz hareket yok.</div>
    </div>
  </div>
</div>

<!-- ══ BORSA PANELİ ══ -->
<div class="borsa-overlay" id="borsaOverlay" onclick="closeBorsaOutside(event)">
  <div class="borsa-panel" id="borsaPanel">
    <div class="borsa-header">
      <div class="borsa-title">📈 Borsa</div>
      <button class="borsa-close" onclick="closeBorsa()">✕</button>
    </div>
    <div style="display:flex;align-items:center;gap:8px;padding:10px 14px;background:rgba(255,255,255,0.06);border:1px solid rgba(255,255,255,0.1);border-radius:10px;margin-bottom:16px;font-size:.78rem;color:var(--muted);">
      <span style="font-size:1rem;">⏱️</span>
      <span>Fiyatlar her <strong style="color:var(--text);">30 saniyede bir</strong> otomatik olarak güncellenir.</span>
    </div>
    <div class="borsa-portfolio">
      <div class="borsa-stat"><div class="borsa-stat-label">Nakit</div><div class="borsa-stat-val" id="borsaNakit">5.000</div></div>
      <div class="borsa-stat"><div class="borsa-stat-label">Portföy</div><div class="borsa-stat-val" id="borsaPortfoy">0</div></div>
      <div class="borsa-stat"><div class="borsa-stat-label">Toplam</div><div class="borsa-stat-val" id="borsaTopam">5.000</div></div>
    </div>
    <div class="stock-list" id="stockList"></div>
    <div class="borsa-msg" id="borsaMsg"></div>
  </div>
</div>

<!-- ══ INTRO MODAL ══ -->
<div class="intro-overlay" id="introOverlay">
  <div class="intro-box">
    <button class="intro-close" onclick="closeIntro()">✕</button>
    <span class="intro-emoji">📊</span>
    <div class="intro-badge">Ortaokul Seviyesi · 5–8. Sınıf</div>
    <div class="intro-title">Yatırım dünyasına<br><span>hoş geldin!</span></div>
    <div class="intro-body">
      <p>Bu bölümde <strong>para, birikim ve yatırım</strong> kavramlarını eğlenceli bir yol haritasıyla öğreneceksin.</p>
      <p>Bölümleri sırayla tamamla, dallar arasında seçimler yap ve kendi yatırım yolculuğunu oluştur.</p>
      <div style="margin-top:16px;display:flex;flex-direction:column;gap:10px;">
        <div style="display:flex;align-items:center;gap:12px;padding:12px 16px;background:var(--navy-light);border-radius:12px;border:1px solid var(--border);">
          <span style="font-size:1.4rem;">🪙</span>
          <span>Her yeni başlangıçta <strong>5.000 puan</strong> ile başlarsın.</span>
        </div>
        <div style="display:flex;align-items:center;gap:12px;padding:12px 16px;background:var(--navy-light);border-radius:12px;border:1px solid var(--border);">
          <span style="font-size:1.4rem;">🎮</span>
          <span>Girdiğin her oyun puanından <strong style="color:#E74C3C;">−500</strong> düşürür.</span>
        </div>
        <div style="display:flex;align-items:center;gap:12px;padding:12px 16px;background:var(--navy-light);border-radius:12px;border:1px solid var(--border);">
          <span style="font-size:1.4rem;">💹</span>
          <span>Yaptığın her yatırım <strong style="color:#2ECC71;">değişen miktarlarda puan verir!</strong></span>
        </div>
      </div>
      <p style="margin-top:16px;">Hazır olduğunda çarpıya bas ve haritaya geç!</p>
    </div>
  </div>
</div>

<!-- ══ AVATAR ══ -->
<div id="page-avatar" class="page active">
  <div class="av-logo">ParaOkulu</div>
  <h1 class="av-title">Merhaba,<br><span>sen kimsin?</span></h1>
  <p class="av-sub">Önce kendini tanıtalım. Bir avatar seç ve isim gir — sana bu isimle sesleneceğiz.</p>
  <div class="av-avatars">
    <div class="av-item" onclick="pickAvatar(this)">🦊</div>
    <div class="av-item" onclick="pickAvatar(this)">🐯</div>
    <div class="av-item" onclick="pickAvatar(this)">🦁</div>
    <div class="av-item" onclick="pickAvatar(this)">🐧</div>
    <div class="av-item" onclick="pickAvatar(this)">🦋</div>
    <div class="av-item" onclick="pickAvatar(this)">🐉</div>
    <div class="av-item" onclick="pickAvatar(this)">🦅</div>
    <div class="av-item" onclick="pickAvatar(this)">🐬</div>
  </div>
  <div class="av-input-wrap">
    <input class="av-input" id="avNameInput" type="text" placeholder="İsmini yaz…" maxlength="20"
      oninput="checkAvReady()" onkeydown="if(event.key==='Enter')avStart()">
    <button class="av-btn" id="avBtn" onclick="avStart()">Hadi Başlayalım →</button>
  </div>
</div>

<!-- ══ HOME ══ -->
<div id="page-home" class="page">
  <div class="home-av-chip" onclick="goTo('page-avatar')">
    <span id="homeAvEmoji"></span><span id="homeAvName"></span>
  </div>
  <div class="home-logo">ParaOkulu</div>
  <p class="home-greeting" id="homeGreeting"></p>
  <h1 class="home-title">Seviyeni seç,<br><span>yola çık</span></h1>
  <p class="home-sub">Finansal okuryazarlık için doğru adres. Hangi sınıftasın?</p>
  <div class="level-row">
    <div class="level-card coming"><span class="lc-emoji">🌱</span><span class="lc-label">İlkokul</span><span class="lc-desc">1–4. Sınıf</span><span class="lc-soon">Yakında</span></div>
    <div class="level-card active" onclick="goTo('page-roadmap')"><span class="lc-emoji">📊</span><span class="lc-label">Ortaokul</span><span class="lc-desc">5–8. Sınıf</span><div class="lc-go">Yola çık →</div></div>
    <div class="level-card coming"><span class="lc-emoji">🏦</span><span class="lc-label">Lise</span><span class="lc-desc">9–12. Sınıf</span><span class="lc-soon">Yakında</span></div>
  </div>
</div>

<!-- ══ ROADMAP ══ -->
<div id="page-roadmap" class="page">
  <div class="top-nav">
    <button class="top-back" onclick="goTo('page-home')">← Geri</button>
    <div class="top-logo">PARAOKULU — ORTAOKUL</div>
    <div class="score-chip" id="scoreChip1" onclick="openHareketler()" style="cursor:pointer;">🪙 5.000</div>
    <div class="score-chip ai-chip" onclick="openAi()">🤖 Asistan</div>
    <div class="score-chip" onclick="openBorsa()" style="cursor:pointer;">📈 Borsa</div>
  </div>
  <div class="rm-outer" style="flex:1;display:flex;justify-content:center;">
    <div class="rm-inner">
      <svg class="roadmap" id="roadmapSVG" viewBox="0 0 800 1040" xmlns="http://www.w3.org/2000/svg">
        <defs><filter id="glow"><feGaussianBlur stdDeviation="5" result="blur"/><feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge></filter></defs>
        <g id="connectors"></g><g id="nodes"></g>
      </svg>
    </div>
  </div>
</div>

<!-- ══ SECTION ══ -->
<div id="page-section" class="page">
  <div class="top-nav">
    <button class="top-back" onclick="goTo('page-roadmap')">← Haritaya Dön</button>
    <div class="top-logo" id="secNavTitle"></div>
    <div class="score-chip" id="scoreChip2" onclick="openHareketler()" style="cursor:pointer;">🪙 5.000</div>
    <div class="score-chip ai-chip" onclick="openAi()">🤖 Asistan</div>
    <div class="score-chip" onclick="openBorsa()" style="cursor:pointer;">📈 Borsa</div>
  </div>
  <div class="sec-body"><div class="sec-wrap" id="secWrap"></div></div>
</div>

<!-- ══ GAMES ══ -->
<div id="page-games" class="page">
  <div class="top-nav">
    <button class="top-back" onclick="goTo('page-roadmap')">← Haritaya Dön</button>
    <div class="top-logo">🎮 OYUNLAR</div>
    <div class="score-chip" id="scoreChip3" onclick="openHareketler()" style="cursor:pointer;">🪙 5.000</div>
    <div class="score-chip ai-chip" onclick="openAi()">🤖 Asistan</div>
    <div class="score-chip" onclick="openBorsa()" style="cursor:pointer;">📈 Borsa</div>
  </div>
  <div class="games-body"><div class="games-wrap" id="gamesWrap"></div></div>
</div>

<script>
/* ══ DURUM ══ */
let userName='', userEmoji='', choiceMade=false;
let unlockedIds = new Set([1]);

/* ══ SAYFA ══ */
let introShown = false;

function goTo(pageId) {
  if (pageId !== 'page-games' && snakeRunning) { clearInterval(snakeInterval); snakeRunning=false; }
  document.querySelectorAll('.page').forEach(p => { p.classList.remove('active'); p.style.display='none'; });
  const t = document.getElementById(pageId);
  t.style.display='flex'; t.classList.add('active');
  window.scrollTo(0,0);
  if (pageId==='page-roadmap') {
    drawRoadmap();
    if (!introShown) { introShown=true; openIntro(); }
  }
}

function openIntro() {
  document.getElementById('introOverlay').classList.add('open');
}

function closeIntro() {
  document.getElementById('introOverlay').classList.remove('open');
}

/* ══ AVATAR ══ */
function pickAvatar(el) {
  document.querySelectorAll('.av-item').forEach(i=>i.classList.remove('picked'));
  el.classList.add('picked'); userEmoji=el.textContent; checkAvReady();
}
function checkAvReady() {
  const name=document.getElementById('avNameInput').value.trim();
  document.getElementById('avBtn').classList.toggle('ready', name.length>0);
}
function avStart() {
  const name=document.getElementById('avNameInput').value.trim();
  if (!name) return;
  if (!userEmoji) userEmoji='🦊'; // default avatar
  userName=name;
  document.getElementById('homeAvEmoji').textContent=userEmoji;
  document.getElementById('homeAvName').textContent=userName;
  document.getElementById('homeGreeting').textContent=`Tekrar hoş geldin, ${userName}! 👋`;
  goTo('page-home');
}

/* ══ NODES ══ */
const nodes=[
  {id:1, x:200, y:80,  parents:[],  label:'Bölüm 1', title:'Para Nedir?'},
  {id:2, x:600, y:220, parents:[1], label:'Bölüm 2', title:'Birikim ve Faiz'},
  {id:3, x:200, y:360, parents:[2], label:'Bölüm 3', title:'Bütçe Yapma'},
  {id:4, x:600, y:500, parents:[3], label:'Bölüm 4', title:'Paranın Değeri ve Enflasyon'},
  {id:5, x:200, y:640, parents:[4], label:'Bölüm 5', title:'Yatırım Araçları'},
  {id:6, x:600, y:780, parents:[5], label:'Bölüm 6', title:'Risk ve Getiri'},
  {id:7, x:200, y:920, parents:[6], label:'Bölüm 7', title:'Girişim ve İş Kurma'},
];
const nodeMap={};
nodes.forEach(n=>nodeMap[n.id]=n);

/* ══ ROADMAP ══ */
function drawRoadmap() {
  const connG=document.getElementById('connectors'),nodeG=document.getElementById('nodes');
  connG.innerHTML=''; nodeG.innerHTML=''; const R=54;
  nodes.forEach(n=>{
    n.parents.forEach(pid=>{
      const p=nodeMap[pid],open=unlockedIds.has(n.id)&&unlockedIds.has(pid);
      const el=document.createElementNS('http://www.w3.org/2000/svg','path');
      const my=(p.y+n.y)/2;
      el.setAttribute('d',`M${p.x},${p.y} C${p.x},${my} ${n.x},${my} ${n.x},${n.y}`);
      el.setAttribute('fill','none'); el.setAttribute('stroke-width','2');
      el.setAttribute('stroke',open?'#FFFFFF':'#2d5a9e');
      el.setAttribute('stroke-dasharray',open?'none':'6 5');
      el.setAttribute('opacity',open?'.5':'.35');
      connG.appendChild(el);
    });
  });
  nodes.forEach(n=>{
    const open=unlockedIds.has(n.id);
    const g=document.createElementNS('http://www.w3.org/2000/svg','g');
    g.setAttribute('transform',`translate(${n.x},${n.y})`);
    if (open) {
      g.style.cursor='pointer';
      g.addEventListener('click',()=>openSection(n.id));
      const halo=document.createElementNS('http://www.w3.org/2000/svg','circle');
      halo.setAttribute('r',R+14); halo.setAttribute('fill','rgba(255,255,255,.05)');
      halo.setAttribute('stroke','#FFFFFF'); halo.setAttribute('stroke-width','1'); halo.setAttribute('opacity','.35');
      g.appendChild(halo);
      const bg=document.createElementNS('http://www.w3.org/2000/svg','circle');
      bg.setAttribute('r',R); bg.setAttribute('fill','#1f4580');
      bg.setAttribute('stroke','#FFFFFF'); bg.setAttribute('stroke-width','2.5'); g.appendChild(bg);
      const inn=document.createElementNS('http://www.w3.org/2000/svg','circle');
      inn.setAttribute('r',R-2); inn.setAttribute('fill','rgba(255,255,255,.09)'); g.appendChild(inn);
      const t=document.createElementNS('http://www.w3.org/2000/svg','text');
      t.setAttribute('y','6'); t.setAttribute('text-anchor','middle');
      t.setAttribute('font-family','DM Sans,sans-serif'); t.setAttribute('font-size','13');
      t.setAttribute('font-weight','600'); t.setAttribute('fill','#FFFFFF'); t.textContent=n.label; g.appendChild(t);
      g.addEventListener('mouseenter',()=>halo.setAttribute('opacity','.6'));
      g.addEventListener('mouseleave',()=>halo.setAttribute('opacity','.35'));
    } else {
      const bg=document.createElementNS('http://www.w3.org/2000/svg','circle');
      bg.setAttribute('r',R); bg.setAttribute('fill','#1a3a6b');
      bg.setAttribute('stroke','#2d5a9e'); bg.setAttribute('stroke-width','2');
      bg.setAttribute('stroke-dasharray','5 4'); g.appendChild(bg);
      const lock=document.createElementNS('http://www.w3.org/2000/svg','text');
      lock.setAttribute('y','-4'); lock.setAttribute('text-anchor','middle');
      lock.setAttribute('font-size','20'); lock.setAttribute('fill','#2d5a9e');
      lock.textContent='🔒'; g.appendChild(lock);
      const t=document.createElementNS('http://www.w3.org/2000/svg','text');
      t.setAttribute('y','18'); t.setAttribute('text-anchor','middle');
      t.setAttribute('font-family','DM Sans,sans-serif'); t.setAttribute('font-size','12');
      t.setAttribute('fill','#2d5a9e'); t.textContent=n.label; g.appendChild(t);
    }
    nodeG.appendChild(g);
  });
}

/* ══ SECTION ══ */
function openSection(id) {
  const n = nodeMap[id];
  if (!n) return;
  document.getElementById('secNavTitle').textContent = n.label.toUpperCase();
  document.getElementById('secWrap').innerHTML = buildSectionHTML(id);
  goTo('page-section');
  window.scrollTo(0,0);
}

function unlockAndGoNext(id) {
  unlockedIds.add(id);
  drawRoadmap();
  goTo('page-roadmap');
}

function unlockAndGo(id) {
  unlockedIds.add(id);
  openSection(id);
}
function buildSectionHTML(id) {
  const builders = {1:buildSection1, 2:buildSection2, 3:buildSection3,
                    4:buildSection4, 5:buildSection5, 6:buildSection6, 7:buildSection7};
  if (builders[id]) return builders[id]();
  return '<div class="sec-placeholder">İçerik gelecek…</div>';
}

function secShell(id, badge, titleMain, titleAccent, body) {
  const n = nodeMap[id];
  const nextId = id < 7 ? id + 1 : null;
  const nextBtn = nextId ? `
    <div class="next-btn-wrap">
      <button class="next-btn" onclick="unlockAndGoNext(${nextId})">Sonraki Bölüm →</button>
    </div>` : `
    <div class="next-btn-wrap">
      <button class="next-btn" onclick="goTo('page-roadmap')">Haritaya Dön →</button>
    </div>`;
  return `
    <div class="sec-tabs">
      <button class="sec-tab active" onclick="switchTab(this,'tab-ders-${id}')">📘 Ders</button>
      <button class="sec-tab" onclick="switchTab(this,'tab-oyun-${id}')">🎮 Oyun</button>
      <button class="sec-tab" onclick="switchTab(this,'tab-yatirim-${id}')">💹 Yatırım</button>
    </div>

    <div id="tab-ders-${id}" class="sec-tab-content active">
      <div class="sec-badge">${badge}</div>
      <h1 class="sec-title">${titleMain}<br><span class="name-hl">${titleAccent}</span></h1>
      <div class="sec-divider"></div>
      ${body}
      ${nextBtn}
    </div>

    <div id="tab-oyun-${id}" class="sec-tab-content" data-games="1">
    </div>

    <div id="tab-yatirim-${id}" class="sec-tab-content">
      <div class="sec-badge">💹 Yatırım</div>
      <h1 class="sec-title">Borsaya<br><span class="name-hl">Git!</span></h1>
      <div class="sec-divider"></div>
      <p class="sec-text">Öğrendiklerini pratiğe dök! Borsa simülatöründe Averin, Novira, Trivon hisseleri ve Aurum, Glint emtiaları ile işlem yap.</p>
      <div class="next-btn-wrap" style="margin-top:24px;">
        <button class="next-btn" onclick="openBorsa()">📈 Borsayı Aç</button>
      </div>
    </div>`;
}

function switchTab(btn, tabId) {
  const wrap = btn.closest('.sec-wrap');
  wrap.querySelectorAll('.sec-tab').forEach(t => t.classList.remove('active'));
  wrap.querySelectorAll('.sec-tab-content').forEach(t => t.classList.remove('active'));
  btn.classList.add('active');
  const tab = document.getElementById(tabId);
  tab.classList.add('active');
  // Oyun sekmesi ilk açılışta render et
  if (tab.dataset.games && !tab.dataset.rendered) {
    tab.dataset.rendered = '1';
    const id = tabId.replace('tab-oyun-','');
    tab.innerHTML = buildGamesPageInline({label:'Bölüm '+id+' — Oyun'}, null);
  }
}

/* ─── BÖLÜM 2-7 ─── */
function buildSection1() {
  return secShell(1, '📘 Bölüm 1 — Giriş', 'Para Nedir ve', 'Neden Önemlidir?', `
    <p class="sec-text">Düşün bir saniye — bugün bir arkadaşınla takas yapsaydın nasıl olurdu? Sen ona bir sandviç verirsin, o sana kalem verir. Kulağa basit geliyor ama ya karşındaki senin sandvicini istemiyorsa? İşte tam burada <strong>para</strong> devreye giriyor.</p>
    <p class="sec-text">Para, herkesin kabul ettiği bir <strong>değer aracıdır</strong>. Yüzyıllar önce insanlar takas yapardı. Sonra altın ve gümüş kullandılar. Bugün ise kâğıt para, banka kartı ve dijital para var.</p>
    <div style="display:flex;flex-direction:column;gap:10px;margin-bottom:20px;">
      <div style="display:flex;align-items:flex-start;gap:14px;padding:16px 18px;background:var(--navy-light);border:1px solid var(--border);border-radius:13px;">
        <span style="font-size:1.5rem;flex-shrink:0;">💵</span>
        <div><div style="font-family:'Syne',sans-serif;font-weight:700;margin-bottom:4px;">Gelir</div><div style="color:var(--muted);font-size:.88rem;line-height:1.7;">Çalışarak, üreterek ya da yatırım yaparak elde ettiğin paradır.</div></div>
      </div>
      <div style="display:flex;align-items:flex-start;gap:14px;padding:16px 18px;background:var(--navy-light);border:1px solid var(--border);border-radius:13px;">
        <span style="font-size:1.5rem;flex-shrink:0;">🛒</span>
        <div><div style="font-family:'Syne',sans-serif;font-weight:700;margin-bottom:4px;">Harcama</div><div style="color:var(--muted);font-size:.88rem;line-height:1.7;">İhtiyaçların ve isteklerin için ödediğin paradır.</div></div>
      </div>
      <div style="display:flex;align-items:flex-start;gap:14px;padding:16px 18px;background:var(--navy-light);border:1px solid var(--border);border-radius:13px;">
        <span style="font-size:1.5rem;flex-shrink:0;">🏦</span>
        <div><div style="font-family:'Syne',sans-serif;font-weight:700;margin-bottom:4px;">Birikim</div><div style="color:var(--muted);font-size:.88rem;line-height:1.7;">Harcamadan kenara ayırdığın paradır. Bugün harcamadığın para yarın daha büyük fırsatlar için seni bekler.</div></div>
      </div>
    </div>
    <div class="sec-info">
      <div class="sec-info-label">💡 Biliyor muydun?</div>
      <p>Ayda sadece <strong>100 TL</strong> biriktirsen, 1 yılda <strong>1.200 TL</strong> eder. Bunu bir bankaya yatırırsan üstüne faiz de kazanırsın — yani para, para kazanır! Buna <strong>"paranı çalıştırmak"</strong> deniyor.</p>
    </div>
  `);
}

function buildSection2() {
  return secShell(2, '📘 Bölüm 2', 'Birikim ve', 'Faiz', `
    <p class="sec-text">Biriktirdiğin para sadece kenarda durmaz — doğru yerde tutarsan <strong>büyür!</strong> Banka, senden aldığı parayı başkalarına borç verir ve bunun karşılığında sana <strong>faiz</strong> öder.</p>
    <div style="display:flex;flex-direction:column;gap:10px;margin-bottom:20px;">
      <div style="display:flex;align-items:flex-start;gap:14px;padding:16px 18px;background:var(--navy-light);border:1px solid var(--border);border-radius:13px;">
        <span style="font-size:1.5rem;flex-shrink:0;">📈</span>
        <div><div style="font-family:'Syne',sans-serif;font-weight:700;margin-bottom:4px;">Basit Faiz</div><div style="color:var(--muted);font-size:.88rem;line-height:1.7;">Her yıl sadece ana para üzerinden faiz işler. 1.000 TL için %10 faiz → her yıl 100 TL kazanırsın.</div></div>
      </div>
      <div style="display:flex;align-items:flex-start;gap:14px;padding:16px 18px;background:var(--navy-light);border:1px solid var(--border);border-radius:13px;">
        <span style="font-size:1.5rem;flex-shrink:0;">🚀</span>
        <div><div style="font-family:'Syne',sans-serif;font-weight:700;margin-bottom:4px;">Bileşik Faiz</div><div style="color:var(--muted);font-size:.88rem;line-height:1.7;">Kazandığın faiz de ana paraya eklenir ve üzerine tekrar faiz işler. Yıllar geçtikçe kartopu gibi büyür!</div></div>
      </div>
      <div style="display:flex;align-items:flex-start;gap:14px;padding:16px 18px;background:var(--navy-light);border:1px solid var(--border);border-radius:13px;">
        <span style="font-size:1.5rem;flex-shrink:0;">⏰</span>
        <div><div style="font-family:'Syne',sans-serif;font-weight:700;margin-bottom:4px;">Erken Başla!</div><div style="color:var(--muted);font-size:.88rem;line-height:1.7;">10 yaşında biriktirmeye başlayan biri, 20 yaşında başlayana göre çok daha zengin olur. Zaman en güçlü yatırım aracıdır.</div></div>
      </div>
    </div>
    <div class="sec-info">
      <div class="sec-info-label">💡 Örnek</div>
      <p>Ayda <strong>50 TL</strong> biriktirip yıllık <strong>%12 faizle</strong> yatırırsan, 10 yıl sonra yaklaşık <strong>11.500 TL</strong> olur! Sadece kenarda tutsaydın 6.000 TL olurdu.</p>
    </div>
  `);
}

function buildSection3() {
  return secShell(3, '📘 Bölüm 3', 'Bütçe', 'Yapma', `
    <p class="sec-text">Bütçe, elindeki parayı <strong>planlı kullanmanın</strong> yoludur. Kaç para geldiğini, nereye gittiğini ve ne kadar biriktirdiğini takip edersin.</p>
    <p class="sec-text">Gençler için en kolay bütçe kuralı <strong>50-30-20 kuralıdır:</strong></p>
    <div style="display:flex;flex-direction:column;gap:10px;margin-bottom:20px;">
      <div style="display:flex;align-items:center;gap:14px;padding:16px 18px;background:var(--navy-light);border:1px solid var(--border);border-radius:13px;">
        <div style="min-width:48px;height:48px;border-radius:12px;background:rgba(46,204,113,.15);display:flex;align-items:center;justify-content:center;font-family:'Syne',sans-serif;font-weight:800;color:#2ECC71;font-size:1rem;">%50</div>
        <div><div style="font-family:'Syne',sans-serif;font-weight:700;margin-bottom:3px;">İhtiyaçlar</div><div style="color:var(--muted);font-size:.88rem;">Yemek, ulaşım, kıyafet gibi zorunlu harcamalar.</div></div>
      </div>
      <div style="display:flex;align-items:center;gap:14px;padding:16px 18px;background:var(--navy-light);border:1px solid var(--border);border-radius:13px;">
        <div style="min-width:48px;height:48px;border-radius:12px;background:rgba(52,152,219,.15);display:flex;align-items:center;justify-content:center;font-family:'Syne',sans-serif;font-weight:800;color:#3498DB;font-size:1rem;">%30</div>
        <div><div style="font-family:'Syne',sans-serif;font-weight:700;margin-bottom:3px;">İstekler</div><div style="color:var(--muted);font-size:.88rem;">Oyun, sinema, hobi — güzel ama zorunlu değil.</div></div>
      </div>
      <div style="display:flex;align-items:center;gap:14px;padding:16px 18px;background:var(--navy-light);border:1px solid var(--border);border-radius:13px;">
        <div style="min-width:48px;height:48px;border-radius:12px;background:rgba(255,255,255,.1);display:flex;align-items:center;justify-content:center;font-family:'Syne',sans-serif;font-weight:800;color:#fff;font-size:1rem;">%20</div>
        <div><div style="font-family:'Syne',sans-serif;font-weight:700;margin-bottom:3px;">Birikim</div><div style="color:var(--muted);font-size:.88rem;">Her ay gelirinin en az %20'sini kenara koy!</div></div>
      </div>
    </div>
    <div class="sec-info">
      <div class="sec-info-label">💡 Pratik İpucu</div>
      <p>Aylık <strong>500 TL</strong> harçlığın varsa: 250 TL ihtiyaç, 150 TL istek, <strong>100 TL birikim.</strong></p>
    </div>
  `);
}

function buildSection4() {
  return secShell(4, '📘 Bölüm 4', 'Paranın Değeri', 've Enflasyon', `
    <p class="sec-text">10 yıl önce 10 TL ile neler alabilirdin? Bugün aynı şeyleri almak için belki 50 TL gerekiyor. Fiyatların zamanla artmasına <strong>enflasyon</strong> denir.</p>
    <div style="display:flex;flex-direction:column;gap:10px;margin-bottom:20px;">
      <div style="display:flex;align-items:flex-start;gap:14px;padding:16px 18px;background:var(--navy-light);border:1px solid var(--border);border-radius:13px;">
        <span style="font-size:1.5rem;flex-shrink:0;">🔥</span>
        <div><div style="font-family:'Syne',sans-serif;font-weight:700;margin-bottom:4px;">Yüksek Enflasyon</div><div style="color:var(--muted);font-size:.88rem;line-height:1.7;">Fiyatlar hızla artıyor, paranın değeri hızla düşüyor.</div></div>
      </div>
      <div style="display:flex;align-items:flex-start;gap:14px;padding:16px 18px;background:var(--navy-light);border:1px solid var(--border);border-radius:13px;">
        <span style="font-size:1.5rem;flex-shrink:0;">🛡️</span>
        <div><div style="font-family:'Syne',sans-serif;font-weight:700;margin-bottom:4px;">Enflasyondan Korunma</div><div style="color:var(--muted);font-size:.88rem;line-height:1.7;">Altın, borsa ve gayrimenkul gibi yatırımlar genellikle enflasyonla birlikte değer kazanır.</div></div>
      </div>
    </div>
    <div class="sec-info">
      <div class="sec-info-label">💡 Örnek</div>
      <p>2024'te <strong>1.000 TL</strong>'nin aldığı şeyleri 2025'te almak için <strong>1.400 TL</strong> gerekebilir. Parayı yatırıma yönlenseydin değeri korunurdu!</p>
    </div>
  `);
}

function buildSection5() {
  return secShell(5, '📘 Bölüm 5', 'Yatırım', 'Araçları', `
    <p class="sec-text">Paranı farklı yerlere yatırabilirsin. Her birinin riski ve getirisi farklıdır.</p>
    <div style="display:flex;flex-direction:column;gap:10px;margin-bottom:20px;">
      <div style="display:flex;align-items:flex-start;gap:14px;padding:16px 18px;background:var(--navy-light);border:1px solid var(--border);border-radius:13px;">
        <span style="font-size:1.5rem;flex-shrink:0;">🏦</span>
        <div><div style="font-family:'Syne',sans-serif;font-weight:700;margin-bottom:4px;">Mevduat</div><div style="color:var(--muted);font-size:.88rem;line-height:1.7;">En güvenli ama getirisi düşüktür. Devlet güvencesi altındadır.</div></div>
      </div>
      <div style="display:flex;align-items:flex-start;gap:14px;padding:16px 18px;background:var(--navy-light);border:1px solid var(--border);border-radius:13px;">
        <span style="font-size:1.5rem;flex-shrink:0;">🟡</span>
        <div><div style="font-family:'Syne',sans-serif;font-weight:700;margin-bottom:4px;">Altın</div><div style="color:var(--muted);font-size:.88rem;line-height:1.7;">Enflasyona karşı güçlü bir kalkan. Uzun vadede değer kazanır.</div></div>
      </div>
      <div style="display:flex;align-items:flex-start;gap:14px;padding:16px 18px;background:var(--navy-light);border:1px solid var(--border);border-radius:13px;">
        <span style="font-size:1.5rem;flex-shrink:0;">📈</span>
        <div><div style="font-family:'Syne',sans-serif;font-weight:700;margin-bottom:4px;">Hisse Senedi</div><div style="color:var(--muted);font-size:.88rem;line-height:1.7;">Şirketlere ortak olursun. Risk yüksektir ama uzun vadede en çok kazandıran araçtır.</div></div>
      </div>
    </div>
    <div class="sec-info">
      <div class="sec-info-label">💡 Bu Uygulamada</div>
      <p>Yatırım sekmesine geç ve borsa simülatöründe <strong>Averin, Novira, Trivon</strong> hisseleri ile <strong>Aurum, Glint</strong> emtiaları al-sat!</p>
    </div>
  `);
}

function buildSection6() {
  return secShell(6, '📘 Bölüm 6', 'Risk ve', 'Getiri', `
    <p class="sec-text">Yatırım dünyasında altın kural: <strong>yüksek risk = yüksek getiri potansiyeli.</strong> Ama aynı zamanda yüksek kayıp riski de demektir.</p>
    <div style="display:flex;flex-direction:column;gap:10px;margin-bottom:20px;">
      <div style="display:flex;align-items:center;gap:14px;padding:14px 18px;background:var(--navy-light);border:1px solid var(--border);border-radius:13px;">
        <div style="min-width:44px;height:44px;border-radius:10px;background:rgba(46,204,113,.15);display:flex;align-items:center;justify-content:center;font-size:1.1rem;">🐢</div>
        <div><div style="font-family:'Syne',sans-serif;font-weight:700;font-size:.9rem;">Düşük Risk</div><div style="color:var(--muted);font-size:.82rem;">Banka mevduatı, devlet tahvili — yavaş ama güvenli.</div></div>
      </div>
      <div style="display:flex;align-items:center;gap:14px;padding:14px 18px;background:var(--navy-light);border:1px solid var(--border);border-radius:13px;">
        <div style="min-width:44px;height:44px;border-radius:10px;background:rgba(52,152,219,.15);display:flex;align-items:center;justify-content:center;font-size:1.1rem;">🦊</div>
        <div><div style="font-family:'Syne',sans-serif;font-weight:700;font-size:.9rem;">Orta Risk</div><div style="color:var(--muted);font-size:.82rem;">Altın, fon — dengeli büyüme, makul risk.</div></div>
      </div>
      <div style="display:flex;align-items:center;gap:14px;padding:14px 18px;background:var(--navy-light);border:1px solid var(--border);border-radius:13px;">
        <div style="min-width:44px;height:44px;border-radius:10px;background:rgba(231,76,60,.12);display:flex;align-items:center;justify-content:center;font-size:1.1rem;">🦅</div>
        <div><div style="font-family:'Syne',sans-serif;font-weight:700;font-size:.9rem;">Yüksek Risk</div><div style="color:var(--muted);font-size:.82rem;">Hisse senedi — büyük kazanç ya da büyük kayıp.</div></div>
      </div>
    </div>
    <div class="sec-info">
      <div class="sec-info-label">💡 Çeşitlendirme</div>
      <p>Tüm yumurtaları aynı sepete koyma! Paranı <strong>farklı araçlara</strong> bölerek riski azalt.</p>
    </div>
  `);
}

function buildSection7() {
  return secShell(7, '📘 Bölüm 7', 'Girişim ve', 'İş Kurma', `
    <p class="sec-text">Sadece başkası için çalışmak zorunda değilsin — kendi işini kurabilirsin! Bir ürün ya da hizmet üretip insanlara sunmak, <strong>girişimcilik</strong> denir.</p>
    <div style="display:flex;flex-direction:column;gap:10px;margin-bottom:20px;">
      <div style="display:flex;align-items:flex-start;gap:14px;padding:16px 18px;background:var(--navy-light);border:1px solid var(--border);border-radius:13px;">
        <span style="font-size:1.5rem;flex-shrink:0;">💡</span>
        <div><div style="font-family:'Syne',sans-serif;font-weight:700;margin-bottom:4px;">Fikir</div><div style="color:var(--muted);font-size:.88rem;line-height:1.7;">Her iş bir problemin çözümüyle başlar. İnsanların neye ihtiyacı var?</div></div>
      </div>
      <div style="display:flex;align-items:flex-start;gap:14px;padding:16px 18px;background:var(--navy-light);border:1px solid var(--border);border-radius:13px;">
        <span style="font-size:1.5rem;flex-shrink:0;">📋</span>
        <div><div style="font-family:'Syne',sans-serif;font-weight:700;margin-bottom:4px;">İş Planı</div><div style="color:var(--muted);font-size:.88rem;line-height:1.7;">Ne satacaksın, kime satacaksın, kaç para kazanacaksın?</div></div>
      </div>
      <div style="display:flex;align-items:flex-start;gap:14px;padding:16px 18px;background:var(--navy-light);border:1px solid var(--border);border-radius:13px;">
        <span style="font-size:1.5rem;flex-shrink:0;">🚀</span>
        <div><div style="font-family:'Syne',sans-serif;font-weight:700;margin-bottom:4px;">Başla!</div><div style="color:var(--muted);font-size:.88rem;line-height:1.7;">Mükemmel olmayı bekleme. Küçük başla, hatalardan öğren ve büyüt.</div></div>
      </div>
    </div>
    <div class="sec-info">
      <div class="sec-info-label">💡 İlham</div>
      <p>Jeff Bezos Amazon'u <strong>garajında</strong> kurdu. Sen de bugün küçük bir girişimle başlayabilirsin!</p>
    </div>
  `);
}

/* ══ SEÇİM ══ *//* ══ SEÇİM ══ */
// makeChoice kullanılmıyor

function showChoicePage(which) {
  window.scrollTo(0,0);
  const wrap = document.getElementById('secWrap');
  if (which === 'sec1')  { wrap.innerHTML = buildSection1Choice(); }
  if (which === 'sec2A') { wrap.innerHTML = buildSection2AChoice(); }
  if (which === 'sec2B') { wrap.innerHTML = buildSection2BChoice(); }
  if (which === 'sec4')  { wrap.innerHTML = buildSection4Choice(); }
}

function buildSection4Choice() {
  return `
    <div class="sec-badge">🔀 Bölüm 4 — Seçim</div>
    <h1 class="sec-title">Hangi yolu<br><span class="name-hl">seçiyorsun?</span></h1>
    <div class="sec-divider"></div>
    <div class="sec-choices">
      <div class="sec-choice" onclick="unlockAndGoNext(5)">
        <div class="sc-top"><span class="sc-icon">💹</span><span class="sc-name">Bölüm 5A — Yatırım Araçları</span></div>
      </div>
      <div class="sec-choice" onclick="unlockAndGoNext(6)">
        <div class="sc-top"><span class="sc-icon">🎮</span><span class="sc-name">Bölüm 5B — Oyun</span></div>
      </div>
    </div>`;
}

/* ══════════════════════════════
   OYUNLAR
══════════════════════════════ */
function openGamesHub() {
  document.getElementById('secNavTitle').textContent = '🎮 OYUN';
  document.getElementById('secWrap').innerHTML = buildGamesPageInline({label:'Oyun'}, 'sec1');
  goTo('page-section');
}

function buildGamesHome() {
  return `
    <div class="sec-badge">🎮 Oyun Merkezi</div>
    <h1 class="sec-title">Oynamaya<br><span class="name-hl">hazır mısın?</span></h1>
    <div class="sec-divider"></div>
    <p class="sec-text">3 oyun seni bekliyor, ${userName}. Hangisini seçiyorsun?</p>
    <div class="game-cards">
      <div class="game-card" onclick="startGame('memory')">
        <div class="game-card-icon">🃏</div>
        <div><div class="game-card-name">Hafıza Oyunu</div><div class="game-card-desc">Kartları eşleştir, hafızanı test et</div></div>
      </div>
      <div class="game-card" onclick="startGame('snake')">
        <div class="game-card-icon">🐍</div>
        <div><div class="game-card-name">Yılan</div><div class="game-card-desc">Klasik yılan — ne kadar büyüyebilirsin?</div></div>
      </div>
      <div class="game-card" onclick="startGame('tictactoe')">
        <div class="game-card-icon">⭕</div>
        <div><div class="game-card-name">XOX</div><div class="game-card-desc">Bilgisayara karşı XOX oyna</div></div>
      </div>
    </div>`;
}

function buildGamesPageInline(n, nextChoice) {
  const nextBtn = nextChoice ? `
    <div class="next-btn-wrap">
      <button class="next-btn" onclick="showChoicePage('${nextChoice}')">Sonraki Sayfaya Geç →</button>
    </div>` : '';
  return `
    <div class="sec-badge">🎮 ${n.label}</div>
    <h1 class="sec-title">Oyun Zamanı,<br><span class="name-hl">${userEmoji} ${userName}!</span></h1>
    <div class="sec-divider"></div>
    <p class="sec-text">3 oyun seni bekliyor. Hangisini oynamak istiyorsun?</p>
    <div class="game-cards">
      <div class="game-card" onclick="startGame('memory')">
        <div class="game-card-icon">🃏</div>
        <div><div class="game-card-name">Hafıza Oyunu</div><div class="game-card-desc">Kartları eşleştir, hafızanı test et</div></div>
      </div>
      <div class="game-card" onclick="startGame('snake')">
        <div class="game-card-icon">🐍</div>
        <div><div class="game-card-name">Yılan</div><div class="game-card-desc">Klasik yılan — ne kadar büyüyebilirsin?</div></div>
      </div>
      <div class="game-card" onclick="startGame('tictactoe')">
        <div class="game-card-icon">⭕</div>
        <div><div class="game-card-name">XOX</div><div class="game-card-desc">Bilgisayara karşı XOX oyna</div></div>
      </div>
    </div>
    ${nextBtn}`;
}

function startGame(type) {
  updateScore(-500, 'Oyun girişi', true);
  const wrap = document.getElementById('secWrap') || document.getElementById('gamesWrap');
  if (type==='memory')   { wrap.innerHTML=buildMemoryHTML(); initMemory(); }
  if (type==='snake')    { wrap.innerHTML=buildSnakeHTML();  initSnake(); }
  if (type==='tictactoe'){ wrap.innerHTML=buildTTTHTML();    initTTT(); }
}

function backToHub() {
  if (snakeRunning) { clearInterval(snakeInterval); snakeRunning=false; }
  const wrap = document.getElementById('secWrap') || document.getElementById('gamesWrap');
  const curNode = [...unlockedIds].map(id=>nodeMap[id]).find(n=>n && n.sub==='oyun');
  wrap.innerHTML = buildGamesPageInline(curNode || {label:'Oyun'}, null);
  window.scrollTo(0,0);
}

/* ─── HAFİZA ─── */
const memEmojis=['🍎','🍌','🍓','🍇','🍉','🍋','🍊','🫐'];
let memFlipped=[],memMatched=[],memLock=false,memMoveCount=0;

function buildMemoryHTML() {
  return `
    <button class="game-back-btn" onclick="backToHub()">← Oyunlara Dön</button>
    <div class="game-title">🃏 Hafıza Oyunu</div>
    <div class="game-score-row">
      <span class="game-score-label">Hamle: <strong id="memMoves">0</strong></span>
      <span class="game-score-label">Eşleşme: <strong id="memMatch">0</strong>/8</span>
    </div>
    <div class="mem-grid" id="memGrid"></div>
    <div class="game-msg" id="memMsg"></div>`;
}

function initMemory() {
  memFlipped=[]; memMatched=[]; memLock=false; memMoveCount=0;
  const deck=[...memEmojis,...memEmojis].sort(()=>Math.random()-.5);
  const grid=document.getElementById('memGrid');
  grid.innerHTML='';
  deck.forEach((emoji,i)=>{
    const card=document.createElement('div');
    card.className='mem-card'; card.dataset.val=emoji;
    card.innerHTML=`<div class="mem-front">?</div><div class="mem-back">${emoji}</div>`;
    card.addEventListener('click',()=>flipCard(card));
    grid.appendChild(card);
  });
}

function flipCard(card) {
  if (memLock||card.classList.contains('flipped')||card.classList.contains('matched')) return;
  card.classList.add('flipped'); memFlipped.push(card);
  if (memFlipped.length===2) {
    memLock=true; memMoveCount++;
    document.getElementById('memMoves').textContent=memMoveCount;
    const [a,b]=memFlipped;
    if (a.dataset.val===b.dataset.val) {
      a.classList.add('matched'); b.classList.add('matched');
      memMatched.push(a,b); memFlipped=[]; memLock=false;
      document.getElementById('memMatch').textContent=memMatched.length/2;
      if (memMatched.length===16) document.getElementById('memMsg').innerHTML=`🎉 Tebrikler ${userName}! ${memMoveCount} hamlede bitirdin! <button class="ttt-reset" style="margin-top:10px" onclick="updateScore(-500,'Hafıza oyunu tekrar',true);initMemory()">Tekrar Oyna</button>`;
    } else {
      setTimeout(()=>{ a.classList.remove('flipped'); b.classList.remove('flipped'); memFlipped=[]; memLock=false; },900);
    }
  }
}

/* ─── YILAN ─── */
let snakeInterval, snakeDir={x:1,y:0}, snakeBody=[], snakeFood={}, snakeScore=0, snakeRunning=false;

function buildSnakeHTML() {
  return `
    <button class="game-back-btn" onclick="backToHub()">← Oyunlara Dön</button>
    <div class="game-title">🐍 Yılan</div>
    <div class="game-score-row"><span class="game-score-label">Skor: <strong id="snakeScore">0</strong></span></div>
    <canvas id="snakeCanvas" width="320" height="320" style="display:block;margin:12px auto;border-radius:12px;background:#1a3a6b;border:1px solid #2d5a9e;"></canvas>
    <div style="text-align:center;margin-top:10px;">
      <div style="display:flex;flex-direction:column;align-items:center;gap:4px;">
        <button class="snake-btn" onclick="snakeDir={x:0,y:-1}">▲</button>
        <div style="display:flex;gap:4px;">
          <button class="snake-btn" onclick="snakeDir={x:-1,y:0}">◀</button>
          <button class="snake-btn" onclick="snakeDir={x:0,y:1}">▼</button>
          <button class="snake-btn" onclick="snakeDir={x:1,y:0}">▶</button>
        </div>
      </div>
    </div>
    <div class="game-msg" id="snakeMsg"></div>`;
}

function initSnake() {
  snakeBody=[{x:8,y:8}]; snakeDir={x:1,y:0}; snakeScore=0; snakeRunning=true;
  const canvas=document.getElementById('snakeCanvas');
  const ctx=canvas.getContext('2d');
  const sz=20,cols=16,rows=16;
  placeSnakeFood();

  function placeSnakeFood() { snakeFood={x:Math.floor(Math.random()*cols),y:Math.floor(Math.random()*rows)}; }

  function draw() {
    ctx.fillStyle='#1a3a6b'; ctx.fillRect(0,0,320,320);
    snakeBody.forEach((s,i)=>{
      ctx.fillStyle=i===0?'#FFFFFF':'rgba(255,255,255,.5)';
      ctx.beginPath(); ctx.roundRect(s.x*sz+1,s.y*sz+1,sz-2,sz-2,4); ctx.fill();
    });
    ctx.font=`${sz-2}px serif`;
    ctx.fillText('🍎',snakeFood.x*sz+1,snakeFood.y*sz+sz-2);
  }

  function step() {
    if (!snakeRunning) return;
    const head={x:snakeBody[0].x+snakeDir.x,y:snakeBody[0].y+snakeDir.y};
    if (head.x<0||head.x>=cols||head.y<0||head.y>=rows||snakeBody.some(s=>s.x===head.x&&s.y===head.y)) {
      snakeRunning=false; clearInterval(snakeInterval);
      document.getElementById('snakeMsg').innerHTML=`💀 Oyun bitti! Skor: ${snakeScore} <button class="ttt-reset" style="margin-left:10px" onclick="updateScore(-500,'Yılan oyunu tekrar',true);initSnake()">Tekrar Oyna</button>`;
      return;
    }
    snakeBody.unshift(head);
    if (head.x===snakeFood.x&&head.y===snakeFood.y) { snakeScore++; document.getElementById('snakeScore').textContent=snakeScore; placeSnakeFood(); }
    else snakeBody.pop();
    draw();
  }

  draw();
  clearInterval(snakeInterval);
  snakeInterval=setInterval(step,160);
}

document.addEventListener('keydown',e=>{
  const map={ArrowUp:{x:0,y:-1},ArrowDown:{x:0,y:1},ArrowLeft:{x:-1,y:0},ArrowRight:{x:1,y:0}};
  if (map[e.key]&&snakeRunning) { e.preventDefault(); const d=map[e.key]; if(d.x!==-snakeDir.x||d.y!==-snakeDir.y) snakeDir=d; }
});

/* ─── XOX ─── */
let tttBoard=[], tttOver=false;

function buildTTTHTML() {
  return `
    <button class="game-back-btn" onclick="backToHub()">← Oyunlara Dön</button>
    <div class="game-title">⭕ XOX</div>
    <div class="game-score-row"><span class="game-score-label" id="tttStatus">Senin sıran (X)</span></div>
    <div class="ttt-grid" id="tttGrid"></div>
    <button class="ttt-reset" onclick="initTTT(true)">Yeniden Oyna</button>
    <div class="game-msg" id="tttMsg"></div>`;
}

function initTTT(replay) {
  if (replay) updateScore(-500,'XOX tekrar',true);
  tttBoard=Array(9).fill(''); tttOver=false;
  if (document.getElementById('tttMsg')) document.getElementById('tttMsg').textContent='';
  if (document.getElementById('tttStatus')) document.getElementById('tttStatus').textContent='Senin sıran (X)';
  renderTTT();
}

function renderTTT() {
  const grid=document.getElementById('tttGrid'); if(!grid) return;
  grid.innerHTML='';
  tttBoard.forEach((v,i)=>{
    const cell=document.createElement('div');
    cell.className='ttt-cell'+(v?' taken':'');
    cell.textContent=v;
    if (v==='X') cell.style.color='#FFFFFF';
    if (v==='O') cell.style.color='#8A9BB0';
    cell.addEventListener('click',()=>tttClick(i));
    grid.appendChild(cell);
  });
}

function tttClick(i) {
  if (tttOver||tttBoard[i]) return;
  tttBoard[i]='X';
  if (checkTTTWin('X')) { endTTT('🎉 Kazandın!'); return; }
  if (tttBoard.every(v=>v)) { endTTT('🤝 Berabere!'); return; }
  document.getElementById('tttStatus').textContent='Bilgisayar düşünüyor…';
  renderTTT();
  setTimeout(()=>{
    aiMoveTTT();
    if (checkTTTWin('O')) { endTTT('🤖 Bilgisayar kazandı!'); return; }
    if (tttBoard.every(v=>v)) { endTTT('🤝 Berabere!'); return; }
    document.getElementById('tttStatus').textContent='Senin sıran (X)';
    renderTTT();
  },450);
}

function aiMoveTTT() {
  for (let i=0;i<9;i++) { if(!tttBoard[i]){tttBoard[i]='O';if(checkTTTWin('O'))return;tttBoard[i]='';} }
  for (let i=0;i<9;i++) { if(!tttBoard[i]){tttBoard[i]='X';if(checkTTTWin('X')){tttBoard[i]='O';return;}tttBoard[i]='';} }
  if (!tttBoard[4]) { tttBoard[4]='O'; return; }
  const empty=tttBoard.map((v,i)=>v?null:i).filter(v=>v!==null);
  if (empty.length) tttBoard[empty[Math.floor(Math.random()*empty.length)]]='O';
}

const TTT_WINS=[[0,1,2],[3,4,5],[6,7,8],[0,3,6],[1,4,7],[2,5,8],[0,4,8],[2,4,6]];
function checkTTTWin(p){return TTT_WINS.some(([a,b,c])=>tttBoard[a]===p&&tttBoard[b]===p&&tttBoard[c]===p);}

function endTTT(msg) {
  tttOver=true;
  document.getElementById('tttMsg').textContent=msg;
  document.getElementById('tttStatus').textContent='';
  renderTTT();
}

/* ══ PUAN ══ */
let score = 5000;
let hareketler = [];

function updateScore(delta, desc, showToast) {
  score = Math.max(0, score + delta);
  const formatted = score.toLocaleString('tr-TR');
  document.querySelectorAll('[id^="scoreChip"]').forEach(el => {
    el.textContent = '🪙 ' + formatted;
    el.classList.remove('bump');
    void el.offsetWidth;
    el.classList.add('bump');
  });
  if (desc) {
    const now = new Date();
    const time = now.getHours().toString().padStart(2,'0') + ':' + now.getMinutes().toString().padStart(2,'0');
    hareketler.unshift({ delta, desc, time, score });
    if (hareketler.length > 50) hareketler.pop();
  }
  if (showToast) showToast_(delta, desc);
}

function showToast_(delta, desc) {
  const wrap = document.getElementById('toastWrap');
  if (!wrap) return;
  const income = delta > 0;
  const sign = income ? '+' : '';
  const amt = Math.abs(delta).toLocaleString('tr-TR');
  const toast = document.createElement('div');
  toast.className = 'toast ' + (income ? 'income' : 'expense');
  toast.innerHTML = `<span class="toast-icon">${income ? '💰' : '💸'}</span>
    <span>${desc}</span>
    <span class="toast-amount">${sign}${amt} 🪙</span>`;
  wrap.appendChild(toast);
  setTimeout(() => {
    toast.classList.add('removing');
    setTimeout(() => toast.remove(), 300);
  }, 2500);
}

function openHareketler() {
  renderHareketler();
  document.getElementById('hareketlerOverlay').classList.add('open');
}

function closeHareketler() {
  document.getElementById('hareketlerOverlay').classList.remove('open');
}

function closeHareketlerOutside(e) {
  if (e.target === document.getElementById('hareketlerOverlay')) closeHareketler();
}

function renderHareketler() {
  const list = document.getElementById('hareketList');
  if (!list) return;
  if (hareketler.length === 0) {
    list.innerHTML = '<div class="hareket-empty">Henüz hareket yok.</div>';
    return;
  }
  list.innerHTML = hareketler.map(h => {
    const income = h.delta > 0;
    const sign = income ? '+' : '';
    const amt = Math.abs(h.delta).toLocaleString('tr-TR');
    return `
      <div class="hareket-item">
        <div class="hareket-left">
          <div class="hareket-icon ${income?'income':'expense'}">${income?'💰':'💸'}</div>
          <div>
            <div class="hareket-desc">${h.desc}</div>
            <div class="hareket-time">${h.time} · Bakiye: ${h.score.toLocaleString('tr-TR')} 🪙</div>
          </div>
        </div>
        <div class="hareket-amount ${income?'income':'expense'}">${sign}${amt}</div>
      </div>`;
  }).join('');
}

/* ══ BORSA ══ */
const STOCKS = [
  { id:'AVR', name:'Averin',  type:'hisse', emoji:'🏢', basePrice:120 },
  { id:'NVR', name:'Novira',  type:'hisse', emoji:'💊', basePrice:85  },
  { id:'TRV', name:'Trivon',  type:'hisse', emoji:'⚡', basePrice:200 },
  { id:'AUR', name:'Aurum',   type:'emtia', emoji:'🟡', basePrice:340 },
  { id:'GLN', name:'Glint',   type:'emtia', emoji:'⚪', basePrice:95  },
];

let borsaState = {};
let borsaTick = 0;
let borsaInterval = null;
const PRICE_HISTORY = 20;

function initBorsa() {
  borsaState = {};
  STOCKS.forEach(s => {
    const history = [];
    let p = s.basePrice;
    for (let i=0; i<PRICE_HISTORY; i++) {
      p = Math.max(5, p * (1 + (Math.random()-.5)*.06));
      history.push(Math.round(p*10)/10);
    }
    borsaState[s.id] = { price: history[history.length-1], history, qty:0 };
  });
}

function tickBorsa() {
  STOCKS.forEach(s => {
    const st = borsaState[s.id];
    const change = (Math.random()-.48) * .07;
    st.price = Math.max(5, Math.round(st.price * (1+change) * 10)/10);
    st.history.push(st.price);
    if (st.history.length > PRICE_HISTORY) st.history.shift();
  });
  borsaTick++;
  renderStocks();
  updateBorsaStats();
}

function openBorsa() {
  if (!Object.keys(borsaState).length) initBorsa();
  renderStocks();
  updateBorsaStats();
  document.getElementById('borsaOverlay').classList.add('open');
  if (!borsaInterval) borsaInterval = setInterval(tickBorsa, 30000);
}

function closeBorsa() {
  document.getElementById('borsaOverlay').classList.remove('open');
}

function closeBorsaOutside(e) {
  if (e.target === document.getElementById('borsaOverlay')) closeBorsa();
}

function updateBorsaStats() {
  let portfoy = 0;
  STOCKS.forEach(s => { portfoy += borsaState[s.id].qty * borsaState[s.id].price; });
  const nakit = score;
  const toplam = nakit + portfoy;
  const fmt = v => Math.round(v).toLocaleString('tr-TR');
  document.getElementById('borsaNakit').textContent  = fmt(nakit);
  document.getElementById('borsaPortfoy').textContent = fmt(portfoy);
  document.getElementById('borsaTopam').textContent  = fmt(toplam);
}

function renderStocks() {
  const list = document.getElementById('stockList');
  if (!list) return;
  list.innerHTML = '';
  STOCKS.forEach(s => {
    const st = borsaState[s.id];
    const hist = st.history;
    const prev = hist.length > 1 ? hist[hist.length-2] : st.price;
    const pct = ((st.price - prev) / prev * 100).toFixed(1);
    const up = st.price >= prev;

    const div = document.createElement('div');
    div.className = 'stock-item';
    div.innerHTML = `
      <div class="stock-top">
        <div>
          <span class="stock-name">${s.emoji} ${s.name}</span>
          <span class="stock-tag">${s.type === 'emtia' ? 'Emtia' : 'Hisse'}</span>
        </div>
        <div>
          <span class="stock-price">${st.price.toLocaleString('tr-TR')} 🪙</span>
          <span class="stock-change ${up?'up':'down'}">${up?'▲':'▼'} %${Math.abs(pct)}</span>
        </div>
      </div>
      <canvas class="stock-canvas" id="canvas_${s.id}" height="48"></canvas>
      <div class="stock-actions">
        <button class="btn-buy"  onclick="buyStock('${s.id}')"  ${score < st.price ? 'disabled':''}>Al</button>
        <button class="btn-sell" onclick="sellStock('${s.id}')" ${st.qty === 0 ? 'disabled':''}>Sat</button>
        <span class="stock-qty">${st.qty > 0 ? st.qty+' adet · '+Math.round(st.qty*st.price).toLocaleString('tr-TR')+' 🪙' : ''}</span>
      </div>
    `;
    list.appendChild(div);
    drawMiniChart(s.id, hist, up);
  });
}

function drawMiniChart(id, hist, up) {
  const canvas = document.getElementById('canvas_'+id);
  if (!canvas) return;
  const ctx = canvas.getContext('2d');
  const W = canvas.offsetWidth || 300, H = 48;
  canvas.width = W; canvas.height = H;
  ctx.clearRect(0,0,W,H);
  if (hist.length < 2) return;
  const min = Math.min(...hist), max = Math.max(...hist);
  const range = max - min || 1;
  const pts = hist.map((v,i) => [i/(hist.length-1)*W, H - ((v-min)/range)*(H-8)-4]);
  const color = up ? '#2ECC71' : '#E74C3C';
  // Fill
  ctx.beginPath();
  ctx.moveTo(pts[0][0], H);
  pts.forEach(([x,y]) => ctx.lineTo(x,y));
  ctx.lineTo(pts[pts.length-1][0], H);
  ctx.closePath();
  ctx.fillStyle = up ? 'rgba(46,204,113,.1)' : 'rgba(231,76,60,.1)';
  ctx.fill();
  // Line
  ctx.beginPath();
  pts.forEach(([x,y],i) => i===0 ? ctx.moveTo(x,y) : ctx.lineTo(x,y));
  ctx.strokeStyle = color; ctx.lineWidth = 1.5; ctx.stroke();
}

let islemCurrent = { id:null, type:null };

function buyStock(id) {
  openIslem(id, 'buy');
}
function sellStock(id) {
  openIslem(id, 'sell');
}

function openIslem(id, type) {
  const st = borsaState[id];
  const s  = STOCKS.find(x=>x.id===id);
  islemCurrent = { id, type };

  const badge = document.getElementById('islemBadge');
  badge.textContent = type === 'buy' ? 'AL' : 'SAT';
  badge.className = 'islem-type-badge ' + type;

  document.getElementById('islemTitle').textContent = s.emoji + ' ' + s.name;
  document.getElementById('islemPrice').innerHTML = 'Birim fiyat: <strong>' + Math.round(st.price).toLocaleString('tr-TR') + ' 🪙</strong>';
  document.getElementById('islemAdet').value = 1;

  const btn = document.getElementById('islemConfirmBtn');
  btn.className = 'islem-confirm-btn ' + type;
  btn.textContent = type === 'buy' ? 'Satın Al' : 'Sat';

  updateIslemSummary();
  document.getElementById('islemOverlay').classList.add('open');
}

function changeAdet(delta) {
  const input = document.getElementById('islemAdet');
  const val = Math.max(1, (parseInt(input.value)||1) + delta);
  const { id, type } = islemCurrent;
  const st = borsaState[id];
  const maxSell = type === 'sell' ? st.qty : 999;
  input.value = Math.min(val, maxSell);
  updateIslemSummary();
}

function updateIslemSummary() {
  const { id, type } = islemCurrent;
  if (!id) return;
  const st  = borsaState[id];
  const qty = Math.max(1, parseInt(document.getElementById('islemAdet').value)||1);
  const toplam = Math.round(st.price) * qty;
  document.getElementById('islemToplam').textContent = toplam.toLocaleString('tr-TR') + ' 🪙';

  const warn = document.getElementById('islemWarn');
  const btn  = document.getElementById('islemConfirmBtn');

  if (type === 'buy' && toplam > score) {
    warn.textContent = '⚠️ Yeterli puan yok!';
    btn.disabled = true;
  } else if (type === 'sell' && qty > st.qty) {
    warn.textContent = '⚠️ Yeterli hisse yok! (Elinde: ' + st.qty + ')';
    btn.disabled = true;
  } else {
    warn.textContent = '';
    btn.disabled = false;
  }
}

function confirmIslem() {
  const { id, type } = islemCurrent;
  const st  = borsaState[id];
  const s   = STOCKS.find(x=>x.id===id);
  const qty = Math.max(1, parseInt(document.getElementById('islemAdet').value)||1);
  const toplam = Math.round(st.price) * qty;

  if (type === 'buy') {
    if (score < toplam) return;
    updateScore(-toplam, qty+'x '+s.name+' satın alındı', true);
    st.qty += qty;
    showBorsaMsg('✅ ' + qty + 'x ' + s.name + ' satın alındı!');
  } else {
    if (st.qty < qty) return;
    updateScore(toplam, qty+'x '+s.name+' satıldı', true);
    st.qty -= qty;
    showBorsaMsg('💰 ' + qty + 'x ' + s.name + ' satıldı! +' + toplam.toLocaleString('tr-TR') + ' 🪙');
  }

  closeIslem();
  renderStocks();
  updateBorsaStats();
}

function closeIslem() {
  document.getElementById('islemOverlay').classList.remove('open');
}
function closeIslemOutside(e) {
  if (e.target === document.getElementById('islemOverlay')) closeIslem();
}

function showBorsaMsg(msg) {
  const el = document.getElementById('borsaMsg');
  if (!el) return;
  el.textContent = msg;
  setTimeout(() => { if(el) el.textContent=''; }, 2500);
}

/* ══ AI ASİSTAN ══ */
function openAi() {
  document.getElementById('aiOverlay').classList.add('open');
  document.getElementById('aiInput').focus();
}
function closeAi() {
  document.getElementById('aiOverlay').classList.remove('open');
}
function closeAiOutside(e) {
  if (e.target === document.getElementById('aiOverlay')) closeAi();
}

async function sendAiMessage() {
  const input = document.getElementById('aiInput');
  const msg = input.value.trim();
  if (!msg) return;

  input.value = '';
  const btn = document.getElementById('aiSendBtn');
  btn.disabled = true;

  appendAiMsg('user', msg);
  const thinking = appendAiMsg('assistant', '…', 'thinking');

  try {
    const res = await fetch('https://api.anthropic.com/v1/messages', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        model: 'claude-sonnet-4-20250514',
        max_tokens: 1000,
        system: `Sen "FinansBot" adında bir finans eğitim asistanısın. Ortaokul seviyesindeki öğrencilere (10-14 yaş) finans, para yönetimi, birikim, yatırım ve ekonomi konularında yardım ediyorsun. Türkçe konuş. Cevaplarını kısa, anlaşılır ve çocuklara uygun tut. Sadece finans konularında yardım et; başka konularda nazikçe reddet ve finansa yönlendir. Emoji kullanabilirsin.`,
        messages: [{ role: 'user', content: msg }]
      })
    });
    const data = await res.json();
    const reply = data.content?.[0]?.text || 'Bir hata oluştu, tekrar dene.';
    thinking.textContent = reply;
    thinking.classList.remove('thinking');
  } catch(e) {
    thinking.textContent = 'Bağlantı hatası, lütfen tekrar dene.';
    thinking.classList.remove('thinking');
  }

  btn.disabled = false;
  scrollAiToBottom();
}

function appendAiMsg(role, text, cls) {
  const div = document.createElement('div');
  div.className = 'ai-msg ' + role + (cls ? ' ' + cls : '');
  div.textContent = text;
  document.getElementById('aiMessages').appendChild(div);
  scrollAiToBottom();
  return div;
}

function scrollAiToBottom() {
  const el = document.getElementById('aiMessages');
  if (el) el.scrollTop = el.scrollHeight;
}

/* ══ BAŞLAT ══ */
document.querySelectorAll('.page:not(.active)').forEach(p=>p.style.display='none');
drawRoadmap();
</script>
</body>
</html>
