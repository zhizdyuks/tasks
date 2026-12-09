## 1. Удаление прил. №1 и №3 из интерфейса

Что я сделал помимо прямой просьбы, проверьте, что это вам подходит:

- **Удалил панель «Диагностика качества».** Она проверяла точность, сопоставляя приложения друг с другом по общим кодам ЕК МТР. Для этого нужны минимум два приложения с кодами. Если остаётся одно прил. №2, панель всегда показывала бы «нужны минимум два приложения».
- **Удалил перекрёстную проверку по коду** (`crossCheck`, метки «код ✓» и «уточнено»). Она тоже сравнивала прил. №1 и №2.
- **Прил. №1 и №3 по-прежнему распознаются, но только чтобы их пропустить.** Если пользователь перетащит такой файл, он увидит «в сопоставлении не участвует — пропущен». Без этого опись с колонкой «Краткий текст материала» могла бы определиться как исходная таблица и тихо её подменить.
- Строка теперь хранит один список кандидатов (`row.cand`, `row.pick`, `row.note`), а не словарь по приложениям.

Шрифты и всё, что не упомянуто ниже, не меняются.

### HTML

```html
<!-- быстрые ссылки -->
<nav class="skip" aria-label="Быстрые ссылки"><a href="#afterTable">Пропустить таблицу</a></nav>

<!-- подзаголовок -->
<div class="tagline">исходные данные × нси · сопоставление мтр</div>

<!-- описание -->
<p class="sub">Загрузите исходную таблицу и приложение №2 (КСУ НСИ). Наименования сопоставляются ансамблем метрик — BM25, Дамерау-Левенштейн, Жаро-Уинклер, триграммный косинус — с раскрытием сокращений, разбором типоразмеров и артикулов и устойчивостью к смешению кириллицы с латиницей. Поверх работают взаимно однозначное назначение и калибровка процента на ваших исправлениях.</p>

<!-- подсказка в зоне загрузки -->
<span class="muted">исходная таблица и прил. №2 (КСУ НСИ) — в любом порядке</span>
```

В `.legend` удалите строку `<span><span class="tag">код ✓</span> …</span>`. Целиком удалите `<section class="panel" id="diagPanel">…</section>`.

### CSS

```css
/* было: th:nth-child(9), th:nth-child(12) */
thead tr.h th:nth-child(8){white-space:normal; min-width:200px}

/* в правиле table: min-width:1680px → */
table{border-collapse:separate; border-spacing:0; width:100%; min-width:1100px}
```

Блок `/* диагностика */` (`.diagcard`, `.faillist`, `.failrow`, `#diagBody`) теперь не используется, его можно удалить.

### Второй `<script>` (enhancer)

```js
var GROUP_AT={0:0,5:1};
// …
[7].forEach(function(k){   // было [8,11]
```

### Третий `<script>`: замените всё от раздела «3. РАСПОЗНАВАНИЕ ПРИЛОЖЕНИЙ» до `</script>`

Разделы 1 и 2 (чтение XLSX, матчер, обучение, `matchAll`, `describeDiff`, `hungarian`) остаются без изменений.

```js
/* ============================================================
   3. РАСПОЗНАВАНИЕ ПРИЛОЖЕНИЙ
   ============================================================ */
const KIND={SRC:'src', P2:'p2'};
// прил. №1 и №3 распознаются только чтобы явно их пропустить:
// иначе опись с колонкой «Краткий текст материала» приняли бы за исходную таблицу
const SKIPPED={
  p1:'прил. №1 (опись) в сопоставлении не участвует — пропущен',
  p3:'прил. №3 (остатки SAP) в сопоставлении не участвует — пропущен'
};
const low = s => String(s||'').toLowerCase().replace(/ё/g,'е').replace(/\s+/g,' ').trim();
const findRow=(rows,pred,limit)=>{ const n=Math.min(rows.length, limit||40); for(let i=0;i<n;i++) if(pred(rows[i].map(low), rows[i])) return i; return -1; };
const colWith=(hdr,...subs)=>hdr.findIndex(c=>subs.some(s=>low(c).includes(s)));

function detectKind(rows){
  const flat=rows.slice(0,45).map(r=>r.map(low).join('|')).join('\n');
  if(flat.includes('кртекстматериала')&&flat.includes('материал')) return 'p3';
  if(flat.includes('идентификационный код')&&flat.includes('полное наименование')) return KIND.P2;
  if(flat.includes('товарно')||flat.includes('инвентаризационная опись')||flat.includes('фактическое наличие')) return 'p1';
  if(flat.includes('дата просчета')||flat.includes('дата просчёта')) return KIND.SRC;
  if(flat.includes('краткий текст материала')) return KIND.SRC;
  return null;
}
function parseP2(rows){
  const h=findRow(rows,r=>r.some(c=>c.includes('полное наименование')));
  if(h<0) return [];
  const nameC=colWith(rows[h],'полное наименование');
  const codeC=colWith(rows[h],'идентификационный код');
  const items=[];
  for(let i=h+1;i<rows.length;i++){
    const r=rows[i]; if(!r||!r[nameC]) continue;
    items.push({name:r[nameC], code:String(r[codeC]||'').trim(), unit:'', row:i+1});
  }
  return items;
}
function parseSRC(rows){
  const h=findRow(rows,r=>r.some(c=>c.includes('краткий текст материала')));
  if(h<0) return [];
  const hdr=rows[h];
  const cName=colWith(hdr,'краткий текст материала');
  const cUnit=colWith(hdr,'ед.изм','ед. изм','ед изм');
  const cQty=colWith(hdr,'кол-во','количество');
  const cDate=colWith(hdr,'дата просчета','дата просчёта','дата');
  const items=[];
  for(let i=h+1;i<rows.length;i++){
    const r=rows[i]; if(!r||!String(r[cName]||'').trim()) continue;
    let d=r[cDate]||'';
    if(/^\d+(\.\d+)?$/.test(d) && +d>20000) d=excelDate(+d);
    else if(/^\d{4}-\d{2}-\d{2}/.test(d)) d=new Date(d).toLocaleDateString('ru-RU');
    items.push({name:r[cName], unit:r[cUnit]||'', qty:num(r[cQty]), date:d, row:i+1});
  }
  return items;
}
function num(v){
  if(v===''||v==null) return null;
  const n=parseFloat(String(v).replace(/\s/g,'').replace(',','.'));
  return isNaN(n)? null : n;
}
const fmt = n => n===null||n===undefined ? '' : (Math.abs(n)>=1000? n.toLocaleString('ru-RU',{maximumFractionDigits:3}) : String(+n.toFixed(3)));

/* ============================================================
   4. КОНВЕЙЕР СОПОСТАВЛЕНИЯ
   ============================================================ */
const STATE={files:{}, data:{}, rows:[], idx:null, manual:{}, assignNote:''};
const itemKey = c => (c.item.code||'')+'|'+c.item.name+'|'+(c.item.row||'');

function buildRows(){
  const src=STATE.data.src||[];
  STATE.idx=STATE.data.p2? buildIndex(STATE.data.p2) : null;
  STATE.rows=src.map((s,i)=>({i, src:s, cand:matchAll(s.name,s.unit,STATE.idx,6), pick:0, note:''}));
  applyGlobalAssignment();
}

/* глобальное назначение: венгерский алгоритм вместо построчного жадного выбора */
function applyGlobalAssignment(){
  STATE.assignNote='';
  const on=document.getElementById('globalAsg');
  if(!on||!on.checked) return;
  const rows=STATE.rows.filter(r=>r.cand.length && r.cand[0].score>=0.3);
  if(rows.length<2) return;
  if(rows.length>400){ STATE.assignNote='назначение пропущено: более 400 строк'; return; }
  const cols=[], colIdx=new Map();
  rows.forEach(r=>r.cand.forEach(c=>{
    const k=itemKey(c);
    if(!colIdx.has(k)){ colIdx.set(k, cols.length); cols.push(k); }
  }));
  const BIG=2, m=Math.max(cols.length, rows.length);
  const cost=rows.map(r=>{
    const line=new Array(m).fill(BIG);
    r.cand.forEach(c=>{ line[colIdx.get(itemKey(c))]=1-c.score; });
    return line;
  });
  const asg=hungarian(cost);
  let moved=0;
  rows.forEach((r,i)=>{
    const j=asg[i]; if(j<0||j>=cols.length) return;
    const pos=r.cand.findIndex(c=>itemKey(c)===cols[j]);
    if(pos>0 && r.cand[pos].score>=0.35){
      r.pick=pos; moved++;
      r.note=(r.note? r.note+'; ':'')+'выбрано глобальным назначением';
    }
  });
  if(moved) STATE.assignNote='переназначено строк — '+moved;
}

function chosen(row){
  const key=STATE.manual[row.i];
  if(key==='-1') return null;
  if(key!==undefined){
    const hit=row.cand.find(c=>itemKey(c)===key);
    if(hit) return hit;
  }
  return row.cand[row.pick]||null;
}
// пересчёт оценок после обучения — без повторного разбора строк
function rescoreLearned(){
  const k=learnWeight();
  for(const row of STATE.rows){
    for(const c of row.cand){
      const p=learnedProb(c.d,c.unitOk);
      c.score = (p===null)? c.base : (1-k)*c.base+k*p;
      c.calibrated = p!==null;
    }
    row.cand.sort((x,y)=>y.score-x.score);
    row.pick=0; row.note='';
  }
  applyGlobalAssignment();
}

/* ============================================================
   5. ОТРИСОВКА
   ============================================================ */
const $ = s => document.querySelector(s);
const el=(t,c,txt)=>{const e=document.createElement(t); if(c)e.className=c; if(txt!==undefined)e.textContent=txt; return e;};
const pct = s => Math.round(s*100);
function chipCls(p){ const thr=+$('#thr').value; return p>=85?'ok': p>=Math.min(thr,50)?'warn':'bad'; }

function renderSlots(){
  const box=$('#slots'); box.innerHTML='';
  [[KIND.SRC,'Исходные данные'],[KIND.P2,'Прил. №2 · КСУ НСИ']].forEach(([k,label])=>{
    const f=STATE.files[k], d=STATE.data[k];
    const s=el('div','slot'+(f?' filled':''));
    s.append(el('div','k',label));
    if(f){ s.append(el('div','n',f)); s.append(el('div','m', d? d.length+' поз.' : 'нет строк')); }
    else s.append(el('div','n empty','не загружено'));
    box.append(s);
  });
}
function renderHead(){
  $('#tbl thead').innerHTML=`
  <tr class="g">
    <th colspan="5">Исходные данные</th>
    <th colspan="3" class="grp">Данные из КСУ НСИ (прил. №2)</th>
  </tr>
  <tr class="h">
    <th>№</th><th>Краткий текст материала</th><th>Ед. изм.</th><th>Кол-во</th><th>Дата просчёта</th>
    <th class="grp">ЕК МТР</th><th>Полное наименование</th><th>Различия в данных, точность совпадения</th>
  </tr>`;
}
function matchCell(row, td){
  const list=row.cand, c=chosen(row);
  if(!c || c.score<0.28){
    td.append(el('span','muted','—'));
  } else {
    const p=pct(c.score);
    const line=el('div');
    line.append(el('span','chip '+chipCls(p), p+'%'));
    if(c.calibrated) line.append(el('span','tag','калибр.'));
    td.append(line);
    const bar=el('div','bar'); const fill=el('i'); fill.style.width=Math.max(3,p)+'%'; bar.append(fill); td.append(bar);
    td.append(el('div','diff', describeDiff(row.src.unit, c) + (row.note? ' · '+row.note:'')));
  }
  if(!list.length) return;
  const sel=el('select','pick');
  list.forEach(x=>{
    const o=el('option',null, pct(x.score)+'% · '+(x.item.code?x.item.code+' · ':'')+x.item.name.slice(0,70));
    o.value=itemKey(x); sel.append(o);
  });
  const none=el('option',null,'— нет соответствия —'); none.value='-1'; sel.append(none);
  sel.value = c? itemKey(c) : '-1';
  sel.addEventListener('change',()=>{
    STATE.manual[row.i]=sel.value;
    const picked=list.find(x=>itemKey(x)===sel.value)||null;
    addSamples(picked, list.filter(x=>x!==picked));      // ваш выбор — размеченная пара
    rescoreLearned();
    render();
  });
  td.append(sel);
}
function render(){
  renderSlots();
  const tb=$('#tbl tbody'); tb.innerHTML='';
  const thr=+$('#thr').value; $('#thrVal').textContent=thr+'%';
  const q=low($('#q').value), onlyFlag=$('#onlyFlag').checked;
  $('#learnState').textContent = LEARN.trained
    ? 'обучено на '+LEARN.trained+' примерах · вклад в оценку '+Math.round(learnWeight()*100)+'%'
    : (LEARN.samples.length? 'накоплено примеров: '+LEARN.samples.length+' из 8, нужных для калибровки' : 'профиль обучения пуст');
  $('#asgNote').textContent = STATE.assignNote||'';
  if(!STATE.rows.length){
    $('#stats').innerHTML='';
    tb.innerHTML='<tr><td colspan="8"><div class="empty-state">Загрузите исходную таблицу и приложение №2 — итоговая таблица соберётся автоматически.</div></td></tr>';
    $('#xlsxBtn').disabled=$('#csvBtn').disabled=true;
    return;
  }
  renderHead();
  let ok=0, mid=0, bad=0, manual=0;
  const visible=[];
  for(const row of STATE.rows){
    const c=chosen(row);
    const p=c? pct(c.score) : 0;
    const flagged = p < thr;
    if(p>=85) ok++; else if(p>=50) mid++; else bad++;
    const isManual = STATE.manual[row.i]!==undefined;
    if(isManual) manual++;
    if(onlyFlag && !flagged) continue;
    if(q){
      const hay=low([row.src.name, c&&c.item.name, c&&c.item.code].join(' '));
      if(!hay.includes(q)) continue;
    }
    visible.push({row, c, flagged, isManual});
  }
  for(const {row,c,flagged,isManual} of visible){
    const tr=el('tr', isManual? 'manual' : (flagged?'flagged':''));
    tr.append(el('td','n muted', String(row.i+1)));
    tr.append(el('td','name', row.src.name));
    tr.append(el('td',null, row.src.unit||''));
    tr.append(el('td','n', fmt(row.src.qty)));
    tr.append(el('td','n muted', row.src.date||''));
    tr.append(el('td','code grp', c? (c.item.code||'—') : '—'));
    tr.append(el('td','name', c? c.item.name : ''));
    const d=el('td'); tr.append(d); matchCell(row,d);
    tb.append(tr);
  }
  if(!visible.length) tb.innerHTML='<tr><td colspan="8"><div class="empty-state">Нет строк, удовлетворяющих фильтру.</div></td></tr>';
  const st=$('#stats'); st.innerHTML='';
  const add=(v,l,cls)=>{ const s=el('div','stat '+(cls||'')); s.append(el('div','v',String(v))); s.append(el('div','l',l)); st.append(s); };
  add(STATE.rows.length,'позиций в исходных данных');
  add(ok,'подтверждено (≥85%)','ok');
  add(mid,'к проверке (50–84%)','warn');
  add(bad,'не найдено (<50%)','bad');
  add(manual,'выбрано вручную');
  $('#xlsxBtn').disabled=$('#csvBtn').disabled=false;
}

/* ============================================================
   6. ВЫГРУЗКА И ПРОФИЛЬ ОБУЧЕНИЯ
   ============================================================ */
function exportRows(){
  return STATE.rows.map(row=>{
    const c=chosen(row);
    return [
      row.i+1, row.src.name, row.src.unit||'', row.src.qty, row.src.date||'',
      c? (c.item.code||'') : '', c? c.item.name : '',
      c? describeDiff(row.src.unit,c)+' · '+pct(c.score)+'%' : 'соответствие не найдено'
    ];
  });
}
const HDR2=['№','Краткий текст материала','Ед. изм.','Кол-во','Дата просчёта',
  'ЕК МТР','Полное наименование','Различия в данных, точность совпадения'];
const HDR1=['Исходные данные','','','','','Данные из КСУ НСИ (прил. №2)','',''];

function say(msg,bad){
  const el=document.getElementById('saveMsg'); if(!el) return;
  el.textContent=msg||''; el.style.color = bad? 'var(--bad)' : 'var(--ink-3)';
}
async function download(blob,name){
  let api=null;
  try{ if(window.claude&&window.claude.use) api=await window.claude.use('downloads'); }catch(e){}
  if(api){
    try{ await api.save({filename:name, data:blob}); say('Файл сохранён: '+name); return; }
    catch(err){
      const code=(err&&err.code)||'unavailable';
      if(code==='declined'){ say('Сохранение отменено'); return; }
      if(code==='rejected_extension'||code==='extension_not_enabled'){
        say('В опубликованной версии формат .'+name.split('.').pop()+' сохранить нельзя. Выгрузите CSV — он открывается в Excel, — либо используйте автономный файл инструмента.', true);
        return;
      }
      if(code==='rate_limited'){ say('Идёт другое сохранение, повторите через секунду.', true); return; }
      say('Не удалось сохранить файл: '+code, true); return;
    }
  }
  const a=document.createElement('a'); a.href=URL.createObjectURL(blob); a.download=name;
  document.body.append(a); a.click(); a.remove(); setTimeout(()=>URL.revokeObjectURL(a.href),4000);
  say('Файл выгружен: '+name);
}
$('#csvBtn').addEventListener('click',()=>{
  const esc=v=>'"'+String(v===null||v===undefined?'':v).replace(/"/g,'""')+'"';
  const lines=[HDR1.map(esc).join(';'),HDR2.map(esc).join(';'),...exportRows().map(r=>r.map(esc).join(';'))];
  download(new Blob(['\uFEFF'+lines.join('\r\n')],{type:'text/csv;charset=utf-8'}),'мэппинг_МТР.csv');
});

/* --- минимальный писатель XLSX (ZIP без сжатия + CRC32) --- */
const CRC_TABLE=(()=>{const t=new Uint32Array(256);for(let n=0;n<256;n++){let c=n;for(let k=0;k<8;k++)c=c&1?0xEDB88320^(c>>>1):c>>>1;t[n]=c>>>0;}return t;})();
function crc32(u8){ let c=0xFFFFFFFF; for(let i=0;i<u8.length;i++) c=CRC_TABLE[(c^u8[i])&0xFF]^(c>>>8); return (c^0xFFFFFFFF)>>>0; }
function zipStore(files){
  const enc=new TextEncoder(); const chunks=[]; const central=[]; let offset=0;
  for(const [name,text] of files){
    const nameB=enc.encode(name), data= text instanceof Uint8Array? text : enc.encode(text);
    const crc=crc32(data);
    const lh=new Uint8Array(30+nameB.length); const dv=new DataView(lh.buffer);
    dv.setUint32(0,0x04034b50,true); dv.setUint16(4,20,true); dv.setUint16(6,0x0800,true);
    dv.setUint32(14,crc,true); dv.setUint32(18,data.length,true); dv.setUint32(22,data.length,true);
    dv.setUint16(26,nameB.length,true);
    lh.set(nameB,30);
    chunks.push(lh,data);
    const ch=new Uint8Array(46+nameB.length); const cv=new DataView(ch.buffer);
    cv.setUint32(0,0x02014b50,true); cv.setUint16(4,20,true); cv.setUint16(6,20,true); cv.setUint16(8,0x0800,true);
    cv.setUint32(16,crc,true); cv.setUint32(20,data.length,true); cv.setUint32(24,data.length,true);
    cv.setUint16(28,nameB.length,true); cv.setUint32(42,offset,true);
    ch.set(nameB,46);
    central.push(ch);
    offset += lh.length + data.length;
  }
  let cdSize=0; central.forEach(c=>cdSize+=c.length);
  const end=new Uint8Array(22); const ev=new DataView(end.buffer);
  ev.setUint32(0,0x06054b50,true); ev.setUint16(8,central.length,true); ev.setUint16(10,central.length,true);
  ev.setUint32(12,cdSize,true); ev.setUint32(16,offset,true);
  return new Blob([...chunks,...central,end],{type:'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet'});
}
const xesc = s => String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');
function sheetXml(rows){
  const colLetter=i=>{ let s='',n=i+1; while(n>0){ const r=(n-1)%26; s=String.fromCharCode(65+r)+s; n=Math.floor((n-1)/26);} return s; };
  let xml='<?xml version="1.0" encoding="UTF-8" standalone="yes"?>'+
    '<worksheet xmlns="http://schemas.openxmlformats.org/spreadsheetml/2006/main"><cols>'+
    '<col min="1" max="1" width="5"/><col min="2" max="2" width="42"/><col min="3" max="3" width="9"/><col min="4" max="4" width="10"/><col min="5" max="5" width="13"/>'+
    '<col min="6" max="6" width="12"/><col min="7" max="7" width="52"/><col min="8" max="8" width="46"/></cols><sheetData>';
  rows.forEach((r,ri)=>{
    xml+='<row r="'+(ri+1)+'">';
    r.forEach((v,ci)=>{
      if(v===''||v===null||v===undefined) return;
      const ref=colLetter(ci)+(ri+1);
      if(typeof v==='number' && isFinite(v)) xml+='<c r="'+ref+'" s="'+(ri<2?1:0)+'"><v>'+v+'</v></c>';
      else xml+='<c r="'+ref+'" t="inlineStr" s="'+(ri<2?1:0)+'"><is><t xml:space="preserve">'+xesc(v)+'</t></is></c>';
    });
    xml+='</row>';
  });
  xml+='</sheetData><mergeCells count="2"><mergeCell ref="A1:E1"/><mergeCell ref="F1:H1"/></mergeCells></worksheet>';
  return xml;
}
$('#xlsxBtn').addEventListener('click',()=>{
  const rows=[HDR1,HDR2,...exportRows()];
  const files=[
    ['[Content_Types].xml','<?xml version="1.0" encoding="UTF-8" standalone="yes"?><Types xmlns="http://schemas.openxmlformats.org/package/2006/content-types"><Default Extension="rels" ContentType="application/vnd.openxmlformats-package.relationships+xml"/><Default Extension="xml" ContentType="application/xml"/><Override PartName="/xl/workbook.xml" ContentType="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet.main+xml"/><Override PartName="/xl/worksheets/sheet1.xml" ContentType="application/vnd.openxmlformats-officedocument.spreadsheetml.worksheet+xml"/><Override PartName="/xl/styles.xml" ContentType="application/vnd.openxmlformats-officedocument.spreadsheetml.styles+xml"/></Types>'],
    ['_rels/.rels','<?xml version="1.0" encoding="UTF-8" standalone="yes"?><Relationships xmlns="http://schemas.openxmlformats.org/package/2006/relationships"><Relationship Id="rId1" Type="http://schemas.openxmlformats.org/officeDocument/2006/relationships/officeDocument" Target="xl/workbook.xml"/></Relationships>'],
    ['xl/workbook.xml','<?xml version="1.0" encoding="UTF-8" standalone="yes"?><workbook xmlns="http://schemas.openxmlformats.org/spreadsheetml/2006/main" xmlns:r="http://schemas.openxmlformats.org/officeDocument/2006/relationships"><sheets><sheet name="Мэппинг" sheetId="1" r:id="rId1"/></sheets></workbook>'],
    ['xl/_rels/workbook.xml.rels','<?xml version="1.0" encoding="UTF-8" standalone="yes"?><Relationships xmlns="http://schemas.openxmlformats.org/package/2006/relationships"><Relationship Id="rId1" Type="http://schemas.openxmlformats.org/officeDocument/2006/relationships/worksheet" Target="worksheets/sheet1.xml"/><Relationship Id="rId2" Type="http://schemas.openxmlformats.org/officeDocument/2006/relationships/styles" Target="styles.xml"/></Relationships>'],
    ['xl/styles.xml','<?xml version="1.0" encoding="UTF-8" standalone="yes"?><styleSheet xmlns="http://schemas.openxmlformats.org/spreadsheetml/2006/main"><fonts count="2"><font><sz val="11"/><name val="Calibri"/></font><font><b/><sz val="11"/><name val="Calibri"/></font></fonts><fills count="3"><fill><patternFill patternType="none"/></fill><fill><patternFill patternType="gray125"/></fill><fill><patternFill patternType="solid"><fgColor rgb="FFE8EDEC"/><bgColor indexed="64"/></patternFill></fill></fills><borders count="1"><border><left/><right/><top/><bottom/><diagonal/></border></borders><cellStyleXfs count="1"><xf numFmtId="0" fontId="0" fillId="0" borderId="0"/></cellStyleXfs><cellXfs count="2"><xf numFmtId="0" fontId="0" fillId="0" borderId="0" xfId="0" applyAlignment="1"><alignment vertical="top" wrapText="1"/></xf><xf numFmtId="0" fontId="1" fillId="2" borderId="0" xfId="0" applyFont="1" applyFill="1" applyAlignment="1"><alignment horizontal="center" vertical="center" wrapText="1"/></xf></cellXfs></styleSheet>'],
    ['xl/worksheets/sheet1.xml', sheetXml(rows)]
  ];
  download(zipStore(files),'мэппинг_МТР.xlsx');
});

// профиль обучения — обычный JSON-файл, хранится у вас, не в браузере
$('#profSave').addEventListener('click',()=>{
  const data={version:1, samples:LEARN.samples, w:LEARN.w, keys:FEAT_KEYS};
  download(new Blob([JSON.stringify(data)],{type:'application/json'}),'профиль_обучения_МТР.json');
});
$('#profLoad').addEventListener('click',()=>$('#profInput').click());
$('#profInput').addEventListener('change',async e=>{
  const f=e.target.files[0]; if(!f) return;
  try{
    const d=JSON.parse(await f.text());
    if(!Array.isArray(d.samples)) throw new Error('в файле нет примеров');
    LEARN.samples=d.samples; LEARN.w=Array.isArray(d.w)? d.w : null;
    trainLearner();
    if(STATE.rows.length){ rescoreLearned(); }
    render();
    say('Профиль загружен: примеров — '+LEARN.samples.length);
  }catch(err){ say('Не удалось прочитать профиль: '+err.message, true); }
  e.target.value='';
});

/* ============================================================
   7. ЗАГРУЗКА ФАЙЛОВ И УПРАВЛЕНИЕ
   ============================================================ */
async function handleFiles(list){
  const errs=[], skipped=[];
  for(const file of list){
    try{
      const sheets=await readWorkbook(await file.arrayBuffer());
      let placed=false, skip=null;
      for(const sh of sheets){
        const kind=detectKind(sh.rows);
        if(!kind) continue;
        if(SKIPPED[kind]){ skip=SKIPPED[kind]; continue; }   // другой лист книги может оказаться нужным
        const parsed = kind===KIND.P2? parseP2(sh.rows) : parseSRC(sh.rows);
        if(!parsed.length) continue;
        STATE.files[kind]=file.name; STATE.data[kind]=parsed; placed=true;
        break;
      }
      if(!placed){
        if(skip) skipped.push(file.name+' — '+skip);
        else errs.push(file.name+' — не удалось определить тип приложения');
      }
    }catch(e){ errs.push(file.name+' — '+e.message); }
  }
  STATE.manual={};
  if(STATE.data.src) buildRows(); else STATE.rows=[];
  render();
  const msgs=[...errs, ...skipped];
  $('#fileHint').textContent = msgs.length? msgs.join(' · ') : 'Файлы обработаны в браузере, никуда не отправлялись';
  $('#fileHint').style.color = errs.length? 'var(--bad)' : 'var(--ink-3)';
}
const drop=$('#drop');
['dragenter','dragover'].forEach(ev=>drop.addEventListener(ev,e=>{e.preventDefault(); drop.classList.add('hot');}));
['dragleave','drop'].forEach(ev=>drop.addEventListener(ev,e=>{e.preventDefault(); drop.classList.remove('hot');}));
drop.addEventListener('drop',e=>handleFiles([...e.dataTransfer.files]));
$('#pickBtn').addEventListener('click',()=>$('#fileInput').click());
$('#fileInput').addEventListener('change',e=>handleFiles([...e.target.files]));
$('#thr').addEventListener('input',render);
$('#onlyFlag').addEventListener('change',render);
$('#q').addEventListener('input',render);
$('#globalAsg').addEventListener('change',()=>{
  for(const r of STATE.rows){ r.pick=0; r.note=''; }
  applyGlobalAssignment(); render();
});
$('#resetBtn').addEventListener('click',()=>{ STATE.files={}; STATE.data={}; STATE.rows=[]; STATE.manual={};
  $('#fileInput').value=''; render(); });

/* демонстрационный набор — фрагменты реальных приложений */
const DEMO={
  src:[{name:'Уголок 50х50х5',unit:'т',qty:0.8,date:'09.07.2026'},
       {name:'Розетка Nikomax',unit:'шт',qty:1,date:'09.07.2026'},
       {name:'Фиксатор NILED BIC-50.90',unit:'шт',qty:1,date:'09.07.2026'},
       {name:'Лента сигнальная ЛСЭ 450',unit:'шт',qty:2,date:'09.07.2026'},
       {name:'Клемма заземления FC37303, DKC',unit:'шт',qty:4,date:'09.07.2026'}],
  p2:[{name:'Уголок равнополочный горячекатаный 50х50х5 ГОСТ 8509-93 09Г2С ГОСТ 19281-2014',code:'665282',unit:'',row:1},
      {name:'Корпус розетки настенной, 2 порта, со шторками, цвет белый, NMC-MB2P-ST-WT, Nikomax',code:'840911',unit:'',row:2},
      {name:'Фиксатор дистанционный NILED BIC-50.90',code:'783766',unit:'',row:3},
      {name:'Лента сигнальная Электра ЛСЭ 450 с логотипом Осторожно кабель, цвет красный, 0,45х100 м ТУ 2245-002-21696750-2002',code:'944788',unit:'',row:4},
      {name:'Клемма заземления FC37303, DKC',code:'987098',unit:'',row:5}]
};
$('#demoBtn').addEventListener('click',()=>{
  STATE.data={src:DEMO.src, p2:DEMO.p2};
  STATE.files={src:'демо · исходные данные.xlsx', p2:'демо · прил. №2.xlsx'};
  STATE.manual={}; buildRows(); render();
});
render();
</script>
```

В CSV-выгрузке я заменил невидимый символ BOM в исходнике на `'\uFEFF'`. Это тот же байт, но такой символ может пропасть при копировании из чата.

## 2. Код-ревью

**В целом:** для инструмента в одном файле, без зависимостей и без сети, код хороший. Свои чтение и запись XLSX работают. Матчер продуман: признаки разбиты по смыслу (головное слово, артикулы, типоразмеры, бренды), есть блокинг по триграммам. Внимание к доступности выше обычного. Есть системные слабости, они ниже по убыванию важности.

**Корректность результата**
- **Процент не является вероятностью, хотя называется «порогом достоверности».** Это взвешенная сумма с весами, подобранными вручную (`PRIOR`), бонусами и степенью `^0.72`, которая завышает средние значения. Единственным механизмом, который проверял точность, была диагностика. Без прил. №1 и №3 метрики качества не осталось. Стоит собрать небольшой эталон (50–100 строк исходника с вручную проставленными кодами НСИ) и считать по нему top-1 и MRR.
- **Строки исходника с одним и тем же материалом.** Венгерский алгоритм требует, чтобы одна позиция НСИ досталась одной строке. В инвентаризационных данных один материал часто встречается несколько раз (разные даты или партии). Тогда второй строке принудительно достанется худший кандидат. Для сценария «исходник → справочник НСИ» назначение «многие к одному» обычно правильнее, и я бы выключил галочку по умолчанию.
- **Назначение может молча оставить дубли.** Если алгоритм отдаёт строке столбец, которого нет среди её кандидатов (стоимость `BIG`), `findIndex` возвращает -1, и строка остаётся на `pick=0`. Этот кандидат может совпадать с кандидатом другой строки.
- **Назначение не учитывает ручной выбор.** После того как пользователь выбрал позицию вручную, пересчёт может назначить ту же позицию другой строке. Ручные пары нужно фиксировать в матрице.
- **Ниже 28% в колонке процента стоит «—», но в колонках «ЕК МТР» и «Полное наименование» всё равно показан кандидат, и он же уходит в выгрузку.** Пользователь может принять несопоставленную позицию за найденную.
- **Синонимы.** Пары `['гост','ту']` дают 0,95, хотя это разные типы документов, и сходство завышается. Пары `['м','метр']`, `['т','тонна']` не срабатывают никогда: однобуквенные токены отбрасываются условием `t.length>=2`.
- **Единица измерения не участвует в сопоставлении.** `parseP2` ставит `unit:''`, поэтому теперь, когда остался только НСИ, проверки единицы нет. Если в выгрузке КСУ НСИ есть колонка единицы, её стоит читать.
- **Цвет чипа и статистика расходятся.** При пороге ниже 50 `chipCls` красит 30–49% как «проверить», а статистика и легенда считают эти строки «не найдено».

**Производительность**
- Весь расчёт идёт в основном потоке: для каждой строки до 600 вызовов `scorePair`, каждый с попарным `dlev` по словам. На нескольких тысячах строк вкладка зависнет без индикации. Лучше вынести расчёт в Web Worker и показывать прогресс.
- `render()` полностью перестраивает таблицу на каждое нажатие клавиши в поиске и на каждый шаг ползунка, а MutationObserver затем повторно обходит каждую строку. Нужен debounce поиска, а для больших таблиц виртуализация или постраничный вывод. Удалённый `sapFor` ещё и вызывал `matchAll` по прил. №3 на каждой перерисовке, так что эта правка интерфейс заметно ускоряет.

**Надёжность и данные**
- **Ручная работа теряется:** `handleFiles` сбрасывает `STATE.manual` при любой догрузке файла, даже если исходник не менялся.
- **Обучение:** повторный выбор в одном и том же списке каждый раз добавляет новые примеры, и метки могут противоречить друг другу. Профиль из JSON загружается без проверки длины векторов и версии. Битый файл даст `NaN` в весах.
- **XLSX-выгрузка:** `xesc` не вычищает управляющие символы (`\x00–\x1F`). Если такой символ есть в исходном файле, итоговый XLSX не откроется.
- **CSV:** значения, начинающиеся с `= + - @`, Excel выполнит как формулы. При внутренних файлах риск низкий, но экранирование стоит одной строки.
- **Чтение XLSX:** ZIP64 не поддерживается. `<t>` внутри фонетических блоков `rPh` склеивается с текстом. Числа вида `1.234,56` разбираются неверно.

**Сопровождаемость**
- **Enhancer привязан к номерам столбцов** (`GROUP_AT`, `[8,11]`, `nth-child(9)` в CSS). Именно поэтому для этой правки понадобились изменения в трёх местах. Подписи `data-label`, слова в чипах и флаг лучше выводить прямо в `render()`, а MutationObserver убрать.
- **Тёмная тема описана дважды** (через media query и через `[data-theme="dark"]`). Скрипт темы всегда выставляет `data-theme`, поэтому вкладка не следит за сменой системной темы. Вынести общий набор переменных можно одним селектором.
- **Тестов нет.** Для матчера это главный риск: любая правка весов или регулярного выражения может незаметно ухудшить качество. Хватит небольшого набора пар «наименование → ожидаемый код», который прогоняется в консоли.

Первым делом я бы исправил показ несопоставленного кандидата в колонках кода и наименования, назначение 1:1 при дублях в исходнике и сброс ручных выборов при догрузке файла. Эти три проблемы прямо искажают итоговую таблицу.
