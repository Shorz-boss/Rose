# Rose
Rose
from pathlib import Path

html = r'''<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#05020a">
<title>Роза из частиц</title>
<style>
  * { box-sizing: border-box; }
  html, body { margin:0; width:100%; height:100%; overflow:hidden; background:#05020a; }
  body { font-family: system-ui, sans-serif; color:#f8dce9; }
  canvas { display:block; width:100vw; height:100vh; touch-action: manipulation; }
  .hint { position:fixed; left:0; right:0; bottom:7vh; text-align:center;
    color:rgba(255,220,238,.72); font-size:14px; letter-spacing:.08em;
    text-shadow:0 0 12px #ff5ca8; pointer-events:none; padding:0 18px; }
</style>
</head>
<body>
<canvas id="c"></canvas>
<div class="hint">КОСНИСЬ ЭКРАНА</div>
<script>
const canvas = document.getElementById('c');
const ctx = canvas.getContext('2d');
let w, h, particles = [], scattered = false, lastTap = 0;
const rand = (a,b)=>a+Math.random()*(b-a);

function rosePoint(t, layer) {
  // Несколько перекрывающихся лепестков, собранных в силуэт розы
  const petal = Math.sin(5*t + layer*0.55);
  const r = 0.18 + 0.42*Math.pow(Math.max(0, petal), 1.15);
  const x = Math.cos(t) * r * (0.78 + 0.22*Math.sin(3*t));
  const y = Math.sin(t) * r * 1.18;
  return {x, y};
}
function makeParticles() {
  particles = [];
  const count = Math.min(2300, Math.floor(w*h/390));
  for (let i=0;i<count;i++) {
    const t = rand(0, Math.PI*2), layer = rand(0, 5);
    let p = rosePoint(t, layer);
    // Fill the rose with points, not only its outline
    const fill = Math.sqrt(Math.random());
    const tx = w/2 + p.x * Math.min(w,h)*0.82 * fill;
    const ty = h/2 - 35 + p.y * Math.min(w,h)*0.82 * fill;
    particles.push({
      tx, ty, x:rand(0,w), y:rand(0,h),
      vx:0, vy:0, size:rand(.65,2.1),
      alpha:rand(.45,1), hue:rand(326,350),
      phase:rand(0,Math.PI*2), drift:rand(.15,.8)
    });
  }
  // Stem and leaves made of particles
  for(let i=0;i<Math.floor(count*.16);i++){
    let u=Math.random();
    let x = w/2 + Math.sin(u*1.7)*Math.min(w,h)*.07;
    let y = h/2 + u*Math.min(w,h)*.38;
    if(i%3===0){
      const side = i%2?1:-1, a=rand(.1,1);
      x += side*a*Math.min(w,h)*.19;
      y -= a*Math.min(w,h)*.09;
    }
    particles.push({tx:x,ty:y,x:rand(0,w),y:rand(0,h),vx:0,vy:0,
      size:rand(.6,1.7),alpha:rand(.4,.9),hue:rand(112,145),phase:rand(0,6),drift:.3});
  }
}
function resize(){ w=canvas.width=innerWidth*devicePixelRatio; h=canvas.height=innerHeight*devicePixelRatio; ctx.setTransform(1,0,0,1,0,0); makeParticles(); }
addEventListener('resize',resize);
function toggle(){ scattered=!scattered; }
canvas.addEventListener('pointerdown',toggle);

function frame(ms){
  ctx.fillStyle='rgba(5,2,10,.23)';
  ctx.fillRect(0,0,w,h);
  const scale=devicePixelRatio;
  for(const p of particles){
    if(scattered){
      p.vx += rand(-.12,.12)*scale;
      p.vy += rand(-.12,.12)*scale;
      p.vx *= .985; p.vy *= .985;
    } else {
      p.vx += (p.tx-p.x)*.012;
      p.vy += (p.ty-p.y)*.012;
      p.vx *= .82; p.vy *= .82;
    }
    p.x += p.vx; p.y += p.vy;
    const twinkle=.72+.28*Math.sin(ms*.002+p.phase);
    ctx.beginPath();
    ctx.fillStyle = p.hue>100
      ? `rgba(115,220,150,${p.alpha*twinkle})`
      : `hsla(${p.hue},100%,${68+12*twinkle}%,${p.alpha*twinkle})`;
    ctx.shadowBlur=6*scale; ctx.shadowColor=p.hue>100?'#6dff9d':'#ff5aa8';
    ctx.arc(p.x,p.y,p.size*scale,0,Math.PI*2); ctx.fill();
  }
  ctx.shadowBlur=0;
  requestAnimationFrame(frame);
}
resize();
ctx.fillStyle='#05020a'; ctx.fillRect(0,0,w,h);
requestAnimationFrame(frame);
</script>
</body>
</html>'''

path = Path("/mnt/data/roza_iz_chastic.html")
path.write_text(html, encoding="utf-8")
print(f"Создано: {path}")
