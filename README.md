# Schach
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Schach für zwei</title>
<style>
:root{--bg:#eef1ee;--ink:#1d2a2a;--mut:#55666a;--l:#dfe6dc;--d:#7d9a8f;--acc:#c2492f;--hi:rgba(236,190,60,.55);--card:#e2e8e4;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#141b1b;--ink:#e6ecea;--mut:#93a3a6;--l:#8aa398;--d:#4a6760;--acc:#ef7a60;--hi:rgba(236,190,60,.45);--card:#1f2a2a}}
:root[data-theme="dark"]{--bg:#141b1b;--ink:#e6ecea;--mut:#93a3a6;--l:#8aa398;--d:#4a6760;--acc:#ef7a60;--hi:rgba(236,190,60,.45);--card:#1f2a2a}
*{box-sizing:border-box}
html,body{margin:0}
body{background:var(--bg);color:var(--ink);font-family:"Iowan Old Style",Georgia,serif;min-height:100%;padding:16px}
h1{font-size:1.6rem;margin:0 0 4px;font-weight:600}
#status{font-size:1.15rem;margin:0 0 14px;min-height:1.6em}
#status.alert{color:var(--acc);font-weight:700}
.wrap{display:flex;flex-wrap:wrap;gap:20px;align-items:flex-start;--s:min(92vw,70vh,640px)}
#board{width:var(--s);height:var(--s);display:grid;grid-template-columns:repeat(8,minmax(0,1fr));grid-template-rows:repeat(8,minmax(0,1fr));border-radius:4px;overflow:hidden;box-shadow:0 0 0 3px var(--ink)}
.sq{position:relative;aspect-ratio:1/1;width:100%;height:100%;min-width:0;min-height:0;overflow:hidden;border:0;padding:0;margin:0;font:inherit;cursor:pointer;display:flex;align-items:center;justify-content:center;-webkit-tap-highlight-color:transparent}
.sq.l{background:var(--l)}.sq.d{background:var(--d)}
.sq.last{box-shadow:inset 0 0 0 100px var(--hi)}
.sq.sel{box-shadow:inset 0 0 0 4px var(--acc)}
.sq.chk{background:radial-gradient(circle,var(--acc) 0,var(--acc) 35%,transparent 80%),var(--l)}
.sq.chk.d{background:radial-gradient(circle,var(--acc) 0,var(--acc) 35%,transparent 80%),var(--d)}
.sq.tgt::after{content:"";position:absolute;width:28%;height:28%;border-radius:50%;background:rgba(20,30,30,.4)}
.sq.cap::after{content:"";position:absolute;inset:6%;border-radius:50%;border:5px solid rgba(20,30,30,.4)}
.sq b{font-weight:400;font-size:calc(var(--s)/8*.8);line-height:1;position:relative;z-index:1;font-family:"Segoe UI Symbol","Noto Sans Symbols 2","Apple Symbols",serif}
.sq b.w{color:#fff;text-shadow:0 0 2px #000,0 0 2px #000,0 0 1px #000}
.sq b.b{color:#16191a;text-shadow:0 0 1px rgba(255,255,255,.6)}
.sq i{position:absolute;font-style:normal;font-size:calc(var(--s)/8*.2);opacity:.75;z-index:2}
.sq i.rk{left:3px;top:2px}.sq i.fl{right:3px;bottom:1px}
.sq.l i{color:#4c6a62}.sq.d i{color:#e8f0ec}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]) .sq.l i{color:#1f3330}}
.side{flex:1 1 220px;min-width:220px;max-width:360px}
.card{background:var(--card);border-radius:8px;padding:12px 14px;margin-bottom:12px}
.card h2{font-size:1rem;margin:0 0 6px}
.cp{min-height:1.6em;font-size:1.3rem;letter-spacing:1px}
.cp .w{color:#fff;text-shadow:0 0 2px #000}.cp .b{color:#16191a}
#log{margin:0;padding:0;list-style:none;max-height:200px;overflow:auto;font-size:.95rem;line-height:1.6}
#log li{display:flex;gap:10px}#log span:first-child{color:var(--mut);min-width:1.8em}
.btns{display:flex;gap:8px;flex-wrap:wrap}
button.t{font:inherit;padding:9px 14px;border-radius:6px;border:2px solid var(--ink);background:transparent;color:var(--ink);cursor:pointer}
button.t:hover{background:var(--ink);color:var(--bg)}
button:focus-visible{outline:3px solid var(--acc);outline-offset:2px}
#promo{position:fixed;inset:0;background:rgba(0,0,0,.55);display:none;align-items:center;justify-content:center;z-index:10}
#promo.on{display:flex}
#promo div{background:var(--bg);padding:18px;border-radius:10px;text-align:center}
#promo p{margin:0 0 10px}
#promo button{font-size:2.6rem;width:70px;height:70px;margin:0 4px;border-radius:8px;border:2px solid var(--ink);background:var(--l);cursor:pointer;line-height:1}
#promo button.w{color:#fff;text-shadow:0 0 2px #000,0 0 2px #000}
#promo button.b{color:#16191a}
[hidden]{display:none!important}
#home{max-width:880px;margin:0 auto}
.hero{text-align:center;padding:18px 0 10px}
.hero .crown{font-size:4.5rem;line-height:1;color:var(--d)}
.hero h1{font-size:2.6rem;margin:4px 0}
.hero p{color:var(--mut);margin:0}
#home h2{font-size:1.15rem;margin:26px 0 10px}
button.big{width:100%;padding:16px;font-size:1.2rem;margin-top:14px}
.seg{display:inline-flex;border:2px solid var(--ink);border-radius:8px;overflow:hidden;margin-bottom:14px}
.seg button{font:inherit;padding:8px 16px;border:0;background:transparent;color:var(--ink);cursor:pointer}
.seg button.on{background:var(--ink);color:var(--bg)}
.bots{display:grid;grid-template-columns:repeat(auto-fill,minmax(250px,1fr));gap:12px}
.bot{font:inherit;text-align:left;color:var(--ink);background:var(--card);border:2px solid transparent;border-radius:10px;padding:14px;cursor:pointer;display:flex;flex-direction:column;gap:4px}
.bot:hover{border-color:var(--ink)}
.bot .em{font-size:2rem;line-height:1}
.bot .nm{font-weight:700;font-size:1.1rem}
.bot .el{font-size:.9rem;color:var(--acc);font-weight:700}
.bot .tg{font-size:.92rem;color:var(--mut)}
.mom{width:min(92vw,70vh,640px);margin:0 0 14px}
.mbar{height:16px;border-radius:8px;background:#16191a;overflow:hidden;border:2px solid var(--ink)}
#mw{height:100%;width:50%;background:#f4f4f0;transition:width .5s}
.mrow{display:flex;justify-content:space-between;gap:10px;flex-wrap:wrap;font-size:.92rem;margin-top:5px;color:var(--mut)}
.mrow b{color:var(--ink)}
.ld{color:var(--acc);font-weight:700;margin-left:6px}
</style>
</head>
<body>
<div id="home">
  <div class="hero"><div class="crown">♞&#xFE0E;</div><h1>Schach</h1><p>Spiele zu zweit oder gegen den Computer.</p></div>
  <button class="t big" id="two">Zu zweit spielen</button>
  <h2>Gegen den Computer</h2>
  <div class="seg" id="colors"><button data-c="w" class="on">Weiß</button><button data-c="r">Zufall</button><button data-c="b">Schwarz</button></div>
  <div class="bots" id="bots"></div>
</div>
<div id="game" hidden>
<h1 id="ttl">Schach für zwei</h1>
<p id="status"></p>
<div class="mom"><div class="mbar"><div id="mw"></div></div><div class="mrow"><span>Momentum: <b id="mt"></b></span><span id="mm"></span></div></div>
<div class="wrap">
  <div id="board" role="grid" aria-label="Schachbrett"></div>
  <div class="side">
    <div class="card"><h2>Weiß hat geschlagen<span class="ld" id="lw"></span></h2><div class="cp" id="cw"></div></div>
    <div class="card"><h2>Schwarz hat geschlagen<span class="ld" id="lb"></span></h2><div class="cp" id="cb"></div></div>
    <div class="card"><h2>Züge</h2><ol id="log"></ol></div>
    <div class="btns">
      <button class="t" id="undo">Zug zurück</button>
      <button class="t" id="flip">Automatisch drehen: an</button>
      <button class="t" id="new">Neues Spiel</button>
      <button class="t" id="menu">Menü</button>
    </div>
  </div>
</div>
</div>
<div id="promo"><div><p>Wähle die neue Figur</p><span id="pc"></span></div></div>
<script>
const $=s=>document.querySelector(s);
const GL={K:'♚\uFE0E',Q:'♛\uFE0E',R:'♜\uFE0E',B:'♝\uFE0E',N:'♞\uFE0E',P:'♟\uFE0E'};
const DIRS={N:[[1,2],[2,1],[-1,2],[-2,1],[1,-2],[2,-1],[-1,-2],[-2,-1]],B:[[1,1],[1,-1],[-1,1],[-1,-1]],R:[[1,0],[-1,0],[0,1],[0,-1]]};
DIRS.Q=DIRS.B.concat(DIRS.R);DIRS.K=DIRS.Q;
const ok=(r,c)=>r>=0&&r<8&&c>=0&&c<8;
const sqName=i=>'abcdefgh'[i&7]+(8-(i>>3));
const other=c=>c=='w'?'b':'w';

function init(){
  const b=Array(64).fill(null),back='RNBQKBNR';
  for(let c=0;c<8;c++){b[c]='b'+back[c];b[8+c]='bP';b[48+c]='wP';b[56+c]='w'+back[c];}
  return{s:{b,turn:'w',cas:{wK:1,wQ:1,bK:1,bQ:1},ep:-1},last:null,log:[],caps:{w:[],b:[]}};
}
function attacked(b,sq,by){
  const r=sq>>3,c=sq&7,pr=by=='w'?r+1:r-1;
  for(const dc of[-1,1])if(ok(pr,c+dc)&&b[pr*8+c+dc]==by+'P')return true;
  for(const t of['N','K'])for(const[dr,dc]of DIRS[t])if(ok(r+dr,c+dc)&&b[(r+dr)*8+c+dc]==by+t)return true;
  for(const t of['B','R'])for(const[dr,dc]of DIRS[t]){
    let rr=r+dr,cc=c+dc;
    while(ok(rr,cc)){const p=b[rr*8+cc];if(p){if(p[0]==by&&(p[1]==t||p[1]=='Q'))return true;break;}rr+=dr;cc+=dc;}
  }
  return false;
}
function inCheck(s,col){return attacked(s.b,s.b.indexOf(col+'K'),other(col));}
function pseudo(s,i){
  const b=s.b,p=b[i],col=p[0],t=p[1],r=i>>3,c=i&7,opp=other(col),out=[];
  const add=(to,x)=>out.push(Object.assign({from:i,to},x));
  if(t=='P'){
    const d=col=='w'?-1:1,st=col=='w'?6:1,pr=col=='w'?0:7,f=i+d*8;
    const push=to=>add(to,(to>>3)==pr?{promo:1}:{});
    if(!b[f]){push(f);if(r==st&&!b[f+d*8])add(f+d*8,{dbl:1});}
    for(const dc of[-1,1]){
      if(!ok(r,c+dc))continue;
      const to=f+dc;
      if(b[to]&&b[to][0]==opp)push(to);else if(to==s.ep)add(to,{ep:1});
    }
  }else if(t=='N'||t=='K'){
    for(const[dr,dc]of DIRS[t])if(ok(r+dr,c+dc)){const to=(r+dr)*8+c+dc;if(!b[to]||b[to][0]==opp)add(to,{});}
    if(t=='K'&&i==(col=='w'?60:4)&&!attacked(b,i,opp)){
      if(s.cas[col+'K']&&!b[i+1]&&!b[i+2]&&b[i+3]==col+'R'&&!attacked(b,i+1,opp)&&!attacked(b,i+2,opp))add(i+2,{castle:'K'});
      if(s.cas[col+'Q']&&!b[i-1]&&!b[i-2]&&!b[i-3]&&b[i-4]==col+'R'&&!attacked(b,i-1,opp)&&!attacked(b,i-2,opp))add(i-2,{castle:'Q'});
    }
  }else{
    for(const[dr,dc]of DIRS[t]){
      let rr=r+dr,cc=c+dc;
      while(ok(rr,cc)){const to=rr*8+cc;if(b[to]){if(b[to][0]==opp)add(to,{});break;}add(to,{});rr+=dr;cc+=dc;}
    }
  }
  return out;
}
function apply(s,m,pp){
  const b=s.b.slice(),p=b[m.from],col=p[0],cas=Object.assign({},s.cas);
  let cap=b[m.to],ep=-1;
  b[m.to]=m.promo?col+(pp||'Q'):p;b[m.from]=null;
  if(m.ep){const q=m.to+(col=='w'?8:-8);cap=b[q];b[q]=null;}
  if(m.castle=='K'){b[m.to-1]=b[m.to+1];b[m.to+1]=null;}
  if(m.castle=='Q'){b[m.to+1]=b[m.to-2];b[m.to-2]=null;}
  if(m.dbl)ep=(m.from+m.to)/2;
  if(p[1]=='K'){cas[col+'K']=0;cas[col+'Q']=0;}
  for(const[sq,k]of[[63,'wK'],[56,'wQ'],[7,'bK'],[0,'bQ']])if(m.from==sq||m.to==sq)cas[k]=0;
  return{b,turn:other(col),cas,ep,cap};
}
function legal(s,i){
  const col=s.b[i][0];
  return pseudo(s,i).filter(m=>{const n=apply(s,m);return !attacked(n.b,n.b.indexOf(col+'K'),other(col));});
}
function allLegal(s){
  let n=0;
  for(let i=0;i<64;i++)if(s.b[i]&&s.b[i][0]==s.turn)n+=legal(s,i).length;
  return n;
}

let G=init(),hist=[],sel=null,targets=[],auto=true,pending=null,bot=null,human='w',thinking=false,gid=0,pcol='w';

function play(m,pp){
  const s=G.s,p=s.b[m.from],col=p[0];
  const n=apply(s,m,pp);
  const caps={w:G.caps.w.slice(),b:G.caps.b.slice()};
  if(n.cap)caps[col].push(n.cap);
  let note=m.castle=='K'?'O-O':m.castle=='Q'?'O-O-O':GL[p[1]]+sqName(m.from)+(n.cap?'×':'–')+sqName(m.to)+(m.promo?'='+GL[pp||'Q']:'');
  const ns={b:n.b,turn:n.turn,cas:n.cas,ep:n.ep};
  const chk=inCheck(ns,ns.turn);
  if(chk)note+=allLegal(ns)?'+':'#';
  hist.push(G);
  G={s:ns,last:[m.from,m.to],log:G.log.concat(note),caps};
  sel=null;targets=[];render();setTimeout(botMove,50);
}
function click(i){
  if(pending||thinking||(bot&&G.s.turn!=human))return;
  const s=G.s;
  if(!allLegal(s))return;
  const ms=targets.filter(m=>m.to==i);
  if(sel!=null&&ms.length){
    if(ms[0].promo){pending=ms[0];showPromo(s.turn);}else play(ms[0]);
    return;
  }
  const p=s.b[i];
  if(p&&p[0]==s.turn&&i!=sel){sel=i;targets=legal(s,i);}else{sel=null;targets=[];}
  render();
}
function showPromo(col){
  $('#pc').innerHTML=['Q','R','B','N'].map(t=>`<button class="${col}" data-t="${t}">${GL[t]}</button>`).join('');
  $('#promo').classList.add('on');
}
$('#pc').addEventListener('click',e=>{
  const b=e.target.closest('button');if(!b)return;
  const m=pending;pending=null;$('#promo').classList.remove('on');play(m,b.dataset.t);
});
function render(){
  const s=G.s,bd=$('#board'),flip=bot?human=='b':auto&&s.turn=='b';
  $('#flip').textContent='Automatisch drehen: '+(auto?'an':'aus');
  const ck=inCheck(s,s.turn)?s.b.indexOf(s.turn+'K'):-1;
  let h='';
  for(let vr=0;vr<8;vr++)for(let vc=0;vc<8;vc++){
    const i=flip?63-(vr*8+vc):vr*8+vc,p=s.b[i];
    const cls=['sq',((i>>3)+(i&7))%2?'d':'l'];
    if(i==sel)cls.push('sel');
    if(G.last&&(i==G.last[0]||i==G.last[1]))cls.push('last');
    if(i==ck)cls.push('chk');
    if(targets.some(m=>m.to==i))cls.push(p?'cap':'tgt');
    h+=`<button class="${cls.join(' ')}" data-i="${i}" aria-label="${sqName(i)}">`+
      (vc==0?`<i class="rk">${8-(i>>3)}</i>`:'')+(vr==7?`<i class="fl">${'abcdefgh'[i&7]}</i>`:'')+
      (p?`<b class="${p[0]}">${GL[p[1]]}</b>`:'')+`</button>`;
  }
  bd.innerHTML=h;
  const name=bot&&s.turn!=human?bot.name:(s.turn=='w'?'Weiß':'Schwarz'),moves=allLegal(s),chk=ck>=0;
  const st=$('#status');
  if(!moves){
    st.className='alert';
    st.textContent=chk?`Schachmatt – ${s.turn=='w'?'Schwarz':'Weiß'} gewinnt`:'Patt – Unentschieden';
  }else{
    st.className=chk?'alert':'';
    st.textContent=(bot&&s.turn==human?'Du bist':name+' ist')+' am Zug'+(chk?' – Schach!':'');
    if(thinking)st.textContent=bot.name+' denkt nach …';
  }
  for(const c of['w','b'])$('#c'+c).innerHTML=G.caps[c].map(p=>`<span class="${p[0]}">${GL[p[1]]}</span>`).join('')||'–';
  const PV={P:1,N:3,B:3,R:5,Q:9};let mat=0;
  for(const p of s.b)if(p&&p[1]!='K')mat+=(p[0]=='w'?1:-1)*PV[p[1]];
  $('#lw').textContent=mat>0?'+'+mat:'';$('#lb').textContent=mat<0?'+'+(-mat):'';
  $('#mm').textContent='Material: '+(mat==0?'gleich':(mat>0?'Weiß':'Schwarz')+' +'+Math.abs(mat)+' Punkte');
  let mv=evalS(s,'bal')*(s.turn=='w'?1:-1);
  if(!moves)mv=chk?(s.turn=='w'?-1e4:1e4):0;
  $('#mw').style.width=(50+50*Math.tanh(mv/500))+'%';
  $('#mt').textContent=Math.abs(mv)>5000?(mv>0?'Weiß gewinnt':'Schwarz gewinnt'):Math.abs(mv)<10?'ausgeglichen':(mv>0?'Weiß':'Schwarz')+' +'+Math.abs(mv/100).toFixed(1);
  let l='';
  for(let k=0;k<G.log.length;k+=2)l+=`<li><span>${k/2+1}.</span><span>${G.log[k]}</span><span>${G.log[k+1]||''}</span></li>`;
  $('#log').innerHTML=l;$('#log').scrollTop=1e5;
  $('#undo').disabled=!hist.length;
}
$('#board').addEventListener('click',e=>{const b=e.target.closest('.sq');if(b)click(+b.dataset.i);});
$('#undo').onclick=()=>{if(thinking||!hist.length)return;do{G=hist.pop();}while(bot&&G.s.turn!=human&&hist.length);sel=null;targets=[];render();setTimeout(botMove,50);};
$('#flip').onclick=()=>{auto=!auto;render();};
$('#new').onclick=()=>{if(!hist.length||confirm('Neues Spiel starten?'))startGame(bot);};
$('#menu').onclick=()=>{if(!hist.length||confirm('Zurück zum Hauptmenü? Die Partie geht verloren.')){gid++;thinking=false;$('#game').hidden=true;$('#home').hidden=false;}};

/* ---- Computergegner ---- */
const BOTS=[
{name:'Lena Zufall',emo:'🐣',elo:400,depth:1,noise:300,blun:.5,style:'bal',tag:'Zieht fast nach Gefühl und übersieht vieles.'},
{name:'Finn Freizeit',emo:'🎈',elo:800,depth:1,noise:120,blun:.2,style:'bal',tag:'Schlägt gern, plant aber selten voraus.'},
{name:'Mira Taktik',emo:'⚡',elo:1200,depth:2,noise:60,blun:.08,style:'aggr',tag:'Sucht jede Gabel und jeden Fesselangriff.'},
{name:'Omar Mauer',emo:'🧱',elo:1600,depth:2,noise:25,blun:.03,style:'solid',tag:'Rochiert früh, sehr geduldig und schwer zu knacken.'},
{name:'Viktor Angriff',emo:'🔥',elo:2000,depth:3,noise:15,blun:0,style:'aggr',tag:'Stürmt nach vorn und geht aufs Ganze.'},
{name:'Nova Allround',emo:'🧠',elo:2400,depth:4,noise:6,blun:0,style:'bal',tag:'Ruhig, präzise und gnadenlos im Endspiel.'}
];
const VAL={P:100,N:320,B:330,R:500,Q:900,K:0};
function evalS(s,st){
  let v=0;
  for(let i=0;i<64;i++){
    const p=s.b[i];if(!p)continue;
    const c=p[0],t=p[1],r=i>>3,f=i&7,rr=c=='w'?7-r:r;
    const cen=(7-Math.abs(r-3.5)-Math.abs(f-3.5))/7;
    let x=VAL[t];
    if(t=='P')x+=rr*(st=='aggr'?10:7)+8*cen;
    else if(t=='N'||t=='B')x+=26*cen+(st=='aggr'&&rr>=4?12:0);
    else if(t=='Q')x+=6*cen+(st=='aggr'&&rr>=4?12:0);
    else if(t=='R')x+=(st=='aggr'&&rr>=4?12:0);
    else if(t=='K')x+=(rr==0?15:-20*rr)+(rr==0&&(f<3||f>5)?(st=='solid'?40:20):0);
    v+=c=='w'?x:-x;
  }
  return s.turn=='w'?v:-v;
}
function moves(s){const L=[];for(let i=0;i<64;i++)if(s.b[i]&&s.b[i][0]==s.turn)for(const m of legal(s,i))L.push(m);return L;}
function ord(L,s){const sc=m=>(s.b[m.to]?VAL[s.b[m.to][1]]*10-VAL[s.b[m.from][1]]:0)+(m.promo?800:0);L.sort((x,y)=>sc(y)-sc(x));}
let DL=0,abort=false;
function search(s,d,a,b,ply,st){
  if(Date.now()>DL){abort=true;return 0;}
  if(d==0)return evalS(s,st);
  const L=moves(s);
  if(!L.length)return inCheck(s,s.turn)?-90000+ply:0;
  ord(L,s);
  let best=-1e9;
  for(const m of L){
    const n=apply(s,m),ns={b:n.b,turn:n.turn,cas:n.cas,ep:n.ep};
    const v=-search(ns,d-1,-b,-a,ply+1,st);
    if(abort)return 0;
    if(v>best)best=v;
    if(best>a)a=best;
    if(a>=b)break;
  }
  return best;
}
function pickMove(s,bt){
  const L=moves(s);ord(L,s);
  DL=Date.now()+(bt.depth>=4?2500:1500);abort=false;
  let res=null;
  for(let d=1;d<=bt.depth;d++){
    const cur=[];let a=-1e9;
    for(const m of L){
      const n=apply(s,m),ns={b:n.b,turn:n.turn,cas:n.cas,ep:n.ep};
      const v=-search(ns,d-1,-1e9,bt.noise?1e9:-a,1,bt.style);
      if(abort)break;
      cur.push({m,v});if(v>a)a=v;
    }
    if(abort)break;
    res=cur;
  }
  if(!res)return{m:L[Math.floor(Math.random()*L.length)]};
  for(const r of res)r.v+=(Math.random()-.5)*2*bt.noise;
  res.sort((x,y)=>y.v-x.v);
  return Math.random()<bt.blun?res[Math.floor(Math.random()*Math.min(4,res.length))]:res[0];
}
function botMove(){
  if(!bot||thinking||pending||G.s.turn==human||!allLegal(G.s))return;
  thinking=true;render();
  const my=gid;
  setTimeout(()=>{
    if(my!=gid)return;
    const r=pickMove(G.s,bot);
    thinking=false;
    play(r.m,'Q');
  },80);
}
function startGame(b){
  gid++;thinking=false;bot=b;
  if(b)human=pcol=='r'?(Math.random()<.5?'w':'b'):pcol;
  G=init();hist=[];sel=null;targets=[];
  $('#home').hidden=true;$('#game').hidden=false;
  $('#ttl').textContent=b?`Du gegen ${b.name} (ca. Elo ${b.elo})`:'Schach für zwei';
  $('#flip').hidden=!!b;
  render();setTimeout(botMove,300);
}
$('#bots').innerHTML=BOTS.map((b,i)=>`<button class="bot" data-i="${i}"><span class="em">${b.emo}</span><span class="nm">${b.name}</span><span class="el">ca. Elo ${b.elo}</span><span class="tg">${b.tag}</span></button>`).join('');
$('#bots').addEventListener('click',e=>{const b=e.target.closest('.bot');if(b)startGame(BOTS[+b.dataset.i]);});
$('#colors').addEventListener('click',e=>{const b=e.target.closest('button');if(!b)return;pcol=b.dataset.c;document.querySelectorAll('#colors button').forEach(x=>x.classList.toggle('on',x==b));});
$('#two').onclick=()=>startGame(null);
</script>
</body>
</html>