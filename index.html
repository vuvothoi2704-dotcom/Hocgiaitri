<!doctype html>
<html lang="vi"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Lộ trình học tiếng Trung</title>
<meta name="claude:search" content="Lộ trình học tiếng Trung cho người Việt mới bắt đầu, từ pinyin và nét chữ đến nâng cao. Người học mở từng bài, tập viết chữ Hán trên ô kẻ đỏ và ôn lại sau 1, 3, 7, 14, 30 ngày.">
<link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@400;600;800&family=Noto+Serif+SC:wght@500&display=swap" rel="stylesheet">
<style>
:root{--bg:#eef3f1;--card:#fff;--ink:#14231f;--mute:#53645f;--jade:#0d7059;--on:#fff;--red:#c4383a;--line:#cbd9d4;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#101a18;--card:#18251f;--ink:#e6efec;--mute:#9db1aa;--jade:#55c7a7;--on:#06241c;--red:#ee7274;--line:#2e423b;color-scheme:dark}}
:root[data-theme=dark]{--bg:#101a18;--card:#18251f;--ink:#e6efec;--mute:#9db1aa;--jade:#55c7a7;--on:#06241c;--red:#ee7274;--line:#2e423b;color-scheme:dark}
*{box-sizing:border-box}html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.55 "Be Vietnam Pro",system-ui,sans-serif}
main{max-width:640px;margin:auto;padding:20px 16px 48px}
h1{font-size:1.7rem;line-height:1.2;margin:0 0 6px}h2{font-size:1.15rem;margin:28px 0 4px}p{margin:4px 0;color:var(--mute)}
.zh{font-family:"Noto Serif SC",serif}
button{font:inherit;font-weight:600;border:1px solid var(--line);background:var(--card);color:var(--ink);border-radius:8px;padding:9px 14px;cursor:pointer}
button.p{background:var(--jade);border-color:var(--jade);color:var(--on)}
button:focus-visible,summary:focus-visible{outline:3px solid var(--jade)}
details{background:var(--card);border:1px solid var(--line);border-radius:10px;margin:8px 0;padding:0 12px}
summary{padding:12px 0;cursor:pointer;font-weight:600}
summary small{display:block;font-weight:400;color:var(--mute)}
.w{display:grid;grid-template-columns:3.6em 1fr auto;gap:8px;align-items:center;border-top:1px solid var(--line);padding:8px 0}
.w b{font:500 1.7rem "Noto Serif SC",serif}
.row{display:flex;gap:8px;flex-wrap:wrap;padding:8px 0 12px}
#due{background:var(--card);border:2px solid var(--red);border-radius:10px;padding:12px;margin-top:16px}
#due .zh{font-size:2rem;margin:6px 0}
#pad{display:block;width:min(100%,300px);aspect-ratio:1;margin:10px auto;background:var(--card);border:2px solid var(--red);touch-action:none}
</style></head><body><main>
<h1>Lộ trình học tiếng Trung</h1>
<p>Mỗi ngày 30–45 phút: học một bài, viết mỗi chữ 5–10 lần, rồi ôn đúng hẹn sau 1, 3, 7, 14 và 30 ngày.</p>
<section id="due" aria-live="polite"></section>

<h2>Bảng tập viết</h2>
<p>Bấm “Viết” ở một từ, rồi tô theo chữ mờ. Thứ tự nét: ngang trước sổ, phẩy trước mác, trên trước dưới, trái trước phải, ngoài trước trong, vào nhà rồi mới đóng cửa.</p>
<div class="row" id="chips" style="justify-content:center"></div>
<p id="info" style="text-align:center"></p>
<canvas id="pad" width="600" height="600" aria-label="Ô tập viết chữ Hán"></canvas>
<div class="row" style="justify-content:center"><button class="p" id="play">Xem viết mẫu</button><button id="clr">Xóa nét</button><button id="ghost">Ẩn / hiện chữ mẫu</button></div>
<p style="text-align:center">Nếu chữ nào chưa hiện viết mẫu: bấm <button id="copy">Sao chép chữ</button> rồi dán vào <a href="https://www.chineseboost.com/tools/chinese-stroke-order/" target="_blank" rel="noopener" style="color:var(--jade)">trang tra thứ tự nét</a>.</p>
<div id="map"></div>
<h2>Cách học mỗi ngày</h2>
<p>1. Ôn các bài đến hẹn (10 phút). 2. Học bài mới, nghe và đọc to (10 phút). 3. Viết tay, rồi ẩn chữ mẫu và viết lại theo trí nhớ (15 phút). 4. Đặt 3 câu với từ mới (5 phút).</p>
<p>Các bài ở đây là từ mẫu để khởi đầu. Để đủ vốn từ cho kỳ thi, hãy học thêm giáo trình (như Giáo trình Hán ngữ hoặc HSK Standard Course) và xem đề cương HSK mới nhất, vì kỳ thi đang được cải cách.</p>
<p><button id="reset">Xóa tiến độ</button></p>
</main>
<script>
const S=[
["Chặng 1: Phát âm và nét chữ","Tuần 1–3. Học thanh mẫu, vận mẫu, 4 thanh điệu và các nét cơ bản.",[
["Bốn thanh điệu","妈|mā|mẹ;麻|má|cây gai;马|mǎ|ngựa;骂|mà|mắng"],
["Nét cơ bản","一|yī|một (nét ngang);十|shí|mười (ngang, sổ);人|rén|người (phẩy, mác);六|liù|sáu (chấm);口|kǒu|miệng (gập)"],
["Số đếm","二|èr|hai;三|sān|ba;四|sì|bốn;五|wǔ|năm;七|qī|bảy;八|bā|tám;九|jiǔ|chín"]]],
["Chặng 2: Bộ thủ và chào hỏi","Tháng 1–2. Nhận ra bộ thủ giúp đoán nghĩa và nhớ chữ.",[
["Bộ thủ thiên nhiên","日|rì|mặt trời;月|yuè|mặt trăng;水|shuǐ|nước;火|huǒ|lửa;木|mù|cây;山|shān|núi"],
["Chào hỏi","你好|nǐ hǎo|xin chào;谢谢|xièxie|cảm ơn;再见|zàijiàn|tạm biệt;对不起|duìbuqǐ|xin lỗi"],
["Gia đình, bản thân","我|wǒ|tôi;爸爸|bàba|bố;妈妈|māma|mẹ;朋友|péngyou|bạn bè;名字|míngzi|tên"]]],
["Chặng 3: Sơ cấp (khoảng HSK 1–2)","Tháng 3–6. Câu đơn với 是, 有, 在, 吗, 了.",[
["Thời gian","今天|jīntiān|hôm nay;明天|míngtiān|ngày mai;昨天|zuótiān|hôm qua;现在|xiànzài|bây giờ"],
["Sinh hoạt","吃饭|chīfàn|ăn cơm;喝水|hē shuǐ|uống nước;学习|xuéxí|học;工作|gōngzuò|làm việc"],
["Mua sắm","多少|duōshao|bao nhiêu;钱|qián|tiền;买|mǎi|mua;卖|mài|bán;贵|guì|đắt;便宜|piányi|rẻ"]]],
["Chặng 4: Trung cấp (khoảng HSK 3–4)","Tháng 7–14. Câu 把, 被, bổ ngữ; đọc đoạn ngắn, viết nhật ký.",[
["Liên từ","因为|yīnwèi|bởi vì;所以|suǒyǐ|cho nên;虽然|suīrán|tuy;但是|dànshì|nhưng;如果|rúguǒ|nếu"],
["Đời sống","环境|huánjìng|môi trường;健康|jiànkāng|sức khỏe;经验|jīngyàn|kinh nghiệm;习惯|xíguàn|thói quen"]]],
["Chặng 5: Nâng cao (HSK 5 trở lên)","Từ tháng 15. Đọc báo, xem phim không phụ đề, viết bài luận.",[
["Văn viết","趋势|qūshì|xu thế;影响|yǐngxiǎng|ảnh hưởng;措施|cuòshī|biện pháp;发展|fāzhǎn|phát triển"],
["Thành ngữ","一举两得|yì jǔ liǎng dé|một công đôi việc;入乡随俗|rù xiāng suí sú|nhập gia tùy tục;半途而废|bàn tú ér fèi|bỏ dở giữa chừng"]]]];
const GAP=[1,3,7,14,30],KEY="zh-roadmap",$=id=>document.getElementById(id);
const L=S.flatMap(s=>s[2]);
let st={};try{st=JSON.parse(localStorage.getItem(KEY))||{}}catch(e){}
const save=()=>{try{localStorage.setItem(KEY,JSON.stringify(st))}catch(e){}};
const today=()=>{const d=new Date();return Date.UTC(d.getFullYear(),d.getMonth(),d.getDate())/864e5};
const date=n=>new Date(n*864e5).toLocaleDateString("vi-VN",{timeZone:"UTC"});
const words=l=>l[1].split(";").map(x=>x.split("|"));
let shown={};
const status=n=>{const r=st[n];return !r?"Chưa học":r.step>=GAP.length?"Đã thuộc":"Ôn ngày "+date(r.due)};
function row(w){return `<div class="w"><b lang="zh">${w[0]}</b><span>${w[1]}<br>${w[2]}</span><span><button data-say="${w[0]}" aria-label="Nghe ${w[1]}">🔊</button> <button data-write="${w[0]}">Viết</button></span></div>`}
function draw(){
 const open=[...document.querySelectorAll("details[open]")].map(d=>d.dataset.n);
 $("map").innerHTML=S.map(s=>`<h2>${s[0]}</h2><p>${s[1]}</p>`+s[2].map(l=>{const n=l[0];return `<details data-n="${n}" ${open.includes(n)?"open":""}><summary>${n}<small>${status(n)}</small></summary>${words(l).map(row).join("")}<div class="row">${st[n]?"":`<button class="p" data-learn="${n}">Đã học bài này</button>`}</div></details>`}).join("")).join("");
 const due=L.filter(l=>st[l[0]]&&st[l[0]].step<GAP.length&&st[l[0]].due<=today());
 const done=L.filter(l=>st[l[0]]).length;
 let h=`<strong>Ôn hôm nay: ${due.length} bài</strong><p>Đã học ${done}/${L.length} bài.</p>`;
 if(due.length){const n=due[0][0];h+=`<p>${n}: đọc và nhớ nghĩa trước khi xem đáp án.</p>`+words(due[0]).map(w=>shown[n]?row(w):`<div class="zh" lang="zh">${w[0]}</div>`).join("")+`<div class="row">`+(shown[n]?`<button class="p" data-ok="${n}">Tôi nhớ</button><button data-no="${n}">Tôi quên</button>`:`<button class="p" data-show="${n}">Xem đáp án</button>`)+`</div>`}
 else h+=`<p>${done?"Không còn bài đến hẹn. Bạn có thể học bài mới.":"Mở bài đầu tiên bên dưới, học xong thì bấm “Đã học bài này”."}</p>`;
 $("due").innerHTML=h;
}
const ST={
"一":"12,50 88,50",
"二":"25,30 75,30;12,75 88,75",
"三":"22,22 78,22;27,50 73,50;12,80 88,80",
"十":"12,45 88,45;50,10 50,92",
"人":"52,14 45,45 32,68 12,86;49,42 66,68 90,86",
"八":"36,28 30,55 12,82;58,20 68,52 90,82",
"口":"24,28 28,78;24,28 76,28 72,78;28,72 72,72",
"日":"28,14 28,86;28,14 72,14 72,86;28,49 72,49;28,80 72,80",
"月":"32,14 31,55 16,88;32,14 72,14 72,84 62,80;32,37 72,37;31,59 72,59",
"山":"50,12 50,78;18,40 18,80 82,80;82,36 82,88",
"木":"14,34 86,34;50,10 50,92;48,36 35,58 12,76;52,36 66,58 88,76",
"水":"50,8 50,88 38,80;14,36 38,34 30,58 12,76;80,22 68,36 55,45;54,43 68,64 90,80",
"火":"22,35 28,48 18,58;78,28 72,42 62,52;50,10 49,48 36,70 14,88;50,50 66,72 88,88",
"四":"16,22 20,84;16,22 84,22 80,84;42,24 40,48 28,64;58,24 58,54 62,60 76,60;20,78 80,78",
"五":"20,18 80,18;50,18 38,84;26,50 70,50 68,84;10,84 90,84",
"六":"48,8 58,24;12,36 88,36;38,52 30,70 16,88;62,52 74,68 86,86",
"七":"14,52 86,36;38,12 38,76 46,84 80,84 82,68",
"九":"40,12 38,50 28,72 12,88;16,36 66,34 62,68 66,82 86,82 88,66"};
let step=null,raf=0;
const lines=c=>ST[c].split(";").map(s=>s.split(" ").map(p=>p.split(",").map(v=>v*6)));
function upto(pts,f){
 const len=pts.slice(1).map((p,i)=>Math.hypot(p[0]-pts[i][0],p[1]-pts[i][1]));let left=f*len.reduce((a,b)=>a+b,0);
 x.beginPath();x.moveTo(...pts[0]);
 for(let i=0;i<len.length&&left>0;i++){const k=Math.min(1,left/len[i]),a=pts[i],b=pts[i+1];x.lineTo(a[0]+(b[0]-a[0])*k,a[1]+(b[1]-a[1])*k);left-=len[i]}
 x.stroke();
}
function model(cs){
 const L2=lines(ch);x.lineCap=x.lineJoin="round";x.lineWidth=34;x.strokeStyle=cs.color;x.globalAlpha=.16;L2.forEach(p=>upto(p,1));x.globalAlpha=1;
 if(step===null)return;
 x.strokeStyle=cs.borderTopColor;L2.forEach((p,i)=>{if(step>i)upto(p,Math.min(1,step-i))});
 x.font="600 26px system-ui";x.textAlign="center";x.textBaseline="middle";
 L2.forEach((p,i)=>{if(step>i){x.fillStyle=cs.borderTopColor;x.beginPath();x.arc(...p[0],19,0,7);x.fill();x.fillStyle=cs.backgroundColor;x.fillText(i+1,p[0][0],p[0][1])}});
}
function stop(){cancelAnimationFrame(raf);step=null}
const full={};
function ready(c1,msg){
 const has=!!ST[c1];$("play").disabled=!has;$("play").style.opacity=has?1:.45;
 $("info").textContent=has?c1+": "+lines(c1).length+" nét. Số đỏ là điểm đặt bút."+(msg||""):msg;paint();
}
async function pick(c1){
 stop();ch=c1;strokes=[];show=true;
 if(full[c1])return ready(c1);
 ready(c1,ST[c1]?" Đang tải nét chuẩn…":c1+": đang tải nét chữ…");
 try{
  const r=await fetch("https://cdn.jsdelivr.net/npm/hanzi-writer-data@2.0.1/"+encodeURIComponent(c1)+".json");
  if(!r.ok)throw 0;
  const d=await r.json();
  ST[c1]=d.medians.map(m=>m.map(([a,b])=>(a/10.24).toFixed(1)+","+((900-b)/10.24).toFixed(1)).join(" ")).join(";");
  full[c1]=1;if(ch===c1){stop();ready(c1)}
 }catch(e){if(ch===c1)ready(c1,ST[c1]?" (Mẫu đơn giản.)":c1+": bản xem này không tải được nét chữ. Hãy tải tệp HTML về và mở bằng trình duyệt có mạng.")}
}
function setWord(w){$("chips").innerHTML=[...w].map(k=>`<button class="zh" data-pick="${k}">${k}</button>`).join("");pick(w[0])}
$("play").onclick=()=>{stop();strokes=[];show=true;const n=lines(ch).length;let t0;
 const tick=t=>{t0??=t;step=Math.min(n,(t-t0)/900);paint();if(step<n)raf=requestAnimationFrame(tick)};raf=requestAnimationFrame(tick)};
$("copy").onclick=e=>{const ok=()=>e.target.textContent="Đã chép "+ch,no=()=>e.target.textContent="Hãy chép tay: "+ch;
 navigator.clipboard?navigator.clipboard.writeText(ch).then(ok,no):no()};
const c=$("pad"),x=c.getContext("2d");let ch="十",show=true,strokes=[],cur=null;
function paint(){
 const cs=getComputedStyle(c);x.clearRect(0,0,600,600);
 x.strokeStyle=cs.borderTopColor;x.lineWidth=1.5;x.setLineDash([10,10]);x.beginPath();
 [[0,0,600,600],[600,0,0,600],[300,0,300,600],[0,300,600,300]].forEach(a=>{x.moveTo(a[0],a[1]);x.lineTo(a[2],a[3])});x.stroke();x.setLineDash([]);
 if(show&&ST[ch])model(cs);
 else if(show){const size=Math.min(440,560/ch.length);x.fillStyle=cs.color;x.globalAlpha=.18;x.font=`500 ${size}px "Noto Serif SC",serif`;x.textAlign="center";x.textBaseline="middle";x.fillText(ch,300,310);x.globalAlpha=1}
 x.strokeStyle=cs.color;x.lineWidth=14;x.lineCap=x.lineJoin="round";
 strokes.forEach(s=>{x.beginPath();x.moveTo(...s[0]);s.forEach(p=>x.lineTo(...p));x.stroke()});
}
const pt=e=>{const r=c.getBoundingClientRect();return[(e.clientX-r.left-2)*600/c.clientWidth,(e.clientY-r.top-2)*600/c.clientHeight]};
c.onpointerdown=e=>{stop();paint();c.setPointerCapture(e.pointerId);cur=[pt(e)];strokes.push(cur)};
c.onpointermove=e=>{if(cur){cur.push(pt(e));paint()}};
c.onpointerup=c.onpointercancel=()=>cur=null;
$("clr").onclick=()=>{strokes=[];paint()};
$("ghost").onclick=()=>{show=!show;paint()};
let armed=false;
$("reset").onclick=e=>{if(!armed){armed=true;e.target.textContent="Bấm lần nữa để xóa";return}armed=false;e.target.textContent="Xóa tiến độ";st={};shown={};save();draw()};
document.addEventListener("click",e=>{
 const d=e.target.closest("button")?.dataset;if(!d)return;
 if(d.say&&window.speechSynthesis){const u=new SpeechSynthesisUtterance(d.say);u.lang="zh-CN";u.rate=.8;speechSynthesis.cancel();speechSynthesis.speak(u)}
 if(d.pick){$("copy").textContent="Sao chép chữ";pick(d.pick)}
 if(d.write){setWord(d.write);c.scrollIntoView({block:"center"})}
 if(d.show){shown[d.show]=1;draw()}
 const n=d.learn||d.ok||d.no;
 if(n){const step=d.ok?st[n].step+1:0;st[n]={step,due:today()+(GAP[step]||0)};delete shown[n];save();draw()}
});
draw();setWord("十");document.fonts?.load('500 100px "Noto Serif SC"',"永").then(paint,()=>{});
matchMedia("(prefers-color-scheme:dark)").addEventListener("change",paint);
new MutationObserver(paint).observe(document.documentElement,{attributes:true});
document.addEventListener("visibilitychange",draw);
</script></body></html>
