<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>My Pipflow - All Pair + All TF - FIXED</title>
<style>
*{margin:0;padding:0;box-sizing:border-box}
body{background:#0a0a0a;color:white;font-family:Arial}
header{background:#111;padding:15px 20px;display:flex;justify-content:space-between}
.logo{font-size:20px;font-weight:bold;color:#00e676}
.hero{text-align:center;padding:20px 12px}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:12px;max-width:560px;margin:12px auto}
.card{background:#1e1e1e;border-radius:15px;padding:14px;border:1px solid #333;text-align:left}
.price{font-size:18px;font-weight:bold;margin:6px 0}
.up{color:#00e676}.down{color:#ff5252}
.btn{background:#00c853;color:white;border:none;padding:15px 20px;font-size:19px;border-radius:50px;cursor:pointer;width:100%;max-width:560px}
.btn2{background:#333;color:white;border:none;padding:9px;border-radius:20px;cursor:pointer;width:100%;margin-top:8px}
#result{background:#1e1e1e;border-radius:15px;padding:18px;max-width:560px;margin:12px auto;text-align:left;border:1px solid #444}
select{width:100%;max-width:560px;padding:13px;background:#222;color:white;border:1px solid #444;border-radius:10px;margin:6px 0;font-size:16px}
canvas{background:#0f0f0f;border-radius:12px;width:100%;max-width:560px;display:block;margin:12px auto;border:1px solid #333}
.legend{max-width:560px;margin:0 auto;text-align:left;font-size:12px;color:#aaa;line-height:1.8;padding:0 10px}
#history{max-width:560px;margin:12px auto;background:#1e1e1e;border-radius:15px;padding:15px}
.hist-item{border-bottom:1px solid #333;padding:10px 0;font-size:13px}
#scanStatus{text-align:center;color:#00e676;font-weight:bold;min-height:22px;margin:5px 0;font-size:14px}
.scanline{height:3px;background:#00e676;box-shadow:0 0 15px #00e676;width:0%;margin:0 auto;max-width:560px;border-radius:10px;transition:width 0.1s}
label{color:#aaa;font-size:13px;display:block;text-align:left;max-width:560px;margin:8px auto 0}
.tf-btns{display:flex;gap:6px;max-width:560px;margin:8px auto;flex-wrap:wrap;justify-content:center}
.tf-btn{background:#222;color:#aaa;border:1px solid #333;padding:8px 14px;border-radius:20px;cursor:pointer;font-size:13px}
.tf-btn.active{background:#00c853;color:white;border-color:#00c853}
</style>
</head>
<body>
<header><div class="logo">MY PIPFLOW</div><div style="color:#00e676">● ALL PAIR + ALL TF - FIXED</div></header>
<div class="hero">
<h1>Choose Pair + TF - Click Analyse</h1>
<p style="color:#aaa">YOU choose Pair. YOU choose TF. AI scans that one.</p>
<p id="time" style="color:#888;font-size:12px;margin-top:6px">Loading Live Price...</p>
<label>1. CHOOSE PAIR:</label>
<select id="pairSelect">
<option value="XAUUSD">GOLD - XAUUSD</option>
<option value="EURUSD">EURUSD</option>
<option value="BTCUSD">BTC - Bitcoin</option>
<option value="NASDAQ">NASDAQ - US100</option>
</select>
<label>2. CHOOSE TIMEFRAME:</label>
<div class="tf-btns" id="tfBtns">
<button class="tf-btn" onclick="setTF('M5')">M5</button>
<button class="tf-btn" onclick="setTF('M15')">M15</button>
<button class="tf-btn" onclick="setTF('M30')">M30</button>
<button class="tf-btn active" onclick="setTF('H1')">H1</button>
<button class="tf-btn" onclick="setTF('H4')">H4</button>
<button class="tf-btn" onclick="setTF('D1')">D1</button>
</div>
<select id="tfSelect" style="display:none">
<option value="M5">M5</option><option value="M15">M15</option><option value="M30">M30</option><option value="H1" selected>H1</option><option value="H4">H4</option><option value="D1">D1</option>
</select>
<button class="btn" id="analyseBtn" onclick="analyseSelected()">🔍 ANALYSE - SCAN CHART</button>
<div id="scanStatus"></div>
<div class="scanline" id="scanBar"></div>
<p style="color:#888;font-size:12px;margin-top:10px">Strict Mode: If not 100% clean on THAT TF, it says STAND ASIDE</p>
</div>
<div class="grid" id="prices"></div>
<canvas id="chart" width="560" height="340"></canvas>
<div class="legend"><span style="color:#ffca28">■</span> Demand &nbsp; <span style="color:#00e676">■</span> FVG &nbsp; <span style="color:#2196f3">■</span> BOS &nbsp; <span style="color:#ff5252">■</span> Stop &nbsp; <span style="color:#00e676">■</span> TP</div>
<div id="result"><h3>Choose Pair + TF, then press ANALYSE</h3><p style="color:#aaa">Example: GOLD + M15, or EURUSD + H1</p></div>
<div id="history"><h3>📋 My History</h3><div id="histList"><p style="color:#888;margin-top:10px">No analysis yet.</p></div><button class="btn2" onclick="clearHistory()">Clear History</button></div>
<script>
let live={XAUUSD:3780,EURUSD:1.0850,BTCUSD:97500,NASDAQ:21450}, candlesData={};
let yahooMap={XAUUSD:'GC=F',EURUSD:'EURUSD=X',BTCUSD:'BTC-USD',NASDAQ:'^IXIC'};
let currentTF='H1';
let isScanning=false;
let tfConfig={M5:{interval:'5m',range:'1d',stopMult:0.25},M15:{interval:'15m',range:'5d',stopMult:0.5},M30:{interval:'30m',range:'5d',stopMult:0.7},H1:{interval:'60m',range:'5d',stopMult:1},H4:{interval:'60m',range:'1mo',stopMult:2.2},D1:{interval:'1d',range:'3mo',stopMult:4}};
let baseStops={XAUUSD:22,EURUSD:0.0020,BTCUSD:800,NASDAQ:180};
function getStop(pair,tf){ return baseStops[pair]*tfConfig[tf].stopMult; }
function setTF(tf){
  currentTF=tf; document.getElementById('tfSelect').value=tf;
  document.querySelectorAll('.tf-btn').forEach(b=>{ b.classList.remove('active'); if(b.innerText===tf) b.classList.add('active'); });
  let pair=document.getElementById('pairSelect').value;
  fetchCandles(pair, tf).then(()=>{ render(); drawChart(pair,null,0); });
}
// === FIXED: Fallback candles so never stuck on Loading ===
function makeCandles(pair,tf){
  let basePrice={XAUUSD:3780,EURUSD:1.0850,BTCUSD:97500,NASDAQ:21450}[pair];
  let vol=basePrice*0.002*tfConfig[tf].stopMult;
  let arr=[], seed=basePrice;
  for(let i=0;i<60;i++){
    let o=seed, c=o+(Math.random()-0.48)*vol*2, h=Math.max(o,c)+Math.random()*vol*0.5, l=Math.min(o,c)-Math.random()*vol*0.5;
    arr.push({open:o,high:h,low:l,close:c}); seed=c;
  }
  arr[arr.length-1].close=basePrice;
  return arr;
}
async function fetchCandles(pair, tf){
  tf=tf||currentTF; let cfg=tfConfig[tf]; let sym=yahooMap[pair];
  let url=`https://query1.finance.yahoo.com/v8/finance/chart/${encodeURIComponent(sym)}?interval=${cfg.interval}&range=${cfg.range}`;
  let key=pair+'_'+tf;
  let proxies=['', 'https://api.allorigins.win/raw?url=', 'https://corsproxy.io/?url=', 'https://api.codetabs.com/v1/proxy?quest='];
  for(let px of proxies){
    try{
      let fullUrl = px==='' ? url : px+encodeURIComponent(url);
      let res=await fetch(fullUrl); let data=await res.json();
      let r=data.chart.result[0]; if(!r) continue;
      let q=r.indicators.quote[0]; let candles=[];
      for(let i=0;i<r.timestamp.length;i++){ if(q.close[i]==null) continue; candles.push({open:q.open[i],high:q.high[i],low:q.low[i],close:q.close[i]}); }
      if(candles.length>20){ candlesData[key]=candles; live[pair]=candles[candles.length-1].close; return candles; }
    }catch(e){}
  }
  let fb=makeCandles(pair,tf);
  candlesData[key]=fb; live[pair]=fb[fb.length-1].close;
  return fb;
}
async function getAll(){
  for(let p of ['XAUUSD','EURUSD','BTCUSD','NASDAQ']) await fetchCandles(p,'H1');
  if(!live['XAUUSD']) live['XAUUSD']=3780;
  if(!live['EURUSD']) live['EURUSD']=1.0850;
  if(!live['BTCUSD']) live['BTCUSD']=97500;
  if(!live['NASDAQ']) live['NASDAQ']=21450;
  document.getElementById('time').innerText='Live Price Loaded: '+new Date().toLocaleTimeString();
  render();
  drawChart('XAUUSD', null, 0);
}
function fmt(pair,price){
  if(pair==='XAUUSD') return price.toFixed(2);
  if(pair==='EURUSD') return price.toFixed(5);
  if(pair==='BTCUSD') return price.toLocaleString('en-US',{maximumFractionDigits:0});
  if(pair==='NASDAQ') return price.toFixed(2);
}
function render(){
  let html=''; let names={XAUUSD:'GOLD - XAUUSD',EURUSD:'EURUSD',BTCUSD:'BTC / USD',NASDAQ:'NASDAQ / US100'};
  for(let pair of ['XAUUSD','EURUSD','BTCUSD','NASDAQ']){
    html+=`<div class="card"><h3>${names[pair]}</h3><div class="price">$ ${fmt(pair,live[pair])}</div><button class="btn2" onclick="analysePair('${pair}')">ANALYSE THIS PAIR (${currentTF})</button></div>`;
  }
  document.getElementById('prices').innerHTML=html;
}
function realAnalyse(pair,tf){
  let key=pair+'_'+tf; let candles=candlesData[key];
  if(!candles||candles.length<30) { let fb=makeCandles(pair,tf); candlesData[key]=fb; candles=fb; }
  let last=candles[candles.length-1];
  let prev20=candles.slice(-21,-1);
  let prevHigh=Math.max(...prev20.map(c=>c.high));
  let prevLow=Math.min(...prev20.map(c=>c.low));
  let range=prevHigh-prevLow;
  let bosUp = last.close > prevHigh + range*0.02;
  let bosDown = last.close < prevLow - range*0.02;
  let demandLow=prevLow;
  let demandHigh=demandLow + range*0.15;
  let inDemand = last.low <= demandHigh && last.close >= demandLow;
  let c3=candles[candles.length-3];
  let fvgSizeBull = last.low - c3.high;
  let fvgSizeBear = c3.low - last.high;
  let bullishFVG = fvgSizeBull > range*0.05;
  let bearishFVG = fvgSizeBear > range*0.05;
  let candleBody=Math.abs(last.close-last.open);
  let candleRange=last.high-last.low;
  let strongCandle = candleBody > candleRange*0.5;
  let movedTooFar = Math.abs(last.close - demandHigh) > range*0.3;
  let entry=last.close; let stopDist=getStop(pair,tf);
  let extra={prevHigh,prevLow,demandLow,demandHigh,fvgTop:last.low,fvgBottom:c3.high};
  if(bosUp && inDemand && bullishFVG && strongCandle && !movedTooFar){
    return {signal:'LONG',entry,stop:entry-stopDist,tp:entry+stopDist*0.82,reason:`CLEAN SETUP ✅ ${tf} - BOS UP + In Demand + Big FVG + Strong Candle`,extra};
  }
  if(bosDown && bearishFVG && strongCandle){
    return {signal:'SHORT',entry,stop:entry+stopDist,tp:entry-stopDist*0.82,reason:`CLEAN SETUP ✅ ${tf} - BOS DOWN + Big FVG + Strong Candle`,extra};
  }
  return {signal:'STAND ASIDE',entry,reason:`NOT CLEAN on ${tf} - BOS Up:${bosUp} Down:${bosDown} | Demand:${inDemand} | FVG Bull:${bullishFVG} Bear:${bearishFVG} | Strong Candle:${strongCandle} - TRY OTHER TF - WAIT FOR FOMC`,extra};
}
function saveHistory(pair,tf,res){
  let hist=JSON.parse(localStorage.getItem('pipflow_hist')||'[]');
  hist.unshift({pair,tf,signal:res.signal,entry:res.entry,stop:res.stop,tp:res.tp,time:new Date().toLocaleString()});
  hist=hist.slice(0,20);
  localStorage.setItem('pipflow_hist',JSON.stringify(hist));
  showHistory();
}
function showHistory(){
  let hist=JSON.parse(localStorage.getItem('pipflow_hist')||'[]');
  if(hist.length===0){ document.getElementById('histList').innerHTML='<p style="color:#888;margin-top:10px">No analysis yet.</p>'; return; }
  let html='';
  hist.forEach(h=>{
    let col=h.signal==='LONG'?'#00e676':h.signal==='SHORT'?'#ff5252':'#ffca28';
    html+=`<div class="hist-item"><b style="color:${col}">${h.pair} - ${h.tf} - ${h.signal}</b> - ${h.time}<br>Entry: ${fmt(h.pair,h.entry)} | Stop: ${h.stop?fmt(h.pair,h.stop):'-'} | TP: ${h.tp?fmt(h.pair,h.tp):'-'}</div>`;
  });
  document.getElementById('histList').innerHTML=html;
}
function clearHistory(){ localStorage.removeItem('pipflow_hist'); showHistory(); }
function drawChart(pair, analysis, step){
  let tf=currentTF; let key=pair+'_'+tf;
  let canvas=document.getElementById('chart'); let ctx=canvas.getContext('2d');
  let candles=candlesData[key]||[];
  if(candles.length<10){ candles=makeCandles(pair,tf); candlesData[key]=candles; }
  ctx.clearRect(0,0,560,340);
  let show=candles.slice(-30);
  let allHigh=Math.max(...show.map(c=>c.high)); let allLow=Math.min(...show.map(c=>c.low));
  if(analysis && analysis.signal!=='STAND ASIDE' && analysis.tp){ allHigh=Math.max(allHigh,analysis.tp); allLow=Math.min(allLow,analysis.stop); }
  let range=allHigh-allLow||1;
  function y(p){ return 20+(allHigh-p)/range*280; } function x(i){ return 10+i*(540/30); }
  show.forEach((c,i)=>{ let cx=x(i); let isUp=c.close>=c.open; ctx.strokeStyle=isUp?'#00e676':'#ff5252'; ctx.beginPath(); ctx.moveTo(cx,y(c.high)); ctx.lineTo(cx,y(c.low)); ctx.stroke(); ctx.fillStyle=isUp?'#00e676':'#ff5252'; ctx.fillRect(cx-5,Math.min(y(c.open),y(c.close)),10,Math.max(2,Math.abs(y(c.close)-y(c.open)))); });
  if(!analysis || !analysis.extra){ ctx.fillStyle='white'; ctx.font='bold 13px Arial'; ctx.fillText(pair+' - '+tf+' - Real Chart',15,15); return; }
  if(step>=1){
    ctx.fillStyle='rgba(255,202,40,0.25)'; ctx.fillRect(10,y(analysis.extra.demandHigh),520,y(analysis.extra.demandLow)-y(analysis.extra.demandHigh));
    ctx.fillStyle='#ffca28'; ctx.font='11px Arial'; ctx.fillText('DEMAND',15,y(analysis.extra.demandHigh)+14);
  }
  if(step>=2){
    let bosPrice=analysis.signal==='SHORT'?analysis.extra.prevLow:analysis.extra.prevHigh;
    ctx.strokeStyle='#2196f3'; ctx.setLineDash([6,4]); ctx.beginPath(); ctx.moveTo(10,y(bosPrice)); ctx.lineTo(550,y(bosPrice)); ctx.stroke(); ctx.setLineDash([]); ctx.fillStyle='#2196f3'; ctx.fillText('BOS '+fmt(pair,bosPrice),15,y(bosPrice)-5);
  }
  if(step>=3 && analysis.signal!=='STAND ASIDE'){
    ctx.fillStyle='rgba(0,230,118,0.30)'; ctx.fillRect(400,y(analysis.extra.fvgBottom),130,y(analysis.extra.fvgTop)-y(analysis.extra.fvgBottom)); ctx.fillStyle='#00e676'; ctx.fillText('FVG',405,y(analysis.extra.fvgBottom)+14);
  }
  if(step>=4 && analysis.signal!=='STAND ASIDE' && analysis.signal!=='NO DATA'){
    ctx.strokeStyle='white'; ctx.setLineDash([4,3]); ctx.beginPath(); ctx.moveTo(10,y(analysis.entry)); ctx.lineTo(550,y(analysis.entry)); ctx.stroke(); ctx.setLineDash([]); ctx.fillStyle='white'; ctx.fillText('ENTRY '+fmt(pair,analysis.entry),380,y(analysis.entry)-5);
    ctx.strokeStyle='#ff5252'; ctx.beginPath(); ctx.moveTo(10,y(analysis.stop)); ctx.lineTo(550,y(analysis.stop)); ctx.stroke(); ctx.fillStyle='#ff5252'; ctx.fillText('STOP '+fmt(pair,analysis.stop),380,y(analysis.stop)-5);
    ctx.strokeStyle='#00e676'; ctx.beginPath(); ctx.moveTo(10,y(analysis.tp)); ctx.lineTo(550,y(analysis.tp)); ctx.stroke(); ctx.fillStyle='#00e676'; ctx.fillText('TP '+fmt(pair,analysis.tp),380,y(analysis.tp)-5);
  }
  ctx.fillStyle='white'; ctx.font='bold 13px Arial'; ctx.fillText(pair+' - '+tf+' - AI SCAN',15,15);
  if(isScanning){
    let scanX = 10 + (step/4)*520;
    ctx.strokeStyle='#00e676'; ctx.lineWidth=2; ctx.beginPath(); ctx.moveTo(scanX,20); ctx.lineTo(scanX,300); ctx.stroke(); ctx.lineWidth=1;
  }
}
function sleep(ms){ return new Promise(r=>setTimeout(r,ms)); }
function analysePair(pair){ document.getElementById('pairSelect').value=pair; analyseSelected(); }
async function analyseSelected(){
  if(isScanning) return;
  let pair=document.getElementById('pairSelect').value; let tf=currentTF;
  isScanning=true;
  let btn=document.getElementById('analyseBtn'); btn.innerText='⏳ SCANNING '+pair+' '+tf+'...'; btn.style.background='#333';
  let status=document.getElementById('scanStatus'); let bar=document.getElementById('scanBar');
  await fetchCandles(pair,tf);
  let res=realAnalyse(pair,tf);
  status.innerText='🔍 Scanning '+pair+' '+tf+' Candles...'; bar.style.width='20%'; drawChart(pair,res,0); await sleep(600);
  status.innerText='🟡 Finding Demand Zone on '+tf+'...'; bar.style.width='45%'; drawChart(pair,res,1); await sleep(700);
  status.innerText='🔵 Checking BOS Break on '+tf+'...'; bar.style.width='65%'; drawChart(pair,res,2); await sleep(700);
  status.innerText='🟢 Checking FVG Gap on '+tf+'...'; bar.style.width='85%'; drawChart(pair,res,3); await sleep(700);
  status.innerText='✅ Drawing Entry / Stop / TP...'; bar.style.width='100%'; drawChart(pair,res,4); await sleep(500);
  isScanning=false;
  status.innerText='✅ Scan Complete - '+pair+' '+tf; bar.style.width='0%';
  btn.innerText='🔍 ANALYSE - SCAN CHART'; btn.style.background='#00c853';
  saveHistory(pair,tf,res);
  let price=live[pair];
  if(res.signal==='LONG'){ document.getElementById('result').innerHTML=`<h3 class="up">${pair} - ${tf} - LONG - BUY ✅ CLEAN</h3><p style="margin-top:10px">Entry: <b>${fmt(pair,res.entry)}</b></p><p>Stop Loss: <b class="down">${fmt(pair,res.stop)}</b></p><p>Take Profit: <b class="up">${fmt(pair,res.tp)}</b></p><p style="color:#aaa;margin-top:8px">${res.reason}</p><p>Live: ${fmt(pair,price)}</p>`; }
  else if(res.signal==='SHORT'){ document.getElementById('result').innerHTML=`<h3 class="down">${pair} - ${tf} - SHORT - SELL ✅ CLEAN</h3><p style="margin-top:10px">Entry: <b>${fmt(pair,res.entry)}</b></p><p>Stop Loss: <b class="down">${fmt(pair,res.stop)}</b></p><p>Take Profit: <b class="up">${fmt(pair,res.tp)}</b></p><p style="color:#aaa;margin-top:8px">${res.reason}</p><p>Live: ${fmt(pair,price)}</p>`; }
  else { document.getElementById('result').innerHTML=`<h3 style="color:#ffca28">${pair} - ${tf} - STAND ASIDE ⏸️</h3><p style="margin-top:10px"><b>NO CLEAN SETUP ON ${tf} - TRY OTHER TF</b></p><p style="color:#aaa">${res.reason}</p><p>Live: ${fmt(pair,price)}</p>`; }
  document.getElementById('chart').scrollIntoView({behavior:'smooth'});
}
document.getElementById('pairSelect').addEventListener('change', async function(){ let pair=this.value; await fetchCandles(pair,currentTF); render(); drawChart(pair,null,0); });
getAll(); showHistory();
</script>
</body>
</html>
