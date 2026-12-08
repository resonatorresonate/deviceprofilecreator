<!doctype html>
<html lang="de">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>GlyphOverlay · Device Profile Calibrator</title>
<style>
:root{
  --bg:#0c0c10; --bg2:#14141a; --bg3:#1b1b23; --line:#2b2b36;
  --fg:#e9e9f2; --dim:#9a9ab0; --acc:#ffc65c; --blue:#b8bbff;
  --ok:#57d6a0; --warn:#ffb347; --err:#ff7070;
  --mono:ui-monospace,SFMono-Regular,"Cascadia Mono",Consolas,monospace;
}
*{box-sizing:border-box}
html,body{margin:0;height:100%}
body{background:var(--bg);color:var(--fg);font:14px/1.45 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
header{padding:11px 18px;border-bottom:1px solid var(--line);background:linear-gradient(180deg,#1a1a23,#0f0f14);display:flex;gap:14px;align-items:baseline;flex-wrap:wrap}
header h1{margin:0;font-size:15px;letter-spacing:.08em;text-transform:uppercase;font-weight:600}
header .sub{color:var(--dim);font-size:12.5px}
main{display:grid;grid-template-columns:minmax(340px,1fr) 470px;align-items:start}
@media (max-width:1080px){main{grid-template-columns:1fr}}
.stage{position:relative;padding:10px;border-right:1px solid var(--line);min-height:60vh}
@media (max-width:1080px){.stage{border-right:0;border-bottom:1px solid var(--line)}}
.toolbar{display:flex;gap:6px;align-items:center;flex-wrap:wrap;margin-bottom:8px}
.toolbar .sp{flex:1}
.canvas-wrap{overflow:auto;max-height:calc(100vh - 150px);border:1px solid var(--line);border-radius:8px;background:#000;
  background-image:linear-gradient(45deg,#0a0a0d 25%,transparent 25%),linear-gradient(-45deg,#0a0a0d 25%,transparent 25%),linear-gradient(45deg,transparent 75%,#0a0a0d 75%),linear-gradient(-45deg,transparent 75%,#0a0a0d 75%);
  background-size:16px 16px;background-position:0 0,0 8px,8px -8px,-8px 0}
canvas{display:block;cursor:crosshair}
.loupe{position:absolute;right:24px;bottom:24px;width:170px;background:#0b0b10ee;border:1px solid var(--line);border-radius:8px;padding:6px;pointer-events:none;opacity:0;transition:opacity .12s}
.loupe.on{opacity:1}
.loupe canvas{width:156px;height:156px;image-rendering:pixelated;border-radius:4px}
.loupe .info{font:11px/1.35 var(--mono);color:var(--dim);margin-top:4px;white-space:pre-wrap}
.panel{max-height:calc(100vh - 42px);overflow:auto;padding:0 16px 40px}
.panel section{padding:14px 0;border-bottom:1px solid var(--line)}
.panel h2{margin:0 0 8px;font-size:12px;letter-spacing:.12em;text-transform:uppercase;color:var(--dim);font-weight:600}
.hint{color:var(--dim);font-size:12.5px;margin:6px 0}
.kv{font:12px/1.5 var(--mono);color:var(--dim);white-space:pre-wrap}
.row{display:flex;gap:8px;flex-wrap:wrap;align-items:center;margin:8px 0}
button{background:var(--bg3);color:var(--fg);border:1px solid var(--line);border-radius:6px;padding:6px 10px;font:13px inherit;cursor:pointer}
button:hover{border-color:#3d3d4d;background:#22222c}
button.primary{background:#2a2113;border-color:#5a4a24;color:var(--acc)}
button.ghost{background:transparent}
button.danger{color:var(--err)}
button.mini{padding:2px 7px;font-size:11.5px}
input[type=text],input[type=number]{background:#101016;border:1px solid var(--line);color:var(--fg);border-radius:6px;padding:5px 8px;font:13px var(--mono);width:100%}
input[type=number]{text-align:right}
input[type=file]{font-size:12px;color:var(--dim);max-width:100%}
label.f{display:grid;grid-template-columns:1fr 92px;gap:8px;align-items:center;margin:4px 0}
label.f span{font-size:12.5px;color:var(--dim)}
label.f span b{color:var(--fg);font-weight:500}
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.grid2 label.f{grid-template-columns:1fr 74px}
ol.steps{list-style:none;margin:6px 0;padding:0}
ol.steps li{display:grid;grid-template-columns:22px 1fr auto auto;gap:8px;align-items:center;padding:5px 6px;border-radius:6px;border:1px solid transparent}
ol.steps li.set{background:#12221a;border-color:#1f4634}
ol.steps li.active{background:#241d10;border-color:#5a4a24}
ol.steps .idx{font:11px var(--mono);color:var(--dim);text-align:right}
ol.steps .lab{font-size:12.5px}
ol.steps .lab small{display:block;color:var(--dim);font-size:11px}
ol.steps .val{font:11.5px var(--mono);color:var(--ok);min-width:74px;text-align:right}
ol.steps .val.none{color:#55556a}
.checks{margin-top:8px;font-size:12.5px}
.checks div{padding:3px 0;display:flex;gap:8px}
.checks .i{width:16px;flex:none}
.ok{color:var(--ok)} .warn{color:var(--warn)} .err{color:var(--err)} .dim{color:var(--dim)}
pre{background:#0a0a0f;border:1px solid var(--line);border-radius:8px;padding:10px;overflow:auto;font:12px/1.5 var(--mono);white-space:pre;margin:8px 0}
pre .c{color:#6f7f6f}
.badge{display:inline-block;padding:2px 8px;border-radius:999px;font:12px var(--mono);border:1px solid var(--line);background:#101018}
.badge.inp{color:var(--acc);border-color:#5a4a24}
.badge.out{color:var(--blue);border-color:#39406e}
.badge.ina{color:#8a8aa0}
table{width:100%;border-collapse:collapse;font:11.5px var(--mono)}
th,td{text-align:left;padding:3px 6px;border-bottom:1px solid #1e1e27}
th{color:var(--dim);font-weight:500}
td.n{text-align:right}
.sw{display:inline-block;width:9px;height:9px;border-radius:2px;border:1px solid #0006;vertical-align:-1px;margin-right:5px}
.test h3{margin:12px 0 4px;font-size:12px;color:var(--dim);font-weight:600;letter-spacing:.06em;text-transform:uppercase}
.saved{list-style:none;margin:6px 0;padding:0;font-size:12.5px}
.saved li{display:grid;grid-template-columns:1fr auto auto;gap:8px;padding:5px 6px;border-bottom:1px solid #1c1c25;align-items:center}
.saved .nm{font:12px var(--mono)}
.saved .mt{color:var(--dim);font-size:11px}
details{margin-top:6px}
summary{cursor:pointer;color:var(--dim);font-size:12.5px}
details p,details ul{font-size:12.5px;color:var(--dim)}
kbd{font:11px var(--mono);background:#1c1c26;border:1px solid var(--line);border-bottom-width:2px;border-radius:4px;padding:1px 5px}
</style>
</head>
<body>
<header>
  <h1>GlyphOverlay · Device Profile Calibrator</h1>
  <span class="sub">Screenshot → auto-calibration or manual anchors → an importable <code>.json</code> profile</span>
</header>

<main>
  <section class="stage">
    <div class="toolbar">
      <button id="btnFit" class="mini">Fit</button>
      <button id="btn100" class="mini">1:1</button>
      <button id="btnZoomOut" class="mini">−</button>
      <span id="zoomLbl" class="dim" style="font:11.5px var(--mono)">100 %</span>
      <button id="btnZoomIn" class="mini">+</button>
      <span class="sp"></span>
      <label class="dim" style="font-size:12px"><input type="checkbox" id="showDots" checked> Dots</label>
      <label class="dim" style="font-size:12px"><input type="checkbox" id="showState" checked> Hex bar</label>
      <label class="dim" style="font-size:12px"><input type="checkbox" id="showMini" checked> Mini glyphs</label>
      <label class="dim" style="font-size:12px"><input type="checkbox" id="showRect"> Overlay frame</label>
    </div>
    <div class="canvas-wrap" id="wrap"><canvas id="view" width="640" height="360"></canvas></div>
    <div class="loupe" id="loupe">
      <canvas id="loupeCv" width="156" height="156"></canvas>
      <div class="info" id="loupeInfo"></div>
    </div>
  </section>

  <aside class="panel">
    <section>
      <h2>1 · Screenshot</h2>
      <div class="row"><input type="file" id="file" accept="image/png,image/jpeg,image/webp,image/*"></div>
      <p class="hint">Drop an image here or press <kbd>Ctrl</kbd>+<kbd>V</kbd>. Best results come from an
        unscaled screenshot at full resolution. Downscaled screenshots work too: enter the real device width in
        section 3 and the tool scales back up.</p>
      <div class="kv" id="imgInfo">no image loaded</div>
    </section>

    <section>
      <h2>2 · Calibrate</h2>
      <p class="hint">Fastest route: <b>Auto-calibrate</b> – the tool finds the hexagon bar, the timer bar and all
        11 dots on its own. If that fails (different skin, HUD covering things), set the 8 anchors by hand: pick a
        row, then click the spot in the image. Arrow keys nudge by 1 px (<kbd>Shift</kbd> = 10 px),
        <kbd>Esc</kbd> leaves the placement mode.</p>
      <div class="row">
        <button id="btnAuto" class="primary">Auto-calibrate</button>
        <button id="btnRecompute">Compute from anchors</button>
        <button id="btnClearAnchors" class="ghost">Clear anchors</button>
      </div>
      <ol class="steps" id="steps"></ol>
    </section>

    <section>
      <h2>3 · Values</h2>
      <p class="hint">All values are device pixels at full resolution. The names shown are the fields of the
        profile file. If the screenshot was downscaled, enter the real device width – anchors rescale
        automatically.</p>
      <label class="f"><span><b>Device width</b> · screenWidth</span><input type="number" id="mWidth" step="1" min="1"></label>
      <label class="f"><span><b>Device height</b> · screenHeight</span><input type="number" id="mHeight" step="1" min="200"></label>
      <label class="f"><span><b>Hexagon pitch</b> · stateHalfWidth</span><input type="number" id="mStateWidth" step="1"></label>
      <label class="f"><span><b>Glow row</b> · stateActiveY</span><input type="number" id="mActiveY" step="1"></label>
      <label class="f"><span><b>Hexagon edge</b> · stateY</span><input type="number" id="mStateY" step="1"></label>
      <label class="f"><span><b>Timer bar</b> · stateInputY</span><input type="number" id="mInputY" step="1"></label>
      <label class="f"><span><b>Left margin</b> · glyphMinX_raw</span><input type="number" id="mMargin" step="1"></label>
      <label class="f"><span><b>Dots top</b> · glyphMinY_raw</span><input type="number" id="mMinY" step="1"></label>
      <label class="f"><span><b>Dots bottom</b> · glyphMaxY_raw</span><input type="number" id="mMaxY" step="1"></label>
      <label class="f"><span><b>Dot diameter</b> · glyphRadius_raw</span><input type="number" id="mDiameter" step="2" min="2"></label>
      <label class="f"><span><b>Screenshot offset</b> · displayOffsetY</span><input type="number" id="mOffset" step="1" value="0"></label>
      <div class="checks" id="checks"></div>
    </section>

    <section>
      <h2>4 · Detection test (on the image)</h2>
      <p class="hint">Checks the computed coordinates against the loaded screenshot, using the same thresholds as
        the app (yellow #FFC65C, blue #B8BBFF, white = every channel ≥ 128).</p>
      <label class="dim" style="font-size:12.5px;display:block;margin-bottom:6px">
        <input type="checkbox" id="zCheck"> Check the inactive → active transition (<code>z = true</code>)
      </label>
      <div class="test" id="testOut"></div>
    </section>

    <section>
      <h2>5 &middot; Output</h2>
      <label class="f"><span><b>Profile name</b> &middot; name</span><input type="text" id="mName" value="newdevice" maxlength="64"></label>
      <label class="f"><span><b>Note</b> (browser only, not in the file)</span><input type="text" id="mNote" placeholder="e.g. Pixel 8, 1080x2400"></label>
      <label class="f"><span><b>Mini glyph row</b> &middot; miniGlyphY</span><input type="number" id="mMini" step="1" value="-1"></label>
      <div class="checks">
        <div><label><input type="checkbox" id="fA11y" checked> Automatic drawing (autodraw)</label></div>
        <div><label><input type="checkbox" id="fFlash" checked> Fast speed profile</label></div>
        <div><label><input type="checkbox" id="fDev" checked> Developer tools</label></div>
        <div><label><input type="checkbox" id="fCrash" checked> Crash log export</label></div>
      </div>
      <pre id="jsonOut"></pre>
      <div id="appIssues"></div>
      <p class="hint">Save the file, copy it to the phone (<code>adb push mydevice.json /sdcard/Download/</code>) and
        import it in the app under <b>Settings &rarr; DEVICE PROFILE &rarr; IMPORT</b>. Without a loaded profile the
        overlay does not start. Unknown fields are ignored by the app, so extra keys you add by hand are harmless.</p>
      <div class="row">
        <button id="btnDownload" class="primary">Download .json</button>
        <button id="btnCopyJson" class="ghost">Copy JSON</button>
        <button id="btnSaveLocal" class="ghost">Keep in browser</button>
        <input type="file" id="importFile" accept=".json,application/json">
      </div>
      <ul id="savedList" class="saved"></ul>

      <details>
        <summary>Quick help: what gets measured where?</summary>
        <ul>
          <li><b>Hexagon pitch</b>: distance between the centres of two <i>adjacent</i> hexagons. Always click two
            neighbours &ndash; the bar shows 3, 4 or 5 hexagons depending on the sequence, and the outer ones then
            do not sit on the 5-wide grid.</li>
          <li><b>Glow row</b>: the row that carries the yellow glow of the active hexagon. On hexagons that end in a
            point at the top, this is the same row as the edge &ndash; then <code>stateActiveY</code> and
            <code>stateY</code> may be equal.</li>
          <li><b>Hexagon edge</b> (<code>stateY</code>): the row where a blue pixel sits at the hexagon centre. This
            value drives <b>two</b> things: the sample row of the detection <i>and</i> the position of the mini
            glyphs (the app draws them upward from there). To keep the mini glyphs <b>inside</b> the hexagon, use the
            <b>lower</b> corner; on the top edge they would float above it. <code>stateActiveY</code> may sit higher,
            independently.</li>
          <li><b>Timer bar</b>: the middle of the yellow bar. <b>Black</b> there means output (the game shows a
            sequence), <b>not black</b> means input (the player is drawing).</li>
          <li><b>Left margin / dots top / dots bottom</b> are the <b>outer edges</b> of the dot circles, not their
            centres &ndash; the radius is added and subtracted for you.</li>
          <li><b>Screenshot offset</b>: use it when the screenshot is shifted against the real screen (for example a
            capture without the status bar). On export the offset is folded into every Y value, because the app works
            in plain screen coordinates.</li>
          <li>Check: the preview dots must sit exactly on the game dots, and the &ldquo;glyph&rdquo; test must report
            the right name for the sequence shown in the screenshot.</li>
        </ul>
      </details>
    </section>
  </aside>
</main>

<script>
"use strict";

/* ------------------------------------------------------------------ *
 *  1. Daten: Glyphen-Tabelle (aus Glyph.java, Reihenfolge = Deklaration)
 * ------------------------------------------------------------------ */
const GLYPHS = [{name:"_1",seq:[2,3]},{name:"_3",seq:[2,7,5,8,3]},{name:"Abandon",seq:[6,1,3,5,7,9]},{name:"Adapt",seq:[0,3,5,8]},{name:"Advance",seq:[1,2,4]},{name:"After",seq:[5,7,9,10,8,5]},{name:"Again",seq:[1,2,3,5,7,8]},{name:"All",seq:[0,1,6,10,9,4,0]},{name:"Answer",seq:[2,7,8,5]},{name:"Attack",seq:[1,2,4,7,10]},{name:"Avoid",seq:[0,4,7,9,8]},{name:"Barrier",seq:[4,5,8,10]},{name:"Before",seq:[0,2,5,3,1,0]},{name:"Begin",seq:[4,3,6,8]},{name:"Human",seq:[2,3,6,8,7,2]},{name:"Body",seq:[2,5,7,2]},{name:"Breathe",seq:[0,2,5,7,9]},{name:"Call",seq:[4,2,5]},{name:"Capture",seq:[9,8,5,3,1,6]},{name:"Change",seq:[3,5,6,8]},{name:"Chaos",seq:[1,0,4,9,7,5,3,6]},{name:"Clear",seq:[4,5,6]},{name:"ClearAll",seq:[4,5,6,1,0,4,9,10,6]},{name:"Complex",seq:[3,5,2,7]},{name:"Conflict",seq:[1,2,3,8,7,10]},{name:"Consequence",seq:[0,2,3,8,10]},{name:"Contemplate",seq:[7,5,2,3,6,10,9,4]},{name:"Contract",seq:[8,7,10]},{name:"Courage",seq:[1,2,3,8]},{name:"Create",seq:[1,3,5,7,9]},{name:"Creativity",seq:[2,5,6,2]},{name:"Thought",seq:[3,1,0,2,5,8,10,9,7]},{name:"Danger",seq:[4,2,5,6]},{name:"Data",seq:[4,7,5,3,6]},{name:"Defend",seq:[0,3,6,8,9]},{name:"Destination",seq:[6,10,9]},{name:"Destiny",seq:[2,5,7,8,3,6]},{name:"Destroy",seq:[0,2,5,8,10]},{name:"Deteriorate",seq:[2,5,3,1]},{name:"Die",seq:[1,3,5,8,10]},{name:"Difficult",seq:[3,5,8,7,9]},{name:"Discover",seq:[1,6,10,9]},{name:"Distance",seq:[1,0,4]},{name:"Easy",seq:[6,3,5,7]},{name:"End",seq:[4,5,6,8,9,4]},{name:"Enlightened",seq:[2,7,5,2,4,9,10,6]},{name:"Equal",seq:[3,2,7,8]},{name:"Escape",seq:[4,9,7,2,3]},{name:"Evolution",seq:[4,5,2,3]},{name:"Failure",seq:[4,5,7,8]},{name:"Fear",seq:[2,7,8,9]},{name:"Field",seq:[0,3,6,8,9,0]},{name:"Follow",seq:[4,7,9,10]},{name:"Forget",seq:[1,3]},{name:"Future",seq:[9,7,8,10]},{name:"Gain",seq:[0,3]},{name:"Civilization",seq:[0,2,3,8,7,9]},{name:"Grow",seq:[1,2,3]},{name:"Harm",seq:[10,8,5,2,4,7,5]},{name:"Harmony",seq:[4,2,5,8,6,3,5,7,4]},{name:"Have",seq:[8,5,3,6]},{name:"Heart",seq:[0,1,6,10,9,7,5,2,0]},{name:"Help",seq:[0,2,5,3,8]},{name:"Hide",seq:[2,7,9,8,3]},{name:"I",seq:[2,6,7,2]},{name:"Ignore",seq:[8,10]},{name:"Imperfect",seq:[5,2,3,5,7,3]},{name:"Improve",seq:[8,5,7,9]},{name:"Impure",seq:[6,5,2,3,5]},{name:"Intelligence",seq:[1,3,2,5,7,9]},{name:"Interrupt",seq:[4,5,3,1,0,2,5,6]},{name:"Journey",seq:[6,1,0,2,5,7,9]},{name:"Key",seq:[6,5,2,3,5,7,8,5]},{name:"Knowledge",seq:[2,5,7,6,2]},{name:"L",seq:[2,3,8]},{name:"Lead",seq:[4,0,1,3,6]},{name:"Legacy",seq:[1,3,2,0,4,9,7,8,10]},{name:"Less",seq:[2,5,7]},{name:"Liberate",seq:[1,2,5,7,9,4]},{name:"Lie",seq:[3,2,5,8,7,5]},{name:"Link",seq:[0,9]},{name:"LiveAgain",seq:[1,2,3,5,7,9]},{name:"Lose",seq:[8,9]},{name:"Message",seq:[1,2,5,8,9]},{name:"Mind",seq:[2,3,6,5,2]},{name:"More",seq:[3,5,8]},{name:"Mystery",seq:[0,2,7,4,2,3]},{name:"N",seq:[3,2,5,8,7]},{name:"NZeer",seq:[6,5,4,2,5,7,4]},{name:"Nature",seq:[1,3,2,7,8,10]},{name:"Nemesis",seq:[0,2,5,8,10,1,3,5,7,9,0]},{name:"New",seq:[7,8,10]},{name:"Not",seq:[2,7,8]},{name:"Nourish",seq:[1,3,5,6,1]},{name:"Old",seq:[0,2,3]},{name:"Open",seq:[3,6,8,3]},{name:"OpenAll",seq:[6,8,3,6,10,9,4,0,1,6]},{name:"Portal",seq:[0,1,3,8,10,9,7,2,0]},{name:"Osiris",seq:[1,2,7,5,2,4,7,10,1]},{name:"Past",seq:[0,2,3,1]},{name:"Path",seq:[1,3,5,4]},{name:"Perfection",seq:[4,5,3,1,6,10,8,5]},{name:"Perspective",seq:[1,3,5,7,4,2,5,8,10]},{name:"Potential",seq:[4,5,8,10,9]},{name:"Presence",seq:[3,2,5,7,8,3,6,8]},{name:"Present",seq:[2,3,8,7]},{name:"Pure",seq:[4,5,8,7,5]},{name:"Pursue",seq:[0,2,4,7]},{name:"Chase",seq:[1,3,2,5,4]},{name:"Question",seq:[4,7,2,3]},{name:"React",seq:[7,2,5,8,10]},{name:"Rebel",seq:[0,3,5,7,9,10]},{name:"Recharge",seq:[4,5,2,0,4]},{name:"Resistance",seq:[7,2,4,5,6,3]},{name:"Response",seq:[5,8,6]},{name:"Restraint",seq:[0,2,5,8,10,6]},{name:"Retreat",seq:[4,7,10]},{name:"Safety",seq:[1,2,7,10]},{name:"Save",seq:[3,5,8,9]},{name:"See",seq:[2,4]},{name:"Seek",seq:[5,7,2,3,8]},{name:"Self",seq:[1,6,10]},{name:"Separate",seq:[0,2,3,5,7,8,10]},{name:"Shapers",seq:[1,3,2,4,7,8,10]},{name:"Share",seq:[6,1,3,8,10]},{name:"Shield",seq:[2,3,6,8,7,4,2]},{name:"Simple",seq:[3,8]},{name:"Soul",seq:[5,6,8,7,5]},{name:"Stability",seq:[1,3,8,10]},{name:"Star",seq:[0,2,5,3,1,3,5,4,5,6,5,7,9,7,5,8,10]},{name:"Strong",seq:[2,3,8,7,2]},{name:"Sustain",seq:[4,5,7,9,10,8,5,6]},{name:"Technology",seq:[9,7,5,3,2,5,8,10]},{name:"Them",seq:[4,3,8]},{name:"Toast",seq:[0,2,1,10,7,9,0]},{name:"Together",seq:[1,3,5,7,2,5]},{name:"Truth",seq:[2,3,5,7,8,5,2]},{name:"Unbounded",seq:[5,7,2,3,8,9,4,0,1,6,10]},{name:"Use",seq:[5,8,9]},{name:"Victory",seq:[2,4,7,6,2]},{name:"Want",seq:[1,3,6,8]},{name:"Us",seq:[2,7,6]},{name:"Weak",seq:[0,2,7,8]},{name:"Worth",seq:[0,3,5,8,9]},{name:"XM",seq:[2,3,5,8,7,2]},{name:"You",seq:[3,4,8,3]}];
GLYPHS.forEach(g => { g.bitset = g.seq.reduce((a, i) => a | (1 << i), 0); });

/* 11 relative dot positions of the glyph grid (x, y) inside the unit square */
const POINTS = [
  [0.0, 0.25], [0.0, 0.75], [0.25, 0.375], [0.25, 0.625],
  [0.5, 0.0],  [0.5, 0.5],  [0.5, 1.0],
  [0.75, 0.375], [0.75, 0.625], [1.0, 0.25], [1.0, 0.75]
];

/* colours and tolerance as in StateDetector */
const C_YELLOW = [255, 198, 92];
const C_BLUE   = [184, 187, 255];
const C_BLACK  = [0, 0, 0];
const COLOR_TOL = 100;

/* anchor steps */
const STEPS = [
  { key:"hexA",   label:"Hexagon A - centre",    hint:"x; any hexagon on the bar", xOnly:true },
  { key:"hexB",   label:"Hexagon B - centre",    hint:"x; the direct neighbour of A", xOnly:true },
  { key:"stateY", label:"Hexagon edge (bottom)", hint:"lower blue corner - also fixes the mini glyphs (y)" },
  { key:"inputY", label:"Timer bar",            hint:"middle of the yellow bar (y)" },
  { key:"dotL",   label:"Dot upper left",       hint:"centre of that dot" },
  { key:"dotR",   label:"Dot upper right",      hint:"centre of that dot" },
  { key:"dotT",   label:"Dot top centre",       hint:"centre (y)" },
  { key:"dotB",   label:"Dot bottom centre",    hint:"centre (y)" }
];

/* ------------------------------------------------------------------ *
 *  2. State
 * ------------------------------------------------------------------ */
const S = {
  img: null, off: null, pxData: null, iw: 0, ih: 0,
  zoom: 1, fit: true,
  anchors: {},          // key -> {x, y} in image pixels
  active: null,
  scale: 1,             // device pixels per image pixel
  lastTotal: 0,         // last recognised sequence length (3-5)
  hexGeom: null         // {top, bottom} from auto-calibration
};

/* ------------------------------------------------------------------ *
 *  3. DOM
 * ------------------------------------------------------------------ */
const $ = id => document.getElementById(id);
const view = $("view"), vctx = view.getContext("2d");
const wrap = $("wrap");
const loupe = $("loupe"), loupeCv = $("loupeCv"), lctx = loupeCv.getContext("2d");

const F = {
  width:$("mWidth"), stateWidth:$("mStateWidth"), activeY:$("mActiveY"),
  stateY:$("mStateY"), inputY:$("mInputY"), margin:$("mMargin"),
  minY:$("mMinY"), maxY:$("mMaxY"), diameter:$("mDiameter"),
  offset:$("mOffset"), name:$("mName"), note:$("mNote"),
  height:$("mHeight"), mini:$("mMini")
};

/* ------------------------------------------------------------------ *
 *  4. Loading the image
 * ------------------------------------------------------------------ */
function loadImageFromDataURL(url, fileName) {
  const img = new Image();
  img.onload = () => {
    S.img = img;
    S.iw = img.naturalWidth;
    S.ih = img.naturalHeight;
    const off = document.createElement("canvas");
    off.width = S.iw; off.height = S.ih;
    const oc = off.getContext("2d", { willReadFrequently:true });
    oc.drawImage(img, 0, 0);
    try {
      S.pxData = oc.getImageData(0, 0, S.iw, S.ih).data;
    } catch (e) {
      S.pxData = null;
    }
    S.off = off;
    S.anchors = {};
    S.active = null;
    F.width.value = S.iw; F.height.value = S.ih;
    $("imgInfo").textContent =
      `File: ${fileName || "image"}\nSize: ${S.iw} × ${S.ih} px` +
      (S.pxData ? "" : "\nNote: pixel access is blocked by the browser - anchors and values still work, the detection test does not.");
    if (S.fit) fitZoom(); else draw();
    renderSteps();
    sync();
  };
  img.onerror = () => alert("The image could not be loaded.");
  img.src = url;
}

function readFile(file) {
  if (!file || !/^image\//.test(file.type)) return;
  const fr = new FileReader();
  fr.onload = () => loadImageFromDataURL(fr.result, file.name);
  fr.readAsDataURL(file);
}

$("file").addEventListener("change", e => readFile(e.target.files[0]));

document.addEventListener("paste", e => {
  const items = (e.clipboardData || {}).items || [];
  for (const it of items) {
    if (it.type && it.type.startsWith("image/")) {
      readFile(it.getAsFile());
      e.preventDefault();
      return;
    }
  }
});

wrap.addEventListener("dragover", e => { e.preventDefault(); });
wrap.addEventListener("drop", e => {
  e.preventDefault();
  const f = e.dataTransfer.files && e.dataTransfer.files[0];
  readFile(f);
});

/* ------------------------------------------------------------------ *
 *  5. Zoom / Zeichnen
 * ------------------------------------------------------------------ */
function fitZoom() {
  if (!S.img) return;
  const avail = Math.max(200, wrap.clientWidth - 4);
  S.zoom = Math.min(2, Math.max(0.05, avail / S.iw));
  S.fit = true;
  draw();
}
function setZoom(z) {
  S.fit = false;
  S.zoom = Math.min(6, Math.max(0.05, z));
  draw();
}
function syncZoomLabel() {
  $("zoomLbl").textContent = Math.round(S.zoom * 100) + " %";
}

function draw() {
  if (!S.img) {
    view.width = 640; view.height = 360;
    vctx.clearRect(0, 0, 640, 360);
    vctx.fillStyle = "#111116";
    vctx.fillRect(0, 0, 640, 360);
    vctx.fillStyle = "#8a8aa0";
    vctx.font = "14px system-ui, sans-serif";
    vctx.fillText("Load a screenshot: pick a file, drop it here or press Ctrl+V", 28, 60);
    vctx.fillText("Then press Auto-calibrate, or set the anchors yourself.", 28, 86);
    syncZoomLabel();
    return;
  }
  view.width = Math.max(1, Math.round(S.iw * S.zoom));
  view.height = Math.max(1, Math.round(S.ih * S.zoom));
  vctx.imageSmoothingEnabled = S.zoom < 1;
  vctx.drawImage(S.img, 0, 0, view.width, view.height);
  syncZoomLabel();

  const M = readMetrics();
  const X = M ? expand(M) : null;

  /* --- state bar --- */
  if ($("showState").checked && X) {

    // y-Linien
    lineY(M.stateY, "#b8bbff88", "stateY");
    lineY(M.stateActiveY, "#ffc65c88", "stateActiveY");
    lineY(M.stateInputY, "#ff9d3a88", "stateInputY");

    // 9 Samplepunkte
    for (let i = 0; i < 9; i++) {
      const dx = Math.trunc(X.stateMaxX * i / 8) + Math.trunc(X.stateMinX * (8 - i) / 8);
      const c = pxDev(dx, M.stateActiveY);
      const c2 = pxDev(dx, M.stateY);
      const px = devToCanvasX(dx), py = devToCanvasY(M.stateY);
      vctx.strokeStyle = "rgba(255,255,255,.55)";
      vctx.lineWidth = 1;
      vctx.beginPath(); vctx.arc(px, py, 4, 0, 7); vctx.stroke();
      vctx.font = "10px ui-monospace, monospace";
      vctx.fillStyle = "#9a9ab0";
      vctx.fillText(String(i), px - 3, py - 7);
      if (i % 2 === 0 && c2) { vctx.fillStyle = rgbCss(c2); vctx.beginPath(); vctx.arc(px, py, 2, 0, 7); vctx.fill(); }
      if (c) { vctx.fillStyle = rgbCss(c); vctx.fillRect(px - 1, py - 12, 2, 2); }
    }
    // Mitte
    vline(devToCanvasX(X.centerX), "#ffffff33");
  }

  /* --- Dots --- */
  if ($("showDots").checked && X) {
    const r = (M.diameter / 2) / S.scale;
    for (let i = 0; i < 11; i++) {
      const p = posDev(i, X);
      const cx = devToCanvasX(p.x), cy = devToCanvasY(p.y);
      const c = pxDev(p.x, p.y);
      const white = c && isWhite(c);
      vctx.beginPath();
      vctx.arc(cx, cy, Math.max(2, r * S.zoom), 0, 7);
      vctx.strokeStyle = white ? "rgba(90,230,160,.95)" : "rgba(255,120,120,.75)";
      vctx.lineWidth = white ? 2 : 1;
      vctx.stroke();
      vctx.font = "10px ui-monospace, monospace";
      vctx.fillStyle = white ? "rgba(90,230,160,.95)" : "rgba(255,140,140,.9)";
      vctx.fillText(String(i), cx + 4, cy - 4);
    }
  }

  /* --- mini glyphs (OverlayView.getRectF) --- */
  if ($("showMini").checked && X) {
    const len = (S.lastTotal >= 3 && S.lastTotal <= 5) ? S.lastTotal : 5;
    const width = X.stateMaxX - X.stateMinX;
    const off = M.offset || 0;
    vctx.setLineDash([4, 3]);
    vctx.lineWidth = 1.5;
    const top = M.stateY + off - 0.16 * width;
    const bot = M.stateY + off - 0.045 * width;
    for (let i = 0; i < len; i++) {
      const cx = X.stateMinX + (width / 8) * ((5 - len) + i * 2);
      const half = 0.05 * width;
      vctx.strokeStyle = "rgba(120,200,255,.9)";
      vctx.strokeRect(devToCanvasX(cx - half), devToCanvasY(top),
                      (2 * half) / S.scale * S.zoom, (bot - top) / S.scale * S.zoom);
      vctx.fillStyle = "rgba(120,200,255,.95)";
      vctx.font = "10px ui-monospace, monospace";
      vctx.fillText("m" + (i + 1), devToCanvasX(cx - half) + 2, devToCanvasY(top) - 3);
      vctx.strokeStyle = "rgba(120,200,255,.55)";
      vctx.beginPath();
      vctx.moveTo(devToCanvasX(cx) - 6, devToCanvasY((top + bot) / 2));
      vctx.lineTo(devToCanvasX(cx) + 6, devToCanvasY((top + bot) / 2));
      vctx.stroke();
    }
    vctx.setLineDash([]);
    vctx.fillStyle = "rgba(120,200,255,.8)";
    vctx.font = "10px ui-monospace, monospace";
    vctx.fillText(`Miniaturen ${len}× · y ${Math.round(top)}…${Math.round(bot)}`, 6, devToCanvasY(top) + 12);
  }

  /* --- overlay frame (as in OverlayView) --- */
  if ($("showRect").checked && X) {
    vctx.strokeStyle = "rgba(255,128,128,.9)";
    vctx.lineWidth = 2;
    vctx.strokeRect(devToCanvasX(X.glyphMinX), devToCanvasY(X.glyphMinY + M.offset),
                    (X.glyphMaxX - X.glyphMinX) / S.scale * S.zoom,
                    (X.glyphMaxY - X.glyphMinY) / S.scale * S.zoom);
    vctx.fillStyle = "rgba(255,128,128,.75)";
    vctx.font = "11px ui-monospace, monospace";
    vctx.fillText("Overlay-Glyph", devToCanvasX(X.glyphMinX) + 6, devToCanvasY(X.glyphMinY + M.offset) - 6);
  }

  /* --- anchors --- */
  for (const st of STEPS) {
    const a = S.anchors[st.key];
    if (!a) continue;
    const cx = a.x * S.zoom, cy = a.y * S.zoom;
    const active = S.active === st.key;
    vctx.strokeStyle = active ? "#ffc65c" : "rgba(120,220,255,.95)";
    vctx.lineWidth = active ? 2 : 1.5;
    const s = 7;
    vctx.beginPath();
    vctx.moveTo(cx - s, cy); vctx.lineTo(cx + s, cy);
    vctx.moveTo(cx, cy - s); vctx.lineTo(cx, cy + s);
    vctx.stroke();
    vctx.beginPath(); vctx.arc(cx, cy, 3.5, 0, 7); vctx.stroke();
    vctx.font = "600 11px ui-monospace, monospace";
    const txt = st.key + (st.xOnly ? " (x)" : "");
    const w = vctx.measureText(txt).width;
    vctx.fillStyle = "rgba(6,6,10,.82)";
    vctx.fillRect(cx + 8, cy - 15, w + 8, 15);
    vctx.fillStyle = active ? "#ffc65c" : "#7fd8ff";
    vctx.fillText(txt, cx + 12, cy - 4);
  }
}

function lineY(y, color, label) {
  const cy = devToCanvasY(y);
  vctx.strokeStyle = color;
  vctx.lineWidth = 1;
  vctx.setLineDash([5, 4]);
  vctx.beginPath(); vctx.moveTo(0, cy); vctx.lineTo(view.width, cy); vctx.stroke();
  vctx.setLineDash([]);
  vctx.fillStyle = color;
  vctx.font = "10px ui-monospace, monospace";
  vctx.fillText(label + " " + Math.round(y), 6, cy - 4);
}
function vline(x, color) {
  vctx.strokeStyle = color; vctx.lineWidth = 1;
  vctx.beginPath(); vctx.moveTo(x, 0); vctx.lineTo(x, view.height); vctx.stroke();
}

const devToCanvasX = v => (v / S.scale) * S.zoom;
const devToCanvasY = v => (v / S.scale) * S.zoom;

/* ------------------------------------------------------------------ *
 *  6. Pixelzugriff
 * ------------------------------------------------------------------ */
function px(x, y) {
  if (!S.pxData) return null;
  const X = Math.round(x), Y = Math.round(y);
  if (X < 0 || Y < 0 || X >= S.iw || Y >= S.ih) return null;
  const i = (Y * S.iw + X) * 4;
  return { r: S.pxData[i], g: S.pxData[i + 1], b: S.pxData[i + 2], x: X, y: Y };
}
function pxDev(dx, dy) { return px(dx / S.scale, dy / S.scale); }
const isWhite = c => (c.r & 128) === 128 && (c.g & 128) === 128 && (c.b & 128) === 128;
function sameColor(c, ref) {
  if (!c) return false;
  return Math.abs(c.r - ref[0]) + Math.abs(c.g - ref[1]) + Math.abs(c.b - ref[2]) <= COLOR_TOL;
}
const rgbCss = c => `rgb(${c.r},${c.g},${c.b})`;
const rgbTxt = c => c ? `${c.r},${c.g},${c.b}` : "—";

/* ------------------------------------------------------------------ *
 *  7. Metriken: lesen, erweitern, aus Ankern berechnen
 * ------------------------------------------------------------------ */
function num(el) {
  const v = el.value.trim();
  if (v === "") return null;
  const n = Number(v);
  return Number.isFinite(n) ? n : null;
}
function readMetrics() {
  const m = {
    width: num(F.width), stateWidth: num(F.stateWidth), stateActiveY: num(F.activeY),
    stateY: num(F.stateY), inputY: num(F.inputY), margin: num(F.margin),
    minY: num(F.minY), maxY: num(F.maxY), diameter: num(F.diameter),
    offset: num(F.offset) || 0
  };
  for (const k of ["width","stateWidth","stateActiveY","stateY","inputY","margin","minY","maxY","diameter"])
    if (m[k] === null) return null;
  return m;
}

function expand(m) {
  const W = Math.trunc(m.width);
  const centerX = Math.trunc(W / 2);
  const stateMinX = centerX - 2 * Math.trunc(m.stateWidth);
  const stateMaxX = W - stateMinX;
  const glyphRadius = Math.trunc(m.diameter / 2);
  const glyphMinX = Math.trunc(m.margin) + glyphRadius;
  const glyphMaxX = W - glyphMinX;
  const glyphMinY = Math.trunc(m.minY) + glyphRadius;
  const glyphMaxY = Math.trunc(m.maxY) - glyphRadius;
  return { ...m, W, centerX, stateMinX, stateMaxX, glyphRadius, glyphMinX, glyphMaxX, glyphMinY, glyphMaxY };
}

/* Java: (int)(glyphMinX * (1 - t) + glyphMaxX * t) */
function posDev(i, X) {
  const [t, u] = POINTS[i];
  return {
    x: Math.trunc(X.glyphMinX * (1 - t) + X.glyphMaxX * t),
    y: Math.trunc(X.glyphMinY * (1 - u) + X.glyphMaxY * u)
  };
}

function anchorsComplete() {
  return STEPS.every(s => S.anchors[s.key]);
}

function recomputeFromAnchors(silent) {
  if (!anchorsComplete()) {
    if (!silent) alert("Set all 8 anchors first.");
    return false;
  }
  const a = S.anchors;
  const W = Math.round(num(F.width) || S.iw);
  S.scale = W / S.iw;

  const dev = p => ({ x: p.x * S.scale, y: p.y * S.scale });
  const hA = dev(a.hexA), hB = dev(a.hexB);
  // Two adjacent hexagons: their distance IS the pitch (regardless of how)
  // many hexagons the sequence shows - 3, 4 or 5).
  const pitch = Math.max(20, Math.round(Math.abs(hB.x - hA.x)));
  const dotL = dev(a.dotL), dotR = dev(a.dotR), dotT = dev(a.dotT), dotB = dev(a.dotB);

  const diameter = Math.trunc(num(F.diameter) || 46);
  const r = Math.trunc(diameter / 2);

  // keep the glow row if a plausible value was already entered
  let glow = 0;
  const prevA = num(F.activeY), prevS = num(F.stateY);
  if (prevA !== null && prevS !== null && prevA <= prevS && prevS - prevA < 300)
    glow = prevS - prevA;

  const stateY = Math.round(a.stateY.y * S.scale);
  const inputY = Math.round(a.inputY.y * S.scale);
  const margin = Math.round(((dotL.x + (W - dotR.x)) / 2) - r);
  const minY = Math.round(dotT.y - r);
  const maxY = Math.round(dotB.y + r);

  F.width.value = W;
  F.stateWidth.value = pitch;
  F.stateY.value = stateY;
  F.activeY.value = stateY - glow;
  F.inputY.value = inputY;
  F.margin.value = margin;
  F.minY.value = minY;
  F.maxY.value = maxY;
  F.diameter.value = diameter;

  sync();
  return true;
}

/* ------------------------------------------------------------------ *
 *  7b. Automatic calibration (bar, timer, dots)
 * ------------------------------------------------------------------ */
function runsAt(y, pred, minLen) {
  const out = [];
  let start = -1;
  for (let x = 0; x < S.iw; x++) {
    const c = px(x, y);
    const on = !!c && pred(c);
    if (on && start < 0) start = x;
    if ((!on || x === S.iw - 1) && start >= 0) {
      const end = on ? x : x - 1;
      if (end - start + 1 >= (minLen || 1)) out.push([start, end]);
      start = -1;
    }
  }
  return out;
}

const isBlueOrYellow = c => sameColor(c, C_BLUE) || sameColor(c, C_YELLOW);

function median(arr) {
  const a = arr.slice().sort((x, y) => x - y);
  return a.length % 2 ? a[(a.length - 1) / 2] : (a[a.length / 2 - 1] + a[a.length / 2]) / 2;
}

/* Hexagon row: looks for the line holding several short, evenly
 * spread blue/yellow segments (the hexagon corners). */
function autoState() {
  const lo = Math.round(S.ih * 0.05), hi = Math.round(S.ih * 0.48);
  let best = null;
  for (let y = lo; y <= hi; y++) {
    const runs = runsAt(y, isBlueOrYellow, 4).filter(r => r[1] - r[0] + 1 <= 46);
    if (runs.length < 3) continue;
    const centers = runs.map(r => (r[0] + r[1]) / 2);
    const gaps = [];
    for (let i = 1; i < centers.length; i++) gaps.push(centers[i] - centers[i - 1]);
    const avg = gaps.reduce((a, b) => a + b, 0) / gaps.length;
    if (avg < 60 || avg > 400) continue;
    const dev = Math.max.apply(null, gaps.map(g => Math.abs(g - avg)));
    if (dev > 5) continue;
    const mid = (centers[0] + centers[centers.length - 1]) / 2;
    const offC = Math.abs(mid - S.iw / 2);
    if (offC > avg / 2 + 6) continue;
    const score = runs.length * 1000 - dev * 20 - offC - Math.abs(avg - 172);
    if (!best || score > best.score) best = { y, avg, dev, offC, centers, score };
  }
  if (!best) return null;

  const sameRow = y => runsAt(y, isBlueOrYellow, 4).filter(r => r[1] - r[0] + 1 <= 46).length === best.centers.length;
  let y0 = best.y, y1 = best.y;
  while (y0 - 1 > lo && sameRow(y0 - 1)) y0--;
  while (y1 + 1 < hi && sameRow(y1 + 1)) y1++;
  const stateY = Math.round((y0 + y1) / 2);

  return { pitch: Math.round(best.avg), centers: best.centers,
           hexTop: y0, hexTopEnd: y1, stateY, dev: best.dev };
}

/* Timer bar: wide yellow band below the hexagon row. */
function autoInputY(stateY) {
  let band = null;
  for (let y = stateY + 8; y < S.ih; y++) {
    const runs = runsAt(y, c => sameColor(c, C_YELLOW), 20);
    const wide = runs.some(r => r[1] - r[0] + 1 >= S.iw * 0.5);
    if (wide) {
      if (!band) band = { y0: y, y1: y }; else band.y1 = y;
    } else if (band) break;
  }
  return band ? Math.round((band.y0 + band.y1) / 2) : null;
}

/* Lower tip of the hexagons: last narrow blue/yellow cap above the
 * timer bar (for hexagons that end in a lower point). */
function autoHexBottom(centers, hexTop, inputY) {
  const xA = Math.round(centers[0]);
  const limit = (inputY !== null ? inputY : Math.min(hexTop + 600, S.ih)) - 1;
  for (let y = limit; y > hexTop; y--) {
    const runs = runsAt(y, isBlueOrYellow, 3).filter(r => r[1] - r[0] + 1 <= 46);
    if (runs.some(r => Math.abs((r[0] + r[1]) / 2 - xA) <= 14)) return y;
  }
  return null;
}

/* stateY drives two things: the sample row of the detection AND the position of
 * the mini glyphs (OverlayView.getRectF draws upward from stateY, from
 * -0.16 to -0.045 of the bar width = stateY - 0.41*pitch to -0.115*pitch).
 *
 * If stateY sits on the top edge, the mini glyphs hang entirely above the
 * hexagon (too high). So choose the sample row as low as possible while
 * staying inside the hexagon and only while the detection there
 * stays unambiguous. The band then sits centred in the hexagons. */
function tuneStateY(st, inputY, activeY) {
  if (st.hexBottom === null) return st.stateY;
  const width = 4 * st.pitch;
  const ideal = (st.hexTop + st.hexBottom) / 2 + 0.1025 * width;
  let best = null;
  for (let y = st.hexTop; y <= st.hexBottom; y++) {
    const M = { width: S.iw, stateWidth: st.pitch, stateActiveY: activeY, stateY: y,
                inputY: inputY !== null ? inputY : 0, margin: 112, minY: 0, maxY: 0,
                diameter: 46, offset: 0 };
    if (detectState(M, false).fail) continue;
    const d = Math.abs(y - ideal);
    if (!best || d < best.d) best = { y, d };
  }
  return best ? best.y : st.stateY;
}

/* Row of the yellow glow (active hexagon). Looking for the row where
 * exactly ONE hexagon centre is yellow - with two yellow segments the app
 * reads the state as inactive. */
function tuneActiveY(st) {
  if (st.hexBottom === null) return st.stateY;
  for (let y = st.hexTop; y <= st.hexBottom; y++) {
    let n = 0;
    for (const cx of st.centers) {
      const c = px(cx, y);
      if (c && sameColor(c, C_YELLOW)) n++;
    }
    if (n === 1) return y;
  }
  return st.stateY;
}

/* Dots: bright rings below the timer bar, found as connected
 * regions (flood fill on the brightness mask). */
function autoDots(inputY) {
  if (!S.pxData) return null;
  const w = S.iw, h = S.ih;
  const yLo = Math.max(0, Math.round((inputY !== null ? inputY : S.ih * 0.3) + 40));
  const nY = h - yLo;
  if (nY < 50) return null;
  const mask = new Uint8Array(w * nY);
  for (let y = yLo; y < h; y++) {
    const row = (y - yLo) * w, base = y * w * 4;
    for (let x = 0; x < w; x++) {
      const i = base + x * 4;
      if ((S.pxData[i] & 128) && (S.pxData[i + 1] & 128) && (S.pxData[i + 2] & 128)) mask[row + x] = 1;
    }
  }
  const seen = new Uint8Array(w * nY);
  const clusters = [];
  const stack = [];
  for (let i = 0; i < mask.length; i++) {
    if (!mask[i] || seen[i]) continue;
    stack.length = 0; stack.push(i); seen[i] = 1;
    let x0 = w, x1 = 0, y0 = nY, y1 = 0, cnt = 0;
    while (stack.length) {
      const p = stack.pop();
      const yy = (p / w) | 0, xx = p - yy * w;
      cnt++;
      if (xx < x0) x0 = xx;
      if (xx > x1) x1 = xx;
      if (yy < y0) y0 = yy;
      if (yy > y1) y1 = yy;
      for (let dy = -1; dy <= 1; dy++) {
        for (let dx = -1; dx <= 1; dx++) {
          const nx = xx + dx, ny = yy + dy;
          if (nx < 0 || ny < 0 || nx >= w || ny >= nY) continue;
          const q = ny * w + nx;
          if (mask[q] && !seen[q]) { seen[q] = 1; stack.push(q); }
        }
      }
    }
    const cw = x1 - x0 + 1, ch = y1 - y0 + 1;
    if (cnt < 150 || cw < 16 || cw > 120 || ch < 16 || ch > 120) continue;
    if (Math.abs(cw - ch) > 12) continue;
    clusters.push({ cx: (x0 + x1) / 2, cy: (y0 + y1) / 2 + yLo, w: cw, h: ch, cnt });
  }
  if (clusters.length < 5) return null;

  /* helle Ringe statt gefuellter Flaechen (Navigation, Text) aussortieren */
  let rings = clusters.filter(c => c.cnt / (c.w * c.h) < 0.7);
  if (rings.length < 5) rings = clusters;
  /* verschachtelte Bereiche entfernen (Innenkreis eines grossen Rings, Text im Kreis) */
  rings = rings.filter(c => !rings.some(o => o !== c && o.w > c.w + 4 && o.h > c.h + 4 &&
      Math.abs(o.cx - c.cx) <= o.w / 2 && Math.abs(o.cy - c.cy) <= o.h / 2));
  /* keep only the largest group of equal size */
  const sizeKey = c => Math.round((c.w + c.h) / 4) * 2;
  const freq = {};
  rings.forEach(c => { const k = sizeKey(c); freq[k] = (freq[k] || 0) + 1; });
  let modeKey = null, bestF = 0;
  Object.keys(freq).forEach(k => { if (freq[k] > bestF) { bestF = freq[k]; modeKey = Number(k); } });
  const sameGroup = rings.filter(c => Math.abs(sizeKey(c) - modeKey) <= 2);
  if (sameGroup.length >= 5) rings = sameGroup;

  const pick = (f, cmp) => rings.reduce((a, b) => (cmp(f(b), f(a)) ? b : a));
  const left = pick(c => c.cx, (a, b) => a < b);
  const right = pick(c => c.cx, (a, b) => a > b);
  const top = pick(c => c.cy, (a, b) => a < b);
  const bottom = pick(c => c.cy, (a, b) => a > b);

  const measured = Math.round(median(rings.map(c => (c.w + c.h) / 2)));
  let diameter = measured, snapped = false;
  if (Math.abs(diameter - 46) <= 3) { diameter = 46; snapped = true; }
  const r = Math.trunc(diameter / 2);

  const margin = Math.round((left.cx + (w - right.cx)) / 2 - r);
  const res = {
    margin, minY: Math.round(top.cy - r), maxY: Math.round(bottom.cy + r),
    diameter, measuredDiameter: measured, snapped, count: rings.length
  };

  /* cross-check: do the 11 model dots land on the detected rings? */
  const X = expand({ width: w, stateWidth: 100, stateActiveY: 0, stateY: 0,
                     inputY: inputY || 0, margin: res.margin, minY: res.minY,
                     maxY: res.maxY, diameter, offset: 0 });
  let hit = 0;
  for (let i = 0; i < 11; i++) {
    const p = posDev(i, X);
    if (rings.some(c => Math.abs(c.cx - p.x) <= 10 && Math.abs(c.cy - p.y) <= 10)) hit++;
  }
  res.matched = hit;
  return res;
}

function autoCalibrate() {
  if (!S.img) { toast("Load a screenshot first."); return; }
  if (!S.pxData) { toast("No pixel access to that image."); return; }
  const st = autoState();
  if (!st) { toast("Hexagon bar not found - please set it manually."); return; }

  const inputY = autoInputY(st.hexTopEnd);
  st.hexBottom = autoHexBottom(st.centers, st.hexTopEnd, inputY);
  const activeY = tuneActiveY(st);
  const stateY = tuneStateY(st, inputY, activeY);

  F.width.value = S.iw; F.height.value = S.ih;
  F.stateWidth.value = st.pitch;
  F.stateY.value = stateY;
  F.activeY.value = activeY;
  if (inputY !== null) F.inputY.value = inputY;

  const dots = autoDots(inputY);
  if (dots) {
    F.margin.value = dots.margin;
    F.minY.value = dots.minY;
    F.maxY.value = dots.maxY;
    F.diameter.value = dots.diameter;
  }
  S.hexGeom = { top: st.hexTop, bottom: st.hexBottom };
  S.anchors = {};
  S.active = null;
  renderSteps();
  sync();
  toast(`Calibrated: pitch ${st.pitch}, edge ${stateY}` +
        (inputY !== null ? `, Balken ${inputY}` : "") +
        (dots ? `, ${dots.matched}/11 Dots erkannt` : ""));
  return { state: st, stateY, activeY, inputY, dots };
}

/* ------------------------------------------------------------------ *
 *  8. Anchor list / interaction
 * ------------------------------------------------------------------ */
function renderSteps() {
  const ol = $("steps");
  ol.innerHTML = "";
  STEPS.forEach((st, i) => {
    const a = S.anchors[st.key];
    const li = document.createElement("li");
    li.className = (a ? "set" : "") + (S.active === st.key ? " active" : "");
    li.innerHTML =
      `<span class="idx">${i + 1}</span>` +
      `<span class="lab">${st.label}<small>${st.hint}</small></span>` +
      `<span class="val ${a ? "" : "none"}">${a ? fmtAnchor(a, st) : "—"}</span>`;
    const bSet = document.createElement("button");
    bSet.className = "mini" + (S.active === st.key ? " primary" : "");
    bSet.textContent = S.active === st.key ? "click…" : "set";
    bSet.onclick = () => { S.active = st.key; renderSteps(); draw(); };
    li.appendChild(bSet);
    if (a) {
      const bDel = document.createElement("button");
      bDel.className = "mini ghost danger";
      bDel.textContent = "×";
      bDel.title = "Delete anchor";
      bDel.onclick = () => { delete S.anchors[st.key]; S.active = st.key; renderSteps(); sync(); };
      li.appendChild(bDel);
    } else {
      li.appendChild(document.createElement("span"));
    }
    ol.appendChild(li);
  });
}

function fmtAnchor(a, st) {
  return st.xOnly ? `x ${Math.round(a.x)}` : `${Math.round(a.x)}, ${Math.round(a.y)}`;
}

view.addEventListener("click", e => {
  if (!S.img) return;
  if (!S.active) {
    // no mode: fill the next free anchor
    const next = STEPS.find(s => !S.anchors[s.key]);
    if (!next) return;
    S.active = next.key;
  }
  const p = canvasToImg(e);
  S.anchors[S.active] = p;
  const done = S.active;
  const next = STEPS.find(s => !S.anchors[s.key]);
  S.active = next ? next.key : null;
  renderSteps();
  if (anchorsComplete()) recomputeFromAnchors(true);
  sync();
  if (!next) { /* fertig */ }
});

function canvasToImg(e) {
  const r = view.getBoundingClientRect();
  return {
    x: (e.clientX - r.left) * (S.iw / r.width),
    y: (e.clientY - r.top) * (S.ih / r.height)
  };
}

view.addEventListener("mousemove", e => {
  const p = canvasToImg(e);
  showLoupe(p, e);
});
view.addEventListener("mouseleave", () => loupe.classList.remove("on"));

function showLoupe(p, e) {
  if (!S.img) return;
  loupe.classList.add("on");
  const src = 30, half = src / 2;
  const sx = Math.round(p.x - half), sy = Math.round(p.y - half);
  lctx.imageSmoothingEnabled = false;
  lctx.fillStyle = "#000"; lctx.fillRect(0, 0, 156, 156);
  lctx.drawImage(S.off, sx, sy, src, src, 0, 0, 156, 156);
  // Fadenkreuz
  lctx.strokeStyle = "rgba(255,198,92,.9)"; lctx.lineWidth = 1;
  const mid = 78;
  lctx.beginPath();
  lctx.moveTo(mid, mid - 14); lctx.lineTo(mid, mid + 14);
  lctx.moveTo(mid - 14, mid); lctx.lineTo(mid + 14, mid);
  lctx.stroke();
  const c = px(p.x, p.y);
  $("loupeInfo").textContent =
    `x ${Math.round(p.x)}  y ${Math.round(p.y)}\nRGB ${c ? rgbTxt(c) : "outside"}`;
}

document.addEventListener("keydown", e => {
  if (e.key === "Escape") { S.active = null; renderSteps(); draw(); return; }
  if (!e.key.startsWith("Arrow")) return;
  const keys = Object.keys(S.anchors);
  const key = S.active && S.anchors[S.active] ? S.active : keys[keys.length - 1];
  if (!key) return;
  const step = Math.max(1, e.shiftKey ? 10 : 1);
  const a = S.anchors[key];
  if (e.key === "ArrowLeft") a.x -= step;
  if (e.key === "ArrowRight") a.x += step;
  if (e.key === "ArrowUp") a.y -= step;
  if (e.key === "ArrowDown") a.y += step;
  e.preventDefault();
  renderSteps();
  if (anchorsComplete()) recomputeFromAnchors(true);
  sync();
});

$("btnRecompute").onclick = () => recomputeFromAnchors(false);
$("btnAuto").onclick = () => autoCalibrate();
$("btnClearAnchors").onclick = () => {
  S.anchors = {}; S.active = STEPS[0].key; renderSteps(); sync();
  draw();
};
$("btnFit").onclick = () => fitZoom();
$("btn100").onclick = () => setZoom(1);
$("btnZoomIn").onclick = () => setZoom(S.zoom * 1.25);
$("btnZoomOut").onclick = () => setZoom(S.zoom / 1.25);
["showDots", "showState", "showRect"].forEach(id => $(id).onchange = draw);
$("zCheck").onchange = () => { runTest(); };

window.addEventListener("resize", () => { if (S.fit) fitZoom(); });

/* ------------------------------------------------------------------ *
 *  9. Zustands-Erkennung (Port von StateDetector)
 * ------------------------------------------------------------------ */
function detectState(M, wantZ) {
  const X = expand(M);
  const rows = [];
  let firstOn = -1, highlight = -1;

  for (let i = 0; i < 9; i++) {
    const x = Math.trunc(X.stateMaxX * i / 8) + Math.trunc(X.stateMinX * (8 - i) / 8);
    const a = pxDev(x, M.stateActiveY);
    const b = pxDev(x, M.stateY);
    let on, why;

    if (sameColor(a, C_YELLOW)) {
      if (highlight !== -1)
        return { state:{ type:"inactive" }, rows, fail:`two yellow segments (${highlight} and ${i})` };
      highlight = i; on = true; why = "gelb";
    } else if (sameColor(b, C_BLUE)) {
      on = true; why = "blau";
    } else if (sameColor(b, C_BLACK)) {
      on = false; why = "black";
    } else {
      rows.push({ i, x, a, b, on:null, why:"?" });
      return { state:{ type:"inactive" }, rows,
        fail:`dot ${i}: neither yellow nor blue/black (RGB ${rgbTxt(b)})` };
    }

    rows.push({ i, x, a, b, on, why });

    if (firstOn !== -1) {
      const expected = (i - firstOn) % 2 === 0 && i <= 8 - firstOn;
      if (on !== expected)
        return { state:{ type:"inactive" }, rows,
          fail:`pattern at dot ${i}: expected ${expected ? "lit" : "free"}, measured ${on ? "lit" : "free"} (firstOn=${firstOn})` };
    } else if (on) {
      firstOn = i;
    }
  }

  if (firstOn === -1 || firstOn > 4)
    return { state:{ type:"inactive" }, rows, fail:`no matching first segment (firstOn=${firstOn})` };

  let zNote = null;
  if (wantZ) {
    // PrimeGlyph: (stateInputY * 3 + glyphMinY) / 4 - glyphMinY is the edge value, not the centre
    const y = Math.trunc((M.inputY * 3 + M.minY) / 4);
    const from = Math.trunc(M.width / 5), to = Math.trunc(M.width * 4 / 5);
    for (let x = from; x < to; x++) {
      const c = pxDev(x, y);
      if (!c) break;
      if (c.r !== 0 || c.g !== 0 || c.b !== 0)
        return { state:{ type:"inactive" }, rows,
          fail:`transition check: area between the bar and the dots is not black (x=${x}, RGB ${rgbTxt(c)})` };
    }
    zNote = `transition check passed (y = ${y}, x = ${from}…${to - 1})`;
  }

  const ip = pxDev(X.centerX, M.inputY);
  const pos = highlight !== -1 ? Math.trunc((highlight - firstOn) / 2) + 1 : 0;
  const total = 5 - firstOn;
  const isOutput = sameColor(ip, C_BLACK);
  return {
    state: { type: isOutput ? "output" : "input", pos, total },
    rows, fail: null, zNote, inputPx: ip
  };
}

/* ------------------------------------------------------------------ *
 * 10. Glyph-Erkennung (Port von GlyphDetector)
 * ------------------------------------------------------------------ */
function detectGlyph(M) {
  const X = expand(M);
  const pts = [];
  let bitset = 0;

  for (let i = 0; i < 11; i++) {
    const p = posDev(i, X);
    const c = pxDev(p.x, p.y);
    const white = !!c && isWhite(c);
    if (white) bitset |= 1 << i;
    pts.push({ i, p, c, white });
  }

  const cands = GLYPHS.filter(g => g.bitset === bitset).map(g => g.name);
  const trace = [];
  let glyph = null;

  if (cands.length) {
    glyph = cands[0];                 // Java: erster Treffer in Deklarationsreihenfolge
    glyph = improveGlyph(glyph, X, trace);
  }
  return { pts, bitset, cands, glyph, trace, X };
}

function isConnected(f, t, X, trace) {
  const a = posDev(f, X), b = posDev(t, X);
  const cx = Math.trunc((a.x + b.x) / 2);
  const cy = Math.trunc((a.y + b.y) / 2);
  const dx = b.x - a.x, dy = b.y - a.y;
  const len = Math.sqrt(dx * dx + dy * dy);
  if (!len) { if (trace) trace.push({ f, t, hit:false, skip:true }); return false; }
  const stepY = dy / len;
  const stepX = (a.x - b.x) / len;
  const r = X.glyphRadius;
  for (let i = Math.trunc(-r / 2); i < Math.trunc(r / 2); i++) {
    const px_ = Math.trunc(i * stepY) + cx;
    const py_ = Math.trunc(i * stepX) + cy;
    const c = pxDev(px_, py_);
    if (c && (c.r + c.g + c.b) > 100) {
      if (trace) trace.push({ f, t, hit:true });
      return true;
    }
  }
  if (trace) trace.push({ f, t, hit:false });
  return false;
}

function improveGlyph(name, X, trace) {
  const k = (a, b) => isConnected(a, b, X, trace);
  switch (name) {
    case "Body": case "Less":        return k(2,7) ? "Body" : "Less";
    case "Change": case "Have":      return k(8,6) ? "Change" : "Have";
    case "Complex": case "Imperfect":return k(3,2) ? "Imperfect" : "Complex";
    case "Conflict": case "Nature":  return k(1,2) ? "Conflict" : "Nature";
    case "Contract": case "New":     return k(7,10) ? "Contract" : "New";
    case "Defend": case "Field":     return k(0,9) ? "Field" : "Defend";
    case "Destiny": case "Key": case "Presence": {
      const a = k(3,2), b = k(3,6);
      if (a) return b ? "Presence" : "Key";
      return "Destiny";
    }
    case "Equal": case "Present": case "Strong": {
      const a = k(2,7), b = k(3,8);
      if (a && b) return "Strong";
      if (a) return "Equal";
      if (b) return "Present";
      return null;                     // Java: return null
    }
    case "Failure": case "Pure":     return k(5,8) ? "Pure" : "Failure";
    case "I": case "Us":             return k(2,6) ? "I" : "Us";
    case "Impure": case "Mind":      return k(3,6) ? "Mind" : "Impure";
    case "Intelligence": case "LiveAgain": return k(2,5) ? "Intelligence" : "LiveAgain";
    case "_3": case "Lie": case "N": case "Seek": case "Truth": case "XM": {
      const a = k(2,7), b = k(3,5);
      if (a && b) return "XM";
      if (a) return k(2,3) ? "Seek" : "_3";
      if (b) return "Truth";
      return k(5,7) ? "Lie" : "N";
    }
    case "Nemesis": case "Thought":  return k(0,9) ? "Nemesis" : "Thought";
    case "Star": case "Unbounded":   return k(0,1) ? "Unbounded" : "Star";
    case "Them": case "You":         return k(4,8) ? "You" : "Them";
    default:                         return name;
  }
}

/* ------------------------------------------------------------------ *
 * 11. Checks and output
 * ------------------------------------------------------------------ */
function runTest() {
  const out = $("testOut");
  const M = readMetrics();
  if (!S.pxData) { out.innerHTML = `<p class="warn">No pixel access to this image - the test cannot run.</p>`; return; }
  if (!M) { out.innerHTML = `<p class="dim">No complete values yet.</p>`; return; }

  const st = detectState(M, $("zCheck").checked);
  const gl = detectGlyph(M);
  if (st.state.type !== "inactive" && st.state.total) S.lastTotal = st.state.total;

  let html = "";

  /* state */
  const s = st.state;
  const badge = s.type === "input" ? `<span class="badge inp">input ${s.pos}/${s.total}</span>`
    : s.type === "output" ? `<span class="badge out">output ${s.pos}/${s.total}</span>`
    : `<span class="badge ina">inactive</span>`;
  html += `<h3>State</h3><div>${badge}</div>`;
  if (st.fail) html += `<div class="err" style="font-size:12.5px">× ${st.fail}</div>`;
  if (st.zNote) html += `<div class="ok" style="font-size:12.5px">✓ ${st.zNote}</div>`;

  html += `<table><thead><tr><th>#</th><th class="n">x</th><th>glow row</th><th>edge</th><th>=</th></tr></thead><tbody>`;
  for (const r of st.rows) {
    html += `<tr><td>${r.i}</td><td class="n">${r.x}</td>` +
      `<td><span class="sw" style="background:${r.a ? rgbCss(r.a) : "#000"}"></span>${rgbTxt(r.a)}</td>` +
      `<td><span class="sw" style="background:${r.b ? rgbCss(r.b) : "#000"}"></span>${rgbTxt(r.b)}</td>` +
      `<td>${r.on === null ? "?" : r.on ? "belegt" : "frei"}${r.why ? " (" + r.why + ")" : ""}</td></tr>`;
  }
  html += `</tbody></table>`;
  if (st.inputPx) {
    html += `<div class="dim" style="font-size:12px;margin-top:4px">Zeitbalken-Pixel bei (${expand(M).centerX}, ${M.inputY}): ` +
      `<span class="sw" style="background:${rgbCss(st.inputPx)}"></span>${rgbTxt(st.inputPx)} → ` +
      `${s.type === "output" ? "black ⇒ output" : "not black ⇒ input"}</div>`;
  }

  /* Glyph */
  html += `<h3>Glyph</h3><div>Bitset <code>0b${gl.bitset.toString(2).padStart(11, "0")}</code>` +
    ` <span class="dim">(0x${gl.bitset.toString(16).toUpperCase()})</span></div>`;
  html += gl.glyph
    ? `<div style="margin-top:4px">Erkannt: <b class="ok">${gl.glyph}</b>` +
      (gl.cands.length > 1 ? ` <span class="dim">(candidates: ${gl.cands.join(", ")})</span>` : "") + `</div>`
    : gl.cands.length
      ? `<div class="warn" style="margin-top:4px">No unambiguous result (candidates: ${gl.cands.join(", ")})</div>`
      : `<div class="dim" style="margin-top:4px">No glyph - dot pattern unknown (empty field or wrong coordinates).</div>`;

  html += `<table style="margin-top:6px"><thead><tr><th>#</th><th class="n">x</th><th class="n">y</th><th>RGB</th><th>white</th></tr></thead><tbody>`;
  for (const p of gl.pts) {
    html += `<tr><td>${p.i}</td><td class="n">${p.p.x}</td><td class="n">${p.p.y}</td>` +
      `<td><span class="sw" style="background:${p.c ? rgbCss(p.c) : "#000"}"></span>${rgbTxt(p.c)}</td>` +
      `<td class="${p.white ? "ok" : "dim"}">${p.white ? "✓" : "–"}</td></tr>`;
  }
  html += `</tbody></table>`;

  if (gl.trace.length) {
    html += `<div class="dim" style="font-size:12px;margin-top:6px">Linien-Tests: ` +
      gl.trace.map(t => `${t.f}–${t.t}: ${t.hit ? "Linie" : "frei"}`).join(", ") + `</div>`;
  }

  out.innerHTML = html;
}

function sync() {
  runTest();
  draw();
  checkMetrics();
  renderOutput();
}

function checkMetrics() {
  const box = $("checks");
  const M = readMetrics();
  const out = [];
  const add = (ok, txt) => out.push(`<div><span class="i ${ok === 2 ? "warn" : ok ? "ok" : "err"}">${ok === 2 ? "!" : ok ? "✓" : "×"}</span><span>${txt}</span></div>`);

  if (!M) {
    box.innerHTML = `<div class="dim">Values incomplete.</div>`;
    return;
  }
  const X = expand(M);

  /* Geometrie */
  if (M.stateActiveY <= M.stateY) add(true, `Glow ${M.stateActiveY} sits on or above the edge ${M.stateY} (Δ ${M.stateY - M.stateActiveY})`);
  else add(false, `Glow (${M.stateActiveY}) must be <= edge (${M.stateY})`);

  if (M.inputY > M.stateY + 20) add(true, `timer bar (${M.inputY}) below the hexagon row`);
  else add(2, `timer bar (${M.inputY}) is very close to the hexagon row (${M.stateY})`);

  /* mini glyphs: OverlayView draws upward from stateY */
  if (S.hexGeom) {
    const w = X.stateMaxX - X.stateMinX;
    const top = Math.round(M.stateY - 0.16 * w);
    const bot = Math.round(M.stateY - 0.045 * w);
    const inside = top >= S.hexGeom.top - 2 && bot <= S.hexGeom.bottom + 2;
    const msg = `mini glyphs y ${top}…${bot} · hexagon ${S.hexGeom.top}…${S.hexGeom.bottom}`;
    add(inside ? true : 2, inside ? msg + " (band inside the hexagon)" : msg + " - band sticks out, move stateY");
  }

  if (M.stateWidth > 20 && M.stateWidth * 4 < M.width) add(true, `Hexagon pitch ${M.stateWidth} → outer centre at ${X.stateMinX}/${X.stateMaxX}`);
  else add(false, `Hexagon pitch ${M.stateWidth} is implausible for width ${M.width}`);

  if (X.glyphMinX < M.width / 2 && X.glyphMaxX > M.width / 2) add(true, `Dot-Raster ${X.glyphMinX}…${X.glyphMaxX}, Radius ${X.glyphRadius}`);
  else add(false, `Dot-Raster unplausibel: ${X.glyphMinX}…${X.glyphMaxX}`);

  if (X.glyphMinY < X.glyphMaxY) add(true, `Dots vertikal ${X.glyphMinY}…${X.glyphMaxY}`);
  else add(false, `Dot-Y verdreht: ${X.glyphMinY}…${X.glyphMaxY}`);

  /* grid hits: do the hexagon centres land on the 9 sample positions? */
  if (S.anchors.hexA && S.anchors.hexB) {
    const xs = [];
    for (let i = 0; i < 9; i++)
      xs.push(Math.trunc(X.stateMaxX * i / 8) + Math.trunc(X.stateMinX * (8 - i) / 8));
    const devs = [S.anchors.hexA.x * S.scale, S.anchors.hexB.x * S.scale]
      .map(c => Math.min.apply(null, xs.map(x => Math.abs(x - c))));
    add(Math.max.apply(null, devs) <= 5,
      `Rastertreffer: Hexagon-Mitten liegen ${devs.map(d => d.toFixed(1)).join(" / ")} px neben den Sample-x`);
  }
  if (S.anchors.dotL && S.anchors.dotR) {
    const pL = posDev(0, X), pR = posDev(9, X);
    const eL = Math.abs(pL.x - S.anchors.dotL.x * S.scale);
    const eR = Math.abs(pR.x - S.anchors.dotR.x * S.scale);
    add(eL <= 2 && eR <= 2, `Dot-Symmetrie: Abweichung links ${eL.toFixed(1)} px, rechts ${eR.toFixed(1)} px`);
  }
  if (S.anchors.dotT && S.anchors.dotB) {
    const pT = posDev(4, X), pB = posDev(6, X);
    const eT = Math.abs(pT.y - S.anchors.dotT.y * S.scale);
    const eB = Math.abs(pB.y - S.anchors.dotB.y * S.scale);
    add(eT <= 2 && eB <= 2, `Dot-Y: Abweichung oben ${eT.toFixed(1)} px, unten ${eB.toFixed(1)} px`);
  }

  /* Bildbereich */
  if (S.pxData) {
    let bad = [];
    for (let i = 0; i < 11; i++) {
      const p = posDev(i, X);
      const c = pxDev(p.x, p.y);
      if (!c) bad.push(i);
    }
    add(bad.length === 0, bad.length ? `dots outside the image: ${bad.join(", ")} - the app would crash here` : "all 11 dots land inside the image");
  }

  /* Skalierung */
  if (S.img && Math.abs(M.width - S.iw) > 0.5) {
    add(2, `image is ${S.iw} px wide, calculating with ${M.width} px (factor ${S.scale.toFixed(4)})`);
  }

  box.innerHTML = out.join("");
}

function renderOutput() {
  const pre = $("jsonOut");
  const box = $("appIssues");
  const p = currentProfile();
  if (!p) {
    pre.textContent = "{ }";
    box.innerHTML = `<p class="dim">No complete values yet.</p>`;
    return;
  }
  pre.textContent = JSON.stringify(p, null, 4);
  const issues = appIssues(p);
  box.innerHTML = issues.length
    ? issues.map(t => `<p class="warn">&#9888; ${escapeHtml(t)}</p>`).join("")
    : `<p class="ok">&#10003; Matches the app profile format - ready to import.</p>`;
}

function escapeHtml(s) {
  return String(s).replace(/[&<>"]/g, c => ({ "&":"&amp;", "<":"&lt;", ">":"&gt;", '"':"&quot;" }[c]));
}

function currentProfile() {
  const M = readMetrics();
  if (!M) return null;
  const off = Math.round(M.offset) || 0;
  let h = Math.round(num(F.height) || 0);
  if (!h && S.img && S.scale) h = Math.round(S.ih * S.scale);
  const prof = {
    version: 1,
    name: (F.name.value || "newdevice").trim().slice(0, 64),
    screenWidth: Math.round(M.width),
    screenHeight: h,
    stateHalfWidth: Math.round(M.stateWidth),
    stateActiveY: Math.round(M.stateActiveY) + off,
    stateY: Math.round(M.stateY) + off,
    stateInputY: Math.round(M.inputY) + off,
    glyphMinX_raw: Math.round(M.margin),
    glyphMinY_raw: Math.round(M.minY) + off,
    glyphMaxY_raw: Math.round(M.maxY) + off,
    glyphRadius_raw: Math.round(M.diameter),
    glyphDetectionOnThreshold: 220,
    glyphDetectionOffThreshold: 120,
    glyphDetectionSampleRadius: 2,
    glyphDetectionStableFrames: 2,
    features: {
      glyphA11yEnabled: checked("fA11y"),
      flashSpeedProfileEnabled: checked("fFlash"),
      devToolsEnabled: checked("fDev"),
      crashLogExportEnabled: checked("fCrash")
    }
  };
  const mini = num(F.mini);
  if (!Number.isNaN(mini) && mini !== -1) prof.miniGlyphY = Math.round(mini) + off;
  return prof;
}

function checked(id) {
  const el = document.getElementById(id);
  return el ? !!el.checked : true;
}

/* Mirrors DeviceProfileStore.parse() so a rejected file is seen before importing. */
function appIssues(p) {
  const out = [];
  if (!p) { return ["No complete values yet."]; }
  const INT = (v, n) => { if (!Number.isInteger(v)) out.push(n + " must be a whole number"); };
  if (!p.name) out.push("'name' is empty");
  if (p.name && p.name.length > 64) out.push("'name' is too long (max 64 characters)");
  INT(p.screenWidth, "screenWidth"); INT(p.screenHeight, "screenHeight");
  if (p.screenWidth < 200 || p.screenWidth > 20000) out.push("screenWidth is implausible (200..20000)");
  if (p.screenHeight < 200 || p.screenHeight > 30000) out.push("screenHeight is implausible (200..30000)");
  if (!(p.stateHalfWidth > 0)) out.push("stateHalfWidth must be greater than 0");
  if (Math.floor(p.screenWidth / 2) - p.stateHalfWidth * 2 <= 0)
    out.push("stateHalfWidth is too large for screenWidth");
  ["stateActiveY", "stateY", "stateInputY"].forEach(k => {
    if (!(p[k] >= 0 && p[k] < p.screenHeight)) out.push(k + " is outside the screen");
  });
  if (!(p.stateY < p.stateInputY)) out.push("stateY must be smaller than stateInputY");
  if (!(p.stateActiveY < p.stateInputY)) out.push("stateActiveY must be smaller than stateInputY");
  if (p.miniGlyphY !== undefined && !(p.miniGlyphY === -1 || (p.miniGlyphY >= 0 && p.miniGlyphY < p.screenHeight)))
    out.push("miniGlyphY must be -1 or inside the screen");
  if (!(p.glyphRadius_raw >= 2)) out.push("glyphRadius_raw must be 2 or more");
  if (!(p.glyphMinX_raw >= 0)) out.push("glyphMinX_raw must be 0 or more");
  if (!(p.glyphMinY_raw >= 0)) out.push("glyphMinY_raw must be 0 or more");
  if (!(p.glyphMaxY_raw <= p.screenHeight)) out.push("glyphMaxY_raw is below the screen bottom");
  const r = Math.floor(p.glyphRadius_raw / 2);
  if (!(p.glyphMinX_raw + r < Math.floor(p.screenWidth / 2)))
    out.push("glyphMinX_raw plus the radius ends behind the screen centre");
  if (!(p.glyphMinY_raw + r < p.glyphMaxY_raw - r))
    out.push("glyphMinY_raw and glyphMaxY_raw leave no valid glyph height");
  return out;
}

$("btnCopyJson").onclick = () => copy(JSON.stringify(currentProfile(), null, 4), "JSON copied");
$("btnDownload").onclick = () => {
  const p = currentProfile();
  if (!p) { alert("No complete values yet."); return; }
  const bad = appIssues(p);
  if (bad.length) { alert("The app would reject this file:\n- " + bad.join("\n- ")); return; }
  const safe = (p.name || "device_profile").replace(/[^A-Za-z0-9._-]+/g, "_");
  const a = document.createElement("a");
  a.href = URL.createObjectURL(new Blob([JSON.stringify(p, null, 4)], { type: "application/json" }));
  a.download = safe + ".json";
  document.body.appendChild(a); a.click(); a.remove();
  setTimeout(() => URL.revokeObjectURL(a.href), 2000);
  toast("Downloaded " + safe + ".json");
};

function copy(text, msg) {
  navigator.clipboard.writeText(text).then(() => toast(msg), () => {
    const ta = document.createElement("textarea");
    ta.value = text; document.body.appendChild(ta); ta.select();
    document.execCommand("copy"); ta.remove(); toast(msg);
  });
}

let toastTimer = null;
function toast(msg) {
  let el = document.getElementById("toast");
  if (!el) {
    el = document.createElement("div");
    el.id = "toast";
    el.style.cssText = "position:fixed;left:50%;bottom:26px;transform:translateX(-50%);background:#1d2a22;border:1px solid #2f6b4f;color:#bfe9d3;padding:8px 14px;border-radius:8px;font:13px system-ui;z-index:99;transition:opacity .2s";
    document.body.appendChild(el);
  }
  el.textContent = msg;
  el.style.opacity = "1";
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => { el.style.opacity = "0"; }, 1600);
}

/* ------------------------------------------------------------------ *
 * 12. Storing and loading profiles
 * ------------------------------------------------------------------ */
const LS_KEY = "glyphoverlay.profiles.v1";

function loadStore() {
  try { return JSON.parse(localStorage.getItem(LS_KEY) || "[]"); } catch (e) { return []; }
}
function saveStore(list) {
  try { localStorage.setItem(LS_KEY, JSON.stringify(list)); } catch (e) {}
}
function renderSaved() {
  const list = loadStore().sort((a, b) => (b.savedAt || "").localeCompare(a.savedAt || ""));
  const ul = $("savedList");
  ul.innerHTML = "";
  if (!list.length) { ul.innerHTML = `<li class="dim" style="border:0">no profiles stored yet</li>`; return; }
  for (const p of list) {
    const li = document.createElement("li");
    li.innerHTML = `<span><span class="nm">${escapeHtml(p.name)}</span><div class="mt">${p.width} px · Pitch ${p.stateWidth} · Dots ${p.glyphMinY}…${p.glyphMaxY}</div></span>`;
    const bL = document.createElement("button");
    bL.className = "mini"; bL.textContent = "load";
    bL.onclick = () => applyProfile(p);
    const bD = document.createElement("button");
    bD.className = "mini ghost danger"; bD.textContent = "×";
    bD.onclick = () => { saveStore(loadStore().filter(x => x !== p)); renderSaved(); };
    li.appendChild(bL); li.appendChild(bD);
    ul.appendChild(li);
  }
}

function set(id, on) { const el = document.getElementById(id); if (el) el.checked = !!on; }

function applyProfile(p) {
  F.name.value = p.name || "";
  F.note.value = p.note || "";
  const legacy = p.screenWidth === undefined;
  F.width.value = legacy ? (p.width ?? "") : p.screenWidth;
  F.height.value = legacy ? "" : (p.screenHeight ?? "");
  F.stateWidth.value = legacy ? (p.stateWidth ?? "") : p.stateHalfWidth;
  F.activeY.value = p.stateActiveY ?? "";
  F.stateY.value = p.stateY ?? "";
  F.inputY.value = p.stateInputY ?? "";
  F.margin.value = legacy ? (p.glyphMargin ?? "") : p.glyphMinX_raw;
  F.minY.value = legacy ? (p.glyphMinY ?? "") : p.glyphMinY_raw;
  F.maxY.value = legacy ? (p.glyphMaxY ?? "") : p.glyphMaxY_raw;
  F.diameter.value = legacy ? (p.glyphDiameter ?? 46) : p.glyphRadius_raw;
  F.offset.value = legacy ? (p.displayOffsetY ?? 0) : 0;
  F.mini.value = p.miniGlyphY ?? -1;
  if (p.features) {
    set("fA11y", p.features.glyphA11yEnabled !== false);
    set("fFlash", p.features.flashSpeedProfileEnabled !== false);
    set("fDev", p.features.devToolsEnabled !== false);
    set("fCrash", p.features.crashLogExportEnabled !== false);
  }
  if (S.img && p.screenHeight && S.ih) {
    const s2 = p.screenHeight / S.ih;
    if (!Number.isNaN(s2) && s2 > 0) S.scale = s2;
  }
  S.anchors = {}; S.active = null;
  if (S.img && p.width) S.scale = p.width / S.iw;
  renderSteps();
  sync();
  toast("Profile loaded");
}

$("btnSaveLocal").onclick = () => {
  const p = currentProfile();
  if (!p || p.screenWidth === undefined) { alert("No complete values yet."); return; }
  const list = loadStore().filter(x => x.name !== p.name);
  list.push(p);
  saveStore(list);
  renderSaved();
  toast("Profile stored");
};

$("importFile").addEventListener("change", e => {
  const f = e.target.files[0];
  if (!f) return;
  const fr = new FileReader();
  fr.onload = () => {
    try {
      const data = JSON.parse(fr.result);
      const arr = Array.isArray(data) ? data : [data];
      const list = loadStore();
      for (const p of arr) if (p && p.name) list.push(p);
      saveStore(list); renderSaved(); toast(arr.length + " profile(s) imported");
    } catch (err) { alert("The JSON file could not be read."); }
  };
  fr.readAsText(f);
});

/* live update from the value fields */
Object.values(F).forEach(el => {
  if (el === F.name || el === F.note) return;
  el.addEventListener("input", () => {
    if (S.img && num(F.width)) S.scale = num(F.width) / S.iw;
    sync();
  });
});
F.name.addEventListener("input", renderOutput);
F.note.addEventListener("input", renderOutput);

/* ------------------------------------------------------------------ *
 * 13. Startup
 * ------------------------------------------------------------------ */
S.active = STEPS[0].key;
renderSteps();
renderSaved();
renderOutput();
draw();
</script>
</body>
</html>
