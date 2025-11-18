<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Juego de "Matar" — HTML5 (todo incluido)</title>
  <style>
    :root{font-family:system-ui,-apple-system,Segoe UI,Roboto,'Helvetica Neue',Arial}
    html,body{height:100%;margin:0;background:#0b1020;color:#e6eef8}
    #gameWrap{display:flex;flex-direction:column;align-items:center;gap:12px;padding:18px}
    canvas{background:linear-gradient(180deg,#071025,#0b1630);border-radius:12px;box-shadow:0 10px 30px rgba(0,0,0,.6)}
    .hud{display:flex;gap:12px;align-items:center}
    .panel{background:rgba(255,255,255,0.03);padding:8px 12px;border-radius:10px;font-size:14px}
    button{background:#1b6cff;border:none;padding:8px 12px;border-radius:8px;color:white;cursor:pointer}
    button.secondary{background:#444}
    .hint{opacity:.8;font-size:13px}
    @media (max-width:600px){#gameWrap{padding:10px}canvas{width:100%}}
  </style>
</head>
<body>
  <div id="app">
  <div class="topbar panel">
    <div style="display:flex;gap:12px;align-items:center">
      <div>
       <center></center> <label class="small">Nombre</label><br>
        <input id="playerName" placeholder="Tu nombre"/>
      </div>
      <div>
        <label class="small">Número</label><br>
        <input id="playerNumber" placeholder="Teléfono/Num"/>
      </div>
      <div>
         <label class="small">Jugador actual</label><br>
        <div id="currentPlayer" class="small">-</div>
      </div>
    </div>

    <div class="controls">
      <button id="startBtn">Iniciar partida</button>
      <button id="muteBtn" class="ghost">🎵 Música: ON</button>
      <button id="resetRecord" class="ghost">Reset récord</button>
    </div>
  </div>
  

  <div id="gameWrap">
    <div class="hud">
      <div class="item">Vidas: <strong id="lives">3</strong></div>
      <div class="item">Nivel: <strong id="level">1</strong></div>
      <div class="item">Puntuación: <strong id="score">0</strong></div>
      <div class="item">Mejor: <strong id="best">0</strong></div>
      <div class="item">Niveles completados: <strong id="levelsDone">0</strong></div>
      <div class="item">Estado: <span id="status">Esperando</span></div>
    </div>

  <div id="gameWrap">
    <div class="hud">
      <div class="panel">Vida: <span id="life">100</span></div>
      <div class="panel">Puntuación: <span id="score">0</span></div>
      <div class="panel">Oleada: <span id="wave">1</span></div>
      <button id="pauseBtn">Pausa</button>
      <button id="restartBtn" class="secondary">Reiniciar</button>
    </div>

    <canvas id="game" width="900" height="600"></canvas>

    <div class="hint panel" id="controls">Controles: WASD / Flechas = mover • Clic / Barra = disparar • Esc = pausa</div>
    <div class="hint">Versión simple, sin imágenes externas — todo incluido en este archivo.</div>
  </div>

  <!-- Tabla de Records HTML para integrar en tu juego -->
<table id="scoreTable" border="1" style="border-collapse:collapse;width:300px;text-align:center;background:#111;color:white;">
  <thead>
    <tr>
      <th>Jugador</th>
      <th>Puntuación</th>
    </tr>
  </thead>
  <tbody>
  </tbody>
</table>

<script>
// Lista de records
let records = [];

function agregarRecord(nombre, puntaje) {
  records.push({ nombre, puntaje });
  records.sort((a, b) => b.puntaje - a.puntaje); // Mejor primero
  actualizarTabla();
}

function actualizarTabla() {
  const tbody = document.querySelector('#scoreTable tbody');
  tbody.innerHTML = '';
  records.forEach(r => {
    const row = document.createElement('tr');
    row.innerHTML = `<td>${r.nombre}</td><td>${r.puntaje}</td>`;
    tbody.appendChild(row);
  });
}

// Ejemplo de uso:
// agregarRecord('Emily', 320);
// agregarRecord('Luis', 210);
</script>


<script>
// Juego de disparos simple: jugador, enemigos, balas, oleadas, efectos de sonido básicos.
// Comentarios en español.

// --- Configuración y estado ---
const canvas = document.getElementById('game');
const ctx = canvas.getContext('2d');
let W = canvas.width, H = canvas.height;
const lifeEl = document.getElementById('life');
const scoreEl = document.getElementById('score');
const waveEl = document.getElementById('wave');
const pauseBtn = document.getElementById('pauseBtn');
const restartBtn = document.getElementById('restartBtn');

let running = true;
let keys = {};
let mouse = {x:0,y:0,down:false};
let score = 0;
let wave = 1;
let enemies = [];
let bullets = [];
let player;
let lastSpawn = 0;
let spawnInterval = 1200; // ms
let lastTime = performance.now();

// Audio context para efectos simples
let audioCtx = null;
function ensureAudio(){ if(!audioCtx){ audioCtx = new (window.AudioContext || window.webkitAudioContext)(); }}
function beep(frequency, duration=0.08, type='sine'){ try{ ensureAudio(); const o = audioCtx.createOscillator(); const g = audioCtx.createGain(); o.type = type; o.frequency.value = frequency; o.connect(g); g.connect(audioCtx.destination); g.gain.value = 0.06; o.start(); g.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime + duration); o.stop(audioCtx.currentTime + duration); }catch(e){/*silenciar fallos*/} }

// --- Entidades ---
function Player(){
  this.x = W/2; this.y = H/2; this.r = 16; this.speed = 260; this.life = 100; this.reload = 0; this.reloadTime = 160; // ms
}
Player.prototype.update = function(dt){
  let vx=0, vy=0;
  if(keys['ArrowLeft']||keys['a']) vx -= 1;
  if(keys['ArrowRight']||keys['d']) vx += 1;
  if(keys['ArrowUp']||keys['w']) vy -= 1;
  if(keys['ArrowDown']||keys['s']) vy += 1;
  // Normalizar
  if(vx||vy){ const len = Math.hypot(vx,vy); vx/=len; vy/=len; }
  this.x += vx*this.speed*dt; this.y += vy*this.speed*dt;
  // limitar dentro del canvas
  this.x = Math.max(this.r, Math.min(W-this.r, this.x));
  this.y = Math.max(this.r, Math.min(H-this.r, this.y));
  this.reload -= dt*1000;
}
Player.prototype.draw = function(ctx){
  // cuerpo
  ctx.save();
  ctx.translate(this.x,this.y);
  ctx.beginPath(); ctx.arc(0,0,this.r,0,Math.PI*2); ctx.fillStyle='#2ea6ff'; ctx.fill();
  // arma: apuntar hacia mouse
  const ang = Math.atan2(mouse.y - this.y, mouse.x - this.x);
  ctx.rotate(ang);
  ctx.fillStyle='#0b1220';
  ctx.fillRect(10,-6,18,12);
  ctx.restore();
}

function Enemy(x,y,speed,hp){ this.x=x; this.y=y; this.r = 14; this.speed = speed; this.hp = hp; this.maxHp = hp; }
Enemy.prototype.update = function(dt){
  // Mover hacia el jugador
  const dx = player.x - this.x; const dy = player.y - this.y; const dist = Math.hypot(dx,dy);
  if(dist>0.5){ this.x += (dx/dist)*this.speed*dt; this.y += (dy/dist)*this.speed*dt; }
}
Enemy.prototype.draw = function(ctx){
  ctx.beginPath(); ctx.fillStyle='#ff6b6b'; ctx.arc(this.x,this.y,this.r,0,Math.PI*2); ctx.fill();
  // barra de vida pequeña
  ctx.fillStyle='rgba(0,0,0,0.4)'; ctx.fillRect(this.x-14, this.y-22, 28,5);
  ctx.fillStyle='#31ff5b'; ctx.fillRect(this.x-14, this.y-22, 28*(this.hp/this.maxHp),5);
}

function Bullet(x,y,vx,vy,owner){ this.x=x; this.y=y; this.vx=vx; this.vy=vy; this.r=4; this.owner=owner; this.damage=20; }
Bullet.prototype.update = function(dt){ this.x += this.vx*dt; this.y += this.vy*dt; }
Bullet.prototype.draw = function(ctx){ ctx.beginPath(); ctx.fillStyle='#fff8a6'; ctx.arc(this.x,this.y,this.r,0,Math.PI*2); ctx.fill(); }

// --- Lógica de colisiones ---
function circleColl(a,b){ const dx=a.x-b.x; const dy=a.y-b.y; const r = (a.r||0)+(b.r||0); return dx*dx+dy*dy <= r*r; }

// --- Spawn de enemigos y oleadas ---
function spawnEnemy(){
  // Aparecen en los bordes aleatorios
  const edge = Math.floor(Math.random()*4);
  let x,y;
  if(edge===0){ x = Math.random()*W; y = -30; }
  else if(edge===1){ x = Math.random()*W; y = H+30; }
  else if(edge===2){ x = -30; y = Math.random()*H; }
  else { x = W+30; y = Math.random()*H; }
  const baseSpeed = 50 + wave*8 + Math.random()*30;
  const hp = 20 + Math.floor(wave*6);
  enemies.push(new Enemy(x,y,baseSpeed,hp));
}

function startNextWave(){
  wave++;
  waveEl.textContent = wave;
  // aumentar dificultad
  spawnInterval = Math.max(400, 1200 - wave*80);
  // spawn inicial para la wave
  for(let i=0;i<3+wave;i++) spawnEnemy();
  beep(200+wave*40,0.12,'sawtooth');
}

// --- Entrada ---
window.addEventListener('keydown', e=>{ keys[e.key]=true; if(e.key==='Escape'){ togglePause(); } if(e.key===' '){ e.preventDefault(); shoot(); } });
window.addEventListener('keyup', e=>{ keys[e.key]=false; });
canvas.addEventListener('mousemove', e=>{ const r = canvas.getBoundingClientRect(); mouse.x = (e.clientX - r.left)*(canvas.width/r.width); mouse.y = (e.clientY - r.top)*(canvas.height/r.height); });
canvas.addEventListener('mousedown', e=>{ mouse.down=true; shoot(); });
window.addEventListener('mouseup', e=>{ mouse.down=false; });
// Soporta touch
canvas.addEventListener('touchstart', e=>{ e.preventDefault(); const t = e.touches[0]; const r = canvas.getBoundingClientRect(); mouse.x = (t.clientX - r.left)*(canvas.width/r.width); mouse.y = (t.clientY - r.top)*(canvas.height/r.height); mouse.down=true; shoot(); });
canvas.addEventListener('touchmove', e=>{ e.preventDefault(); const t = e.touches[0]; const r = canvas.getBoundingClientRect(); mouse.x = (t.clientX - r.left)*(canvas.width/r.width); mouse.y = (t.clientY - r.top)*(canvas.height/r.height); });
canvas.addEventListener('touchend', e=>{ mouse.down=false; });

pauseBtn.addEventListener('click', togglePause);
restartBtn.addEventListener('click', ()=>{ init(); });

function togglePause(){ running = !running; pauseBtn.textContent = running? 'Pausa' : 'Reanudar'; if(running){ lastTime = performance.now(); requestAnimationFrame(loop); } }

// --- Disparo ---
function shoot(){ if(!player) return; if(player.reload>0) return; player.reload = player.reloadTime; // ms
  // Dirección hacia mouse
  const ang = Math.atan2(mouse.y - player.y, mouse.x - player.x);
  const speed = 640;
  const vx = Math.cos(ang)*speed; const vy = Math.sin(ang)*speed;
  bullets.push(new Bullet(player.x + Math.cos(ang)*20, player.y + Math.sin(ang)*20, vx, vy, 'player'));
  beep(1200,0.04,'sine');
}

// --- Update / Draw ---
function update(dt){
  if(!player) return;
  // auto-shoot if mouse down (rapidez limitada por reload)
  if(mouse.down) shoot();
  player.update(dt);
  // actualizar balas
  for(let i=bullets.length-1;i>=0;i--){ const b = bullets[i]; b.update(dt); if(b.x< -20||b.x>W+20||b.y<-20||b.y>H+20) bullets.splice(i,1); }
  // enemigos
  for(let i=enemies.length-1;i>=0;i--){ const en = enemies[i]; en.update(dt);
    // colisión con jugador
    if(circleColl(en,player)){
      // daño al jugador
      player.life -= 12 + Math.floor(wave*1.5);
      enemies.splice(i,1);
      beep(120,0.06,'square');
      if(player.life<=0){ player.life = 0; gameOver(); }
      continue;
    }
    // colisión con balas
    for(let j=bullets.length-1;j>=0;j--){ const b = bullets[j]; if(b.owner==='player' && circleColl(b,en)){
        en.hp -= b.damage; bullets.splice(j,1);
        if(en.hp<=0){ score += 10 + Math.floor(wave*2); enemies.splice(i,1); beep(800,0.06,'triangle'); }
        break;
    }}
  }
  // spawn automático según intervalo
  if(performance.now() - lastSpawn > spawnInterval){ spawnEnemy(); lastSpawn = performance.now(); }
  // si derrotaste todos -> nueva oleada
  if(enemies.length===0){ startNextWave(); }
}

function draw(){
  // fondo
  ctx.clearRect(0,0,W,H);
  // efecto grid leve
  ctx.save(); ctx.globalAlpha = 0.06;
  for(let x=0;x<W;x+=40){ ctx.fillRect(x,0,1,H); }
  for(let y=0;y<H;y+=40){ ctx.fillRect(0,y,W,1); }
  ctx.restore();

  // dibujar entidad
  if(player) player.draw(ctx);
  bullets.forEach(b=>b.draw(ctx));
  enemies.forEach(e=>e.draw(ctx));

  // indicador de vida en pantalla
  ctx.fillStyle='rgba(0,0,0,0.45)'; ctx.fillRect(10,10,220,42);
  ctx.fillStyle='#fff'; ctx.font='16px system-ui'; ctx.fillText('Vida',18,28);
  ctx.fillStyle='#ff5050'; ctx.fillRect(18,32, (player.life/100)*180,8);
}

function loop(now){
  const dt = Math.min(0.05, (now - lastTime)/1000);
  lastTime = now;
  if(running){ update(dt); draw(); lifeEl.textContent = Math.max(0, Math.round(player.life)); scoreEl.textContent = score; if(player) waveEl.textContent = wave; requestAnimationFrame(loop); }
}

function gameOver(){ running=false; beep(80,0.7,'sine'); // sonido largo
  // mensaje de fin
  setTimeout(()=>{
    ctx.save(); ctx.fillStyle='rgba(0,0,0,0.6)'; ctx.fillRect(0,0,W,H);
    ctx.fillStyle='#fff'; ctx.font='38px system-ui'; ctx.textAlign='center'; ctx.fillText('GAME OVER', W/2, H/2 - 20);
    ctx.font='20px system-ui'; ctx.fillText('Puntuación: ' + score, W/2, H/2 + 16);
    ctx.font='14px system-ui'; ctx.fillText('Pulsa Reiniciar para jugar otra vez', W/2, H/2 + 46);
    ctx.restore();
  },200);
}

function init(){
  W = canvas.width = canvas.clientWidth > 0 ? canvas.clientWidth : 900; // responsive
  H = canvas.height = canvas.clientHeight > 0 ? canvas.clientHeight : 600;
  player = new Player();
  enemies = [];
  bullets = [];
  score = 0; wave = 1; spawnInterval = 1200; lastSpawn = performance.now(); player.life = 100;
  lifeEl.textContent = player.life; scoreEl.textContent = score; waveEl.textContent = wave;
  running = true; pauseBtn.textContent = 'Pausa'; lastTime = performance.now();
  // spawn inicial
  for(let i=0;i<4;i++) spawnEnemy();
  requestAnimationFrame(loop);
}

// Inicializar al cargar
init();

// Ajuste de tamaño si cambia la ventana
window.addEventListener('resize', ()=>{
  // mantener escala visual, no recalculamos todas las posiciones para simplicidad
  const rect = canvas.getBoundingClientRect();
  canvas.width = Math.max(480, Math.min(1200, rect.width));
  canvas.height = Math.max(320, Math.min(800, rect.height));
  W = canvas.width; H = canvas.height;
});

// Consejo: para activar audio en algunos navegadores es necesario una interacción previa.
// Por eso usamos ensureAudio() cuando disparamos.

</script>
</body>
</html>
