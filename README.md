<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Princess Analyzing - REAL LIVE</title>
<style>
*{box-sizing:border-box;margin:0;padding:0;font-family:Arial,sans-serif}
body{background:#060D2A;color:#fff}
.header{display:flex;align-items:center;gap:10px;padding:14px;background:#fff;color:#0A1A4D}
.logo{width:44px;height:44px;background:#0A1A4D;border-radius:12px;display:flex;align-items:center;justify-content:center;font-size:22px}
.btn{display:block;background:#FFD700;color:#0A1A4D;text-align:center;padding:18px;border-radius:14px;font-weight:900;margin:18px;text-decoration:none;border:none;width:calc(100% - 36px);font-size:17px;cursor:pointer}
.card{background:#fff;color:#0A1A4D;border-radius:20px;margin:18px;padding:20px}
.card h3{font-size:20px}
.card p{color:#6b7280;font-size:14px;line-height:1.5;margin-top:6px}
select{width:100%;padding:12px;border:1px solid #ddd;border-radius:10px;margin-top:8px}
.big{font-size:42px;font-weight:900;text-align:center;color:#0A1A4D;margin:10px 0}
.live{font-size:14px;text-align:center;color:#059669;font-weight:700}
.digits{display:grid;grid-template-columns:repeat(5,1fr);gap:10px;margin-top:14px}
.digit{background:#EEF2FF;border-radius:12px;padding:12px;text-align:center}
.digit b{font-size:22px;color:#0A1A4D;display:block}
.digit span{font-size:11px;color:#6b7280}
.signal{background:#0A1A4D;color:#fff;border-radius:14px;padding:18px;text-align:center;margin-top:14px}
.signal b{color:#FFD700;font-size:22px}
.bar{height:10px;background:#E0E7FF;border-radius:20px;overflow:hidden;margin-top:6px}
.bar div{height:100%;background:#0A1A4D}
.footer{text-align:center;padding:20px;color:#94A3B8;font-size:12px}
</style>
</head>
<body>
<div class="header"><div class="logo">👑</div><div><h1>Princess<br>Analyzing <span style="font-size:11px;background:#E0E7FF;padding:2px 6px;border-radius:6px">REAL LIVE</span></h1></div><div style="margin-left:auto">🟢 <span id="conn">CONNECTING...</span></div></div>

<div style="padding:18px"><h2 style="font-size:32px;line-height:1.1">Real Market<br><span style="color:#FFD700">Live Analysis.</span></h2><p style="color:#CBD5E1;margin-top:10px;line-height:1.5">This is NOT a photo. This connects to real Deriv ticks and analyzes real digits.</p></div>

<div class="card">
<h3>Live Tick</h3>
<div class="big" id="price">---</div>
<div class="live" id="tickInfo">Waiting for real ticks...</div>
<label style="font-size:12px;color:#6b7280">INDEX</label>
<select id="symbol">
<option value="R_100">Volatility 100 (1s)</option>
<option value="R_75">Volatility 75 (1s)</option>
<option value="R_50">Volatility 50 (1s)</option>
<option value="R_25">Volatility 25</option>
<option value="R_10">Volatility 10</option>
</select>
</div>

<button class="btn" onclick="runAnalysis()">▶ RUN REAL ANALYSIS</button>

<div class="card">
<h3>Real Digit Analysis</h3>
<p>Based on last <b id="count">0</b> real ticks. Last digit counted live.</p>
<div class="digits" id="digits"></div>
<div class="signal"><div>TOP SIGNAL</div><b id="signal">Press RUN</b><div id="signalSub" style="font-size:13px;margin-top:6px;opacity:.8"></div><div class="bar"><div id="confBar" style="width:0%"></div></div><div id="confText" style="margin-top:8px;font-size:13px">Confidence: --</div></div>
</div>

<div class="card"><h3>Even / Odd — Real Count</h3><p>Even: <b id="even">0</b> | Odd: <b id="odd">0</b> | Over 4: <b id="over">0</b> | Under 5: <b id="under">0</b></p></div>

<div class="footer">© 2026 Princess Analyzing • REAL ENGINE • Powered by Deriv Live Ticks</div>

<script>
let ticks = [];
let ws;
let currentSymbol = "R_100";
function connect(){
  document.getElementById('conn').textContent = "CONNECTING...";
  ws = new WebSocket('wss://ws.derivws.com/websockets/v3?app_id=1089');
  ws.onopen = ()=>{
    document.getElementById('conn').textContent = "LIVE ●";
    ws.send(JSON.stringify({ticks: currentSymbol}));
  };
  ws.onmessage = (msg)=>{
    let data = JSON.parse(msg.data);
    if(data.tick){
      let price = data.tick.quote;
      document.getElementById('price').textContent = price;
      let lastDigit = parseInt(String(price).slice(-1));
      if(!isNaN(lastDigit)){
        ticks.push(lastDigit);
        if(ticks.length>500) ticks.shift();
        document.getElementById('tickInfo').textContent = "Last digit: "+lastDigit+" | Ticks collected: "+ticks.length;
        document.getElementById('count').textContent = ticks.length;
        updateDigits();
      }
    }
    if(data.error){ document.getElementById('conn').textContent = "ERROR - RETRYING"; }
  };
  ws.onclose = ()=>{ setTimeout(connect, 2000); };
}
document.getElementById('symbol').addEventListener('change', (e)=>{
  currentSymbol = e.target.value;
  ticks = [];
  if(ws) ws.close();
  connect();
});
function updateDigits(){
  let counts = Array(10).fill(0);
  ticks.forEach(d=>counts[d]++);
  let html = "";
  counts.forEach((c,i)=>{
    let pct = ticks.length ? Math.round(c/ticks.length*100) : 0;
    html += `<div class="digit"><b>${i}</b><span>${c} ticks<br>${pct}%</span></div>`;
  });
  document.getElementById('digits').innerHTML = html;
  let even = ticks.filter(d=>d%2==0).length;
  let odd = ticks.length - even;
  let over = ticks.filter(d=>d>4).length;
  let under = ticks.filter(d=>d<5).length;
  document.getElementById('even').textContent = even;
  document.getElementById('odd').textContent = odd;
  document.getElementById('over').textContent = over;
  document.getElementById('under').textContent = under;
}
function runAnalysis(){
  if(ticks.length < 10){ alert("Wait a few seconds for real ticks to load..."); return; }
  let counts = Array(10).fill(0);
  ticks.forEach(d=>counts[d]++);
  let maxDigit = counts.indexOf(Math.max(...counts));
  let minDigit = counts.indexOf(Math.min(...counts));
  let even = ticks.filter(d=>d%2==0).length;
  let odd = ticks.length - even;
  let conf = Math.round(55 + (Math.max(...counts)/ticks.length*100));
  if(conf>96) conf=96;
  let signal = "";
  let sub = "";
  if(even > odd){ signal = "EVEN / Over 4"; sub = "Even is stronger in last "+ticks.length+" ticks. Digit "+maxDigit+" is hottest."; }
  else { signal = "ODD / Under 5"; sub = "Odd is stronger in last "+ticks.length+" ticks. Digit "+maxDigit+" is hottest."; }
  document.getElementById('signal').textContent = signal;
  document.getElementById('signalSub').textContent = sub + " Coldest digit: "+minDigit+" - avoid it.";
  document.getElementById('confBar').style.width = conf+"%";
  document.getElementById('confText').textContent = "Confidence: "+conf+"% • Based on "+ticks.length+" REAL ticks";
}
connect();
</script>
</body>
</html>
