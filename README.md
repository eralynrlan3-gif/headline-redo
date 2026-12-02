<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>HEADLINE REDO: News Style Challenge</title>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@500;700;800&display=swap" rel="stylesheet">
<style>
:root{
  --ink:#14103a; --paper:#fffaf0; --violet:#5b2eff; --pink:#ff3d81; --sun:#ffd23f; --mint:#2ee6a6;
  --bg:#f3eeff; --card:#ffffff; --text:#14103a; --muted:#5d5a7a;
  box-sizing:border-box; padding-top:env(safe-area-inset-top,0px); padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){--bg:#14103a;--card:#221c5c;--text:#fff7e6;--muted:#c5bfff;}
}
:root[data-theme="dark"]{--bg:#14103a;--card:#221c5c;--text:#fff7e6;--muted:#c5bfff;}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;background:var(--bg);color:var(--text);font-family:"Bricolage Grotesque",system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;
  background-image:radial-gradient(circle at 15% 10%,rgba(255,61,129,.25),transparent 40%),radial-gradient(circle at 90% 90%,rgba(46,230,166,.22),transparent 40%);}
.wrap{max-width:760px;margin:0 auto;padding:18px 16px 40px}
.top{display:flex;justify-content:space-between;align-items:center;gap:10px;margin-bottom:10px}
.logo{font-weight:800;font-size:15px;letter-spacing:.02em}
.pill{background:var(--card);border:3px solid var(--ink);border-radius:999px;padding:6px 14px;font-weight:800;box-shadow:3px 3px 0 var(--ink)}
button{font:inherit;cursor:pointer;color:inherit}
.icon{background:var(--card);border:3px solid var(--ink);border-radius:50%;width:42px;height:42px;font-size:18px;box-shadow:3px 3px 0 var(--ink)}
.screen{display:none}.screen.on{display:block;animation:pop .45s cubic-bezier(.2,1.4,.4,1)}
@keyframes pop{from{opacity:0;transform:scale(.92) translateY(14px)}to{opacity:1;transform:none}}
h1{font-size:clamp(40px,10vw,76px);line-height:.95;margin:.2em 0 .15em;font-weight:800;letter-spacing:-.03em}
h1 .redo{display:inline-block;background:var(--pink);color:#fff;padding:0 .2em;border:4px solid var(--ink);transform:rotate(-3deg);box-shadow:5px 5px 0 var(--ink);animation:wob 3s ease-in-out infinite}
@keyframes wob{50%{transform:rotate(2deg) scale(1.04)}}
.sub{font-size:20px;color:var(--muted);margin:0 0 18px;max-width:34em}
.big{background:var(--sun);color:var(--ink);border:4px solid var(--ink);border-radius:18px;font-weight:800;font-size:24px;padding:16px 30px;box-shadow:6px 6px 0 var(--ink);transition:transform .12s,box-shadow .12s}
.big:hover{transform:translate(-2px,-2px);box-shadow:8px 8px 0 var(--ink)}
.big:active{transform:translate(4px,4px);box-shadow:2px 2px 0 var(--ink)}
.styles{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:12px;margin:24px 0}
.chip{border:3px solid var(--ink);border-radius:16px;padding:14px;font-weight:700;color:var(--ink);box-shadow:4px 4px 0 var(--ink)}
.chip b{display:block;font-size:30px}
.how{color:var(--muted);font-size:16px;margin-top:20px}
.bar{height:16px;border:3px solid var(--ink);border-radius:99px;background:var(--card);overflow:hidden;margin:6px 0 4px}
.bar i{display:block;height:100%;width:0;background:linear-gradient(90deg,var(--pink),var(--sun),var(--mint));transition:width .6s ease}
.lvl{display:flex;justify-content:space-between;font-weight:700;color:var(--muted);font-size:15px}
.q{font-size:22px;font-weight:800;margin:16px 0 10px}
.news{border:4px solid var(--ink);border-radius:20px;padding:20px;box-shadow:7px 7px 0 var(--ink);font-size:18px;line-height:1.55;margin-bottom:16px}
.news .tag{display:inline-block;font-size:13px;font-weight:800;background:var(--ink);color:#fff;border-radius:6px;padding:2px 8px;margin-bottom:10px}
.s-tiktok{background:linear-gradient(135deg,#ff3d81,#8a3dff 60%,#2ee6ff);color:#fff;font-weight:700}
.s-shake{background:#f3e2b8;color:#3b2410;font-family:Georgia,"Times New Roman",serif;font-style:italic;font-size:20px;background-image:repeating-linear-gradient(0deg,transparent 0 27px,rgba(120,80,20,.12) 27px 28px)}
.s-police{background:#e9eef3;color:#12202e;font-family:"Courier New",Courier,monospace;font-size:16px;position:relative}
.s-police .stamp{position:absolute;right:14px;top:12px;border:3px solid #c0182c;color:#c0182c;font-weight:800;padding:2px 8px;transform:rotate(8deg);border-radius:4px;opacity:.85}
.opts{display:grid;gap:12px}
.opt{display:flex;align-items:center;gap:12px;text-align:left;background:var(--card);border:3px solid var(--ink);border-radius:16px;padding:14px 16px;font-weight:800;font-size:19px;box-shadow:4px 4px 0 var(--ink);transition:transform .12s,background .2s}
.opt:hover:not(:disabled){transform:translate(-2px,-2px)}
.opt .e{font-size:30px}
.opt:disabled{cursor:default}
.opt.right{background:var(--mint);color:var(--ink);animation:jump .5s}
.opt.wrong{background:#ff8fa8;color:var(--ink);animation:shake .45s}
@keyframes jump{40%{transform:translateY(-10px) scale(1.03)}}
@keyframes shake{25%{transform:translateX(-9px)}75%{transform:translateX(9px)}}
.fb{display:none;margin-top:16px;border:3px solid var(--ink);border-radius:16px;padding:16px;background:var(--card);box-shadow:4px 4px 0 var(--ink)}
.fb.on{display:block;animation:pop .35s}
.fb h3{margin:0 0 6px;font-size:22px}
.fb p{margin:6px 0;line-height:1.5}
.clues{display:flex;flex-wrap:wrap;gap:6px;margin:8px 0 14px}
.clues span{background:var(--sun);color:var(--ink);border:2px solid var(--ink);border-radius:8px;padding:2px 8px;font-weight:700;font-size:15px}
.center{text-align:center}
.trophy{font-size:90px;animation:wob 2s infinite}
.score{font-size:64px;font-weight:800}
.rev{text-align:left;display:grid;gap:8px;margin:16px 0 24px}
.rev div{background:var(--card);border:3px solid var(--ink);border-radius:12px;padding:10px 14px;font-weight:700}
#fx{position:fixed;inset:0;pointer-events:none;overflow:hidden;z-index:20}
#fx span{position:absolute;top:-30px;font-size:26px;animation:fall linear forwards}
@keyframes fall{to{transform:translateY(110vh) rotate(540deg);opacity:.9}}
button:focus-visible{outline:4px solid var(--violet);outline-offset:3px}
@media (prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
@media (max-width:520px){.news{font-size:16.5px;padding:16px}.s-shake{font-size:18px}.s-police{font-size:14.5px}}
</style>
</head>
<body>
<div id="fx"></div>
<div class="wrap">
  <div class="top">
    <div class="logo">📰 HEADLINE REDO</div>
    <div style="display:flex;gap:8px;align-items:center">
      <div class="pill" id="scoreP" hidden>⭐ <span id="sc">0</span>/3</div>
      <button class="icon" id="snd" aria-label="Sound on or off">🔊</button>
    </div>
  </div>

  <section class="screen on" id="home">
    <h1>HEADLINE <span class="redo">REDO</span></h1>
    <p class="sub">One news story. Three very different voices. Can you guess the writing style? 🕵️</p>
    <div class="styles">
      <div class="chip" style="background:#ff8fc0"><b>📱</b>Sensational social media post</div>
      <div class="chip" style="background:#f3e2b8"><b>🎭</b>Shakespearean drama</div>
      <div class="chip" style="background:#bcd7ff"><b>🚔</b>Official police report</div>
    </div>
    <p class="sub"><b>The story:</b> An AI from Anthropic found theoretical weak spots in some encryption systems. 🔐</p>
    <button class="big" id="start">START GAME 🚀</button>
    <p class="how">How to play: read the text, spot the clue words, pick the style. 1 point for each correct answer.</p>
  </section>

  <section class="screen" id="play">
    <div class="lvl"><span id="lv">Level 1 of 3</span><span id="pr">0% done</span></div>
    <div class="bar" role="progressbar" aria-label="Progress"><i id="barI"></i></div>
    <div id="news"></div>
    <div class="q">🤔 Which style is this?</div>
    <div class="opts" id="opts"></div>
    <div class="fb" id="fb" aria-live="polite"></div>
  </section>

  <section class="screen center" id="res">
    <div class="trophy" id="tr">🏆</div>
    <h1 style="font-size:clamp(38px,9vw,64px)">RESULTS</h1>
    <div class="score"><span id="fs">0</span> / 3</div>
    <p class="sub" id="msg" style="margin-inline:auto"></p>
    <div class="rev" id="rev"></div>
    <button class="big" id="again">PLAY AGAIN 🔄</button>
  </section>
</div>

<script>
const STYLES={
  tiktok:{name:"Sensational social post",emoji:"📱",cls:"s-tiktok",tag:"@NewsBuzz · Trending now"},
  shake:{name:"Shakespearean drama",emoji:"🎭",cls:"s-shake",tag:"Act I, Scene I"},
  police:{name:"Official police report",emoji:"🚔",cls:"s-police",tag:"REPORT NO. 0042"}
};
const LEVELS=[
 {style:"shake",
  text:"Hark! A learned engine, wrought by Anthropic’s art, hath searched the cipher walls wherein our secrets sleep, and found, in theory, certain cracks. Fear not, good people! ’Tis but a warning bell ere any thief doth tread. Make haste, ye scholars, and mend the lock!",
  clues:["Hark","hath","’Tis","ye","wrought"],
  why:"Old-fashioned words (hark, hath, ’Tis, ye), dramatic speech and exclamations are typical of Shakespearean English."},
 {style:"police",
  text:"Subject: AI system developed by Anthropic.\nFindings: During review, the system identified theoretical weaknesses in certain encryption systems.\nIncident status: No unauthorized access reported. No data breach confirmed.\nAction: Affected vendors to be notified. Fixes to be assessed.",
  clues:["Subject","Findings","reported","confirmed","to be notified"],
  why:"Short labelled lines, passive voice (“to be notified”) and neutral facts with no emotion are typical of an official report."},
 {style:"tiktok",
  text:"OMG 🤯 AI just went FULL detective on encryption!! 🔐 Anthropic’s AI spotted theoretical weak spots in some of the codes that guard our data… no hacking, no panic, just experts saying “fix it BEFORE it’s a problem” 🛠️ Stay safe, besties! 💅 #AI #CyberSecurity #MindBlown",
  clues:["OMG","emojis","!!","besties","#hashtags"],
  why:"Emojis, hashtags, slang (OMG, besties) and loud, excited punctuation are typical of a sensational social media post."}
];
const $=id=>document.getElementById(id);
let order,idx,score,results,locked,muted=false,ac;

/* sound */
function tone(f,d,t="sine",when=0,v=.15){
  if(muted)return;try{ac=ac||new (window.AudioContext||window.webkitAudioContext)();
  const o=ac.createOscillator(),g=ac.createGain();o.type=t;o.frequency.value=f;
  const s=ac.currentTime+when;g.gain.setValueAtTime(v,s);g.gain.exponentialRampToValueAtTime(.001,s+d);
  o.connect(g);g.connect(ac.destination);o.start(s);o.stop(s+d)}catch(e){}}
const sfx={
  click:()=>tone(520,.08,"square",0,.07),
  good:()=>[523,659,784,1047].forEach((f,i)=>tone(f,.18,"triangle",i*.09)),
  bad:()=>{tone(220,.25,"sawtooth",0,.1);tone(165,.3,"sawtooth",.12,.1)},
  win:()=>[523,659,784,659,784,1047].forEach((f,i)=>tone(f,.22,"triangle",i*.12))
};
function burst(list){
  const fx=$("fx");for(let i=0;i<28;i++){const s=document.createElement("span");
  s.textContent=list[i%list.length];s.style.left=Math.random()*100+"%";
  s.style.animationDuration=(1.6+Math.random()*1.6)+"s";s.style.animationDelay=Math.random()*.4+"s";
  fx.appendChild(s);setTimeout(()=>s.remove(),3800)}
}
function show(id){document.querySelectorAll(".screen").forEach(s=>s.classList.remove("on"));$(id).classList.add("on");window.scrollTo({top:0,behavior:"smooth"})}
function shuffle(a){a=a.slice();for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]]}return a}

function start(){
  order=shuffle(LEVELS);idx=0;score=0;results=[];$("sc").textContent=0;$("scoreP").hidden=false;
  sfx.click();load();show("play");
}
function load(){
  locked=false;const L=order[idx],S=STYLES[L.style];
  $("lv").textContent=`Level ${idx+1} of 3`;
  $("pr").textContent=Math.round(idx/3*100)+"% done";
  $("barI").style.width=(idx/3*100)+"%";
  const n=$("news");n.className="news "+S.cls;
  n.innerHTML=`<span class="tag">${S.tag}</span>${L.style==="police"?'<span class="stamp">OFFICIAL</span>':""}<div style="white-space:pre-line"></div>`;
  n.lastChild.textContent=L.text;
  const o=$("opts");o.innerHTML="";
  shuffle(Object.keys(STYLES)).forEach(k=>{
    const b=document.createElement("button");b.className="opt";b.dataset.k=k;
    b.innerHTML=`<span class="e">${STYLES[k].emoji}</span><span>${STYLES[k].name}</span>`;
    b.onclick=()=>pick(k);o.appendChild(b)});
  $("fb").className="fb";
}
function pick(k){
  if(locked)return;locked=true;
  const L=order[idx],ok=k===L.style;
  document.querySelectorAll(".opt").forEach(b=>{b.disabled=true;
    if(b.dataset.k===L.style)b.classList.add("right");else if(b.dataset.k===k)b.classList.add("wrong")});
  if(ok){score++;$("sc").textContent=score;sfx.good();burst(["🎉","⭐","✨","🎊"])}else sfx.bad();
  results.push({ok,style:L.style});
  const last=idx===2;
  const clues=L.clues.map(c=>`<span>${c}</span>`).join("");
  $("fb").innerHTML=(ok?`<h3>✅ Correct! +1 point</h3>`:
    `<h3>❌ Not this time</h3><p>You chose <b>${STYLES[k].name}</b>, but this text is <b>${STYLES[L.style].name}</b>.</p>`)
    +`<p>${L.why}</p><div class="clues">${clues}</div>
    <button class="big" style="font-size:20px;padding:12px 22px" id="nx">${last?"SEE RESULTS 🏁":"NEXT LEVEL ➡️"}</button>`;
  $("fb").className="fb on";
  $("nx").onclick=()=>{sfx.click();idx++;idx>2?finish():(load(),window.scrollTo({top:0,behavior:"smooth"}))};
  $("fb").scrollIntoView({behavior:"smooth",block:"nearest"});
}
function finish(){
  $("barI").style.width="100%";$("fs").textContent=score;
  $("tr").textContent=score===3?"🏆":score===2?"🥈":score===1?"🥉":"📚";
  $("msg").textContent=score===3?"Perfect! You are a style detective! 🕵️‍♀️":
    score===2?"Great job! Almost perfect! 💪":score===1?"Good start! Check the clue words and try again. 🔎":"Every writer starts somewhere. Read the clues and play again! 🌱";
  $("rev").innerHTML=results.map((r,i)=>`<div>${r.ok?"✅":"❌"} Level ${i+1}: ${STYLES[r.style].emoji} ${STYLES[r.style].name}</div>`).join("");
  show("res");sfx.win();if(score>0)burst(["🎉","🏆","⭐","🎊","💥"]);
}
$("start").onclick=start;$("again").onclick=start;
$("snd").onclick=()=>{muted=!muted;$("snd").textContent=muted?"🔇":"🔊";if(!muted)sfx.click()};
</script>
</body>
</html>
