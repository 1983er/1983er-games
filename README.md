<!doctype html>
<html lang="de">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, user-scalable=no">
<title>1983er Mini Games</title>
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black">
<style>
*{box-sizing:border-box}html,body{height:100%}body{margin:0;font-family:ui-sans-serif,system-ui,-apple-system,Segoe UI,Roboto; background:radial-gradient(1200px 600px at 80% -10%,#2b2b2b,#121212 60%); color:#f8f8f8}
#app{max-width:760px;margin:0 auto;padding:16px 16px 96px}
header{display:flex;align-items:center;justify-content:space-between;padding:10px 0}
.brand{display:flex;align-items:center;gap:10px}
.logo{width:38px;height:38px;border-radius:10px;background:conic-gradient(from 210deg,#00e1ff,#00ffa3,#00e1ff);display:grid;place-items:center;box-shadow:0 8px 26px rgba(0,0,0,.4)}
.logo b{font:800 16px/1 ui-sans-serif,system-ui; color:#111}
h1{font-size:clamp(20px,3.2vw,28px);margin:0}
h2{margin:.2rem 0 1rem}
small.muted{color:#a9a9a9}
.card{background:linear-gradient(180deg,rgba(255,255,255,.06),rgba(255,255,255,.04)); border:1px solid rgba(255,255,255,.12); border-radius:16px; padding:16px; margin:12px 0; backdrop-filter:blur(10px)}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.tile{border:1px solid rgba(255,255,255,.15);background:rgba(255,255,255,.05);border-radius:14px;padding:14px;text-align:left;cursor:pointer;transition:transform .08s ease, background .2s}
.tile:hover{transform:translateY(-1px);background:rgba(255,255,255,.08)}
.tile .emoji{font-size:28px;margin-bottom:6px}
.tile .title{font-weight:800}
.tile .subtitle{font-size:12px;color:#bdbdbd}
.tile.disabled{opacity:.55;pointer-events:none}
.row{display:flex;align-items:center;justify-content:space-between;padding:8px 0}
.btn,.ghost{font-size:16px;padding:10px 14px;border-radius:10px;cursor:pointer;border:0}
.btn{background:linear-gradient(180deg,#00e1ff,#00ffa3);color:#111;font-weight:800;box-shadow:0 10px 30px rgba(0,0,0,.35)}
.ghost{background:transparent;border:1px dashed rgba(255,255,255,.35);color:#f0f0f0}
footer{position:fixed;left:0;right:0;bottom:0;text-align:center;padding:12px;color:#9f9f9f;background:linear-gradient(180deg,transparent,rgba(0,0,0,.35) 40%);}
.hidden{display:none}
.screen{display:none;animation:fade .2s ease}
.screen.active{display:block}
@keyframes fade{from{opacity:0;transform:translateY(4px)}to{opacity:1;transform:none}}
/* Game shared */
.arena{position:relative;display:grid;place-items:center;padding:18px 0}
#timerBar{position:relative;width:100%;height:10px;background:rgba(255,255,255,.12);border-radius:999px;overflow:hidden;margin:10px 0 16px;border:1px solid rgba(255,255,255,.15)}
#timerBar span{position:absolute;left:0;top:0;bottom:0;width:0;background:linear-gradient(90deg,#00e1ff,#00ffa3)}
#score{font-size:44px;font-weight:900;text-align:center;margin:4px 0 10px;text-shadow:0 2px 20px rgba(0,0,0,.35)}
#burgerBtn{font-size:68px;background:linear-gradient(180deg,rgba(255,255,255,.1),rgba(255,255,255,.05)); border:1px solid rgba(255,255,255,.2); border-radius:20px; padding:16px 24px; cursor:pointer; box-shadow:0 20px 40px rgba(0,0,0,.35), inset 0 2px 8px rgba(255,255,255,.15); transition:transform .04s ease}
#burgerBtn:active{transform:translateY(2px) scale(.98)}
.controls{display:flex;gap:12px;justify-content:center;margin-top:8px}
.back{margin:-6px 0 8px; background:transparent; border:none; color:#fff; opacity:.8; cursor:pointer}
/* Reaction game */
.reaction-stage{height:180px;display:grid;place-items:center;border:1px solid rgba(255,255,255,.15);border-radius:14px;background:rgba(255,255,255,.04)}
.light{width:20px;height:20px;border-radius:50%;background:#666;box-shadow:0 0 0 0 rgba(0,0,0,.3)}
.light.ready{background:#ffaa00}
.light.go{background:#39ff14; animation:pulse .8s ease-out infinite}
@keyframes pulse{from{box-shadow:0 0 0 0 rgba(57,255,20,.5)}to{box-shadow:0 0 0 22px rgba(57,255,20,0)}}
.badge{display:inline-block;padding:.2rem .5rem;border-radius:999px;border:1px solid rgba(255,255,255,.2);font-size:12px;color:#bdbdbd}
</style>
</head>
<body>
<div id="app">
  <header>
    <div class="brand">
      <div class="logo"><b>83</b></div>
      <div>
        <h1>1983er Mini Games</h1>
        <small class="muted">von Sir Lancelot 🛡️</small>
      </div>
    </div>
    <div>
      <button id="addToHome" class="ghost">Zum Homescreen</button>
    </div>
  </header>

  <!-- MENU -->
  <main id="screen-menu" class="screen active">
    <section class="card">
      <h2>Spiele</h2>
      <div class="grid">
        <button class="tile" data-target="fress">
          <div class="emoji">🍔</div>
          <div class="title">Fresschallenge</div>
          <div class="subtitle">10s Tap-Madness</div>
        </button>
        <button class="tile" data-target="reaction">
          <div class="emoji">😆</div>
          <div class="title">Nicht lachen!</div>
          <div class="subtitle">Reaktions-Speed</div>
        </button>
      </div>
    </section>

    <section class="card">
      <h2>Highscores</h2>
      <ul id="highscores"></ul>
      <button id="resetScores" class="ghost">Scores löschen</button>
    </section>

    <section class="card">
      <h2>Einstellungen</h2>
      <label class="row">
        <span>Vibration</span>
        <input type="checkbox" id="vibrateToggle" checked>
      </label>
      <label class="row">
        <span>Sound</span>
        <input type="checkbox" id="soundToggle" checked>
      </label>
    </section>
  </main>

  <!-- FRESSCHALLENGE -->
  <main id="screen-fress" class="screen">
    <section class="card">
      <button class="back" data-back>← Zurück</button>
      <h2>Fresschallenge <span class="badge">10 Sekunden</span></h2>
      <p class="muted">Tappe auf den Burger, um Punkte zu sammeln.</p>

      <div class="arena">
        <div id="timerBar"><span></span></div>
        <div id="score">0</div>
        <button id="burgerBtn" aria-label="Burger Tappen">🍔</button>
      </div>

      <div class="controls">
        <button id="startBtn" class="btn">Start</button>
        <button id="shareBtn" class="ghost">Ergebnis teilen</button>
      </div>
    </section>
  </main>

  <!-- NICHT LACHEN (Reaction) -->
  <main id="screen-reaction" class="screen">
    <section class="card">
      <button class="back" data-back>← Zurück</button>
      <h2>Nicht lachen! <span class="badge">Reaktionstest</span></h2>
      <p class="muted">Tippe so schnell wie möglich, <b>wenn die Lampe grün wird</b>. Tippst du vorher → Fail!</p>

      <div class="arena">
        <div class="reaction-stage">
          <div id="light" class="light"></div>
        </div>
        <div id="reactionInfo" class="muted" style="margin-top:8px;text-align:center">Bereit?</div>
      </div>

      <div class="controls">
        <button id="reactionStart" class="btn">Start</button>
        <button id="reactionTap" class="ghost">Jetzt tippen</button>
      </div>
    </section>
  </main>
</div>

<footer><small>© 1983er • Single-File Web App • Offlinefähig im Homescreen</small></footer>

<script>
// Helpers
const $ = s => document.querySelector(s);
const $$ = s => Array.from(document.querySelectorAll(s));

// Simple store
const store = {
  get(key, fallback){ try { return JSON.parse(localStorage.getItem(key)) ?? fallback } catch { return fallback; } },
  set(key, value){ localStorage.setItem(key, JSON.stringify(value)) }
};

// Settings
const vibrateToggle = $("#vibrateToggle");
const soundToggle = $("#soundToggle");
const settings = store.get("settings_v1", { vibrate:true, sound:true });
vibrateToggle.checked = settings.vibrate;
soundToggle.checked = settings.sound;
vibrateToggle.addEventListener("change", ()=>{ settings.vibrate = vibrateToggle.checked; store.set("settings_v1", settings); });
soundToggle.addEventListener("change", ()=>{ settings.sound = soundToggle.checked; store.set("settings_v1", settings); });

// Screens
const screens = { menu: $("#screen-menu"), fress: $("#screen-fress"), reaction: $("#screen-reaction") };
function show(id){ $$(".screen").forEach(el=>el.classList.remove("active")); (id==="menu"?screens.menu:(id==="fress"?screens.fress:screens.reaction)).classList.add("active"); }
$$(".tile[data-target='fress']").forEach(b=>b.addEventListener("click", ()=>show("fress")));
$$(".tile[data-target='reaction']").forEach(b=>b.addEventListener("click", ()=>show("reaction")));
$$("[data-back]").forEach(b=>b.addEventListener("click", ()=>show("menu")));

// Highscores
const HS_KEY = "scores_all_v1";
const hsEl = $("#highscores");
function renderScores(){
  const scores = store.get(HS_KEY, []);
  if(!scores.length){ hsEl.innerHTML = "<li>Noch keine Scores. Spiele eine Runde!</li>"; return; }
  hsEl.innerHTML = scores.slice(0, 10).map((s,i)=>`<li>#${i+1} — ${s.mode} · ${s.value}${s.mode==="Reaktion"?" ms":" Punkte"} · ${new Date(s.time).toLocaleString()}</li>`).join("");
}
$("#resetScores").addEventListener("click", ()=>{ store.set(HS_KEY, []); renderScores(); });
renderScores();

function addScore(mode, value){
  const arr = store.get(HS_KEY, []);
  arr.push({ mode, value, time: Date.now() });
  // Sort: better first (higher for points, lower for ms)
  arr.sort((a,b)=>{
    if(a.mode!==b.mode){ return a.mode.localeCompare(b.mode); }
    if(a.mode==="Reaktion"){ return a.value - b.value; }
    return b.value - a.value;
  });
  store.set(HS_KEY, arr);
  renderScores();
}

// Audio (WebAudio)
let actx;
function initAudio(){
  try{
    actx = actx || new (window.AudioContext || window.webkitAudioContext)();
  }catch(e){ actx = null; }
}
function beep(freq=880, dur=0.08, type="sine", vol=0.1){
  if(!settings.sound || !actx) return;
  const o = actx.createOscillator();
  const g = actx.createGain();
  o.type = type; o.frequency.setValueAtTime(freq, actx.currentTime);
  g.gain.setValueAtTime(vol, actx.currentTime);
  g.gain.exponentialRampToValueAtTime(0.0001, actx.currentTime + dur);
  o.connect(g).connect(actx.destination);
  o.start(); o.stop(actx.currentTime + dur);
}

// -------- Game 1: Fresschallenge --------
const timerBar = $("#timerBar span");
const scoreEl = $("#score");
const burgerBtn = $("#burgerBtn");
const startBtn = $("#startBtn");
const shareBtn = $("#shareBtn");

let running = false;
let score = 0;
let endTime = 0;
let rafId = null;

function tick(){
  if(!running){ return; }
  const now = performance.now();
  const remaining = Math.max(0, endTime - now);
  const pct = 1 - (remaining / 10000);
  timerBar.style.width = (pct * 100) + "%";
  if(remaining <= 0){
    finish();
  } else {
    rafId = requestAnimationFrame(tick);
  }
}
function finish(){
  running = false;
  cancelAnimationFrame(rafId);
  burgerBtn.disabled = true;
  startBtn.disabled = false;
  addScore("Fresschallenge", score);
  if(settings.vibrate && navigator.vibrate) navigator.vibrate([40,40,40]);
  alert(`Zeit! Dein Score: ${score}`);
}

function popAnim(btn){
  btn.animate([{ transform:"scale(1)" },{ transform:"scale(1.08)" },{ transform:"scale(1)" }], { duration:120 });
}

burgerBtn.addEventListener("click", ()=>{
  if(!running) return;
  initAudio(); beep(1000, .05, "square", .08);
  score++;
  scoreEl.textContent = score;
  popAnim(burgerBtn);
  if(settings.vibrate && navigator.vibrate) navigator.vibrate(10);
});

startBtn.addEventListener("click", ()=>{
  initAudio(); beep(700,.08,"sine",.08);
  score = 0; scoreEl.textContent = score;
  timerBar.style.width = "0%";
  endTime = performance.now() + 10000;
  running = true;
  burgerBtn.disabled = false;
  startBtn.disabled = true;
  tick();
});

shareBtn.addEventListener("click", async ()=>{
  const text = `Mein Fresschallenge-Score: ${score} Punkte in 10s! #1983er`;
  try {
    if(navigator.share){
      await navigator.share({ title:"1983er Fresschallenge", text, url: location.href });
    } else {
      await navigator.clipboard.writeText(text);
      alert("Score in die Zwischenablage kopiert! 🔥");
    }
  } catch(e){ console.log(e); }
});

// -------- Game 2: Nicht lachen! (Reaction) --------
const light = $("#light");
const reactionInfo = $("#reactionInfo");
const reactionStart = $("#reactionStart");
const reactionTap = $("#reactionTap");

let reactionRunning = false;
let reactionGoTime = 0;
let reactionClicked = false;
let reactionTimeout;

function resetReaction(){
  clearTimeout(reactionTimeout);
  light.className = "light";
  reactionInfo.textContent = "Bereit?";
  reactionRunning = false;
  reactionClicked = false;
}

reactionStart.addEventListener("click", ()=>{
  initAudio(); beep(600,.08,"sine",.08);
  resetReaction();
  reactionRunning = true;
  light.classList.add("ready");
  reactionInfo.textContent = "Warte auf GRÜN...";
  const delay = 800 + Math.random()*2200; // 0.8s - 3s
  reactionTimeout = setTimeout(()=>{
    light.classList.remove("ready");
    light.classList.add("go");
    reactionGoTime = performance.now();
    beep(1040,.06,"triangle",.1);
  }, delay);
});

reactionTap.addEventListener("click", ()=>{
  if(!reactionRunning){ return; }
  const now = performance.now();
  // Zu früh
  if(!light.classList.contains("go")){
    if(settings.vibrate && navigator.vibrate) navigator.vibrate([60,40]);
    beep(200,.12,"sawtooth",.08);
    reactionInfo.textContent = "Zu früh! Versuchs nochmal.";
    resetReaction();
    return;
  }
  // Gültig
  const ms = Math.round(now - reactionGoTime);
  if(settings.vibrate && navigator.vibrate) navigator.vibrate(15);
  beep(1400,.08,"square",.08);
  reactionInfo.textContent = `Deine Reaktionszeit: ${ms} ms`;
  addScore("Reaktion", ms);
  resetReaction();
});

// Add to Home (iOS hint)
document.getElementById("addToHome").addEventListener("click", ()=>{
  alert("In Safari: Teilen-Icon → 'Zum Home-Bildschirm' wählen. Dann wie eine App starten.");
});

// Activate audio on first user gesture (iOS policy)
["touchstart","mousedown"].forEach(evt=>{
  window.addEventListener(evt, ()=>{ initAudio(); }, { once:true });
});
</script>
</body>
</html>
