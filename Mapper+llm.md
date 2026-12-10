Я понял «Light llm» как LiteLLM, прокси с OpenAI-совместимым API. Если вы имели в виду что-то другое, скажите.

Отдаёт ли сервер logprobs и эмбеддинги, страница проверяет сама кнопкой «Проверить подключение», поэтому я сразу встроил оба пункта.

## Что добавлено

- **Эмбеддинги** (если на сервере есть модель эмбеддингов). Они дают отбор кандидатов по смыслу: к триграммному отбору добавляются 50 ближайших позиций по косинусу. Кроме того, это новый признак `emb` в оценке и в обучении на ваших исправлениях. Косинус нормируется на средний косинус случайной пары справочника, поэтому шкала не зависит от модели. Если сходство по смыслу высокое, штраф за несовпадение головного слова снимается. Так «Розетка» находит «Корпус розетки». Векторы кэшируются в браузере (IndexedDB), повторный расчёт их не запрашивает.
- **Судья для серой зоны.** Кнопка запускает модель только для строк с оценкой 40–84%, для строк, где у двух лучших кандидатов разница меньше 5 п.п., и для конфликтов назначения. Модель отвечает одной цифрой. Каждую строку она проверяет дважды, с вариантами в разном порядке, и выбор засчитывается только при совпадении ответов. Выбор отклоняется, если у варианта другая единица измерения, типоразмер или артикул. Если сервер отдаёт logprobs, по ним считается уверенность, и строка с уверенностью ниже 60% остаётся на проверке. Выбор модели помечается тегом «LLM» и **не меняет процент**. Ручной выбор всегда важнее выбора модели.
- **Примеры в промпте.** В промпт добавляются 2 ваших ручных выбора по самым похожим позициям. Для этого обучающие примеры теперь хранят текст. Старые профили загружаются, но примеры из них появятся только после новых ручных выборов.
- Если модель недоступна или ответила с ошибкой, всё работает как раньше. После трёх ошибок подряд без единого успешного ответа судья останавливается.

## Настройка LiteLLM

- Ключ лучше выпустить отдельный (virtual key), с доступом только к этим двум моделям. Он хранится в `sessionStorage` и стирается при закрытии вкладки.
- Модель эмбеддингов нужно добавить в `model_list`, например `bge-m3` через Ollama. Qwen и Llama как модели эмбеддингов работают плохо, это поле лучше оставить пустым, если отдельной модели нет. Судья без эмбеддингов работает.
- Для Qwen3 к промпту добавляется `/no_think`, а блок `<think>` вырезается из ответа. Если модель всё равно начинает рассуждать, ответ не распознаётся, и в строке будет пометка «ответ не распознан».
- Ошибка «сервер недоступен или блокирует запросы (CORS)» обычно значит неверный адрес. Ещё одна причина: страница открыта по https, а прокси работает по http на другой машине.

## HTML

В `<main>` после `#resultPanel`:

```html
<section class="panel" id="llmPanel">
  <div class="hd"><h2>Локальная LLM</h2><span class="muted" id="llmState" role="status" aria-live="polite">не подключена</span></div>
  <div class="bd" style="display:flex; flex-direction:column; gap:16px">
    <div class="controls">
      <label class="f">Адрес LiteLLM <input type="text" id="llmUrl" class="txt" placeholder="http://localhost:4000"></label>
      <label class="f">Ключ <input type="password" id="llmKey" class="txt" autocomplete="off" placeholder="sk-…"></label>
      <label class="f">Модель-судья <input type="text" id="llmChat" class="txt" list="llmModels" placeholder="qwen3-8b"></label>
      <label class="f">Модель эмбеддингов <input type="text" id="llmEmb" class="txt" list="llmModels" placeholder="необязательно"></label>
      <datalist id="llmModels"></datalist>
      <button class="btn" id="llmTest" type="button">Проверить подключение</button>
    </div>
    <div class="toolbar">
      <label class="f"><input type="checkbox" id="llmEmbOn"> учитывать эмбеддинги при сопоставлении</label>
      <span class="grow"></span>
      <button class="btn primary" id="llmJudge" type="button" disabled>Проверить серую зону через LLM</button>
    </div>
    <p class="sub" style="margin:0">Судья смотрит только строки с оценкой 40–84%, близкие пары кандидатов и конфликты назначения. Каждая строка проверяется дважды с разным порядком вариантов. Выбор, противоречащий единице, типоразмеру или артикулу, отклоняется. Выбор модели помечается тегом LLM и не меняет процент совпадения.</p>
  </div>
</section>
```

## CSS

```css
input.txt{min-height:42px; min-width:200px; padding:10px 14px; font-size:var(--fz-14); background:var(--fill-tertiary); border:1.5px solid transparent; border-radius:var(--rad); color:var(--label-primary); transition:border-color 140ms ease, background 140ms ease}
input.txt:hover{background:var(--fill-secondary)}
input.txt:focus{border-color:var(--accent)}
input.txt:focus:not(:focus-visible){outline:none}
@media (max-width:720px){ input.txt{min-width:0; width:100%} }
```

## Третий `<script>`: правки существующего кода

**Раздел 2, `scorePair`.** После строки `parts.tri=cosine(a.tri,b.tri);` добавьте:

```js
  // эмбеддинг: косинус, отнормированный на средний косинус случайной пары справочника
  parts.emb = (a.vec && b.vec && index.embBase!=null)
    ? Math.max(0,Math.min(1,(dot(a.vec,b.vec)-index.embBase)/(1-index.embBase))) : null;
```

Строку штрафа за головное слово замените на:

```js
  if(parts.head!==null && parts.head<.35 && !strongCode && !(parts.emb!==null && parts.emb>.6)) score*=.6;
```

`PRIOR`:

```js
const PRIOR={head:.26, words:.30, codes:.20, dims:.11, brands:.05, tri:.08, emb:.15};
```

**Обучение.** Замените `FEAT_KEYS`, `featVec` и `addSamples`. В `trainLearner` замените только строку с начальными весами:

```js
const FEAT_KEYS=['head','words','codes','dims','brands','tri','unit','emb'];
function featVec(d, unitOk){
  const p=d.parts;
  return [p.head??0.5, p.words??0.5, p.codes??0.5, p.dims??0.5, p.brands??0.5, p.tri??0, unitOk===false?0:1, p.emb??0.5];
}
// в trainLearner:
  let w=LEARN.w? LEARN.w.slice() : [1.6,1.8,1.2,0.7,0.4,0.5,0.6,1.0, -2.6];   // последний — сдвиг

function addSamples(k, q, chosenCand, others){
  LEARN.samples=LEARN.samples.filter(s=>s.k!==k);
  if(chosenCand) LEARN.samples.push({x:featVec(chosenCand.d, chosenCand.unitOk), y:1, k,
    t:{q:String(q).slice(0,200), a:String(chosenCand.item.name).slice(0,200)}});   // текст — для примеров в промпте LLM
  for(const o of others.slice(0,3)) LEARN.samples.push({x:featVec(o.d,o.unitOk), y:0, k});
  if(LEARN.samples.length>4000) LEARN.samples=LEARN.samples.slice(-4000);
  trainLearner();
}
```

**`matchAll`** целиком:

```js
function matchAll(af, su, index, topN, cap){
  if(!index || !index.items.length) return [];
  let pool=blockCandidates(index, af, cap||600);
  if(pool && af.vec && index.emb){            // добавляем ближайших по смыслу, даже без общих триграмм
    const s=new Set(pool); for(const i of embTop(index, af.vec, 50)) s.add(i); pool=[...s];
  }
  const out=[];
  if(pool) for(const i of pool) out.push(scoreCand(af,su,index.items[i],index));
  else for(const it of index.items) out.push(scoreCand(af,su,it,index));
  out.sort((x,y)=>y.score-x.score);
  return out.slice(0, topN||6);
}
```

**Раздел 4.** Замените `STATE`, `buildRows`, `updateBusy` и `chosen`:

```js
const STATE={files:{}, data:{}, rows:[], idx:null, idxSrc:null, manual:{}, llm:{}, assignNote:'', lostManual:0, building:0, busy:false, page:PAGE};

async function buildRows(){
  const token=++STATE.building; STATE.busy=true; STATE.llm={}; updateBusy();
  const tick=makeTick(token);
  try{
    const p2=STATE.data.p2||null;
    if(STATE.idxSrc!==p2){
      const idx= p2? await buildIndex(p2,tick) : null;
      if(token!==STATE.building) return false;
      STATE.idx=idx; STATE.idxSrc=p2;
    }
    const src=STATE.data.src||[], keys=srcKeys(src);
    const afs=src.map(s=>features(s.name));
    if(!(await attachEmbeddings(STATE.idx, afs, tick)) || token!==STATE.building) return false;
    const rows=[]; let lost=0;
    for(let i=0;i<src.length;i++){
      const s=src[i], af=afs[i], su=canonUnit(s.unit);
      const row={i, key:keys[i], src:s, af, su, norm:af.norm, cand:matchAll(af,su,STATE.idx,6), pick:0, note:'', conflict:false};
      if(!ensureManual(row)) lost++;
      rows.push(row);
      if(!(await tick('Сопоставление',i,src.length))) return false;
    }
    STATE.rows=rows; STATE.lostManual=lost;
    applyGlobalAssignment();
    return true;
  } finally {
    if(token===STATE.building){ STATE.busy=false; progress(''); updateBusy(); }
  }
}
function updateBusy(){
  $('#xlsxBtn').disabled=$('#csvBtn').disabled = STATE.busy || !STATE.rows.length;
  const j=document.getElementById('llmJudge');
  if(j && !LLM.running) j.disabled = STATE.busy || !STATE.rows.length || !LLM.cfg.chat;
}
function chosen(row){
  const key=STATE.manual[row.key];
  if(key==='-1') return null;
  if(key!==undefined){ const hit=row.cand.find(c=>c.item.key===key); if(hit) return hit; }
  const lk=llmFixed(row);
  if(lk){ const hit=row.cand.find(c=>c.item.key===lk); if(hit) return hit; }
  const c=row.cand[row.pick]||null;
  return c && c.score>=MIN_SHOW ? c : null;
}
```

**`applyGlobalAssignment`.** Замените две строки внутри первого цикла `for(const r of STATE.rows)` (`const g=…` и `if(mk!==undefined)…`). Тогда выбор модели фиксируется так же, как ручной, и не даёт дублей:

```js
    const g=r.norm+'|'+r.su, mk= STATE.manual[r.key]!==undefined ? STATE.manual[r.key] : llmFixed(r);
    if(mk!==undefined){
      if(mk!=='-1'){ const t=taken.get(mk); if(t!==undefined && t!==g){ r.conflict=true; r.note='та же позиция выбрана в другой строке'; } else taken.set(mk,g); }
      continue;
    }
```

**Раздел 5.** `matchCell` целиком:

```js
function matchCell(row, td){
  const list=row.cand, c=chosen(row), L= STATE.manual[row.key]===undefined? STATE.llm[row.key] : null;
  if(!c) td.append(el('span','muted','—'));
  else {
    const p=pct(c.score);
    const line=el('div');
    line.append(el('span','chip '+chipCls(p), p+'%'));
    if(c.calibrated) line.append(el('span','tag','калибр.'));
    if(L && L.key===c.item.key) line.append(el('span','tag','LLM'));
    td.append(line);
    const bar=el('div','bar'); const fill=el('i'); fill.style.width=Math.max(3,p)+'%'; bar.append(fill); td.append(bar);
    td.append(el('div','diff', describeDiff(row.src.unit, c) + (row.note? ' · '+row.note:'') + llmNote(row)));
  }
  if(!c && (row.note||L)) td.append(el('div','diff', [row.note, L&&L.note].filter(Boolean).join(' · ')));
  if(!list.length) return;
  const sel=el('select','pick');
  list.forEach(x=>{
    const o=el('option',null, pct(x.score)+'% · '+(x.item.code?x.item.code+' · ':'')+x.item.name.slice(0,70)+(x.item.unit?' · '+x.item.unit:''));
    o.value=x.item.key; sel.append(o);
  });
  const none=el('option',null,'— нет соответствия —'); none.value='-1'; sel.append(none);
  sel.value = c? c.item.key : '-1';
  sel.addEventListener('change',()=>{
    STATE.manual[row.key]=sel.value;
    const picked=list.find(x=>x.item.key===sel.value)||null;
    addSamples(row.key, row.src.name, picked, list.filter(x=>x!==picked));
    rescoreLearned();
    render();
  });
  td.append(sel);
}
```

В `render` строку с `const flagged=` замените на:

```js
    const flagged=!isManual && (p<thr || row.conflict || llmFlag(row));
```

**Раздел 6.** В `exportRows` замените две строки, которые формируют `diff`:

```js
    if(c) diff=describeDiff(row.src.unit,c)+(row.note?' · '+row.note:'')+llmNote(row)+' · '+pct(c.score)+'%'+(mk!==undefined?' · выбрано вручную':'');
    else diff= mk==='-1'? 'нет соответствия (отмечено вручную)' : 'соответствие не найдено'+(row.note?' · '+row.note:'')+llmNote(row);
```

В загрузчике профиля замените строку `const good=…`. Старые профили без признака `emb` дополняются нейтральным значением:

```js
    const good=d.samples
      .map(s=> s && Array.isArray(s.x) && s.x.length===F-1 ? {...s, x:s.x.concat(0.5)} : s)
      .filter(s=>s && Array.isArray(s.x) && s.x.length===F
        && s.x.every(v=>typeof v==='number'&&isFinite(v)) && (s.y===0||s.y===1));
```

## Новый раздел 8: вставить перед последней строкой `render();`

```js
/* ============================================================
   8. ЛОКАЛЬНАЯ LLM ЧЕРЕЗ LiteLLM (OpenAI-совместимый API)
   эмбеддинги — признак и отбор кандидатов; чат-модель — судья для серой зоны
   ============================================================ */
const LLM={cfg:{url:'http://localhost:4000', chat:'', emb:'', embOn:false}, caps:{logprobs:false}, ok:false, embOk:false, tested:false, running:0};
try{ Object.assign(LLM.cfg, JSON.parse(localStorage.getItem('om-mtr-llm')||'{}')); }catch(e){}
const saveCfg=()=>{ try{ localStorage.setItem('om-mtr-llm', JSON.stringify(LLM.cfg)); }catch(e){} };
// ключ живёт только до закрытия вкладки
const llmKey=()=>{ try{ return sessionStorage.getItem('om-mtr-llm-key')||''; }catch(e){ return ''; } };
const embOn=()=>!!(LLM.cfg.embOn && LLM.cfg.emb);
function llmStatus(msg,bad){ const e=document.getElementById('llmState'); if(!e) return; e.textContent=msg; e.style.color=bad?'var(--bad)':''; }

/* ---------- кэш в IndexedDB: векторы и ответы судьи ---------- */
const KV=(()=>{
  let dbp=null;
  const open=()=>dbp||(dbp=new Promise((res,rej)=>{
    const r=indexedDB.open('om-mtr-cache',1);
    r.onupgradeneeded=()=>r.result.createObjectStore('kv');
    r.onsuccess=()=>res(r.result); r.onerror=()=>rej(r.error);
  }));
  const tx=async(mode,fn)=>{
    try{
      const db=await open();
      return await new Promise((res,rej)=>{
        const t=db.transaction('kv',mode); const out=fn(t.objectStore('kv'));
        t.oncomplete=()=>res(out); t.onerror=()=>rej(t.error); t.onabort=()=>rej(t.error);
      });
    }catch(e){ return undefined; }   // кэш недоступен — работаем без него
  };
  return {
    getMany:keys=>tx('readonly',s=>{ const out=new Array(keys.length); keys.forEach((k,i)=>{ const r=s.get(k); r.onsuccess=()=>{ out[i]=r.result; }; }); return out; }),
    setMany:pairs=>tx('readwrite',s=>{ pairs.forEach(([k,v])=>s.put(v,k)); return true; })
  };
})();

/* ---------- HTTP ---------- */
async function api(path, body){
  const base=(LLM.cfg.url||'').trim().replace(/\/+$/,'').replace(/\/v1$/,'');
  if(!base) throw new Error('не задан адрес сервера');
  const ctl=new AbortController(), to=setTimeout(()=>ctl.abort(),90000);
  const h={}; const k=llmKey(); if(k) h.Authorization='Bearer '+k; if(body) h['Content-Type']='application/json';
  let res;
  try{ res=await fetch(base+path,{method:body?'POST':'GET', headers:h, body:body?JSON.stringify(body):undefined, signal:ctl.signal}); }
  catch(e){ throw new Error(e.name==='AbortError'?'нет ответа за 90 с':'сервер недоступен или блокирует запросы со страницы (CORS)'); }
  finally{ clearTimeout(to); }
  let j=null; try{ j=await res.json(); }catch(e){}
  if(!res.ok) throw new Error('HTTP '+res.status+(j&&j.error? ': '+String(j.error.message||JSON.stringify(j.error)).slice(0,200) : ''));
  return j;
}

/* ---------- эмбеддинги ---------- */
function dot(a,b){ let s=0; for(let i=0;i<a.length;i++) s+=a[i]*b[i]; return s; }
function unitVec(v){ let n=0; for(let i=0;i<v.length;i++) n+=v[i]*v[i]; n=Math.sqrt(n)||1; for(let i=0;i<v.length;i++) v[i]/=n; return v; }
async function embedTexts(texts, tick, label){
  const model=LLM.cfg.emb, pre=/e5/i.test(model)?'query: ':'';   // e5 требует префикс
  const keys=texts.map(t=>'e|'+model+'|'+t);
  const cached=(await KV.getMany(keys))||[];
  const out=new Array(texts.length), todo=[];
  texts.forEach((t,i)=>{ const v=cached[i]; if(v instanceof Float32Array) out[i]=v; else todo.push(i); });
  for(let s=0;s<todo.length;s+=32){
    const part=todo.slice(s,s+32);
    const r=await api('/v1/embeddings',{model, input:part.map(i=>pre+String(texts[i]).slice(0,500))});
    const data=((r&&r.data)||[]).slice().sort((a,b)=>a.index-b.index);
    if(data.length!==part.length) throw new Error('сервер вернул '+data.length+' векторов из '+part.length);
    const save=[];
    part.forEach((i,j)=>{ const v=unitVec(Float32Array.from(data[j].embedding)); out[i]=v; save.push([keys[i],v]); });
    KV.setMany(save);
    if(tick && !(await tick(label, s+part.length, todo.length))) return null;
  }
  return out;
}
// средний косинус случайных пар справочника — ноль шкалы для признака emb
function embBaseline(index){
  const N=index.items.length; if(N<2) return 0;
  let s=0,k=0;
  for(let i=0;i<Math.min(N,400);i++){ const j=(i*7919+13)%N; if(j===i) continue; s+=dot(index.items[i].f.vec,index.items[j].f.vec); k++; }
  return k? Math.min(0.95, s/k) : 0;
}
function embTop(index,q,k){
  const {mat,dim}=index.emb, N=index.items.length, top=[];
  for(let i=0;i<N;i++){
    let s=0; const o=i*dim; for(let d=0;d<dim;d++) s+=mat[o+d]*q[d];
    if(top.length<k){ top.push([s,i]); if(top.length===k) top.sort((a,b)=>b[0]-a[0]); }
    else if(s>top[k-1][0]){ let j=k-1; while(j>0&&top[j-1][0]<s){ top[j]=top[j-1]; j--; } top[j]=[s,i]; }
  }
  return top.map(x=>x[1]);
}
function dropEmbeddings(index){ index.emb=null; index.embModel=''; index.embBase=null; index.items.forEach(x=>{ delete x.f.vec; }); }
async function attachEmbeddings(index, afs, tick){
  if(!index || !index.items.length) return true;
  if(!embOn()){ if(index.emb) dropEmbeddings(index); return true; }
  const model=LLM.cfg.emb;
  try{
    if(index.embModel!==model){
      const vs=await embedTexts(index.items.map(x=>x.name), tick, 'Векторы прил. №2');
      if(!vs) return false;
      const dim=vs[0].length, mat=new Float32Array(vs.length*dim);
      vs.forEach((v,i)=>{ if(v.length!==dim) throw new Error('векторы разной длины'); mat.set(v,i*dim); index.items[i].f.vec=mat.subarray(i*dim,(i+1)*dim); });
      index.emb={mat,dim}; index.embModel=model; index.embBase=embBaseline(index);
    }
    const vs=await embedTexts(afs.map(a=>a.raw), tick, 'Векторы исходных данных');
    if(!vs) return false;
    afs.forEach((a,i)=>{ a.vec= vs[i] && vs[i].length===index.emb.dim ? vs[i] : undefined; });
    return true;
  }catch(e){
    dropEmbeddings(index);
    llmStatus('Эмбеддинги отключены для этого расчёта: '+e.message, true);
    return true;                      // сопоставление продолжается без них
  }
}

/* ---------- судья ---------- */
function hashStr(s){ let h=2166136261; for(let i=0;i<s.length;i++){ h^=s.charCodeAt(i); h=Math.imul(h,16777619); } return h>>>0; }
function shuffleBy(list, seed){
  const a=list.slice(); let h=hashStr(seed)||1;
  for(let i=a.length-1;i>0;i--){ h=(Math.imul(h,1103515245)+12345)>>>0; const j=h%(i+1); [a[i],a[j]]=[a[j],a[i]]; }
  return a;
}
function greyRows(){
  return STATE.rows.filter(r=>{
    if(STATE.manual[r.key]!==undefined || !r.cand.length) return false;
    const a=r.cand[0].score, b=r.cand[1]? r.cand[1].score : 0;
    return r.conflict || (a>=0.4 && a<0.85) || (a>=0.85 && a-b<0.05);
  });
}
function fewShot(q){
  const tq=trigrams(normalize(q));
  return LEARN.samples
    .filter(s=>s.y===1 && s.t && typeof s.t.q==='string' && typeof s.t.a==='string')
    .map(s=>({sim:cosine(tq,trigrams(normalize(s.t.q))), q:s.t.q, a:s.t.a}))
    .filter(x=>x.sim>0.3).sort((x,y)=>y.sim-x.sim).slice(0,2);
}
function judgePrompt(r, list){
  const cut=s=>String(s).slice(0,160);
  const ex=fewShot(r.src.name);
  let s='Сопоставь материал с позицией справочника НСИ.\n';
  if(ex.length) s+='Примеры верных сопоставлений:\n'+ex.map(e=>'«'+cut(e.q)+'» → «'+cut(e.a)+'»').join('\n')+'\n\n';
  s+='Исходная позиция: «'+cut(r.src.name)+'»'+(r.src.unit?', ед. '+r.src.unit:'')+'\nВарианты из справочника:\n';
  list.forEach((c,i)=>{ s+=(i+1)+') '+cut(c.item.name)+(c.item.unit?' ('+c.item.unit+')':'')+'\n'; });
  s+='Какой вариант — тот же самый материал (тот же тип, размер, марка)? Ответь одной цифрой от 1 до '+list.length+', 0 — если ни один не подходит.';
  return s;
}
async function askDigit(prompt, n){
  const model=LLM.cfg.chat, ck='j|'+model+'|'+prompt;
  const hit=await KV.getMany([ck]); if(hit && hit[0]) return hit[0];
  const body={model, temperature:0, max_tokens:16, messages:[
    {role:'system', content:'Ты эксперт по номенклатуре МТР. Отвечай только одной цифрой.'},
    {role:'user', content:prompt+(/qwen3/i.test(model)?' /no_think':'')}]};
  if(LLM.caps.logprobs){ body.logprobs=true; body.top_logprobs=5; }
  const r=await api('/v1/chat/completions', body);
  const ch=r&&r.choices&&r.choices[0];
  const text=String(ch&&ch.message&&ch.message.content||'').replace(/<think>[\s\S]*?<\/think>/g,'');
  const m=text.match(/\d/); let d= m? +m[0] : null;
  if(d!==null && d>n) d=null;
  let p=null;
  const lp=ch&&ch.logprobs&&ch.logprobs.content;
  if(d!==null && Array.isArray(lp)){ const t=lp.find(x=>/^\s*\d\s*$/.test(x.token||'')); if(t && +t.token.trim()===d) p=Math.exp(t.logprob); }
  const out={d,p};
  if(d!==null) KV.setMany([[ck,out]]);
  return out;
}
// детерминированное вето: в числах и артикулах малая модель ошибается, правила — нет
function veto(r,c){
  const p=c.d.parts, f=c.item.f;
  if(c.unitOk===false) return 'другая единица измерения';
  if(p.dimsExact && f.dims.size && p.dims<0.999) return 'другой типоразмер';
  if(r.af.codes.size && f.codes.size && p.codes!==null && p.codes<0.95) return 'другой артикул';
  return '';
}
async function judgeRow(r){
  const list=r.cand.filter(c=>c.score>=MIN_SHOW).slice(0,5);
  if(!list.length) return null;
  const o1=shuffleBy(list, r.key), o2=o1.slice().reverse();
  const a1=await askDigit(judgePrompt(r,o1), o1.length);
  const a2= o1.length>1? await askDigit(judgePrompt(r,o2), o2.length) : a1;
  if(a1.d===null||a2.d===null) return {key:null, flag:true, note:'LLM: ответ не распознан'};
  const c1= a1.d? o1[a1.d-1] : null, c2= a2.d? o2[a2.d-1] : null;
  if(c1!==c2) return {key:null, flag:true, note:'LLM: ответы при разном порядке вариантов не совпали'};
  if(!c1) return {key:'-1', flag:true, note:'LLM: ни один вариант не подходит'};
  const v=veto(r,c1);
  if(v) return {key:null, flag:true, note:'LLM выбрала '+(c1.item.code||c1.item.name.slice(0,40))+', отклонено: '+v};
  const p= a1.p!==null && a2.p!==null ? Math.min(a1.p,a2.p) : null;
  return {key:c1.item.key, flag:p!==null && p<0.6, p,
    note:'LLM '+(c1===r.cand[0]?'подтвердила':'выбрала')+' вариант'+(p!==null?' (уверенность '+pct(p)+'%)':'')};
}
function llmFixed(r){ const L=STATE.llm[r.key]; return L && L.key && L.key!=='-1' ? L.key : undefined; }
function llmFlag(r){ const L=STATE.llm[r.key]; return !!(L && L.flag); }
function llmNote(r){ const L=STATE.llm[r.key]; return L && STATE.manual[r.key]===undefined ? ' · '+L.note : ''; }

async function runJudge(){
  const btn=$('#llmJudge');
  if(LLM.running){ LLM.running=0; llmStatus('Останавливаю…'); return; }
  if(!LLM.tested) await testLLM();
  if(!LLM.ok){ llmStatus('Модель-судья недоступна — проверьте подключение', true); return; }
  const rows=greyRows();
  if(!rows.length){ llmStatus('Строк в серой зоне нет'); return; }
  const run=LLM.running=Date.now(), ref=STATE.rows, store=STATE.llm;
  btn.textContent='Остановить'; btn.disabled=false;
  let next=0, done=0, okN=0, err=0, lastErr='';
  const worker=async()=>{
    while(LLM.running===run && STATE.rows===ref && next<rows.length){
      const r=rows[next++];
      try{ const res=await judgeRow(r); if(res) store[r.key]=res; okN++; }
      catch(e){ err++; lastErr=e.message; if(err>=3 && !okN) LLM.running=0; }   // сервер не отвечает вовсе — прекращаем
      done++;
      llmStatus('LLM: '+done+' из '+rows.length+(err?' · ошибок '+err:''));
    }
  };
  await Promise.all([worker(),worker(),worker()]);
  const stopped=LLM.running!==run;
  LLM.running=0; btn.textContent='Проверить серую зону через LLM';
  if(STATE.rows===ref){ applyGlobalAssignment(); render(); } else updateBusy();
  llmStatus((stopped?'Остановлено: ':'Готово: ')+'проверено '+done+' из '+rows.length+(err?' · ошибок '+err+' (последняя: '+lastErr+')':''), err>0);
}

async function testLLM(){
  LLM.tested=true; LLM.ok=false; LLM.embOk=false;
  llmStatus('Проверяю…');
  const msgs=[];
  try{
    const m=await api('/v1/models');
    const ids=((m&&m.data)||[]).map(x=>x.id).filter(Boolean);
    const dl=$('#llmModels'); dl.innerHTML='';
    ids.forEach(id=>{ const o=document.createElement('option'); o.value=id; dl.append(o); });
    msgs.push('сервер доступен, моделей: '+ids.length);
  }catch(e){ llmStatus('Не удалось подключиться: '+e.message, true); updateBusy(); return false; }
  if(LLM.cfg.chat){
    const body={model:LLM.cfg.chat, temperature:0, max_tokens:16,
      messages:[{role:'user', content:'Ответь одной цифрой: 2+2=?'+(/qwen3/i.test(LLM.cfg.chat)?' /no_think':'')}]};
    try{
      const r=await api('/v1/chat/completions',{...body, logprobs:true, top_logprobs:5});
      LLM.caps.logprobs=!!(r&&r.choices&&r.choices[0]&&r.choices[0].logprobs&&r.choices[0].logprobs.content);
      LLM.ok=true;
    }catch(e){
      try{ await api('/v1/chat/completions',body); LLM.caps.logprobs=false; LLM.ok=true; }   // бэкенд не принимает logprobs
      catch(e2){ msgs.push('модель-судья: '+e2.message); }
    }
    if(LLM.ok) msgs.push('судья отвечает'+(LLM.caps.logprobs?', logprobs есть':', logprobs нет'));
  } else msgs.push('модель-судья не задана');
  if(LLM.cfg.emb){
    try{ const r=await api('/v1/embeddings',{model:LLM.cfg.emb, input:['тест']}); msgs.push('эмбеддинги: размерность '+r.data[0].embedding.length); LLM.embOk=true; }
    catch(e){ msgs.push('эмбеддинги: '+e.message); }
  }
  llmStatus(msgs.join(' · '), !LLM.ok && !LLM.embOk);
  updateBusy();
  return LLM.ok;
}

(function initLLM(){
  const u=$('#llmUrl'), k=$('#llmKey'), c=$('#llmChat'), e=$('#llmEmb'), on=$('#llmEmbOn');
  u.value=LLM.cfg.url||''; c.value=LLM.cfg.chat||''; e.value=LLM.cfg.emb||''; on.checked=!!LLM.cfg.embOn; k.value=llmKey();
  const rebuild=async()=>{ if(STATE.data.src && await buildRows()!==false) render(); };
  const changed=()=>{ LLM.cfg.url=u.value.trim(); LLM.cfg.chat=c.value.trim(); LLM.cfg.emb=e.value.trim(); LLM.tested=false; LLM.ok=false; saveCfg(); updateBusy(); };
  [u,c].forEach(x=>x.addEventListener('change',changed));
  e.addEventListener('change',()=>{ changed(); if(embOn()) rebuild(); });
  k.addEventListener('change',()=>{ try{ sessionStorage.setItem('om-mtr-llm-key',k.value); }catch(err){} LLM.tested=false; });
  on.addEventListener('change',()=>{ LLM.cfg.embOn=on.checked; saveCfg(); rebuild(); });
  $('#llmTest').addEventListener('click',testLLM);
  $('#llmJudge').addEventListener('click',runJudge);
})();
```

## Как проверить

1. Укажите адрес и модели, нажмите «Проверить подключение». В строке состояния будет видно, доступен ли судья, есть ли logprobs и какая размерность у эмбеддингов.
2. Загрузите демо-набор и включите эмбеддинги. «Розетка Nikomax» должна получить заметно более высокую оценку, чем без них. Эмбеддинги добавляют в оценку новый признак с весом 0,15, поэтому проценты сдвинутся и на других строках. Порог стоит проверить заново на ваших данных.
3. Запустите «Проверить серую зону». Появятся теги «LLM» и пометки «подтвердила», «выбрала» и «отклонено». При повторном запуске ответы берутся из кэша, и запуск проходит почти мгновенно.
4. Стоит ли судья задержки, лучше проверить на ваших ручных выборах. Пометьте 50–100 строк вручную, затем на копии исходника запустите судью и посчитайте, в скольких строках он совпал с вами. Если совпадений меньше, чем у первого кандидата матчера, судью лучше не использовать.

Ограничение по скорости: поиск по эмбеддингам перебирает весь справочник. При 20 тыс. позиций НСИ и векторах размерности 1024 это около 20 мс на строку, то есть примерно 20 с на 1000 строк исходника. Расчёт идёт с индикатором, страница не зависает.
