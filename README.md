# Muhar<!doctype html>
<html lang="tr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Muharrem İlköğretim Okulu — Heceler Oyunu</title>
<style>
:root{
  --bg1: linear-gradient(135deg,#FFDEE9 0%,#B5FFFC 100%);
  --card:#ffffffcc;
  --accent:#6b21a8;
  --green:#22c55e;
  --red:#ef4444;
}
*{box-sizing:border-box}
body{margin:0;font-family:Inter,ui-sans-serif,system-ui,-apple-system,"Segoe UI",Roboto,"Helvetica Neue",Arial;background:var(--bg1);padding:20px;color:#0f172a}
.container{max-width:1100px;margin:0 auto}
header{display:flex;align-items:center;gap:16px;margin-bottom:18px}
.brand{display:flex;gap:12px;align-items:center}
.logo{width:56px;height:56px;border-radius:12px;background:linear-gradient(135deg,#ff8a00,#e52e71);display:flex;align-items:center;justify-content:center;color:white;font-weight:800;font-size:20px}
h1{margin:0;font-size:1.3rem}
.card{background:var(--card);padding:16px;border-radius:12px;box-shadow:0 10px 30px rgba(2,6,23,0.08);transition:all 0.3s ease}
.grid{display:grid;gap:16px}
.grid-2{grid-template-columns:1fr 360px}
.controls{display:flex;gap:8px;align-items:center;margin-top:12px}
.hece-list{display:flex;flex-wrap:wrap;gap:8px;padding:10px;border-radius:10px;background:linear-gradient(180deg,#fff8 0%,#fff4 100%);min-height:58px;transition:all 0.3s ease}
.hece{padding:10px 14px;border-radius:10px;background:linear-gradient(180deg,#fff,#fafafa);box-shadow:0 6px 12px rgba(12,12,12,0.04);cursor:pointer;border:1px solid #eee;font-weight:600;transition:transform 0.2s ease, background 0.3s ease}
.hece:hover{transform:translateY(-3px)}
.target{min-height:56px;padding:10px;border-radius:10px;border:2px dashed #eee;background:#fff;transition:all 0.3s ease}
button{cursor:pointer;border:0;padding:8px 12px;border-radius:10px;background:var(--accent);color:white;font-weight:700;transition:transform 0.2s ease, background 0.3s ease}
button:hover{transform:scale(1.05)}
.btn-muted{background:#f1f5f9;color:#0f172a;border-radius:10px;padding:8px 10px}
.stat{display:flex;gap:8px;align-items:center;padding:10px;border-radius:10px;background:#fff;transition:all 0.3s ease}
.teacher-panel{margin-top:12px;border-top:1px dashed #eee;padding-top:12px}
.small{font-size:0.86rem;color:#475569}
.feedback{padding:8px;border-radius:8px;opacity:0;transition:opacity 0.6s ease, transform 0.3s ease}
.feedback.show{opacity:1;transform:scale(1.05)}
.score-change{font-weight:800;transition:transform 0.3s ease, color 0.3s ease}
.green{background:var(--green);color:white;}
.red{background:var(--red);color:white;}
@media (max-width:960px){ .grid-2{grid-template-columns:1fr} .brand h1{font-size:1rem} .logo{width:48px;height:48px}}
</style>
</head>
<body>
<div class="container">
<header>
  <div class="brand">
    <div class="logo">MIO</div>
    <div>
      <h1>Muharrem İlköğretim Okulu — Heceler Oyunu</h1>
      <div class="small">1. sınıf seviyesinde, animasyonlu ve puanlı hece alıştırmaları</div>
    </div>
  </div>
</header>

<div class="card grid" style="margin-bottom:16px">
  <div style="display:flex;gap:12px;align-items:center;flex-wrap:wrap">
    <div style="flex:1;min-width:240px">
      <label class="small">İsim</label><br/>
      <input id="nameInput" placeholder="Öğrenci veya öğretmen ismi" />
    </div>
    <div style="min-width:220px">
      <label class="small">Rol</label><br/>
      <select id="roleSelect">
        <option value="">Seçiniz</option>
        <option value="student">Öğrenci</option>
        <option value="teacher">Öğretmen</option>
      </select>
    </div>
    <div style="display:flex;gap:8px;align-items:center">
      <button id="loginBtn">Giriş Yap</button>
      <button class="btn-muted" id="guestBtn">Misafir Ol</button>
    </div>
  </div>
  <div class="small" style="margin-top:10px">Demo basit local oturum sağlar.</div>
</div>

<div id="appWrap" style="display:none" class="grid grid-2">
  <div class="card">
    <div style="display:flex;align-items:center;justify-content:space-between;gap:12px">
      <div>
        <div class="small">Hoş geldin, <span id="whoName" style="font-weight:800"></span></div>
        <div class="small">Rol: <span id="whoRole"></span></div>
      </div>
      <div style="display:flex;gap:8px;align-items:center">
        <div class="small">Puan: <strong id="score" class="score-change">0</strong></div>
        <button id="speakBtn" class="btn-muted">Söyle</button>
        <button id="logoutBtn" class="btn-muted">Çıkış</button>
      </div>
    </div>

    <hr style="margin:12px 0; border:none; height:1px; background:#f1f5f9" />

    <div>
      <div style="display:flex;align-items:center;justify-content:space-between;gap:10px">
        <div style="font-size:1.6rem;font-weight:800" id="currentWord">...</div>
        <div class="small">Kelime <span id="wordIndex">0</span> / <span id="wordCount">0</span></div>
      </div>
      <div class="small" style="margin-top:6px">Kelimeyi hecelerine ayır, doğru sırada alt kutuya ekle.</div>

      <div style="margin-top:14px;display:grid;grid-template-columns:1fr 1fr;gap:12px">
        <div>
          <div class="small">Heceler (tıkla)</div>
          <div id="source" class="hece-list" aria-live="polite"></div>
        </div>
        <div>
          <div class="small">Sıralama (tıklayarak geri alabilirsin)</div>
          <div id="target" class="target"></div>
        </div>
      </div>

      <div class="controls" style="margin-top:12px">
        <button id="checkBtn">Kontrol Et</button>
        <button id="nextBtn" class="btn-muted">Sonraki</button>
        <button id="shuffleBtn" class="btn-muted">Yeniden Karıştır</button>
        <div style="margin-left:auto;display:flex;gap:8px">
          <div class="stat"><div class="small">Deneme</div><div id="attempts" style="font-weight:800">0</div></div>
          <div class="stat"><div class="small">Doğru</div><div id="corrects" style="font-weight:800">0</div></div>
        </div>
      </div>

      <div id="feedback" class="feedback" style="margin-top:10px"></div>

    </div>
  </div>

  <aside class="card">
    <div style="display:flex;align-items:center;justify-content:space-between">
      <div style="font-weight:800">Kontroller & Öğretmen</div>
      <div class="small">Kelime kaynağı: otomatik 1000+</div>
    </div>

    <div style="margin-top:12px;display:flex;flex-direction:column;gap:8px">
      <button id="resetBtn" class="btn-muted">Sıfırla</button>
      <button id="exportBtn" class="btn-muted">JSON Dışa Aktar</button>
      <div style="display:flex;gap:8px;align-items:center">
        <input type="file" id="importFile" accept="application/json" class="file"/>
        <div class="small">JSON yükle</div>
      </div>
      <button id="toggleTeacher" class="btn-muted" style="display:none">Öğretmen Paneli</button>
    </div>

    <div id="teacherPanel" class="teacher-panel" style="display:none">
      <div style="font-weight:700;margin-bottom:8px">Öğretmen Paneli</div>
      <div class="small">Yeni kelime ekle</div>
      <div style="display:flex;gap:8px;margin-top:6px">
        <input id="newWord" placeholder="örn: kuş" />
        <button id="addWordBtn" class="btn-muted">Ekle</button>
      </div>
      <div style="margin-top:8px" class="small">Mevcut kelimeler (ilk 40):</div>
      <div id="listPreview" style="max-height:220px;overflow:auto;margin-top:8px"></div>
    </div>
  </aside>
</div>

<footer class="small card" style="margin-top:18px">Muharrem İlköğretim Okulu için animasyonlu hece oyunu demo sürümü.</footer>
</div>

<script>
// --------------------------
// 1. sınıf MEB-benzeri kelime üretimi
// --------------------------
function generateMebLikeWords(minCount=1000){
  const seed = ["ağaç","araba","arı","aslan","ay","balık","bardak","bebek","beyaz","boya","buz","çanta","çay","çocuk","damla","deniz","diş","doktor","domates","durak","el","elma","ev","fener","fırın","fincan","göz","güneş","gitar","göl","gün","hava","hayvan","kedi","köpek","kale","kalem","kapı","kar","kart","kasa","kuş","limon","masa","maymun","mavi","mektup","mendil","merdiven","meyve","muz","neden","nota","okul","öğrenci","oyun","oyuncak","palto","papatya","patates","pencere","portakal","pul","radyo","raf","resim","robot","roket","saat","sandalye","sarı","sebze","ses","simit","sinek","sınıf","sokak","somun","süt","şapka","şehir","şemsiye","şeker","şarkı","tahta","takvim","tatil","tatlı","tavşan","telefon","tren","top","torba","uçak","ucuz","ulaşım","uyku","üzüm","vazo","yatak","yaz","yazı","yıl","yüz","yüzük","zaman","zanaat","zebra","zekâ","zeytin"];
  const extras = ["açmak","anne","armut","bahçe","bal","bakkal","biber","bilgi","bisiklet","bitki","boş","burun","cami","ceket","çalış","çilek","çimen","çorap","daire","deniz","domuz","dön","dost","düş","dünya","eldiven","fabrika","film","gemi","gözlük","güzel","gülmek","hayal","hediye","havaalanı","ilkokul","okumak","olmak","önemli","öğren","öğretmen","paket","palto","pazar","para","patates","peynir","resim","simit","sokak","süt","şapka","şarkı","tahta","telefon","top","uçak","ulaşım","yazı","yemek","yüz"];
  const pool = new Set(seed.concat(extras).map(s=>s.toLowerCase()));
  const syllables = new Set();
  pool.forEach(w=>{
    const vs=w.split(/(?=[aeıioöuü])/i);
    vs.forEach(s=>{if(s && s.length<=5) syllables.add(s);});
  });
  const sylArr=Array.from(syllables).filter(Boolean);
  let attempts=0;
  while(pool.size<minCount && attempts<50000){
    attempts++;
    let len=Math.random()<0.7?2:3;
    let w="";
    for(let i=0;i<len;i++){
      const s=sylArr[Math.floor(Math.random()*sylArr.length)]||"";
      w+=s;
    }
    w=w.replace(/[^a-zığüşöçİĞÜŞÖÇ]/gi,'').toLowerCase();
    if(w.length>1 && !/^\d+$/.test(w)) pool.add(w);
  }
  return Array.from(pool).slice(0, Math.max(minCount,pool.size));
}

// --------------------------
// App state & DOM
// --------------------------
let dataset=generateMebLikeWords(1100);
let index=0,score=0,attemptsCount=0,corrects=0,currentShuffled=[],targetOrder=[],currentWord="",name="",role="";

const appWrap=document.getElementById('appWrap');
const whoName=document.getElementById('whoName');
const whoRole=document.getElementById('whoRole');
const currentWordEl=document.getElementById('currentWord');
const wordIndexEl=document.getElementById('wordIndex');
const wordCountEl=document.getElementById('wordCount');
const sourceEl=document.getElementById('source');
const targetEl=document.getElementById('target');
const scoreEl=document.getElementById('score');
const attemptsEl=document.getElementById('attempts');
const correctsEl=document.getElementById('corrects');
const feedbackEl=document.getElementById('feedback');
const listPreview=document.getElementById('listPreview');

// --------------------------
// Yardımcı Fonksiyonlar
// --------------------------
function splitSyllables(word){
  const chars=Array.from(word);
  let vowelIdx=[];
  for(let i=0;i<chars.length;i++) if("aeıioöuüAEIİOÖUÜ".includes(chars[i])) vowelIdx.push(i);
  if(vowelIdx.length===0) return [word];
  let sylls=[],start=0;
  for(let vi=0;vi<vowelIdx.length;vi++){
    const vpos=vowelIdx[vi];
    let nextV=(vi+1<vowelIdx.length)?vowelIdx[vi+1]:chars.length;
    let between=chars.slice(vpos+1,nextV);
    let takeAfter=between.length<=1?0:between.length-1;
    let end=vpos+takeAfter;
    let syll=chars.slice(start,end+1).join('');
    sylls.push(syll);
    start=end+1;
  }
  if(start<chars.length) sylls[sylls.length-1]+=chars.slice(start).join('');
  return sylls;
}
function shuffle(a){for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]]} return a;}

// --------------------------
// App Fonksiyonları
// --------------------------
function openApp(){
  name=document.getElementById('nameInput').value.trim();
  role=document.getElementById('roleSelect').value;
  if(!name){alert('Lütfen isim girin.'); return;}
  if(!role){alert('Lütfen rol seçin.'); return;}
  whoName.textContent=name;
  whoRole.textContent=role==='teacher'?'Öğretmen':'Öğrenci';
  wordCountEl.textContent=dataset.length;
  wordIndexEl.textContent=index+1;
  scoreEl.textContent=score;
  attemptsEl.textContent=attemptsCount;
  correctsEl.textContent=corrects;
  appWrap.style.display='grid';
  document.getElementById('toggleTeacher').style.display=role==='teacher'?'inline-block':'none';
  renderWord();refreshListPreview();
}
function renderWord(){
  if(dataset.length===0){currentWordEl.textContent='Kelime yok'; return;}
  currentWord=dataset[index%dataset.length];
  currentWordEl.textContent=currentWord;
  wordIndexEl.textContent=index+1;
  const sylls=splitSyllables(currentWord);
  currentShuffled=shuffle(sylls.slice());
  targetOrder=[];
  renderSource();renderTarget();
  feedbackEl.classList.remove('show');
  feedbackEl.innerHTML='';
}
function renderSource(){sourceEl.innerHTML='';currentShuffled.forEach(s=>{const btn=document.createElement('button');btn.className='hece';btn.textContent=s;btn.draggable=true;btn.addEventListener('click',()=>pickSyllable(s));btn.addEventListener('dragstart',e=>e.dataTransfer.setData('text/plain',s));sourceEl.appendChild(btn);});}
function renderTarget(){targetEl.innerHTML='';targetOrder.forEach((s,i)=>{const b=document.createElement('button');b.className='hece';b.textContent=s;b.addEventListener('click',()=>{targetOrder.splice(i,1);currentShuffled.unshift(s);renderSource();renderTarget();});targetEl.appendChild(b);});}
function pickSyllable(s){const idx=currentShuffled.indexOf(s);if(idx!==-1)currentShuffled.splice(idx,1);targetOrder.push(s);renderSource();renderTarget();}
targetEl.addEventListener('dragover',e=>e.preventDefault());
targetEl.addEventListener('drop',e=>{e.preventDefault();const text=e.dataTransfer.getData('text/plain');if(!text)return;const idx=currentShuffled.indexOf(text);if(idx!==-1)currentShuffled.splice(idx,1);targetOrder.push(text);renderSource();renderTarget();});

// --------------------------
// Event Listeners
// --------------------------
document.getElementById('loginBtn').addEventListener('click',openApp);
document.getElementById('guestBtn').addEventListener('click',()=>{document.getElementById('nameInput').value='Misafir';document.getElementById('roleSelect').value='student';openApp();});
document.getElementById('logoutBtn').addEventListener('click',()=>location.reload());
document.getElementById('checkBtn').addEventListener('click',()=>{
  const correct=splitSyllables(currentWord).join('');
  const picked=targetOrder.join('');
  attemptsCount++;attemptsEl.textContent=attemptsCount;
  let scoreElAnim=scoreEl;
  feedbackEl.classList.remove('show');
  void feedbackEl.offsetWidth; // reset animation
  if(picked===correct){
    corrects++;correctsEl.textContent=corrects;
    score+=10;scoreEl.textContent=score;
    scoreElAnim.style.color='var(--green)';
    scoreElAnim.style.transform='scale(1.4)';
    setTimeout(()=>{scoreElAnim.style.transform='scale(1)';},300);
    feedbackEl.textContent='Doğru! +10 puan';
    feedbackEl.classList.add('green','show');
  } else{
    score=Math.max(0,score-3);scoreEl.textContent=score;
    scoreElAnim.style.color='var(--red)';
    scoreElAnim.style.transform='scale(1.4)';
    setTimeout(()=>{scoreElAnim.style.transform='scale(1)';},300);
    feedbackEl.textContent='Yanlış. -3 puan. Doğru: '+splitSyllables(currentWord).join(' - ');
    feedbackEl.classList.add('red','show');
  }
});
document.getElementById('nextBtn').addEventListener('click',()=>{index=(index+1)%dataset.length;renderWord();});
document.getElementById('shuffleBtn').addEventListener('click',()=>{currentShuffled=shuffle(currentShuffled);targetOrder=[];renderSource();renderTarget();});
document.getElementById('resetBtn').addEventListener('click',()=>{if(!confirm('Puan ve istatistikler sıfırlansın mı?'))return;score=0;attemptsCount=0;corrects=0;scoreEl.textContent=score;attemptsEl.textContent=attemptsCount;correctsEl.textContent=corrects;index=0;renderWord();});
document.getElementById('speakBtn').addEventListener('click',()=>{if('speechSynthesis' in window){const u=new SpeechSynthesisUtterance(currentWord);u.lang='tr-TR';speechSynthesis.speak(u);}});
document.getElementById('toggleTeacher').addEventListener('click',()=>{const t=document.getElementById('teacherPanel');t.style.display=t.style.display==='none'?'block':'none';});
document.getElementById('addWordBtn').addEventListener('click',()=>{const w=document.getElementById('newWord').value.trim().toLowerCase();if(!w) return;dataset.push(w);document.getElementById('newWord').value='';refreshListPreview();});
function refreshListPreview(){listPreview.innerHTML='';dataset.slice(0,40).forEach((w,i)=>{const div=document.createElement('div');div.textContent=(i+1)+'. '+w;listPreview.appendChild(div);});}
document.getElementById('exportBtn').addEventListener('click',()=>{const data=JSON.stringify(dataset,null,2);const blob=new Blob([data],{type:'application/json'});const url=URL.createObjectURL(blob);const a=document.createElement('a');a.href=url;a.download='hece_dataset.json';a.click();URL.revokeObjectURL(url);});
document.getElementById('importFile').addEventListener('change',e=>{const file=e.target.files[0];if(!file)return;const reader=new FileReader();reader.onload=function(ev){try{const json=JSON.parse(ev.target.result);if(Array.isArray(json))dataset=json;refreshListPreview();renderWord();alert('Dataset yüklendi!');}catch(err){alert('Geçersiz JSON.');}};reader.readAsText(file);});
</script>
</body>
</html>
rem-ilk-retim-okulu-heceler
