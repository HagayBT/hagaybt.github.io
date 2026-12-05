<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>טעינת הבוקס</title>
<link href="https://fonts.googleapis.com/css2?family=Rubik:wght@500;700&family=Heebo:wght@400;500;700&display=swap" rel="stylesheet">
<style>
/* VOICE work tool for one car owner, used on a phone at night
   IDEA the car's own charging screen: two odometer-style wheels, a power scale, a live curve
   PICTURE the charge curve with a draggable pink time marker, readout underneath
   COLOUR/TYPE ice ground, deep ink, teal charge, hot pink marker, red for risky socket amps; Rubik + Heebo
   LAYOUT follows the user's sketch top to bottom; max 560px column, centred on wide screens */
:root{color-scheme:light dark;--bg:light-dark(#dff1f7,#06222e);--ink:light-dark(#06222e,#e6f4f9);--mute:light-dark(#4a6773,#9bb9c4);--card:light-dark(#fff,#0b2e3c);--line:light-dark(#b9d6e1,#1d4a5b);--fill:light-dark(#0a8f86,#2fd1c2);--pink:#ff2e7e;--warn:#e0262f;--plot:#0f3a48;--plotInk:#d8eef5}
:root[data-theme=light]{color-scheme:light}:root[data-theme=dark]{color-scheme:dark}
*{box-sizing:border-box;min-width:0}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 Heebo,system-ui,sans-serif;overflow-x:clip}
.wrap{max-width:560px;margin:0 auto;padding:20px max(16px,env(safe-area-inset-right,0px)) 40px max(16px,env(safe-area-inset-left,0px))}
.box{background:var(--card);border:2px solid var(--ink);border-radius:18px}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important;scroll-behavior:auto!important}}
</style>
</head>
<body>
<div class="wrap">

<style>
.hd{display:flex;align-items:center;gap:12px;margin-bottom:16px}
.hd svg{width:44px;height:44px;flex:none}
.hd h1{font:700 30px/1.05 Rubik,Heebo,sans-serif;letter-spacing:-.02em;margin:0;direction:ltr}
</style>
<div class="hd">
  <svg viewBox="0 0 48 48" aria-hidden="true"><path d="M27 3 9 27h13l-5 18 22-27H25z" fill="var(--fill)" stroke="var(--ink)" stroke-width="2.5" stroke-linejoin="round"/></svg>
  <h1>Dongfeng Box</h1>
</div>

<style>
.wheels{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}
.wcard{display:flex;align-items:center;justify-content:space-between;gap:8px;padding:12px 14px}
.wcard h2{font:700 22px/1.15 Rubik,Heebo,sans-serif;margin:0}
.wcard small{display:block;font:500 13px Heebo,sans-serif;color:var(--mute)}
.wheel{position:relative;width:84px;height:132px;flex:none;border:2px solid var(--ink);border-radius:10px;overflow:hidden}
.wheel::before,.wheel::after{content:"";position:absolute;inset-inline:0;height:44px;pointer-events:none;z-index:1}
.wheel::before{top:0;background:linear-gradient(var(--card),transparent)}
.wheel::after{bottom:0;background:linear-gradient(transparent,var(--card))}
.wl{height:100%;overflow-y:auto;scroll-snap-type:y mandatory;scrollbar-width:none;padding-block:44px;touch-action:pan-y;outline:none}
.wl::-webkit-scrollbar{display:none}
.wl div{height:44px;display:flex;align-items:center;justify-content:center;scroll-snap-align:center;font:500 20px Rubik,sans-serif;color:var(--mute);font-variant-numeric:tabular-nums}
.wl div.on{font:700 30px Rubik,sans-serif;color:var(--ink)}
.wl:focus-visible{box-shadow:inset 0 0 0 2px var(--pink)}
.mid{position:absolute;inset-inline:6px;top:44px;height:44px;border-block:1px solid var(--line);pointer-events:none}
</style>
<div class="wheels">
  <div class="box wcard"><div><h2>מצב נוכחי</h2><small id="kmNow">–</small></div>
    <div class="wheel"><div class="wl" id="wCur" tabindex="0" aria-label="אחוז סוללה עכשיו"></div><div class="mid"></div></div></div>
  <div class="box wcard"><div><h2>מצב יעד</h2><small id="kmTgt">–</small></div>
    <div class="wheel"><div class="wl" id="wTgt" tabindex="0" aria-label="אחוז יעד"></div><div class="mid"></div></div></div>
</div>

<style>
.rate{margin:22px 0 6px}
.rate .top{display:flex;justify-content:space-between;align-items:baseline;gap:8px;font-weight:700}
.rate .top span{font-weight:500;color:var(--mute);font-size:14px}
.track{position:relative;height:44px;margin-top:4px}
.track input{position:absolute;inset:0;width:100%;margin:0;background:none;-webkit-appearance:none;appearance:none;height:44px;cursor:pointer}
.track input::-webkit-slider-runnable-track{height:3px;background:var(--ink);border-radius:2px}
.track input::-moz-range-track{height:3px;background:var(--ink)}
.track input::-webkit-slider-thumb{-webkit-appearance:none;width:26px;height:26px;margin-top:-11.5px;border-radius:50%;background:var(--ink);border:4px solid #ffd400;box-shadow:0 0 0 2px var(--ink)}
.track input::-moz-range-thumb{width:20px;height:20px;border-radius:50%;background:var(--ink);border:4px solid #ffd400}
.track input:focus-visible{outline:2px solid var(--pink);outline-offset:2px}
.tick{position:absolute;top:13px;width:2px;height:18px;background:var(--ink);transform:translateX(50%);pointer-events:none}
.lbls{position:relative;height:40px}
.lbls b{position:absolute;transform:translateX(50%);font:700 15px/1.15 Heebo,sans-serif;white-space:nowrap;direction:ltr;cursor:pointer;text-align:center}
.lbls b i{display:block;font:500 12px Heebo,sans-serif;font-style:normal}
.lbls b:first-child{text-align:right}.lbls b:last-child{text-align:left}
.lbls b.w{color:var(--warn)}
.lbls b.s{color:var(--fill)}
.lbls b.on{text-decoration:underline 3px;text-underline-offset:4px}
.note{color:var(--mute);font-size:14px;margin:6px 0 0}
</style>
<div class="rate">
  <div class="top">זרם טעינה <span id="pw">–</span></div>
  <div class="track" id="trk"><input type="range" id="mode" min="0" max="6" step="1" value="2" aria-label="זרם טעינה"></div>
  <div class="lbls" id="lbls"></div>
  <p class="note" id="mnote"></p>
</div>

<style>
.row{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));margin-top:14px}
.row>div{padding:10px 8px;text-align:center;border-inline-start:2px solid var(--ink)}
.row>div:first-child{border-inline-start:0}
.row span{display:block;font-size:13px;color:var(--mute)}
.row b{font:700 clamp(20px,5.4vw,26px)/1.15 Rubik,sans-serif;white-space:nowrap;font-variant-numeric:tabular-nums}
.row b small{font:500 13px Heebo,sans-serif}
</style>
<div class="box row">
  <div><span>זמן סיום</span><b id="rEnd">–</b></div>
  <div><span>עלות</span><b id="rCost">–</b></div>
  <div><span>טווח נוסף</span><b id="rKm">–</b></div>
</div>

<style>
.plot{margin-top:16px;background:var(--plot);border-radius:14px;overflow:hidden}
.fig{position:relative;height:260px;touch-action:none;cursor:ew-resize}
.fig svg{position:absolute;inset:0;width:100%;height:100%}
.fig text{font:13px Heebo,sans-serif;fill:var(--plotInk)}
.hint{color:#9bb9c4;font-size:13px;text-align:center;padding:0 0 8px}
</style>
<div class="plot">
  <div class="fig" id="fig"><svg id="svg" aria-label="גרף טעינה לאורך זמן"></svg></div>
  <div class="hint">גרור את הקו הוורוד לבחירת שעה</div>
</div>
<div class="box row">
  <div><span>בשעה</span><b id="mT">–</b></div>
  <div><span>סוללה</span><b id="mP">–</b></div>
  <div><span>עלות עד אז</span><b id="mC">–</b></div>
</div>
<p class="note" id="mKm" style="text-align:center"></p>

<style>
details{margin-top:22px;background:var(--card);border:1px solid var(--line);border-radius:14px;padding:12px 14px}
summary{cursor:pointer;font-weight:700;min-height:28px}
.cal{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px 12px;margin-top:10px}
.cal label{font-size:14px;color:var(--mute);display:block}
.cal input{width:100%;font:16px Heebo,sans-serif;color:var(--ink);background:var(--bg);border:1px solid var(--line);border-radius:10px;padding:8px 10px;min-height:44px}
.cal .full{grid-column:1/-1;display:flex;gap:8px;align-items:end}
.btn{font:500 15px Heebo,sans-serif;min-height:44px;padding:0 14px;border-radius:10px;border:1px solid var(--line);background:var(--bg);color:var(--ink);cursor:pointer;flex:none}
.scroll{overflow-x:auto}
table{border-collapse:collapse;width:100%;font-variant-numeric:tabular-nums;margin-top:8px}
th,td{text-align:right;padding:8px 5px;font-size:14px;border-bottom:1px solid var(--line);white-space:nowrap}
th{font-weight:500;color:var(--mute);font-size:13px}
tr.cur td{font-weight:700}
tr.cur td:first-child{color:var(--pink)}
td.w{color:var(--warn)}
</style>
<details>
  <summary>נתוני כיול</summary>
  <div class="cal">
    <div class="full"><div style="flex:1"><label for="start">התחלת טעינה</label><input type="datetime-local" id="start"></div><button class="btn" id="now" type="button">עכשיו</button></div>
    <div><label for="volt">מתח בשקע (V)</label><input type="number" id="volt" value="224"></div>
    <div><label for="eff">יעילות שקע ← סוללה (%)</label><input type="number" id="eff" value="86"></div>
    <div><label for="cap">קיבולת שמישה (קוט"ש)</label><input type="number" id="cap" value="40" step="0.1"></div>
    <div><label for="rng">טווח ב-100% (ק"מ)</label><input type="number" id="rng" value="300"></div>
    <div><label for="pHome">בית, ₪ לקוט"ש</label><input type="number" id="pHome" value="0.6352" step="0.0001"></div>
    <div><label for="pAC">עמדת AC, ₪ לקוט"ש</label><input type="number" id="pAC" value="1.4" step="0.01"></div>
    <div><label for="pDC">עמדת DC, ₪ לקוט"ש</label><input type="number" id="pDC" value="2.2" step="0.01"></div>
  </div>
  <p class="note">בית: 224V ו-86% לפי מדידה מהמטען ומהרכב; 63.52 אג' לקוט"ש תעריף ביתי מ-1.7.2026. מחירי העמדות הם הערכה, עדכן לפי המפעיל שלך. DC: מעל 80% ההספק יורד (לפי ספר הנהג), כאן מוערך בשליש.</p>
</details>

<details open>
  <summary>כל מצבי הטעינה</summary>
  <div class="scroll"><table>
    <thead><tr><th>זרם</th><th>הספק</th><th id="thE">סיום</th><th>משך</th><th>עלות</th></tr></thead>
    <tbody id="tb"></tbody>
  </table></div>
  <p class="note">13A ו-16A מסומנים באדום: לשקע ביתי רגיל עדיף עד 10A.</p>
</details>

<style>
.about{margin-top:22px;background:var(--card);border:1px solid var(--line);border-radius:14px;padding:14px 16px}
.about h2{font:700 20px/1.2 Rubik,Heebo,sans-serif;margin:0 0 8px}
.about h3{font:700 16px/1.3 Heebo,sans-serif;margin:14px 0 4px}
.about ol,.about ul{margin:0;padding-inline-start:20px}
.about li{margin:3px 0}
.about .warn{border-inline-start:4px solid var(--warn);padding:8px 12px;background:color-mix(in srgb,var(--warn) 8%,transparent);border-radius:8px;margin-top:12px}
</style>
<section class="about">
  <h2>איך להשתמש ומה לדעת</h2>
  <h3>כיול למטען שלך (פעם אחת)</h3>
  <ol>
    <li>חבר את המטען הנייד ותן לרכב להיטען כמה דקות.</li>
    <li>העתק מהמסך של המטען את המתח (V) לשדה "מתח בשקע" בנתוני הכיול.</li>
    <li>השווה את ההספק במטען (למשל 1.3kW) להספק שהרכב מראה שנכנס לסוללה (למשל 1kW). היחס ביניהם הוא היעילות: 1.0 חלקי 1.3 שווה 77%. אם הרכב לא מציג הספק, השאר 86%.</li>
    <li>עדכן את מחיר החשמל שלך, ואת מחירי עמדות ה-AC וה-DC לפי המפעיל שאתה משתמש בו.</li>
    <li>טווח ב-100%: חלק את הטווח שהרכב מציג באחוז הסוללה (למשל 183 ק"מ ב-57% שווה כ-320 ק"מ). מספר נמוך יותר נותן הערכה שמרנית.</li>
  </ol>
  <p class="note">ההגדרות נשמרות רק בדפדפן שלך. אחרים שפותחים את הדף לא רואים אותן.</p>

  <h3>כמה זה מדויק</h3>
  <ul>
    <li>החישוב ליניארי ומבוסס על הספק קבוע. בפועל זמן הטעינה משתנה לפי טמפרטורה, מצב הסוללה, מתח הרשת, מיזוג או חימום שפועלים, וחימום הסוללה.</li>
    <li>בטעינת DC ההספק בפועל תלוי בעמדה ובטמפרטורה, ומעל 80% הוא יורד. הזמן כאן הוא הערכה גסה.</li>
    <li>העלות היא הערכה לפי המחירים שהזנת. היא לא כוללת דמי מנוי, דמי חנייה או תעריפים משתנים לפי שעה.</li>
    <li>הנתונים המקוריים מבוססים על Dongfeng Box עם סוללה של 42.3 קוט"ש (כ-40 קוט"ש שמישים). ברכב אחר צריך לעדכן קיבולת וטווח.</li>
  </ul>

  <div class="warn">
    <h3 style="margin-top:0">בטיחות בטעינה משקע ביתי</h3>
    <ul>
      <li>לא להשתמש בכבל מאריך או במתאם. לחבר ישירות לשקע.</li>
      <li>בשקע רגיל עדיף עד 10A. 13A ו-16A רק בשקע ייעודי שהתקין חשמלאי מוסמך, עם מפסק ופחת.</li>
      <li>בפעם הראשונה, ומדי פעם, לבדוק אחרי כשעה שהתקע והשקע לא חמים. אם הם חמים, להוריד זרם ולהזמין חשמלאי.</li>
      <li>לא לטעון בגשם ישיר או כשהמחברים רטובים.</li>
    </ul>
  </div>

  <p class="note" style="margin-top:12px">כלי עזר פרטי, ללא קשר ליצרן או ליבואן. אין אחריות לדיוק. בכל סתירה, ספר הנהג והוראות היצרן הם הקובעים.</p>
</section>

</div>

<script>
{
const $=id=>document.getElementById(id);
const MODES=[
 {l:'6A',a:6},{l:'8A',a:8},{l:'10A',a:10},{l:'13A',a:13,w:1},{l:'16A',a:16,w:1},
 {l:'AC 6.6kW',kw:6.6,s:'ac',h:'AC<i>6.6kW</i>'},{l:'DC 50kW',kw:50,s:'dc',h:'DC<i>50kW</i>'}];
const pad=n=>String(n).padStart(2,'0');
const hm=d=>`${pad(d.getHours())}:${pad(d.getMinutes())}`;
const toLocal=d=>`${d.getFullYear()}-${pad(d.getMonth()+1)}-${pad(d.getDate())}T${pad(d.getHours())}:${pad(d.getMinutes())}`;
const num=(id,d)=>{const v=parseFloat($(id).value);return isFinite(v)&&v>0?v:d;};
const store=(()=>{try{return JSON.parse(localStorage.getItem('boxcharge2')||'{}')}catch(e){return{}}})();
['volt','eff','cap','rng','pHome','pAC','pDC'].forEach(k=>{if(store[k])$(k).value=store[k]});
let cur=store.cur??20,tgt=store.tgt??100,mi=store.mi??2,markH=null,startAuto=true;

/* wheels */
function wheel(el,val,on){
  el.innerHTML=Array.from({length:101},(_,i)=>`<div>${i}</div>`).join('');
  const items=el.children;let last=-1,t;
  const mark=v=>{if(last>=0)items[last].classList.remove('on');items[v].classList.add('on');last=v;};
  const set=(v,smooth)=>{v=Math.max(0,Math.min(100,v));el.scrollTo({top:v*44,behavior:smooth?'smooth':'auto'});if(v!==last){mark(v);on(v);}};
  el.addEventListener('scroll',()=>{if(last===-2)return;const v=Math.max(0,Math.min(100,Math.round(el.scrollTop/44)));if(v!==last){mark(v);on(v);}clearTimeout(t);t=setTimeout(()=>{if(Math.abs(el.scrollTop-v*44)>1)set(v,true)},140);},{passive:true});
  el.addEventListener('keydown',e=>{const k={ArrowUp:-1,ArrowDown:1,PageUp:-10,PageDown:10}[e.key];if(k){e.preventDefault();set(last+k,true);}});
  last=-2;requestAnimationFrame(()=>{last=-1;set(val,false);});
}
wheel($('wCur'),cur,v=>{cur=v;markH=null;calc();});
wheel($('wTgt'),tgt,v=>{tgt=v;markH=null;calc();});

/* mode scale */
const pos=i=>`calc(${i/6} * (100% - 26px) + 13px)`;
$('lbls').innerHTML=MODES.map((m,i)=>`<b data-i="${i}" class="${m.w?'w':m.s?'s':''}" style="${i===0?'right:0;transform:none':i===6?'left:0;transform:none':'right:'+pos(i)}">${m.h||m.l}</b>`).join('');
$('trk').insertAdjacentHTML('beforeend',MODES.map((m,i)=>`<i class="tick" style="right:${pos(i)}"></i>`).join(''));
$('mode').value=mi;
$('mode').addEventListener('input',e=>{mi=+e.target.value;markH=null;calc();});
$('lbls').addEventListener('click',e=>{const b=e.target.closest('b');if(!b)return;mi=+b.dataset.i;$('mode').value=mi;markH=null;calc();});

const setNow=()=>{$('start').value=toLocal(new Date());};
setNow();
$('now').onclick=()=>{startAuto=true;setNow();calc();};
$('start').addEventListener('input',()=>{startAuto=false;markH=null;calc();});
['volt','eff','cap','rng','pHome','pAC','pDC'].forEach(k=>$(k).addEventListener('input',calc));
setInterval(()=>{if(startAuto){setNow();calc();}},60000);

/* model */
function model(m){
  const cap=num('cap',40);let wall,eff,price;
  if(m.a){wall=num('volt',224)*m.a/1000;eff=num('eff',86)/100;price=num('pHome',.6352);}
  else if(m.s==='ac'){wall=m.kw;eff=.9;price=num('pAC',1.4);}
  else{wall=m.kw;eff=.95;price=num('pDC',2.2);}
  const r1=wall*eff/cap*100,r2=m.s==='dc'?r1/3:r1;
  const timeTo=p=>p<=cur?0:Math.max(0,Math.min(p,80)-cur)/r1+Math.max(0,p-Math.max(cur,80))/r2;
  const socAt=h=>{if(h<=0)return cur;const h1=cur<80?(80-cur)/r1:0;const v=h<=h1?cur+r1*h:Math.max(cur,80)+r2*(h-h1);return Math.min(Math.max(cur,tgt),Math.min(100,v));};
  const cost=p=>Math.max(0,p-cur)/100*cap/eff*price;
  return{wall,eff,price,r1,timeTo,socAt,cost};
}
let S={};
function calc(){
  const st=new Date($('start').value);if(isNaN(st))return;
  const m=MODES[mi],M=model(m),rng=num('rng',300);
  [...$('lbls').children].forEach((b,i)=>b.classList.toggle('on',i===mi));
  $('pw').innerHTML=`<bdi>${M.wall.toFixed(m.a?2:1)} kW</bdi> מהמקור`;
  $('mnote').textContent=m.w?'זרם גבוה לשקע ביתי: עלול לחמם את השקע.':m.s==='dc'?'מעל 80% הטעינה המהירה מאטה.':'';
  $('kmNow').textContent=`${Math.round(cur/100*rng)} ק"מ`;
  $('kmTgt').textContent=`${Math.round(tgt/100*rng)} ק"מ`;
  const hEnd=M.timeTo(tgt),end=new Date(+st+hEnd*36e5);
  const days=Math.round((new Date(end).setHours(0,0,0,0)-new Date(st).setHours(0,0,0,0))/864e5);
  $('rEnd').innerHTML=tgt<=cur?'כבר שם':`${hm(end)}${days?` <small dir="ltr">+${days}</small>`:''}`;
  $('rCost').textContent='₪'+M.cost(tgt).toFixed(2);
  $('rKm').textContent='+'+Math.round(Math.max(0,tgt-cur)/100*rng);
  const n7=new Date(st);n7.setHours(7,0,0,0);if(n7<=st)n7.setDate(n7.getDate()+1);
  const h7=(n7-st)/36e5,span=Math.max(hEnd*1.12,.25);
  if(markH==null)markH=Math.min(h7,span);
  markH=Math.max(0,Math.min(span,markH));
  $('thE').textContent=`סיום ל-${tgt}%`;
  $('tb').innerHTML=MODES.map((x,i)=>{const X=model(x),e=X.timeTo(tgt);return `<tr class="${i===mi?'cur':''}"><td class="${x.w?'w':''}" dir="ltr" style="text-align:right">${x.l}</td><td dir="ltr" style="text-align:right">${X.wall.toFixed(x.a?2:1)} kW</td><td>${tgt<=cur?'–':hm(new Date(+st+e*36e5))}</td><td>${tgt<=cur?'–':(m=>Math.floor(m/60)+':'+pad(m%60)+' ש\'')(Math.round(e*60))}</td><td>₪${X.cost(tgt).toFixed(2)}</td></tr>`}).join('');
  S={st,M,span,rng};
  draw();
  try{localStorage.setItem('boxcharge2',JSON.stringify({cur,tgt,mi,volt:$('volt').value,eff:$('eff').value,cap:$('cap').value,rng:$('rng').value,pHome:$('pHome').value,pAC:$('pAC').value,pDC:$('pDC').value}))}catch(e){}
}

/* chart: time runs right to left */
const svg=$('svg'),G={L:14,R:40,T:18,B:30};
function draw(){
  if(!S.M)return;const W=svg.clientWidth,H=svg.clientHeight;if(!W||!H)return;
  const {st,M,span}=S;
  const x=h=>W-G.R-(h/span)*(W-G.L-G.R),y=p=>G.T+(1-p/100)*(H-G.T-G.B);
  const pts=Array.from({length:81},(_,i)=>{const h=span*i/80;return [x(h),y(M.socAt(h))];});
  const line='M'+pts.map(p=>p[0].toFixed(1)+','+p[1].toFixed(1)).join('L');
  const area=`M${x(0)},${y(0)}L`+pts.map(p=>p.join(',')).join('L')+`L${x(span)},${y(0)}Z`;
  const mins=span*60,step=[15,30,60,120,180,240,360].find(s=>mins/s<=(W<420?4:7))||480;
  const first=Math.ceil((st.getHours()*60+st.getMinutes())/step)*step-(st.getHours()*60+st.getMinutes());
  let ticks='';for(let mm=first;mm<=mins;mm+=step){const d=new Date(+st+mm*6e4);ticks+=`<text x="${x(mm/60)}" y="${H-9}" text-anchor="middle">${hm(d)}</text>`;}
  const grid=[0,50,80,100].map(p=>`<line x1="${G.L}" x2="${W-G.R}" y1="${y(p)}" y2="${y(p)}" stroke="#2c5a6a" ${p===80?'stroke-dasharray="4 4"':''}/><text x="${W-G.R+6}" y="${y(p)+4}" text-anchor="start" direction="ltr">${p}%</text>`).join('');
  const tl=`<line x1="${G.L}" x2="${W-G.R}" y1="${y(tgt)}" y2="${y(tgt)}" stroke="#2fd1c2" stroke-dasharray="2 5"/>`;
  const mh=markH,mx=x(mh),mp=M.socAt(mh);
  const lx=mx<70?mx+10:mx-10,anchor=mx<70?'start':'end';
  svg.innerHTML=`${grid}${tl}<path d="${area}" fill="#2fd1c2" opacity=".22"/><path d="${line}" fill="none" stroke="#2fd1c2" stroke-width="3"/>
  <line x1="${mx}" x2="${mx}" y1="${G.T-6}" y2="${H-G.B}" stroke="var(--pink)" stroke-width="3"/>
  <rect x="${mx-14}" y="${H-G.B-2}" width="28" height="8" rx="4" fill="var(--pink)"/>
  <circle cx="${mx}" cy="${y(mp)}" r="7" fill="var(--pink)" stroke="#fff" stroke-width="2"/>
  <text x="${lx}" y="${Math.max(G.T+12,y(mp)-12)}" text-anchor="${anchor}" style="fill:var(--pink);font-weight:700" direction="ltr">${Math.floor(mp)}%</text>
  <circle cx="${x(0)}" cy="${y(cur)}" r="5" fill="#fff"/>${ticks}`;
  const t=new Date(+st+mh*36e5);
  $('mT').textContent=hm(t);$('mP').textContent=Math.floor(mp)+'%';
  $('mC').textContent='₪'+M.cost(mp).toFixed(2);
  $('mKm').textContent=`כ-${Math.round(mp/100*S.rng)} ק"מ טווח בשעה זו`;
}
const ro=new ResizeObserver(draw);ro.observe(svg);
let drag=false;
const fromX=e=>{const r=svg.getBoundingClientRect(),W=r.width;const h=(W-G.R-(e.clientX-r.left))/(W-G.L-G.R)*S.span;markH=Math.max(0,Math.min(S.span,h));draw();};
$('fig').addEventListener('pointerdown',e=>{drag=true;$('fig').setPointerCapture(e.pointerId);fromX(e);});
$('fig').addEventListener('pointermove',e=>{if(drag)fromX(e);});
$('fig').addEventListener('pointerup',()=>drag=false);
$('fig').addEventListener('pointercancel',()=>drag=false);
calc();
}
</script>
</body>
</html>
