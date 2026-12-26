from pathlib import Path
src = Path("/mnt/data/roza_bukvami.html")
html = src.read_text(encoding="utf-8").replace("const phrase='для тебя';", "const phrase='я тебя люблю';")
out = Path("/mnt/data/roza_ya_tebya_lyublyu.html")
out.write_text(html, encoding="utf-8")
print(f"Готово: {out}")
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#000000">
<title>Для тебя</title>
<style>
*{box-sizing:border-box}
html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#000}
canvas{display:block;width:100vw;height:100vh;touch-action:manipulation}
.hint{position:fixed;bottom:6vh;left:0;right:0;text-align:center;
color:rgba(255,190,224,.7);font:12px system-ui;letter-spacing:.18em;
text-shadow:0 0 12px #ff168e;pointer-events:none}
</style>
</head>
<body>
<canvas id="c"></canvas>
<div class="hint">КОСНИСЬ ЭКРАНА</div>
<script>
const canvas=document.getElementById('c'),ctx=canvas.getContext('2d');
let W,H,D,points=[],scattered=false;
const phrase='я тебя люблю';
const rand=(a,b)=>a+Math.random()*(b-a);

function inRose(x,y){
  const r=Math.hypot(x,y), a=Math.atan2(y,x);
  const edge=.405+.075*Math.cos(5*a)+.035*Math.cos(10*a)+.018*Math.sin(3*a);
  return r<edge;
}
function make(){
  D=Math.min(devicePixelRatio||1,2);
  W=canvas.width=Math.floor(innerWidth*D);
  H=canvas.height=Math.floor(innerHeight*D);
  points=[];
  const scale=Math.min(W,H)*.98, step=15*D;
  const cx=W/2, cy=H*.44;
  let row=0;
  for(let yy=-scale*.46;yy<=scale*.46;yy+=step){
    let col=0;
    for(let xx=-scale*.46;xx<=scale*.46;xx+=step*1.72){
      const nx=xx/scale, ny=yy/scale;
      if(inRose(nx,ny)){
        const tx=cx+xx+((row%2)*step*.86);
        const ty=cy+yy;
        points.push({
          tx,ty,x:rand(0,W),y:rand(0,H),vx:0,vy:0,
          text:phrase, size:rand(8.5,10.5)*D,
          hue:Math.random()<.2?0:rand(320,340),
          alpha:rand(.62,1),phase:rand(0,6.28)
        });
      }
      col++;
    }
    row++;
  }
  // Небольшой стебель и листья тоже набраны буквами
  for(let i=0;i<34;i++){
    const u=i/33, side=i%2?1:-1;
    const tx=cx+Math.sin(u*1.7)*scale*.025;
    const ty=cy+scale*(.40+u*.16);
    points.push({tx:tx+side*(i%3===0?scale*.10:0),ty,
      x:rand(0,W),y:rand(0,H),vx:0,vy:0,text:phrase,
      size:8*D,hue:rand(320,340),alpha:.75,phase:rand(0,6.28)});
  }
}
function draw(t){
  ctx.fillStyle='rgba(0,0,0,.24)';
  ctx.fillRect(0,0,W,H);
  ctx.textAlign='center';ctx.textBaseline='middle';
  for(const p of points){
    if(scattered){
      p.vx+=rand(-.16,.16)*D;p.vy+=rand(-.16,.16)*D;
      p.vx*=.985;p.vy*=.985;
    }else{
      p.vx+=(p.tx-p.x)*.018;p.vy+=(p.ty-p.y)*.018;
      p.vx*=.78;p.vy*=.78;
    }
    p.x+=p.vx;p.y+=p.vy;
    const tw=.75+.25*Math.sin(t*.002+p.phase);
    ctx.font=`${p.size}px monospace`;
    ctx.shadowBlur=7*D;ctx.shadowColor='#ff2c9b';
    ctx.fillStyle=`hsla(${p.hue},100%,${p.hue===0?95:70+15*tw}%,${p.alpha*tw})`;
    ctx.fillText(p.text,p.x,p.y);
  }
  ctx.shadowBlur=0;
  requestAnimationFrame(draw);
}
canvas.addEventListener('pointerdown',()=>{scattered=!scattered;});
addEventListener('resize',make);
make();requestAnimationFrame(draw);
</script>
</body>
</html>
