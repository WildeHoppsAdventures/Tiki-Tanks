<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<title>Tiki Tanks: Chronicle Reconstruction — v5.4B-Fix</title>
<script>
// Early Anti-Black-Screen Boot Guard & 1600ms Watchdog
(function(){
  window.__TT_BOOTED__ = false;
  function showBootErr(msg, src, line) {
    var b = document.getElementById('boot-error-banner');
    var t = document.getElementById('boot-error-text');
    if (b && t) {
      t.textContent = String(msg || 'Unknown boot error') + (line ? ' (Line ' + line + ')' : '');
      b.style.display = 'flex';
    }
  }
  window.onerror = function(msg, src, line) { showBootErr(msg, src, line); return false; };
  window.onunhandledrejection = function(ev) {
    var r = ev && ev.reason ? (ev.reason.message || String(ev.reason)) : 'Unhandled Promise Rejection';
    showBootErr(r, '', '');
  };
  setTimeout(function() {
    if (!window.__TT_BOOTED__) {
      showBootErr('Game script failed to complete Frame-1 boot within 1600ms. Tap Reset Save & Reload.', '', '');
    }
  }, 1600);
})();
</script>
<style>
:root {
  --bg:#070b14; --panel:rgba(13,19,33,0.94); --border:rgba(148,163,184,0.28);
  --text:#f1f5f9; --muted:#94a3b8; --gold:#f5b841; --cyan:#38bdf8;
  --purp:#a855f7; --mag:#ec4899; --green:#22c55e; --red:#ef4444; --amber:#f59e0b;
}
* { box-sizing:border-box; -webkit-tap-highlight-color:transparent; user-select:none; }
html, body {
  margin:0; padding:0; width:100%; height:100%; overflow:hidden;
  background:var(--bg); color:var(--text);
  font-family:'Inter',-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,sans-serif;
}
#overworld-canvas {
  position:fixed; inset:0; width:100%; height:100%; display:block; z-index:1; background:#0b1220;
}
/* Boot Error Banner */
#boot-error-banner {
  position:fixed; inset:0; z-index:99999; display:none; align-items:center; justify-content:center;
  background:rgba(5,8,16,0.92); padding:20px;
}
.boot-err-card {
  width:min(92vw,380px); background:#111827; border:2px solid #ef4444; border-radius:16px;
  padding:18px; text-align:center; box-shadow:0 20px 60px rgba(0,0,0,0.85);
}
/* Top HUD */
#hud-top {
  position:fixed; top:0; left:0; right:0; z-index:40; padding:8px 8px 4px;
  display:flex; flex-direction:column; gap:5px; pointer-events:none;
  background:linear-gradient(180deg,rgba(7,11,20,0.88),rgba(7,11,20,0));
}
.hud-row { display:flex; flex-wrap:wrap; gap:5px; align-items:center; pointer-events:auto; }
.pill {
  padding:4px 9px; border-radius:999px; font-size:11px; font-weight:800;
  background:rgba(15,23,42,0.88); border:1px solid var(--border); color:var(--text);
  backdrop-filter:blur(6px);
}
.btn {
  padding:5px 9px; border-radius:9px; font-size:11px; font-weight:800; cursor:pointer;
  background:rgba(30,41,59,0.92); color:#f8fafc; border:1px solid rgba(148,163,184,0.35);
  display:inline-flex; align-items:center; justify-content:center; gap:4px;
  transition:transform 0.08s ease, filter 0.12s ease;
}
.btn:active { transform:scale(0.95); }
.btn.gold { background:linear-gradient(135deg,#f59e0b,#d97706); color:#111827; border-color:#fde68a; }
.btn.cyan { background:linear-gradient(135deg,#0284c7,#0369a1); border-color:#7dd3fc; }
.btn.purp { background:linear-gradient(135deg,#9333ea,#6b21a8); border-color:#d8b4fe; }
.btn.mag  { background:linear-gradient(135deg,#ec4899,#be185d); border-color:#fbcfe8; }
.btn.green{ background:linear-gradient(135deg,#16a34a,#15803d); border-color:#86efac; }
.btn.red  { background:linear-gradient(135deg,#dc2626,#991b1b); border-color:#fca5a5; }
.btn:disabled { opacity:0.42; pointer-events:none; }
#obj-bar {
  align-self:flex-start; pointer-events:auto; padding:4px 10px; border-radius:8px;
  background:rgba(15,23,42,0.85); border-left:3px solid var(--gold);
  font-size:11px; font-weight:700; color:#fde68a; max-width:94vw;
}
/* Non-Blocking Story Ready Banner */
#story-ready-banner {
  position:fixed; top:112px; left:50%; transform:translateX(-50%); z-index:45;
  display:none; flex-direction:column; align-items:center; gap:8px; width:min(92vw,390px);
  padding:12px 14px; border-radius:14px; text-align:center;
  background:linear-gradient(155deg,rgba(30,27,75,0.96),rgba(15,23,42,0.96));
  border:2px solid var(--gold); box-shadow:0 12px 36px rgba(0,0,0,0.75);
}
#story-ready-banner.show { display:flex; }
/* District Slide-in Banner */
#dist-banner {
  position:fixed; top:96px; left:50%; transform:translate(-50%,-20px); opacity:0;
  z-index:44; pointer-events:none; padding:8px 18px; border-radius:999px;
  background:rgba(10,15,28,0.92); border:1.5px solid var(--cyan); color:#e0f2fe;
  font-size:12px; font-weight:900; letter-spacing:0.12em; text-transform:uppercase;
  transition:all 0.35s ease;
}
#dist-banner.show { opacity:1; transform:translate(-50%,0); }
/* Mobile Controls */
#mobile-ctrls {
  position:fixed; bottom:14px; left:14px; right:14px; z-index:40;
  display:flex; justify-content:space-between; align-items:flex-end; pointer-events:none;
}
.dpad {
  display:grid; grid-template-columns:repeat(3,42px); grid-template-rows:repeat(3,42px);
  gap:4px; pointer-events:auto;
}
.dpad button {
  border-radius:10px; border:1px solid rgba(148,163,184,0.35);
  background:rgba(15,23,42,0.78); color:#fff; font-size:16px; font-weight:900;
}
.dpad button:active { background:rgba(56,189,248,0.45); }
#btn-interact {
  width:64px; height:64px; border-radius:50%; pointer-events:auto; font-size:12px; font-weight:900;
  background:linear-gradient(135deg,#f59e0b,#b45309); color:#111827; border:2px solid #fde68a;
  box-shadow:0 8px 24px rgba(0,0,0,0.6);
}
/* Toast */
#toast {
  position:fixed; bottom:92px; left:50%; transform:translateX(-50%); z-index:9900;
  padding:8px 14px; border-radius:10px; background:rgba(15,23,42,0.96);
  border:1.5px solid var(--gold); color:#fef3c7; font-size:12px; font-weight:800;
  opacity:0; pointer-events:none; transition:opacity 0.25s ease; max-width:92vw; text-align:center;
}
#toast.show { opacity:1; }
/* Duel Flash Transition */
#duel-flash {
  position:fixed; inset:0; z-index:9800; display:none; align-items:center; justify-content:center;
  background:radial-gradient(circle,#f5b841,#0b1120 75%); color:#fff;
  font-size:28px; font-weight:900; letter-spacing:0.18em; text-shadow:0 4px 20px #000;
}
#duel-flash.show { display:flex; }

/* ==================== FULL-SIZE 4x4 MASTER DUEL ARENA ==================== */
#duel-screen {
  position:fixed; inset:0; z-index:100; display:none; flex-direction:column;
  width:100vw; height:100dvh; background:radial-gradient(circle at 50% 45%,#162038,#060911 80%);
  overflow:hidden;
}
#duel-screen.open { display:flex; }
.d-hud {
  height:42px; min-height:42px; padding:0 8px; display:flex; align-items:center; justify-content:space-between;
  gap:6px; background:rgba(10,15,28,0.94); border-bottom:1px solid var(--border); font-size:11px; font-weight:800;
}
.d-hud.bot { border-bottom:none; border-top:1px solid var(--border); }
.d-log-bar {
  padding:4px 10px; font-size:11px; font-weight:700; color:#cbd5e1;
  background:rgba(15,23,42,0.9); border-bottom:1px solid rgba(148,163,184,0.2);
  white-space:nowrap; overflow:hidden; text-overflow:ellipsis; cursor:pointer;
}
.d-log-bar.exp { white-space:normal; max-height:110px; overflow-y:auto; }
#arena-board {
  flex:1; display:flex; flex-direction:column; justify-content:space-evenly;
  padding:4px 6px; gap:4px; overflow:hidden; transition:transform 0.25s ease;
}
#arena-board.view-3d { transform:perspective(820px) rotateX(16deg) scale(0.95); }
.d-row { display:grid; grid-template-columns:repeat(4,1fr); gap:5px; width:100%; }
.d-mid {
  display:flex; align-items:center; justify-content:space-between; gap:6px;
  padding:2px 6px; border-top:1px dashed rgba(148,163,184,0.25);
  border-bottom:1px dashed rgba(148,163,184,0.25); font-size:10.5px; font-weight:800;
}
.slot {
  position:relative; min-height:76px; border-radius:10px; border:1.5px solid rgba(148,163,184,0.28);
  background:rgba(15,23,42,0.72); display:flex; flex-direction:column; align-items:center;
  justify-content:center; padding:3px; overflow:hidden; cursor:pointer; text-align:center;
  transition:border-color 0.15s, box-shadow 0.15s;
}
@media (min-width:700px) { .slot { min-height:98px; } }
.slot.back { min-height:54px; background:rgba(15,23,42,0.52); }
.slot.r-C  { border-color:#94a3b8; } .slot.r-R  { border-color:#38bdf8; }
.slot.r-SR { border-color:#a855f7; } .slot.r-UR { border-color:#f5b841; }
.slot.r-GR { border-color:#ec4899; } .slot.r-L  { border-color:#fde047; box-shadow:0 0 12px rgba(250,204,21,0.45); }
.slot.targetable { border-color:#ef4444 !important; box-shadow:0 0 14px rgba(239,68,68,0.8) !important; }
.slot.can-atk { border-color:#22c55e !important; box-shadow:0 0 12px rgba(34,197,94,0.65) !important; }
.slot-art { position:absolute; inset:0; width:100%; height:100%; object-fit:cover; opacity:0.88; }
.slot-art.full { object-fit:contain; background:#090d16; }
.slot-ov {
  position:relative; z-index:2; width:100%; display:flex; flex-direction:column;
  align-items:center; justify-content:space-between; height:100%; pointer-events:none;
}
.slot-name {
  font-size:9.5px; font-weight:900; background:rgba(7,11,20,0.82); padding:1px 4px;
  border-radius:4px; max-width:96%; white-space:nowrap; overflow:hidden; text-overflow:ellipsis;
}
.slot-stats {
  font-size:9.5px; font-weight:900; background:rgba(7,11,20,0.86); padding:1px 5px;
  border-radius:5px; border:1px solid rgba(255,255,255,0.16);
}
.slot-insp {
  position:absolute; top:2px; right:2px; z-index:4; width:18px; height:18px; border-radius:50%;
  background:rgba(15,23,42,0.88); border:1px solid rgba(255,255,255,0.3); color:#fff;
  font-size:9px; display:flex; align-items:center; justify-content:center;
}
.slot-tag {
  position:absolute; top:2px; left:2px; z-index:4; padding:1px 4px; border-radius:4px;
  font-size:8.5px; font-weight:900; background:#ef4444; color:#fff;
}
.slot-tag.win { background:#16a34a; } .slot-tag.mut { background:#d97706; }
/* Collapsible Hand Tray */
#hand-wrap {
  background:rgba(9,14,26,0.96); border-top:1px solid var(--border); padding:4px 6px 6px;
  display:flex; flex-direction:column; gap:4px;
}
#hand-cards { display:flex; gap:6px; overflow-x:auto; padding-bottom:2px; }
#hand-wrap.collapsed #hand-cards { display:none; }
.hcard {
  position:relative; flex:0 0 82px; height:106px; border-radius:10px;
  border:1.5px solid var(--border); background:linear-gradient(160deg,#1e293b,#0f172a);
  padding:4px; display:flex; flex-direction:column; justify-content:space-between;
  align-items:center; text-align:center; cursor:pointer; overflow:hidden;
}
.hcard.sp-ready {
  border:2px solid var(--mag) !important;
  box-shadow:0 0 14px rgba(236,72,153,0.85), inset 0 0 10px rgba(236,72,153,0.35);
}
.sp-badge {
  position:absolute; top:2px; left:2px; right:2px; z-index:4; font-size:7.5px; font-weight:900;
  background:linear-gradient(90deg,#ec4899,#a855f7); color:#fff; border-radius:4px; padding:1px 2px;
}
/* Response Window */
#resp-bar {
  position:fixed; bottom:118px; left:50%; transform:translateX(-50%); z-index:500;
  width:min(94vw,420px); display:none; flex-direction:column; gap:8px; padding:12px;
  border-radius:14px; background:rgba(15,23,42,0.97); border:2px solid var(--cyan);
  box-shadow:0 16px 40px rgba(0,0,0,0.85);
}
#resp-bar.open { display:flex; }

/* Battle Juice & Ritual FX */
@keyframes arenaShakeSm { 0%,100%{transform:translate(0,0)} 25%{transform:translate(-4px,3px)} 50%{transform:translate(4px,-3px)} 75%{transform:translate(-3px,-2px)} }
@keyframes arenaShakeLg { 0%,100%{transform:translate(0,0)} 15%{transform:translate(-9px,6px) rotate(-0.6deg)} 35%{transform:translate(9px,-6px) rotate(0.6deg)} 60%{transform:translate(-6px,-4px)} 80%{transform:translate(5px,3px)} }
.shake-sm { animation:arenaShakeSm 0.24s ease; }
.shake-lg { animation:arenaShakeLg 0.42s ease; }
#fx-layer { position:fixed; inset:0; z-index:4500; pointer-events:none; overflow:hidden; }
.fx-float {
  position:fixed; left:0; top:0; transform:translate(-50%,-50%); font-size:15px; font-weight:900;
  white-space:nowrap; text-shadow:0 2px 8px #000, 0 0 12px currentColor;
  animation:fxFloatUp 0.95s cubic-bezier(0.2,0.8,0.2,1) forwards;
}
@keyframes fxFloatUp {
  0%{opacity:0;transform:translate(-50%,-20%) scale(0.7)}
  20%{opacity:1;transform:translate(-50%,-60%) scale(1.12)}
  80%{opacity:1;transform:translate(-50%,-120%) scale(1)}
  100%{opacity:0;transform:translate(-50%,-155%) scale(0.9)}
}
.fx-dmg{color:#f87171} .fx-ko{color:#ef4444;font-size:18px} .fx-buff{color:#4ade80}
.fx-debuff{color:#fb923c} .fx-sp{color:#f472b6} .fx-guard{color:#38bdf8} .fx-gold{color:#fbbf24}
.slot.fx-hit{box-shadow:0 0 22px #ef4444 !important;border-color:#ef4444 !important}
.slot.fx-guard{box-shadow:0 0 20px #38bdf8 !important;border-color:#38bdf8 !important}
.slot.fx-buff{box-shadow:0 0 20px #f5b841 !important;border-color:#f5b841 !important}
.slot.fx-sp{box-shadow:0 0 24px #ec4899 !important;border-color:#f472b6 !important}
.slot.fx-grapple{box-shadow:0 0 22px #fb923c !important;border-color:#fb923c !important}
.fx-slash-bar {
  position:absolute; inset:-20%; pointer-events:none; z-index:9;
  background:linear-gradient(125deg,transparent 42%,rgba(255,255,255,0.95) 49%,rgba(248,113,113,0.9) 51%,transparent 58%);
  animation:fxSlash 0.28s ease-out forwards;
}
@keyframes fxSlash { from{transform:translate(-60%,-60%)} to{transform:translate(60%,60%);opacity:0} }
.vit-dmg { color:#f87171 !important; text-shadow:0 0 12px #ef4444; }
.vit-heal { color:#4ade80 !important; text-shadow:0 0 12px #22c55e; }

/* Cinematic Project Override Ritual Overlay (z-index: 10050) */
#ritual-overlay {
  position:fixed; inset:0; z-index:10050; display:none; flex-direction:column;
  align-items:center; justify-content:center; padding:18px; text-align:center; overflow:hidden;
  background:radial-gradient(circle at 50% 50%,#2b104a,#07050c 72%);
}
#ritual-overlay.open { display:flex; }
.rit-vortex {
  position:absolute; width:140vmax; height:140vmax; pointer-events:none; opacity:0.35;
  background:conic-gradient(from 0deg,transparent,#a855f7,transparent,#f5b841,transparent,#ec4899,transparent);
  animation:ritSpin 6s linear infinite;
}
@keyframes ritSpin { from{transform:rotate(0deg)} to{transform:rotate(360deg)} }
.rit-content { position:relative; z-index:2; width:100%; max-width:420px; display:flex; flex-direction:column; align-items:center; gap:14px; }
.rit-tri { display:flex; justify-content:center; gap:12px; flex-wrap:wrap; }
.rit-sac-card {
  width:84px; height:114px; border-radius:12px; border:2px solid #c084fc;
  background:linear-gradient(160deg,#2e1065,#0f172a); display:flex; flex-direction:column;
  align-items:center; justify-content:center; gap:4px; padding:6px;
  box-shadow:0 0 20px rgba(168,85,247,0.65); transition:all 0.4s ease;
}
.rit-sac-card.dissolve { transform:scale(0.25) translateY(-30px); opacity:0; filter:brightness(2.5); }
.rit-apex-card {
  width:210px; aspect-ratio:5/7; border-radius:16px; border:2.5px solid var(--gold);
  background:linear-gradient(155deg,#3b0764,#0b0f1e 55%,#7c2d12);
  box-shadow:0 0 45px rgba(245,184,65,0.75), 0 0 80px rgba(168,85,247,0.6);
  display:flex; flex-direction:column; align-items:center; justify-content:center; overflow:hidden;
  animation:ritSlam 0.45s cubic-bezier(0.15,0.9,0.25,1.15);
}
@keyframes ritSlam { from{transform:scale(1.85);opacity:0} to{transform:scale(1);opacity:1} }
.rit-apex-card img { width:100%; height:100%; object-fit:contain; }
.rit-flash { position:absolute; inset:0; z-index:5; background:#fff; pointer-events:none; animation:ritFlashOut 0.6s ease-out forwards; }
@keyframes ritFlashOut { from{opacity:0.95} to{opacity:0} }

/* Universal Foil Card Preview Modal (z-index: 9999) */
#card-preview-modal {
  position:fixed; inset:0; z-index:9999; display:none; align-items:center; justify-content:center;
  background:rgba(4,7,14,0.84); backdrop-filter:blur(6px); padding:14px;
}
#card-preview-modal.open { display:flex; }
#cp-box {
  width:min(92vw,370px); max-height:92dvh; overflow-y:auto;
  background:linear-gradient(160deg,#1e293b,#0b1120 65%,#1e1b4b);
  border:2px solid var(--gold); border-radius:18px; padding:14px; display:flex; flex-direction:column; gap:9px;
  box-shadow:0 20px 60px rgba(0,0,0,0.9), 0 0 24px rgba(245,184,65,0.28);
}
.cp-art-frame {
  width:100%; aspect-ratio:5/6; max-height:260px; border-radius:12px; overflow:hidden;
  background:radial-gradient(circle,#1e293b,#070b14); border:1px solid var(--border);
  display:flex; align-items:center; justify-content:center; position:relative;
}
.cp-art-frame img { width:100%; height:100%; object-fit:contain; }

/* Cutscene Overlay (z-index: 8500) */
#cutscene-overlay {
  position:fixed; inset:0; z-index:8500; display:none; flex-direction:column;
  justify-content:space-between; padding:18px;
  background:radial-gradient(circle at 50% 35%,rgba(22,30,52,0.94),rgba(5,8,15,0.98));
}
#cutscene-overlay.open { display:flex; }
.cs-box {
  width:min(94vw,540px); margin:0 auto; background:rgba(15,23,42,0.96);
  border:2px solid var(--gold); border-radius:16px; padding:14px; display:flex; flex-direction:column; gap:10px;
}
.vintage-card {
  width:150px; height:210px; border-radius:14px; border:2px solid #a855f7; margin:0 auto;
  background:linear-gradient(145deg,#1e1b4b,#0f172a 60%,#3b0764);
  box-shadow:0 0 32px rgba(168,85,247,0.55); display:flex; flex-direction:column;
  align-items:center; justify-content:center; gap:6px; position:relative; overflow:hidden;
}
.vintage-card::after {
  content:''; position:absolute; inset:-40%; background:linear-gradient(120deg,transparent 35%,rgba(192,132,252,0.35) 50%,transparent 65%);
  animation:sheen 2.8s linear infinite;
}
@keyframes sheen { from{transform:translateX(-60%)} to{transform:translateX(60%)} }

/* Generic Modal Overlay (z-index: 7000) */
#modal-overlay {
  position:fixed; inset:0; z-index:7000; display:none; align-items:center; justify-content:center;
  background:rgba(4,7,14,0.82); backdrop-filter:blur(5px); padding:12px;
}
#modal-overlay.open { display:flex; }
.modal-card {
  width:min(95vw,560px); max-height:88dvh; display:flex; flex-direction:column;
  background:#0f172a; border:1.5px solid var(--border); border-radius:16px; overflow:hidden;
  box-shadow:0 24px 60px rgba(0,0,0,0.85);
}
.modal-hdr {
  padding:12px 14px; background:rgba(15,23,42,0.98); border-bottom:1px solid var(--border);
  display:flex; align-items:center; justify-content:space-between; font-weight:900; font-size:14px;
}
.modal-body { padding:12px 14px; overflow-y:auto; display:flex; flex-direction:column; gap:10px; font-size:12.5px; }
.grid-2 { display:grid; grid-template-columns:repeat(2,1fr); gap:8px; }
.grid-3 { display:grid; grid-template-columns:repeat(3,1fr); gap:6px; }
.card-row {
  display:flex; align-items:center; justify-content:space-between; gap:8px; padding:8px 10px;
  border-radius:10px; background:rgba(30,41,59,0.65); border:1px solid var(--border);
}
</style>
</head>
<body>

<!-- Boot Error Banner (Guaranteed Anti-Black-Screen Fallback) -->
<div id="boot-error-banner">
  <div class="boot-err-card">
    <div style="font-size:16px;font-weight:900;color:#f87171;margin-bottom:8px;">⚠️ Tiki Tanks Boot / Runtime Error</div>
    <div id="boot-error-text" style="font-size:12px;color:#e2e8f0;background:#070b14;padding:10px;border-radius:8px;margin-bottom:14px;word-break:break-word;"></div>
    <button class="btn red" style="width:100%;padding:10px;font-size:13px;" onclick="try{localStorage.clear();}catch(e){} location.reload();">Reset Save &amp; Reload</button>
  </div>
</div>

<!-- HD-2D Overworld Canvas -->
<canvas id="overworld-canvas"></canvas>

<!-- Top HUD -->
<div id="hud-top">
  <div class="hud-row">
    <div class="pill" id="hud-dist">SECTOR 8</div>
    <div class="pill" id="hud-crowns">👑 400</div>
    <div class="pill" style="color:#f5b841;border-color:rgba(245,184,65,0.45);">v5.4B-Fix</div>
    <button class="btn purp" id="btn-story">📖 Story</button>
    <button class="btn cyan" id="btn-deck">🔒 Deck (20)</button>
    <button class="btn gold" id="btn-art">🖼️ Art</button>
    <button class="btn" id="btn-sprites">✨ Sprites</button>
    <button class="btn" id="btn-wardrobe">🧥 Fit</button>
    <button class="btn" id="btn-save">💾 Save</button>
    <button class="btn" id="btn-map">🗺️ Map</button>
  </div>
  <div class="hud-row">
    <button class="btn" id="tog-follow">🟣 Follow: ON</button>
    <button class="btn" id="tog-sfx">🔊 SFX: ON</button>
    <button class="btn" id="tog-bgm">🎵 BGM: ON</button>
    <button class="btn" id="tog-fx">✨ FX: ON</button>
  </div>
  <div id="obj-bar">Objective: Explore Sector 8 or begin Prologue: The Discovery.</div>
</div>

<!-- Floating Non-Blocking Story Ready Banner -->
<div id="story-ready-banner">
  <div style="font-size:12px;font-weight:900;color:var(--gold);letter-spacing:0.06em;">✨ STORY READY — Prologue: The Discovery</div>
  <div style="font-size:11px;color:#cbd5e1;">Live HD-2D Sector 8 is active below. Launch Revised Story Script 1.1 or explore freely.</div>
  <div style="display:flex;gap:8px;width:100%;justify-content:center;">
    <button class="btn gold" id="btn-start-prologue">▶ Begin Prologue</button>
    <button class="btn" id="btn-skip-freeroam">Skip to Free Roam</button>
  </div>
</div>

<!-- District Nameplate Banner -->
<div id="dist-banner">SECTOR 8 — RUST-LANES</div>

<!-- Mobile Controls -->
<div id="mobile-ctrls">
  <div class="dpad">
    <div></div><button id="dp-up">▲</button><div></div>
    <button id="dp-left">◀</button><button id="dp-mid">●</button><button id="dp-right">▶</button>
    <div></div><button id="dp-down">▼</button><div></div>
  </div>
  <button id="btn-interact">ACT</button>
</div>

<!-- Full-Size 4x4 Master Duel Arena -->
<div id="duel-screen">
  <div id="fx-layer"></div>
  <div class="d-hud">
    <div style="display:flex;align-items:center;gap:6px;">
      <span id="d-ename" style="color:#fca5a5;">Opponent</span>
      <span id="d-evit" style="color:var(--gold);">❤️ 8000</span>
    </div>
    <div style="display:flex;align-items:center;gap:6px;">
      <span id="d-een" style="color:var(--cyan);">⚡ 2/2</span>
      <span id="d-edeck" style="color:var(--muted);">🂠 15</span>
      <button class="btn" id="d-egy-btn" style="padding:2px 6px;font-size:10px;">🪦 0</button>
      <button class="btn red" id="d-forfeit" style="padding:2px 6px;font-size:10px;">✕</button>
    </div>
  </div>
  <div class="d-log-bar" id="d-log">Duel initialized. Tap to expand battle log.</div>
  <div id="arena-board">
    <div class="d-row" id="row-eb"></div>
    <div class="d-row" id="row-ef"></div>
    <div class="d-mid">
      <div id="d-phase" style="color:var(--gold);">T1 · M1</div>
      <button class="btn purp" id="d-field-pill" style="padding:2px 8px;font-size:10px;">🏟️ No Field</button>
      <div style="display:flex;gap:4px;">
        <button class="btn" id="d-view-tog" style="padding:2px 7px;font-size:10px;">📐 Flat</button>
        <button class="btn gold" id="d-next-phase" style="padding:2px 9px;font-size:10px;">Next Phase ▶</button>
      </div>
    </div>
    <div class="d-row" id="row-pf"></div>
    <div class="d-row" id="row-pb"></div>
  </div>
  <div id="hand-wrap">
    <div style="display:flex;justify-content:space-between;align-items:center;font-size:10.5px;font-weight:800;">
      <span id="d-hand-lbl">Hand (5)</span>
      <div style="display:flex;gap:5px;">
        <span id="d-tgt-hint" style="color:#f87171;"></span>
        <button class="btn" id="d-hand-tog" style="padding:2px 7px;font-size:10px;">▼ Hand</button>
      </div>
    </div>
    <div id="hand-cards"></div>
  </div>
  <div class="d-hud bot">
    <div style="display:flex;align-items:center;gap:6px;">
      <span style="color:#7dd3fc;">Switch</span>
      <span id="d-pvit" style="color:var(--green);">❤️ 8000</span>
    </div>
    <div style="display:flex;align-items:center;gap:6px;">
      <span id="d-pen" style="color:var(--cyan);">⚡ 2/2</span>
      <span id="d-pdeck" style="color:var(--muted);">🂠 15</span>
      <button class="btn" id="d-pgy-btn" style="padding:2px 6px;font-size:10px;">🪦 0</button>
    </div>
  </div>
</div>

<!-- 10.0s Auto-Pausing Response Window -->
<div id="resp-bar">
  <div style="display:flex;justify-content:space-between;align-items:center;">
    <span style="font-size:12px;font-weight:900;color:var(--cyan);">⚡ RESPONSE WINDOW</span>
    <span id="resp-timer" style="font-size:12px;font-weight:900;color:var(--gold);">10.0s</span>
  </div>
  <div id="resp-desc" style="font-size:11.5px;color:#e2e8f0;">Activate a Counter?</div>
  <div id="resp-acts" style="display:flex;flex-wrap:wrap;gap:6px;"></div>
</div>

<!-- Cinematic Project Override Ritual Overlay (z-index: 10050) -->
<div id="ritual-overlay">
  <div class="rit-vortex"></div>
  <div class="rit-content" id="rit-stage"></div>
</div>

<!-- Universal Foil Card Preview Modal (z-index: 9999) -->
<div id="card-preview-modal">
  <div id="cp-box">
    <div style="display:flex;justify-content:space-between;align-items:center;gap:8px;">
      <div id="cp-title" style="font-size:14px;font-weight:900;color:var(--gold);">Card Name</div>
      <button class="btn" id="cp-close">✕</button>
    </div>
    <div id="cp-meta" style="font-size:11px;color:var(--cyan);font-weight:800;"></div>
    <div class="cp-art-frame" id="cp-art-frame"></div>
    <div id="cp-rules" style="font-size:12px;line-height:1.45;color:#e2e8f0;background:rgba(15,23,42,0.85);padding:10px;border-radius:10px;border:1px solid var(--border);"></div>
    <div style="display:flex;gap:6px;flex-wrap:wrap;">
      <button class="btn" id="cp-view-mode" style="font-size:10.5px;">🖼️ Full Print View</button>
      <button class="btn" id="cp-change-art" style="font-size:10.5px;">📷 Change Art</button>
    </div>
    <div id="cp-acts" style="display:flex;flex-wrap:wrap;gap:6px;"></div>
  </div>
</div>

<!-- JRPG Cutscene & Credits Overlay (z-index: 8500) -->
<div id="cutscene-overlay">
  <div style="display:flex;justify-content:space-between;align-items:center;">
    <div id="cs-hdr" style="font-size:11px;font-weight:900;letter-spacing:0.14em;color:var(--gold);">PROLOGUE</div>
    <button class="btn" id="cs-skip">Skip ▶▶</button>
  </div>
  <div id="cs-visual" style="flex:1;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:12px;text-align:center;"></div>
  <div class="cs-box" id="cs-box">
    <div style="display:flex;align-items:center;gap:10px;">
      <div id="cs-port" style="width:48px;height:48px;border-radius:10px;background:#1e293b;border:1.5px solid var(--gold);display:flex;align-items:center;justify-content:center;font-size:24px;overflow:hidden;flex-shrink:0;"></div>
      <div style="flex:1;">
        <div id="cs-spk" style="font-size:12px;font-weight:900;color:var(--gold);margin-bottom:3px;">Speaker</div>
        <div id="cs-txt" style="font-size:13px;line-height:1.45;color:#f8fafc;"></div>
      </div>
    </div>
    <div id="cs-choices" style="display:flex;flex-wrap:wrap;gap:6px;justify-content:flex-end;"></div>
  </div>
</div>

<!-- Generic Modal Overlay (z-index: 7000) -->
<div id="modal-overlay">
  <div class="modal-card">
    <div class="modal-hdr">
      <span id="m-title">Menu</span>
      <button class="btn" id="m-close">✕</button>
    </div>
    <div class="modal-body" id="m-body"></div>
  </div>
</div>

<div id="duel-flash">⚔ DUEL START!</div>
<div id="toast"></div>

<script>
(() => {
  'use strict';

  /* ==================== 1. CONSTANTS & CANON CARD DATABASE ==================== */
  const SAVE_KEY = 'tiki_tanks_save_v5';
  const DUEL_RULES = { startVit:8000, startEn:2, enPerTurn:1, maxEn:10, startHand:5 };

  // Strict Canon-Only Card Database (Rarities strictly C, R, SR, UR, GR, L; Non-Cores strictly 0E)
  const CARDS = {
    // Squad Zero Founding Deck v1.0 (Exact 20 Cards)
    'TT-001':{ id:'TT-001', name:'Juggernaut', type:'CORE', faction:'Squad Zero', rarity:'UR', cost:1, atk:1400, def:1600, ico:'🟣', text:'Dark Slash (2E, OPT): +400 ATK & Piercing until End Phase.' },
    'TT-002':{ id:'TT-002', name:'Scrap', type:'CORE', faction:'Squad Zero', rarity:'SR', cost:1, atk:1000, def:1600, ico:'🟠', text:'Magnetic Grapple (0E, OPT): Target 1 opposing frontline Core; return it to hand & draw 1 card. Magnetic Crush (2E): Target 1 opposing Core; -500 DEF.' },
    'TT-003':{ id:'TT-003', name:'Ravage', type:'CORE', faction:'Squad Zero', rarity:'SR', cost:1, atk:1400, def:1200, ico:'🩷', text:'Predatory Entry (0E, OPT, Free of NS): If you control another Squad Zero Core, Special Summon from hand in ATK or DEF. Predatory Surge (1E, OPT): +300 ATK until End Phase.' },
    'TT-101':{ id:'TT-101', name:'Overclock Pulse', type:'TACT_SUPPORT', faction:'Squad Zero', rarity:'R', cost:0, ico:'⚡', effect:'OVERCLOCK_PULSE', text:'0E: Target/boost all your Frontline Cores +300 ATK this turn.' },
    'TT-102':{ id:'TT-102', name:'Scrapyard Salvage', type:'TACT_SUPPORT', faction:'Squad Zero', rarity:'R', cost:0, ico:'♻️', effect:'SCRAPYARD_SALVAGE', text:'0E: Recover 1 Core from your Graveyard to your hand.' },
    'TT-103':{ id:'TT-103', name:'Rust-Lane Ambush', type:'TACT_SUPPORT', faction:'Squad Zero', rarity:'C', cost:0, ico:'🎯', effect:'RUST_AMBUSH', text:'0E: Deal 400 direct damage (Turn 2+) and reduce opposing Frontline DEF by 300.' },
    'TT-104':{ id:'TT-104', name:'Emergency Patch', type:'TACT_SUPPORT', faction:'Squad Zero', rarity:'C', cost:0, ico:'🩹', effect:'EMERGENCY_PATCH', text:'0E: Restore 800 Vitality and draw 1 card.' },
    'TT-105':{ id:'TT-105', name:'Core Sync', type:'TACT_SUPPORT', faction:'Squad Zero', rarity:'SR', cost:0, ico:'🔗', effect:'CORE_SYNC', text:'0E: Gain +1 Energy this turn and draw 1 card.' },
    'TT-201':{ id:'TT-201', name:'Spark Deflect', type:'COUNTER', faction:'Squad Zero', rarity:'R', cost:0, ico:'🛡️', trigger:'ON_ATTACK', effect:'SPARK_DEFLECT', text:'0E Counter (On Attack): Negate the attack and deal 300 recoil damage.' },
    'TT-202':{ id:'TT-202', name:'Alloy Brace', type:'COUNTER', faction:'Squad Zero', rarity:'C', cost:0, ico:'🧱', trigger:'ON_ATTACK', effect:'ALLOY_BRACE', text:'0E Counter (On Attack): All your Frontline Cores gain +500 DEF until End Phase.' },
    'TT-203':{ id:'TT-203', name:'Scrap Counter', type:'COUNTER', faction:'Squad Zero', rarity:'R', cost:0, ico:'⚙️', trigger:'ON_CORE_DESTROYED', effect:'SCRAP_COUNTER', text:'0E Counter (Core Destroyed): Draw 2 cards.' },
    'TT-204':{ id:'TT-204', name:'Ambush Jammer', type:'COUNTER', faction:'Squad Zero', rarity:'C', cost:0, ico:'📡', trigger:'ON_ATTACK', effect:'AMBUSH_JAMMER', text:'0E Counter (On Attack): Negate the attack and end the opponent\'s attack.' },
    'TT-205':{ id:'TT-205', name:'Total Meltdown', type:'COUNTER', faction:'Squad Zero', rarity:'SR', cost:0, ico:'💥', trigger:'ON_CORE_DESTROYED', effect:'TOTAL_MELTDOWN', text:'0E Counter (Core Destroyed): Destroy the strongest opposing Frontline Core.' },
    'TT-301':{ id:'TT-301', name:'Sector 8 Scrapyard', type:'FIELD', faction:'Squad Zero', rarity:'R', cost:0, ico:'🏭', fieldBuff:{ faction:'Squad Zero', atk:200, def:200 }, text:'0E Field: All Squad Zero Cores gain +200 ATK / +200 DEF.' },
    'TT-302':{ id:'TT-302', name:'Rain-Slicked Alley', type:'FIELD', faction:'Squad Zero', rarity:'R', cost:0, ico:'🌧️', fieldBuff:{ faction:'Squad Zero', atk:300, def:0 }, text:'0E Field: All Squad Zero Cores gain +300 ATK.' },

    // Canon Faction Cores (Team Elite, Team Anvil, Outlaws, Team Eclipse, Vance Military)
    'TT-004':{ id:'TT-004', name:'Aegis', type:'CORE', faction:'Team Elite', rarity:'UR', cost:1, atk:1400, def:1600, ico:'🛡️', guardOnce:true, text:'Sentinel Guard: First time each turn Aegis would be destroyed by battle, negate it.' },
    'TT-005':{ id:'TT-005', name:'Orion', type:'CORE', faction:'Team Elite', rarity:'SR', cost:1, atk:1400, def:1000, ico:'🌟', piercing:true, text:'Starlight Lance: Deals Piercing battle damage against Defense-position Cores.' },
    'TT-006':{ id:'TT-006', name:'Bulwark', type:'CORE', faction:'Team Elite', rarity:'R', cost:2, atk:1600, def:1600, ico:'🏰', text:'Fortress Line: High-armor Team Elite Frontline Anchor.' },
    'TT-007':{ id:'TT-007', name:'Forge', type:'CORE', faction:'Team Anvil', rarity:'UR', cost:2, atk:1800, def:1800, ico:'🔨', piercing:true, text:'Anvil Hammer: Deals Piercing damage through Defense.' },
    'TT-008':{ id:'TT-008', name:'Piston', type:'CORE', faction:'Team Anvil', rarity:'SR', cost:1, atk:1600, def:1400, ico:'⚙️', text:'Hydraulic Drive: Heavy Anvil striker.' },
    'TT-009':{ id:'TT-009', name:'Crucible', type:'CORE', faction:'Team Anvil', rarity:'R', cost:1, atk:1400, def:1400, ico:'🔥', burnOnKill:300, text:'Smelt Burn: Deals 300 burn damage on battle KO.' },
    'TT-010':{ id:'TT-010', name:'Ripper', type:'CORE', faction:'The Outlaws', rarity:'SR', cost:1, atk:1600, def:1000, ico:'🗡️', text:'Street Fang: Aggressive Outlaw vanguard.' },
    'TT-011':{ id:'TT-011', name:'Wraith', type:'CORE', faction:'The Outlaws', rarity:'SR', cost:1, atk:1300, def:1100, ico:'👻', directStrike:true, text:'Phantom Bypass: Can attack directly for half ATK even if opponent controls Cores.' },
    'TT-012':{ id:'TT-012', name:'Rook', type:'CORE', faction:'The Outlaws', rarity:'R', cost:2, atk:1500, def:1700, ico:'♜', text:'Alley Fortress: Heavy Outlaw defender.' },
    'TT-013':{ id:'TT-013', name:'Jinx', type:'CORE', faction:'Team Eclipse', rarity:'SR', cost:1, atk:1400, def:1300, ico:'🃏', burnOnKill:400, text:'Hex Spark: Deals 400 damage when destroying a Core.' },
    'TT-015':{ id:'TT-015', name:'Hazard', type:'CORE', faction:'Team Eclipse', rarity:'SR', cost:2, atk:1700, def:1500, ico:'☣️', piercing:true, text:'Toxic Surge: Deals Piercing damage.' },
    'TT-016':{ id:'TT-016', name:'Oberon', type:'CORE', faction:'Team Eclipse', rarity:'UR', cost:2, atk:1900, def:1700, ico:'🌙', guardOnce:true, text:'Eclipse Sovereign: Negates first battle destruction each turn.' },
    'TT-M01':{ id:'TT-M01', name:'Military Command Center', type:'FIELD', faction:'Spire', rarity:'UR', cost:0, ico:'🏛️', fieldBuff:{ faction:'Spire', atk:300, def:300 }, text:'0E Field: All Spire Military Cores gain +300 ATK / +300 DEF.' },
    'TT-014':{ id:'TT-014', name:'Null-Vanguard', type:'CORE', faction:'Spire', rarity:'UR', cost:2, atk:1600, def:1600, ico:'🤖', piercing:true, text:'Vance Military Core: Piercing precision unit.' },
    'TT-014L':{ id:'TT-014L', name:'APEX-NULL', type:'CORE', faction:'Spire', rarity:'GR', cost:3, atk:2000, def:1800, ico:'🦾', guardOnce:true, piercing:true, text:'Director Vance\'s Supreme Military Core: Piercing & 1x/turn Battle Guard.' },

    // Booster Pack 01 (10 Cards)
    'BP1-001':{ id:'BP1-001', name:'Ward-Rat', type:'CORE', faction:'Booster 01', rarity:'C', cost:1, atk:1200, def:1000, ico:'🐀', text:'Nimble Outer Wards scout Core.' },
    'BP1-002':{ id:'BP1-002', name:'Rust-Hound', type:'CORE', faction:'Booster 01', rarity:'C', cost:1, atk:1300, def:900, ico:'🐕', text:'Fast rust-lane interceptor.' },
    'BP1-003':{ id:'BP1-003', name:'Volt-Sentry', type:'CORE', faction:'Booster 01', rarity:'R', cost:1, atk:1100, def:1500, ico:'🔋', text:'High-DEF perimeter guard.' },
    'BP1-004':{ id:'BP1-004', name:'Chrome-Striker', type:'CORE', faction:'Booster 01', rarity:'R', cost:2, atk:1700, def:1200, ico:'⚔️', text:'Heavy assault frame.' },
    'BP1-005':{ id:'BP1-005', name:'Arc-Welder', type:'CORE', faction:'Booster 01', rarity:'SR', cost:1, atk:1400, def:1400, ico:'⚡', burnOnKill:300, text:'Deals 300 burn damage on battle KO.' },
    'BP1-006':{ id:'BP1-006', name:'Aegis Prototype', type:'CORE', faction:'Booster 01', rarity:'SR', cost:2, atk:1500, def:1800, ico:'🛡️', guardOnce:true, text:'Negates first battle destruction each turn.' },
    'BP1-007':{ id:'BP1-007', name:'Nitro Boost', type:'TACT_SUPPORT', faction:'Booster 01', rarity:'R', cost:0, ico:'🚀', effect:'OVERCLOCK_PULSE', text:'0E: Boost all your Frontline Cores +300 ATK this turn.' },
    'BP1-008':{ id:'BP1-008', name:'Repair Bay', type:'TACT_SUPPORT', faction:'Booster 01', rarity:'C', cost:0, ico:'🔧', effect:'EMERGENCY_PATCH', text:'0E: Restore 800 Vitality and draw 1 card.' },
    'BP1-009':{ id:'BP1-009', name:'Static Wall', type:'COUNTER', faction:'Booster 01', rarity:'R', cost:0, ico:'🧱', trigger:'ON_ATTACK', effect:'ALLOY_BRACE', text:'0E Counter (On Attack): +500 DEF to your Frontline.' },
    'BP1-010':{ id:'BP1-010', name:'Energy Drain', type:'TACT_SUPPORT', faction:'Booster 01', rarity:'UR', cost:0, ico:'🌀', effect:'CORE_SYNC', text:'0E: Gain +1 Energy this turn and draw 1 card.' },

    // Operator Pack (3 Cards)
    'TT-401':{ id:'TT-401', name:'Switch: Iron Will', type:'OPERATOR', faction:'Squad Zero', rarity:'UR', cost:0, ico:'🧢', text:'0E Operator: All your Juggernaut Cores gain +300 ATK / +200 DEF.' },
    'TT-402':{ id:'TT-402', name:'Zara: Rapid Assault', type:'OPERATOR', faction:'Squad Zero', rarity:'UR', cost:0, ico:'⚡', text:'0E Operator: All your Ravage Cores gain +300 ATK; pay 1E (OPT) after Ravage destroys a Core by battle for +1 extra attack.' },
    'TT-403':{ id:'TT-403', name:'Mira: Field Mechanic', type:'OPERATOR', faction:'Squad Zero', rarity:'UR', cost:0, ico:'🔧', text:'0E Operator: All your Scrap Cores gain +300 DEF & Magnetic Crush costs 1E instead of 2E.' },

    // Endgame Project Override Rewards (NOT in Vance's deck)
    'TT-OVR':{ id:'TT-OVR', name:'Project Override', type:'TACT_SUPPORT', faction:'Override', rarity:'L', cost:0, ico:'👑', effect:'PROJECT_OVERRIDE', text:'0E Ritual Tact Support: Sacrifice 3 Cores on the field (up to 1 opposing Core) to Ritual Summon RIT-001 Juggernaut: Dark Slash!' },
    'RIT-001':{ id:'RIT-001', name:'Juggernaut: Dark Slash', type:'CORE', faction:'Override', rarity:'L', cost:3, atk:2400, def:2000, ico:'⚔️', piercing:true, guardOnce:true, text:'Apex Override Core (2400/2000): Piercing & 1x/turn Battle Guard.' }
  };

  const SQUAD_ZERO_DECK_20 = [
    'TT-001','TT-001','TT-001',
    'TT-002','TT-002',
    'TT-003','TT-003','TT-003',
    'TT-101','TT-102','TT-103','TT-104','TT-105',
    'TT-201','TT-202','TT-203','TT-204','TT-205',
    'TT-301','TT-302'
  ];
  const BP1_POOL = ['BP1-001','BP1-002','BP1-003','BP1-004','BP1-005','BP1-006','BP1-007','BP1-008','BP1-009','BP1-010'];
  const OP_POOL = ['TT-401','TT-402','TT-403'];
  const OVERRIDE_POOL = ['TT-001','TT-004','TT-007','TT-016','TT-401','TT-402','TT-403','TT-OVR'];

  const OUTFITS = [
    { id:'original', name:'Sector 8 Hoodie', col:'#38bdf8' },
    { id:'ward_runner', name:'Ward Runner Jacket (Ch. 4)', col:'#f59e0b' },
    { id:'coliseum', name:'Coliseum Challenger Fit (Ch. 5)', col:'#a855f7' },
    { id:'finalist', name:'Tournament Finalist Coat (Ch. 7)', col:'#ec4899' },
    { id:'champion', name:'Crown Champion Mantle (Ch. 8)', col:'#f5b841' }
  ];

  /* ==================== 2. STATE & SAFE STORAGE ==================== */
  let G = null;
  function makeDefaultStory(freeRoam) {
    return {
      step: freeRoam ? 'FREE_ROAM' : 'PROLOGUE_READY',
      propsChecked: {},
      miraDone: false, zaraDone: false, kadeCh2Done: false,
      goroDone: false, brakDone: false, vernaDone: false,
      entryExamDone: false, juggSecretSeen: false,
      roxyDone: false, zaneDone: false, kiraDone: false,
      trixieDone: false, silasDone: false, naomiDone: false,
      kadeCh6Done: false, kadeCh6Won: false,
      drillsDone: {}, tourneyRound: 0, vanceStage: 0, endingSeen: false
    };
  }
  function makeDefaultState() {
    const col = {};
    SQUAD_ZERO_DECK_20.forEach(id => { col[id] = (col[id] || 0) + 1; });
    return {
      version: '5.4B-Fix', dist: 'sector8', crowns: 400,
      anvilCleared: false, deckCap: 20,
      collection: col,
      deck: SQUAD_ZERO_DECK_20.slice(),
      outfit: 'original', unlockedOutfits: ['original'], wrapTier: 1,
      followOn: true, sfxOn: true, bgmOn: true, fxOn: true,
      artMode: 'crop',
      story: makeDefaultStory(false)
    };
  }
  function loadGame() {
    try {
      const raw = localStorage.getItem(SAVE_KEY);
      if (!raw) { G = makeDefaultState(); return; }
      const parsed = JSON.parse(raw);
      const def = makeDefaultState();
      G = Object.assign(def, parsed);
      G.story = Object.assign(makeDefaultStory(false), parsed.story || {});
      if (!Array.isArray(G.deck) || G.deck.length < 20) G.deck = SQUAD_ZERO_DECK_20.slice();
      if (!G.anvilCleared) {
        G.deck = SQUAD_ZERO_DECK_20.slice();
        G.deckCap = 20;
      }
    } catch(e) { G = makeDefaultState(); }
  }
  function saveGame() {
    try { localStorage.setItem(SAVE_KEY, JSON.stringify(G)); } catch(e) {}
  }

  /* ==================== 3. INDEXEDDB HELPERS (CARD ART & SPRITES) ==================== */
  const CARD_ART_CACHE = new Map();
  const SPRITE_CACHE = new Map();

  function openIDB(dbName, storeName) {
    return new Promise((resolve) => {
      try {
        if (!window.indexedDB) { resolve(null); return; }
        const req = indexedDB.open(dbName, 1);
        req.onupgradeneeded = () => {
          const db = req.result;
          if (!db.objectStoreNames.contains(storeName)) db.createObjectStore(storeName, { keyPath:'id' });
        };
        req.onsuccess = () => resolve(req.result);
        req.onerror = () => resolve(null);
      } catch(e) { resolve(null); }
    });
  }
  async function loadAllCardArt() {
    try {
      const db = await openIDB('TikiTanksCardArtDB', 'art');
      if (!db) return;
      const tx = db.transaction('art', 'readonly');
      const req = tx.objectStore('art').getAll();
      req.onsuccess = () => {
        (req.result || []).forEach(item => { if (item && item.id) CARD_ART_CACHE.set(item.id, item); });
      };
    } catch(e) {}
  }
  async function saveCardArtItem(id, dataUrl) {
    CARD_ART_CACHE.set(id, { id, dataUrl });
    try {
      const db = await openIDB('TikiTanksCardArtDB', 'art');
      if (!db) return;
      const tx = db.transaction('art', 'readwrite');
      tx.objectStore('art').put({ id, dataUrl });
    } catch(e) {}
  }
  async function loadAllSprites() {
    try {
      const db = await openIDB('TikiTanksSpritesDB', 'sprites');
      if (!db) return;
      const tx = db.transaction('sprites', 'readonly');
      const req = tx.objectStore('sprites').getAll();
      req.onsuccess = () => {
        (req.result || []).forEach(item => {
          if (item && item.id && item.dataUrl) {
            const img = new Image(); img.src = item.dataUrl;
            SPRITE_CACHE.set(item.id, { img, dataUrl:item.dataUrl });
          }
        });
      };
    } catch(e) {}
  }
  async function saveSpriteItem(id, dataUrl) {
    const img = new Image(); img.src = dataUrl;
    SPRITE_CACHE.set(id, { img, dataUrl });
    try {
      const db = await openIDB('TikiTanksSpritesDB', 'sprites');
      if (!db) return;
      const tx = db.transaction('sprites', 'readwrite');
      tx.objectStore('sprites').put({ id, dataUrl });
    } catch(e) {}
  }

  /* ==================== 4. LAZY iOS-SAFE WEB AUDIO SOUND ENGINE ==================== */
  const SoundEngine = (() => {
    let ac = null, bgmTimer = null, curTrack = 'sector8', step = 0, lastTick = 0;
    const TRACKS = {
      sector8:     { bpm:96,  wave:'triangle', bass:[146.8,146.8,130.8,110.0], mel:[293.7,349.2,440.0,329.6,293.7,261.6,220.0,261.6] },
      academy:     { bpm:114, wave:'sine',     bass:[130.8,146.8,164.8,196.0], mel:[523.3,587.3,659.3,784.0,659.3,587.3,523.3,440.0] },
      anvil_wards: { bpm:108, wave:'sawtooth', bass:[164.8,164.8,146.8,123.5], mel:[329.6,392.0,329.6,293.7,246.9,293.7,329.6,392.0] },
      battle:      { bpm:138, wave:'square',   bass:[196.0,196.0,174.6,155.6], mel:[392.0,466.2,523.3,587.3,523.3,466.2,392.0,349.2] },
      boss:        { bpm:146, wave:'sawtooth', bass:[130.8,130.8,123.5,116.5], mel:[261.6,311.1,392.0,370.0,311.1,261.6,246.9,311.1] },
      chronicle:   { bpm:80,  wave:'sine',     bass:[130.8,110.0,174.6,196.0], mel:[523.3,493.9,440.0,392.0,349.2,392.0,440.0,523.3] }
    };
    function unlock() {
      try {
        if (!ac) {
          const Ctx = window.AudioContext || window.webkitAudioContext;
          if (!Ctx) return null;
          ac = new Ctx();
        }
        if (ac.state === 'suspended') ac.resume().catch(() => {});
        if (G && G.bgmOn && !bgmTimer && curTrack) setBGM(curTrack);
        return ac;
      } catch(e) { return null; }
    }
    function tone(freq, dur, type, vol, slideTo) {
      if (!ac || ac.state !== 'running') return;
      try {
        const now = ac.currentTime;
        const o = ac.createOscillator(), g = ac.createGain();
        o.type = type || 'sine'; o.frequency.setValueAtTime(freq, now);
        if (slideTo) o.frequency.exponentialRampToValueAtTime(Math.max(20, slideTo), now + dur);
        g.gain.setValueAtTime(Math.max(0.0001, vol || 0.06), now);
        g.gain.exponentialRampToValueAtTime(0.0001, now + dur);
        o.connect(g); g.connect(ac.destination); o.start(now); o.stop(now + dur + 0.02);
      } catch(e) {}
    }
    function noise(dur, vol, hpFreq) {
      if (!ac || ac.state !== 'running') return;
      try {
        const len = Math.floor(ac.sampleRate * dur);
        const buf = ac.createBuffer(1, len, ac.sampleRate);
        const d = buf.getChannelData(0);
        for (let i = 0; i < len; i++) d[i] = Math.random() * 2 - 1;
        const src = ac.createBufferSource(); src.buffer = buf;
        const flt = ac.createBiquadFilter(); flt.type = 'highpass'; flt.frequency.value = hpFreq || 900;
        const g = ac.createGain();
        g.gain.setValueAtTime(vol || 0.07, ac.currentTime);
        g.gain.exponentialRampToValueAtTime(0.0001, ac.currentTime + dur);
        src.connect(flt); flt.connect(g); g.connect(ac.destination); src.start();
      } catch(e) {}
    }
    function play(name) {
      if (!G || !G.sfxOn || !ac) return;
      if (name === 'text_tick') {
        const n = performance.now(); if (n - lastTick < 55) return; lastTick = n;
        tone(620, 0.03, 'triangle', 0.03); return;
      }
      if (name === 'ui_tap') { tone(520, 0.04, 'sine', 0.04, 680); return; }
      if (name === 'portal') { tone(260, 0.22, 'sine', 0.07, 720); return; }
      if (name === 'alert') { tone(880, 0.08, 'square', 0.05); setTimeout(() => tone(1174, 0.14, 'square', 0.05), 75); return; }
      if (name === 'jugg_chirp') { tone(320, 0.09, 'triangle', 0.06, 480); setTimeout(() => tone(520, 0.12, 'triangle', 0.05, 420), 90); return; }
      if (name === 'card_draw') { noise(0.06, 0.05, 2200); tone(460, 0.05, 'triangle', 0.04, 620); return; }
      if (name === 'summon') { tone(130, 0.2, 'sawtooth', 0.1, 55); tone(440, 0.16, 'triangle', 0.06, 660); return; }
      if (name === 'sp_summon') { tone(280, 0.26, 'sawtooth', 0.09, 1080); setTimeout(() => tone(880, 0.2, 'sine', 0.08, 1320), 110); return; }
      if (name === 'spell') { tone(587, 0.11, 'sine', 0.06); setTimeout(() => tone(880, 0.16, 'sine', 0.06), 80); return; }
      if (name === 'counter_siren') { tone(740, 0.1, 'square', 0.07); setTimeout(() => tone(987, 0.13, 'square', 0.07), 110); return; }
      if (name === 'attack_slash') { noise(0.13, 0.09, 1400); tone(540, 0.11, 'sawtooth', 0.06, 180); return; }
      if (name === 'hit_light') { tone(160, 0.11, 'triangle', 0.09, 60); noise(0.07, 0.06, 600); return; }
      if (name === 'hit_heavy') { tone(110, 0.26, 'sawtooth', 0.14, 36); noise(0.16, 0.12, 400); return; }
      if (name === 'grapple') { tone(360, 0.16, 'sine', 0.07, 760); setTimeout(() => tone(780, 0.13, 'triangle', 0.06, 980), 130); return; }
      if (name === 'buff') { [440,554,659].forEach((f,i) => setTimeout(() => tone(f, 0.11, 'triangle', 0.05), i*55)); return; }
      if (name === 'debuff') { tone(310, 0.18, 'sawtooth', 0.06, 140); return; }
      if (name === 'pack_rip') { noise(0.15, 0.09, 2000); [523,659,784,1046].forEach((f,i) => setTimeout(() => tone(f, 0.16, 'triangle', 0.07), 100 + i*65)); return; }
      if (name === 'victory') { [523,659,784,659,1046].forEach((f,i) => setTimeout(() => tone(f, i===4?0.4:0.12, 'triangle', 0.08), i*105)); return; }
      if (name === 'defeat') { [392,349,311,261].forEach((f,i) => setTimeout(() => tone(f, 0.22, 'sine', 0.07), i*150)); return; }
      if (name === 'ritual_charge') { tone(70, 0.85, 'sawtooth', 0.1, 220); tone(220, 0.85, 'sine', 0.06, 660); return; }
      if (name === 'ritual_sacrifice') { tone(660, 0.13, 'triangle', 0.08, 280); noise(0.09, 0.07, 1800); return; }
      if (name === 'ritual_arrival') { tone(65, 0.65, 'sawtooth', 0.16, 32); noise(0.32, 0.14, 500); setTimeout(() => tone(523, 0.45, 'triangle', 0.1, 1046), 120); return; }
    }
    function stopBGM() { if (bgmTimer) { clearInterval(bgmTimer); bgmTimer = null; } }
    function setBGM(trackId) {
      curTrack = trackId;
      stopBGM();
      if (!G || !G.bgmOn || !ac || !TRACKS[trackId]) return;
      const tr = TRACKS[trackId];
      const ms = Math.round((60000 / tr.bpm) / 2);
      bgmTimer = setInterval(() => {
        if (!G || !G.bgmOn || document.hidden) return;
        const m = tr.mel[step % tr.mel.length];
        tone(m, ms / 1100, tr.wave, 0.028);
        if (step % 2 === 0) tone(tr.bass[(step / 2) % tr.bass.length], ms / 650, 'triangle', 0.036);
        step++;
      }, ms);
    }
    function districtBGM(distId) {
      if (distId === 'academy' || distId === 'training') return 'academy';
      if (distId === 'ironworks' || distId === 'wards') return 'anvil_wards';
      if (distId === 'spire') return 'boss';
      return 'sector8';
    }
    return { unlock, play, setBGM, stopBGM, districtBGM };
  })();

  /* ==================== 5. DISTRICTS & CANON NPCS (7 HD-2D DISTRICTS) ==================== */
  const DISTRICTS = {
    sector8: {
      id:'sector8', name:'SECTOR 8 — RUST-LANES', bg:'#0e1726', road:'#1e293b', accent:'#f59e0b', weather:'drizzle',
      buildings:[
        { x:0.06, y:0.12, w:0.24, h:0.18, roof:'#334155', wall:'#1e293b', sign:'STORAGE BAY' },
        { x:0.68, y:0.12, w:0.26, h:0.18, roof:'#3f3f46', wall:'#27272a', sign:'RUST-LANE APTS' }
      ],
      portals:[ { x:0.50, y:0.06, to:'academy', label:'⬆ Kaldora Academy' }, { x:0.94, y:0.55, to:'wards', label:'➡ Outer Wards' } ]
    },
    academy: {
      id:'academy', name:'KALDORA ACADEMY — GRAND PLAZA', bg:'#0f1e36', road:'#1e3a5f', accent:'#38bdf8', weather:'motes',
      buildings:[
        { x:0.08, y:0.10, w:0.32, h:0.17, roof:'#1d4ed8', wall:'#1e3a8a', sign:'VANCE BALCONY' },
        { x:0.60, y:0.10, w:0.32, h:0.17, roof:'#0369a1', wall:'#0c4a6e', sign:'TOURNAMENT DOOR' }
      ],
      portals:[
        { x:0.50, y:0.94, to:'sector8', label:'⬇ Sector 8' },
        { x:0.94, y:0.50, to:'ironworks', label:'➡ Ironworks' },
        { x:0.06, y:0.50, to:'training', label:'⬅ Training Facility' },
        { x:0.50, y:0.06, to:'coliseum', label:'⬆ Coliseum' }
      ]
    },
    ironworks: {
      id:'ironworks', name:'IRONWORKS DISTRICT — TEAM ANVIL', bg:'#1f130d', road:'#362218', accent:'#fb923c', weather:'embers',
      buildings:[
        { x:0.10, y:0.12, w:0.28, h:0.18, roof:'#7c2d12', wall:'#431407', sign:'ANVIL FOUNDRY' },
        { x:0.64, y:0.12, w:0.26, h:0.18, roof:'#78350f', wall:'#451a03', sign:'SALVAGE DESK' }
      ],
      portals:[ { x:0.06, y:0.50, to:'academy', label:'⬅ Academy' }, { x:0.50, y:0.94, to:'wards', label:'⬇ Outer Wards' } ]
    },
    wards: {
      id:'wards', name:'OUTER WARDS — GRAVES CARDS', bg:'#140e24', road:'#24193d', accent:'#ec4899', weather:'neon_rain',
      buildings:[
        { x:0.08, y:0.12, w:0.30, h:0.18, roof:'#831843', wall:'#500724', sign:'GRAVES CARDS' },
        { x:0.64, y:0.12, w:0.28, h:0.18, roof:'#4c1d95', wall:'#2e1065', sign:'OVERRIDE TERM' }
      ],
      portals:[ { x:0.06, y:0.55, to:'sector8', label:'⬅ Sector 8' }, { x:0.50, y:0.06, to:'ironworks', label:'⬆ Ironworks' } ]
    },
    coliseum: {
      id:'coliseum', name:'KALDORA COLISEUM — ARENA', bg:'#18102b', road:'#2b1e4a', accent:'#f5b841', weather:'motes',
      buildings:[
        { x:0.12, y:0.10, w:0.76, h:0.16, roof:'#92400e', wall:'#451a03', sign:'GRAND COLISEUM STAGE' }
      ],
      portals:[
        { x:0.50, y:0.94, to:'academy', label:'⬇ Academy' },
        { x:0.50, y:0.06, to:'spire', label:'⬆ The Spire' }
      ]
    },
    training: {
      id:'training', name:'ADVANCED TRAINING FACILITY', bg:'#0b1f29', road:'#163847', accent:'#22c55e', weather:'motes',
      buildings:[
        { x:0.15, y:0.12, w:0.70, h:0.16, roof:'#065f46', wall:'#064e3b', sign:'VAL GRAVES TACTICAL LAB' }
      ],
      portals:[ { x:0.94, y:0.50, to:'academy', label:'➡ Academy' } ]
    },
    spire: {
      id:'spire', name:'THE SPIRE — DIRECTOR VANCE', bg:'#160812', road:'#2b1022', accent:'#ef4444', weather:'embers',
      buildings:[
        { x:0.18, y:0.10, w:0.64, h:0.17, roof:'#7f1d1d', wall:'#450a0a', sign:'SPIRE COMMAND APEX' }
      ],
      portals:[ { x:0.50, y:0.94, to:'coliseum', label:'⬇ Coliseum' } ]
    }
  };

  function makeDeck(coreIds, count) {
    const out = [];
    const sup = ['TT-101','TT-104','TT-105','TT-201','TT-202','TT-204'];
    while (out.length < count) {
      out.push(coreIds[out.length % coreIds.length]);
      if (out.length < count && out.length % 3 === 0) out.push(sup[(out.length / 3) % sup.length]);
    }
    return out.slice(0, count);
  }

  const NPCS = [
    // Sector 8
    { id:'prop_equip', dist:'sector8', x:0.18, y:0.40, ico:'⚙️', name:'Old Equipment', kind:'prop', propKey:'equip' },
    { id:'prop_cont',  dist:'sector8', x:0.32, y:0.44, ico:'📦', name:'Abandoned Containers', kind:'prop', propKey:'cont' },
    { id:'prop_case',  dist:'sector8', x:0.20, y:0.56, ico:'💼', name:'Strange Storage Case', kind:'prop', propKey:'case' },
    { id:'terminal',   dist:'sector8', x:0.78, y:0.44, ico:'🖥️', name:'Training Terminal', kind:'duel', reward:150, deck:makeDeck(['BP1-001','BP1-002','BP1-003'], 20), storyTag:'PROLOGUE_TERM' },
    { id:'mira',       dist:'sector8', x:0.40, y:0.64, ico:'🟠', name:'Mira (Scrap)', kind:'duel', reward:250, deck:makeDeck(['TT-002','BP1-003','BP1-005'], 20), storyTag:'MIRA' },
    { id:'zara',       dist:'sector8', x:0.64, y:0.64, ico:'🩷', name:'Zara (Ravage)', kind:'duel', reward:250, deck:makeDeck(['TT-003','TT-002','BP1-002'], 20), storyTag:'ZARA' },

    // Kaldora Academy
    { id:'kade_ch2',   dist:'academy', x:0.38, y:0.52, ico:'🛡️', name:'Kade (Team Elite)', kind:'duel', reward:350, deck:makeDeck(['TT-004','TT-005','TT-006'], 20), storyTag:'KADE_CH2' },
    { id:'julian',     dist:'academy', x:0.25, y:0.66, ico:'🌟', name:'Julian (Sentinel Grind)', kind:'duel', reward:300, deck:makeDeck(['TT-004','TT-005','TT-006'], 20), storyTag:'JULIAN' },
    { id:'exam_proc',  dist:'academy', x:0.50, y:0.38, ico:'🎓', name:'Academy Entry Exam', kind:'duel', reward:400, deck:makeDeck(['TT-004','TT-005','BP1-006'], 20), storyTag:'ENTRY_EXAM' },
    { id:'jugg_door',  dist:'academy', x:0.76, y:0.34, ico:'🟣', name:'Juggernaut (Stage Door)', kind:'jugg_secret' },

    // Ironworks (Team Anvil)
    { id:'goro',       dist:'ironworks', x:0.30, y:0.48, ico:'🔨', name:'Goro (Team Anvil)', kind:'duel', reward:450, deck:makeDeck(['TT-007','TT-008','TT-009'], 30), storyTag:'GORO' },
    { id:'brak',       dist:'ironworks', x:0.50, y:0.58, ico:'⚙️', name:'Brak (Team Anvil)', kind:'duel', reward:350, deck:makeDeck(['TT-008','TT-009','BP1-004'], 30), storyTag:'BRAK' },
    { id:'verna',      dist:'ironworks', x:0.70, y:0.52, ico:'🔥', name:'Verna (Team Anvil)', kind:'duel', reward:350, deck:makeDeck(['TT-009','TT-007','BP1-005'], 30), storyTag:'VERNA' },
    { id:'salvage',    dist:'ironworks', x:0.78, y:0.36, ico:'♻️', name:'Goro\'s Salvage Desk', kind:'salvage' },

    // Outer Wards (Val Graves + Outlaws + Secret Terminal)
    { id:'val_shop',   dist:'wards', x:0.22, y:0.36, ico:'🃏', name:'Val Graves (GRAVES CARDS)', kind:'shop' },
    { id:'secret_term',dist:'wards', x:0.78, y:0.36, ico:'👑', name:'Secret Override Terminal', kind:'secret_shop' },
    { id:'roxy',       dist:'wards', x:0.32, y:0.62, ico:'🗡️', name:'Roxy (The Outlaws)', kind:'duel', reward:400, deck:makeDeck(['TT-010','BP1-002','BP1-004'], 30), storyTag:'ROXY' },
    { id:'zane',       dist:'wards', x:0.52, y:0.66, ico:'👻', name:'Zane (The Outlaws)', kind:'duel', reward:400, deck:makeDeck(['TT-011','TT-010','BP1-001'], 30), storyTag:'ZANE' },
    { id:'kira',       dist:'wards', x:0.72, y:0.62, ico:'♜', name:'Kira (The Outlaws)', kind:'duel', reward:450, deck:makeDeck(['TT-012','TT-010','TT-011'], 30), storyTag:'KIRA' },

    // Kaldora Coliseum (Team Eclipse + Kade Rematch + Tournament)
    { id:'trixie',     dist:'coliseum', x:0.24, y:0.58, ico:'🃏', name:'Trixie (Team Eclipse)', kind:'duel', reward:450, deck:makeDeck(['TT-013','BP1-005','BP1-009'], 30), storyTag:'TRIXIE' },
    { id:'silas',      dist:'coliseum', x:0.42, y:0.62, ico:'☣️', name:'Silas (Team Eclipse)', kind:'duel', reward:450, deck:makeDeck(['TT-015','TT-013','BP1-004'], 30), storyTag:'SILAS' },
    { id:'naomi',      dist:'coliseum', x:0.62, y:0.58, ico:'🌙', name:'Naomi (Team Eclipse)', kind:'duel', reward:550, deck:makeDeck(['TT-016','TT-015','TT-013'], 30), storyTag:'NAOMI' },
    { id:'kade_ch6',   dist:'coliseum', x:0.78, y:0.46, ico:'🛡️', name:'Kade (Coliseum Rematch)', kind:'duel', reward:650, deck:makeDeck(['TT-004','TT-005','TT-006'], 30), storyTag:'KADE_CH6' },
    { id:'tourney',    dist:'coliseum', x:0.50, y:0.36, ico:'🏆', name:'Tournament Podium (Ch. 8)', kind:'tourney' },

    // Advanced Training Facility (Ch. 7 Val Graves)
    { id:'val_train',  dist:'training', x:0.50, y:0.48, ico:'🎯', name:'Val Graves (Ch. 7 Drills)', kind:'drills' },

    // The Spire (Ch. 8 Director Vance Endgame — NO Project Override in Vance's deck)
    { id:'vance',      dist:'spire', x:0.50, y:0.42, ico:'🦾', name:'Director Vance (Endgame)', kind:'vance' }
  ];

  /* ==================== 6. HD-2D OVERWORLD RENDERER & LOOP ==================== */
  const canvas = document.getElementById('overworld-canvas');
  const ctx = canvas.getContext('2d');
  const P = { x:0.50, y:0.72, tx:0.50, ty:0.72, dir:0, bob:0, trail:[] };
  const JUG = { x:0.44, y:0.75, emote:'', emoteT:0 };
  const KEYS = { up:false, down:false, left:false, right:false };
  const PARTICLES = Array.from({ length:36 }, () => ({ x:Math.random(), y:Math.random(), s:0.4 + Math.random()*0.9 }));

  function resizeCanvas() {
    const w = window.innerWidth || 390;
    const h = window.innerHeight || 844;
    canvas.width = w;
    canvas.height = h;
  }

  function stepOverworld(dt) {
    const sp = 0.28 * dt;
    let dx = 0, dy = 0;
    if (KEYS.up) dy -= 1;
    if (KEYS.down) dy += 1;
    if (KEYS.left) dx -= 1;
    if (KEYS.right) dx += 1;
    if (dx !== 0 || dy !== 0) {
      const len = Math.hypot(dx, dy);
      P.x = Math.max(0.05, Math.min(0.95, P.x + (dx / len) * sp));
      P.y = Math.max(0.18, Math.min(0.93, P.y + (dy / len) * sp));
      P.tx = P.x; P.ty = P.y; P.bob += dt * 10;
      P.trail.push({ x:P.x, y:P.y }); if (P.trail.length > 20) P.trail.shift();
    } else {
      const dist = Math.hypot(P.tx - P.x, P.ty - P.y);
      if (dist > 0.008) {
        P.x += ((P.tx - P.x) / dist) * Math.min(dist, sp);
        P.y += ((P.ty - P.y) / dist) * Math.min(dist, sp);
        P.bob += dt * 10;
        P.trail.push({ x:P.x, y:P.y }); if (P.trail.length > 20) P.trail.shift();
      }
    }
    // HGSS Juggernaut breadcrumb follow
    if (G && G.followOn && P.trail.length > 8) {
      const tgt = P.trail[0];
      JUG.x += (tgt.x - JUG.x) * Math.min(1, dt * 6);
      JUG.y += (tgt.y - JUG.y) * Math.min(1, dt * 6);
    }
    if (JUG.emoteT > 0) JUG.emoteT = Math.max(0, JUG.emoteT - dt);

    // Check Portal Crossing
    const d = DISTRICTS[G.dist] || DISTRICTS.sector8;
    for (const pt of d.portals) {
      if (Math.hypot(P.x - pt.x, P.y - pt.y) < 0.055) {
        travelTo(pt.to);
        break;
      }
    }
  }

  function renderOverworld() {
    const w = canvas.width || 390, h = canvas.height || 844;
    const d = DISTRICTS[G.dist] || DISTRICTS.sector8;

    // Ground & Road
    ctx.fillStyle = d.bg; ctx.fillRect(0, 0, w, h);
    ctx.fillStyle = d.road;
    ctx.fillRect(w * 0.10, h * 0.30, w * 0.80, h * 0.62);
    ctx.strokeStyle = 'rgba(255,255,255,0.06)'; ctx.lineWidth = 1;
    for (let i = 1; i < 10; i++) {
      ctx.beginPath(); ctx.moveTo(0, h * (i / 10)); ctx.lineTo(w, h * (i / 10)); ctx.stroke();
    }

    // Portals
    d.portals.forEach(pt => {
      const px = pt.x * w, py = pt.y * h;
      ctx.fillStyle = 'rgba(56,189,248,0.22)';
      ctx.beginPath(); ctx.ellipse(px, py, 34, 14, 0, 0, Math.PI * 2); ctx.fill();
      ctx.fillStyle = '#e0f2fe'; ctx.font = 'bold 10px Inter,sans-serif'; ctx.textAlign = 'center';
      ctx.fillText(pt.label, px, py + 4);
    });

    // Y-Depth Painter's Algorithm List
    const drawList = [];

    // 3/4 Extruded Buildings
    d.buildings.forEach(b => {
      const bx = b.x * w, by = b.y * h, bw = b.w * w, bh = b.h * h;
      drawList.push({
        y: by + bh,
        fn: () => {
          const behind = P.y * h < by + bh && P.x * w > bx && P.x * w < bx + bw;
          ctx.save(); if (behind) ctx.globalAlpha = 0.55;
          ctx.fillStyle = 'rgba(0,0,0,0.4)'; ctx.fillRect(bx + 6, by + bh - 4, bw, 12);
          ctx.fillStyle = b.wall; ctx.fillRect(bx, by + bh * 0.4, bw, bh * 0.6);
          ctx.fillStyle = b.roof; ctx.fillRect(bx - 4, by, bw + 8, bh * 0.45);
          ctx.strokeStyle = d.accent; ctx.lineWidth = 2; ctx.strokeRect(bx - 4, by, bw + 8, bh * 0.45);
          ctx.fillStyle = '#fde68a'; ctx.font = 'bold 10px Inter,sans-serif'; ctx.textAlign = 'center';
          ctx.fillText(b.sign, bx + bw / 2, by + bh * 0.28);
          ctx.restore();
        }
      });
    });

    // District NPCs
    NPCS.filter(n => n.dist === G.dist).forEach(n => {
      const nx = n.x * w, ny = n.y * h;
      drawList.push({
        y: ny,
        fn: () => {
          ctx.fillStyle = 'rgba(0,0,0,0.45)';
          ctx.beginPath(); ctx.ellipse(nx, ny + 14, 16, 6, 0, 0, Math.PI * 2); ctx.fill();
          ctx.fillStyle = '#1e293b'; ctx.strokeStyle = d.accent; ctx.lineWidth = 2;
          ctx.beginPath(); ctx.arc(nx, ny - 2, 16, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
          ctx.font = '18px sans-serif'; ctx.textAlign = 'center'; ctx.fillText(n.ico, nx, ny + 4);
          ctx.fillStyle = '#f8fafc'; ctx.font = 'bold 10px Inter,sans-serif';
          ctx.fillText(n.name, nx, ny + 26);
        }
      });
    });

    // Juggernaut Partner
    if (G.followOn) {
      const jx = JUG.x * w, jy = JUG.y * h;
      drawList.push({
        y: jy,
        fn: () => {
          ctx.fillStyle = 'rgba(0,0,0,0.45)';
          ctx.beginPath(); ctx.ellipse(jx, jy + 13, 14, 5, 0, 0, Math.PI * 2); ctx.fill();
          const sp = SPRITE_CACHE.get('juggernaut');
          if (sp && sp.img.complete && sp.img.naturalWidth) {
            ctx.drawImage(sp.img, jx - 18, jy - 24, 36, 36);
          } else {
            ctx.fillStyle = '#581c87'; ctx.strokeStyle = '#c084fc'; ctx.lineWidth = 2;
            ctx.beginPath(); ctx.arc(jx, jy - 2, 14, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
            ctx.font = '15px sans-serif'; ctx.textAlign = 'center'; ctx.fillText('🟣', jx, jy + 3);
          }
          if (JUG.emoteT > 0) {
            ctx.fillStyle = '#fff'; ctx.beginPath(); ctx.arc(jx, jy - 28, 11, 0, Math.PI * 2); ctx.fill();
            ctx.fillStyle = '#111'; ctx.font = 'bold 12px sans-serif'; ctx.textAlign = 'center';
            ctx.fillText(JUG.emote, jx, jy - 24);
          }
        }
      });
    }

    // Player (Switch)
    const px = P.x * w, py = P.y * h;
    const outfitObj = OUTFITS.find(o => o.id === G.outfit) || OUTFITS[0];
    drawList.push({
      y: py,
      fn: () => {
        const bobY = Math.sin(P.bob) * 2.5;
        ctx.fillStyle = 'rgba(0,0,0,0.5)';
        ctx.beginPath(); ctx.ellipse(px, py + 14, 15, 6, 0, 0, Math.PI * 2); ctx.fill();
        const sp = SPRITE_CACHE.get('switch');
        if (sp && sp.img.complete && sp.img.naturalWidth) {
          ctx.drawImage(sp.img, px - 18, py - 26 + bobY, 36, 38);
        } else {
          ctx.fillStyle = outfitObj.col; ctx.strokeStyle = '#fff'; ctx.lineWidth = 2;
          ctx.beginPath(); ctx.arc(px, py - 4 + bobY, 15, 0, Math.PI * 2); ctx.fill(); ctx.stroke();
          ctx.font = '16px sans-serif'; ctx.textAlign = 'center'; ctx.fillText('🧢', px, py + 2 + bobY);
        }
        ctx.fillStyle = '#fde68a'; ctx.font = 'bold 10px Inter,sans-serif'; ctx.textAlign = 'center';
        ctx.fillText('Switch', px, py + 26);
      }
    });

    drawList.sort((a, b) => a.y - b.y);
    drawList.forEach(item => item.fn());

    // Weather / Atmospheric Motes
    ctx.fillStyle = d.weather === 'embers' ? 'rgba(251,146,60,0.55)' : d.weather === 'neon_rain' ? 'rgba(236,72,153,0.45)' : 'rgba(148,163,184,0.35)';
    PARTICLES.forEach(pt => {
      pt.y = (pt.y + 0.004 * pt.s) % 1;
      ctx.fillRect(pt.x * w, pt.y * h, d.weather.includes('rain') || d.weather === 'drizzle' ? 1.5 : 3, d.weather.includes('rain') || d.weather === 'drizzle' ? 10 : 3);
    });
  }

  let lastTs = performance.now();
  function gameLoop(ts) {
    try {
      const dt = Math.min(0.05, (ts - lastTs) / 1000);
      lastTs = ts;
      if (!document.getElementById('duel-screen').classList.contains('open')) {
        stepOverworld(dt);
        renderOverworld();
      }
    } catch(e) {}
    requestAnimationFrame(gameLoop);
  }

  function showToast(msg) {
    const t = document.getElementById('toast');
    t.textContent = msg; t.classList.add('show');
    clearTimeout(t._tm);
    t._tm = setTimeout(() => t.classList.remove('show'), 2600);
  }
  function showDistBanner(d) {
    const b = document.getElementById('dist-banner');
    b.textContent = d.name; b.classList.add('show');
    clearTimeout(b._tm);
    b._tm = setTimeout(() => b.classList.remove('show'), 2100);
  }
  function travelTo(distId) {
    if (!DISTRICTS[distId]) return;
    G.dist = distId;
    P.x = 0.50; P.y = 0.74; P.tx = 0.50; P.ty = 0.74; P.trail = [];
    JUG.x = 0.44; JUG.y = 0.76;
    SoundEngine.play('portal');
    SoundEngine.setBGM(SoundEngine.districtBGM(distId));
    saveGame(); updateHUD(); showDistBanner(DISTRICTS[distId]);
    if (distId === 'academy' && G.story.step === 'CH2_ACADEMY_ARRIVAL') runCh2Intro();
  }

  function handleInteract() {
    SoundEngine.unlock();
    // Juggernaut Partner Tap
    if (G.followOn && Math.hypot(P.x - JUG.x, P.y - JUG.y) < 0.09) {
      const emotes = ['!','⚡','♥','...','👑'];
      JUG.emote = emotes[Math.floor(Math.random() * emotes.length)];
      JUG.emoteT = 2.2;
      SoundEngine.play('jugg_chirp');
      showToast('🟣 Juggernaut: "Stay sharp, Switch. Every duel pushes us further."');
      return;
    }
    const near = NPCS.filter(n => n.dist === G.dist).sort((a, b) => Math.hypot(P.x - a.x, P.y - a.y) - Math.hypot(P.x - b.x, P.y - b.y))[0];
    if (!near || Math.hypot(P.x - near.x, P.y - near.y) > 0.14) {
      showToast('Walk closer to an NPC or prop, then tap ACT.'); return;
    }
    interactWithNPC(near);
  }

  function interactWithNPC(n) {
    SoundEngine.play('ui_tap');
    if (n.kind === 'prop') {
      G.story.propsChecked[n.propKey] = true; saveGame();
      if (n.propKey === 'case') {
        playCutscene('PROLOGUE — THE STORAGE CASE', [
          { spk:'Narrator', ico:'💼', txt:'Inside the weathered storage case sits a vintage deck box—an old Juggernaut card glinting with a faint purple sheen.', vintage:true },
          { spk:'Juggernaut', ico:'🟣', txt:'"Systems online. Ready to learn how a real Core duel works, Switch?"' }
        ], () => openInteractiveTutorial());
      } else {
        showToast(`Inspected ${n.name}. Keep searching Sector 8 for the Strange Storage Case!`);
      }
      return;
    }
    if (n.kind === 'jugg_secret') {
      openJuggSecretVendor(); return;
    }
    if (n.kind === 'shop') {
      if (!G.story.entryExamDone) {
        playCutscene('GRAVES CARDS — LOCKED', [
          { spk:'Val Graves', ico:'🃏', txt:'"My shop doesn\'t open to rookies who haven\'t proven themselves. Beat the Academy Entry Exam first, then come see me."' }
        ]);
      } else openValShopModal();
      return;
    }
    if (n.kind === 'secret_shop') {
      if (G.story.vanceStage < 3) {
        showToast('👑 Secret Override Terminal is locked until you clear Director Vance\'s Endgame (Ch. 8).');
      } else openSecretShopModal();
      return;
    }
    if (n.kind === 'salvage') {
      if (!G.anvilCleared) showToast('♻️ Defeat Goro (Team Anvil) to unlock Goro\'s Salvage Desk!');
      else openSalvageModal();
      return;
    }
    if (n.kind === 'drills') { openCh7DrillsModal(); return; }
    if (n.kind === 'tourney') { openCh8TourneyModal(); return; }
    if (n.kind === 'vance') { openVanceEndgameModal(); return; }
    if (n.kind === 'duel') { startDuel(n); }
  }

  /* ==================== 7. BATTLE JUICE & PROJECT OVERRIDE RITUAL FX ==================== */
  function triggerArenaShake(size) {
    if (!G.fxOn) return;
    const el = document.getElementById('duel-screen');
    el.classList.remove('shake-sm', 'shake-lg'); void el.offsetWidth;
    el.classList.add(size === 'lg' ? 'shake-lg' : 'shake-sm');
  }
  function spawnFloatingText(targetEl, text, cls) {
    if (!G.fxOn) return;
    const layer = document.getElementById('fx-layer');
    const r = targetEl ? targetEl.getBoundingClientRect() : { left:window.innerWidth/2, top:window.innerHeight/2, width:0, height:0 };
    const div = document.createElement('div');
    div.className = 'fx-float ' + (cls || 'fx-gold');
    div.textContent = text;
    div.style.left = (r.left + r.width / 2) + 'px';
    div.style.top = (r.top + r.height / 2) + 'px';
    layer.appendChild(div);
    setTimeout(() => div.remove(), 980);
  }
  function getSlotEl(side, isFront, idx) {
    const row = document.getElementById(side === 'p' ? (isFront ? 'row-pf' : 'row-pb') : (isFront ? 'row-ef' : 'row-eb'));
    return row && row.children[idx] ? row.children[idx] : null;
  }
  function flashSlotFx(side, isFront, idx, fxCls, addSlash) {
    if (!G.fxOn) return;
    const el = getSlotEl(side, isFront, idx); if (!el) return;
    el.classList.add(fxCls);
    if (addSlash) { const s = document.createElement('div'); s.className = 'fx-slash-bar'; el.appendChild(s); setTimeout(() => s.remove(), 300); }
    setTimeout(() => el.classList.remove(fxCls), 420);
  }
  function flashVit(side, isHeal) {
    if (!G.fxOn) return;
    const el = document.getElementById(side === 'p' ? 'd-pvit' : 'd-evit'); if (!el) return;
    el.classList.add(isHeal ? 'vit-heal' : 'vit-dmg');
    setTimeout(() => el.classList.remove('vit-heal', 'vit-dmg'), 480);
  }

  function playProjectOverrideRitual(sacIds, onComplete) {
    const ov = document.getElementById('ritual-overlay');
    const stg = document.getElementById('rit-stage');
    const cards3 = (sacIds && sacIds.length === 3 ? sacIds : ['TT-001','TT-002','TT-003']).map(id => CARDS[id] || CARDS['TT-001']);
    let finished = false, timers = [];
    function done() {
      if (finished) return;
      finished = true; timers.forEach(clearTimeout);
      ov.classList.remove('open');
      if (onComplete) onComplete();
    }
    ov.onclick = done; ov.classList.add('open');
    SoundEngine.play('ritual_charge');
    stg.innerHTML = `<div style="font-size:11px;font-weight:900;letter-spacing:0.22em;color:#f5b841;">PROJECT OVERRIDE // INITIATED</div>
      <div class="rit-tri">${cards3.map((c,i) => `<div class="rit-sac-card" id="rsac-${i}"><div style="font-size:30px;">${c.ico}</div><div style="font-size:9.5px;font-weight:900;">${c.name}</div></div>`).join('')}</div>
      <div style="font-size:13px;font-weight:800;color:#e9d5ff;">"THREE CORES. ONE NEW FORM OF POWER."</div>
      <div style="font-size:10px;color:var(--muted);">(Tap anywhere to skip)</div>`;
    [0,1,2].forEach(i => {
      timers.push(setTimeout(() => {
        SoundEngine.play('ritual_sacrifice');
        const el = document.getElementById('rsac-' + i); if (el) el.classList.add('dissolve');
      }, 650 + i * 380));
    });
    timers.push(setTimeout(() => {
      SoundEngine.play('ritual_arrival');
      const fl = document.createElement('div'); fl.className = 'rit-flash'; ov.appendChild(fl); setTimeout(() => fl.remove(), 650);
      const art = CARD_ART_CACHE.get('RIT-001');
      stg.innerHTML = `<div style="font-size:11px;font-weight:900;letter-spacing:0.2em;color:#f5b841;">PHANTOM RESONANCE — APEX ARRIVAL</div>
        <div class="rit-apex-card">${art ? `<img src="${art.dataUrl}" alt="Juggernaut: Dark Slash">` : `<div style="font-size:60px;">⚔️</div><div style="font-size:15px;font-weight:900;color:#fff;margin-top:8px;">JUGGERNAUT:<br>DARK SLASH</div><div style="font-size:12px;font-weight:900;color:var(--gold);margin-top:6px;">2400 ATK / 2000 DEF</div>`}</div>
        <div style="font-size:12px;font-weight:900;color:#fde68a;">RIT-001 · LEGENDARY OVERRIDE CORE</div>`;
    }, 1950));
    timers.push(setTimeout(done, 3800));
  }

  /* ==================== 8. FULL-SIZE 4x4 MASTER DUEL ENGINE ==================== */
  let B = null, respTimerId = null, respPaused = false, respCallback = null;

  function shuffle(arr) {
    const a = arr.slice();
    for (let i = a.length - 1; i > 0; i--) { const j = Math.floor(Math.random() * (i + 1)); [a[i], a[j]] = [a[j], a[i]]; }
    return a;
  }
  function hasOperator(side, opId) {
    return (side === 'p' ? B.pBack : B.eBack).some(s => s && s.faceUp && s.id === opId);
  }
  function getAtk(u, side) {
    const c = CARDS[u.id]; let v = c.atk + (u.tempAtk || 0);
    if (B.field && CARDS[B.field].fieldBuff && CARDS[B.field].fieldBuff.faction === c.faction) v += CARDS[B.field].fieldBuff.atk;
    if (u.id === 'TT-001' && hasOperator(side, 'TT-401')) v += 300;
    if (u.id === 'TT-003' && hasOperator(side, 'TT-402')) v += 300;
    return Math.max(0, v);
  }
  function getDef(u, side) {
    const c = CARDS[u.id]; let v = c.def + (u.tempDef || 0);
    if (B.field && CARDS[B.field].fieldBuff && CARDS[B.field].fieldBuff.faction === c.faction) v += CARDS[B.field].fieldBuff.def;
    if (u.id === 'TT-001' && hasOperator(side, 'TT-401')) v += 200;
    if (u.id === 'TT-002' && hasOperator(side, 'TT-403')) v += 300;
    return Math.max(0, v);
  }
  function canRavageSS(side) {
    const f = side === 'p' ? B.pFront : B.eFront;
    const used = side === 'p' ? B.pRavageSSUsed : B.eRavageSSUsed;
    return !used && f.includes(null) && f.some(u => u && CARDS[u.id].faction === 'Squad Zero');
  }
  function duelLog(msg) {
    if (!B) return;
    B.logs.unshift(msg); if (B.logs.length > 30) B.logs.pop();
    const el = document.getElementById('d-log');
    el.textContent = el.classList.contains('exp') ? B.logs.join(' | ') : msg;
  }
  function drawCard(side) {
    const dk = side === 'p' ? B.pDeck : B.eDeck, h = side === 'p' ? B.pHand : B.eHand;
    if (dk.length > 0) { h.push(dk.pop()); if (side === 'p' && B.turn > 1) SoundEngine.play('card_draw'); }
  }

  const EFFECT_REGISTRY = {
    OVERCLOCK_PULSE(side) {
      const f = side === 'p' ? B.pFront : B.eFront;
      f.forEach((u,i) => { if (u) { u.tempAtk += 300; flashSlotFx(side,true,i,'fx-buff',false); spawnFloatingText(getSlotEl(side,true,i),'+300 ATK','fx-buff'); } });
      duelLog('⚡ Boosted Frontline Cores +300 ATK this turn!');
    },
    SCRAPYARD_SALVAGE(side) {
      const gy = side === 'p' ? B.pGy : B.eGy, h = side === 'p' ? B.pHand : B.eHand;
      const idx = gy.findIndex(id => CARDS[id] && CARDS[id].type === 'CORE');
      if (idx >= 0) { const id = gy.splice(idx, 1)[0]; h.push(id); duelLog(`♻️ Recovered ${CARDS[id].name} from Graveyard!`); }
      else duelLog('♻️ No Core in Graveyard to salvage.');
    },
    RUST_AMBUSH(side) {
      const oppF = side === 'p' ? B.eFront : B.pFront;
      oppF.forEach((u,i) => { if (u) { u.tempDef -= 300; flashSlotFx(side==='p'?'e':'p',true,i,'fx-grapple',false); } });
      if (B.turn >= 2) {
        if (side === 'p') B.eVit = Math.max(0, B.eVit - 400); else B.pVit = Math.max(0, B.pVit - 400);
        flashVit(side === 'p' ? 'e' : 'p', false);
        spawnFloatingText(document.getElementById(side === 'p' ? 'd-evit' : 'd-pvit'), '-400', 'fx-dmg');
      }
      duelLog('🎯 Rust-Lane Ambush reduced opposing DEF by 300' + (B.turn >= 2 ? ' & dealt 400 damage!' : ' (Turn 1 direct-damage lock)!'));
    },
    EMERGENCY_PATCH(side) {
      if (side === 'p') B.pVit += 800; else B.eVit += 800;
      flashVit(side, true);
      spawnFloatingText(document.getElementById(side === 'p' ? 'd-pvit' : 'd-evit'), '+800', 'fx-buff');
      drawCard(side); duelLog('🩹 Restored 800 Vitality & drew 1 card!');
    },
    CORE_SYNC(side) {
      if (side === 'p') B.pEn = Math.min(DUEL_RULES.maxEn, B.pEn + 1); else B.eEn = Math.min(DUEL_RULES.maxEn, B.eEn + 1);
      drawCard(side); duelLog('🔗 Gained +1 Energy & drew 1 card!');
    },
    SPARK_DEFLECT(side, ctx) {
      ctx.negated = true;
      if (side === 'p') B.eVit = Math.max(0, B.eVit - 300); else B.pVit = Math.max(0, B.pVit - 300);
      duelLog('🛡️ Spark Deflect negated the attack & dealt 300 recoil!');
    },
    ALLOY_BRACE(side) {
      (side === 'p' ? B.pFront : B.eFront).forEach((u,i) => { if (u) { u.tempDef += 500; flashSlotFx(side,true,i,'fx-guard',false); } });
      duelLog('🧱 Alloy Brace granted +500 DEF to Frontline!');
    },
    SCRAP_COUNTER(side) { drawCard(side); drawCard(side); duelLog('⚙️ Scrap Counter drew 2 cards!'); },
    AMBUSH_JAMMER(side, ctx) { ctx.negated = true; duelLog('📡 Ambush Jammer negated the attack!'); },
    TOTAL_MELTDOWN(side) {
      const oppF = side === 'p' ? B.eFront : B.pFront, oppGy = side === 'p' ? B.eGy : B.pGy;
      let best = -1, bestAtk = -1;
      oppF.forEach((u,i) => { if (u && CARDS[u.id].atk > bestAtk) { bestAtk = CARDS[u.id].atk; best = i; } });
      if (best >= 0) { oppGy.push(oppF[best].id); oppF[best] = null; duelLog('💥 Total Meltdown destroyed the strongest opposing Core!'); }
    },
    PROJECT_OVERRIDE(side) {
      const myF = side === 'p' ? B.pFront : B.eFront, oppF = side === 'p' ? B.eFront : B.pFront;
      const myGy = side === 'p' ? B.pGy : B.eGy, oppGy = side === 'p' ? B.eGy : B.pGy;
      const myIdx = myF.map((u,i) => u ? i : -1).filter(i => i >= 0);
      const oppIdx = oppF.map((u,i) => u ? i : -1).filter(i => i >= 0);
      const useOpp = oppIdx.length > 0 ? 1 : 0;
      if (myIdx.length + useOpp < 3) { duelLog('👑 Project Override requires 3 Cores on field (up to 1 opposing)!'); return; }
      const sacIds = [];
      if (useOpp) { sacIds.push(oppF[oppIdx[0]].id); oppGy.push(oppF[oppIdx[0]].id); oppF[oppIdx[0]] = null; }
      for (let k = 0; k < 3 - useOpp; k++) { sacIds.push(myF[myIdx[k]].id); myGy.push(myF[myIdx[k]].id); myF[myIdx[k]] = null; }
      playProjectOverrideRitual(sacIds, () => {
        if (!B) return;
        const open = myF.indexOf(null);
        if (open >= 0) {
          myF[open] = { id:'RIT-001', stance:'ATK', attacked:false, tempAtk:0, tempDef:0 };
          duelLog('👑 PROJECT OVERRIDE! Ritual Summoned RIT-001 Juggernaut: Dark Slash (2400/2000)!');
          renderDuel(); triggerArenaShake('lg');
          flashSlotFx(side, true, open, 'fx-sp', false);
          spawnFloatingText(getSlotEl(side, true, open), '👑 APEX ARRIVAL!', 'fx-gold');
        }
      });
    }
  };

  function startDuel(opp) {
    SoundEngine.unlock();
    const fl = document.getElementById('duel-flash'); fl.classList.add('show');
    SoundEngine.play('alert');
    SoundEngine.setBGM(opp.isBoss ? 'boss' : 'battle');
    setTimeout(() => {
      fl.classList.remove('show');
      const pDeck = shuffle(G.deck.slice());
      const eDeck = shuffle((opp.deck || SQUAD_ZERO_DECK_20).slice());
      B = {
        opp, turn:1, active:'p', phase:'M1',
        pVit:DUEL_RULES.startVit, eVit:DUEL_RULES.startVit,
        pMaxEn:DUEL_RULES.startEn, eMaxEn:DUEL_RULES.startEn,
        pEn:DUEL_RULES.startEn, eEn:DUEL_RULES.startEn,
        pDeck, eDeck, pHand:[], eHand:[], pGy:[], eGy:[],
        pFront:[null,null,null,null], eFront:[null,null,null,null],
        pBack:[null,null,null,null], eBack:[null,null,null,null],
        field:null, pNSUsed:false, pRavageSSUsed:false, eRavageSSUsed:false,
        targetMode:null, respOpen:false, logs:[]
      };
      for (let i = 0; i < DUEL_RULES.startHand; i++) { drawCard('p'); drawCard('e'); }
      document.getElementById('duel-screen').classList.add('open');
      duelLog(`⚔️ Duel vs ${opp.name}! Turn 1: No attacks or direct damage.`);
      renderDuel();
    }, 520);
  }

  function checkVictory() {
    if (!B) return true;
    if (B.eVit <= 0 || B.pVit <= 0) {
      const win = B.eVit <= 0 && B.pVit > 0;
      const opp = B.opp;
      closeResponseWindow();
      document.getElementById('duel-screen').classList.remove('open');
      B = null;
      if (win) {
        const rew = opp.reward || 250; G.crowns += rew;
        SoundEngine.play('victory'); showToast(`🏆 Victory vs ${opp.name}! +${rew} 👑`);
      } else {
        SoundEngine.play('defeat'); showToast(`💀 Defeated by ${opp.name}.`);
      }
      SoundEngine.setBGM(SoundEngine.districtBGM(G.dist));
      saveGame(); updateHUD();
      handlePostDuelStory(opp, win);
      return true;
    }
    return false;
  }

  function openResponseWindow(trigger, desc, ctx, onDone) {
    const opts = [];
    B.pBack.forEach((s, i) => {
      if (s && !s.faceUp && CARDS[s.id].trigger === trigger) opts.push({ idx:i, id:s.id });
    });
    if (opts.length === 0) { onDone(ctx); return; }
    B.respOpen = true; respPaused = false; respCallback = () => onDone(ctx);
    SoundEngine.play('counter_siren');
    let t = 10.0;
    const bar = document.getElementById('resp-bar');
    document.getElementById('resp-desc').textContent = desc;
    const acts = document.getElementById('resp-acts'); acts.innerHTML = '';
    opts.forEach(o => {
      const b = document.createElement('button'); b.className = 'btn cyan';
      b.textContent = `⚡ ${CARDS[o.id].name}`;
      b.onclick = () => {
        B.pGy.push(o.id); B.pBack[o.idx] = null;
        if (EFFECT_REGISTRY[CARDS[o.id].effect]) EFFECT_REGISTRY[CARDS[o.id].effect]('p', ctx);
        closeResponseWindow(); onDone(ctx);
      };
      acts.appendChild(b);
      const ib = document.createElement('button'); ib.className = 'btn'; ib.textContent = '🔍';
      ib.onclick = () => openCardPreview(o.id, { pauseResp:true });
      acts.appendChild(ib);
    });
    const pass = document.createElement('button'); pass.className = 'btn'; pass.textContent = 'Pass';
    pass.onclick = () => { closeResponseWindow(); onDone(ctx); };
    acts.appendChild(pass);
    bar.classList.add('open');
    clearInterval(respTimerId);
    respTimerId = setInterval(() => {
      if (respPaused) { document.getElementById('resp-timer').textContent = '⏸ PAUSED'; return; }
      t = Math.max(0, t - 0.1);
      document.getElementById('resp-timer').textContent = t.toFixed(1) + 's';
      if (t <= 0) { closeResponseWindow(); onDone(ctx); }
    }, 100);
  }
  function closeResponseWindow() {
    clearInterval(respTimerId); respTimerId = null; respPaused = false;
    if (B) B.respOpen = false;
    document.getElementById('resp-bar').classList.remove('open');
  }

  function resolveAttack(atkSide, atkIdx, defIdx) {
    const myF = atkSide === 'p' ? B.pFront : B.eFront, oppF = atkSide === 'p' ? B.eFront : B.pFront;
    const myGy = atkSide === 'p' ? B.pGy : B.eGy, oppGy = atkSide === 'p' ? B.eGy : B.pGy;
    const atkU = myF[atkIdx]; if (!atkU) return;
    const defU = defIdx >= 0 ? oppF[defIdx] : null;
    const ctx = { negated:false };

    const afterResp = () => {
      atkU.attacked = true;
      if (ctx.negated) {
        SoundEngine.play('buff');
        spawnFloatingText(getSlotEl(atkSide === 'p' ? 'e' : 'p', true, Math.max(0, defIdx)), '⚡ COUNTER!', 'fx-guard');
        renderDuel(); return;
      }
      SoundEngine.play('attack_slash');
      const atkVal = getAtk(atkU, atkSide);
      const defSide = atkSide === 'p' ? 'e' : 'p';

      if (!defU) {
        const dmg = (CARDS[atkU.id].directStrike && oppF.some(Boolean)) ? Math.floor(atkVal / 2) : atkVal;
        if (atkSide === 'p') B.eVit = Math.max(0, B.eVit - dmg); else B.pVit = Math.max(0, B.pVit - dmg);
        SoundEngine.play(dmg >= 1000 ? 'hit_heavy' : 'hit_light');
        triggerArenaShake(dmg >= 1000 ? 'lg' : 'sm');
        flashVit(defSide, false);
        spawnFloatingText(document.getElementById(defSide === 'p' ? 'd-pvit' : 'd-evit'), `-${dmg}`, 'fx-dmg');
        duelLog(`⚔️ ${CARDS[atkU.id].name} attacked directly for ${dmg}!`);
        if (!checkVictory()) renderDuel();
        return;
      }

      flashSlotFx(defSide, true, defIdx, 'fx-hit', true);
      const defCard = CARDS[defU.id];
      const defStat = defU.stance === 'ATK' ? getAtk(defU, defSide) : getDef(defU, defSide);
      let defKO = false, atkKO = false, vitDmg = 0, vitSide = defSide;

      if (defU.stance === 'ATK') {
        if (atkVal > defStat) { defKO = true; vitDmg = atkVal - defStat; if (atkSide === 'p') B.eVit = Math.max(0, B.eVit - vitDmg); else B.pVit = Math.max(0, B.pVit - vitDmg); }
        else if (atkVal === defStat) { defKO = true; atkKO = true; }
        else { atkKO = true; vitDmg = defStat - atkVal; vitSide = atkSide; if (atkSide === 'p') B.pVit = Math.max(0, B.pVit - vitDmg); else B.eVit = Math.max(0, B.eVit - vitDmg); }
      } else {
        if (atkVal > defStat) {
          defKO = true;
          if (CARDS[atkU.id].piercing || atkU.pierceTurn) {
            vitDmg = atkVal - defStat;
            if (atkSide === 'p') B.eVit = Math.max(0, B.eVit - vitDmg); else B.pVit = Math.max(0, B.pVit - vitDmg);
          }
        } else if (atkVal < defStat) {
          vitDmg = defStat - atkVal; vitSide = atkSide;
          if (atkSide === 'p') B.pVit = Math.max(0, B.pVit - vitDmg); else B.eVit = Math.max(0, B.eVit - vitDmg);
          flashSlotFx(defSide, true, defIdx, 'fx-guard', false);
        }
      }

      SoundEngine.play((defKO || atkKO || vitDmg >= 1000) ? 'hit_heavy' : 'hit_light');
      triggerArenaShake((defKO || atkKO || vitDmg >= 1000) ? 'lg' : 'sm');
      if (vitDmg > 0) {
        flashVit(vitSide, false);
        spawnFloatingText(document.getElementById(vitSide === 'p' ? 'd-pvit' : 'd-evit'), `-${vitDmg}`, 'fx-dmg');
      }
      if (defKO) spawnFloatingText(getSlotEl(defSide, true, defIdx), 'KO!', 'fx-ko');
      if (atkKO) spawnFloatingText(getSlotEl(atkSide, true, atkIdx), 'KO!', 'fx-ko');

      setTimeout(() => {
        if (!B) return;
        if (defKO) {
          if (defCard.guardOnce && !defU.guardUsed) {
            defU.guardUsed = true;
            spawnFloatingText(getSlotEl(defSide, true, defIdx), '🛡️ GUARD', 'fx-guard');
            duelLog(`🛡️ ${defCard.name} negated battle destruction!`);
          } else {
            oppGy.push(defU.id); oppF[defIdx] = null;
            duelLog(`💥 ${CARDS[atkU.id].name} destroyed ${defCard.name}!`);
            if (CARDS[atkU.id].burnOnKill) {
              const b = CARDS[atkU.id].burnOnKill;
              if (atkSide === 'p') B.eVit = Math.max(0, B.eVit - b); else B.pVit = Math.max(0, B.pVit - b);
            }
            if (atkSide === 'p' && atkU.id === 'TT-003' && hasOperator('p', 'TT-402') && !atkU.zaraExtraUsed && B.pEn >= 1 && B.eFront.some(Boolean)) {
              B.pEn--; atkU.attacked = false; atkU.zaraExtraUsed = true;
              duelLog('⚡ Zara: Rapid Assault (1E) granted Ravage +1 extra attack!');
            }
          }
        }
        if (atkKO) { myGy.push(atkU.id); myF[atkIdx] = null; }
        if (!checkVictory()) {
          if (atkSide === 'e' && defKO) {
            openResponseWindow('ON_CORE_DESTROYED', 'Your Core was destroyed! Activate a Counter?', {}, () => { if (!checkVictory()) renderDuel(); });
          } else renderDuel();
        }
      }, G.fxOn ? 140 : 0);
    };

    if (atkSide === 'e') openResponseWindow('ON_ATTACK', `${CARDS[atkU.id].name} is attacking! Activate a Counter?`, ctx, afterResp);
    else afterResp();
  }

  function advancePhase() {
    if (!B || B.active !== 'p' || B.respOpen) return;
    B.targetMode = null;
    if (B.phase === 'M1') {
      if (B.turn === 1) { endPlayerTurn(); return; }
      B.phase = 'BATTLE'; duelLog('⚔️ Battle Phase! Tap your ATK-position Cores to attack.');
    } else if (B.phase === 'BATTLE') {
      B.phase = 'M2'; duelLog('🔧 Main Phase 2.');
    } else {
      endPlayerTurn(); return;
    }
    renderDuel();
  }

  function endPlayerTurn() {
    B.pFront.forEach(u => { if (u) { u.tempAtk = 0; u.tempDef = 0; u.pierceTurn = false; } });
    B.active = 'e'; B.turn++;
    B.eMaxEn = Math.min(DUEL_RULES.maxEn, B.eMaxEn + DUEL_RULES.enPerTurn);
    B.eEn = B.eMaxEn; B.eRavageSSUsed = false;
    B.eFront.forEach(u => { if (u) { u.attacked = false; u.guardUsed = false; } });
    drawCard('e');
    duelLog(`🤖 ${B.opp.name}'s Turn ${B.turn}...`);
    renderDuel();
    setTimeout(runAITurn, 550);
  }

  function runAITurn() {
    if (!B || B.active !== 'e') return;
    // AI Summon
    let nsUsed = false;
    for (let i = B.eHand.length - 1; i >= 0; i--) {
      const id = B.eHand[i], c = CARDS[id];
      const openF = B.eFront.indexOf(null);
      if (c.type === 'CORE' && openF >= 0) {
        if (id === 'TT-003' && canRavageSS('e')) {
          B.eHand.splice(i, 1); B.eRavageSSUsed = true;
          B.eFront[openF] = { id, stance:'ATK', attacked:false, tempAtk:0, tempDef:0 };
          SoundEngine.play('sp_summon'); duelLog(`🩷 ${B.opp.name} Special Summoned Ravage (0E Free NS)!`);
        } else if (!nsUsed && B.eEn >= c.cost) {
          B.eHand.splice(i, 1); B.eEn -= c.cost; nsUsed = true;
          B.eFront[openF] = { id, stance:'ATK', attacked:false, tempAtk:0, tempDef:0 };
          SoundEngine.play('summon'); duelLog(`🔴 ${B.opp.name} summoned ${c.name}!`);
        }
      } else if (c.type === 'FIELD' && !B.field) {
        B.field = B.eHand.splice(i, 1)[0]; duelLog(`🏟️ ${B.opp.name} activated ${c.name}!`);
      }
    }
    renderDuel();

    // AI Attacks (Turn 2+)
    const attackers = B.turn >= 2 ? B.eFront.map((u,i) => (u && u.stance === 'ATK' && !u.attacked) ? i : -1).filter(i => i >= 0) : [];
    let idx = 0;
    function nextAtk() {
      if (!B || B.active !== 'e') return;
      if (idx >= attackers.length) {
        // Start Player Turn
        B.eFront.forEach(u => { if (u) { u.tempAtk = 0; u.tempDef = 0; } });
        B.active = 'p'; B.turn++; B.phase = 'M1';
        B.pMaxEn = Math.min(DUEL_RULES.maxEn, B.pMaxEn + DUEL_RULES.enPerTurn);
        B.pEn = B.pMaxEn; B.pNSUsed = false; B.pRavageSSUsed = false;
        B.pFront.forEach(u => { if (u) { u.attacked = false; u.guardUsed = false; u.grappleUsed = false; u.slashUsed = false; u.surgeUsed = false; u.zaraExtraUsed = false; } });
        drawCard('p');
        duelLog(`🔵 Your Turn ${B.turn}! Energy: ${B.pEn}/${B.pMaxEn}.`);
        renderDuel();
        return;
      }
      const aIdx = attackers[idx++];
      if (!B.eFront[aIdx]) { nextAtk(); return; }
      const pTgt = B.pFront.findIndex(Boolean);
      resolveAttack('e', aIdx, pTgt);
      setTimeout(nextAtk, 520);
    }
    setTimeout(nextAtk, 450);
  }

  function renderDuel() {
    if (!B) return;
    document.getElementById('d-ename').textContent = B.opp.name;
    document.getElementById('d-evit').textContent = '❤️ ' + B.eVit;
    document.getElementById('d-een').textContent = `⚡ ${B.eEn}/${B.eMaxEn}`;
    document.getElementById('d-edeck').textContent = '🂠 ' + B.eDeck.length;
    document.getElementById('d-egy-btn').textContent = '🪦 ' + B.eGy.length;
    document.getElementById('d-pvit').textContent = '❤️ ' + B.pVit;
    document.getElementById('d-pen').textContent = `⚡ ${B.pEn}/${B.pMaxEn}`;
    document.getElementById('d-pdeck').textContent = '🂠 ' + B.pDeck.length;
    document.getElementById('d-pgy-btn').textContent = '🪦 ' + B.pGy.length;
    document.getElementById('d-phase').textContent = `T${B.turn} · ${B.active === 'p' ? B.phase : 'OPP'}`;
    document.getElementById('d-field-pill').textContent = B.field ? '🏟️ ' + CARDS[B.field].name : '🏟️ No Field';
    document.getElementById('d-tgt-hint').textContent = B.targetMode ? `🎯 Select Target (${B.targetMode.type})` : '';

    function renderRow(elId, arr, side, isFront) {
      const row = document.getElementById(elId); row.innerHTML = '';
      arr.forEach((u, idx) => {
        const sl = document.createElement('div');
        sl.className = 'slot' + (isFront ? '' : ' back');
        if (u) {
          const c = CARDS[u.id];
          sl.classList.add('r-' + c.rarity);
          const art = CARD_ART_CACHE.get(u.id);
          if (art && (isFront || u.faceUp || side === 'p')) {
            const img = document.createElement('img');
            img.src = art.dataUrl; img.className = 'slot-art' + (G.artMode === 'full' ? ' full' : '');
            sl.appendChild(img);
          }
          const ov = document.createElement('div'); ov.className = 'slot-ov';
          if (!isFront && !u.faceUp && side === 'e') {
            ov.innerHTML = `<div style="font-size:22px;">🎴</div><div class="slot-name">SET</div>`;
          } else {
            const atk = isFront ? getAtk(u, side) : 0, def = isFront ? getDef(u, side) : 0;
            ov.innerHTML = `<div class="slot-name">${art ? '' : c.ico + ' '}${c.name}</div>` +
              (isFront ? `<div class="slot-stats">${u.stance === 'ATK' ? '⚔️' : '🛡️'} ${atk}/${def}</div>` : `<div class="slot-stats">${u.faceUp ? 'OP' : 'SET'}</div>`);
          }
          sl.appendChild(ov);

          // Corner Inspect
          if (isFront || side === 'p' || u.faceUp) {
            const insp = document.createElement('div'); insp.className = 'slot-insp'; insp.textContent = '🔍';
            insp.onclick = (ev) => { ev.stopPropagation(); openCardPreview(u.id); };
            sl.appendChild(insp);
          }

          // Targetability & Outcome Tags
          if (side === 'e' && isFront && B.targetMode) {
            sl.classList.add('targetable');
            if (B.targetMode.type === 'ATTACK') {
              const myU = B.pFront[B.targetMode.srcIdx];
              const myA = getAtk(myU, 'p'), oppS = u.stance === 'ATK' ? getAtk(u, 'e') : getDef(u, 'e');
              const tag = document.createElement('div');
              tag.className = 'slot-tag ' + (myA > oppS ? 'win' : myA === oppS ? 'mut' : '');
              tag.textContent = myA > oppS ? 'WIN' : myA === oppS ? 'MUTUAL KO' : (u.stance === 'DEF' ? 'RECOIL' : 'LOSE');
              sl.appendChild(tag);
            }
          }
          if (side === 'p' && isFront && B.active === 'p' && B.phase === 'BATTLE' && u.stance === 'ATK' && !u.attacked) {
            sl.classList.add('can-atk');
          }
        }
        sl.onclick = () => onSlotTap(side, isFront, idx);
        row.appendChild(sl);
      });
    }

    renderRow('row-eb', B.eBack, 'e', false);
    renderRow('row-ef', B.eFront, 'e', true);
    renderRow('row-pf', B.pFront, 'p', true);
    renderRow('row-pb', B.pBack, 'p', false);

    // Hand
    document.getElementById('d-hand-lbl').textContent = `Hand (${B.pHand.length})`;
    const hc = document.getElementById('hand-cards'); hc.innerHTML = '';
    B.pHand.forEach((id, hIdx) => {
      const c = CARDS[id];
      const d = document.createElement('div');
      const isSp = id === 'TT-003' && B.active === 'p' && (B.phase === 'M1' || B.phase === 'M2') && canRavageSS('p');
      d.className = 'hcard' + (isSp ? ' sp-ready' : '');
      const art = CARD_ART_CACHE.get(id);
      d.innerHTML = (isSp ? `<div class="sp-badge">⚡ SP. SUMMON (FREE NS)</div>` : '') +
        (art ? `<img src="${art.dataUrl}" class="slot-art${G.artMode === 'full' ? ' full' : ''}">` : `<div style="font-size:26px;margin-top:12px;">${c.ico}</div>`) +
        `<div class="slot-name" style="position:relative;z-index:2;">${c.name}</div>` +
        `<div class="slot-stats" style="position:relative;z-index:2;">${c.type === 'CORE' ? `${c.cost}E · ${c.atk}/${c.def}` : '0E · ' + c.type.slice(0,4)}</div>`;
      d.onclick = () => onHandTap(hIdx);
      hc.appendChild(d);
    });
  }

  function onHandTap(hIdx) {
    if (!B) return;
    const id = B.pHand[hIdx], c = CARDS[id];
    const acts = [];
    if (B.active === 'p' && (B.phase === 'M1' || B.phase === 'M2')) {
      const openF = B.pFront.indexOf(null), openB = B.pBack.indexOf(null);
      if (c.type === 'CORE' && openF >= 0) {
        if (id === 'TT-003' && canRavageSS('p')) {
          acts.push({ label:'⚡ Special Summon ATK (0E · FREE NS)', cls:'mag', fn:() => {
            B.pHand.splice(hIdx, 1); B.pRavageSSUsed = true;
            B.pFront[openF] = { id, stance:'ATK', attacked:false, tempAtk:0, tempDef:0 };
            SoundEngine.play('sp_summon'); duelLog('🩷 Ravage: Predatory Entry (0E Free of NS) in ATK!');
            renderDuel(); flashSlotFx('p',true,openF,'fx-sp',false); spawnFloatingText(getSlotEl('p',true,openF),'⚡ SP. SUMMON!','fx-sp');
          }});
          acts.push({ label:'⚡ Special Summon DEF (0E · FREE NS)', cls:'mag', fn:() => {
            B.pHand.splice(hIdx, 1); B.pRavageSSUsed = true;
            B.pFront[openF] = { id, stance:'DEF', attacked:false, tempAtk:0, tempDef:0 };
            SoundEngine.play('sp_summon'); duelLog('🩷 Ravage: Predatory Entry (0E Free of NS) in DEF!');
            renderDuel(); flashSlotFx('p',true,openF,'fx-sp',false); spawnFloatingText(getSlotEl('p',true,openF),'⚡ SP. SUMMON!','fx-sp');
          }});
        }
        if (!B.pNSUsed && B.pEn >= c.cost) {
          acts.push({ label:`Summon ATK (${c.cost}E)`, cls:'gold', fn:() => {
            B.pHand.splice(hIdx, 1); B.pEn -= c.cost; B.pNSUsed = true;
            B.pFront[openF] = { id, stance:'ATK', attacked:false, tempAtk:0, tempDef:0 };
            SoundEngine.play('summon'); duelLog(`🔵 Normal Summoned ${c.name} in ATK!`); renderDuel();
          }});
          acts.push({ label:`Summon DEF (${c.cost}E)`, cls:'cyan', fn:() => {
            B.pHand.splice(hIdx, 1); B.pEn -= c.cost; B.pNSUsed = true;
            B.pFront[openF] = { id, stance:'DEF', attacked:false, tempAtk:0, tempDef:0 };
            SoundEngine.play('summon'); duelLog(`🔵 Normal Summoned ${c.name} in DEF!`); renderDuel();
          }});
        }
      } else if (c.type === 'TACT_SUPPORT') {
        acts.push({ label:'Activate Support (0E)', cls:'green', fn:() => {
          B.pHand.splice(hIdx, 1); B.pGy.push(id); SoundEngine.play('spell');
          if (EFFECT_REGISTRY[c.effect]) EFFECT_REGISTRY[c.effect]('p');
          if (!checkVictory()) renderDuel();
        }});
      } else if (c.type === 'FIELD') {
        acts.push({ label:'Activate Field (0E)', cls:'purp', fn:() => {
          if (B.field) B.pGy.push(B.field);
          B.field = B.pHand.splice(hIdx, 1)[0]; SoundEngine.play('spell');
          duelLog(`🏟️ Activated Field: ${c.name}!`); renderDuel();
        }});
      } else if (c.type === 'COUNTER' && openB >= 0) {
        acts.push({ label:'Set Counter Face-Down (0E)', cls:'cyan', fn:() => {
          B.pBack[openB] = { id:B.pHand.splice(hIdx, 1)[0], faceUp:false };
          SoundEngine.play('ui_tap'); duelLog('🎴 Set 1 Counter face-down.'); renderDuel();
        }});
      } else if (c.type === 'OPERATOR' && openB >= 0) {
        acts.push({ label:'Deploy Operator (0E)', cls:'purp', fn:() => {
          B.pBack[openB] = { id:B.pHand.splice(hIdx, 1)[0], faceUp:true };
          SoundEngine.play('buff'); duelLog(`🧢 Deployed Operator: ${c.name}!`); renderDuel();
        }});
      }
    }
    openCardPreview(id, { actions:acts });
  }

  function onSlotTap(side, isFront, idx) {
    if (!B) return;
    if (side === 'e' && isFront && B.targetMode) {
      const tgt = B.eFront[idx]; if (!tgt) return;
      const tm = B.targetMode; B.targetMode = null;
      if (tm.type === 'ATTACK') { resolveAttack('p', tm.srcIdx, idx); return; }
      if (tm.type === 'GRAPPLE') {
        const src = B.pFront[tm.srcIdx]; if (src) src.grappleUsed = true;
        SoundEngine.play('grapple'); flashSlotFx('e', true, idx, 'fx-grapple', false);
        spawnFloatingText(getSlotEl('e', true, idx), '↩ BOUNCED +1 DRAW', 'fx-debuff');
        B.eHand.push(tgt.id); B.eFront[idx] = null; drawCard('p');
        duelLog(`🟠 Scrap: Magnetic Grapple bounced ${CARDS[tgt.id].name} & drew 1 card!`);
        renderDuel(); return;
      }
      if (tm.type === 'CRUSH') {
        const cost = hasOperator('p', 'TT-403') ? 1 : 2;
        if (B.pEn >= cost) {
          B.pEn -= cost; tgt.tempDef -= 500;
          SoundEngine.play('debuff'); flashSlotFx('e', true, idx, 'fx-grapple', false);
          spawnFloatingText(getSlotEl('e', true, idx), '-500 DEF', 'fx-debuff');
          duelLog(`🟠 Scrap: Magnetic Crush (${cost}E) reduced ${CARDS[tgt.id].name}'s DEF by 500!`);
        }
        renderDuel(); return;
      }
    }
    const u = (side === 'p' ? (isFront ? B.pFront : B.pBack) : (isFront ? B.eFront : B.eBack))[idx];
    if (!u) return;
    if (side === 'e' && !isFront && !u.faceUp) return;

    const acts = [];
    if (side === 'p' && isFront && B.active === 'p') {
      if (B.phase === 'BATTLE' && u.stance === 'ATK' && !u.attacked) {
        if (!B.eFront.some(Boolean)) {
          acts.push({ label:'⚔️ Direct Attack!', cls:'red', fn:() => resolveAttack('p', idx, -1) });
        } else {
          acts.push({ label:'⚔️ Select Attack Target', cls:'red', fn:() => { B.targetMode = { type:'ATTACK', srcIdx:idx }; renderDuel(); } });
        }
      }
      if (B.phase === 'M1' || B.phase === 'M2') {
        acts.push({ label:`Switch to ${u.stance === 'ATK' ? 'DEF' : 'ATK'}`, cls:'cyan', fn:() => { u.stance = u.stance === 'ATK' ? 'DEF' : 'ATK'; SoundEngine.play('ui_tap'); renderDuel(); } });
        if (u.id === 'TT-001' && !u.slashUsed && B.pEn >= 2) {
          acts.push({ label:'🟣 Dark Slash (2E OPT: +400 ATK & Pierce)', cls:'purp', fn:() => { B.pEn -= 2; u.tempAtk += 400; u.pierceTurn = true; u.slashUsed = true; SoundEngine.play('buff'); duelLog('🟣 Juggernaut: Dark Slash (+400 ATK & Pierce)!'); renderDuel(); flashSlotFx('p',true,idx,'fx-buff',false); spawnFloatingText(getSlotEl('p',true,idx),'+400 ATK','fx-buff'); } });
        }
        if (u.id === 'TT-002' && !u.grappleUsed && B.eFront.some(Boolean)) {
          acts.push({ label:'🟠 Magnetic Grapple (0E OPT: Bounce & Draw)', cls:'gold', fn:() => { B.targetMode = { type:'GRAPPLE', srcIdx:idx }; renderDuel(); } });
        }
        if (u.id === 'TT-002' && B.eFront.some(Boolean)) {
          const cCost = hasOperator('p', 'TT-403') ? 1 : 2;
          if (B.pEn >= cCost) acts.push({ label:`🟠 Magnetic Crush (${cCost}E: -500 DEF)`, cls:'gold', fn:() => { B.targetMode = { type:'CRUSH', srcIdx:idx }; renderDuel(); } });
        }
        if (u.id === 'TT-003' && !u.surgeUsed && B.pEn >= 1) {
          acts.push({ label:'🩷 Predatory Surge (1E OPT: +300 ATK)', cls:'mag', fn:() => { B.pEn--; u.tempAtk += 300; u.surgeUsed = true; SoundEngine.play('buff'); duelLog('🩷 Ravage: Predatory Surge (+300 ATK)!'); renderDuel(); flashSlotFx('p',true,idx,'fx-sp',false); spawnFloatingText(getSlotEl('p',true,idx),'+300 ATK','fx-sp'); } });
        }
      }
    }
    openCardPreview(u.id, { actions:acts });
  }

  /* ==================== 9. STORY CAMPAIGN ENGINE (SCRIPT 1.1) ==================== */
  let csQueue = [], csIdx = 0, csDone = null;
  function playCutscene(header, lines, onDone) {
    csQueue = lines; csIdx = 0; csDone = onDone || null;
    document.getElementById('cs-hdr').textContent = header;
    document.getElementById('cutscene-overlay').classList.add('open');
    SoundEngine.setBGM('chronicle');
    renderCutsceneLine();
  }
  function renderCutsceneLine() {
    const ov = document.getElementById('cutscene-overlay');
    if (csIdx >= csQueue.length) {
      ov.classList.remove('open');
      SoundEngine.setBGM(SoundEngine.districtBGM(G.dist));
      if (csDone) { const fn = csDone; csDone = null; fn(); }
      return;
    }
    SoundEngine.play('text_tick');
    const ln = csQueue[csIdx];
    const vis = document.getElementById('cs-visual'); vis.innerHTML = '';
    if (ln.titleCard) {
      vis.innerHTML = `<div style="font-size:11px;letter-spacing:0.22em;color:var(--gold);font-weight:900;">TIKI TANKS: CHRONICLE RECONSTRUCTION</div><div style="font-size:24px;font-weight:900;color:#fff;">${ln.titleCard}</div>`;
    } else if (ln.sysMsg) {
      vis.innerHTML = `<div style="padding:12px 18px;border-radius:12px;border:2px solid var(--green);background:rgba(20,83,45,0.45);color:#bbf7d0;font-weight:900;font-size:13px;">${ln.sysMsg}</div>`;
    } else if (ln.vintage) {
      vis.innerHTML = `<div class="vintage-card"><div style="font-size:48px;">🟣</div><div style="font-size:12px;font-weight:900;color:#e9d5ff;">JUGGERNAUT</div><div style="font-size:9px;color:#c084fc;">FOUNDING DECK ZERO</div></div>`;
    }
    document.getElementById('cs-port').textContent = ln.ico || '📖';
    document.getElementById('cs-spk').textContent = ln.spk || 'Narrator';
    document.getElementById('cs-txt').textContent = ln.txt || '';
    const ch = document.getElementById('cs-choices'); ch.innerHTML = '';
    if (ln.choices) {
      ln.choices.forEach(c => {
        const b = document.createElement('button'); b.className = 'btn gold'; b.textContent = c.label;
        b.onclick = () => { if (c.fn) c.fn(); csIdx++; renderCutsceneLine(); };
        ch.appendChild(b);
      });
    } else {
      const b = document.createElement('button'); b.className = 'btn gold'; b.textContent = 'Next ▶';
      b.onclick = () => { csIdx++; renderCutsceneLine(); };
      ch.appendChild(b);
    }
  }

  function runPrologueOpening() {
    document.getElementById('story-ready-banner').classList.remove('show');
    G.story.step = 'PROLOGUE_SEARCH'; saveGame(); updateHUD();
    playCutscene('PROLOGUE — THE DISCOVERY', [
      { titleCard:'PROLOGUE — THE DISCOVERY', spk:'Narrator', ico:'🌅', txt:'Morning light cuts through the steel rafters of Sector 8. A faint mechanical hum pulses from the old storage bay.' },
      { spk:'Switch', ico:'🧢', txt:'"Same rust-lanes every day... wait. What\'s humming over by the abandoned containers?"' },
      { sysMsg:'OBJECTIVE: Inspect the Strange Storage Case in Sector 8.', spk:'System', ico:'⚙️', txt:'Walk over to the Strange Storage Case (💼) in Sector 8 and tap ACT.' }
    ]);
  }

  function openInteractiveTutorial() {
    let step = 0;
    const steps = [
      { t:'1/5 · Energy System', d:'Every duel starts at 2 Energy, gains +1 Max Energy each turn (cap 10). Only Core cards cost Energy; Tact Supports, Counters, Fields & Operators are 0 Energy!' },
      { t:'2/5 · Turn 1 Rules', d:'On Turn 1, neither player can attack or deal direct damage—use Turn 1 to summon your Core and set Counters.' },
      { t:'3/5 · Scrap\'s Magnetic Grapple', d:'Scrap (1000/1600) can bounce 1 opposing Frontline Core to hand & draw 1 card (0E OPT), or use Magnetic Crush (2E) for -500 DEF.' },
      { t:'4/5 · Ravage\'s Free Special Summon', d:'Control another Squad Zero Core? Ravage glows neon-magenta in hand and Special Summons for 0E WITHOUT using your Normal Summon!' },
      { t:'5/5 · Training Terminal Ready', d:'Now test your Founding Deck Zero against the Training Terminal (🖥️) in Sector 8!' }
    ];
    function showStep() {
      const s = steps[step];
      openModal(`🟣 Juggernaut Tutorial — ${s.t}`, `<p style="line-height:1.5;">${s.d}</p><div style="display:flex;justify-content:flex-end;gap:8px;">
        ${step < steps.length - 1 ? `<button class="btn gold" id="tut-next">Next ▶</button>` : `<button class="btn green" id="tut-done">Got It! ✓</button>`}
      </div>`, (body) => {
        const n = body.querySelector('#tut-next'); if (n) n.onclick = () => { step++; showStep(); };
        const d = body.querySelector('#tut-done'); if (d) d.onclick = () => { closeModal(); G.story.step = 'PROLOGUE_TERMINAL'; saveGame(); updateHUD(); };
      });
    }
    showStep();
  }

  function runCh2Intro() {
    G.story.step = 'CH2_KADE'; saveGame(); updateHUD();
    playCutscene('CHAPTER 2 — KALDORA ACADEMY', [
      { titleCard:'CHAPTER 2 — KALDORA ACADEMY', spk:'Zara', ico:'🩷', txt:'"Whoa—look at this plaza! Hey Switch, bet you can\'t beat Team Elite\'s Kade!"', choices:[
        { label:'"Watch me."', fn:() => showToast('Zara grins: "That\'s the spirit!"') },
        { label:'"Let\'s focus on the fundamentals."', fn:() => showToast('Mira nods approvingly.') }
      ]},
      { spk:'Kade', ico:'🛡️', txt:'"Sector 8 cards? Show me if that vintage Juggernaut can even scratch Aegis."' }
    ]);
  }

  function handlePostDuelStory(opp, win) {
    const tag = opp.storyTag;
    if (tag === 'PROLOGUE_TERM') {
      G.story.step = 'CH1_WARDS'; saveGame(); updateHUD();
      playCutscene('CHAPTER 1 — THE WARDS', [
        { spk:'Juggernaut', ico:'🟣', txt:'"Even in defeat, the data is clear. You need allies—find Mira and Zara in Sector 8."' },
        { titleCard:'CHAPTER 1 — THE WARDS', spk:'System', ico:'⚡', txt:'Defeat Mira (Scrap) and Zara (Ravage) to form Squad Zero!' }
      ]);
      return;
    }
    if (!win) {
      if (tag === 'KADE_CH6') {
        G.story.kadeCh6Done = true; G.story.kadeCh6Won = false; G.story.step = 'CH7_TRAINING'; saveGame(); updateHUD();
        playCutscene('CHAPTER 6 — KADE REMATCH (LOSS)', [
          { spk:'Kade', ico:'🛡️', txt:'"You\'ve grown fast, Switch—but you\'re not ready for the Coliseum Finals yet. Go train with Val Graves."' }
        ]);
      }
      return;
    }
    if (tag === 'MIRA') { G.story.miraDone = true; }
    if (tag === 'ZARA') { G.story.zaraDone = true; }
    if (G.story.miraDone && G.story.zaraDone && G.story.step === 'CH1_WARDS') {
      G.story.step = 'CH2_ACADEMY_ARRIVAL'; saveGame(); updateHUD();
      playCutscene('SQUAD ZERO FORMED', [
        { sysMsg:'SYSTEM MESSAGE: NEW LOCATION UNLOCKED — KALDORA ACADEMY.', spk:'Mira', ico:'🟠', txt:'"Squad Zero is official! Head north to Kaldora Academy!"' }
      ]);
      return;
    }
    if (tag === 'KADE_CH2') {
      G.story.kadeCh2Done = true; G.story.step = 'CH3_ANVIL'; saveGame(); updateHUD();
      playCutscene('DIRECTOR VANCE — BALCONY CAMEO', [
        { spk:'Director Vance', ico:'🦾', txt:'"...Interesting. An uncatalogued Juggernaut Core in Sector 8 hands. Keep watching him."' },
        { titleCard:'CHAPTER 3 — TEAM ANVIL', spk:'System', ico:'🔨', txt:'Head east from Kaldora Academy to Ironworks District and challenge Team Anvil!' }
      ]);
      return;
    }
    if (tag === 'GORO') {
      G.story.goroDone = true; G.anvilCleared = true; G.deckCap = 30; saveGame(); updateHUD();
      playCutscene('30-CARD EXPANSION & "CARD SHOP?"', [
        { sysMsg:'UNLOCKED: 30-CARD DECK BUILDER + SALVAGE DESK + SIDE QUEST "CARD SHOP?"', spk:'Goro', ico:'🔨', txt:'"Respect, kid! Your 20-card deck held against Forge. Now expand to 30 cards—grind Julian, Mira, or Zara for Crowns!"' },
        { spk:'System', ico:'🃏', txt:'Val Graves won\'t open GRAVES CARDS until you beat the Academy Entry Exam. Rumor says Juggernaut is waiting by the Tournament Stage Door with a secret...' }
      ]);
      return;
    }
    if (tag === 'ENTRY_EXAM') {
      G.story.entryExamDone = true; saveGame(); updateHUD();
      playCutscene('ACADEMY ENTRY EXAM PASSED', [
        { sysMsg:'GRAVES CARDS SHOP IS NOW OPEN IN OUTER WARDS!', spk:'Val Graves', ico:'🃏', txt:'"You passed the Entry Exam. Come by GRAVES CARDS in Outer Wards—I\'ve got Booster Pack 01 and Operator Packs ready."' }
      ]);
      return;
    }
    if (tag === 'ROXY') G.story.roxyDone = true;
    if (tag === 'ZANE') G.story.zaneDone = true;
    if (tag === 'KIRA') {
      G.story.kiraDone = true;
      if (!G.unlockedOutfits.includes('ward_runner')) G.unlockedOutfits.push('ward_runner');
      G.wrapTier = Math.max(G.wrapTier, 2);
      showToast('🧥 Unlocked Ward Runner Jacket & Tier-2 Arm-Wraps!');
    }
    if (tag === 'TRIXIE') G.story.trixieDone = true;
    if (tag === 'SILAS') G.story.silasDone = true;
    if (tag === 'NAOMI') {
      G.story.naomiDone = true;
      if (!G.unlockedOutfits.includes('coliseum')) G.unlockedOutfits.push('coliseum');
      G.wrapTier = Math.max(G.wrapTier, 3);
      showToast('🧥 Unlocked Coliseum Challenger Fit & Tier-3 Arm-Wraps!');
    }
    if (tag === 'KADE_CH6') {
      G.story.kadeCh6Done = true; G.story.kadeCh6Won = true; G.story.step = 'CH7_TRAINING'; saveGame(); updateHUD();
      playCutscene('CHAPTER 6 — KADE REMATCH (VICTORY)', [
        { spk:'Kade', ico:'🛡️', txt:'"Unbelievable... you actually broke through Aegis. Val Graves is waiting for you at the Advanced Training Facility."' }
      ]);
      return;
    }
    if (tag === 'TOURNEY_R1') { G.story.tourneyRound = Math.max(G.story.tourneyRound, 1); showToast('🏆 Round 1 Cleared! Return to Tournament Podium for Round 2.'); }
    if (tag === 'TOURNEY_R2') { G.story.tourneyRound = Math.max(G.story.tourneyRound, 2); showToast('🏆 Round 2 Cleared! Return to Tournament Podium for Finals!'); }
    if (tag === 'TOURNEY_R3') { G.story.tourneyRound = 3; showToast('🏆 COLISEUM CHAMPION! Ascend north to The Spire to face Director Vance!'); }
    if (tag === 'VANCE_S1') { G.story.vanceStage = Math.max(G.story.vanceStage, 1); showToast('🦾 Vance Stage 1 Cleared! Challenge him again for Stage 2.'); }
    if (tag === 'VANCE_S2') { G.story.vanceStage = Math.max(G.story.vanceStage, 2); showToast('🦾 Vance Stage 2 Cleared! Final Stage awaits!'); }
    if (tag === 'VANCE_S3') {
      G.story.vanceStage = 3; G.deckCap = 40;
      G.collection['TT-OVR'] = (G.collection['TT-OVR'] || 0) + 1;
      G.collection['RIT-001'] = (G.collection['RIT-001'] || 0) + 1;
      if (!G.unlockedOutfits.includes('champion')) G.unlockedOutfits.push('champion');
      G.wrapTier = 5; saveGame(); updateHUD();
      playCutscene('PROJECT OVERRIDE UNLOCKED', [
        { spk:'Director Vance', ico:'🦾', txt:'"Impossible... you defeated APEX-NULL with pure Sector 8 resonance. Then you have earned what I locked away."' },
        { sysMsg:'REWARD: TT-OVR Project Override (L) + RIT-001 Juggernaut: Dark Slash (L) + SECRET OVERRIDE TERMINAL!', spk:'Juggernaut', ico:'🟣', txt:'"Three Cores. One new form of power. The Chronicle is ours, Switch."' }
      ], () => playEndingChronicle());
      return;
    }
    saveGame(); updateHUD();
  }

  function playEndingChronicle() {
    G.story.endingSeen = true; saveGame();
    const moments = [
      '1. The humming storage bay in Sector 8.',
      '2. Juggernaut awakening from the vintage case.',
      '3. Mira & Zara rallying to form Squad Zero.',
      '4. First clash with Kade under Kaldora Academy\'s spires.',
      '5. Breaking Team Anvil\'s iron wall in Ironworks.',
      '6. Juggernaut\'s secret pack by the Tournament Door.',
      '7. Outrunning The Outlaws through the neon Outer Wards.',
      '8. Shattering Team Eclipse\'s shadows in the Coliseum.',
      '9. Val Graves\' ruthless tactical drills.',
      '10. Claiming the Kaldora Coliseum Championship.',
      '11. Overcoming Director Vance & unlocking Project Override.'
    ];
    playCutscene('ENDING — THE CHRONICLE', [
      { titleCard:'THE CHRONICLE — CREDITS', spk:'Narrator', ico:'👑', txt:moments.slice(0, 6).join(' ') },
      { spk:'Narrator', ico:'✨', txt:moments.slice(6).join(' ') },
      { spk:'Narrator', ico:'📖', txt:'"Every card remembers the hand that played it. And Sector 8 will never be forgotten."' },
      { spk:'???', ico:'⬛', txt:'[...2.5 seconds of silence in total darkness...]' },
      { spk:'Unidentified Voice (After-Credits)', ico:'👁️', txt:'"Project Override has been activated. Notify the Upper Council. Season 02 begins now."' }
    ]);
  }

  /* ==================== 10. UNIVERSAL CARD PREVIEW & ALL MODALS ==================== */
  let cpCardId = null, cpFullPrint = false;
  function openCardPreview(id, opts) {
    opts = opts || {};
    const c = CARDS[id]; if (!c) return;
    cpCardId = id; cpFullPrint = false;
    if (opts.pauseResp && B && B.respOpen) respPaused = true;
    renderCardPreview(opts.actions || []);
    document.getElementById('card-preview-modal').classList.add('open');
  }
  function renderCardPreview(actions) {
    const c = CARDS[cpCardId];
    document.getElementById('cp-title').textContent = `${c.name} [${c.rarity}]`;
    document.getElementById('cp-meta').textContent = `${c.id} · ${c.faction} · ${c.type} · ${c.cost}E` + (c.type === 'CORE' ? ` · ${c.atk} ATK / ${c.def} DEF` : '');
    const frame = document.getElementById('cp-art-frame');
    const art = CARD_ART_CACHE.get(c.id);
    frame.innerHTML = art ? `<img src="${art.dataUrl}" alt="${c.name}">` : `<div style="font-size:68px;">${c.ico}</div>`;
    document.getElementById('cp-rules').style.display = cpFullPrint ? 'none' : 'block';
    document.getElementById('cp-rules').textContent = c.text;
    document.getElementById('cp-view-mode').textContent = cpFullPrint ? '📋 Tactical Rules & Stats' : '🖼️ Full Print View';
    const acts = document.getElementById('cp-acts'); acts.innerHTML = '';
    if (c.id === 'TT-OVR') {
      const pb = document.createElement('button'); pb.className = 'btn purp'; pb.textContent = '⚡ Preview Project Override Ritual FX';
      pb.onclick = () => { closeCardPreview(); playProjectOverrideRitual(['TT-001','TT-002','TT-003'], () => showToast('👑 Ritual FX Preview Complete!')); };
      acts.appendChild(pb);
    }
    actions.forEach(a => {
      const b = document.createElement('button'); b.className = 'btn ' + (a.cls || ''); b.textContent = a.label;
      b.onclick = () => { closeCardPreview(); a.fn(); };
      acts.appendChild(b);
    });
  }
  function closeCardPreview() {
    document.getElementById('card-preview-modal').classList.remove('open');
    respPaused = false;
  }

  function openModal(title, html, bindFn) {
    document.getElementById('m-title').textContent = title;
    const body = document.getElementById('m-body'); body.innerHTML = html;
    document.getElementById('modal-overlay').classList.add('open');
    if (bindFn) bindFn(body);
  }
  function closeModal() { document.getElementById('modal-overlay').classList.remove('open'); }

  function openDeckModal() {
    const locked = !G.anvilCleared;
    const counts = {}; G.deck.forEach(id => counts[id] = (counts[id] || 0) + 1);
    const html = `<div class="pill" style="align-self:flex-start;color:${locked ? '#fca5a5' : '#86efac'};">${locked ? '🔒 Founding Deck Zero Locked (Defeat Goro / Team Anvil to unlock 30-Card Builder)' : `🃏 Deck Builder (${G.deck.length}/${G.deckCap}) — Tap card to preview`}</div>` +
      Object.keys(G.collection).filter(id => G.collection[id] > 0 && CARDS[id]).map(id => {
        const c = CARDS[id], inD = counts[id] || 0, own = G.collection[id];
        return `<div class="card-row">
          <div style="cursor:pointer;flex:1;" data-prev="${id}"><b>${c.ico} ${c.name}</b> <span style="color:var(--gold);">[${c.rarity}]</span><div style="font-size:10.5px;color:var(--muted);">Owned: ${own} · In Deck: ${inD}</div></div>
          ${locked ? '' : `<div style="display:flex;gap:4px;"><button class="btn" data-sub="${id}">−</button><button class="btn green" data-add="${id}">+</button></div>`}
        </div>`;
      }).join('');
    openModal(locked ? '🔒 Squad Zero Founding Deck (20)' : `🃏 Deck Builder (${G.deck.length}/${G.deckCap})`, html, (body) => {
      body.querySelectorAll('[data-prev]').forEach(el => el.onclick = () => openCardPreview(el.dataset.prev));
      body.querySelectorAll('[data-add]').forEach(el => el.onclick = () => {
        const id = el.dataset.add;
        if (G.deck.length >= G.deckCap) { showToast(`Deck cap (${G.deckCap}) reached!`); return; }
        if ((counts[id] || 0) >= Math.min(3, G.collection[id])) { showToast('Max 3 copies or owned limit reached.'); return; }
        G.deck.push(id); saveGame(); updateHUD(); openDeckModal();
      });
      body.querySelectorAll('[data-sub]').forEach(el => el.onclick = () => {
        const idx = G.deck.indexOf(el.dataset.sub);
        if (idx >= 0 && G.deck.length > 20) { G.deck.splice(idx, 1); saveGame(); updateHUD(); openDeckModal(); }
        else showToast('Minimum 20 cards required.');
      });
    });
  }

  function ripPack(pool, count) {
    SoundEngine.play('pack_rip');
    const got = [];
    for (let i = 0; i < count; i++) {
      const id = pool[Math.floor(Math.random() * pool.length)];
      G.collection[id] = (G.collection[id] || 0) + 1;
      got.push(id);
    }
    saveGame(); updateHUD();
    return got;
  }
  function showPackPulls(title, ids, backFn) {
    openModal(title, `<div class="grid-3">${ids.map(id => {
      const c = CARDS[id], art = CARD_ART_CACHE.get(id);
      return `<div class="card-row" style="flex-direction:column;text-align:center;cursor:pointer;" data-p="${id}">
        ${art ? `<img src="${art.dataUrl}" style="width:100%;height:90px;object-fit:contain;border-radius:6px;">` : `<div style="font-size:32px;">${c.ico}</div>`}
        <div style="font-size:10.5px;font-weight:900;">${c.name}</div>
        <div style="font-size:9.5px;color:var(--gold);">[${c.rarity}]</div>
      </div>`;
    }).join('')}</div><button class="btn gold" id="pk-ok">Awesome! ✓</button>`, (body) => {
      body.querySelectorAll('[data-p]').forEach(el => el.onclick = () => openCardPreview(el.dataset.p));
      body.querySelector('#pk-ok').onclick = () => { if (backFn) backFn(); else closeModal(); };
    });
  }

  function openJuggSecretVendor() {
    playCutscene('TOURNAMENT STAGE DOOR — SECRET PACK', [
      { spk:'Switch', ico:'🧢', txt:'"Where’d you find this??!!!"' },
      { spk:'Juggernaut', ico:'🟣', txt:'"Don’t worry about it, I’ll show you later"' }
    ], () => {
      openModal('🟣 Juggernaut\'s Hidden Pack', `<p>Purchase a <b>Booster Pack 01</b> (3 cards) for <b>1,000 👑</b> right here by the Tournament Stage Door.</p>
        <button class="btn gold" id="jg-buy" ${G.crowns < 1000 ? 'disabled' : ''}>Buy Booster Pack 01 (1,000 👑)</button>`, (body) => {
        body.querySelector('#jg-buy').onclick = () => {
          G.crowns -= 1000; const g = ripPack(BP1_POOL, 3);
          showPackPulls('🟣 Juggernaut\'s Secret Pack Pulls', g, null);
        };
      });
    });
  }

  function openValShopModal() {
    openModal('🃏 GRAVES CARDS — Val Graves', `<p style="color:var(--muted);">Crowns: <b>👑 ${G.crowns}</b></p>
      <div class="card-row"><div><b>📦 Booster Pack 01</b><div style="font-size:10.5px;color:var(--muted);">3 Canon Booster 01 Cards</div></div><button class="btn gold" id="sh-bp1" ${G.crowns < 1000 ? 'disabled' : ''}>1,000 👑</button></div>
      <div class="card-row"><div><b>🧢 Operator Pack</b><div style="font-size:10.5px;color:var(--muted);">1 Guaranteed Squad Zero Operator (Switch / Zara / Mira)</div></div><button class="btn purp" id="sh-op" ${G.crowns < 1200 ? 'disabled' : ''}>1,200 👑</button></div>`, (body) => {
      body.querySelector('#sh-bp1').onclick = () => { G.crowns -= 1000; showPackPulls('📦 Booster Pack 01', ripPack(BP1_POOL, 3), openValShopModal); };
      body.querySelector('#sh-op').onclick = () => { G.crowns -= 1200; showPackPulls('🧢 Operator Pack', ripPack(OP_POOL, 1), openValShopModal); };
    });
  }

  function openSecretShopModal() {
    openModal('👑 Secret Override Terminal', `<p>Exclusive Endgame Override Packs (3 high-rarity cards including Project Override).</p>
      <button class="btn gold" id="sh-ovr" ${G.crowns < 1500 ? 'disabled' : ''}>Buy Override Pack (1,500 👑)</button>`, (body) => {
      body.querySelector('#sh-ovr').onclick = () => { G.crowns -= 1500; showPackPulls('👑 Override Pack Pulls', ripPack(OVERRIDE_POOL, 3), openSecretShopModal); };
    });
  }

  function openSalvageModal() {
    const extras = Object.keys(G.collection).filter(id => G.collection[id] > 3 && CARDS[id]);
    openModal('♻️ Goro\'s Salvage Desk', extras.length === 0 ? '<p>No spare copies above 3x to salvage right now.</p>' :
      extras.map(id => `<div class="card-row"><span>${CARDS[id].ico} ${CARDS[id].name} (Owned: ${G.collection[id]})</span><button class="btn gold" data-sv="${id}">Salvage 1 (+120 👑)</button></div>`).join(''), (body) => {
      body.querySelectorAll('[data-sv]').forEach(b => b.onclick = () => { G.collection[b.dataset.sv]--; G.crowns += 120; saveGame(); updateHUD(); openSalvageModal(); });
    });
  }

  function openCh7DrillsModal() {
    const drills = [
      { id:'d1', name:'Drill 1: Energy Tempo', desc:'Master the 2-Start / +1-Turn curve.' },
      { id:'d2', name:'Drill 2: Scrap Bounce Control', desc:'Bounce high-cost Cores with Magnetic Grapple.' },
      { id:'d3', name:'Drill 3: Ravage Free-NS Swarm', desc:'Chain Normal Summon + 0E Ravage Special Summon.' },
      { id:'d4', name:'Drill 4: Counter Timing', desc:'Bait attacks into Spark Deflect & Total Meltdown.' },
      { id:'d5', name:'Drill 5: Live 30-Card Sparring vs Val Graves', desc:'Defeat Val Graves in a live duel!' }
    ];
    openModal('🎯 Ch. 7 — Val Graves Tactical Drills', drills.map(d => `<div class="card-row">
      <div><b>${G.story.drillsDone[d.id] ? '✅ ' : ''}${d.name}</b><div style="font-size:10.5px;color:var(--muted);">${d.desc}</div></div>
      <button class="btn cyan" data-dr="${d.id}">${d.id === 'd5' ? 'Duel' : 'Run'}</button>
    </div>`).join(''), (body) => {
      body.querySelectorAll('[data-dr]').forEach(b => b.onclick = () => {
        const id = b.dataset.dr;
        if (id === 'd5') {
          G.story.drillsDone.d5 = true;
          if (!G.unlockedOutfits.includes('finalist')) G.unlockedOutfits.push('finalist');
          saveGame(); closeModal();
          startDuel({ name:'Val Graves (Sparring)', reward:500, deck:makeDeck(['TT-004','TT-007','TT-016','BP1-006'], 30) });
        } else {
          G.story.drillsDone[id] = true; G.crowns += 100; saveGame(); updateHUD(); showToast(`✅ ${id.toUpperCase()} Complete! +100 👑`); openCh7DrillsModal();
        }
      });
    });
  }

  function openCh8TourneyModal() {
    const r = G.story.tourneyRound;
    const rounds = [
      { name:'Round 1: Goro (Team Anvil)', tag:'TOURNEY_R1', deck:makeDeck(['TT-007','TT-008','TT-009'], 30) },
      { name:'Round 2: Naomi (Team Eclipse)', tag:'TOURNEY_R2', deck:makeDeck(['TT-016','TT-015','TT-013'], 30) },
      { name:'Finals: Kade (Team Elite)', tag:'TOURNEY_R3', deck:makeDeck(['TT-004','TT-005','TT-006'], 30) }
    ];
    openModal('🏆 Ch. 8 — Kaldora Coliseum Tournament', rounds.map((rd, i) => `<div class="card-row">
      <span>${r > i ? '✅ ' : ''}${rd.name}</span>
      <button class="btn gold" data-tr="${i}" ${r < i ? 'disabled' : ''}>Duel</button>
    </div>`).join(''), (body) => {
      body.querySelectorAll('[data-tr]').forEach(b => b.onclick = () => {
        const rd = rounds[Number(b.dataset.tr)]; closeModal();
        startDuel({ name:rd.name, reward:600, deck:rd.deck, storyTag:rd.tag });
      });
    });
  }

  function openVanceEndgameModal() {
    const st = G.story.vanceStage;
    const stages = [
      { name:'Stage 1: Military Command Protocol', tag:'VANCE_S1', deck:['TT-M01','TT-M01',...makeDeck(['TT-014','TT-004','TT-006'], 28)] },
      { name:'Stage 2: Null-Vanguard Deployment', tag:'VANCE_S2', deck:['TT-M01','TT-M01',...makeDeck(['TT-014','TT-014','TT-007'], 28)] },
      { name:'Stage 3: Protocol: APEX-NULL', tag:'VANCE_S3', deck:['TT-M01','TT-M01',...makeDeck(['TT-014L','TT-014','TT-016'], 28)] }
    ];
    openModal('🦾 Director Vance — Spire Endgame', stages.map((s, i) => `<div class="card-row">
      <span>${st > i ? '✅ ' : ''}${s.name}</span>
      <button class="btn red" data-vs="${i}" ${st < i ? 'disabled' : ''}>Challenge</button>
    </div>`).join(''), (body) => {
      body.querySelectorAll('[data-vs]').forEach(b => b.onclick = () => {
        const s = stages[Number(b.dataset.vs)]; closeModal();
        startDuel({ name:'Director Vance — ' + s.name, reward:900, deck:s.deck, storyTag:s.tag, isBoss:true });
      });
    });
  }

  function openCardArtStudioModal() {
    const allIds = Object.keys(CARDS);
    const done = allIds.filter(id => CARD_ART_CACHE.has(id)).length;
    openModal(`🖼️ Card Art Studio (${done}/${allIds.length})`, `
      <div style="display:flex;gap:6px;flex-wrap:wrap;">
        <label class="btn gold" style="cursor:pointer;">📂 Bulk Upload &amp; Auto-Match<input type="file" id="art-bulk" accept="image/*" multiple style="display:none;"></label>
        <button class="btn cyan" id="art-mode-tog">Mode: ${G.artMode === 'full' ? 'Full Print' : 'Art Crop'}</button>
      </div>
      <div style="font-size:11px;color:var(--muted);">Images auto-resize to 560px JPEG (0.86) for fast iPhone IndexedDB loading.</div>
      ${allIds.map(id => {
        const c = CARDS[id], has = CARD_ART_CACHE.has(id);
        return `<div class="card-row"><span>${has ? '✅ ' : ''}${c.ico} <b>${c.id}</b> ${c.name}</span>
          <label class="btn" style="cursor:pointer;">📷 Upload<input type="file" data-art-id="${id}" accept="image/*" style="display:none;"></label></div>`;
      }).join('')}`, (body) => {
      body.querySelector('#art-mode-tog').onclick = () => { G.artMode = G.artMode === 'full' ? 'crop' : 'full'; saveGame(); openCardArtStudioModal(); };
      function processImg(file, targetId, cb) {
        const fr = new FileReader();
        fr.onload = () => {
          const img = new Image();
          img.onload = () => {
            const scale = Math.min(1, 560 / img.width);
            const cv = document.createElement('canvas'); cv.width = Math.round(img.width * scale); cv.height = Math.round(img.height * scale);
            cv.getContext('2d').drawImage(img, 0, 0, cv.width, cv.height);
            saveCardArtItem(targetId, cv.toDataURL('image/jpeg', 0.86)).then(() => { if (cb) cb(); });
          };
          img.src = fr.result;
        };
        fr.readAsDataURL(file);
      }
      body.querySelectorAll('[data-art-id]').forEach(inp => inp.onchange = () => {
        if (inp.files[0]) processImg(inp.files[0], inp.dataset.artId, () => { showToast(`🖼️ Saved art for ${inp.dataset.artId}!`); openCardArtStudioModal(); });
      });
      body.querySelector('#art-bulk').onchange = (ev) => {
        const files = Array.from(ev.target.files || []);
        let matched = 0;
        files.forEach(f => {
          const low = f.name.toLowerCase();
          const hit = allIds.find(id => low.includes(id.toLowerCase()) || low.includes(CARDS[id].name.toLowerCase().replace(/[^a-z0-9]/g, '')));
          if (hit) { matched++; processImg(f, hit); }
        });
        setTimeout(() => { showToast(`🖼️ Auto-matched ${matched} card print(s)!`); openCardArtStudioModal(); }, 450);
      };
    });
  }

  function openSpriteStudioModal() {
    const slots = ['switch', 'juggernaut', 'mira', 'zara', 'kade', 'val_graves', 'vance'];
    openModal('✨ 2.5HD Sprite Studio', `<p style="font-size:11px;color:var(--muted);">Upload 2.5HD character sprites stored in TikiTanksSpritesDB.</p>` +
      slots.map(id => `<div class="card-row"><span>${SPRITE_CACHE.has(id) ? '✅ ' : ''}<b>${id.toUpperCase()}</b></span>
        <label class="btn purp" style="cursor:pointer;">Upload<input type="file" data-sp="${id}" accept="image/*" style="display:none;"></label></div>`).join(''), (body) => {
      body.querySelectorAll('[data-sp]').forEach(inp => inp.onchange = () => {
        if (!inp.files[0]) return;
        const fr = new FileReader();
        fr.onload = () => { saveSpriteItem(inp.dataset.sp, fr.result).then(() => { showToast(`✨ Sprite saved for ${inp.dataset.sp}!`); openSpriteStudioModal(); }); };
        fr.readAsDataURL(inp.files[0]);
      });
    });
  }

  function openWardrobeModal() {
    openModal('🧥 Switch\'s Wardrobe', `<div class="pill" style="align-self:flex-start;">Arm-Wrap Tier: ${G.wrapTier} / 5</div>` +
      OUTFITS.map(o => {
        const unl = G.unlockedOutfits.includes(o.id);
        return `<div class="card-row"><span>${o.name}</span>
          <button class="btn ${G.outfit === o.id ? 'green' : 'gold'}" data-fit="${o.id}" ${unl ? '' : 'disabled'}>${G.outfit === o.id ? 'Equipped' : (unl ? 'Equip' : 'Locked')}</button></div>`;
      }).join(''), (body) => {
      body.querySelectorAll('[data-fit]').forEach(b => b.onclick = () => { G.outfit = b.dataset.fit; saveGame(); openWardrobeModal(); });
    });
  }

  function openSaveBackupModal() {
    const code = btoa(unescape(encodeURIComponent(JSON.stringify(G))));
    openModal('💾 Save Backup & Restore', `
      <textarea id="sv-txt" rows="4" style="width:100%;background:#070b14;color:#e2e8f0;border:1px solid var(--border);border-radius:8px;padding:8px;font-size:11px;">${code}</textarea>
      <div style="display:flex;gap:6px;flex-wrap:wrap;">
        <button class="btn gold" id="sv-copy">📋 Copy Save Code</button>
        <button class="btn cyan" id="sv-imp">📥 Import Save Code</button>
        <button class="btn red" id="sv-rst">🗑️ Reset Save</button>
      </div>`, (body) => {
      body.querySelector('#sv-copy').onclick = () => {
        const ta = body.querySelector('#sv-txt'); ta.select();
        try { document.execCommand('copy'); showToast('📋 Save Code copied!'); } catch(e) { showToast('Select & copy the text manually.'); }
      };
      body.querySelector('#sv-imp').onclick = () => {
        try {
          const obj = JSON.parse(decodeURIComponent(escape(atob(body.querySelector('#sv-txt').value.trim()))));
          localStorage.setItem(SAVE_KEY, JSON.stringify(obj)); location.reload();
        } catch(e) { showToast('Invalid Save Code.'); }
      };
      body.querySelector('#sv-rst').onclick = () => { try { localStorage.removeItem(SAVE_KEY); } catch(e) {} location.reload(); };
    });
  }

  function openStoryChronicleModal() {
    openModal('📖 Story Chronicle (Script 1.1)', `
      <div class="grid-2">
        <button class="btn gold" id="sc-pro">▶ Prologue</button>
        <button class="btn cyan" id="sc-ch1">Jump Ch. 1 (Sector 8)</button>
        <button class="btn cyan" id="sc-ch2">Jump Ch. 2 (Academy)</button>
        <button class="btn cyan" id="sc-ch3">Jump Ch. 3 (Anvil)</button>
        <button class="btn cyan" id="sc-ch4">Jump Ch. 4 (Outlaws)</button>
        <button class="btn cyan" id="sc-ch5">Jump Ch. 5 (Eclipse)</button>
        <button class="btn cyan" id="sc-ch6">Jump Ch. 6 (Kade)</button>
        <button class="btn cyan" id="sc-ch7">Jump Ch. 7 (Drills)</button>
        <button class="btn red"  id="sc-ch8">Jump Ch. 8 (Spire)</button>
        <button class="btn purp" id="sc-end">👑 Replay Ending</button>
      </div>
      <button class="btn purp" id="sc-tut">🟣 Replay Juggernaut's Tutorial</button>
      <button class="btn gold" id="sc-rit">⚡ Preview Project Override Ritual FX</button>
      <button class="btn green" id="sc-free">🔓 Unlock Free Roam</button>`, (body) => {
      body.querySelector('#sc-pro').onclick = () => { closeModal(); travelTo('sector8'); runPrologueOpening(); };
      body.querySelector('#sc-ch1').onclick = () => { closeModal(); G.story.step = 'CH1_WARDS'; travelTo('sector8'); };
      body.querySelector('#sc-ch2').onclick = () => { closeModal(); G.story.step = 'CH2_ACADEMY_ARRIVAL'; travelTo('academy'); };
      body.querySelector('#sc-ch3').onclick = () => { closeModal(); travelTo('ironworks'); };
      body.querySelector('#sc-ch4').onclick = () => { closeModal(); travelTo('wards'); };
      body.querySelector('#sc-ch5').onclick = () => { closeModal(); travelTo('coliseum'); };
      body.querySelector('#sc-ch6').onclick = () => { closeModal(); travelTo('coliseum'); };
      body.querySelector('#sc-ch7').onclick = () => { closeModal(); travelTo('training'); };
      body.querySelector('#sc-ch8').onclick = () => { closeModal(); travelTo('spire'); };
      body.querySelector('#sc-end').onclick = () => { closeModal(); playEndingChronicle(); };
      body.querySelector('#sc-tut').onclick = () => { closeModal(); openInteractiveTutorial(); };
      body.querySelector('#sc-rit').onclick = () => { closeModal(); playProjectOverrideRitual(['TT-001','TT-002','TT-003'], () => showToast('👑 Ritual FX Preview Complete!')); };
      body.querySelector('#sc-free').onclick = () => { G.story.step = 'FREE_ROAM'; saveGame(); updateHUD(); closeModal(); showToast('🔓 Free Roam enabled!'); };
    });
  }

  function openMapModal() {
    openModal('🗺️ Kaldora World Map (7 Districts)', Object.values(DISTRICTS).map(d =>
      `<button class="btn ${G.dist === d.id ? 'gold' : 'cyan'}" data-go="${d.id}" style="justify-content:flex-start;padding:10px;">${d.name}</button>`
    ).join(''), (body) => {
      body.querySelectorAll('[data-go]').forEach(b => b.onclick = () => { closeModal(); travelTo(b.dataset.go); });
    });
  }

  function updateHUD() {
    const d = DISTRICTS[G.dist] || DISTRICTS.sector8;
    document.getElementById('hud-dist').textContent = d.name.split('—')[0].trim();
    document.getElementById('hud-crowns').textContent = '👑 ' + G.crowns;
    document.getElementById('btn-deck').textContent = G.anvilCleared ? `🃏 Deck (${G.deck.length})` : '🔒 Deck (20)';
    document.getElementById('tog-follow').textContent = '🟣 Follow: ' + (G.followOn ? 'ON' : 'OFF');
    document.getElementById('tog-sfx').textContent = '🔊 SFX: ' + (G.sfxOn ? 'ON' : 'OFF');
    document.getElementById('tog-bgm').textContent = '🎵 BGM: ' + (G.bgmOn ? 'ON' : 'OFF');
    document.getElementById('tog-fx').textContent = '✨ FX: ' + (G.fxOn ? 'ON' : 'OFF');
    const objMap = {
      PROLOGUE_READY:'Begin Prologue: The Discovery or explore Sector 8.',
      PROLOGUE_SEARCH:'Inspect the Strange Storage Case (💼) in Sector 8.',
      PROLOGUE_TERMINAL:'Battle the Training Terminal (🖥️) in Sector 8.',
      CH1_WARDS:'Defeat Mira (Scrap) & Zara (Ravage) in Sector 8.',
      CH2_ACADEMY_ARRIVAL:'Travel north to Kaldora Academy.',
      CH2_KADE:'Challenge Kade (Team Elite) in Kaldora Academy.',
      CH3_ANVIL:'Defeat Goro (Team Anvil) in Ironworks to unlock 30-Card Deck Building & "Card Shop?".',
      CH7_TRAINING:'Complete Val Graves\' tactical drills at Advanced Training Facility.',
      FREE_ROAM:'Explore all 7 HD-2D districts, collect cards, and challenge Director Vance at The Spire.'
    };
    document.getElementById('obj-bar').textContent = 'Objective: ' + (objMap[G.story.step] || objMap.FREE_ROAM);
  }

  /* ==================== 11. EVENT BINDING & FRAME-1 BOOT ==================== */
  window.addEventListener('pointerdown', () => SoundEngine.unlock(), { passive:true });
  window.addEventListener('resize', resizeCanvas);

  // Canvas Tap-to-Walk
  canvas.addEventListener('pointerdown', (ev) => {
    const r = canvas.getBoundingClientRect();
    P.tx = Math.max(0.05, Math.min(0.95, (ev.clientX - r.left) / r.width));
    P.ty = Math.max(0.18, Math.min(0.93, (ev.clientY - r.top) / r.height));
  });

  // D-Pad & Keyboard
  function bindDpad(id, key) {
    const el = document.getElementById(id);
    const on = (e) => { e.preventDefault(); KEYS[key] = true; };
    const off = (e) => { e.preventDefault(); KEYS[key] = false; };
    el.addEventListener('pointerdown', on); el.addEventListener('pointerup', off); el.addEventListener('pointerleave', off);
  }
  bindDpad('dp-up', 'up'); bindDpad('dp-down', 'down'); bindDpad('dp-left', 'left'); bindDpad('dp-right', 'right');
  document.getElementById('btn-interact').onclick = handleInteract;

  // HUD Buttons
  document.getElementById('btn-story').onclick = openStoryChronicleModal;
  document.getElementById('btn-deck').onclick = openDeckModal;
  document.getElementById('btn-art').onclick = openCardArtStudioModal;
  document.getElementById('btn-sprites').onclick = openSpriteStudioModal;
  document.getElementById('btn-wardrobe').onclick = openWardrobeModal;
  document.getElementById('btn-save').onclick = openSaveBackupModal;
  document.getElementById('btn-map').onclick = openMapModal;
  document.getElementById('btn-start-prologue').onclick = runPrologueOpening;
  document.getElementById('btn-skip-freeroam').onclick = () => {
    document.getElementById('story-ready-banner').classList.remove('show');
    G.story.step = 'FREE_ROAM'; saveGame(); updateHUD();
  };
  document.getElementById('tog-follow').onclick = () => { G.followOn = !G.followOn; saveGame(); updateHUD(); };
  document.getElementById('tog-sfx').onclick = () => { G.sfxOn = !G.sfxOn; SoundEngine.unlock(); if (G.sfxOn) SoundEngine.play('ui_tap'); saveGame(); updateHUD(); };
  document.getElementById('tog-bgm').onclick = () => { G.bgmOn = !G.bgmOn; SoundEngine.unlock(); if (G.bgmOn) SoundEngine.setBGM(SoundEngine.districtBGM(G.dist)); else SoundEngine.stopBGM(); saveGame(); updateHUD(); };
  document.getElementById('tog-fx').onclick = () => { G.fxOn = !G.fxOn; saveGame(); updateHUD(); };

  // Duel Controls
  document.getElementById('d-next-phase').onclick = advancePhase;
  document.getElementById('d-forfeit').onclick = () => { if (B) { B.pVit = 0; checkVictory(); } };
  document.getElementById('d-log').onclick = () => {
    const el = document.getElementById('d-log'); el.classList.toggle('exp');
    if (B) el.textContent = el.classList.contains('exp') ? B.logs.join(' | ') : (B.logs[0] || '');
  };
  document.getElementById('d-view-tog').onclick = () => {
    const b = document.getElementById('arena-board'), btn = document.getElementById('d-view-tog');
    b.classList.toggle('view-3d'); btn.textContent = b.classList.contains('view-3d') ? '📐 3D' : '📐 Flat';
  };
  document.getElementById('d-hand-tog').onclick = () => {
    const w = document.getElementById('hand-wrap'), btn = document.getElementById('d-hand-tog');
    w.classList.toggle('collapsed'); btn.textContent = w.classList.contains('collapsed') ? '▲ Hand' : '▼ Hand';
  };
  document.getElementById('d-field-pill').onclick = () => { if (B && B.field) openCardPreview(B.field); };
  document.getElementById('d-pgy-btn').onclick = () => {
    if (!B) return;
    openModal(`🪦 Your Graveyard (${B.pGy.length})`, B.pGy.length ? B.pGy.map(id => `<div class="card-row" data-g="${id}">${CARDS[id].ico} ${CARDS[id].name}</div>`).join('') : '<p>Empty.</p>', (body) => {
      body.querySelectorAll('[data-g]').forEach(el => el.onclick = () => openCardPreview(el.dataset.g));
    });
  };
  document.getElementById('d-egy-btn').onclick = () => {
    if (!B) return;
    openModal(`🪦 Opponent Graveyard (${B.eGy.length})`, B.eGy.length ? B.eGy.map(id => `<div class="card-row" data-g="${id}">${CARDS[id].ico} ${CARDS[id].name}</div>`).join('') : '<p>Empty.</p>', (body) => {
      body.querySelectorAll('[data-g]').forEach(el => el.onclick = () => openCardPreview(el.dataset.g));
    });
  };

  // Modals & Cutscene Controls
  document.getElementById('m-close').onclick = closeModal;
  document.getElementById('cp-close').onclick = closeCardPreview;
  document.getElementById('cp-view-mode').onclick = () => { cpFullPrint = !cpFullPrint; renderCardPreview([]); };
  document.getElementById('cp-change-art').onclick = () => { closeCardPreview(); openCardArtStudioModal(); };
  document.getElementById('cs-skip').onclick = () => { csIdx = csQueue.length; renderCutsceneLine(); };

  // Frame-1 Synchronous Boot
  loadGame();
  loadAllCardArt();
  loadAllSprites();
  resizeCanvas();
  updateHUD();
  renderOverworld();
  if (G.story.step === 'PROLOGUE_READY') document.getElementById('story-ready-banner').classList.add('show');
  window.__TT_BOOTED__ = true;
  requestAnimationFrame(gameLoop);
})();
</script>
</body>
</html>