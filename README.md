# guitar-chord-tool113117110-
<!doctype html>
<html lang="zh-Hant">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#111318">
<title>弦知 Guitar Lab｜和弦・節拍器・調音器</title>
<style>
:root{--bg:#101216;--panel:#191d24;--panel2:#202630;--line:#303844;--txt:#f4f5f7;--muted:#9da8b5;--accent:#ffb347;--green:#8de0b0;--red:#ff7474}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(ellipse at 80% -10%,#34303a 0,transparent 40%),var(--bg);color:var(--txt);font:15px/1.55 system-ui,-apple-system,"Noto Sans TC",sans-serif}
header{padding:28px max(20px,calc((100vw - 1160px)/2));border-bottom:1px solid var(--line);background:#101216dd;position:sticky;top:0;z-index:5;backdrop-filter:blur(14px)}
.brand{display:flex;align-items:center;gap:12px}.logo{width:42px;height:42px;border-radius:13px;background:var(--accent);color:#191919;display:grid;place-items:center;font-size:24px;font-weight:900}.brand h1{font-size:20px;margin:0}.brand p{margin:0;color:var(--muted);font-size:12px}
nav{display:flex;gap:8px;margin-top:18px;flex-wrap:wrap}.tab{border:1px solid var(--line);background:var(--panel);color:var(--muted);padding:9px 15px;border-radius:999px;cursor:pointer}.tab.active{background:var(--accent);color:#171717;border-color:var(--accent);font-weight:800}
main{max-width:1160px;margin:28px auto;padding:0 20px 60px}.view{display:none}.view.active{display:block}.intro{margin-bottom:20px}.intro h2{font-size:26px;margin:0 0 5px}.intro p{color:var(--muted);margin:0}
.panel{background:linear-gradient(145deg,var(--panel),#15191f);border:1px solid var(--line);border-radius:18px;padding:20px;margin-bottom:18px}.row{display:flex;gap:12px;align-items:center;flex-wrap:wrap}.field{background:#101419;border:1px solid var(--line);color:var(--txt);border-radius:10px;padding:11px 13px;font:inherit;min-width:150px}.field:focus{outline:2px solid #ffb34766;border-color:var(--accent)}button{font:inherit}.primary{background:var(--accent);border:0;color:#191919;padding:11px 17px;border-radius:10px;font-weight:800;cursor:pointer}.secondary{background:var(--panel2);border:1px solid var(--line);color:var(--txt);padding:10px 14px;border-radius:10px;cursor:pointer}.hint{color:var(--muted);font-size:13px}.chips{display:flex;flex-wrap:wrap;gap:8px;margin-top:12px}.chip{padding:7px 12px;border:1px solid var(--line);background:#11151a;border-radius:999px;cursor:pointer;color:var(--muted)}.chip:hover,.chip.selected{border-color:var(--accent);color:var(--accent)}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:14px}.chord{background:var(--panel);border:1px solid var(--line);border-radius:15px;padding:15px;cursor:pointer;transition:.15s}.chord:hover{transform:translateY(-2px);border-color:var(--accent)}.chord h3{font-size:20px;margin:0}.chord small{color:var(--muted)}.chord .meta{margin-top:8px;font-size:12px;color:var(--muted)}
.detail{display:grid;grid-template-columns:minmax(220px,300px) 1fr;gap:22px;align-items:start}.diagram{background:#11151a;border:1px solid var(--line);border-radius:15px;padding:15px;text-align:center}.diagram h3{margin:0 0 8px;font-size:28px}.diagram svg{width:100%;max-width:260px}.info h3{margin:0 0 8px}.info p{color:var(--muted)}.badge{display:inline-block;border:1px solid var(--line);border-radius:8px;padding:4px 8px;margin:3px;color:var(--accent);font-size:12px}
.metronome{display:grid;grid-template-columns:1fr 1fr;gap:18px}.big-number{font-size:64px;font-weight:900;letter-spacing:-3px;color:var(--accent);line-height:1}.bpm{display:flex;align-items:baseline;gap:8px}.beat-dots{display:flex;gap:12px;justify-content:center;margin:22px 0}.dot{width:18px;height:18px;border-radius:50%;background:#3b424d}.dot.on{background:var(--accent);box-shadow:0 0 18px #ffb34788;transform:scale(1.25)}input[type=range]{width:100%;accent-color:var(--accent)}.beat-presets{display:flex;gap:8px;flex-wrap:wrap;margin-top:10px}
.tuner-wrap{text-align:center}.needle{height:150px;position:relative;max-width:500px;margin:10px auto 0;border-bottom:2px solid var(--line);overflow:hidden}.needle:before{content:"";position:absolute;bottom:0;left:50%;height:125px;width:2px;background:var(--accent);transform-origin:bottom;transform:rotate(var(--angle,0deg));transition:transform .12s}.needle:after{content:"";position:absolute;bottom:-7px;left:calc(50% - 7px);width:14px;height:14px;border-radius:50%;background:var(--accent)}.scale{display:flex;justify-content:space-between;max-width:500px;margin:auto;color:var(--muted);font-size:12px}.note{font-size:74px;font-weight:900;color:var(--accent);line-height:1.2}.freq{font-size:18px;color:var(--muted)}.status{margin-top:8px;font-weight:700}.string-buttons{display:flex;gap:8px;justify-content:center;flex-wrap:wrap;margin:15px 0}.string-buttons button{min-width:45px}.footer{text-align:center;color:#75808c;font-size:12px;padding:25px}
@media(max-width:700px){header{position:static}.detail,.metronome{grid-template-columns:1fr}.intro h2{font-size:22px}.panel{padding:15px}.big-number{font-size:54px}}
</style></head>
<body>
<header><div class="brand"><div class="logo">弦</div><div><h1>弦知 Guitar Lab</h1><p>CHORD FINDER · METRONOME · TUNER</p></div></div>
<nav><button class="tab active" data-view="chords">🎸 和弦查詢</button><button class="tab" data-view="metronome">🥁 節拍器</button><button class="tab" data-view="tuner">🎛️ 調音器</button></nav></header>
<main>
<section class="view active" id="chords">
<div class="intro"><h2>吉他和弦查詢器</h2><p>輸入和弦根音或和弦名稱，探索同系列和弦、指法與音程組成。</p></div>
<div class="panel"><div class="row"><label for="root">根音</label><select class="field" id="root"></select><label for="query">搜尋和弦</label><input class="field" id="query" placeholder="例如 C、Cmaj7、Cm、C系列"><button class="primary" id="search">查詢和弦</button></div><div class="chips" id="roots"></div><p class="hint">選擇 C 會列出 C、Cm、C7、Cmaj7、Csus4、Cadd9 等 C 系列和弦。可用升降記號，例如 F#、Bb。</p></div>
<div id="results" class="grid"></div>
<div class="panel" id="detailPanel" style="display:none;margin-top:18px"><div class="detail" id="detail"></div></div>
</section>
<section class="view" id="metronome">
<div class="intro"><h2>節拍器 Metronome</h2><p>設定速度、拍號與節奏型態，練習穩定拍點。</p></div>
<div class="metronome">
<div class="panel"><div class="hint">目前速度</div><div class="bpm"><span class="big-number" id="bpmValue">90</span><span>BPM</span></div><input type="range" min="30" max="240" value="90" id="bpm"><div class="row" style="justify-content:space-between"><button class="secondary" id="minus">− 1</button><button class="secondary" id="plus">＋ 1</button></div><div style="margin-top:18px"><label>拍號</label><select class="field" id="meter"><option value="4">4/4</option><option value="3">3/4</option><option value="2">2/4</option><option value="6">6/8</option><option value="5">5/4</option><option value="7">7/8</option></select></div><div style="margin-top:15px"><label>節奏型態</label><select class="field" id="pattern"><option value="quarter">四分音符</option><option value="eighth">八分音符</option><option value="triplet">三連音</option><option value="sixteenth">十六分音符</option><option value="swing">Swing 搖擺</option></select></div><div class="beat-presets"><button class="chip" data-bpm="60">慢板 60</button><button class="chip" data-bpm="80">中慢 80</button><button class="chip" data-bpm="100">中板 100</button><button class="chip" data-bpm="120">快板 120</button><button class="chip" data-bpm="160">高速 160</button></div></div>
<div class="panel" style="text-align:center"><div class="hint">節拍視覺提示</div><div class="beat-dots" id="dots"></div><div class="big-number" id="beatCount">—</div><div class="hint" id="beatLabel">準備開始</div><button class="primary" id="metroToggle" style="margin-top:20px;width:100%">▶ 開始節拍</button><p class="hint">建議使用耳機或喇叭；首次播放需由你點擊開始。</p></div>
</div></section>
<section class="view" id="tuner">
<div class="intro"><h2>吉他調音器 Tuner</h2><p>使用裝置麥克風即時辨識音高。請允許瀏覽器使用麥克風，建議在 HTTPS 網站或 localhost 開啟。</p></div>
<div class="panel tuner-wrap"><div class="row" style="justify-content:center"><button class="primary" id="tunerStart">🎙 開啟麥克風調音</button><button class="secondary" id="tunerStop" disabled>停止</button></div><div class="note" id="noteName">—</div><div class="freq" id="frequency">等待音訊輸入</div><div class="needle" id="needle"></div><div class="scale"><span>♭ 偏低</span><span>準確</span><span>偏高 ♯</span></div><div class="status" id="tuneStatus">尚未啟動</div><div class="string-buttons"><button class="secondary" data-string="E2">6弦 E</button><button class="secondary" data-string="A2">5弦 A</button><button class="secondary" data-string="D3">4弦 D</button><button class="secondary" data-string="G3">3弦 G</button><button class="secondary" data-string="B3">2弦 B</button><button class="secondary" data-string="E4">1弦 E</button></div><p class="hint" id="targetHint">標準調弦：E2 · A2 · D3 · G3 · B3 · E4</p></div>
</section>
</main><div class="footer">弦知 Guitar Lab · 和弦資料為常見吉他指法參考，調音結果會受環境噪音與麥克風影響。</div>
<script>
const roots=['C','C#','D','Eb','E','F','F#','G','Ab','A','Bb','B'];
const types=[
['','大三和弦','1 3 5','x32010',[null,3,2,0,1,0]],['m','小三和弦','1 ♭3 5','x31000',[null,3,1,0,0,0]],
['7','屬七和弦','1 3 5 ♭7','x32310',[null,3,2,3,1,0]],['maj7','大七和弦','1 3 5 7','x32000',[null,3,2,0,0,0]],
['m7','小七和弦','1 ♭3 5 ♭7','x31310',[null,3,1,3,1,0]],['m7b5','半減七和弦','1 ♭3 ♭5 ♭7','x0101x',[null,0,1,0,1,null]],
['dim','減三和弦','1 ♭3 ♭5','xx1212',[null,null,1,2,1,2]],['aug','增三和弦','1 3 ♯5','x3211x',[null,3,2,1,1,null]],
['sus2','掛留二和弦','1 2 5','x30010',[null,3,0,0,1,0]],['sus4','掛留四和弦','1 4 5','x33011',[null,3,3,0,1,1]],
['add9','加九和弦','1 3 5 9','x32030',[null,3,2,0,3,0]],['6','六和弦','1 3 5 6','x32210',[null,3,2,2,1,0]],
['m6','小六和弦','1 ♭3 5 6','x31210',[null,3,1,2,1,0]],['9','九和弦','1 3 5 ♭7 9','x32320',[null,3,2,3,2,0]],
['maj9','大九和弦','1 3 5 7 9','x32430',[null,3,2,4,3,0]],['m9','小九和弦','1 ♭3 5 ♭7 9','x31333',[null,3,1,3,3,3]],
['11','十一和弦','1 3 5 ♭7 9 11','x33333',[null,3,3,3,3,3]],['13','十三和弦','1 3 5 ♭7 9 13','x32335',[null,3,2,3,3,5]],
['7sus4','七掛留四','1 4 5 ♭7','x33310',[null,3,3,3,1,0]],['5','強力和弦','1 5','x355xx',[null,3,5,5,null,null]]
];
const enh={'C#':'Db','D#':'Eb','F#':'Gb','G#':'Ab','A#':'Bb'};
const $=id=>document.getElementById(id);
function rootIndex(r){return roots.indexOf(r)}
function chordData(root,t){let i=rootIndex(root);return {name:root+(t[0]||''),root,type:t[0],desc:t[1],interval:t[2],shape:t[3],fingers:t[4],brand:'—'} }
const all=[];roots.forEach(r=>types.forEach(t=>all.push(chordData(r,t))));
$('root').innerHTML=roots.map(r=>`<option>${r}</option>`).join('');
$('roots').innerHTML=roots.map(r=>`<button class="chip ${r==='C'?'selected':''}" data-root="${r}">${r}</button>`).join('');
function renderChords(list){$('results').innerHTML=list.map((c,i)=>`<article class="chord" data-name="${c.name}"><h3>${c.name}</h3><small>${c.desc}</small><div class="meta">音程：${c.interval}　·　指法：${c.shape}</div></article>`).join('')||'<p class="hint">找不到符合條件的和弦，試試其他根音或名稱。</p>';document.querySelectorAll('.chord').forEach(el=>el.onclick=()=>showDetail(all.find(c=>c.name===el.dataset.name)))}
function search(){let q=$('query').value.trim();let root=$('root').value;let list;if(!q)list=all.filter(c=>c.root===root);else{let normalized=q.replace(/系列|和弦/g,'').trim();let exact=all.filter(c=>c.name.toLowerCase()===normalized.toLowerCase());list=exact.length?exact:all.filter(c=>c.name.toLowerCase().startsWith(normalized.toLowerCase())||c.name.toLowerCase().includes(normalized.toLowerCase()));if(!list.length&&roots.includes(normalized))list=all.filter(c=>c.root===normalized)}renderChords(list);$('detailPanel').style.display='none'}
$('search').onclick=search;$('query').addEventListener('keydown',e=>{if(e.key==='Enter')search()});$('root').onchange=()=>{$('query').value='';document.querySelectorAll('[data-root]').forEach(b=>b.classList.toggle('selected',b.dataset.root===$('root').value));search()};
document.querySelectorAll('[data-root]').forEach(b=>b.onclick=()=>{$('root').value=b.dataset.root;$('query').value='';document.querySelectorAll('[data-root]').forEach(x=>x.classList.toggle('selected',x===b));search()});
function diagram(c){let frets=c.fingers.filter(v=>v!==null),min=Math.max(0,Math.min(...frets)-1),base=min>0?min:0;let y0=45;let lines='';for(let s=0;s<6;s++){let x=24+s*34;lines+=`<line x1="${x}" y1="${y0}" x2="${x}" y2="${y0+150}" stroke="#8994a2" stroke-width="${s===0?3:1.5}"/>`;let v=c.fingers[s];lines+=`<text x="${x}" y="30" fill="#ffb347" text-anchor="middle" font-size="13">${v===null?'×':v===0?'○':''}</text>`;if(v!==null&&v>0){let y=y0+(v-base-.5)*30;lines+=`<circle cx="${x}" cy="${y}" r="9" fill="#ffb347"/><text x="${x}" y="${y+4}" fill="#171717" text-anchor="middle" font-size="10" font-weight="bold">●</text>`}}for(let f=0;f<=4;f++){let y=y0+f*30;lines+=`<line x1="24" y1="${y}" x2="194" y2="${y}" stroke="#8994a2" stroke-width="${f===0?3:1.5}"/>`}return `<svg viewBox="0 0 220 215" role="img" aria-label="${c.name} 吉他指法圖">${lines}<text x="109" y="210" fill="#9da8b5" text-anchor="middle" font-size="11">${base?`從第 ${base+1} 格開始`:'開放和弦示意'}</text></svg>`}
function showDetail(c){if(!c)return;$('detailPanel').style.display='block';$('detail').innerHTML=`<div class="diagram"><h3>${c.name}</h3>${diagram(c)}<div class="hint">六弦由左至右：低音 E → 高音 e</div></div><div class="info"><h3>${c.name}｜${c.desc}</h3><p>這個和弦由根音與指定音程組成，可用於伴奏、編曲與和聲練習。</p><span class="badge">根音 ${c.root}</span><span class="badge">音程 ${c.interval}</span><span class="badge">指法 ${c.shape}</span><h3 style="margin-top:20px">練習提示</h3><p>先逐弦確認每個音都能清楚發聲，再放慢速度練習換和弦。圖示為入門參考按法，部分延伸和弦可使用其他把位或封閉和弦指型。</p><button class="secondary" onclick="window.scrollTo({top:document.getElementById('detailPanel').offsetTop-20,behavior:'smooth'})">已選擇 ${c.name}</button></div>`}
search();

// Navigation
document.querySelectorAll('.tab').forEach(b=>b.onclick=()=>{document.querySelectorAll('.tab').forEach(x=>x.classList.toggle('active',x===b));document.querySelectorAll('.view').forEach(v=>v.classList.toggle('active',v.id===b.dataset.view))});

// Metronome: Web Audio oscillator scheduled with a look-ahead timer.
let audioCtx=null,metroTimer=null,nextTime=0,beat=0,sub=0,metroOn=false;
function updateBpm(){ $('bpmValue').textContent=$('bpm').value }
$('bpm').oninput=updateBpm;$('minus').onclick=()=>{$('bpm').value=Math.max(30,+$('bpm').value-1);updateBpm()};$('plus').onclick=()=>{$('bpm').value=Math.min(240,+$('bpm').value+1);updateBpm()};
document.querySelectorAll('[data-bpm]').forEach(b=>b.onclick=()=>{$('bpm').value=b.dataset.bpm;updateBpm()});
function drawDots(){let n=+$('meter').value;$('dots').innerHTML=Array.from({length:n},(_,i)=>`<span class="dot" id="dot${i}"></span>`).join('')}
$('meter').onchange=drawDots;drawDots();
function clickSound(time,strong){let osc=audioCtx.createOscillator(),gain=audioCtx.createGain();osc.type='sine';osc.frequency.setValueAtTime(strong?1350:850,time);gain.gain.setValueAtTime(.0001,time);gain.gain.exponentialRampToValueAtTime(strong?.8:.45,time+.004);gain.gain.exponentialRampToValueAtTime(.0001,time+.055);osc.connect(gain);gain.connect(audioCtx.destination);osc.start(time);osc.stop(time+.06)}
function scheduler(){while(nextTime<audioCtx.currentTime+.12){let meter=+$('meter').value,pattern=$('pattern').value,subdiv=pattern==='eighth'?2:pattern==='triplet'?3:pattern==='sixteenth'?4:pattern==='swing'?2:1;let interval=60/(+$('bpm').value)/subdiv;let strong=beat===0&&sub===0;clickSound(nextTime,strong);let b=beat,s=sub;setTimeout(()=>{if(metroOn){$('beatCount').textContent=(b+1)+(s?` · ${s+1}`:'');$('beatLabel').textContent=strong?'重拍':s?'細分拍':'拍點';document.querySelectorAll('.dot').forEach((d,i)=>d.classList.toggle('on',i===b))}},Math.max(0,(nextTime-audioCtx.currentTime)*1000));nextTime+=interval;sub++;if(sub>=subdiv){sub=0;beat=(beat+1)%meter}}}
function startMetro(){if(!audioCtx)audioCtx=new(window.AudioContext||window.webkitAudioContext)();audioCtx.resume();metroOn=true;beat=0;sub=0;nextTime=audioCtx.currentTime+.05;metroTimer=setInterval(scheduler,25);$('metroToggle').textContent='■ 停止節拍'}
function stopMetro(){metroOn=false;clearInterval(metroTimer);$('metroToggle').textContent='▶ 開始節拍';$('beatCount').textContent='—';$('beatLabel').textContent='已停止';document.querySelectorAll('.dot').forEach(d=>d.classList.remove('on'))}
$('metroToggle').onclick=()=>metroOn?stopMetro():startMetro();

// Tuner using autocorrelation pitch detection
let stream=null,tctx=null,source=null,analyser=null,raf=null,targetHz=null;
const strings={E2:82.4069,A2:110,D3:146.832,G3:195.998,B3:246.942,E4:329.628};
function autoCorrelate(buf,sr){let SIZE=buf.length,rms=0;for(let i=0;i<SIZE;i++)rms+=buf[i]*buf[i];rms=Math.sqrt(rms/SIZE);if(rms<0.012)return -1;let r1=0,r2=SIZE-1,thres=.2;for(let i=0;i<SIZE/2;i++)if(Math.abs(buf[i])<thres){r1=i;break}for(let i=1;i<SIZE/2;i++)if(Math.abs(buf[SIZE-i])<thres){r2=SIZE-i;break}buf=buf.slice(r1,r2);let c=new Array(buf.length).fill(0);for(let i=0;i<buf.length;i++)for(let j=0;j<buf.length-i;j++)c[i]+=buf[j]*buf[j+i];let d=0;while(c[d]>c[d+1])d++;let max=-1,pos=-1;for(let i=d;i<c.length;i++)if(c[i]>max){max=c[i];pos=i}let T0=pos;if(T0>0&&T0<c.length-1){let x1=c[T0-1],x2=c[T0],x3=c[T0+1];T0+=(x1-x3)/(2*(2*x2-x1-x3))}return sr/T0}
function tickTuner(){let buf=new Float32Array(analyser.fftSize);analyser.getFloatTimeDomainData(buf);let hz=autoCorrelate(buf,tctx.sampleRate);if(hz>40&&hz<1000){let midi=Math.round(69+12*Math.log2(hz/440)),noteNames=['C','C♯','D','D♯','E','F','F♯','G','G♯','A','A♯','B'],name=noteNames[(midi%12+12)%12],oct=Math.floor(midi/12)-1,cents=Math.round(1200*Math.log2(hz/(440*Math.pow(2,(midi-69)/12))));$('noteName').textContent=name+oct;$('frequency').textContent=hz.toFixed(2)+' Hz · '+(cents>0?'+':'')+cents+' cents';$('needle').style.setProperty('--angle',Math.max(-45,Math.min(45,cents*.9))+'deg');$('tuneStatus').textContent=Math.abs(cents)<=5?'✓ 音準準確':cents<0?'音太低，請稍微調緊':'音太高，請稍微放鬆';$('tuneStatus').style.color=Math.abs(cents)<=5?'var(--green)':'var(--accent)'}else{$('frequency').textContent='請撥動單一琴弦，保持安靜';$('tuneStatus').textContent='正在聆聽…'}raf=requestAnimationFrame(tickTuner)}
$('tunerStart').onclick=async()=>{try{stream=await navigator.mediaDevices.getUserMedia({audio:{echoCancellation:false,noiseSuppression:false,autoGainControl:false}});tctx=new(window.AudioContext||window.webkitAudioContext)();source=tctx.createMediaStreamSource(stream);analyser=tctx.createAnalyser();analyser.fftSize=8192;source.connect(analyser);$('tunerStart').disabled=true;$('tunerStop').disabled=false;$('tuneStatus').textContent='麥克風已啟動，請撥弦';tickTuner()}catch(e){$('tuneStatus').textContent='無法使用麥克風：請檢查權限，並使用 HTTPS 網站。'}}
function stopTuner(){if(raf)cancelAnimationFrame(raf);if(stream)stream.getTracks().forEach(t=>t.stop());if(tctx)tctx.close();stream=null;$('tunerStart').disabled=false;$('tunerStop').disabled=true;$('noteName').textContent='—';$('frequency').textContent='等待音訊輸入';$('tuneStatus').textContent='已停止'}
$('tunerStop').onclick=stopTuner;
document.querySelectorAll('[data-string]').forEach(b=>b.onclick=()=>{let s=b.dataset.string;targetHz=strings[s];$('targetHint').textContent=`目標弦：${s}（${targetHz.toFixed(2)} Hz） · 標準調弦參考`;document.querySelectorAll('[data-string]').forEach(x=>x.classList.toggle('selected',x===b));});
</script></body></html>
