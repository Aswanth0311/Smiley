# Ex07 Smiley Drawing using HTML5 Canvas
## Date: 7/12/2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Sketchpad – Canvas Drawing App</title>
<style>
:root{
  --bg:#eef2f1; --panel:#ffffff; --ink:#1d2b2a; --muted:#5b6e6c; --line:#cfd9d7;
  --accent:#0f766e; --accent-ink:#ffffff; --paper:#ffffff;
  box-sizing:border-box; padding-top:env(safe-area-inset-top,0px); padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){color-scheme:dark;--bg:#12201f;--panel:#1b2c2b;--ink:#e6f0ee;--muted:#9bb2af;--line:#2f4644;--accent:#2dd4bf;--accent-ink:#06201d;}
}
:root[data-theme="dark"]{color-scheme:dark;--bg:#12201f;--panel:#1b2c2b;--ink:#e6f0ee;--muted:#9bb2af;--line:#2f4644;--accent:#2dd4bf;--accent-ink:#06201d;}
*{box-sizing:border-box}
html,body{margin:0}
body{background:var(--bg);color:var(--ink);font-family:"Trebuchet MS","Segoe UI",system-ui,sans-serif;min-height:100vh;display:flex;flex-direction:column;align-items:center;padding:18px 14px}
h1{font-size:1.5rem;margin:0 0 4px;letter-spacing:.2px}
.sub{color:var(--muted);margin:0 0 14px;font-size:.95rem}
.toolbar{width:100%;max-width:980px;background:var(--panel);border:1px solid var(--line);border-radius:12px;padding:12px;display:flex;flex-wrap:wrap;gap:14px 22px;align-items:center;margin-bottom:12px}
.group{display:flex;align-items:center;gap:8px;flex-wrap:wrap}
.group>span{font-size:.85rem;color:var(--muted)}
.tool{border:1px solid var(--line);background:transparent;color:var(--ink);padding:8px 12px;border-radius:8px;font:inherit;cursor:pointer}
.tool:hover{border-color:var(--accent)}
.tool[aria-pressed="true"]{background:var(--accent);color:var(--accent-ink);border-color:var(--accent)}
.tool:focus-visible,input:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
.danger{border-color:#b91c1c;color:#b91c1c}
.danger:hover{background:#b91c1c;color:#fff}
input[type=color]{width:40px;height:36px;border:1px solid var(--line);border-radius:8px;padding:2px;background:transparent;cursor:pointer}
input[type=range]{accent-color:var(--accent);width:130px}
#wval{min-width:2.2em;font-variant-numeric:tabular-nums}
.stage{width:100%;max-width:980px;background:var(--panel);border:1px solid var(--line);border-radius:12px;padding:10px}
canvas{display:block;width:100%;height:auto;background:var(--paper);border-radius:8px;touch-action:none;cursor:crosshair;border:1px solid var(--line)}
.status{width:100%;max-width:980px;color:var(--muted);font-size:.85rem;margin-top:8px}
</style>
</head>
<body>
<h1>Sketchpad</h1>
<p class="sub">Pick a tool, choose a color and width, then draw on the canvas.</p>

<div class="toolbar" role="toolbar" aria-label="Drawing tools">
  <div class="group" id="tools">
    <span>Tool</span>
    <button class="tool" data-tool="pen" aria-pressed="true">Pen</button>
    <button class="tool" data-tool="line" aria-pressed="false">Line</button>
    <button class="tool" data-tool="rect" aria-pressed="false">Rectangle</button>
    <button class="tool" data-tool="circle" aria-pressed="false">Circle</button>
    <button class="tool" data-tool="eraser" aria-pressed="false">Erase</button>
  </div>
  <div class="group">
    <label for="color">Color</label>
    <input type="color" id="color" value="#0f766e">
  </div>
  <div class="group">
    <label for="width">Width</label>
    <input type="range" id="width" min="1" max="40" value="4">
    <span id="wval">4</span>
  </div>
  <div class="group">
    <button class="tool" id="undo">Undo</button>
    <button class="tool danger" id="clear">Clear canvas</button>
  </div>
</div>

<div class="stage"><canvas id="board" width="960" height="540" aria-label="Drawing canvas"></canvas></div>
<div class="status" id="status">Tool: Pen</div>

<script>
const canvas = document.getElementById('board');
const ctx = canvas.getContext('2d');
const colorEl = document.getElementById('color');
const widthEl = document.getElementById('width');
const wval = document.getElementById('wval');
const statusEl = document.getElementById('status');
const names = {pen:'Pen',line:'Line',rect:'Rectangle',circle:'Circle',eraser:'Erase'};

let tool = 'pen', drawing = false, startX = 0, startY = 0, snapshot = null;
const history = [];

function fillWhite(){ ctx.fillStyle = '#ffffff'; ctx.fillRect(0,0,canvas.width,canvas.height); }
function save(){ history.push(ctx.getImageData(0,0,canvas.width,canvas.height)); if(history.length>30) history.shift(); }
fillWhite(); save();

function pos(e){
  const r = canvas.getBoundingClientRect();
  return { x:(e.clientX-r.left)*canvas.width/r.width, y:(e.clientY-r.top)*canvas.height/r.height };
}
function style(){
  ctx.lineWidth = +widthEl.value;
  ctx.lineCap = 'round'; ctx.lineJoin = 'round';
  ctx.strokeStyle = tool==='eraser' ? '#ffffff' : colorEl.value;
}

canvas.addEventListener('pointerdown', e=>{
  canvas.setPointerCapture(e.pointerId);
  const p = pos(e); startX=p.x; startY=p.y; drawing=true;
  style();
  snapshot = ctx.getImageData(0,0,canvas.width,canvas.height);
  if(tool==='pen'||tool==='eraser'){ ctx.beginPath(); ctx.moveTo(p.x,p.y); ctx.lineTo(p.x+0.01,p.y); ctx.stroke(); }
});

canvas.addEventListener('pointermove', e=>{
  if(!drawing) return;
  const p = pos(e); style();
  if(tool==='pen'||tool==='eraser'){ ctx.lineTo(p.x,p.y); ctx.stroke(); return; }
  ctx.putImageData(snapshot,0,0);
  ctx.beginPath();
  if(tool==='line'){ ctx.moveTo(startX,startY); ctx.lineTo(p.x,p.y); }
  else if(tool==='rect'){ ctx.rect(startX,startY,p.x-startX,p.y-startY); }
  else if(tool==='circle'){ ctx.arc(startX,startY,Math.hypot(p.x-startX,p.y-startY),0,Math.PI*2); }
  ctx.stroke();
});

function end(){ if(!drawing) return; drawing=false; ctx.beginPath(); save(); }
canvas.addEventListener('pointerup', end);
canvas.addEventListener('pointercancel', end);

document.querySelectorAll('#tools .tool').forEach(b=>{
  b.addEventListener('click',()=>{
    tool = b.dataset.tool;
    document.querySelectorAll('#tools .tool').forEach(x=>x.setAttribute('aria-pressed', x===b));
    statusEl.textContent = 'Tool: ' + names[tool];
    canvas.style.cursor = tool==='eraser' ? 'cell' : 'crosshair';
  });
});
widthEl.addEventListener('input',()=>{ wval.textContent = widthEl.value; });
document.getElementById('clear').addEventListener('click',()=>{ fillWhite(); save(); statusEl.textContent='Canvas cleared'; });
document.getElementById('undo').addEventListener('click',()=>{
  if(history.length>1){ history.pop(); ctx.putImageData(history[history.length-1],0,0); statusEl.textContent='Undid last action'; }
});
</script>
</body>
</html>


## OUTPUT
<img width="1897" height="957" alt="image" src="https://github.com/user-attachments/assets/bb975ded-d4d7-4da9-8601-d70016f3436b" />



## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
