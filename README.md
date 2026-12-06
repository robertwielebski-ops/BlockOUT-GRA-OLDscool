# BlockOUT-GRA-OLDscool

<!doctype html>
<html lang="pl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<meta name="screen-orientation" content="landscape">
<meta name="theme-color" content="#090d18">
<title>BLOCKOUT 3D — Retro Edition</title>
<link rel="stylesheet" href="style.css">
</head>
<body>
<div id="app">
<header>
 <div><div class="logo">BLOCK<span>OUT</span> <small style="font-size:10px;color:#91a9c7">3D</small></div><div class="sub">RETRO ARCADE • 3D PUZZLE</div></div>
 <div class="stats">
  <div class="stat"><small>WYNIK</small><b id="score">0</b></div>
  <div class="stat"><small>POZIOM</small><b id="level">1</b></div>
  <div class="stat"><small>WARSTWY</small><b id="layers">0</b></div>
 </div>
</header>
<div id="stage"><canvas id="game"></canvas><div id="overlay">
 <div class="dialog"><h1>BLOCKOUT</h1><div style="color:#f7ca62;letter-spacing:3px;font-size:11px">TRZY WYMIARY. ZERO LITOŚCI.</div>
 <p>Układaj bryły w trójwymiarowej studni. Wypełnij całą poziomą warstwę, aby ją usunąć. Obracaj klocki w osiach X, Y i Z.</p>
 <div class="settings">
  <label>SZEROKOŚĆ<select id="w"><option selected>3</option><option>4</option><option>5</option><option>6</option><option>7</option></select></label>
  <label>GŁĘBOKOŚĆ<select id="d"><option selected>3</option><option>4</option><option>5</option><option>6</option><option>7</option></select></label>
  <label>WYSOKOŚĆ STUDNI<select id="h"><option>6</option><option>8</option><option>10</option><option selected>12</option><option>14</option><option>16</option><option>18</option><option>20</option></select></label>
  <label>ZESTAW KLOCKÓW<select id="set"><option value="flat">FLAT</option><option value="basic" selected>BASIC</option><option value="extended">EXTENDED</option></select></label>
 </div>
 <div class="row"><button class="primary" id="start">ROZPOCZNIJ GRĘ</button><button id="practice">TRENING</button></div>
 <p style="font-size:10px;margin-bottom:0">Układ dopasowuje się do ekranu • w poziomie studnia i sterowanie są większe</p></div>
</div></div>
<div id="bottom">
 <div>
  <div id="controls">
   <button class="ctrl" data-act="left"><strong>◀</strong><span>LEWO</span></button>
   <button class="ctrl" data-act="right"><strong>▶</strong><span>PRAWO</span></button>
   <button class="ctrl" data-act="front"><strong>▲</strong><span>PRZÓD</span></button>
   <button class="ctrl" data-act="back"><strong>▼</strong><span>TYŁ</span></button>
  </div>
  <div id="rotations">
   <button data-act="rx">X ↻</button><button data-act="ry">Y ↻</button><button data-act="rz">Z ↻</button>
  </div>
 </div>
 <div id="side">
  <button class="primary" data-act="drop">⬇ ZRZUĆ</button>
  <button data-act="down">▼ W DÓŁ</button>
  <button data-act="pause" id="pause">Ⅱ PAUZA</button>
  <button data-act="restart">↻ NOWA</button>
 </div>
</div>
<div id="help">Obróć telefon poziomo, jeśli chcesz większą planszę • ZRZUĆ = natychmiastowy zrzut</div>
</div>
<script src="game.js"></script>
</body>
</html>




:root{--bg:#090d18;--panel:#111a2b;--line:#263c59;--cyan:#54e7ff;--gold:#ffd36a;--txt:#e8f4ff}
*{box-sizing:border-box}html,body{margin:0;width:100%;height:100%;background:radial-gradient(ellipse at 50% 20%,#172642 0,#090d18 65%);color:var(--txt);font-family:Arial,Helvetica,sans-serif;overflow:hidden;touch-action:manipulation}
body{display:flex;justify-content:center;align-items:stretch}
#app{width:min(100%,760px);height:100dvh;display:flex;flex-direction:column;padding:env(safe-area-inset-top) 10px env(safe-area-inset-bottom);gap:7px}
header{display:flex;align-items:center;justify-content:space-between;min-height:44px}
.logo{font-weight:900;letter-spacing:3px;font-size:clamp(20px,5vw,29px);color:#eafaff;text-shadow:0 0 12px #42dfff}
.logo span{color:var(--cyan)}
.sub{font-size:9px;letter-spacing:2px;color:#91a9c7;margin-top:2px}
.stats{display:flex;gap:6px}.stat{background:#101a2b;border:1px solid var(--line);border-radius:8px;padding:5px 8px;min-width:60px;text-align:center}.stat small{display:block;color:#89a4c4;font-size:9px;letter-spacing:1px}.stat b{font:bold 16px monospace;color:#fff}
#stage{position:relative;flex:1;min-height:0;border:1px solid #2a4566;border-radius:13px;background:linear-gradient(180deg,#0d1729,#070c16);overflow:hidden;box-shadow:inset 0 0 35px #06101e,0 8px 30px #0008}
canvas{display:block;width:100%;height:100%}
#overlay{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;background:#050914c9;backdrop-filter:blur(4px);padding:18px;text-align:center}
.dialog{width:min(100%,360px);border:1px solid #355575;border-radius:14px;padding:20px;background:linear-gradient(145deg,#17263e,#0b1220);box-shadow:0 15px 50px #000b}
.dialog h1{margin:0 0 5px;color:var(--cyan);letter-spacing:4px;font-size:28px}.dialog p{color:#b4c7dc;font-size:13px;line-height:1.5}
button,select{font:700 13px Arial;color:#eaf8ff;background:linear-gradient(#1b3550,#102237);border:1px solid #3c6686;border-radius:8px;padding:10px 12px;min-height:40px}
button:active{transform:translateY(1px);filter:brightness(1.3)}button.primary{background:linear-gradient(#1aa9c4,#08758e);border-color:#68edff;color:#00121b}
.row{display:flex;gap:7px;justify-content:center;flex-wrap:wrap;margin-top:10px}.settings{display:grid;grid-template-columns:1fr 1fr;gap:8px;text-align:left;margin:12px 0}.settings label{font-size:10px;color:#9eb4ce;letter-spacing:1px}.settings select{width:100%;margin-top:4px;padding:8px}
#bottom{display:grid;grid-template-columns:1fr auto;gap:8px;align-items:stretch}
#controls{display:grid;grid-template-columns:repeat(4,1fr);gap:6px}
.ctrl{min-height:48px;padding:5px 2px;font-size:11px;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:2px;user-select:none;-webkit-user-select:none;touch-action:none}
.ctrl strong{font-size:17px;color:var(--cyan);line-height:17px}.ctrl span{font-size:9px;color:#a8bfd8}
#rotations{display:grid;grid-template-columns:repeat(3,1fr);gap:5px;margin-top:1px}
#rotations button{min-width:0;padding:5px 2px;min-height:39px;font-size:11px}
#side{display:flex;flex-direction:column;gap:6px;width:86px}
#side button{padding:5px 3px;min-height:43px;font-size:10px}
#help{font-size:10px;color:#829ab8;text-align:center;padding:1px 0 3px}
@media(min-width:650px),(orientation:landscape) and (max-height:600px){
 #app{width:min(100%,1100px);padding:8px;gap:5px}
 header{min-height:36px}
 #stage{min-height:0}
 #bottom{grid-template-columns:minmax(0,1fr) 112px;align-items:center}
 #controls{grid-template-columns:repeat(4,minmax(54px,1fr))}
 #rotations{max-width:430px}
 #side{width:112px;display:grid;grid-template-columns:1fr 1fr}
 #side button{min-height:38px}
 .ctrl{min-height:42px}
 #help{font-size:9px}
}
@media(max-height:500px) and (orientation:landscape){
 #app{gap:3px;padding:4px}
 header{min-height:30px}
 .stat{padding:3px 6px}
 .stat b{font-size:13px}
 #help{display:none}
 #bottom{grid-template-columns:minmax(0,1fr) 100px}
 #side{width:100px;gap:3px}
 #side button{min-height:32px;font-size:9px}
 .ctrl{min-height:34px}
 #rotations button{min-height:30px}
}




(()=>{
const canvas=document.getElementById('game'),ctx=canvas.getContext('2d'),overlay=document.getElementById('overlay');
const $=id=>document.getElementById(id);
let W=5,D=5,H=12,grid=[],piece=null,next=null,score=0,level=1,layers=0,dropMs=780,last=0,acc=0,running=false,paused=false,practice=false,gameOver=false,cell=20,origin={x:0,y:0},audio=true;
const COLORS=['#39d8ef','#f3b84e','#e66bff','#7ce36b','#ff6d79','#789bff','#f1e86c','#ff9e54'];
const SHAPES={
flat:[[[0,0,0],[1,0,0],[2,0,0],[3,0,0]],[[0,0,0],[1,0,0],[0,1,0],[1,1,0]],[[0,0,0],[1,0,0],[2,0,0],[1,1,0]],[[0,0,0],[0,1,0],[0,2,0],[1,2,0]],[[0,0,0],[1,0,0],[2,0,0],[2,1,0]]],
basic:[[[0,0,0],[1,0,0],[2,0,0],[1,1,0]],[[0,0,0],[1,0,0],[0,1,0],[0,0,1]],[[0,0,0],[1,0,0],[0,1,0],[1,1,0],[0,0,1]],[[0,0,0],[1,0,0],[1,1,0],[1,1,1]],[[0,0,0],[1,0,0],[2,0,0],[0,1,0],[0,1,1]],[[0,0,0],[1,0,0],[1,1,0],[2,1,0]],[[0,0,0],[0,1,0],[0,1,1],[1,1,1]],[[0,0,0],[1,0,0],[1,0,1],[1,1,1]]],
extended:[[[0,0,0],[1,0,0],[2,0,0],[0,1,0],[1,1,0],[2,1,0]],[[0,0,0],[1,0,0],[2,0,0],[1,1,0],[1,1,1]],[[0,0,0],[1,0,0],[0,1,0],[1,1,0],[2,1,0],[1,1,1]],[[0,0,0],[1,0,0],[1,1,0],[2,1,0],[2,1,1],[2,2,1]],[[0,0,0],[1,0,0],[2,0,0],[0,1,0],[0,2,0],[0,2,1]],[[0,0,0],[1,0,0],[1,1,0],[1,1,1],[2,1,1],[2,2,1]]]
};
function resize(){const r=canvas.getBoundingClientRect(),dpr=Math.min(devicePixelRatio||1,2);canvas.width=Math.max(1,Math.floor(r.width*dpr));canvas.height=Math.max(1,Math.floor(r.height*dpr));ctx.setTransform(dpr,0,0,dpr,0,0);draw()}
new ResizeObserver(resize).observe(canvas);
function empty(){return Array.from({length:H},()=>Array.from({length:D},()=>Array(W).fill(null)))}
function norm(c){let min=[0,1,2].map(a=>Math.min(...c.map(p=>p[a])));return c.map(p=>p.map((v,a)=>v-min[a]))}
function rotate(c,axis){return norm(c.map(([x,y,z])=>axis==='x'?[x,-z,y]:axis==='y'?[z,y,-x]:[-y,x,z]))}
function bounds(c){return [0,1,2].map(a=>Math.max(...c.map(p=>p[a]))+1)}
function makePiece(){let set=SHAPES[$('set').value],s=set[Math.floor(Math.random()*set.length)];let c=s.map(p=>p.slice());let b=bounds(c);return {c,color:COLORS[Math.floor(Math.random()*COLORS.length)],x:Math.floor((W-b[0])/2),y:Math.floor((D-b[1])/2),z:H-b[2]}}
function cells(p){return p.c.map(([x,y,z])=>[x+p.x,y+p.y,z+p.z])}
function valid(p){return cells(p).every(([x,y,z])=>x>=0&&x<W&&y>=0&&y<D&&z>=0&&z<H&&!grid[z][y][x])}
function spawn(){piece=next||makePiece();next=makePiece();piece.z=H-bounds(piece.c)[2];piece.x=Math.floor((W-bounds(piece.c)[0])/2);piece.y=Math.floor((D-bounds(piece.c)[1])/2);if(!valid(piece)){endGame();return}draw()}
function start(isPractice=false){W=+$('w').value;D=+$('d').value;H=+$('h').value;grid=empty();score=0;level=1;layers=0;dropMs=780;practice=isPractice;paused=false;gameOver=false;running=true;next=makePiece();spawn();overlay.style.display='none';$('pause').textContent='Ⅱ PAUZA';updateStats();last=performance.now();acc=0}
function updateStats(){$('score').textContent=score.toLocaleString('pl-PL');$('level').textContent=level;$('layers').textContent=layers}
function move(dx,dy,dz=0){if(!running||paused||!piece)return;let p={...piece,x:piece.x+dx,y:piece.y+dy,z:piece.z+dz};if(valid(p)){piece=p;draw()}}
function turn(axis){if(!running||paused||!piece)return;let c=piece.c;for(let i=0;i<4;i++)c=rotate(c,axis);let p={...piece,c:rotate(piece.c,axis)};let b=bounds(p.c);p.x=Math.min(Math.max(0,p.x),W-b[0]);p.y=Math.min(Math.max(0,p.y),D-b[1]);if(valid(p)){piece=p;draw()}}
function lock(){if(!piece)return;for(let [x,y,z] of cells(piece)){if(z>=0&&z<H)grid[z][y][x]=piece.color}
 let cleared=0;for(let z=0;z<H;z++){if(grid[z].every(row=>row.every(Boolean))){grid.splice(z,1);grid.push(Array.from({length:D},()=>Array(W).fill(null)));cleared++;z--}}
 if(cleared){layers+=cleared;score+=cleared*cleared*W*D*10*level;if(!practice)level=1+Math.floor(layers/4);dropMs=Math.max(120,780-(level-1)*55);beep(680,.09)}
 else score+=piece.c.length*2;
 updateStats();piece=null;spawn()}
function tick(t){let dt=Math.min(60,t-last);last=t;if(running&&!paused&&!gameOver){acc+=dt;if(acc>dropMs){acc=0;let p={...piece,z:piece.z-1};if(valid(p)){piece=p}else lock()}}draw();requestAnimationFrame(tick)}
function hardDrop(){if(!running||paused||!piece)return;let p={...piece},startZ=p.z;while(valid({...p,z:p.z-1}))p.z--;piece=p;score+=Math.max(0,startZ-p.z)*2;updateStats();lock()}
function endGame(){running=false;gameOver=true;overlay.innerHTML=`<div class="dialog"><h1 style="color:#ff7182">KONIEC GRY</h1><p>Studnia została zapełniona.</p><p style="font-size:24px;color:#fff;font-weight:bold">${score.toLocaleString('pl-PL')} pkt</p><p>Usunięte warstwy: ${layers}</p><div class="row"><button class="primary" id="again">ZAGRAJ PONOWNIE</button><button id="menu">USTAWIENIA</button></div></div>`;overlay.style.display='flex';$('again').onclick=()=>start(practice);$('menu').onclick=showMenu}
function showMenu(){running=false;overlay.innerHTML=`<div class="dialog"><h1>BLOCKOUT</h1><p>Ustaw rozmiar studni i zestaw brył.</p><div class="settings"><label>SZEROKOŚĆ<select id="w"><option selected>3</option><option>4</option><option>5</option><option>6</option><option>7</option></select></label><label>GŁĘBOKOŚĆ<select id="d"><option selected>3</option><option>4</option><option>5</option><option>6</option><option>7</option></select></label><label>WYSOKOŚĆ<select id="h"><option>6</option><option>8</option><option>10</option><option selected>12</option><option>14</option><option>16</option><option>18</option><option>20</option></select></label><label>ZESTAW<select id="set"><option value="flat">FLAT</option><option value="basic" selected>BASIC</option><option value="extended">EXTENDED</option></select></label></div><div class="row"><button class="primary" id="start">ROZPOCZNIJ GRĘ</button><button id="practice">TRENING</button></div></div>`;overlay.style.display='flex';$('start').onclick=()=>start(false);$('practice').onclick=()=>start(true)}
function draw(){let r=canvas.getBoundingClientRect(),w=r.width,h=r.height;ctx.clearRect(0,0,w,h);ctx.fillStyle='#080f1c';ctx.fillRect(0,0,w,h);let unit=Math.min((w-45)/(W+D+2),(h-50)/(H*.72+D*.55+W*.35));unit=Math.max(5,unit);let sx=unit,sy=unit*.53,sz=unit*.72;let ox=(w-(W+D)*sx)/2+D*sx*.52+5,oy=h-24;
 const P=(x,y,z)=>({x:ox+(x-y)*sx*.72,y:oy-(x+y)*sy*.52-z*sz});
 // floor and transparent well wireframe
 ctx.lineWidth=1;ctx.strokeStyle='#28445e';
 for(let x=0;x<=W;x++){let a=P(x,0,0),b=P(x,D,0);ctx.beginPath();ctx.moveTo(a.x,a.y);ctx.lineTo(b.x,b.y);ctx.stroke()}
 for(let y=0;y<=D;y++){let a=P(0,y,0),b=P(W,y,0);ctx.beginPath();ctx.moveTo(a.x,a.y);ctx.lineTo(b.x,b.y);ctx.stroke()}
 for(let z=0;z<=H;z+=Math.max(1,Math.ceil(H/12))){let a=P(0,0,z),b=P(W,0,z),c=P(W,D,z),d=P(0,D,z);ctx.strokeStyle=z===H?'#d18a48':'#1c344d';ctx.beginPath();ctx.moveTo(a.x,a.y);ctx.lineTo(b.x,b.y);ctx.lineTo(c.x,c.y);ctx.lineTo(d.x,d.y);ctx.closePath();ctx.stroke()}
 // cubes painter order
 let blocks=[];for(let z=0;z<H;z++)for(let y=0;y<D;y++)for(let x=0;x<W;x++)if(grid[z][y][x])blocks.push({x,y,z,color:grid[z][y][x]});
 let ghost=piece?{...piece}:null;if(ghost){while(valid({...ghost,z:ghost.z-1}))ghost.z--;for(let [x,y,z] of cells(ghost))blocks.push({x,y,z,color:piece.color,ghost:true})}
 if(piece)for(let [x,y,z] of cells(piece))blocks.push({x,y,z,color:piece.color,active:true});
 blocks.sort((a,b)=>(a.x+a.y+a.z)-(b.x+b.y+b.z));
 for(let b of blocks){let p=P(b.x,b.y,b.z),ww=sx*.67,hh=sz*.88,dx=sx*.72,dy=sy*.52;let alpha=b.ghost?.22:1;ctx.globalAlpha=alpha;
  ctx.fillStyle=b.color;ctx.strokeStyle=b.ghost?'#a8eaff':'#07111d';ctx.lineWidth=1;
  ctx.beginPath();ctx.moveTo(p.x,p.y);ctx.lineTo(p.x+dx,p.y-dy);ctx.lineTo(p.x+dx,p.y-dy-hh);ctx.lineTo(p.x,p.y-hh);ctx.closePath();ctx.fill();ctx.stroke();
  ctx.fillStyle=shade(b.color,-25);ctx.beginPath();ctx.moveTo(p.x,p.y-hh);ctx.lineTo(p.x+dx,p.y-dy-hh);ctx.lineTo(p.x+dx+ww,p.y-dy-hh);ctx.lineTo(p.x+ww,p.y-hh);ctx.closePath();ctx.fill();ctx.stroke();
  ctx.fillStyle=shade(b.color,20);ctx.beginPath();ctx.moveTo(p.x+ww,p.y-hh);ctx.lineTo(p.x+dx+ww,p.y-dy-hh);ctx.lineTo(p.x+dx+ww,p.y-dy);ctx.lineTo(p.x+ww,p.y);ctx.closePath();ctx.fill();ctx.stroke();
  ctx.globalAlpha=1;
 }
 // title and status
 ctx.fillStyle='#7898b8';ctx.font='10px Arial';ctx.fillText(`${W} × ${D} × ${H}  |  ${$('set')?.value?.toUpperCase()||'BASIC'}`,12,18);
 if(piece){ctx.fillStyle='#d9f6ff';ctx.fillText('AKTYWNY KLOCEK',12,34)}
}
function shade(hex,amt){let n=parseInt(hex.slice(1),16),r=Math.max(0,Math.min(255,(n>>16)+amt)),g=Math.max(0,Math.min(255,((n>>8)&255)+amt)),b=Math.max(0,Math.min(255,(n&255)+amt));return '#'+(1<<24|r<<16|g<<8|b).toString(16).slice(1)}
let ac;function beep(f,d){try{ac=ac||new(window.AudioContext||window.webkitAudioContext)();let o=ac.createOscillator(),g=ac.createGain();o.frequency.value=f;g.gain.value=.035;o.connect(g);g.connect(ac.destination);o.start();g.gain.exponentialRampToValueAtTime(.001,ac.currentTime+d);o.stop(ac.currentTime+d)}catch(e){}}
function action(a){if(a==='left')move(-1,0);if(a==='right')move(1,0);if(a==='front')move(0,-1);if(a==='back')move(0,1);if(a==='down')move(0,0,-1);if(a==='rx')turn('x');if(a==='ry')turn('y');if(a==='rz')turn('z');if(a==='drop')hardDrop();if(a==='pause'&&running){paused=!paused;$('pause').textContent=paused?'▶ WZNÓW':'Ⅱ PAUZA'}if(a==='restart')showMenu()}
document.querySelectorAll('[data-act]').forEach(b=>{let a=b.dataset.act;b.addEventListener('pointerdown',e=>{e.preventDefault();action(a);if(['left','right','front','back','down'].includes(a)){b._timer=setInterval(()=>action(a),135)}});['pointerup','pointerleave','pointercancel'].forEach(ev=>b.addEventListener(ev,()=>clearInterval(b._timer)))});
$('start').onclick=()=>start(false);$('practice').onclick=()=>start(true);
window.addEventListener('keydown',e=>{let k=e.key.toLowerCase(),map={arrowleft:'left',arrowright:'right',arrowup:'front',arrowdown:'back',' ':'drop',q:'rx',e:'rx',a:'ry',d:'ry',w:'rz',s:'rz',p:'pause'};if(map[k]){e.preventDefault();action(map[k])}});
let touchStart=null;canvas.addEventListener('touchstart',e=>{if(e.touches.length===1)touchStart=[e.touches[0].clientX,e.touches[0].clientY]}, {passive:true});canvas.addEventListener('touchend',e=>{if(!touchStart)return;let dx=e.changedTouches[0].clientX-touchStart[0],dy=e.changedTouches[0].clientY-touchStart[1];if(Math.max(Math.abs(dx),Math.abs(dy))>35){if(Math.abs(dx)>Math.abs(dy))move(dx>0?1:-1,0);else if(dy>0)hardDrop();else move(0,-1)}touchStart=null},{passive:true});
grid=empty();resize();requestAnimationFrame(tick);
})();