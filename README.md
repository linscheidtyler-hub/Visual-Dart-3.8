<!doctype html>
<html lang="de">
<head>
<meta charset="utf-8">
<meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src 'self' data:; connect-src 'none'; form-action 'none'; base-uri 'none'; object-src 'none'">
<meta name="referrer" content="no-referrer">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#080d12">
<title>VISUAL DART — by Tyler</title>
<meta name="apple-mobile-web-app-capable" content="yes">
<style>
:root{--bg:#080d12;--panel:#101a20;--panel2:#14252a;--line:#24423e;--txt:#f3f8f6;--muted:#9bb1aa;--green:#21d58b;--green2:#65f0b2;--purple:#a56bff;--danger:#ff647c;--gold:#e5c46b}
*{box-sizing:border-box}
body{margin:0;color:var(--txt);font:15px/1.45 -apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;background:radial-gradient(ellipse at 70% -15%,#16352d 0,transparent 36%),radial-gradient(ellipse at 5% 30%,#25163d 0,transparent 28%),var(--bg);padding-bottom:calc(84px + env(safe-area-inset-bottom))}
body::before{content:"";position:fixed;inset:0;pointer-events:none;z-index:0;opacity:.055;background-repeat:repeat;background-size:260px 180px;transform:rotate(-16deg) scale(1.25);background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='260' height='180'%3E%3Ctext x='18' y='98' fill='%2365f0b2' font-family='sans-serif' font-size='22' font-weight='800' letter-spacing='3'%3EVISUAL DART%3C/text%3E%3Ctext x='20' y='124' fill='%23a56bff' font-family='sans-serif' font-size='12' font-weight='700' letter-spacing='2'%3EBY TYLER%3C/text%3E%3C/svg%3E")}
.top,main,.bottomnav{position:relative;z-index:1}
button,input,select{font:inherit}
button{cursor:pointer;color:inherit}
.top{position:sticky;top:0;z-index:10;display:flex;align-items:center;justify-content:space-between;padding:9px 14px;background:#080d12ed;backdrop-filter:blur(16px);border-bottom:1px solid #24423e;padding-top:calc(9px + env(safe-area-inset-top))}
.brand{display:flex;align-items:center;gap:10px}
.brand img{width:50px;height:50px;object-fit:cover;border-radius:11px;background:#0b1318;border:1px solid #294c45}
.brand strong{display:block;font-size:15px;letter-spacing:1.6px}
.brand small{display:block;color:var(--muted);font-size:10px;letter-spacing:2px}
.tag{border:1px solid #28775b;color:var(--green2);border-radius:20px;padding:5px 9px;font-size:10px;letter-spacing:1px}
main{max-width:780px;margin:auto;padding:16px}
.view{display:none}.view.active{display:block}
.hero{padding:10px 2px 16px}
.eyebrow{color:var(--green2);font-size:11px;letter-spacing:2px;font-weight:800}
.hero h1{font-size:29px;line-height:1.12;margin:7px 0}
.hero p{color:var(--muted);margin:7px 0}
.card{background:linear-gradient(145deg,#14221f,#101722 70%);border:1px solid var(--line);border-radius:18px;padding:15px;margin:12px 0;box-shadow:0 12px 30px #0003}
.card h2,.card h3{margin:0 0 10px}
.muted{color:var(--muted)}.tiny{font-size:11px;color:var(--muted)}
.row{display:flex;align-items:center;gap:10px;flex-wrap:wrap}
.between{justify-content:space-between}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}
.btn{border:1px solid #34564e;background:#172a27;border-radius:13px;padding:12px 14px;font-weight:750}
.btn.sm{padding:8px 10px;font-size:12px;border-radius:10px}
.btn.primary{background:linear-gradient(100deg,#13a86d,#7651d4);border:0;color:#fff}
.btn.ghost{background:#101820;border-color:#34434a}
.btn.active-mode{border-color:var(--gold);box-shadow:0 0 0 1px #e5c46b66}
.btn:disabled{opacity:.45;cursor:not-allowed}
.field{width:100%;border:1px solid #34564e;border-radius:12px;background:#0b1318;color:var(--txt);padding:12px;font-size:16px}
.label{display:block;color:var(--muted);font-size:12px;margin:0 0 6px}
.stack{display:grid;gap:9px}
.score{font-size:46px;line-height:1;font-weight:900;letter-spacing:-2px;color:#fff}
.score small{font-size:13px;letter-spacing:0;color:var(--muted);font-weight:600}
.playerbox{background:#0b1518;border:1px solid #2c5146;border-radius:15px;padding:13px;min-width:0}
.playerbox.current{border-color:var(--green);box-shadow:0 0 0 1px #21d58b44,0 0 25px #21d58b14}
.playername{font-weight:800;overflow-wrap:anywhere}
.turn{color:var(--green2);font-size:10px;letter-spacing:1.3px}
.numgrid{display:grid;grid-template-columns:repeat(5,1fr);gap:7px}
.numgrid button{padding:12px 3px;border-radius:10px;background:#14232a;border:1px solid #29444b;font-weight:800}
.multis{display:flex;gap:7px}
.multis button{flex:1;padding:10px 5px;border-radius:10px;border:1px solid #3b4b55;background:#111b23;font-size:11px}
.multis button.selected{background:#2b1d49;border-color:var(--purple);color:#d9c8ff}
.bottomnav{position:fixed;bottom:0;left:0;right:0;z-index:12;display:grid;grid-template-columns:repeat(4,1fr);padding:8px 8px calc(8px + env(safe-area-inset-bottom));background:#0b1218ed;backdrop-filter:blur(15px);border-top:1px solid #29413e}
.navbtn{border:0;background:transparent;color:#80958f;padding:6px 2px;font-size:10px}
.navbtn b{display:block;font-size:18px;margin-bottom:2px}
.navbtn.active{color:var(--green2)}
.camwrap{position:relative;overflow:hidden;border-radius:13px;border:1px solid #31534b;background:#05090c;touch-action:none}
.camstage{transform-origin:center center;transition:transform .1s ease-out;will-change:transform;cursor:grab}
.camstage:active{cursor:grabbing}
video{width:100%;aspect-ratio:4/3;object-fit:contain;background:#05090c;display:block}
.camwrap canvas{position:absolute;inset:0;width:100%;height:100%;pointer-events:none}
.pip{display:flex;gap:12px;align-items:center;background:#0a1418;border:1px solid #2c5b4f;border-radius:15px;padding:10px;margin:10px 0}
.pip-box{position:relative;width:136px;aspect-ratio:4/3;flex:0 0 auto;border-radius:10px;overflow:hidden;border:1px solid #31534b;background:#05090c}
.pip-box video{width:100%;height:100%;object-fit:cover}
.status{border-radius:10px;background:#0c1719;padding:10px;color:var(--muted);font-size:12px}
.status strong{color:var(--green2)}
.logo-big{width:min(280px,78%);aspect-ratio:1;object-fit:cover;display:block;margin:4px auto 12px;border-radius:18px;box-shadow:0 0 40px #22d58b26;background:#080d12}
.toast{position:fixed;left:50%;bottom:92px;transform:translateX(-50%);background:#21352e;border:1px solid #3d8065;border-radius:12px;padding:10px 14px;z-index:30;display:none;max-width:90%;text-align:center}
.toast.show{display:block}
.celebrate{position:fixed;inset:0;background:#060b10ed;z-index:40;display:none;align-items:center;justify-content:center;padding:22px}
.celebrate.show{display:flex}
.celebratebox{width:min(440px,100%);text-align:center;background:linear-gradient(145deg,#15352a,#211638);border:1px solid #4d9d7c;border-radius:24px;padding:26px;animation:pop .4s cubic-bezier(.2,1.4,.4,1)}
@keyframes pop{from{transform:scale(.82);opacity:0}to{transform:scale(1);opacity:1}}
.calpoints{display:flex;gap:6px;flex-wrap:wrap}
.calpoints button{flex:1;min-width:120px}
.checkboxrow{display:flex;align-items:center;gap:9px;color:var(--muted);font-size:13px}
.pill{display:inline-flex;align-items:center;gap:6px;padding:6px 10px;border-radius:999px;background:#0d1c20;border:1px solid #2b5449;font-size:12px;color:var(--green2)}
.zoombar{display:flex;align-items:center;gap:8px;flex-wrap:wrap;margin-top:10px;background:#0b1418;border:1px solid #284742;border-radius:12px;padding:8px 10px}
.zoombar input[type=range]{flex:1;min-width:120px;accent-color:var(--green)}
body.facetime .top,body.facetime .bottomnav,body.facetime .numgrid,body.facetime .multis,body.facetime #inputCardHead,body.facetime #inputCardActions{display:none!important}
body.facetime main{max-width:1040px}
body.pink{--bg:#f7f2f5;--txt:#3d2b36;--muted:#7d6a75;--line:#efb8d4;--green:#e64f9b;--green2:#c22f7c;--purple:#e64f9b;background:linear-gradient(160deg,#fff,#ffe3f0 55%,#eeeaee)}
body.pink::before{opacity:.09;background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='260' height='180'%3E%3Ctext x='18' y='98' fill='%23c22f7c' font-family='sans-serif' font-size='22' font-weight='800' letter-spacing='3'%3EVISUAL DART%3C/text%3E%3Ctext x='20' y='124' fill='%23e64f9b' font-family='sans-serif' font-size='12' font-weight='700' letter-spacing='2'%3EBY TYLER%3C/text%3E%3C/svg%3E")}
body.pink .top,body.pink .bottomnav{background:#fff0f7ee;border-color:#efb8d4}
body.pink .card,body.pink .playerbox,body.pink .celebratebox,body.pink .pip,body.pink .zoombar{background:#ffffffd9}
body.pink .brand img,body.pink .logo-big{background:#fff5fa;border-color:#efb8d4;box-shadow:0 0 32px #e64f9b2b}
body.pink .btn,body.pink .numgrid button,body.pink .multis button,body.pink .field,body.pink .status,body.pink .pill,body.pink .toast{background:#fdeaf3!important;border-color:#efb8d4;color:#3d2b36}
body.pink .btn.primary,body.pink .multis button.selected{background:#c22f7c!important;color:#fff}
body.pink .score{color:#3d2b36}
body.pink .celebrate{background:#f7f2f5f2}
@media(min-width:650px){main{padding:24px}.hero h1{font-size:36px}}
button{touch-action:manipulation;-webkit-tap-highlight-color:transparent}
</style>
</head>
<body>
<header class="top">
  <div class="brand">
    <img id="brandLogo" width="50" height="50" alt="Visual Dart by Tyler Logo">
    <div><strong>VISUAL DART</strong><small>BY TYLER · AUTO BOARD</small></div>
  </div>
  <span class="tag">VERSION 4.3 · LIVE GRID</span>
</header>

<main>
  <section id="home" class="view active">
    <div class="hero">
      <div class="eyebrow">WELCOME BACK, TYLER</div>
      <h1>Dein Spiel.<br><span style="color:var(--green2)">Dein Treffer.</span></h1>
      <p>Live-Overlay verschieben, Punkte einzeln ziehen, Auto-Kalibrierung (12 · 3 · 11 · 6) und FaceTime-Ansicht.</p>
    </div>
    <div class="card" style="text-align:center">
      <img id="heroLogo" class="logo-big" width="512" height="512" alt="Visual Dart by Tyler">
      <div class="eyebrow">READY TO THROW?</div>
      <h2 style="margin:5px 0 12px">Spielmodus auswählen</h2>
      <div class="grid">
        <button class="btn primary" onclick="newGame('501')">501</button>
        <button class="btn" onclick="newGame('301')">301</button>
        <button class="btn" onclick="newGame('701')">701</button>
        <button class="btn" onclick="newGame('Cricket')">Cricket</button>
        <button class="btn" onclick="newGame('Around the Clock')">Around the Clock</button>
        <button class="btn" onclick="newGame('Training / Checkout')">Training / Checkout</button>
      </div>
    </div>
    <div class="grid">
      <div class="card"><div class="eyebrow">LIVE GRID</div><h3>✋ Overlay mitführen</h3><p class="tiny">Ziehe das Board-Overlay direkt in die Mitte und passe 12, 3, 11 und 6 einzeln an.</p></div>
      <div class="card"><div class="eyebrow">WATERMARK</div><h3>💧 Wasserzeichen</h3><p class="tiny">Dezentes Hintergrund-Wasserzeichen in App und Urkunden (hell/rosé im Pummelelfe-Modus).</p></div>
    </div>
  </section>

  <section id="game" class="view">
    <div class="row between">
      <div><div class="eyebrow">LIVE MATCH</div><h1 id="gameTitle" style="margin:3px 0">501</h1></div>
      <div class="row">
        <button class="btn sm" onclick="toggleFaceTime()">📺 FaceTime</button>
        <button class="btn sm" onclick="show('camera')">📷 Cam-Setup</button>
        <button class="btn sm ghost" onclick="endGame()">Beenden</button>
      </div>
    </div>

    <div class="pip" id="pipBar">
      <div class="pip-box"><video id="pipVideo" playsinline autoplay muted></video></div>
      <div style="flex:1;min-width:0">
        <div class="row between">
          <strong style="font-size:13px">Mini-Cam</strong>
          <span class="pill" id="pipBadge">Aus</span>
        </div>
        <div class="tiny" id="pipInfo" style="margin:4px 0 6px">Kamera starten für gleichzeitige Erkennung.</div>
        <div class="row">
          <button class="btn sm primary" onclick="ensureCamAndPip()">Cam an</button>
          <button class="btn sm" onclick="captureBaseline()">Ref</button>
          <button class="btn sm" onclick="analyseFrame(false)">Scan</button>
        </div>
      </div>
    </div>

    <div id="players" class="grid"></div>
    <div class="card">
      <div class="row between" id="inputCardHead"><h3>Wurf eingeben</h3><span class="tiny" id="turnInfo">Aufnahme 1 · Dart 1/3</span></div>
      <div class="row between" style="margin:10px 0">
        <div>
          <div class="tiny">AKTUELLER WURF</div>
          <div class="score" id="throwScore">0</div>
          <div class="tiny" id="throwDetail">S0 · Checkout: —</div>
        </div>
        <div class="multis">
          <button id="single" class="selected" onclick="setMult(1)">SINGLE</button>
          <button id="double" onclick="setMult(2)">DOUBLE</button>
          <button id="triple" onclick="setMult(3)">TRIPLE</button>
        </div>
      </div>
      <div class="numgrid" id="numbers"></div>
      <div class="row" id="inputCardActions" style="margin-top:9px">
        <button class="btn ghost" style="flex:1" onclick="addMiss()">MISS / 0</button>
        <button class="btn primary" style="flex:2" onclick="confirmThrow()">Wurf bestätigen</button>
      </div>
      <div class="row between" style="margin-top:10px">
        <span class="tiny">Aktuelle Aufnahme: <b id="visitTotal">0</b></span>
        <button class="btn ghost sm" onclick="undo()">↶ Rückgängig</button>
      </div>
    </div>
    <div class="card">
      <div class="row between"><h3>Letzte Würfe</h3><span class="tiny" id="legInfo"></span></div>
      <div id="history" class="tiny muted">Noch keine Würfe.</div>
    </div>
  </section>

  <section id="camera" class="view">
    <div class="hero">
      <div class="eyebrow">LIVE OVERLAY · ZOOM &amp; CALIBRATION</div>
      <h1>Kamera- &amp; Board-Erkennung</h1>
      <p>Ziehe das Overlay in die Board-Mitte, passe <strong>12 · 3 · 11 · 6</strong> einzeln an oder nutze die Auto-Kalibrierung.</p>
    </div>
    <div class="card">
      <div class="row between"><h3>Live-Kamera</h3><span class="pill" id="camDetectionBadge">Bereit</span></div>
      <div class="row" style="margin-top:8px">
        <button class="btn sm primary" onclick="autoDetectBoard()">🎯 Auto-Kalibrieren (12·3·11·6)</button>
        <button class="btn sm active-mode" id="btnDragPoints" onclick="setInteractMode('points')">✋ Punkte ziehen</button>
        <button class="btn sm ghost" id="btnDragGrid" onclick="setInteractMode('grid')">✥ Overlay verschieben</button>
        <button class="btn sm ghost" onclick="resetOverlayOffset()">Mitte reset</button>
      </div>
      <div class="camwrap" id="camWrap" style="margin-top:8px">
        <div class="camstage" id="camStage">
          <video id="video" playsinline autoplay muted></video>
          <canvas id="overlay"></canvas>
        </div>
      </div>
      <div class="zoombar">
        <span class="tiny">🔍 Zoom</span>
        <input type="range" id="zoomSlider" min="1" max="3" step="0.1" value="1" oninput="setZoom(+this.value)">
        <span class="pill" id="zoomLabel">1.0×</span>
        <button class="btn sm ghost" onclick="setZoom(1)">1×</button>
        <button class="btn sm ghost" onclick="setZoom(2)">2×</button>
      </div>
      <div class="row" style="margin-top:10px">
        <button class="btn primary" style="flex:1" onclick="startCamera()">Kamera starten</button>
        <button class="btn ghost" onclick="stopCamera()">Stoppen</button>
      </div>
      <p id="cameraStatus" class="status" style="margin-top:10px">Noch nicht gestartet. Für den Kamerazugriff ist HTTPS oder localhost erforderlich.</p>

      <h3 style="margin-top:16px">1. Kalibrierung (12 · 3 · 11 · 6)</h3>
      <label><span class="label">Wo steht die Kamera (vom Werfer aus gesehen)?</span>
        <select id="camSide" class="field" onchange="settings.camSide=this.value;store('vd-settings',settings)">
          <option value="left">Schräg links</option>
          <option value="right">Schräg rechts</option>
          <option value="front">Fast frontal</option>
        </select>
      </label>
      <div class="calpoints" style="margin-top:8px">
        <button class="btn" onclick="setCal('top')">① 12 (oben)</button>
        <button class="btn" onclick="setCal('right')">② 3 (rechts)</button>
        <button class="btn" onclick="setCal('bottom')">③ 6 (unten)</button>
        <button class="btn" onclick="setCal('left')">④ 11 (links)</button>
      </div>
      <p id="calStatus" class="status" style="margin-top:8px">Noch nicht kalibriert.</p>
      <div class="row">
        <button class="btn primary" style="flex:1" onclick="saveCalibration()">Kalibrierung speichern</button>
        <button class="btn ghost" onclick="resetCalibration()">Zurücksetzen</button>
      </div>

      <h3 style="margin-top:16px">2. Auto-Analyse &amp; Empfindlichkeit</h3>
      <div class="row">
        <button class="btn" style="flex:1" onclick="captureBaseline()">Board-Referenz aufnehmen</button>
        <button class="btn primary" style="flex:1" onclick="analyseFrame(false)">Treffer erkennen</button>
      </div>
      <div class="grid" style="margin-top:10px">
        <label><span class="label">Erfassung</span>
          <select id="mode" class="field" onchange="setMode(this.value)">
            <option value="manual">Manuell</option>
            <option value="suggest">Auto-Vorschlag</option>
            <option value="auto">Automatisch eintragen</option>
          </select>
        </label>
        <label><span class="label">Empfindlichkeit</span>
          <select id="sensitivity" class="field" onchange="settings.sensitivity=this.value;store('vd-settings',settings)">
            <option value="low">Ruhig (weniger Fehlalarme)</option>
            <option value="medium">Normal</option>
            <option value="high">Hoch (auch bei Schatten)</option>
          </select>
        </label>
      </div>
      <button class="btn ghost" style="width:100%;margin-top:8px" onclick="camUndo()">↶ Letzten Wurf rückgängig</button>
      <div id="analysisStatus" class="status" style="margin-top:10px">Noch keine Analyse.</div>
      <div class="row" style="margin-top:10px">
        <button class="btn primary" id="applyDetectedBtn" style="flex:1" disabled onclick="applyDetectedThrow()">Erkannten Wurf übernehmen</button>
        <button class="btn ghost" id="applyAndConfirmBtn" disabled onclick="applyDetectedThrow(true)">Übernehmen &amp; buchen</button>
      </div>
    </div>
  </section>

  <section id="settings" class="view">
    <div class="hero">
      <div class="eyebrow">PERSONALIZE</div>
      <h1>Deine Einstellungen</h1>
      <p>Stimme, Sprache, Spieler, FaceTime-Austausch und Design anpassen.</p>
    </div>
    <div class="card stack">
      <label><span class="label">Spielernamen (mit Komma trennen)</span><input id="names" maxlength="100" autocomplete="off" class="field" value="Tyler, Spieler 2"></label>
      <label><span class="label">Ansage-Sprache</span>
        <select id="lang" class="field" onchange="populateVoices()">
          <option value="de-DE">Deutsch</option>
          <option value="en-US">English</option>
        </select>
      </label>
      <label><span class="label">Stimme (weibliche Stimmen werden bevorzugt)</span>
        <select id="voiceUri" class="field"><option value="">Automatisch (weiblich bevorzugt)</option></select>
      </label>
      <label><span class="label">Spieleranzahl</span>
        <select id="count" class="field">
          <option value="1">Einzelspieler</option>
          <option value="2" selected>2 Spieler</option>
          <option value="3">3 Spieler</option>
          <option value="4">4 Spieler</option>
        </select>
      </label>
      <label class="checkboxrow"><input type="checkbox" id="doubleOut" checked> Double Out (501, 301, 701, Training)</label>
      <label class="checkboxrow"><input type="checkbox" id="roundAnimation" checked> Runden-Zusammenfassung nach drei Darts anzeigen</label>
      <label class="checkboxrow"><input type="checkbox" id="pink" onchange="setPink(this.checked)"> Pummelelfe (helles Logo &amp; Wasserzeichen) 🦄</label>
      <button class="btn primary" onclick="saveSettings()">Einstellungen speichern</button>
      <button class="btn" onclick="sayScoreTest()">🔊 Weibliche Stimme testen</button>
      <div class="card" style="margin:4px 0">
        <h3>Multiplayer via FaceTime (Offline-Workaround)</h3>
        <p class="tiny">Für Live-Mitgucken nutze die <b>FaceTime-Ansicht</b> im Spiel. Für den Ergebnisvergleich kannst du einen Match-Code kopieren oder importieren.</p>
        <div class="row">
          <button class="btn sm" onclick="copyMatchCode()">📋 Match-Code kopieren</button>
          <button class="btn sm ghost" onclick="importMatchCode()">📥 Code importieren</button>
        </div>
      </div>
      <button class="btn ghost" onclick="wipeData()">🗑️ Alle gespeicherten Daten löschen</button>
    </div>
  </section>
</main>

<nav class="bottomnav">
  <button class="navbtn active" data-view="home" onclick="show('home',this)"><b>⌂</b>Start</button>
  <button class="navbtn" data-view="game" onclick="show('game',this)"><b>🎯</b>Spiel</button>
  <button class="navbtn" data-view="camera" onclick="show('camera',this)"><b>▣</b>Kamera</button>
  <button class="navbtn" data-view="settings" onclick="show('settings',this)"><b>⚙</b>Setup</button>
</nav>

<div class="celebrate" id="proto" style="overflow:auto;align-items:flex-start">
  <div class="celebratebox" style="margin:auto">
    <div class="eyebrow">SPIELPROTOKOLL</div>
    <h2 id="protoTitle"></h2>
    <div id="protoStats" style="text-align:left"></div>
    <input id="protoNote" class="field" maxlength="60" placeholder="Notiz, z. B. Revanche am Sonntag" style="margin-top:12px">
    <select id="certFor" class="field" style="margin-top:10px" aria-label="Urkunde für"></select>
    <button class="btn primary" style="width:100%;margin-top:10px" onclick="shareCert()">🏆 Urkunde mit Logo &amp; Wasserzeichen</button>
    <button class="btn ghost" style="width:100%;margin-top:8px" onclick="copyMatchCode()">📋 Match-Code für Freunde kopieren</button>
    <img id="certImg" alt="Urkunde" style="display:none;width:100%;margin-top:12px;border-radius:14px">
    <button class="btn ghost" style="width:100%;margin-top:10px" onclick="closeProto()">Schließen</button>
  </div>
</div>
<div class="toast" id="toast"></div>
<div class="celebrate" id="celebrate">
  <div class="celebratebox">
    <div class="eyebrow">ROUND COMPLETE</div>
    <h1 id="celebrateScore" style="font-size:56px;margin:8px">0</h1>
    <p id="celebrateText">Drei Darts geworfen</p>
    <div id="celebrateDarts" class="tiny"></div>
    <button class="btn primary" style="width:100%;margin-top:18px" onclick="closeCelebrate()">Weiter</button>
  </div>
</div>

<script>
const $ = id => document.getElementById(id);
if (window.top !== window.self) { document.documentElement.innerHTML = ''; throw Error('Einbetten nicht erlaubt'); }

/* Logo ohne obere/untere weiße Ränder – sauber zugeschnitten */
function makeLogoDataUrl(pink) {
  const c = document.createElement('canvas'); c.width = 512; c.height = 512;
  const x = c.getContext('2d');
  const bg = x.createRadialGradient(256, 256, 30, 256, 256, 310);
  if (pink) { bg.addColorStop(0, '#fff7fb'); bg.addColorStop(1, '#f4cfe3'); }
  else { bg.addColorStop(0, '#142924'); bg.addColorStop(1, '#080d12'); }
  x.fillStyle = bg; x.fillRect(0, 0, 512, 512);
  x.save(); x.translate(256, 232); x.scale(1.24, 1.24);
  const gCol = pink ? '#e64f9b' : '#21d58b', pCol = pink ? '#c22f7c' : '#a56bff', lineCol = pink ? '#b9598a' : '#356d5c';
  x.strokeStyle = lineCol; x.lineWidth = 2.2;
  for (const r of [145, 118, 86, 56]) { x.beginPath(); x.arc(0, 0, r, 0, Math.PI * 2); x.stroke(); }
  for (let i = 0; i < 20; i++) { const a = (i * 18 - 9) * Math.PI / 180; x.beginPath(); x.moveTo(Math.cos(a)*35, Math.sin(a)*35); x.lineTo(Math.cos(a)*145, Math.sin(a)*145); x.stroke(); }
  x.fillStyle = pink ? '#fff' : '#0c161a'; x.strokeStyle = pCol; x.lineWidth = 5;
  x.beginPath(); x.ellipse(0, 96, 96, 34, 0, 0, Math.PI * 2); x.fill(); x.stroke();
  x.strokeStyle = gCol; x.lineWidth = 2;
  for (const rx of [68, 40, 16]) { x.beginPath(); x.ellipse(0, 96, rx, rx * 0.35, 0, 0, Math.PI * 2); x.stroke(); }
  x.fillStyle = gCol; x.beginPath(); x.moveTo(0, -45); x.lineTo(-125, -108); x.lineTo(-96, -54); x.lineTo(-18, -32); x.closePath(); x.fill();
  x.fillStyle = pCol; x.beginPath(); x.moveTo(0, -45); x.lineTo(125, -108); x.lineTo(96, -54); x.lineTo(18, -32); x.closePath(); x.fill();
  const bar = x.createLinearGradient(-22, 0, 22, 0);
  bar.addColorStop(0, gCol); bar.addColorStop(0.5, pink ? '#fff' : '#d8fff0'); bar.addColorStop(1, pCol);
  x.fillStyle = bar; x.beginPath(); x.moveTo(-22, -45); x.lineTo(22, -45); x.lineTo(14, 48); x.lineTo(0, 98); x.lineTo(-14, 48); x.closePath(); x.fill();
  x.restore();
  x.textAlign = 'center';
  x.fillStyle = pink ? '#3d2b36' : '#ffffff'; x.font = '900 44px sans-serif'; x.fillText('VISUAL DART', 256, 444);
  x.fillStyle = pink ? '#9e2666' : '#9bb1aa'; x.font = '700 18px sans-serif'; x.fillText('BY TYLER · WEB APP', 256, 478);
  return c.toDataURL('image/png');
}

function applyLogoTheme(pink) {
  const url = makeLogoDataUrl(pink);
  for (const img of [$('brandLogo'), $('heroLogo')]) {
    img.onerror = () => { img.onerror = null; img.src = url; };
    if (pink) { img.src = url; }
    else {
      const test = new Image();
      test.onload = () => { img.src = 'visual_dart_logo.jpeg'; };
      test.onerror = () => { img.src = url; };
      test.src = 'visual_dart_logo.jpeg';
    }
  }
}

const SECTORS = [20,1,18,4,13,6,10,15,2,17,3,19,7,16,8,11,14,9,12,5];
const CRICKET = [15,16,17,18,19,20,25];
const FEMALE = /\b(female|woman|frau|samantha|victoria|karen|ava|zira|fiona|anna|helena|petra|katja|marlene|hedda|vicki|allison|susan|moira|tessa|aria|jenny|sandy|shelley|flo)\b|google deutsch/i;
const CAL_KEY = 'vd-calibration-v4';
const CAL_NAMES = {top:'12', right:'3', bottom:'6', left:'11'};

const load = (k, d) => { try { return JSON.parse(localStorage.getItem(k)) || d; } catch(e) { return d; } };
const store = (k, v) => { try { localStorage.setItem(k, JSON.stringify(v)); } catch(e) {} };

const settings = Object.assign({names:'Tyler, Spieler 2', lang:'de-DE', voiceUri:'', count:2, roundAnimation:true, doubleOut:true, camSide:'left', mode:'suggest', sensitivity:'medium', zoom:1, pink:false}, load('vd-settings', {}));
settings.names = String(settings.names).slice(0, 100);
settings.count = [1,2,3,4].includes(settings.count) ? settings.count : 2;
if (!['de-DE','en-US'].includes(settings.lang)) settings.lang = 'de-DE';
if (!['manual','suggest','auto'].includes(settings.mode)) settings.mode = 'suggest';
if (!['left','right','front'].includes(settings.camSide)) settings.camSide = 'left';
if (!['low','medium','high'].includes(settings.sensitivity)) settings.sensitivity = 'medium';
settings.zoom = Math.min(3, Math.max(1, Number(settings.zoom) || 1));

const savedCal = load(CAL_KEY, {});
let calibration = {};
for (const k of ['top','right','bottom','left']) {
  const p = savedCal[k];
  if (p && [p.x, p.y].every(v => Number.isFinite(v) && v >= 0 && v <= 1)) calibration[k] = {x:p.x, y:p.y};
}
let overlayOffset = {x:0, y:0};
let interactMode = 'points';

function validGame(g) {
  const num = Number.isFinite;
  return !!g && ['301','501','701','Cricket','Around the Clock','Training / Checkout'].includes(g.mode)
    && Array.isArray(g.players) && g.players.length >= 1 && g.players.length <= 4
    && g.players.every(p => p && typeof p.name === 'string' && p.marks && ['score','throws','points','cricket','clock','hits'].every(k => num(p[k])))
    && Number.isInteger(g.turn) && g.turn >= 0 && g.turn < g.players.length
    && [g.dart, g.round, g.visitStart].every(num) && Array.isArray(g.history) && Array.isArray(g.visit);
}
function setPink(on) {
  settings.pink = !!on; store('vd-settings', settings);
  $('pink').checked = !!on;
  document.body.classList.toggle('pink', !!on);
  applyLogoTheme(!!on);
}
function toggleFaceTime() { document.body.classList.toggle('facetime'); toast(document.body.classList.contains('facetime') ? 'FaceTime-Ansicht aktiv.' : 'Normale Ansicht aktiv.'); }
function wipeData() {
  if (!confirm('Einstellungen, Kalibrierung und Spielstand löschen?')) return;
  state = null;
  try { ['vd-settings', CAL_KEY, 'vd-calibration', 'vd-calibration-v2', 'vd-calibration-v3', 'vd-game'].forEach(k => localStorage.removeItem(k)); } catch(e) {}
  location.reload();
}

let state = null, mult = 1, pending = 0, lastNumber = null, undoStack = [];
let stream = null, calStep = null, baseline = null, dartMask = null, lastFrame = null, detectedHit = null;
let scanKey = '', scanCount = 0, prevFrame = null, emptyRef = null, waitEmpty = false, wakeLock = null;

const en = () => settings.lang.startsWith('en');
const tr = (de, eng) => en() ? eng : de;
const esc = s => String(s).replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));

for (const k of ['names','lang','count','camSide','mode','sensitivity']) $(k).value = settings[k];
for (const k of ['roundAnimation','doubleOut']) $(k).checked = settings[k];

function toast(t) { $('toast').textContent = t; $('toast').classList.add('show'); clearTimeout(toast.t); toast.t = setTimeout(() => $('toast').classList.remove('show'), 2600); }
function show(id) {
  document.querySelectorAll('.view').forEach(x => x.classList.toggle('active', x.id === id));
  document.querySelectorAll('.navbtn').forEach(x => x.classList.toggle('active', x.dataset.view === id));
  if (id === 'game') { render(); syncPip(); }
  if (id === 'camera') { if (stream) $('video').play().catch(() => {}); setTimeout(drawOverlay, 60); }
  window.scrollTo(0, 0);
}

/* ---------- Sprache ---------- */
function voicesFor(lang) { return ('speechSynthesis' in window) ? speechSynthesis.getVoices().filter(v => v.lang.slice(0, 2).toLowerCase() === lang.slice(0, 2)) : []; }
function populateVoices() {
  const voices = voicesFor($('lang').value); if (!voices.length) return;
  $('voiceUri').innerHTML = '<option value="">Automatisch (weiblich bevorzugt)</option>' + voices.map(v => `<option value="${esc(v.voiceURI)}">${esc(v.name)} (${esc(v.lang)})${FEMALE.test(v.name) ? ' ♀' : ''}</option>`).join('');
  if (voices.some(v => v.voiceURI === settings.voiceUri)) $('voiceUri').value = settings.voiceUri;
}
if ('speechSynthesis' in window) { speechSynthesis.addEventListener('voiceschanged', populateVoices); populateVoices(); }
function say(text) {
  if (!('speechSynthesis' in window)) return;
  speechSynthesis.cancel(); speechSynthesis.resume();
  const u = new SpeechSynthesisUtterance(text), voices = voicesFor(settings.lang);
  const chosen = voices.find(v => v.voiceURI === settings.voiceUri) || voices.find(v => FEMALE.test(v.name)) || voices[0];
  u.lang = settings.lang; if (chosen) u.voice = chosen; u.rate = 0.96; u.pitch = chosen && FEMALE.test(chosen.name) ? 1.05 : 1.2;
  speechSynthesis.speak(u);
}
function sayScoreTest() { saveSettings(); say(tr('Visual Dart bereit. Triple zwanzig, sechzig.', 'Visual Dart ready. Triple twenty, sixty.')); }
function saveSettings() {
  settings.names = $('names').value; settings.lang = $('lang').value;
  if ($('voiceUri').options.length > 1) settings.voiceUri = $('voiceUri').value;
  settings.count = +$('count').value; settings.roundAnimation = $('roundAnimation').checked;
  settings.doubleOut = $('doubleOut').checked; settings.sensitivity = $('sensitivity').value;
  store('vd-settings', settings); toast('Einstellungen gespeichert');
}

/* ---------- Spiel ---------- */
const isX01 = m => ['301','501','701','Training / Checkout'].includes(m);
const scoreOf = (n, m) => n === 25 ? (m === 2 ? 50 : 25) : n * m;
function randomTarget() { let t; do t = 2 + Math.floor(Math.random() * 119); while (!checkoutHint(t, 3, true)); return t; }
function checkoutHint(score, darts, dbl) {
  const all = []; for (const m of [3, 2, 1]) for (let n = 20; n >= 1; n--) all.push({v:n*m, m, t:(m===3?'T':m===2?'D':'')+n});
  all.push({v:50, m:2, t:'Bull'}, {v:25, m:1, t:'25'});
  const finish = x => x.v === score && (!dbl || x.m === 2);
  const find = (rest, k) => { for (const x of all) if (x.v === rest && (!dbl || x.m === 2)) return [x.t]; if (k > 1) for (const x of all) if (x.v < rest) { const f = find(rest - x.v, k - 1); if (f) return [x.t, ...f]; } return null; };
  if (score > (dbl ? 170 : 180) || score < 1) return '';
  const one = all.find(finish); if (one) return one.t;
  for (let k = 2; k <= darts; k++) { const f = find(score, k); if (f) return f.join(' '); }
  return '';
}
function newGame(mode) {
  closeProto(); saveSettings();
  const names = settings.names.split(',').map(x => x.trim()).filter(Boolean);
  while (names.length < settings.count) names.push('Spieler ' + (names.length + 1));
  state = {mode, doubleOut:settings.doubleOut, turn:0, dart:0, visit:[], round:1, history:[], winner:null,
    players:names.slice(0, settings.count).map(name => ({name, score:mode === 'Training / Checkout' ? randomTarget() : (+mode || 0), marks:{}, throws:0, points:0, cricket:0, clock:1, hits:0}))};
  state.visitStart = state.players[0].score; undoStack = []; clearThrow(); $('gameTitle').textContent = mode; show('game'); keepAwake(); say(tr('Neues Spiel. ', 'New game. ') + mode);
}
function clearThrow() { lastNumber = null; pending = 0; setMult(1); }
function setMult(m) {
  if (lastNumber === 25 && m === 3) { m = 1; toast('Triple Bull gibt es nicht.'); }
  mult = m; ['single','double','triple'].forEach((id, i) => $(id).classList.toggle('selected', i === m - 1));
  if (lastNumber !== null) pending = scoreOf(lastNumber, m); render();
}
function choose(n) { const m = lastNumber === 25 ? 1 : mult; lastNumber = n; setMult(m); }
function chooseBull(m) { lastNumber = 25; setMult(m); }
function addMiss() { lastNumber = 0; pending = 0; setMult(1); confirmThrow(); }
function mLabel(n, m) { if (n === 0) return tr('Daneben', 'Miss'); if (n === 25) return m === 2 ? 'Bullseye' : 'Single Bull'; return (m === 3 ? 'Triple ' : m === 2 ? 'Double ' : '') + n; }

function render() {
  if (!state) return;
  const cur = state.players[state.turn], x01 = isX01(state.mode);
  $('players').innerHTML = state.players.map((p, i) => {
    let main = p.score, unit = 'REST', extra = '';
    if (state.mode === 'Cricket') { main = p.cricket; unit = 'PUNKTE'; extra = '<div class="tiny">' + CRICKET.map(n => `${n === 25 ? 'B' : n}:${['–','/','X','Ⓧ'][p.marks[n] || 0]}`).join(' ') + '</div>'; }
    else if (state.mode === 'Around the Clock') { main = p.clock > 20 ? '✓' : p.clock; unit = 'ZIEL'; }
    else if (state.mode === 'Training / Checkout') extra = `<div class="tiny">Geschafft: ${p.hits}</div>`;
    return `<div class="playerbox ${i === state.turn ? 'current' : ''}"><div class="row between"><span class="playername">${esc(p.name)}</span>${i === state.turn ? `<span class="turn">${state.winner !== null ? 'SIEG' : 'AM ZUG'}</span>` : ''}</div><div class="score">${main}<small> ${unit}</small></div>${extra}<div class="tiny">${p.throws} Darts · Ø ${p.throws ? (p.points / p.throws * 3).toFixed(1) : '—'}</div></div>`;
  }).join('');
  $('turnInfo').textContent = `Aufnahme ${state.round} · Dart ${state.dart + 1}/3`;
  $('throwScore').textContent = pending;
  const code = lastNumber === null ? '—' : mLabel(lastNumber, mult);
  $('throwDetail').textContent = code + (x01 ? ' · Checkout: ' + (checkoutHint(cur.score, 3 - state.dart, state.doubleOut) || '—') : '');
  $('visitTotal').textContent = state.visit.reduce((a, x) => a + x.value, 0);
  $('history').innerHTML = state.history.slice(-9).reverse().map(h => `${esc(h.name)}: <b>${esc(h.value)}</b> (${esc(h.label)})`).join('<br>') || 'Noch keine Würfe.';
  $('legInfo').textContent = state.mode; store('vd-game', state);
}
async function keepAwake() { try { if (state && !document.hidden) wakeLock = await navigator.wakeLock?.request('screen'); } catch(e) {} }

function confirmThrow() {
  if (!state) { toast('Bitte zuerst ein Spiel starten.'); return false; }
  if (state.winner !== null) { toast('Spiel ist beendet.'); return false; }
  if (lastNumber === null) { toast('Erst ein Feld wählen oder MISS tippen.'); return false; }
  undoStack.push(JSON.stringify({state, mult, pending, lastNumber}));
  const p = state.players[state.turn], n = lastNumber, m = mult, value = pending, mode = state.mode, label = mLabel(n, m);
  let bust = false, won = false, hit = false; p.throws++;
  if (isX01(mode)) {
    const next = p.score - value; bust = next < 0 || (state.doubleOut && (next === 1 || (next === 0 && m !== 2)));
    if (bust) { p.points -= state.visit.reduce((a, x) => a + x.value, 0); p.score = state.visitStart; }
    else { p.score = next; p.points += value; if (next === 0) { if (mode === 'Training / Checkout') { p.hits++; hit = true; } else won = true; } }
  } else {
    p.points += value;
    if (mode === 'Cricket' && CRICKET.includes(n)) { const have = p.marks[n] || 0, over = Math.max(0, have + m - 3); p.marks[n] = Math.min(3, have + m); if (state.players.some(o => o !== p && (o.marks[n] || 0) < 3)) p.cricket += over * n; won = CRICKET.every(k => p.marks[k] === 3) && state.players.every(o => p.cricket >= o.cricket); }
    else if (mode === 'Around the Clock' && n === p.clock) { p.clock++; won = p.clock > 20; }
  }
  state.history.push({name:p.name, value:bust ? 'BUST' : value, label}); state.visit.push({value:bust ? 0 : value, label}); state.dart++;
  let text = bust ? tr(label + '. Bust!', label + '. Bust!') : n === 0 ? label : `${label}, ${value}`;
  const visit = state.visit.slice(), total = bust ? 0 : visit.reduce((a, x) => a + x.value, 0);
  if (!bust && n === 25 && m === 2) p.bulls = (Number(p.bulls) || 0) + 1;
  if (total === 180 && state.dart >= 3) p.max = (Number(p.max) || 0) + 1;
  if (won || bust || hit || state.dart >= 3) p.best = Math.max(Number(p.best) || 0, total);
  if (won) { state.winner = state.turn; showProtocol(); text += tr(`. Game Shot! ${p.name} gewinnt!`, `. Game shot! ${p.name} wins!`); toast(p.name + ' gewinnt!'); }
  else if (bust || hit || state.dart >= 3) {
    if (hit) text += tr('. Checkout geschafft!', '. Checkout complete!');
    text += tr(`. Aufnahme: ${total}`, `. Visit total: ${total}`);
    if (mode === 'Training / Checkout' && !bust) p.score = randomTarget();
    state.turn = (state.turn + 1) % state.players.length; if (state.turn === 0) state.round++;
    state.dart = 0; state.visit = []; state.visitStart = state.players[state.turn].score;
    if (settings.roundAnimation) showCelebrate(total, visit, bust);
    if (stream) { baseline = null; dartMask = null; waitEmpty = true; $('analysisStatus').textContent = 'Darts ziehen und aus dem Bild gehen.'; }
  }
  clearThrow(); say(text); return true;
}

function showCelebrate(total, visit, bust) { $('celebrateScore').textContent = bust ? 'BUST' : total; $('celebrateText').textContent = bust ? 'Überworfen' : 'Aufnahme abgeschlossen'; $('celebrateDarts').textContent = visit.map((x, i) => `Dart ${i + 1}: ${x.label}`).join('  ·  '); $('celebrate').classList.add('show'); clearTimeout(showCelebrate.t); if (settings.mode === 'auto' && stream) showCelebrate.t = setTimeout(closeCelebrate, 2800); }
function closeCelebrate() { $('celebrate').classList.remove('show'); }
function undo() { if (!undoStack.length) { toast('Nichts zum Rückgängigmachen'); return; } const s = JSON.parse(undoStack.pop()); state = s.state; lastNumber = s.lastNumber; pending = s.pending; closeCelebrate(); setMult(s.mult); }
function protoRows() { return state.players.map((p, i) => ({name:p.name, result:state.winner === i ? 'Sieg' : isX01(state.mode) && state.mode !== 'Training / Checkout' ? `Rest ${p.score}` : state.mode === 'Cricket' ? `${p.cricket} Punkte` : state.mode === 'Around the Clock' ? `Ziel ${Math.min(p.clock, 20)}` : `${p.hits} Checkouts`, info:`${p.throws} Darts · Ø ${p.throws ? (p.points / p.throws * 3).toFixed(1) : '0'} · Beste ${Number(p.best) || 0}`, extra:`Bullseyes ${Number(p.bulls) || 0} · 180er ${Number(p.max) || 0}`})); }
function protoHead() { return state.winner === null ? 'Spiel beendet' : state.players[state.winner].name + ' gewinnt!'; }
function showProtocol() {
  closeCelebrate(); $('protoTitle').textContent = (settings.pink ? '🦄 ' : '') + protoHead();
  $('protoStats').innerHTML = protoRows().map(r => `<p><b>${esc(r.name)}</b> · ${esc(r.result)}<br><span class="muted">${esc(r.info)}<br>${esc(r.extra)}</span>${settings.pink ? '<br>🦄 Lizenz zum Pummelelfe-Sein erteilt' : ''}</p>`).join('');
  $('certFor').innerHTML = state.players.map((p, i) => `<option value="${i}">Urkunde für ${esc(p.name)}</option>`).join('');
  $('certFor').value = String(state.winner ?? 0); $('certImg').style.display = 'none'; $('protoNote').value = ''; $('proto').classList.add('show');
}
function closeProto() { $('proto').classList.remove('show'); }

/* ---------- Urkunde mit Logo & Wasserzeichen ---------- */
function shareCert() {
  const c = document.createElement('canvas'), who = +$('certFor').value || 0, r = protoRows()[who], pink = settings.pink, isWin = state.winner === who;
  const col = pink ? {bg1:'#fff6fb', bg2:'#f7d6e8', a:'#c22f7c', b:'#e64f9b', t:'#3d2b36', m:'#7d6a75', card:'#ffffffd9', wm:'#c22f7c1f'} : {bg1:'#080d12', bg2:'#13242b', a:'#65f0b2', b:'#a56bff', t:'#ffffff', m:'#9bb1aa', card:'#0d1720d9', wm:'#65f0b214'};
  c.width = 1080; c.height = 1440;
  const x = c.getContext('2d');
  const g = x.createLinearGradient(0, 0, 1080, 1440); g.addColorStop(0, col.bg1); g.addColorStop(1, col.bg2); x.fillStyle = g; x.fillRect(0, 0, 1080, 1440);
  x.save(); x.fillStyle = col.wm; x.font = '800 30px sans-serif'; x.rotate(-22 * Math.PI / 180);
  for (let y = -400; y < 1800; y += 160) for (let px = -500; px < 1500; px += 340) x.fillText('VISUAL DART · TYLER', px, y);
  x.restore();
  const ringG = x.createLinearGradient(60, 60, 1020, 1380); ringG.addColorStop(0, col.a); ringG.addColorStop(1, col.b);
  x.strokeStyle = ringG; x.lineWidth = 10; x.strokeRect(42, 42, 996, 1356);
  x.fillStyle = col.card; x.fillRect(96, 110, 888, 1220);
  x.textAlign = 'center'; x.fillStyle = col.a; x.font = 'bold 26px sans-serif';
  x.fillText(pink ? '🦄 PUMMELELFE EDITION · VISUAL DART BY TYLER' : 'VISUAL DART BY TYLER', 540, 175);
  const logoImg = $('heroLogo'); if (logoImg && logoImg.complete && logoImg.naturalWidth) x.drawImage(logoImg, 390, 205, 300, 300);
  x.fillStyle = col.t; x.font = 'bold 62px sans-serif'; x.fillText(isWin ? 'SIEGERURKUNDE' : 'SPIELERURKUNDE', 540, 585);
  x.fillStyle = col.a; x.font = 'bold 80px sans-serif'; x.fillText(r.name, 540, 695, 800);
  x.fillStyle = col.b; x.font = 'bold 50px sans-serif'; x.fillText(r.result, 540, 770);
  const box = (lbl, val, bx, by, bw) => { x.fillStyle = pink ? '#fde8f2' : '#13222b'; x.fillRect(bx, by, bw, 146); x.strokeStyle = col.a + '66'; x.lineWidth = 2; x.strokeRect(bx, by, bw, 146); x.fillStyle = col.m; x.font = 'bold 22px sans-serif'; x.fillText(lbl, bx + bw/2, by + 48); x.fillStyle = col.t; x.font = 'bold 32px sans-serif'; x.fillText(val, bx + bw/2, by + 105, bw - 24); };
  const parts = r.info.split('·').map(s => s.trim());
  box('DARTS', parts[0] || '—', 150, 830, 245); box('SCHNITT', parts[1] || '—', 417, 830, 245); box('BESTE', parts[2] || '—', 684, 830, 245);
  x.fillStyle = col.m; x.font = 'bold 30px sans-serif'; x.fillText(r.extra, 540, 1045); x.fillText(`${state.mode} · ${new Date().toLocaleDateString('de-DE')}`, 540, 1102);
  if (pink) { x.fillStyle = col.a; x.font = 'bold 32px sans-serif'; x.fillText('Lizenz zum Pummelelfe-Sein erteilt', 540, 1168); }
  const note = $('protoNote').value.trim(); if (note) { x.fillStyle = col.t; x.font = 'italic 30px sans-serif'; x.fillText(`„${note}“`, 540, 1245, 800); }
  const url = c.toDataURL('image/png'), bytes = Uint8Array.from(atob(url.split(',')[1]), ch => ch.charCodeAt(0));
  const file = new File([bytes], 'visual-dart-urkunde.png', {type:'image/png'});
  const fallback = () => { $('certImg').src = url; $('certImg').style.display = 'block'; toast('Urkunde erstellt – lang drücken zum Speichern.'); };
  if (navigator.canShare?.({files:[file]})) navigator.share({files:[file]}).catch(e => { if (e.name !== 'AbortError') fallback(); }); else fallback();
}

function copyMatchCode() { if (!state) { toast('Kein Spiel vorhanden.'); return; } const payload = btoa(unescape(encodeURIComponent(JSON.stringify({mode:state.mode, winner:state.winner, rows:protoRows(), date:new Date().toISOString().slice(0,10)})))); navigator.clipboard?.writeText(payload).then(() => toast('Match-Code kopiert!'), () => toast('Code: ' + payload.slice(0, 28) + '…')); }
function importMatchCode() { const raw = prompt('Match-Code eines Freundes einfügen:'); if (!raw) return; try { const d = JSON.parse(decodeURIComponent(escape(atob(raw.trim())))); if (!Array.isArray(d.rows)) throw Error(); alert(`Match (${d.mode} · ${d.date}):\n` + d.rows.map(r => `${r.name}: ${r.result} (${r.info})`).join('\n')); } catch(e) { toast('Ungültiger Match-Code.'); } }
function endGame() { if (confirm('Spiel wirklich beenden?')) { if (state && state.history.length) showProtocol(); state = null; try { localStorage.removeItem('vd-game'); } catch(e) {} wakeLock?.release(); show('home'); } }

/* ---------- Auto-Kalibrierung (12 · 3 · 11 · 6) & Live-Drag ---------- */
function setInteractMode(m) {
  interactMode = m;
  $('btnDragPoints').classList.toggle('active-mode', m === 'points');
  $('btnDragGrid').classList.toggle('active-mode', m === 'grid');
  toast(m === 'grid' ? 'Overlay verschieben aktiv (in die Mitte ziehen).' : 'Punkte einzeln ziehen aktiv.');
}
function resetOverlayOffset() {
  overlayOffset = {x:0, y:0};
  drawOverlay();
  toast('Overlay-Versatz zurückgesetzt.');
}

function autoDetectBoard() {
  if (!stream || !$('video').videoWidth) { toast('Bitte zuerst die Kamera starten.'); return; }
  const f = grab(), {w, h, gray} = f;
  let best = null;
  for (let cy = Math.round(h * .25); cy <= Math.round(h * .75); cy += 10) {
    for (let cx = Math.round(w * .25); cx <= Math.round(w * .75); cx += 10) {
      const maxR = Math.min(cx, cy, w - cx, h - cy) * .96;
      if (maxR < 50) continue;
      for (let r = Math.round(maxR * .5); r <= maxR; r += 8) {
        let ringScore = 0;
        for (const [dx, dy] of [[0,-r],[r,0],[0,r],[-r,0]]) {
          const x = Math.round(cx + dx), y = Math.round(cy + dy);
          const inner = gray[Math.round(cy + dy * .88) * w + Math.round(cx + dx * .88)];
          const outer = gray[Math.min(h-1, Math.round(cy + dy * 1.06)) * w + Math.min(w-1, Math.round(cx + dx * 1.06))];
          ringScore += Math.abs(inner - outer);
        }
        if (!best || ringScore > best.score) best = {cx, cy, r, score:ringScore};
      }
    }
  }
  if (!best) { toast('Board nicht erkannt.'); return; }
  overlayOffset = {x:0, y:0};
  calibration = {
    top:    {x: best.cx / w, y: (best.cy - best.r) / h}, // 12
    right:  {x: (best.cx + best.r) / w, y: best.cy / h}, // 3
    bottom: {x: best.cx / w, y: (best.cy + best.r) / h}, // 6
    left:   {x: (best.cx - best.r) / w, y: best.cy / h}  // 11
  };
  store(CAL_KEY, calibration);
  calStatus('Auto-Kalibriert auf 12 · 3 · 11 · 6 – bei Bedarf Punkte ziehen.');
  drawOverlay();
  toast('Board auf 12 · 3 · 11 · 6 ausgerichtet.');
}

let dragState = null;
function screenToNorm(clientX, clientY) {
  const r = $('camStage').getBoundingClientRect();
  return {x:(clientX - r.left) / r.width, y:(clientY - r.top) / r.height};
}
function hitCalPoint(p) {
  let found = null, bestD = 0.065;
  for (const [k, pt] of Object.entries(calibration)) {
    const d = Math.hypot(pt.x + overlayOffset.x - p.x, pt.y + overlayOffset.y - p.y);
    if (d < bestD) { bestD = d; found = k; }
  }
  return found;
}
$('camStage').addEventListener('pointerdown', e => {
  const v = $('video'); if (!v.videoWidth) return;
  const p = screenToNorm(e.clientX, e.clientY);
  if (calStep) {
    calibration[calStep] = {x: p.x - overlayOffset.x, y: p.y - overlayOffset.y};
    calStep = null; calStatus(calPoints() ? 'Gitter prüfen und speichern.' : ''); drawOverlay();
    return;
  }
  const nearPt = interactMode === 'points' ? hitCalPoint(p) : null;
  if (nearPt) {
    dragState = {type:'point', key:nearPt, moved:false};
    $('camStage').setPointerCapture(e.pointerId);
    return;
  }
  if (interactMode === 'grid' && Object.keys(calibration).length) {
    dragState = {type:'grid', start:p, orig:{...overlayOffset}, moved:false};
    $('camStage').setPointerCapture(e.pointerId);
    return;
  }
  dragState = {type:'tap', p, moved:false};
});
$('camStage').addEventListener('pointermove', e => {
  if (!dragState) return;
  const p = screenToNorm(e.clientX, e.clientY);
  if (dragState.type === 'point') {
    dragState.moved = true;
    calibration[dragState.key] = {x: Math.min(1, Math.max(0, p.x - overlayOffset.x)), y: Math.min(1, Math.max(0, p.y - overlayOffset.y))};
    drawOverlay();
  } else if (dragState.type === 'grid') {
    dragState.moved = true;
    overlayOffset = {x: dragState.orig.x + (p.x - dragState.start.x), y: dragState.orig.y + (p.y - dragState.start.y)};
    drawOverlay();
  }
});
$('camStage').addEventListener('pointerup', e => {
  if (!dragState) return;
  if (dragState.type === 'point' && dragState.moved) {
    store(CAL_KEY, calibration);
    calStatus('Kalibrierungspunkt angepasst.');
  } else if (dragState.type === 'grid' && dragState.moved) {
    for (const k of Object.keys(calibration)) {
      calibration[k] = {x: calibration[k].x + overlayOffset.x, y: calibration[k].y + overlayOffset.y};
    }
    overlayOffset = {x:0, y:0};
    store(CAL_KEY, calibration);
    calStatus('Overlay-Position übernommen.');
    drawOverlay();
  } else if (dragState.type === 'tap') {
    const h = mapPoint(dragState.p.x, dragState.p.y);
    if (h) { stopScan(); lastFrame = grab(); propose(h, 'Manuell gesetzt'); }
  }
  dragState = null;
});

/* ---------- Kamera, Zoom & Auto-Erkennung ---------- */
function setZoom(z) { settings.zoom = Math.min(3, Math.max(1, +z || 1)); store('vd-settings', settings); $('zoomSlider').value = String(settings.zoom); $('zoomLabel').textContent = settings.zoom.toFixed(1) + '×'; $('camStage').style.transform = `scale(${settings.zoom})`; drawOverlay(); }
$('camWrap').addEventListener('wheel', e => { if (!stream) return; e.preventDefault(); setZoom(settings.zoom + (e.deltaY < 0 ? 0.2 : -0.2)); }, {passive:false});
function syncPip() { const pv = $('pipVideo'); if (stream) { if (pv.srcObject !== stream) pv.srcObject = stream; pv.play().catch(() => {}); $('pipBadge').textContent = baseline ? 'Ref OK' : 'Live'; $('pipInfo').textContent = settings.mode === 'auto' ? 'Auto-Eintrag aktiv' : settings.mode === 'suggest' ? 'Auto-Vorschlag aktiv' : 'Manuell'; } else { pv.srcObject = null; $('pipBadge').textContent = 'Aus'; $('pipInfo').textContent = 'Kamera starten für gleichzeitige Erkennung.'; } }
async function ensureCamAndPip() { if (!stream) await startCamera(); syncPip(); }
async function startCamera() {
  const v = $('video'), s = $('cameraStatus');
  try {
    if (!window.isSecureContext || !navigator.mediaDevices?.getUserMedia) throw Error('Kamera braucht HTTPS oder localhost.');
    stopCamera(); stream = await navigator.mediaDevices.getUserMedia({video:{facingMode:{ideal:'environment'}, width:{ideal:1280}, height:{ideal:720}}, audio:false});
    v.srcObject = stream; await v.play(); setZoom(settings.zoom); syncPip(); s.innerHTML = '<strong>Kamera aktiv.</strong> Auto-Kalibrieren nutzen oder Overlay verschieben.';
  } catch(e) { const msg = {NotAllowedError:'Berechtigung verweigert.', NotFoundError:'Keine Kamera gefunden.', NotReadableError:'Kamera wird bereits genutzt.'}; s.textContent = msg[e.name] || e.message; }
}
function stopScan() { scanKey = ''; scanCount = 0; prevFrame = null; }
function setMode(m) { settings.mode = m; store('vd-settings', settings); stopScan(); syncPip(); if (m === 'auto') say(tr('Automatik an.', 'Automatic mode on.')); }
function stopCamera() { stopScan(); stream?.getTracks().forEach(t => t.stop()); stream = null; baseline = null; dartMask = null; emptyRef = null; waitEmpty = false; detectedHit = null; $('video').srcObject = null; setApply(false); syncPip(); drawOverlay(); $('cameraStatus').textContent = 'Kamera gestoppt.'; }
function fitVideo() { const v = $('video'); if (v.videoWidth) { v.style.aspectRatio = `${v.videoWidth} / ${v.videoHeight}`; baseline = null; dartMask = null; emptyRef = null; setTimeout(drawOverlay, 60); } }
$('video').addEventListener('loadedmetadata', fitVideo); $('video').addEventListener('resize', fitVideo);
function setCal(k) { calStep = k; stopScan(); toast('Tippe im Bild auf: ' + CAL_NAMES[k]); }
function calStatus(t) { const n = Object.keys(CAL_NAMES).filter(k => calibration[k]).length; $('calStatus').textContent = t || (n ? `${n}/4 Punkte gesetzt (12 · 3 · 11 · 6).` : 'Noch nicht kalibriert.'); }
function saveCalibration() { if (!mapPoint(.5, .5)) { toast('Bitte alle vier Punkte korrekt setzen.'); return; } store(CAL_KEY, calibration); calStatus('Kalibrierung gespeichert.'); }
function resetCalibration() { calibration = {}; overlayOffset = {x:0, y:0}; detectedHit = null; try { localStorage.removeItem(CAL_KEY); } catch(e) {} setApply(false); calStatus(); drawOverlay(); }

const BOARD = {top:[0,-1], right:[1,0], bottom:[0,1], left:[-1,0]};
function homography(from, to) {
  const M = []; from.forEach(([x, y], i) => { const [X, Y] = to[i]; M.push([x, y, 1, 0, 0, 0, -x*X, -y*X, X], [0, 0, 0, x, y, 1, -x*Y, -y*Y, Y]); });
  for (let c = 0; c < 8; c++) { let p = c; for (let r = c + 1; r < 8; r++) if (Math.abs(M[r][c]) > Math.abs(M[p][c])) p = r; if (Math.abs(M[p][c]) < 1e-9) return null; [M[c], M[p]] = [M[p], M[c]]; for (let r = 0; r < 8; r++) { if (r === c) continue; const f = M[r][c] / M[c][c]; for (let k = c; k < 9; k++) M[r][k] -= f * M[c][k]; } }
  const h = M.map((row, i) => row[8] / row[i]); return (x, y) => { const w = h[6]*x + h[7]*y + 1; return [(h[0]*x + h[1]*y + h[2]) / w, (h[3]*x + h[4]*y + h[5]) / w]; };
}
function calPoints() { const keys = Object.keys(BOARD); if (!keys.every(k => calibration[k])) return null; const pts = keys.map(k => [calibration[k].x + overlayOffset.x, calibration[k].y + overlayOffset.y]); return pts.every((a, i) => { const b = pts[(i+1) % 4], c = pts[(i+2) % 4]; return (b[0]-a[0]) * (c[1]-b[1]) - (b[1]-a[1]) * (c[0]-b[0]) > 0; }) ? pts : null; }
function toBoard(px, py) { const pts = calPoints(), H = pts && homography(pts, Object.values(BOARD)); if (!H) return null; const [a, b] = H(px, py); return {a, b}; }
function mapPoint(px, py) {
  const q = toBoard(px, py); if (!q) return null;
  const d = Math.hypot(q.a, q.b), angle = (Math.atan2(q.b, q.a) * 180 / Math.PI + 450) % 360;
  let number = SECTORS[Math.floor((angle + 9) / 18) % 20], m = 1;
  if (d <= 0.0374) { number = 25; m = 2; } else if (d <= 0.0935) number = 25; else if (d > 1) number = 0; else if (d >= 0.953) m = 2; else if (d >= 0.582 && d <= 0.629) m = 3;
  const code = number === 0 ? 'MISS' : number === 25 ? (m === 2 ? 'BULL' : '25') : ['S','D','T'][m - 1] + number;
  return {number, mult:m, score:scoreOf(number, m), code, px, py};
}
function grab() {
  const v = $('video'), c = document.createElement('canvas'); c.width = 640; c.height = Math.round(640 * v.videoHeight / v.videoWidth);
  const ctx = c.getContext('2d', {willReadFrequently:true}), z = settings.zoom, sw = v.videoWidth / z, sh = v.videoHeight / z;
  ctx.drawImage(v, (v.videoWidth - sw) / 2, (v.videoHeight - sh) / 2, sw, sh, 0, 0, c.width, c.height);
  const d = ctx.getImageData(0, 0, c.width, c.height).data, n = c.width * c.height, gray = new Float32Array(n), rg = new Float32Array(n), gb = new Float32Array(n);
  for (let i = 0; i < n; i++) { const r = d[i*4], g = d[i*4+1], b = d[i*4+2]; gray[i] = .3 * r + .59 * g + .11 * b; rg[i] = r - g; gb[i] = g - b; }
  return {w:c.width, h:c.height, gray, rg, gb};
}
function captureBaseline() { if (!stream || !$('video').videoWidth) { toast('Bitte zuerst Kamera starten.'); return; } baseline = grab(); dartMask = null; detectedHit = null; stopScan(); waitEmpty = false; if (!state || state.dart === 0 || !emptyRef) emptyRef = baseline; setApply(false); syncPip(); drawOverlay(); $('analysisStatus').textContent = 'Referenz gespeichert. Jetzt einen Dart werfen.'; }
function thresholdFor() { return settings.sensitivity === 'high' ? 24 : settings.sensitivity === 'low' ? 42 : 32; }
function findTip(a, b, ignoreMask) {
  const {w, h} = a, n = w * h, thr = thresholdFor(); let shift = 0; for (let i = 0; i < n; i++) shift += b.gray[i] - a.gray[i]; shift /= n;
  const on = new Uint8Array(n); let changed = 0;
  for (let i = 0; i < n; i++) { if (ignoreMask && ignoreMask[i]) continue; const dL = Math.abs(b.gray[i] - a.gray[i] - shift), dC = 0.35 * (Math.abs(b.rg[i] - a.rg[i]) + Math.abs(b.gb[i] - a.gb[i])); if (dL + dC > thr * 1.25) { on[i] = 1; changed++; } }
  if (changed > n * .22) return {error:'Zu viel Bewegung oder Lichtwechsel.'};
  let best = [];
  for (let s = 0; s < n; s++) { if (!on[s]) continue; const blob = [s]; on[s] = 0; for (let k = 0; k < blob.length; k++) { const i = blob[k], x = i % w; for (const j of [x > 0 ? i-1 : -1, x < w-1 ? i+1 : -1, i-w, i+w, i-w-1, i-w+1, i+w-1, i+w+1]) if (j >= 0 && j < n && on[j]) { on[j] = 0; blob.push(j); } } if (blob.length > best.length) best = blob; }
  if (best.length < 48) return {none:true, error:'Keine deutliche Änderung erkannt.'};
  const pts = best.map(i => [i % w, Math.floor(i / w)]), mx = pts.reduce((s, p) => s + p[0], 0) / pts.length, my = pts.reduce((s, p) => s + p[1], 0) / pts.length;
  let xx = 0, yy = 0, xy = 0; for (const [x, y] of pts) { xx += (x-mx)**2; yy += (y-my)**2; xy += (x-mx)*(y-my); }
  const th = .5 * Math.atan2(2*xy, xx - yy), cx = Math.cos(th), cy = Math.sin(th);
  const proj = pts.map(([x, y]) => ({x, y, l:(x-mx)*cx + (y-my)*cy, s:-(x-mx)*cy + (y-my)*cx})).sort((p, q) => p.l - q.l);
  const k = Math.max(4, Math.floor(proj.length * .12)), width = list => Math.max(...list.map(p => p.s)) - Math.min(...list.map(p => p.s));
  let tip = width(proj.slice(0, k)) <= width(proj.slice(-k)) ? proj[0] : proj[proj.length - 1];
  const first = proj[0], last = proj[proj.length - 1];
  if (settings.camSide !== 'front' && Math.abs(last.x - first.x) > .25 * Math.hypot(last.x - first.x, last.y - first.y)) { const leftEnd = first.x < last.x ? first : last, rightEnd = leftEnd === first ? last : first; tip = settings.camSide === 'left' ? leftEnd : rightEnd; }
  return {px:tip.x / w, py:tip.y / h, size:best.length / n, blob:best};
}
function analyseFrame(silent) { if (!baseline || !stream) { if (!silent) toast('Kamera starten und Referenz aufnehmen.'); return; } if (!mapPoint(.5, .5)) { if (!silent) toast('Bitte zuerst alle 4 Punkte kalibrieren.'); return; } const frame = grab(), tip = findTip(baseline, frame, dartMask); if (tip.error) { scanKey = ''; scanCount = 0; $('camDetectionBadge').textContent = 'Kein Treffer'; if (!silent) $('analysisStatus').textContent = tip.error; return; } lastFrame = frame; propose(mapPoint(tip.px, tip.py), 'Treffer-Vorschlag'); }
function setApply(on) { $('applyDetectedBtn').disabled = !on; $('applyAndConfirmBtn').disabled = !on || !state; if (!on) $('camDetectionBadge').textContent = 'Bereit'; }
function propose(hit, title) { detectedHit = hit; setApply(true); drawOverlay(); $('camDetectionBadge').textContent = `${hit.code} · ${hit.score}`; $('pipBadge').textContent = hit.code; $('analysisStatus').innerHTML = `<strong>${title}: ${hit.code} (${hit.score} Punkte)</strong> Kurz prüfen oder übernehmen.`; }
function applyDetectedThrow(book) {
  if (!detectedHit) return; if (!state) { toast('Bitte zuerst ein Spiel starten.'); return; }
  const h = detectedHit; detectedHit = null;
  if (lastFrame && baseline) { const tip = findTip(baseline, lastFrame, dartMask); if (tip.blob) { if (!dartMask) dartMask = new Uint8Array(lastFrame.w * lastFrame.h); for (const idx of tip.blob) dartMask[idx] = 1; } }
  setApply(false); drawOverlay(); if (!book) show('game'); lastNumber = h.number; setMult(h.mult);
  if (!book) { say(mLabel(h.number, h.mult)); return; }
  if (confirmThrow()) $('analysisStatus').innerHTML = `<strong>Gebucht: ${h.code} (${h.score}).</strong> Nächsten Dart werfen.`;
}
function drawOverlay() {
  const c = $('overlay'), v = $('video'), k = window.devicePixelRatio || 1, W = v.clientWidth, H = v.clientHeight;
  if (!W) return; c.width = W * k; c.height = H * k; const ctx = c.getContext('2d'); ctx.scale(k, k); ctx.font = 'bold 13px sans-serif';
  const dot = (p, label, color, r) => {
    const x = (p.x + overlayOffset.x) * W, y = (p.y + overlayOffset.y) * H;
    ctx.beginPath(); ctx.arc(x, y, r, 0, Math.PI * 2); ctx.fillStyle = color + '33'; ctx.fill(); ctx.strokeStyle = color; ctx.lineWidth = 3; ctx.stroke();
    ctx.fillStyle = '#fff'; ctx.fillText(label, Math.min(x + 11, W - 40), Math.max(16, y - 10));
  };
  const pts = calPoints(), P = pts && homography(Object.values(BOARD), pts);
  if (P) {
    ctx.strokeStyle = '#65f0b2bb'; ctx.lineWidth = 1.4;
    const line = list => { ctx.beginPath(); list.forEach(([a, b], i) => { const [x, y] = P(a, b); ctx[i ? 'lineTo' : 'moveTo'](x * W, y * H); }); ctx.stroke(); };
    const at = (deg, r) => [Math.sin(deg * Math.PI / 180) * r, -Math.cos(deg * Math.PI / 180) * r];
    for (const r of [1, .953, .629, .582, .0935, .0374]) line([...Array(73)].map((_, i) => at(i * 5, r)));
    for (let d = 9; d < 360; d += 18) line([at(d, .0935), at(d, 1)]);
    const [cx, cy] = P(0, 0);
    ctx.strokeStyle = '#e5c46b'; ctx.beginPath(); ctx.moveTo(cx*W - 10, cy*H); ctx.lineTo(cx*W + 10, cy*H); ctx.moveTo(cx*W, cy*H - 10); ctx.lineTo(cx*W, cy*H + 10); ctx.stroke();
  }
  for (const [key, p] of Object.entries(calibration)) dot(p, CAL_NAMES[key], '#a56bff', 9);
  if (detectedHit) dot({x:detectedHit.px - overlayOffset.x, y:detectedHit.py - overlayOffset.y}, `${detectedHit.code} (${detectedHit.score})`, '#e5c46b', 12);
}
function changed(a, b) { const n = a.gray.length; let shift = 0, c = 0; for (let i = 0; i < n; i++) shift += b.gray[i] - a.gray[i]; shift /= n; for (let i = 0; i < n; i++) if (Math.abs(b.gray[i] - a.gray[i] - shift) > 32) c++; return c / n; }
function tick() {
  const mode = settings.mode, activeTab = $('camera').classList.contains('active') || $('game').classList.contains('active');
  if (mode === 'manual' || !stream || !emptyRef || calStep || document.hidden || !activeTab || !mapPoint(.5, .5)) return;
  if (mode === 'auto' && (!state || state.winner !== null)) return;
  const frame = grab(), still = prevFrame && changed(prevFrame, frame) < .0015; prevFrame = frame;
  if (!still) { scanKey = ''; scanCount = 0; return; }
  if (waitEmpty) { if (findTip(emptyRef, frame, null).none) { baseline = frame; dartMask = null; waitEmpty = false; detectedHit = null; setApply(false); syncPip(); drawOverlay(); $('analysisStatus').textContent = 'Board ist frei. Nächster Wurf.'; } return; }
  if (!baseline || (mode === 'suggest' && detectedHit)) return;
  const tip = findTip(baseline, frame, dartMask); if (tip.error || tip.size > .07) { scanKey = ''; scanCount = 0; return; }
  const q = toBoard(tip.px, tip.py); if (!q || Math.hypot(q.a, q.b) > 1.35) return;
  const hit = mapPoint(tip.px, tip.py);
  if (scanKey !== hit.code) { scanKey = hit.code; scanCount = 1; return; }
  scanCount++; const needed = mode === 'auto' ? 3 : 2;
  $('camDetectionBadge').textContent = `Stabilisiere ${hit.code} (${scanCount}/${needed})`;
  if (scanCount < needed) return;
  scanKey = ''; scanCount = 0; lastFrame = frame; propose(hit, 'Auto-Treffer');
  if (mode === 'auto') applyDetectedThrow(true);
}
setInterval(tick, 650);
function camUndo() { undo(); waitEmpty = false; baseline = lastFrame; dartMask = null; detectedHit = null; stopScan(); setApply(false); drawOverlay(); }
document.addEventListener('visibilitychange', () => { if (document.hidden) { if (stream) { stopCamera(); $('cameraStatus').textContent = 'Kamera aus Datenschutzgründen beendet.'; } return; } keepAwake(); if (stream) { if (stream.getTracks().some(t => t.readyState === 'ended')) stopCamera(); else { $('video').play().catch(() => {}); syncPip(); } } drawOverlay(); });
window.addEventListener('resize', drawOverlay);

$('numbers').innerHTML = [...Array(20)].map((_, i) => `<button onclick="choose(${i+1})">${i+1}</button>`).join('') + '<button style="grid-column:span 2" onclick="chooseBull(1)">BULL 25</button><button style="grid-column:span 3;background:#2b1d49;border-color:#a56bff" onclick="chooseBull(2)">🎯 BULLSEYE 50</button>';
setPink(settings.pink === true); setZoom(settings.zoom); calStatus();
state = load('vd-game', null); if (!validGame(state)) state = null;
if (state) { $('gameTitle').textContent = state.mode; render(); toast('Laufendes Spiel wiederhergestellt (Tab „Spiel“).'); }
</script>
</body>
</html>
