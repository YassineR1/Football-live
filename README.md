# Football-live
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>كرة مباشر ⚽</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;900&display=swap');
:root{--bg:#07090f;--s:#0e1420;--card:#131c2e;--b:#1a2640;--green:#00e676;--red:#ff3d57;--yellow:#ffd600;--blue:#4fc3f7;--text:#e8eef8;--muted:#4a5a7a;}
*{margin:0;padding:0;box-sizing:border-box;}
body{background:var(--bg);color:var(--text);font-family:'Cairo',sans-serif;min-height:100vh;}
.hdr{background:linear-gradient(135deg,#0a1628,#0d1f3c);border-bottom:2px solid var(--green);padding:14px 18px;display:flex;align-items:center;justify-content:space-between;}
.hdr-l{display:flex;align-items:center;gap:10px;}
.hdr h1{font-size:17px;font-weight:900;}
.hdr p{font-size:11px;color:var(--muted);}
.pill{background:#00e67622;border:1px solid var(--green);color:var(--green);font-size:10px;font-weight:700;padding:3px 10px;border-radius:20px;display:flex;align-items:center;gap:5px;}
.dot{width:6px;height:6px;background:var(--green);border-radius:50%;animation:pu 1s infinite;}
@keyframes pu{0%,100%{opacity:1}50%{opacity:.2}}
.tabs{display:flex;background:var(--s);border-bottom:1px solid var(--b);overflow-x:auto;scrollbar-width:none;}
.tabs::-webkit-scrollbar{display:none;}
.tab{flex:0 0 auto;padding:11px 14px;font-size:12px;font-weight:700;color:var(--muted);cursor:pointer;border-bottom:2px solid transparent;white-space:nowrap;transition:all .2s;}
.tab.active{color:var(--green);border-bottom-color:var(--green);}
.pg{display:none;padding:14px;max-width:860px;margin:0 auto;}
.pg.on{display:block;}
.sec-lbl{font-size:11px;color:var(--muted);font-weight:700;letter-spacing:1px;margin:12px 0 8px;text-transform:uppercase;}
.lg-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(120px,1fr));gap:8px;margin-bottom:18px;}
.lg-card{background:var(--card);border:1px solid var(--b);border-radius:12px;padding:14px 8px;text-align:center;cursor:pointer;transition:all .2s;}
.lg-card:hover{border-color:var(--green);background:#0a1e12;}
.lg-flag{font-size:22px;margin-bottom:5px;}
.lg-name{font-size:11px;font-weight:700;line-height:1.3;}
.lg-country{font-size:10px;color:var(--muted);margin-top:2px;}
.m-hdr{display:flex;align-items:center;justify-content:space-between;margin-bottom:12px;}
.m-hdr h2{font-size:15px;font-weight:900;}
.back{background:var(--card);border:1px solid var(--b);color:var(--text);border-radius:7px;padding:5px 11px;font-family:'Cairo',sans-serif;font-size:11px;cursor:pointer;}
.date-nav{display:flex;gap:6px;margin-bottom:12px;overflow-x:auto;scrollbar-width:none;}
.date-nav::-webkit-scrollbar{display:none;}
.d-btn{flex:0 0 auto;background:var(--card);border:1px solid var(--b);color:var(--muted);border-radius:8px;padding:6px 10px;font-family:'Cairo',sans-serif;font-size:10px;cursor:pointer;text-align:center;line-height:1.4;}
.d-btn.on{background:#0a1e12;border-color:var(--green);color:var(--green);}
.m-card{background:var(--card);border:1px solid var(--b);border-radius:12px;padding:13px 15px;margin-bottom:9px;cursor:pointer;transition:border-color .2s;}
.m-card:hover{border-color:var(--blue);}
.m-top{display:flex;justify-content:space-between;align-items:center;margin-bottom:9px;}
.m-round{font-size:10px;color:var(--muted);}
.badge{font-size:10px;font-weight:700;padding:2px 8px;border-radius:20px;}
.b-live{background:#00e67622;color:var(--green);border:1px solid var(--green);}
.b-fin{background:#ffffff0d;color:var(--muted);border:1px solid var(--b);}
.b-sched{background:#4fc3f722;color:var(--blue);border:1px solid var(--blue);}
.m-body{display:grid;grid-template-columns:1fr auto 1fr;align-items:center;gap:8px;}
.m-team-w{display:flex;flex-direction:column;align-items:flex-end;gap:3px;}
.m-team-w.aw{align-items:flex-start;}
.m-logo{width:22px;height:22px;object-fit:contain;}
.m-team{font-size:12px;font-weight:700;}
.m-score{background:var(--s);border:1px solid var(--b);border-radius:8px;padding:5px 12px;font-weight:900;font-size:15px;text-align:center;min-width:55px;}
.m-score.live{border-color:var(--green);color:var(--green);}
.ldr{display:none;text-align:center;padding:40px;}
.ldr.on{display:block;}
.spin{width:34px;height:34px;border:3px solid var(--b);border-top-color:var(--green);border-radius:50%;animation:sp .7s linear infinite;margin:0 auto 10px;}
@keyframes sp{to{transform:rotate(360deg)}}
.empty{text-align:center;padding:36px;color:var(--muted);font-size:13px;line-height:2;}
.retry-btn{background:var(--green);color:#000;border:none;border-radius:7px;padding:8px 16px;font-family:'Cairo',sans-serif;font-size:12px;cursor:pointer;margin-top:10px;display:inline-block;}
.a-box{background:var(--card);border:1px solid var(--b);border-radius:12px;padding:16px;margin-bottom:12px;}
.a-box h3{font-size:11px;color:var(--green);font-weight:700;margin-bottom:11px;text-transform:uppercase;letter-spacing:.5px;}
.prob-row{display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px;text-align:center;margin-bottom:11px;}
.pv{font-size:24px;font-weight:900;}
.pl{font-size:10px;color:var(--muted);}
.pbar{height:7px;border-radius:4px;overflow:hidden;display:flex;}
.ph{background:#2979ff;}.pd{background:var(--yellow);}.pa{background:var(--red);}
.tips-g{display:grid;grid-template-columns:repeat(auto-fill,minmax(100px,1fr));gap:7px;}
.tip{background:var(--s);border:1px solid var(--b);border-radius:9px;padding:10px;text-align:center;}
.ti{font-size:16px;margin-bottom:3px;}
.tl{font-size:9px;color:var(--muted);}
.tv{font-size:12px;font-weight:900;color:var(--green);}
.tc{font-size:9px;color:var(--muted);}
.two{display:grid;grid-template-columns:1fr 1fr;gap:10px;}
.form-r{display:flex;gap:4px;flex-wrap:wrap;margin:6px 0;}
.fb{width:22px;height:22px;border-radius:5px;display:flex;align-items:center;justify-content:center;font-size:9px;font-weight:900;}
.fw{background:#00e67622;color:var(--green);border:1px solid var(--green);}
.fd{background:#ffd60022;color:var(--yellow);border:1px solid var(--yellow);}
.fl{background:#ff3d5722;color:var(--red);border:1px solid var(--red);}
.h2h-r{display:grid;grid-template-columns:1fr auto 1fr;align-items:center;gap:6px;padding:5px 0;border-bottom:1px solid var(--b);font-size:10px;}
.h2h-r:last-child{border:none;}
.h2h-s{background:var(--s);border:1px solid var(--b);border-radius:5px;padding:3px 7px;font-weight:900;text-align:center;font-size:12px;}
.bar-w{margin-bottom:7px;}
.bar-hd{display:flex;justify-content:space-between;font-size:10px;margin-bottom:3px;}
.bar-bg{background:var(--b);border-radius:3px;height:4px;}
.bar-f{background:var(--green);height:4px;border-radius:3px;}
.l6r{display:flex;justify-content:space-between;align-items:center;padding:4px 0;border-bottom:1px solid var(--b);font-size:10px;}
.l6r:last-child{border:none;}
.disc{background:#130f00;border:1px solid #332800;border-radius:9px;padding:10px;font-size:10px;color:#7a6030;text-align:center;margin-top:12px;}
.stand-tbl{width:100%;border-collapse:collapse;font-size:11px;}
.stand-tbl th{color:var(--muted);font-weight:700;padding:5px 3px;border-bottom:1px solid var(--b);text-align:center;}
.stand-tbl th:nth-child(2){text-align:right;}
.stand-tbl td{padding:6px 3px;border-bottom:1px solid var(--b);text-align:center;}
.stand-tbl td:nth-child(2){text-align:right;font-weight:600;font-size:11px;}
.t-row{display:flex;align-items:center;gap:5px;}
.t-logo{width:16px;height:16px;object-fit:contain;}
.inp{background:var(--s);border:1px solid var(--b);border-radius:8px;padding:10px 12px;color:var(--text);font-family:'Cairo',sans-serif;font-size:13px;width:100%;outline:none;text-align:center;}
.inp:focus{border-color:var(--green);}
.ana-btn{width:100%;background:var(--green);color:#000;border:none;border-radius:8px;padding:12px;font-family:'Cairo',sans-serif;font-size:14px;font-weight:900;cursor:pointer;margin-top:8px;}
@media(max-width:580px){.two{grid-template-columns:1fr;}.lg-grid{grid-template-columns:repeat(3,1fr);}.m-team{font-size:10px;}}
</style>
</head>
<body>
<div class="hdr">
  <div class="hdr-l">
    <div style="font-size:26px">⚽</div>
    <div><h1>كرة مباشر</h1><p>API-Sports • بيانات حقيقية 100%</p></div>
  </div>
  <div class="pill"><span class="dot"></span>مباشر</div>
</div>
<div class="tabs">
  <div class="tab active" id="tab0">🏆 الدوريات</div>
  <div class="tab" id="tab1">📅 مباريات</div>
  <div class="tab" id="tab2">📊 ترتيب</div>
  <div class="tab" id="tab3">🔍 بحث</div>
  <div class="tab" id="tab4">🔬 تحليل</div>
</div>
<div class="pg on" id="pg-leagues">
  <br>
  <div class="sec-lbl">الدوريات الأوروبية</div>
  <div class="lg-grid" id="euro-grid"></div>
  <div class="sec-lbl">مسابقات دولية</div>
  <div class="lg-grid" id="intl-grid"></div>
  <div class="sec-lbl">دوريات أخرى</div>
  <div class="lg-grid" id="other-grid"></div>
</div>
<div class="pg" id="pg-matches">
  <div class="m-hdr">
    <h2 id="lg-title">المباريات</h2>
    <button class="back" id="back-m">← رجوع</button>
  </div>
  <div class="date-nav" id="date-nav"></div>
  <div class="ldr" id="m-ldr"><div class="spin"></div><p style="color:var(--muted);font-size:12px">جاري التحميل...</p></div>
  <div id="m-list"></div>
</div>
<div class="pg" id="pg-standings">
  <div class="m-hdr">
    <h2 id="st-title">الترتيب</h2>
    <button class="back" id="back-st">← رجوع</button>
  </div>
  <div class="ldr" id="st-ldr"><div class="spin"></div><p style="color:var(--muted);font-size:12px">جاري التحميل...</p></div>
  <div class="a-box" id="st-content"></div>
</div>
<div class="pg" id="pg-search">
  <br>
  <div class="a-box">
    <h3>🔍 بحث مباشر</h3>
    <div style="display:grid;grid-template-columns:1fr auto 1fr;gap:8px;align-items:center;margin-bottom:10px">
      <input class="inp" id="inp-h" placeholder="الفريق الأول"/>
      <div style="color:var(--muted);font-weight:900;text-align:center">VS</div>
      <input class="inp" id="inp-a" placeholder="الفريق الثاني"/>
    </div>
    <select class="inp" id="inp-lg" style="text-align:right;margin-bottom:8px">
      <option value="39">Premier League</option>
      <option value="140">La Liga</option>
      <option value="135">Serie A</option>
      <option value="78">Bundesliga</option>
      <option value="61">Ligue 1</option>
      <option value="2">Champions League</option>
      <option value="1">كأس العالم 2026</option>
      <option value="6">كأس أفريقيا</option>
      <option value="307">الدوري السعودي</option>
      <option value="253">MLS</option>
    </select>
    <button class="ana-btn" id="search-btn">⚡ حلل المباراة</button>
  </div>
</div>
<div class="pg" id="pg-analysis">
  <div class="m-hdr">
    <h2 id="ana-title">تحليل</h2>
    <button class="back" id="back-ana">← رجوع</button>
  </div>
  <div class="ldr" id="ana-ldr"><div class="spin"></div><p style="color:var(--muted);font-size:12px">جاري التحليل...</p></div>
  <div id="ana-content"></div>
</div>
<script>
var KEY="30087c7b5d35ad6231d9c21a97cf86d9";
var BASE="https://v3.football.api-sports.io/";
var SEASON=2025;
var LEAGUES=[
  {name:"Premier League",flag:"🏴󠁧󠁢󠁥󠁮󠁧󠁿",country:"إنجلترا",type:"euro",id:39},
  {name:"La Liga",flag:"🇪🇸",country:"إسبانيا",type:"euro",id:140},
  {name:"Serie A",flag:"🇮🇹",country:"إيطاليا",type:"euro",id:135},
  {name:"Bundesliga",flag:"🇩🇪",country:"ألمانيا",type:"euro",id:78},
  {name:"Ligue 1",flag:"🇫🇷",country:"فرنسا",type:"euro",id:61},
  {name:"Eredivisie",flag:"🇳🇱",country:"هولندا",type:"euro",id:88},
  {name:"Primeira Liga",flag:"🇵🇹",country:"البرتغال",type:"euro",id:94},
  {name:"Super Lig",flag:"🇹🇷",country:"تركيا",type:"euro",id:203},
  {name:"Scottish Prem",flag:"🏴󠁧󠁢󠁳󠁣󠁴󠁿",country:"اسكتلندا",type:"euro",id:179},
  {name:"Jupiler Pro",flag:"🇧🇪",country:"بلجيكا",type:"euro",id:144},
  {name:"Champions League",flag:"⭐",country:"أوروبا",type:"intl",id:2},
  {name:"Europa League",flag:"🔵",country:"أوروبا",type:"intl",id:3},
  {name:"Conference League",flag:"🟠",country:"أوروبا",type:"intl",id:848},
  {name:"كأس العالم 2026",flag:"🌍",country:"دولي",type:"intl",id:1},
  {name:"كأس أفريقيا",flag:"🌍",country:"أفريقيا",type:"intl",id:6},
  {name:"CONCACAF NL",flag:"🌎",country:"أمريكا الشمالية",type:"intl",id:29},
  {name:"MLS",flag:"🇺🇸",country:"أمريكا",type:"other",id:253},
  {name:"Brasileirao",flag:"🇧🇷",country:"البرازيل",type:"other",id:71},
  {name:"Liga MX",flag:"🇲🇽",country:"المكسيك",type:"other",id:262},
  {name:"الدوري السعودي",flag:"🇸🇦",country:"السعودية",type:"other",id:307},
  {name:"Liga Profesional",flag:"🇦🇷",country:"الأرجنتين",type:"other",id:128},
  {name:"J-League",flag:"🇯🇵",country:"اليابان",type:"other",id:98},
];
var curLeague=null,curOffset=0,curMatch=null,today=new Date();
function showPage(pg){document.querySelectorAll(".pg").forEach(function(p){p.classList.remove("on");});document.querySelectorAll(".tab").forEach(function(t){t.classList.remove("active");});document.getElementById("pg-"+pg).classList.add("on");var idx={leagues:0,matches:1,standings:2,search:3,analysis:4};if(idx[pg]!==undefined)document.querySelectorAll(".tab")[idx[pg]].classList.add("active");}
function initLeagues(){var grids={euro:"euro-grid",intl:"intl-grid",other:"other-grid"};LEAGUES.forEach(function(l){var g=document.getElementById(grids[l.type]);if(!g)return;var d=document.createElement("div");d.className="lg-card";d.innerHTML='<div class="lg-flag">'+l.flag+'</div><div class="lg-name">'+l.name+'</div><div class="lg-country">'+l.country+'</div>';d.onclick=(function(lg){return function(){pickLeague(lg);};})(l);g.appendChild(d);});}
function buildDates(){var labels=[{t:"أمس",o:-1},{t:"اليوم",o:0},{t:"غدا",o:1},{t:"بعد غدا",o:2},{t:"+3",o:3},{t:"+5",o:5},{t:"أسبوع",o:7}];var nav=document.getElementById("date-nav");nav.innerHTML="";labels.forEach(function(l,i){var d=new Date(today);d.setDate(d.getDate()+l.o);var ds=d.toLocaleDateString("ar",{day:"numeric",month:"short"});var btn=document.createElement("button");btn.className="d-btn"+(i===1?" on":"");btn.innerHTML=l.t+"<br><small>"+ds+"</small>";btn.onclick=(function(off,b){return function(){pickDate(b,off);};})(l.o,btn);nav.appendChild(btn);});}
function pickDate(btn,off){document.querySelectorAll(".d-btn").forEach(function(b){b.classList.remove("on");});btn.classList.add("on");curOffset=off;if(curLeague)loadMatches();}
function pickLeague(l){curLeague=l;document.getElementById("lg-title").textContent=l.flag+" "+l.name;document.getElementById("st-title").textContent=l.flag+" "+l.name+" — الترتيب";showPage("matches");loadMatches();}
function getDateISO(off){var d=new Date(today);d.setDate(d.getDate()+off);return d.toISOString().split("T")[0];}
async function apiFetch(endpoint){var r=await fetch(BASE+endpoint,{headers:{"x-apisports-key":KEY}});if(!r.ok)throw new Error("HTTP "+r.status);var j=await r.json();if(j.errors&&Object.keys(j.errors).length&&Object.keys(j.errors).some(function(k){return j.errors[k];}))throw new Error(JSON.stringify(j.errors));return j;}
async function loadMatches(){var ldr=document.getElementById("m-ldr");var list=document.getElementById("m-list");ldr.classList.add("on");list.innerHTML="";var date=getDateISO(curOffset);try{var data=await apiFetch("fixtures?league="+curLeague.id+"&season="+SEASON+"&date="+date);var fixtures=data.response||[];if(!fixtures.length){var data2=await apiFetch("fixtures?league="+curLeague.id+"&season="+SEASON+"&next=15");fixtures=data2.response||[];}if(!fixtures.length){list.innerHTML='<div class="empty">لا توجد مباريات 📅<br><small>جرب يوم آخر</small></div>';ldr.classList.remove("on");return;}var html="";fixtures.forEach(function(f,i){var fix=f.fixture,teams=f.teams,goals=f.goals;var status=fix.status.short;var isLive=["1H","HT","2H","ET","P","BT"].indexOf(status)!==-1;var isFin=status==="FT"||status==="AET"||status==="PEN";var timeStr=fix.date?new Date(fix.date).toLocaleTimeString("ar",{hour:"2-digit",minute:"2-digit"}):"";var scoreDisp=(isLive||isFin)?(goals.home||0)+" - "+(goals.away||0):timeStr;var badge=isLive?'<span class="badge b-live">🔴 '+(fix.status.elapsed?fix.status.elapsed+"'":"مباشر")+'</span>':isFin?'<span class="badge b-fin">انتهت</span>':'<span class="badge b-sched">'+timeStr+'</span>';var mKey="FX"+i;window[mKey]={id:fix.id,home:teams.home.name,away:teams.away.name,homeLogo:teams.home.logo,awayLogo:teams.away.logo,homeId:teams.home.id,awayId:teams.away.id,homeScore:goals.home,awayScore:goals.away,status:isFin?"finished":isLive?"live":"scheduled",elapsed:fix.status.elapsed,round:f.league.round||""};html+='<div class="m-card" onclick="openMatch(\''+mKey+'\')">';html+='<div class="m-top"><span class="m-round">'+(f.league.round||curLeague.name)+'</span>'+badge+'</div>';html+='<div class="m-body">';html+='<div class="m-team-w">';if(teams.home.logo)html+='<img class="m-logo" src="'+teams.home.logo+'" onerror="this.style.display=\'none\'">';html+='<div class="m-team">'+teams.home.name+'</div>';html+='</div>';html+='<div class="m-score'+(isLive?" live":"")+'">'+((isLive||isFin)?scoreDisp:timeStr||"⚽")+'</div>';html+='<div class="m-team-w aw">';if(teams.away.logo)html+='<img class="m-logo" src="'+teams.away.logo+'" onerror="this.style.display=\'none\'">';html+='<div class="m-team">'+teams.away.name+'</div>';html+='</div>';html+='</div></div>';});list.innerHTML=html;}catch(e){list.innerHTML='<div class="empty">❌ '+e.message+'<br><button class="retry-btn" onclick="loadMatches()">🔄 جرب مرة أخرى</button></div>';}ldr.classList.remove("on");}
async function loadStandings(){if(!curLeague){showPage("leagues");return;}showPage("standings");var ldr=document.getElementById("st-ldr");var content=document.getElementById("st-content");ldr.classList.add("on");content.innerHTML="";try{var data=await apiFetch("standings?league="+curLeague.id+"&season="+SEASON);var standings=(data.response[0]&&data.response[0].league&&data.response[0].league.standings&&data.response[0].league.standings[0])||[];if(!standings.length){content.innerHTML='<div class="empty">الترتيب غير متاح</div>';ldr.classList.remove("on");return;}var html='<table class="stand-tbl"><thead><tr><th>#</th><th>الفريق</th><th>ل</th><th>ف</th><th>ت</th><th>خ</th><th>+/-</th><th>نق</th></tr></thead><tbody>';standings.forEach(function(s){var pos=s.rank;var color=pos<=4?"#2979ff":pos<=6?"#ff9800":pos>=standings.length-2?"var(--red)":"var(--muted)";html+='<tr><td style="font-weight:900;color:'+color+'">'+pos+'</td><td><div class="t-row">';if(s.team.logo)html+='<img class="t-logo" src="'+s.team.logo+'" onerror="this.style.display=\'none\'">';html+=s.team.name+'</div></td><td>'+(s.all.played||0)+'</td><td>'+(s.all.win||0)+'</td><td>'+(s.all.draw||0)+'</td><td>'+(s.all.lose||0)+'</td><td>'+(s.goalsDiff||0)+'</td><td style="font-weight:900;color:var(--green)">'+(s.points||0)+'</td></tr>';});html+='</tbody></table>';content.innerHTML=html;}catch(e){content.innerHTML='<div class="empty">❌ '+e.message+'<br><button class="retry-btn" onclick="loadStandings()">🔄 جرب</button></div>';}ldr.classList.remove("on");}
function openMatch(key){curMatch=window[key];document.getElementById("ana-title").textContent=curMatch.home+" ضد "+curMatch.away;showPage("analysis");runAnalysis(curMatch);}
function fb(r){var c=r==="W"?"fw":r==="D"?"fd":"fl";var l=r==="W"?"ف":r==="D"?"ت":"خ";return'<div class="fb '+c+'">'+l+'</div>';}
function bar(label,val,max){var pct=Math.min(100,Math.round((val/max)*100));return'<div class="bar-w"><div class="bar-hd"><span style="color:var(--text);font-weight:600">'+label+'</span><span style="color:var(--muted)">'+val+'</span></div><div class="bar-bg"><div class="bar-f" style="width:'+pct+'%"></div></div></div>';}
async function runAnalysis(match){var ldr=document.getElementById("ana-ldr");var content=document.getElementById("ana-content");ldr.classList.add("on");content.innerHTML="";var t1=match.home,t2=match.away,isFin=match.status==="finished";try{var h2hData={response:[]},t1Stats={response:null},t2Stats={response:null},predData={response:[]};if(match.id){try{var r1=await apiFetch("fixt
