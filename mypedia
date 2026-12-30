<!DOCTYPE html>
<html lang="ja"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>MyPedia</title>
<style>
:root{--bg:#f4f2eb;--paper:#fbfaf6;--card:#2d5041;--card2:#1c352a;--ink:#333633;--muted:#686e68;--line:#dcd8cc;--accent:#284d3d;--accent-bg:#dce8e1;--danger:#a61b1b}
body{font-family:"Hiragino Kaku Gothic ProN","Noto Sans JP",sans-serif;margin:0;padding:0 0 88px;background:var(--bg);color:var(--ink)}
header{position:sticky;top:0;background:rgba(248,241,225,.95);backdrop-filter:blur(6px);border-bottom:1px solid var(--line);padding:10px 14px;z-index:3}
.row{display:flex;gap:8px;align-items:center}
.title-c{flex:1;text-align:center;font-size:19px;font-weight:700;letter-spacing:.05em}
.metaBar{display:flex;justify-content:space-between;gap:8px;margin-top:6px;font-size:11px;color:var(--muted);flex-wrap:wrap}
input,select,textarea,button{font-size:15px;padding:8px 11px;border:1px solid var(--line);border-radius:10px;box-sizing:border-box;background:var(--paper);color:var(--ink)}
input,textarea{width:100%}
select{font-size:13px;padding:7px 9px;flex-shrink:0}
button{cursor:pointer}
button:active{transform:scale(.97)}
main,section{padding:12px 14px}
.shelf{display:grid;grid-template-columns:repeat(2,1fr);gap:12px}
.book{position:relative;min-height:132px;padding:14px;border-radius:14px;background:repeating-linear-gradient(90deg,rgba(255,255,255,.04) 0 3px,rgba(0,0,0,.08) 3px 6px),linear-gradient(155deg,var(--card),var(--card2));color:#fdf6e7;box-shadow:0 5px 14px rgba(59,35,18,.22);display:flex;flex-direction:column;justify-content:space-between;user-select:none;-webkit-user-select:none}
.book.all{background:repeating-linear-gradient(90deg,rgba(255,255,255,.05) 0 3px,rgba(0,0,0,.08) 3px 6px),linear-gradient(155deg,#5a4636,#36281d)}
.book-cnt{font-size:12px;opacity:.85;align-self:flex-end;background:rgba(0,0,0,.22);padding:2px 8px;border-radius:99px}
.book-name{font-size:18px;font-weight:700;line-height:1.3;word-break:break-all}
.item{background:var(--paper);padding:13px 14px;margin-bottom:9px;border-radius:12px;border:1px solid var(--line);display:flex;justify-content:space-between;align-items:center;user-select:none;-webkit-user-select:none;touch-action:pan-y}
.item.pressing{border-color:var(--danger);background:#fdecec}
.item b{font-size:17px}
.sub{font-size:12px;color:var(--muted);margin-left:6px}
.badge{font-size:11px;background:var(--accent-bg);color:var(--accent);padding:2px 8px;border-radius:99px;font-weight:600}
#view,#menuView,#listView{display:none}
#vTitle{margin:0;font-size:27px;line-height:1.3;font-weight:700;padding-bottom:10px;border-bottom:2px solid var(--accent)}
#view .body{white-space:pre-wrap;line-height:1.82;margin-top:14px;background:var(--paper);padding:15px;border-radius:12px;border:1px solid var(--line)}
.backlinks,.panel{margin-top:14px;background:var(--paper);padding:14px;border-radius:12px;border:1px solid var(--line)}
.backlinks h3,.panel h3{margin:0 0 10px;font-size:14px;color:var(--muted)}
.bl-list{display:flex;flex-wrap:wrap;gap:6px}
.bl-chip{background:var(--bg);border:1px solid var(--line);border-radius:99px;padding:5px 11px;font-size:13px}
.wlink{color:var(--accent);text-decoration:underline;cursor:pointer;background:none;border:none;padding:0;font:inherit;font-weight:600}
.wlink.miss{color:var(--danger);text-decoration-style:dashed}
.fab{position:fixed;right:18px;bottom:78px;width:54px;height:54px;border-radius:50%;background:var(--accent);color:#fff;font-size:28px;border:none;box-shadow:0 6px 16px rgba(59,35,18,.3);z-index:4}
nav.bnav{position:fixed;left:0;right:0;bottom:0;display:grid;grid-template-columns:1fr 1fr;background:var(--paper);border-top:1px solid var(--line);z-index:5}
nav.bnav button{border:none;border-radius:0;padding:12px 6px;font-size:14px;font-weight:700;color:var(--muted);background:transparent}
nav.bnav button.on{color:var(--accent);background:var(--accent-bg)}
#toast{position:fixed;left:14px;right:14px;bottom:142px;background:#3b2312;color:#fdf6e7;padding:11px 14px;border-radius:12px;display:none;align-items:center;justify-content:space-between;gap:10px;z-index:20}
#toast button{background:#fdf6e7;color:#3b2312;border:none;padding:6px 12px;font-size:13px;font-weight:700}
#dlg{position:fixed;inset:0;background:rgba(40,24,12,.5);display:none;align-items:center;justify-content:center;padding:14px;z-index:30}
#dlg>div{background:var(--paper);width:100%;max-width:480px;padding:16px;border-radius:14px;border:1px solid var(--line);display:flex;flex-direction:column;gap:9px}
.btn-danger{color:var(--danger);border-color:#e5b2b2;background:#fdecec}
.btn-primary{background:var(--accent);color:#fff;border-color:var(--accent);font-weight:700}
.hint{font-size:12px;color:var(--muted);line-height:1.6}
</style></head><body>
<header id="topBar">
  <div class="row"><span style="width:52px"></span><div class="title-c" id="hdrTitle">辞書</div><select id="sort" onchange="draw()"><option value="kana">五十音順</option><option value="upd">更新順</option><option value="new">作成順</option><option value="title">見出し順</option></select></div>
  <div class="row" style="margin-top:8px"><input id="q" placeholder="見出し・読み・本文を検索..." oninput="draw()"></div>
  <div class="metaBar"><span id="lastSave">保存: --</span><span id="lastExp">書出: --</span><span>長押しで確認削除</span></div>
</header>
<main id="shelfView"><div class="shelf" id="shelf"></div></main>
<section id="listView"><div class="row" style="margin-bottom:10px"><button onclick="goShelf()">← 本棚</button><b id="listTitle" style="flex:1"></b><span class="sub" id="cnt">0件</span></div><div id="list"></div></section>
<section id="menuView">
  <div class="panel"><h3>バックアップ（JSON）</h3><div class="row"><button class="btn-primary" style="flex:1" onclick="exp()">日付付きで書出</button><button style="flex:1" onclick="impF.click()">読込（マージ）</button><input id="impF" type="file" accept=".json" hidden onchange="imp(this)"></div><p class="hint" style="margin:8px 0 0">ID単位で合体するため、既存データを壊さず取り込めます。</p></div>
  <div class="panel"><h3>最近削除した項目 (<span id="trashCnt">0</span>)</h3><div id="trashList" class="hint">削除した項目はありません</div></div>
</section>
<section id="view"><div class="row" style="margin-bottom:10px"><button id="histB" onclick="goHist()" style="display:none">← 履歴</button><button onclick="backFromView()">戻る</button><span style="flex:1"></span><button onclick="openD(curId)">編集</button></div><h2 id="vTitle"></h2><div id="vMeta" class="sub" style="margin:8px 0 0"></div><div id="vBody" class="body"></div><div id="vBack" class="backlinks"></div></section>
<button class="fab" id="fab" onclick="openD()">＋</button>
<nav class="bnav"><button id="navDict" class="on" onclick="goShelf()">辞書</button><button id="navMenu" onclick="goMenu()">メニュー</button></nav>
<div id="toast"><span id="toastMsg"></span><button onclick="undoDelete()">元に戻す</button></div>
<div id="dlg" onclick="if(event.target==this)closeD()"><div><input id="fid" type="hidden"><input id="ft" placeholder="見出し語"><input id="fr" placeholder="読み（ひらがな）"><input id="fc" list="catList" placeholder="辞書（カテゴリ）"><datalist id="catList"></datalist><textarea id="fb" rows="6" placeholder="説明・メモ（[[見出し]]でリンク）"></textarea><div class="row" style="justify-content:flex-end"><button class="btn-danger" onclick="delFromDlg()" id="delB" style="margin-right:auto">削除</button><button onclick="closeD()">中止</button><button class="btn-primary" onclick="save()">保存</button></div></div></div>
<script>
const K='mypedia_v1', MK='mypedia_meta_v1', TK='mypedia_trash_v1';
let db=JSON.parse(localStorage.getItem(K)||'[]'), meta=JSON.parse(localStorage.getItem(MK)||'{}'), trash=JSON.parse(localStorage.getItem(TK)||'[]');
let book='__ALL__', mode='shelf', returnMode='shelf', curId=null, hist=[], toastTimer=null, pressTimer=null, longFired=false;
const $=id=>document.getElementById(id);
const esc=s=>(s||'').replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const pad2=n=>String(n).padStart(2,'0');
function ymd(d=new Date()){return `${d.getFullYear()}${pad2(d.getMonth()+1)}${pad2(d.getDate())}`}
function fmtDt(iso){if(!iso)return'--';const d=new Date(iso);if(isNaN(d))return'--';return `${d.getFullYear()}/${pad2(d.getMonth()+1)}/${pad2(d.getDate())} ${pad2(d.getHours())}:${pad2(d.getMinutes())}`}
function drawMeta(){$('lastSave').textContent=`保存: ${fmtDt(meta.savedAt)}`;$('lastExp').textContent=`書出: ${fmtDt(meta.exportedAt)}`}
function saveMeta(){localStorage.setItem(MK,JSON.stringify(meta))}
function saveTrash(){localStorage.setItem(TK,JSON.stringify(trash.slice(0,20)))}
function sync(markSave=true){localStorage.setItem(K,JSON.stringify(db));if(markSave){meta.savedAt=new Date().toISOString();saveMeta()}drawMeta()}
function books(){return[...new Set(db.map(x=>(x.c||'未分類').trim()))].sort((a,b)=>a.localeCompare(b,'ja'))}
function setMode(m){
  mode=m;
  $('shelfView').style.display=m==='shelf'?'block':'none';
  $('listView').style.display=m==='list'?'block':'none';
  $('menuView').style.display=m==='menu'?'block':'none';
  $('view').style.display=m==='view'?'block':'none';
  $('topBar').style.display=m==='view'?'none':'block';
  $('fab').style.display=m==='view'?'none':'block';
  $('navDict').classList.toggle('on',m==='shelf'||m==='list'||m==='view');
  $('navMenu').classList.toggle('on',m==='menu');
  $('hdrTitle').textContent=m==='menu'?'メニュー':'辞書';
  if(m==='menu')drawTrash();
  draw();
}
function goShelf(){hist=[];setMode('shelf')}
function openBook(k){book=k;hist=[];setMode('list')}
function goMenu(){hist=[];setMode('menu')}
function sortEntries(arr){
  const s=$('sort').value;
  return [...arr].sort((a,b)=>{
    if(s==='upd')return(b.u||b.n||0)-(a.u||a.n||0);
    if(s==='new')return(b.n||b.u||0)-(a.n||a.u||0);
    if(s==='title')return a.t.localeCompare(b.t,'ja');
    return(a.r||a.t).localeCompare(b.r||b.t,'ja');
  });
}
function draw(){
  drawMeta();
  const bs=books();
  $('catList').innerHTML=bs.map(b=>`<option value="${esc(b)}">`).join('');
  const q=$('q').value.trim().toLowerCase();
  if(mode==='shelf'){
    if(q){return openSearchList(q)}
    const cards=[['__ALL__','すべて',db.length,true],...bs.map(b=>[b,b,db.filter(x=>(x.c||'未分類').trim()===b).length,false])];
    $('shelf').innerHTML=cards.map(([k,lbl,n,isAll])=>`<div class="book ${isAll?'all':''}" data-k="${esc(k)}" onclick="openBook(this.dataset.k)"><span class="book-cnt">${n}件</span><div class="book-name">${esc(lbl)}</div></div>`).join('');
    return;
  }
  if(mode==='list'){
    $('listTitle').textContent=book==='__ALL__'?'すべて':book;
    const filtered=db.filter(x=>{const c=(x.c||'未分類').trim();return(book==='__ALL__'||c===book)&&(!q||(x.t+x.r+c+x.b).toLowerCase().includes(q))});
    renderList(sortEntries(filtered));
  }
}
function openSearchList(q){
  mode='list';
  $('shelfView').style.display='none';$('listView').style.display='block';$('menuView').style.display='none';
  $('listTitle').textContent=`検索: ${q}`;
  const arr=sortEntries(db.filter(x=>(x.t+(x.r||'')+(x.c||'')+(x.b||'')).toLowerCase().includes(q)));
  renderList(arr);
}
function renderList(arr){
  $('cnt').textContent=`${arr.length}件`;
  $('list').innerHTML=arr.map(x=>`<div class="item" data-id="${x.id}" onpointerdown="startPress(this,'${x.id}')" onpointerup="endPress(this,'${x.id}')" onpointercancel="cancelPress(this)" onpointerleave="cancelPress(this)" onpointermove="movePress(this)"><div><b>${esc(x.t)}</b><span class="sub">${esc(x.r)}</span></div><span class="badge">${esc(x.c||'未分類')}</span></div>`).join('')||'<p class="sub" style="text-align:center;padding:28px">項目がありません</p>';
}
function startPress(el,id){longFired=false;el.dataset.sx=event.clientX;el.dataset.sy=event.clientY;clearTimeout(pressTimer);el.classList.add('pressing');pressTimer=setTimeout(()=>{longFired=true;el.classList.remove('pressing');const item=db.find(x=>x.id===id);if(item&&confirm(`「${item.t}」を削除しますか？`))removeEntry(id)},600)}
function movePress(el){if(Math.hypot(event.clientX-(+el.dataset.sx||0),event.clientY-(+el.dataset.sy||0))>12)cancelPress(el)}
function cancelPress(el){clearTimeout(pressTimer);el.classList.remove('pressing')}
function endPress(el,id){const wasLong=longFired;cancelPress(el);if(!wasLong)openView(id)}
function renderWiki(text,curBook){
  if(!text)return'（本文なし）';
  return text.split(/(\[\[[^\[\]]+\]\])/).map(p=>{
    const m=p.match(/^\[\[([^\[\]]+)\]\]$/);if(!m)return esc(p);const w=m[1].trim();
    const hit=db.find(i=>i.t===w&&(i.c||'未分類')===curBook)||db.find(i=>i.t===w);
    return hit?`<button class="wlink" onclick="jumpView('${hit.id}')">${esc(w)}</button>`:`<button class="wlink miss" data-t="${esc(w)}" data-b="${esc(curBook)}" onclick="openNewWithTitle(this.dataset.t,this.dataset.b)">${esc(w)}？</button>`;
  }).join('');
}
function renderBacklinks(entry){
  const re=new RegExp(`\\[\\[\\s*${entry.t.replace(/[.*+?^${}()|[\]\\]/g,'\\$&')}\\s*\\]\\]`);
  const refs=sortEntries(db.filter(x=>x.id!==entry.id&&re.test(x.b||'')));
  $('vBack').innerHTML=`<h3>被リンク (${refs.length})</h3>`+(refs.length?`<div class="bl-list">${refs.map(x=>`<button class="bl-chip" onclick="jumpView('${x.id}')">${esc(x.t)}<span class="sub">${esc(x.c||'未分類')}</span></button>`).join('')}</div>`:`<span class="sub">この項目を参照している記事はありません</span>`);
}
function syncHistBtn(){$('histB').style.display=hist.length?'inline-block':'none';$('histB').textContent=`← 履歴 (${hist.length})`}
function openView(id,pushFrom){
  const x=db.find(i=>i.id===id);if(!x)return;
  if(!pushFrom&&mode!=='view')returnMode=mode;
  if(pushFrom)hist.push(pushFrom);
  curId=id;const b=x.c||'未分類';
  $('vTitle').textContent=x.t;$('vMeta').textContent=`辞書: ${b}${x.r?' / 読み: '+x.r:''}`;
  $('vBody').innerHTML=renderWiki(x.b,b);renderBacklinks(x);syncHistBtn();
  setMode('view');scrollTo(0,0);
}
function jumpView(id){if(id===curId)return;openView(id,curId)}
function goHist(){const prev=hist.pop();if(!prev)return;openView(prev,null)}
function backFromView(){curId=null;hist=[];setMode(returnMode==='view'?'list':returnMode)}
function showToast(msg){$('toastMsg').textContent=msg;$('toast').style.display='flex';clearTimeout(toastTimer);toastTimer=setTimeout(()=>{$('toast').style.display='none'},6000)}
function removeEntry(id){
  const idx=db.findIndex(x=>x.id===id);if(idx<0)return;
  const [removed]=db.splice(idx,1);
  trash.unshift({...removed,deletedAt:Date.now()});saveTrash();
  hist=hist.filter(h=>h!==id);sync(true);
  if(mode==='menu')drawTrash();
  if(curId===id)backFromView();else draw();
  showToast(`「${removed.t}」を削除しました`);
}
function undoDelete(){
  const item=trash.shift();if(!item)return;
  const {deletedAt,...clean}=item;
  if(!db.some(x=>x.id===clean.id))db.push(clean);
  saveTrash();sync(true);$('toast').style.display='none';
  if(mode==='menu')drawTrash();draw();
}
function restoreTrash(id){
  const idx=trash.findIndex(x=>x.id===id);if(idx<0)return;
  const [item]=trash.splice(idx,1);const {deletedAt,...clean}=item;
  if(!db.some(x=>x.id===clean.id))db.push(clean);
  saveTrash();sync(true);drawTrash();draw();
}
function drawTrash(){
  $('trashCnt').textContent=trash.length;
  $('trashList').innerHTML=trash.length?trash.map(x=>`<div class="row" style="margin-bottom:6px"><span style="flex:1"><b>${esc(x.t)}</b><span class="sub">${esc(x.c||'未分類')}</span></span><button onclick="restoreTrash('${x.id}')">復元</button></div>`).join(''):'削除した項目はありません';
}
function openD(id){
  const x=id?db.find(i=>i.id===id):{id:'',t:'',r:'',c:book==='__ALL__'?'':book,b:''};
  $('fid').value=x.id;$('ft').value=x.t;$('fr').value=x.r;$('fc').value=x.c||'';$('fb').value=x.b||'';
  $('delB').style.display=id?'block':'none';$('dlg').style.display='flex';
}
function openNewWithTitle(title,cat){openD(null);$('ft').value=title;$('fc').value=cat||''}
function closeD(){$('dlg').style.display='none'}
function newId(){return Date.now().toString(36)+Math.random().toString(36).slice(2,5)}
function save(){
  const t=$('ft').value.trim();if(!t)return alert('見出し語を入力');
  const id=$('fid').value||newId(), now=Date.now(), prev=db.find(x=>x.id===id);
  const item={id,t,r:$('fr').value.trim(),c:$('fc').value.trim()||'未分類',b:$('fb').value,n:prev?.n||now,u:now};
  const i=db.findIndex(x=>x.id===id);i>=0?db[i]=item:db.push(item);
  sync(true);closeD();if(curId)openView(curId);else draw();
}
function delFromDlg(){const id=$('fid').value;if(!id)return;const item=db.find(x=>x.id===id);if(!item||!confirm(`「${item.t}」を削除しますか？`))return;closeD();removeEntry(id)}
function exp(){
  const a=document.createElement('a');
  a.href=URL.createObjectURL(new Blob([JSON.stringify(db,null,2)],{type:'application/json'}));
  a.download=`mypedia_${ymd()}.json`;a.click();
  meta.exportedAt=new Date().toISOString();saveMeta();drawMeta();
}
function imp(el){
  const f=el.files[0];if(!f)return;const r=new FileReader();
  r.onload=()=>{try{
    const d=JSON.parse(r.result);if(!Array.isArray(d))throw 0;
    const map=new Map(db.map(x=>[x.id,x]));let add=0,upd=0;
    for(const raw of d){
      if(!raw||!raw.t)continue;
      const old=map.get(raw.id);
      const item={id:/^[\w-]+$/.test(raw.id||'')?String(raw.id):newId(),t:String(raw.t),r:String(raw.r||''),c:String(raw.c||'未分類'),b:String(raw.b||''),n:raw.n||old?.n||Date.now(),u:raw.u||Date.now()};
      if(old)upd++;else add++;map.set(item.id,item);
    }
    db=[...map.values()];hist=hist.filter(h=>map.has(h));sync(true);if(curId&&map.has(curId))openView(curId);else draw();
    alert(`マージ完了（追加 ${add}件 / 更新 ${upd}件）`);
  }catch{alert('形式エラー')}};
  r.readAsText(f);el.value='';
}
setMode('shelf');
</script></body></html>
