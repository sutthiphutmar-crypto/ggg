<!doctype html>
<html lang="th"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>วางแผนเที่ยวทั่วไทย (Google Maps)</title>
<style>
:root{--bg:#f4f6f1;--card:#fff;--tx:#1d2a24;--mut:#6b756f;--ln:#dde3da;--ac:#0f8a5f;--in:#f7f9f5}
@media(prefers-color-scheme:dark){:root{--bg:#111614;--card:#1a211e;--tx:#e8eee9;--mut:#98a39c;--ln:#2c3631;--ac:#3cc592;--in:#222b27}}
html,body{height:100%;margin:0}
body{background:var(--bg);color:var(--tx);font:14px/1.4 system-ui,"Noto Sans Thai",sans-serif}
.app{display:grid;grid-template-columns:minmax(0,1.3fr) minmax(0,1fr);gap:10px;padding:10px;height:100%;box-sizing:border-box}
.card{background:var(--card);border:1px solid var(--ln);border-radius:12px;overflow:hidden;display:flex;flex-direction:column;min-height:0}
#map{flex:1;min-height:300px}
.hd{padding:10px 12px;border-bottom:1px solid var(--ln);display:flex;gap:8px;align-items:center;flex-wrap:wrap}
.hd h1{font-size:16px;margin:0;flex:1}
button{font:inherit;color:var(--tx);background:var(--card);border:1px solid var(--ln);border-radius:8px;padding:4px 10px;cursor:pointer}
.sm{padding:1px 6px;font-size:12px}
.tw{overflow:auto;flex:1}
table{border-collapse:collapse;width:100%;min-width:500px}
th,td{padding:6px;border-bottom:1px solid var(--ln);text-align:left;vertical-align:top}
th{font-size:12px;color:var(--mut);position:sticky;top:0;background:var(--card);z-index:1}
input[type=text],input[type=number],input[type=time],input[type=password]{width:100%;box-sizing:border-box;font:inherit;color:var(--tx);background:var(--in);border:1px solid var(--ln);border-radius:6px;padding:4px}
.sw{position:relative;flex:1;min-width:140px}
#sg{position:absolute;left:0;right:0;top:100%;z-index:50;background:var(--card);border:1px solid var(--ln);border-radius:8px;margin:2px 0 0;padding:0;list-style:none;max-height:260px;overflow:auto;display:none;box-shadow:0 4px 12px #0003}
#sg li{padding:7px 10px;border-bottom:1px solid var(--ln);cursor:pointer;font-size:13px}
#sg li small{display:block;color:var(--mut)}
#me{background:var(--ac);color:#fff;border-color:var(--ac)}
#loc{padding:5px 12px;font-size:12px;color:var(--mut);border-bottom:1px solid var(--ln);display:none}
.leg{color:var(--mut);font-size:11px}
.ft{padding:8px 12px;border-top:1px solid var(--ln);display:flex;justify-content:space-between;font-weight:600;flex-wrap:wrap;gap:6px}
.hint{padding:8px 12px;color:var(--mut);font-size:12px}
.pin{width:26px;height:26px;line-height:26px;text-align:center;border-radius:50%;background:var(--ac);color:#fff;font-weight:700;border:2px solid #fff;box-shadow:0 1px 4px #0006}
.dot{width:16px;height:16px;border-radius:50%;background:#1a73e8;border:3px solid #fff;box-shadow:0 0 4px #0008}
#kb{display:none;position:fixed;inset:0;z-index:100;background:#000a;align-items:center;justify-content:center;padding:16px}
#kb div{background:var(--card);border-radius:12px;padding:18px;max-width:420px;width:100%}
#kb p{margin:6px 0;color:var(--mut);font-size:12px}
@media(max-width:800px){html,body{height:auto}.app{display:block;height:auto}.card{margin-bottom:10px}#map{height:60vh;flex:none}}
</style></head><body>
<div id="kb"><div><h2 style="margin:0 0 8px;font-size:17px">ใส่ Google API key</h2>
<input type="password" id="kin" placeholder="AIza...">
<p>เปิดใช้ API เหล่านี้ในโปรเจกต์ GCP: Maps JavaScript API, Places API (New), Routes API, Geocoding API</p>
<p>key จะเก็บไว้ในเบราว์เซอร์ของคุณเท่านั้น (ไม่อยู่ในไฟล์) และควรจำกัดด้วย HTTP referrer ของเว็บคุณ</p>
<button id="kgo" style="background:var(--ac);color:#fff;border-color:var(--ac);margin-top:6px">เริ่มใช้งาน</button></div></div>
<div class="app">
<div class="card"><div class="hd"><h1>🗺️ แผนที่ประเทศไทย</h1>
<div class="sw"><input type="text" id="q" placeholder="ค้นหาสถานที่ (มีรายการแนะนำ)" autocomplete="off"><ul id="sg"></ul></div>
<button id="me">📍 ตำแหน่งฉัน</button><button id="ck" class="sm" title="เปลี่ยน API key">🔑</button></div>
<div id="loc"></div><div id="map"></div></div>
<div class="card"><div class="hd"><h1>ตารางทริป</h1>
<label><input type="checkbox" id="auto" checked> จัดลำดับให้สั้นสุด</label>
<button id="clr">ล้าง</button></div>
<div class="tw"><table><thead><tr><th>#</th><th>สถานที่</th><th>ทำอะไร</th><th style="width:90px">เวลา</th><th style="width:76px">งบ (฿)</th><th></th></tr></thead><tbody id="tb"></tbody></table>
<div id="em" class="hint">แตะบนแผนที่หรือจุดสนใจ (ร้าน/สถานที่) เพื่อเพิ่มจุด · จุดที่ 2 ขึ้นไปจะคำนวณเส้นทางถนนจริงจาก Google</div></div>
<div class="ft"><span id="td">ระยะทาง 0 กม.</span><span id="tc">งบรวม 0 ฿</span></div></div>
</div>
<script>
const $=id=>document.getElementById(id);
const esc=s=>String(s).replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const fmt=m=>{const h=Math.floor(m/60);return h?h+' ชม. '+Math.round(m%60)+' นาที':Math.round(m)+' นาที'};
const FIXED_KEY='AIzaSyBbTP4_oBydTpvN_F3M3g5rlAH4yFQGSVU'; // ใส่ Google API key ระหว่างเครื่องหมายคำพูดตรงนี้ เช่น 'AIza...' (เว้นว่างไว้ = ให้กรอกในหน้าเว็บ)
let KEY=FIXED_KEY;try{if(!KEY)KEY=localStorage.getItem('gk')||''}catch(e){}
let map,Poly,Circ,Adv,S=[],line=null,mk=[],tok=0,pos=null,meM=null,meC=null,watching=false,R=[],tm;
const H=fm=>({'Content-Type':'application/json','X-Goog-Api-Key':KEY,'X-Goog-FieldMask':fm});
function start(){
 if(!KEY){$('kb').style.display='flex';return}
 $('kb').style.display='none';
 const s=document.createElement('script');
 s.src='https://maps.googleapis.com/maps/api/js?key='+encodeURIComponent(KEY)+'&language=th&region=TH&loading=async&callback=gm';
 s.onerror=()=>alert('โหลด Google Maps ไม่ได้ ตรวจสอบอินเทอร์เน็ต');document.head.appendChild(s)}
window.gm_authFailure=()=>alert('API key ใช้ไม่ได้: ตรวจว่าเปิด Maps JavaScript API แล้ว และ referrer ของเว็บนี้ได้รับอนุญาต (กด 🔑 เพื่อเปลี่ยน key)');
window.gm=async()=>{
 const m=await google.maps.importLibrary('maps'),k=await google.maps.importLibrary('marker');
 Poly=m.Polyline;Circ=m.Circle;Adv=k.AdvancedMarkerElement;
 map=new m.Map($('map'),{center:{lat:13.2,lng:101},zoom:6,mapId:'DEMO_MAP_ID',gestureHandling:'greedy',streetViewControl:false});
 map.addListener('click',onClick);render()};
$('kgo').onclick=()=>{const v=$('kin').value.trim();if(!v)return;KEY=v;try{localStorage.setItem('gk',v)}catch(e){}start()};
$('ck').onclick=()=>{try{localStorage.removeItem('gk')}catch(e){}location.reload()};
function dec(s){let i=0,la=0,ln=0,o=[];while(i<s.length){let b,sh=0,r=0;do{b=s.charCodeAt(i++)-63;r|=(b&31)<<sh;sh+=5}while(b>=32);la+=(r&1)?~(r>>1):r>>1;sh=0;r=0;do{b=s.charCodeAt(i++)-63;r|=(b&31)<<sh;sh+=5}while(b>=32);ln+=(r&1)?~(r>>1):r>>1;o.push({lat:la/1e5,lng:ln/1e5})}return o}
const rad=x=>x*Math.PI/180;
function hv(a,b){const dl=rad(b[0]-a[0]),dp=rad(b[1]-a[1]);const h=Math.sin(dl/2)**2+Math.cos(rad(a[0]))*Math.cos(rad(b[0]))*Math.sin(dp/2)**2;return 12742*Math.asin(Math.sqrt(h))}
function render(){
 $('em').style.display=S.length?'none':'block';
 $('tb').innerHTML=S.map((s,k)=>`<tr><td>${k+1}</td><td><input type="text" data-k="${k}" data-f="name" value="${esc(s.name)}">${k&&s.leg?`<div class="leg">🚗 ${s.leg.km.toFixed(0)} กม. · ${fmt(s.leg.min)}</div>`:''}</td><td><input type="text" data-k="${k}" data-f="a" value="${esc(s.a)}" placeholder="กิจกรรม"></td><td><input type="time" data-k="${k}" data-f="t" value="${s.t}"></td><td><input type="number" min="0" data-k="${k}" data-f="c" value="${s.c}"></td><td style="white-space:nowrap"><button class="sm" data-u="${k}">↑</button><button class="sm" data-d="${k}">↓</button><button class="sm" data-x="${k}">✕</button></td></tr>`).join('');
 mk.forEach(m=>m.map=null);mk=[];
 if(map)S.forEach((s,k)=>{const d=document.createElement('div');d.className='pin';d.textContent=k+1;mk.push(new Adv({map,position:{lat:s.ll[0],lng:s.ll[1]},content:d}))});
 totals()}
function totals(){
 const km=S.reduce((a,s)=>a+(s.leg&&s.leg.km||0),0),mi=S.reduce((a,s)=>a+(s.leg&&s.leg.min||0),0);
 $('td').textContent=S.length>1?`ระยะทาง ${km.toFixed(0)} กม. · ขับ ${fmt(mi)}`:'ระยะทาง 0 กม.';
 $('tc').textContent='งบรวม '+S.reduce((a,s)=>a+(+s.c||0),0).toLocaleString()+' ฿'}
async function route(fit){
 const my=++tok;if(line){line.setMap(null);line=null}
 S.forEach(s=>s.leg=null);
 if(S.length<2){render();return}
 const P=s=>({location:{latLng:{latitude:s.ll[0],longitude:s.ll[1]}}});
 const body={origin:P(S[0]),destination:P(S[S.length-1]),intermediates:S.slice(1,-1).map(P),travelMode:'DRIVE',languageCode:'th',units:'METRIC'};
 try{
  const j=await (await fetch('https://routes.googleapis.com/directions/v2:computeRoutes',{method:'POST',headers:H('routes.legs.distanceMeters,routes.legs.duration,routes.polyline.encodedPolyline'),body:JSON.stringify(body)})).json();
  if(my!==tok)return;
  const rt=j.routes&&j.routes[0];if(!rt)throw new Error((j.error&&j.error.message)||'ไม่พบเส้นทาง');
  rt.legs.forEach((l,k)=>S[k+1].leg={km:(l.distanceMeters||0)/1000,min:parseInt(l.duration)/60});
  line=new Poly({path:dec(rt.polyline.encodedPolyline),strokeColor:'#1a73e8',strokeWeight:5,strokeOpacity:.9,map});
  if(fit){const b=new google.maps.LatLngBounds();line.getPath().forEach(p=>b.extend(p));map.fitBounds(b,40)}
 }catch(e){$('em').style.display='block';$('em').textContent='หาเส้นทางไม่ได้: '+e.message+' (ตรวจว่าเปิด Routes API แล้ว)'}
 render()}
async function addStop(lat,lng,name){
 const s={ll:[lat,lng],name:name||'กำลังค้นหาชื่อ…',a:'',t:'',c:'',leg:null};
 if(S.length<2||!$('auto').checked)S.push(s);
 else{let best=S.length,bc=hv(S[S.length-1].ll,s.ll);
  for(let k=1;k<S.length;k++){const c=hv(S[k-1].ll,s.ll)+hv(s.ll,S[k].ll)-hv(S[k-1].ll,S[k].ll);if(c<bc){bc=c;best=k}}
  S.splice(best,0,s)}
 render();route(S.length>1);
 if(!name){try{
  const j=await (await fetch(`https://maps.googleapis.com/maps/api/geocode/json?latlng=${lat},${lng}&language=th&key=${encodeURIComponent(KEY)}`)).json();
  const r=j.results&&j.results[0];
  const c=r&&(r.address_components||[]).find(x=>x.types.some(t=>['sublocality_level_1','locality','administrative_area_level_2','administrative_area_level_1'].includes(t)));
  s.name=c?c.long_name:(r?r.formatted_address.slice(0,40):lat.toFixed(4)+', '+lng.toFixed(4));
 }catch(e){s.name=lat.toFixed(4)+', '+lng.toFixed(4)}
 render()}}
async function details(id){
 const j=await (await fetch(`https://places.googleapis.com/v1/places/${id}?languageCode=th`,{headers:H('displayName,location')})).json();
 if(!j.location)throw new Error('no place');
 return{lat:j.location.latitude,lng:j.location.longitude,name:j.displayName&&j.displayName.text}}
async function onClick(e){
 let lat=e.latLng.lat(),lng=e.latLng.lng(),name=null;
 if(e.placeId){e.stop();try{const d=await details(e.placeId);lat=d.lat;lng=d.lng;name=d.name}catch(x){}}
 addStop(lat,lng,name)}
async function find(v){try{
 const b={input:v,includedRegionCodes:['th'],languageCode:'th'};
 if(pos)b.locationBias={circle:{center:{latitude:pos[0],longitude:pos[1]},radius:50000}};
 const j=await (await fetch('https://places.googleapis.com/v1/places:autocomplete',{method:'POST',headers:H('suggestions.placePrediction.placeId,suggestions.placePrediction.structuredFormat'),body:JSON.stringify(b)})).json();
 return(j.suggestions||[]).map(s=>s.placePrediction).filter(Boolean)}catch(x){return[]}}
async function pick(p){
 $('q').value='';$('sg').style.display='none';
 try{const d=await details(p.placeId);map.panTo({lat:d.lat,lng:d.lng});map.setZoom(15);addStop(d.lat,d.lng,d.name)}catch(e){alert('ดึงข้อมูลสถานที่ไม่ได้ (ตรวจว่าเปิด Places API (New) แล้ว)')}}
$('q').addEventListener('input',e=>{clearTimeout(tm);const v=e.target.value.trim();if(v.length<2){$('sg').style.display='none';return}
 tm=setTimeout(async()=>{R=await find(v);const sg=$('sg');
  sg.innerHTML=R.length?R.map((p,i)=>{const f=p.structuredFormat||{};return`<li data-i="${i}">${esc(f.mainText?f.mainText.text:'')}<small>${esc(f.secondaryText?f.secondaryText.text:'')}</small></li>`}).join(''):'<li>ไม่พบสถานที่ที่ตรงกัน</li>';
  sg.style.display='block'},300)});
$('q').addEventListener('keydown',e=>{if(e.key==='Enter'&&R[0])pick(R[0])});
$('sg').addEventListener('click',e=>{const li=e.target.closest('li');if(li&&li.dataset.i!==undefined)pick(R[+li.dataset.i])});
document.addEventListener('click',e=>{if(!e.target.closest('.sw'))$('sg').style.display='none'});
function locate(){
 if(!navigator.geolocation){alert('เบราว์เซอร์นี้ไม่รองรับการหาตำแหน่ง');return}
 if(watching)return;watching=true;$('me').textContent='กำลังหา…';
 navigator.geolocation.watchPosition(p=>{
  const ll={lat:p.coords.latitude,lng:p.coords.longitude},ac=p.coords.accuracy;pos=[ll.lat,ll.lng];
  if(!meM){const d=document.createElement('div');d.className='dot';meM=new Adv({map,position:ll,content:d,zIndex:1});meC=new Circ({map,center:ll,radius:ac,strokeColor:'#1a73e8',strokeWeight:1,fillColor:'#1a73e8',fillOpacity:.12,clickable:false});map.panTo(ll);map.setZoom(15)}
  else{meM.position=ll;meC.setCenter(ll);meC.setRadius(ac)}
  $('me').textContent='📍 ตำแหน่งฉัน';
  const b=$('loc');b.style.display='block';
  b.innerHTML=`📍 พิกัดของคุณ: <b>${ll.lat.toFixed(5)}, ${ll.lng.toFixed(5)}</b> (±${Math.round(ac)} ม.) <button class="sm" id="ad">เพิ่มลงตาราง</button>`;
 },()=>{watching=false;$('me').textContent='📍 ตำแหน่งฉัน';alert('ขอตำแหน่งไม่ได้ กรุณาอนุญาตการเข้าถึงตำแหน่งในเบราว์เซอร์')},{enableHighAccuracy:true,maximumAge:5000})}
$('me').onclick=()=>{if(!map)return;if(pos){map.panTo({lat:pos[0],lng:pos[1]});map.setZoom(15)}else locate()};
$('loc').addEventListener('click',e=>{if(e.target.id==='ad'&&pos)addStop(pos[0],pos[1])});
$('clr').onclick=()=>{S=[];route()};
$('auto').onchange=()=>route(true);
$('tb').addEventListener('input',e=>{const f=e.target.dataset.f;if(f){S[e.target.dataset.k][f]=e.target.value;if(f==='c')totals()}});
$('tb').addEventListener('click',e=>{const d=e.target.dataset;
 if(d.x!==undefined)S.splice(+d.x,1);
 else if(d.u!==undefined&&+d.u>0){const k=+d.u;[S[k-1],S[k]]=[S[k],S[k-1]];$('auto').checked=false}
 else if(d.d!==undefined&&+d.d<S.length-1){const k=+d.d;[S[k+1],S[k]]=[S[k],S[k+1]];$('auto').checked=false}
 else return;route(true)});
render();start();
</script></body></html>
