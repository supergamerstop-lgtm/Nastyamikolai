<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>З днем святого Миколая</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@1,600&family=Caveat:wght@500;600&display=swap" rel="stylesheet">
<style>
:root{--night1:#0d1b3e;--night2:#2a1a52;--gold:#f4c95d;--cream:#fff6e0;--red:#c2273d;--wine:#7a1226}
*{box-sizing:border-box;margin:0;padding:0}
html,body{height:100%;overflow:hidden;background:var(--night1);font-family:'Caveat',cursive}
#sky{position:fixed;inset:0;background:radial-gradient(ellipse at 50% 20%,var(--night2),var(--night1) 70%)}
canvas{position:fixed;inset:0;width:100%;height:100%;pointer-events:none}
#world{position:fixed;inset:0;transform-origin:50% 62%;transition:transform 2.6s cubic-bezier(.5,0,.2,1)}
#world.zoom{transform:scale(2.6)}
#ground{position:absolute;left:0;right:0;bottom:0;height:24%;background:linear-gradient(#e9f0ff,#b9c8ee)}
#ground:before{content:"";position:absolute;left:-5%;right:-5%;top:-30px;height:60px;background:#e9f0ff;border-radius:50%}
#title{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;text-align:center;padding:24px;
 font:italic 600 clamp(2.2rem,7vw,5rem)/1.15 'Playfair Display',serif;color:var(--gold);
 text-shadow:0 0 30px rgba(244,201,93,.5);opacity:0;animation:tin 2s .3s forwards,tout 1.4s 4s forwards;z-index:5}
@keyframes tin{to{opacity:1}}
@keyframes tout{to{opacity:0;visibility:hidden}}
#nick{position:absolute;bottom:15%;left:-30%;width:min(30vw,250px);min-width:140px;z-index:3;
 transition:left 5s ease-out}
#nick.in{left:calc(50% - min(15vw,125px))}
#nick svg{width:100%;display:block;animation:bob .7s infinite ease-in-out}
#nick.stop svg{animation:none}
@keyframes bob{50%{transform:translateY(-6px)}}
#arm{transform-origin:72px 114px;transition:transform .6s ease-out}
#nick.throw #arm{transform:rotate(135deg)}
#flyer{position:fixed;left:0;top:0;width:44px;aspect-ratio:3/2;display:none;z-index:6;background:#fff6e0;border:2px solid #c2273d;border-radius:3px;pointer-events:none;
 background:linear-gradient(to bottom right,#c2273d 49%,transparent 50%) top/100% 55% no-repeat,#fff6e0}
#env{position:fixed;left:50%;top:50%;width:min(78vw,380px);aspect-ratio:3/2;transform:translate(-50%,-50%) scale(0) rotate(-200deg);
 opacity:0;z-index:6;cursor:pointer;border:0;background:none;transition:transform 1s cubic-bezier(.2,1.2,.4,1),opacity .4s}
#env.show{opacity:1;transform:translate(-50%,-50%) scale(1) rotate(0)}
#env.show .body{animation:float 3s infinite ease-in-out}
@keyframes float{50%{transform:translateY(-10px)}}
#env:focus-visible{outline:3px solid var(--gold);outline-offset:8px}
.body{position:absolute;inset:0;background:var(--cream);border-radius:8px;box-shadow:0 20px 60px rgba(0,0,0,.5)}
.body:before{content:"";position:absolute;inset:0;border-radius:8px;
 background:linear-gradient(to top right,transparent 49.5%,#e8d4a8 50%) left/50% 100% no-repeat,linear-gradient(to top left,transparent 49.5%,#e8d4a8 50%) right/50% 100% no-repeat}
.flap{position:absolute;left:0;right:0;top:0;height:58%;background:var(--red);transform-origin:top;
 clip-path:polygon(0 0,100% 0,50% 100%);transition:transform .7s ease-in,opacity .3s .7s;z-index:2}
.seal{position:absolute;left:50%;top:50%;width:18%;aspect-ratio:1;transform:translate(-50%,-50%);border-radius:50%;
 background:var(--wine);color:var(--gold);display:grid;place-items:center;font-size:clamp(1.2rem,5vw,2rem);z-index:3;transition:opacity .3s}
#env.open{pointer-events:none}
#env.open .flap{transform:rotateX(180deg);opacity:0}
#env.open .seal{opacity:0}
#env.open{animation:drop 1s .9s forwards}
@keyframes drop{to{opacity:0;transform:translate(-50%,40vh) scale(.6)}}
#hint{position:fixed;left:0;right:0;top:calc(50% + min(30vw,150px) + 20px);text-align:center;color:var(--gold);
 font-size:clamp(1.8rem,5vw,2.6rem);opacity:0;transition:opacity 1s;z-index:7;pointer-events:none;text-shadow:0 0 14px rgba(0,0,0,.6)}
#hint.on{opacity:1;animation:pulse 1.6s infinite}
@keyframes pulse{50%{transform:scale(1.08)}}
#letter{position:fixed;inset:0;display:none;align-items:center;justify-content:center;padding:16px;z-index:8;overflow-y:auto}
#letter.show{display:flex}
.paper{position:relative;width:min(92vw,660px);max-height:92vh;overflow-y:auto;margin:auto;
 padding:clamp(34px,6vw,60px) clamp(22px,6vw,56px) clamp(28px,5vw,44px);
 background:radial-gradient(ellipse at 50% 0,#fffdf5,transparent 70%),linear-gradient(#fff8e6,#f6e4b8);
 border-radius:10px;color:#4a2b1a;
 box-shadow:0 0 0 2px #d6a93f,0 0 0 8px #fbeed0,0 0 0 10px #c2273d,0 30px 90px rgba(0,0,0,.65),inset 0 0 60px rgba(180,120,40,.18);
 transform:translateY(60px) scale(.9);opacity:0;animation:paperin 1.2s .1s forwards}
@keyframes paperin{to{transform:none;opacity:1}}
.paper:before,.paper:after{content:"❄";position:absolute;font-size:2.2rem;color:#c9a14a;opacity:.55}
.paper:before{top:10px;left:16px}.paper:after{bottom:10px;right:16px}
.wax{width:62px;height:62px;margin:-10px auto 14px;border-radius:50%;display:grid;place-items:center;font-size:1.9rem;color:#ffe9a0;
 background:radial-gradient(circle at 35% 30%,#e0435a,#8e1230 70%);box-shadow:0 4px 10px rgba(0,0,0,.4),inset 0 0 0 4px rgba(255,255,255,.12)}
.paper h2{font:italic 600 clamp(1.7rem,5.4vw,2.5rem)/1.2 'Playfair Display',serif;color:var(--wine);text-align:center}
.divider{text-align:center;color:#c9a14a;letter-spacing:.6em;margin:8px 0 20px;font-size:1rem}
.paper p{font-size:clamp(1.4rem,3.9vw,1.8rem);line-height:1.42;margin-bottom:.8em;text-align:left}
.paper p.first:first-letter{font:italic 600 3.4em/.8 'Playfair Display',serif;color:var(--wine);float:left;padding:6px 10px 0 0}
.paper .sign{text-align:center;font-weight:600;color:#c9a14a;margin-top:1em;letter-spacing:.5em}
.paper p{opacity:0;animation:pin 1s forwards}
@keyframes pin{to{opacity:1}}
@media (prefers-reduced-motion:reduce){*{animation-duration:.01s!important;transition-duration:.01s!important}}
</style>
</head>
<body>
<div id="sky"></div>
<canvas id="snow"></canvas>
<div id="world">
  <div id="ground"></div>
  <div id="nick">
    <svg viewBox="0 0 200 300" xmlns="http://www.w3.org/2000/svg">
      <defs>
        <linearGradient id="robe" x1="0" x2="1"><stop offset="0" stop-color="#8e1230"/><stop offset=".5" stop-color="#d03048"/><stop offset="1" stop-color="#7a0f28"/></linearGradient>
        <linearGradient id="cloak" x1="0" x2="1"><stop offset="0" stop-color="#4a1a7a"/><stop offset="1" stop-color="#2e0f52"/></linearGradient>
        <linearGradient id="gold" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#fff0a8"/><stop offset=".5" stop-color="#e8b53c"/><stop offset="1" stop-color="#b8841c"/></linearGradient>
        <linearGradient id="mitre" x1="0" x2="1"><stop offset="0" stop-color="#f1e7d2"/><stop offset=".5" stop-color="#fffaf0"/><stop offset="1" stop-color="#e3d6ba"/></linearGradient>
        <radialGradient id="halo"><stop offset="0" stop-color="#ffe9a0" stop-opacity=".55"/><stop offset="1" stop-color="#ffe9a0" stop-opacity="0"/></radialGradient>
      </defs>
      <circle cx="100" cy="70" r="85" fill="url(#halo)"/>
      <ellipse cx="100" cy="290" rx="78" ry="8" fill="#000" opacity=".25"/>
      <path d="M52 118 Q100 92 148 118 L176 288 H24Z" fill="url(#cloak)"/>
      <path d="M58 122 Q100 98 142 122 L160 288 H40Z" fill="url(#robe)"/>
      <path d="M78 140 Q74 210 70 288 M122 140 Q126 210 130 288 M100 150 V288" stroke="#5a0a1e" stroke-width="2.5" opacity=".35" fill="none"/>
      <path d="M40 270 H160 V288 H40Z" fill="url(#gold)"/>
      <path d="M40 270 H160" stroke="#8a5e10" stroke-width="1.5"/>
      <path d="M86 112 L100 128 L114 112 L120 288 H80Z" fill="url(#gold)" opacity=".95"/>
      <g stroke="#8a5e10" stroke-width="1.6" fill="none"><path d="M92 150 l16 0 M92 180 l16 0 M92 210 l16 0 M92 240 l16 0"/></g>
      <g stroke="#8a5e10" stroke-width="2.2" fill="none"><path d="M100 138v14M93 145h14M100 198v14M93 205h14"/></g>
      <path d="M62 118 Q100 100 138 118 L132 132 Q100 118 68 132Z" fill="url(#gold)"/>
      <path d="M62 78 Q58 150 100 168 Q142 150 138 78 Q124 112 100 116 Q76 112 62 78Z" fill="#fff" stroke="#e2dccb" stroke-width="1.5"/>
      <path d="M78 130 Q100 150 122 130 M86 144 Q100 158 114 144" stroke="#d8d0bb" stroke-width="2" fill="none"/>
      <circle cx="100" cy="68" r="31" fill="#f4cfae"/>
      <circle cx="84" cy="78" r="6" fill="#ee9a8a" opacity=".55"/><circle cx="116" cy="78" r="6" fill="#ee9a8a" opacity=".55"/>
      <path d="M80 86 Q100 118 120 86 Q112 100 100 100 Q88 100 80 86Z" fill="#fff"/>
      <path d="M82 84 Q91 76 100 84 Q109 76 118 84 Q109 92 100 88 Q91 92 82 84Z" fill="#fff" stroke="#e2dccb"/>
      <path d="M78 58 Q86 52 94 58 M106 58 Q114 52 122 58" stroke="#fff" stroke-width="6" fill="none" stroke-linecap="round"/>
      <path d="M82 66 Q87 62 92 66 M108 66 Q113 62 118 66" stroke="#3a2418" stroke-width="2.4" fill="none" stroke-linecap="round"/>
      <path d="M97 72 Q100 78 103 72" stroke="#d99a7c" stroke-width="2" fill="none"/>
      <path d="M68 46 Q72 -8 100 -14 Q128 -8 132 46 Z" fill="url(#mitre)" stroke="#d6c8a6" stroke-width="1.5"/>
      <path d="M100 -14 L100 46" stroke="url(#gold)" stroke-width="7"/>
      <path d="M66 44 H134 V56 H66Z" fill="url(#gold)"/>
      <path d="M92 6 h16 M100 -2 v22" stroke="#c2273d" stroke-width="3.5" stroke-linecap="round"/>
      <circle cx="100" cy="-15" r="4" fill="url(#gold)"/>
      <circle cx="80" cy="50" r="2" fill="#c2273d"/><circle cx="100" cy="50" r="2.4" fill="#2a8a5a"/><circle cx="120" cy="50" r="2" fill="#c2273d"/>
      <rect x="156" y="52" width="7" height="236" rx="3.5" fill="url(#gold)"/>
      <path d="M159.5 52 Q159 18 134 20 Q116 24 120 42 Q124 54 138 46" stroke="url(#gold)" stroke-width="7" fill="none" stroke-linecap="round"/>
      <circle cx="138" cy="46" r="5" fill="#c2273d" stroke="#b8841c" stroke-width="1.5"/>
      <g id="arm"><path d="M72 114 Q46 112 36 132 L48 154 Q58 136 82 136Z" fill="url(#robe)"/><path d="M36 130 L28 146 L44 154 L50 140Z" fill="url(#gold)"/><g id="inhand"><rect x="14" y="146" width="30" height="21" rx="2" fill="#fff6e0" stroke="#c2273d" stroke-width="1.5"/><path d="M14 146 L29 158 L44 146" stroke="#c2273d" stroke-width="1.5" fill="none"/></g><circle cx="40" cy="152" r="9" fill="#f4cfae"/></g>
      <path d="M128 114 Q154 112 162 128 L152 150 Q142 136 120 136Z" fill="url(#robe)"/><circle cx="159.5" cy="140" r="9" fill="#f4cfae"/>
    </svg>
  </div>
</div>
<h1 id="title">Вітаю з днем<br>святого Миколая</h1>
<div id="flyer"></div>
<button id="env" aria-label="Відкрити конверт">
  <div class="body"></div><div class="flap"></div><div class="seal">✦</div>
</button>
<div id="hint">Натисни на конверт</div>
<div id="letter"><div class="paper" id="paper">
  <div class="wax">✦</div>
  <h2>З днем святого Миколая!</h2>
  <div class="divider">✦ ❄ ✦</div>
  <p class="first">Хелоу брішка, вітаю тебе зі святим Миколаєм, хотілось би тобі побажати щастя, здоров'я і всього самого найкращого. Я тобі дуже вдячний, що ти завжди зі мною.</p>
  <p>Я дуже радий, що в лютому ти зайшла у флуд і ми подружилися. Стоп, ми вже майже рік знайомі, я це усвідомив, поки писав тобі. Час сильно летить, але все одно я тобі дуже вдячний за цей час. Я змінився сильно і в багато в чому завдяки тобі, справді, дякую тобі.</p>
  <p>Треба буде тебе якось набрати, а то ми ну дужееее давно не говорили, скучився трохи, хоча я тебе і бачу кожного дня (я ж у тебе в підвалі).</p>
  <p>А так я дуже радий, що ми познайомилися. Вітаю тебе зі святим Миколаєм. Хай він приносить тобі тільки все хороше!!!!!!</p>
  <p class="sign">✦ ❄ ✦</p>
</div></div>

<script>
// Snow
(function(){
  const c=document.getElementById('snow'),x=c.getContext('2d');let w,h,f=[];
  function size(){w=c.width=innerWidth;h=c.height=innerHeight}
  size();addEventListener('resize',size);
  for(let i=0;i<110;i++)f.push({x:Math.random()*w,y:Math.random()*h,r:Math.random()*2.5+.8,s:Math.random()*1+.4,d:Math.random()*6});
  (function loop(){x.clearRect(0,0,w,h);x.fillStyle='rgba(255,255,255,.85)';
    f.forEach(p=>{p.y+=p.s;p.d+=.01;p.x+=Math.sin(p.d)*.5;if(p.y>h){p.y=-5;p.x=Math.random()*w}
      x.beginPath();x.arc(p.x,p.y,p.r,0,7);x.fill()});requestAnimationFrame(loop)})();
})();

const $=id=>document.getElementById(id);
const nick=$('nick'),world=$('world'),env=$('env'),hint=$('hint');
let hintTimer;

// 1. title (0-5.4s) -> Nicholas walks in
setTimeout(()=>nick.classList.add('in'),4200);
// 2. he stops and winds up
setTimeout(()=>nick.classList.add('stop','throw'),9300);
// 3. launch the envelope toward the screen, Nicholas disappears
setTimeout(()=>{
  const r=nick.getBoundingClientRect(),sx=r.left+r.width*.25,sy=r.top+r.height*.2;
  const cx=innerWidth/2,cy=innerHeight/2,f=$('flyer');
  $('inhand').style.display='none';f.style.display='block';world.classList.add('zoom');
  const k=Math.min(innerWidth*.78,380)/44;
  const an=f.animate([
    {transform:`translate(${sx-22}px,${sy-15}px) scale(1) rotate(0deg)`},
    {transform:`translate(${(sx+cx)/2-22}px,${Math.min(sy,cy)-120}px) scale(${k*.4}) rotate(360deg)`,offset:.5},
    {transform:`translate(${cx-22}px,${cy-15}px) scale(${k}) rotate(720deg)`}
  ],{duration:1300,easing:'ease-in',fill:'forwards'});
  setTimeout(()=>{nick.style.transition='opacity 1.2s';nick.style.opacity=0},250);
  an.onfinish=()=>{f.style.display='none';env.classList.add('show');
    hintTimer=setTimeout(()=>hint.classList.add('on'),40000)};
},9900);

env.addEventListener('click',()=>{
  clearTimeout(hintTimer);hint.classList.remove('on');
  env.classList.add('open');
  setTimeout(()=>{
    $('letter').classList.add('show');
    document.querySelectorAll('#paper p').forEach((p,i)=>p.style.animationDelay=(1+i*1.4)+'s');
  },1300);
});
</script>
</body>
</html>
