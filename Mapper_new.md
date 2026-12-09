Ниже все правки, которые влияют на оценку, поиск, скорость, корректность результата и выгрузку. Единица измерения из КСУ НСИ теперь читается и участвует в оценке. Третий `<script>` переписан почти везде, поэтому я привожу его целиком. В HTML, CSS и enhancer правки точечные. Сравнение идёт с версией из моего прошлого ответа.

## Что изменилось

**Единица измерения**
- Колонка единицы в прил. №2 ищется по заголовку: «Ед. изм.», «Единица измерения», «Базисная ЕИ», «ЕИ».
- Расширен словарь единиц, добавлены коды ОКЕИ. Распознаются записи вида «796 Штука» и «Штука (796)».
- Штраф за несовпадение единицы теперь ×0,88 вместо ×0,93. Он применяется только когда обе единицы распознаны. Если одна из них неизвестна, штрафа нет, но в «Различиях» появится «ед. изм. не распознана: X / Y». Так единица, которой нет в словаре, не занижает оценку молча.
- Ед. изм. из НСИ добавлена в таблицу и в выгрузку. Это единственное изменение структуры шаблона выгрузки.
- Если в файле НСИ или исходника нет колонки единицы, под зоной загрузки появится предупреждение.

**Оценка**
- Типоразмер вида «50х50х5» раньше учитывался дважды: как размер и как слово. Теперь он учитывается только как размер.
- Убран синоним «ГОСТ = ТУ». Убраны однобуквенные синонимы, которые никогда не срабатывали.
- Цвет процента больше не зависит от ползунка порога и всегда совпадает с легендой и статистикой: 85% и выше, 50–84%, ниже 50%.
- Кандидат с оценкой ниже 28% больше не показывается в колонках «ЕК МТР» и «Полное наименование» и не попадает в выгрузку. Ручной выбор показывается при любой оценке.

**Взаимно однозначное назначение**
- Теперь оно **выключено по умолчанию**. В сценарии «исходник → справочник» две разные строки исходника могут законно ссылаться на одну позицию НСИ.
- Одинаковые строки исходника (то же наименование и та же единица) считаются одной группой и получают одну позицию.
- Позиции, выбранные вручную, недоступны другим строкам.
- Если строке не досталось свободного варианта, она помечается «лучшие варианты заняты другими строками» и попадает в «требующие проверки». Раньше в таком случае молча оставался дубль.
- Расчёт идёт по связанным группам строк, а не по всей таблице. Поэтому прежний общий лимит в 400 строк больше не мешает.

**Ручной выбор и обучение**
- Ручной выбор привязан к содержимому строки (наименование + единица + номер повтора), а не к её номеру. Поэтому он сохраняется при догрузке файлов. Если выбранной позиции нет в новом прил. №2, выбор сбрасывается, и об этом есть сообщение.
- Повторный выбор в той же строке заменяет прежние обучающие примеры, а не добавляет противоречащие.
- Профиль проверяется при загрузке. Битые примеры отбрасываются, веса неверной длины игнорируются.

**Поиск**
- Наименования нормализуются так же, как в матчере: регистр, «ё», латиница, похожая на кириллицу, десятичная запятая.
- Поиск идёт по словам в любом порядке: «уголок 50х50» найдёт «Уголок равнополочный … 50х50х5».
- Поиск запускается через 180 мс после последнего нажатия клавиши, а не на каждое нажатие.

**Производительность**
- Индексация и сопоставление идут порциями и не блокируют страницу. Ход расчёта показывается процентом. Новая загрузка отменяет текущий расчёт.
- Индекс НСИ не перестраивается, если менялся только исходник.
- Дамерау–Левенштейн переписан на типизированные массивы. Сходство пар слов кэшируется.
- Если у наименования нет общих триграмм со справочником, перебор всего справочника больше не запускается.
- Таблица выводится по 300 строк, дальше кнопка «Показать ещё».

**Чтение файлов**
- Исправлен разбор числа «1.234,56».
- Фонетические подсказки (`rPh`) больше не склеиваются с текстом ячейки.
- Поддержаны книги с префиксами пространств имён в XML.
- Номера строк больше не сдвигаются из-за пустых строк.
- Ячейки с ошибками (`#Н/Д`) читаются как пустые.
- Для ZIP64 и неподдерживаемого сжатия выводится понятное сообщение.

**Сохранение**
- Из XLSX вычищаются управляющие символы, на которых Excel отказывался открывать файл. Текст обрезается до лимита ячейки в 32 767 символов.
- В CSV числа пишутся с десятичной запятой. Раньше русский Excel читал 0.8 как дату или текст.
- Текст, начинающийся с `= + - @`, экранируется, чтобы Excel не выполнил его как формулу.
- В «Различия» в выгрузке попадают пометки «выбрано вручную», «выбрано глобальным назначением» и конфликт назначения.
- Пока идёт расчёт, кнопки выгрузки отключены.

Ограничение остаётся: в CSV Excel удалит ведущие нули в кодах. В XLSX коды сохраняются как текст.

Web Worker я не стал делать. Расчёт порциями даёт отзывчивую страницу без дублирования кода матчера в отдельном файле. На справочнике в десятки тысяч позиций расчёт всё равно займёт секунды, но страница не зависнет.

## HTML

```html
<!-- галочка назначения: без checked -->
<label class="f" title="Одна позиция НСИ не достанется двум разным строкам исходника; одинаковые строки получают одну позицию">
  <input type="checkbox" id="globalAsg"> взаимно однозначное назначение (венгерский алгоритм)
</label>
<span class="muted" id="asgNote" role="status" aria-live="polite"></span>
<span class="muted" id="progress" role="status" aria-live="polite"></span>
```

Сразу после `</div>` блока `.tablewrap`, перед `<span id="afterTable">`:

```html
<button class="btn sm hidden" id="moreBtn" type="button"></button>
```

## CSS

```css
thead tr.h th:nth-child(9){white-space:normal; min-width:200px}   /* было nth-child(8) */
table{border-collapse:separate; border-spacing:0; width:100%; min-width:1200px}
```

## Второй `<script>` (enhancer)

```js
var GROUP_AT={0:0,5:1};
// …
[8].forEach(function(k){   // было [7]: добавилась колонка ед. изм. НСИ
```

## Третий `<script>` целиком

```js
<script>
/* ============================================================
   1. ЧТЕНИЕ XLSX БЕЗ ВНЕШНИХ БИБЛИОТЕК
   ============================================================ */
const tags=(node,name)=>node.getElementsByTagNameNS('*',name);   // работает и с префиксами x:si, x:row
const ZIP64_MSG='книга сохранена в формате ZIP64 (очень большой файл) — сохраните нужный лист отдельной книгой';
async function inflateRaw(buf){
  if(typeof DecompressionStream==='undefined') throw new Error('Браузер не поддерживает распаковку ZIP. Откройте файл в Chrome, Edge, Firefox 113+ или Safari 16.4+.');
  const ds=new DecompressionStream('deflate-raw');
  const stream=new Blob([buf]).stream().pipeThrough(ds);
  return new Uint8Array(await new Response(stream).arrayBuffer());
}
async function unzip(arrayBuffer){
  const u8=new Uint8Array(arrayBuffer), dv=new DataView(arrayBuffer);
  let eocd=-1;
  for(let i=u8.length-22;i>=Math.max(0,u8.length-66000);i--){ if(dv.getUint32(i,true)===0x06054b50){eocd=i;break;} }
  if(eocd<0){
    if(u8.length>8 && u8[0]===0xD0&&u8[1]===0xCF&&u8[2]===0x11&&u8[3]===0xE0)
      throw new Error('это формат .xls или книга защищена паролем — снимите защиту и пересохраните как .xlsx');
    throw new Error('файл не является корректным .xlsx (не найден ZIP-каталог)');
  }
  const count=dv.getUint16(eocd+10,true); let off=dv.getUint32(eocd+16,true);
  if(count===0xFFFF||off===0xFFFFFFFF) throw new Error(ZIP64_MSG);
  const files={}, dec=new TextDecoder('utf-8');
  for(let i=0;i<count;i++){
    if(off+46>u8.length || dv.getUint32(off,true)!==0x02014b50) break;
    const method=dv.getUint16(off+10,true);
    const csize=dv.getUint32(off+20,true);
    const nameLen=dv.getUint16(off+28,true), extraLen=dv.getUint16(off+30,true), cmtLen=dv.getUint16(off+32,true);
    const lho=dv.getUint32(off+42,true);
    if(csize===0xFFFFFFFF||lho===0xFFFFFFFF) throw new Error(ZIP64_MSG);
    const name=dec.decode(u8.subarray(off+46,off+46+nameLen));
    off+=46+nameLen+extraLen+cmtLen;
    if(!/\.(xml|rels)$/i.test(name)) continue;
    if(method!==0&&method!==8) throw new Error('неподдерживаемый метод сжатия внутри .xlsx ('+method+')');
    const lnLen=dv.getUint16(lho+26,true), leLen=dv.getUint16(lho+28,true);
    const dataStart=lho+30+lnLen+leLen;
    files[name]={method, data:u8.subarray(dataStart, dataStart+csize)};
  }
  const out={};
  for(const [name,f] of Object.entries(files))
    out[name]= f.method===0 ? dec.decode(f.data) : dec.decode(await inflateRaw(f.data));
  return out;
}
const colToIdx = ref => { let n=0; for(const ch of ref.replace(/[0-9]/g,'').toUpperCase()) n=n*26+(ch.charCodeAt(0)-64); return n-1; };
function xmlDoc(s){ return new DOMParser().parseFromString(s,'application/xml'); }
// текст ячейки без фонетических подсказок <rPh>
function richText(node){
  let s='';
  for(const t of tags(node,'t')){
    let ph=false;
    for(let p=t.parentNode; p&&p!==node; p=p.parentNode) if(p.localName==='rPh'){ ph=true; break; }
    if(!ph) s+=t.textContent;
  }
  return s;
}
function excelDate(n){
  const d=new Date(Math.round((n-25569)*86400000));
  return isNaN(d) ? '' : d.toLocaleDateString('ru-RU',{timeZone:'UTC'});
}
async function readWorkbook(arrayBuffer){
  const zip=await unzip(arrayBuffer);
  if(!zip['xl/workbook.xml']) throw new Error('в книге нет xl/workbook.xml');
  let shared=[];
  if(zip['xl/sharedStrings.xml']) shared=[...tags(xmlDoc(zip['xl/sharedStrings.xml']),'si')].map(richText);
  const wb=xmlDoc(zip['xl/workbook.xml']);
  const relMap={};
  if(zip['xl/_rels/workbook.xml.rels'])
    [...tags(xmlDoc(zip['xl/_rels/workbook.xml.rels']),'Relationship')].forEach(r=>relMap[r.getAttribute('Id')]=r.getAttribute('Target'));
  const sheets=[];
  for(const sh of tags(wb,'sheet')){
    const rid=sh.getAttribute('r:id')||sh.getAttributeNS('http://schemas.openxmlformats.org/officeDocument/2006/relationships','id');
    const target=(relMap[rid]||'').replace(/^\/?xl\//,'').replace(/^\//,'');
    const path='xl/'+target;
    if(!zip[path]) continue;
    sheets.push({name:sh.getAttribute('name'), rows:parseSheet(zip[path], shared)});
  }
  return sheets;
}
function parseSheet(xml, shared){
  const d=xmlDoc(xml); const rows=[];
  for(const row of tags(d,'row')){
    const rn=+row.getAttribute('r');
    if(rn>0) while(rows.length<rn-1) rows.push([]);      // пустые строки не сдвигают нумерацию
    const r=[]; let next=0;
    for(const c of tags(row,'c')){
      const ref=c.getAttribute('r');
      const idx= ref? colToIdx(ref) : next; next=idx+1;
      const t=c.getAttribute('t');
      let v='';
      if(t==='inlineStr'){ const is=tags(c,'is')[0]; v= is? richText(is) : ''; }
      else if(t!=='e'){                                    // ячейки с ошибкой (#Н/Д) — пустые
        const vEl=tags(c,'v')[0];
        if(vEl){
          v=vEl.textContent;
          if(t==='s') v=shared[+v]??'';
          else if(t==='b') v= v==='1'?'ИСТИНА':'ЛОЖЬ';
        }
      }
      r[idx]=v==null?'':String(v).trim();
    }
    for(let i=0;i<r.length;i++) if(r[i]===undefined) r[i]='';
    rows.push(r);
  }
  return rows;
}

/* ============================================================
   2. СЕМАНТИЧЕСКИЙ МАТЧЕР
   ============================================================ */
const CONFUSABLES={'a':'а','b':'в','c':'с','e':'е','h':'н','k':'к','m':'м','o':'о','p':'р','t':'т','x':'х','y':'у'};
const STOP=new Set(['и','в','с','со','для','из','по','на','мм','см','the','of','цвет']);
const SYNONYMS=[['мрукав','металлорукав'],['мрукав','рукав'],['металлорук','металлорукав'],
  ['кт','комплект'],['упак','упаковка'],['роз','розетка'],['выкл','выключатель'],
  ['авт','автоматический'],['перегор','перегородка'],['лот','лоток'],['ибп','источник']];
const SYN=new Map();
for(const [a,b] of SYNONYMS){ if(!SYN.has(a))SYN.set(a,new Set()); SYN.get(a).add(b); if(!SYN.has(b))SYN.set(b,new Set()); SYN.get(b).add(a); }

/* единицы измерения: наименования, сокращения и коды ОКЕИ */
const UNITS={
  'шт':'шт','штука':'шт','штуки':'шт','штук':'шт','796':'шт','ea':'шт','pc':'шт','pcs':'шт',
  'м':'м','метр':'м','метры':'м','метров':'м','пм':'м','мп':'м','погм':'м','метрпогонный':'м','006':'м','m':'м',
  'км':'км','километр':'км','008':'км',
  'т':'т','тн':'т','тонна':'т','тонны':'т','тоннаметрическая':'т','168':'т','t':'т',
  'кг':'кг','килограмм':'кг','166':'кг','kg':'кг',
  'г':'г','гр':'г','грамм':'г','163':'г',
  'упак':'упак','упаковка':'упак','уп':'упак','778':'упак',
  'компл':'компл','комплект':'компл','кт':'компл','839':'компл','set':'компл',
  'набор':'набор','704':'набор',
  'пар':'пар','пара':'пар','715':'пар',
  'рул':'рул','рулон':'рул','736':'рул',
  'лист':'лист','625':'лист',
  'л':'л','литр':'л','112':'л',
  'м2':'м2','квм':'м2','метрквадратный':'м2','055':'м2','m2':'м2',
  'м3':'м3','кубм':'м3','метркубический':'м3','113':'м3','m3':'м3'
};
const KNOWN_UNITS=new Set(Object.values(UNITS));
const UNIT_PENALTY=0.88;
function canonUnit(u){
  if(u==null) return '';
  const raw=String(u).trim().toLowerCase().replace(/ё/g,'е').replace(/²/g,'2').replace(/³/g,'3');
  if(!raw) return '';
  const whole=raw.replace(/[^0-9a-zа-я]/g,'');
  if(UNITS[whole]) return UNITS[whole];
  // «796 Штука», «Штука (796)»: все части должны означать одну и ту же единицу («1000 шт» не превратится в «шт»)
  const parts=raw.split(/[^0-9a-zа-я]+/).filter(Boolean);
  if(parts.length>1){
    const m=parts.map(p=>UNITS[p]);
    if(m.every(x=>x && x===m[0])) return m[0];
  }
  return whole;
}
function foldConfusables(s){ let o=''; for(const ch of s) o+= (CONFUSABLES[ch]!==undefined?CONFUSABLES[ch]:ch); return o; }
function normalize(s){
  if(s==null) return '';
  let t=String(s).toLowerCase().replace(/ё/g,'е');
  t=foldConfusables(t).replace(/№/g,' ').replace(/\^/g,' ');
  t=t.replace(/(\d),(\d)/g,'$1.$2').replace(/[×*]/g,'х');
  return t.replace(/\s+/g,' ').trim();
}
const isDim=t=>/^\d+(\.\d+)?(х\d+(\.\d+)?)+$/.test(t);
const isModelCode=t=>!isDim(t)&&/[0-9]/.test(t)&&/[a-zа-я]/.test(t)&&t.length>=3;
const isPureNum=t=>/^[0-9]+(\.[0-9]+)?$/.test(t);
function tokenize(norm){
  const t=norm.replace(/\.(?![0-9])/g,' ').replace(/([^0-9])\./g,'$1 ');
  return t.split(/[^0-9a-zа-я.]+/).map(x=>x.replace(/^\.+|\.+$/g,'')).filter(Boolean);
}
function trigrams(s){ const g=new Map(); const p='  '+s+'  '; for(let i=0;i<p.length-2;i++){const k=p.slice(i,i+3); g.set(k,(g.get(k)||0)+1);} return g; }
function cosine(a,b){ let dot=0,na=0,nb=0; for(const [k,v] of a){na+=v*v; const w=b.get(k); if(w)dot+=v*w;} for(const [,v] of b) nb+=v*v; return (na&&nb)?dot/Math.sqrt(na*nb):0; }

/* ---------- расстояния между строками ---------- */
// Дамерау — Левенштейн на трёх строках типизированных массивов
function dlev(a,b){
  const m=a.length,n=b.length; if(!m)return n; if(!n)return m;
  let p2=new Uint16Array(n+1), p1=new Uint16Array(n+1), cur=new Uint16Array(n+1);
  for(let j=0;j<=n;j++) p1[j]=j;
  for(let i=1;i<=m;i++){
    cur[0]=i; const ai=a.charCodeAt(i-1);
    for(let j=1;j<=n;j++){
      const bj=b.charCodeAt(j-1);
      let v=Math.min(p1[j]+1, cur[j-1]+1, p1[j-1]+(ai===bj?0:1));
      if(i>1&&j>1&&ai===b.charCodeAt(j-2)&&a.charCodeAt(i-2)===bj) v=Math.min(v,p2[j-2]+1);
      cur[j]=v;
    }
    const t=p2; p2=p1; p1=cur; cur=t;
  }
  return p1[n];
}
function jaro(a,b){
  if(a===b) return 1;
  const m=a.length,n=b.length; if(!m||!n) return 0;
  const win=Math.max(0, Math.floor(Math.max(m,n)/2)-1);
  const fa=new Array(m).fill(false), fb=new Array(n).fill(false);
  let mt=0;
  for(let i=0;i<m;i++){
    const lo=Math.max(0,i-win), hi=Math.min(n-1,i+win);
    for(let j=lo;j<=hi;j++){ if(fb[j]||a[i]!==b[j]) continue; fa[i]=fb[j]=true; mt++; break; }
  }
  if(!mt) return 0;
  let k=0, tr=0;
  for(let i=0;i<m;i++){ if(!fa[i]) continue; while(!fb[k]) k++; if(a[i]!==b[k]) tr++; k++; }
  tr/=2;
  return (mt/m + mt/n + (mt-tr)/mt)/3;
}
function jaroWinkler(a,b){
  const j=jaro(a,b); if(j<0.7) return j;
  let p=0; const mx=Math.min(4,a.length,b.length);
  while(p<mx && a[p]===b[p]) p++;
  return j + p*0.1*(1-j);
}
function strSim(a,b){
  const d=1-dlev(a,b)/Math.max(a.length,b.length);
  return Math.max(d, jaroWinkler(a,b)*0.95);
}
function wordSimRaw(a,b){
  if(SYN.has(a)&&SYN.get(a).has(b)) return .95;
  const [s,l]= a.length<=b.length?[a,b]:[b,a];
  if(s.length>=3&&l.startsWith(s)) return .92;
  if(s.length>=4&&l.includes(s)) return .8;
  const sim=strSim(a,b);
  return sim>.74? sim*.88 : 0;
}
// одни и те же пары слов сравниваются тысячи раз — кэшируем
const WS_CACHE=new Map();
function wordSim(a,b){
  if(a===b) return 1;
  const k= a<b? a+'\u0001'+b : b+'\u0001'+a;
  let v=WS_CACHE.get(k);
  if(v===undefined){ v=wordSimRaw(a,b); if(WS_CACHE.size>300000) WS_CACHE.clear(); WS_CACHE.set(k,v); }
  return v;
}
function codeSim(a,b){
  if(a===b) return 1;
  const sk=x=>x.replace(/[oо]/g,'0').replace(/[il1]/g,'1').replace(/[^0-9a-zа-я]/g,'');
  const A=sk(a),B=sk(b); if(A===B) return .98;
  const s=strSim(A,B);
  return s>.7?s:0;
}

/* ---------- признаки позиции ---------- */
function features(raw){
  const norm=normalize(raw);
  const dims=[]; const re=/\d+(?:\.\d+)?(?:\s?х\s?\d+(?:\.\d+)?)+/g; let m;
  while((m=re.exec(norm))!==null) dims.push(m[0].replace(/\s/g,'').split('х').map(Number).join('x'));
  const dimNums=new Set(); dims.forEach(d=>d.split('x').forEach(n=>dimNums.add(n)));
  const codes=new Set();
  const compRe=/[0-9a-zа-я]+(?:[-\/][0-9a-zа-я.]+)+/g; let cm;
  while((cm=compRe.exec(norm))!==null){
    const t=cm[0];
    if(/[0-9]/.test(t)&&/[a-zа-я]/.test(t)&&!/^[\dх.\-]+$/.test(t)) codes.add(t.replace(/[-\/.]/g,''));
  }
  const toks=tokenize(norm).filter(t=>!STOP.has(t));
  const words=[], nums=new Set();
  for(const t of toks){
    if(isDim(t)) continue;                  // типоразмер уже учтён в dims, второй раз как слово не считаем
    if(isModelCode(t)) codes.add(t.replace(/\./g,''));
    else if(isPureNum(t)) nums.add(t);
    else if(t.length>=2) words.push(t);
  }
  for(const c of [...codes]) for(const d of codes) if(c!==d && d.includes(c)) { codes.delete(c); break; }
  const blob=[...codes].join('|');
  const wordsF=words.filter(w=>!(w.length<=4 && blob.includes(w)));
  const brands=new Set((String(raw||'').match(/(?:^|[^A-Za-z0-9-])([A-Za-z]{3,})(?![-0-9A-Za-z])/g)||[])
    .map(x=>x.replace(/[^A-Za-z]/g,'').toLowerCase()));
  return {raw:String(raw==null?'':raw), norm, words:wordsF, codes, nums, dims:new Set(dims), dimNums, brands, tri:trigrams(norm)};
}
function bestPairScore(setA,setB,simFn){
  const A=[...setA],B=[...setB];
  if(!A.length) return {score:null,missA:[],missB:B};
  if(!B.length) return {score:0,missA:A,missB:[]};
  const used=new Set(); let sum=0; const missA=[];
  for(const a of A){
    let best=0,bi=-1;
    B.forEach((b,i)=>{ if(used.has(i))return; const s=simFn(a,b); if(s>best){best=s;bi=i;} });
    if(best>.55){used.add(bi); sum+=best;} else missA.push(a);
  }
  return {score:sum/A.length, missA, missB:B.filter((_,i)=>!used.has(i))};
}

/* ---------- индекс ---------- */
const BM25_K1=1.2, BM25_B=0.35;
const itemKeyOf = it => (it.code||'')+'|'+it.name+'|'+(it.unit||'');
async function buildIndex(items, tick){
  const withF=new Array(items.length), df=new Map(), inv=new Map(), byKey=new Map(); let dlSum=0;
  for(let i=0;i<items.length;i++){
    const it=items[i], f=features(it.name);
    const x={...it, f, cu:canonUnit(it.unit), key:itemKeyOf(it)};
    withF[i]=x; if(!byKey.has(x.key)) byKey.set(x.key,x);
    for(const t of new Set([...f.words,...f.codes])) df.set(t,(df.get(t)||0)+1);
    dlSum+=f.words.length;
    for(const g of f.tri.keys()){ let a=inv.get(g); if(!a){a=[]; inv.set(g,a);} a.push(i); }
    if(tick && !(await tick('Индексирую прил. №2',i,items.length))) return null;
  }
  const N=withF.length||1, avgdl=Math.max(1, dlSum/N);
  const idf=t=>Math.log(1+(N-(df.get(t)||0)+0.5)/((df.get(t)||0)+0.5));
  return {items:withF, idf, N, avgdl, inv, byKey};
}
function blockCandidates(index, af, cap){
  if(index.items.length<=cap) return null;
  const cnt=new Map();
  for(const g of af.tri.keys()){
    const arr=index.inv.get(g); if(!arr||arr.length>index.N*0.4) continue;
    for(const i of arr) cnt.set(i,(cnt.get(i)||0)+1);
  }
  if(!cnt.size) return [];                 // нет общих триграмм — полный перебор справочника не запускаем
  if(cnt.size<=cap) return [...cnt.keys()];
  return [...cnt.entries()].sort((x,y)=>y[1]-x[1]).slice(0,cap).map(x=>x[0]);
}

/* ---------- скоринг пары ---------- */
const PRIOR={head:.26, words:.30, codes:.20, dims:.11, brands:.05, tri:.08};
function scorePair(a,b,index){
  const parts={};
  const idf=index.idf;
  let wSum=0,wTot=0; const missed=[]; const usedB=new Set(); const Bw=b.words;
  for(const w of a.words){
    const iw=idf(w); let best=0,bi=-1;
    Bw.forEach((x,i)=>{ if(usedB.has(i))return; const s=wordSim(w,x); if(s>best){best=s;bi=i;} });
    wTot+=iw;
    if(best>.6){usedB.add(bi); wSum+=iw*best;} else missed.push(w);
  }
  let extra=0; Bw.forEach((x,i)=>{ if(!usedB.has(i)) extra+=idf(x); });
  const dlen=Math.max(1,Bw.length);
  const lenNorm=1/(1-BM25_B+BM25_B*(dlen/index.avgdl));
  parts.words = wTot? wSum/(wTot + 0.20*extra*Math.min(1,lenNorm)) : 0;
  const headCand=(x,y)=>{ let best=0; for(const p of x.words.slice(0,2)) for(const q of y.words.slice(0,3)) best=Math.max(best,wordSim(p,q)); return best; };
  parts.head = (a.words.length&&b.words.length)? Math.max(headCand(a,b),headCand(b,a)) : null;
  const cs=bestPairScore(a.codes,b.codes,codeSim); parts.codes=cs.score;
  const ds=bestPairScore(a.dims,b.dims,(x,y)=>x===y?1:0);
  parts.dimsExact = ds.score!==null;
  parts.dims = ds.score!==null ? ds.score : bestPairScore(a.nums,b.nums,(x,y)=>x===y?1:0).score;
  const bs=bestPairScore(a.brands,b.brands,(x,y)=>x===y?1:(dlev(x,y)<=1?.85:0)); parts.brands=bs.score;
  parts.tri=cosine(a.tri,b.tri);
  let num=0,den=0;
  for(const k in PRIOR){ const v=parts[k]; if(v===null||v===undefined) continue; num+=PRIOR[k]*v; den+=PRIOR[k]; }
  let score=den?num/den:0;
  const strongCode = parts.codes!==null && parts.codes>.95 && a.codes.size>0;
  if(strongCode) score=Math.min(1, score*.5+.5);
  if(parts.head!==null && parts.head<.35 && !strongCode) score*=.6;
  score=Math.pow(Math.max(0,Math.min(1,score)),.72);
  return {score, parts, missed};
}

/* ---------- обучение на ручных исправлениях ---------- */
const FEAT_KEYS=['head','words','codes','dims','brands','tri','unit'];
const LEARN={samples:[], w:null, trained:0};
function featVec(d, unitOk){
  const p=d.parts;
  return [p.head??0.5, p.words??0.5, p.codes??0.5, p.dims??0.5, p.brands??0.5, p.tri??0, unitOk===false?0:1];
}
function sigmoid(z){ return 1/(1+Math.exp(-z)); }
function trainLearner(){
  const S=LEARN.samples, F=FEAT_KEYS.length;
  if(S.length<8){ LEARN.w=null; LEARN.trained=0; return; }
  let w=LEARN.w? LEARN.w.slice() : [1.6,1.8,1.2,0.7,0.4,0.5,0.6, -2.6];   // последний — сдвиг
  const lr=0.35, l2=0.002;
  for(let ep=0; ep<400; ep++){
    const g=new Array(F+1).fill(0);
    for(const s of S){
      let z=w[F]; for(let i=0;i<F;i++) z+=s.x[i]*w[i];
      const err=sigmoid(z)-s.y;
      for(let i=0;i<F;i++) g[i]+=err*s.x[i];
      g[F]+=err;
    }
    for(let i=0;i<=F;i++) w[i]-= lr*(g[i]/S.length + (i<F? l2*w[i] : 0));
  }
  LEARN.w=w; LEARN.trained=S.length;
}
function learnWeight(){ return LEARN.trained? Math.min(0.6, LEARN.trained/500) : 0; }
function learnedProb(d, unitOk){
  if(!LEARN.w) return null;
  const x=featVec(d,unitOk), F=FEAT_KEYS.length;
  let z=LEARN.w[F]; for(let i=0;i<F;i++) z+=x[i]*LEARN.w[i];
  return sigmoid(z);
}
// k — ключ строки исходника: повторный выбор в той же строке заменяет прежние примеры, а не копит противоречия
function addSamples(k, chosenCand, others){
  LEARN.samples=LEARN.samples.filter(s=>s.k!==k);
  if(chosenCand) LEARN.samples.push({x:featVec(chosenCand.d, chosenCand.unitOk), y:1, k});
  for(const o of others.slice(0,3)) LEARN.samples.push({x:featVec(o.d,o.unitOk), y:0, k});
  if(LEARN.samples.length>4000) LEARN.samples=LEARN.samples.slice(-4000);
  trainLearner();
}

/* ---------- сопоставление ---------- */
function scoreCand(af, su, it, index){
  const d=scorePair(af,it.f,index);
  let sc=d.score, unitOk=null;
  // штрафуем только когда обе единицы распознаны: нераспознанная единица не должна молча занижать оценку
  if(su && it.cu && KNOWN_UNITS.has(su) && KNOWN_UNITS.has(it.cu)){ unitOk=(su===it.cu); if(!unitOk) sc*=UNIT_PENALTY; }
  const base=sc, p=learnedProb(d,unitOk);
  if(p!==null){ const k=learnWeight(); sc=(1-k)*sc+k*p; }
  return {item:it, score:sc, base, d, unitOk, calibrated:p!==null};
}
function matchAll(af, su, index, topN, cap){
  if(!index || !index.items.length) return [];
  const pool=blockCandidates(index, af, cap||600);
  const out=[];
  if(pool) for(const i of pool) out.push(scoreCand(af,su,index.items[i],index));
  else for(const it of index.items) out.push(scoreCand(af,su,it,index));
  out.sort((x,y)=>y.score-x.score);
  return out.slice(0, topN||6);
}
function describeDiff(srcUnit, c){
  if(!c) return 'соответствие не найдено';
  const out=[];
  const su=canonUnit(srcUnit), cu=c.item.cu;
  if(c.unitOk===false) out.push('ед. изм.: '+su+' ≠ '+cu);
  else if(c.unitOk===null && su && cu && su!==cu) out.push('ед. изм. не распознана: '+(srcUnit||'—')+' / '+(c.item.unit||'—'));
  if(c.d.parts.dims!==null && c.d.parts.dims<0.999) out.push(c.d.parts.dimsExact?'различие в типоразмере':'различие в числовых параметрах');
  if(c.d.parts.codes!==null && c.d.parts.codes<0.95) out.push('различие в артикуле');
  if(c.d.parts.brands!==null && c.d.parts.brands<0.8) out.push('различие в производителе');
  const miss=c.d.missed.filter(w=>w.length>2).slice(0,4);
  if(miss.length) out.push('нет в эталоне: '+miss.join(', '));
  return out.length? out.join('; ') : 'расхождений не выявлено';
}

/* ---------- венгерский алгоритм ---------- */
function hungarian(cost){
  const n=cost.length, m=cost[0].length;
  const INF=1e9;
  const u=new Array(n+1).fill(0), v=new Array(m+1).fill(0);
  const p=new Array(m+1).fill(0), way=new Array(m+1).fill(0);
  for(let i=1;i<=n;i++){
    p[0]=i; let j0=0;
    const minv=new Array(m+1).fill(INF), used=new Array(m+1).fill(false);
    do{
      used[j0]=true;
      const i0=p[j0]; let delta=INF, j1=0;
      for(let j=1;j<=m;j++) if(!used[j]){
        const cur=cost[i0-1][j-1]-u[i0]-v[j];
        if(cur<minv[j]){ minv[j]=cur; way[j]=j0; }
        if(minv[j]<delta){ delta=minv[j]; j1=j; }
      }
      for(let j=0;j<=m;j++){
        if(used[j]){ u[p[j]]+=delta; v[j]-=delta; }
        else minv[j]-=delta;
      }
      j0=j1;
    } while(p[j0]!==0);
    do{ const j1=way[j0]; p[j0]=p[j1]; j0=j1; } while(j0);
  }
  const res=new Array(n).fill(-1);
  for(let j=1;j<=m;j++) if(p[j]>0 && p[j]<=n) res[p[j]-1]=j-1;
  return res;
}

/* ============================================================
   3. РАСПОЗНАВАНИЕ ПРИЛОЖЕНИЙ
   ============================================================ */
const KIND={SRC:'src', P2:'p2'};
const SKIPPED={
  p1:'прил. №1 (опись) в сопоставлении не участвует — пропущен',
  p3:'прил. №3 (остатки SAP) в сопоставлении не участвует — пропущен'
};
const low = s => String(s||'').toLowerCase().replace(/ё/g,'е').replace(/\s+/g,' ').trim();
const findRow=(rows,pred,limit)=>{ const n=Math.min(rows.length, limit||40); for(let i=0;i<n;i++) if(pred(rows[i].map(low), rows[i])) return i; return -1; };
const colWith=(hdr,...subs)=>hdr.findIndex(c=>subs.some(s=>low(c).includes(s)));
function unitCol(hdr){
  const L=hdr.map(low);
  let i=L.findIndex(c=>/ед\.?\s?изм|единиц[аы]\s+измерения|базисная\s+еи/.test(c));
  if(i<0) i=L.findIndex(c=>c==='еи'||c==='ед'||c==='ед.');
  return i;
}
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
  const unitC=unitCol(rows[h]);
  const items=[];
  for(let i=h+1;i<rows.length;i++){
    const r=rows[i]; if(!r||!String(r[nameC]||'').trim()) continue;
    items.push({name:String(r[nameC]), code:String(r[codeC]||'').trim(), unit:unitC>=0? String(r[unitC]||'') : '', row:i+1});
  }
  return items;
}
function parseSRC(rows){
  const h=findRow(rows,r=>r.some(c=>c.includes('краткий текст материала')));
  if(h<0) return [];
  const hdr=rows[h];
  const cName=colWith(hdr,'краткий текст материала');
  const cUnit=unitCol(hdr);
  const cQty=colWith(hdr,'кол-во','количество');
  const cDate=colWith(hdr,'дата просчета','дата просчёта','дата');
  const items=[];
  for(let i=h+1;i<rows.length;i++){
    const r=rows[i]; if(!r||!String(r[cName]||'').trim()) continue;
    let d=cDate>=0? (r[cDate]||'') : '';
    if(/^\d+(\.\d+)?$/.test(d) && +d>20000) d=excelDate(+d);
    else if(/^\d{4}-\d{2}-\d{2}/.test(d)) d=new Date(d.slice(0,10)+'T00:00:00Z').toLocaleDateString('ru-RU',{timeZone:'UTC'});
    items.push({name:String(r[cName]), unit:cUnit>=0? String(r[cUnit]||'') : '', qty:num(r[cQty]), date:d, row:i+1});
  }
  return items;
}
function num(v){
  if(v===''||v==null) return null;
  if(typeof v==='number') return isFinite(v)? v : null;
  let s=String(v).replace(/[\s\u00a0\u202f]/g,'');
  if(s.includes(',') && s.includes('.'))   // «1.234,56» и «1,234.56»: разделитель тысяч — тот, что встречается раньше
    s = s.lastIndexOf(',')>s.lastIndexOf('.') ? s.replace(/\./g,'').replace(',','.') : s.replace(/,/g,'');
  else s=s.replace(',','.');
  const n=parseFloat(s);
  return isNaN(n)? null : n;
}
const fmt = n => n===null||n===undefined ? '' : (Math.abs(n)>=1000? n.toLocaleString('ru-RU',{maximumFractionDigits:3}) : String(+n.toFixed(3)));

/* ============================================================
   4. КОНВЕЙЕР СОПОСТАВЛЕНИЯ
   ============================================================ */
const PAGE=300, MIN_SHOW=0.28;
const STATE={files:{}, data:{}, rows:[], idx:null, idxSrc:null, manual:{}, assignNote:'', lostManual:0, building:0, busy:false, page:PAGE};

let lastProg='';
function progress(msg){ const e=document.getElementById('progress'); if(e && msg!==lastProg){ e.textContent=msg; lastProg=msg; } }
// отдаёт управление браузеру примерно раз в 40 мс; false — расчёт отменён новой загрузкой
function makeTick(token){
  let t=performance.now();
  return async (label,i,n)=>{
    if(performance.now()-t<40) return token===STATE.building;
    progress(label+'… '+Math.floor(100*i/Math.max(1,n))+'%');
    await new Promise(r=>setTimeout(r,0));
    t=performance.now();
    return token===STATE.building;
  };
}
// ключ строки по содержимому: ручной выбор переживает перезагрузку файлов
function srcKeys(src){
  const seen=new Map();
  return src.map(s=>{ const b=normalize(s.name)+'|'+canonUnit(s.unit); const n=(seen.get(b)||0)+1; seen.set(b,n); return b+'|'+n; });
}
function ensureManual(row){
  const k=STATE.manual[row.key];
  if(k===undefined||k==='-1') return true;
  if(row.cand.some(c=>c.item.key===k)) return true;
  const it=STATE.idx && STATE.idx.byKey.get(k);
  if(it){ row.cand.push(scoreCand(row.af,row.su,it,STATE.idx)); return true; }
  delete STATE.manual[row.key];
  return false;
}
async function buildRows(){
  const token=++STATE.building; STATE.busy=true; updateBusy();
  const tick=makeTick(token);
  try{
    const p2=STATE.data.p2||null;
    if(STATE.idxSrc!==p2){                       // индекс НСИ перестраивается, только если сменился сам справочник
      const idx= p2? await buildIndex(p2,tick) : null;
      if(token!==STATE.building) return false;
      STATE.idx=idx; STATE.idxSrc=p2;
    }
    const src=STATE.data.src||[], keys=srcKeys(src), rows=[];
    let lost=0;
    for(let i=0;i<src.length;i++){
      const s=src[i], af=features(s.name), su=canonUnit(s.unit);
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
}

/* глобальное назначение: одна позиция НСИ — одной группе одинаковых строк исходника */
function applyGlobalAssignment(){
  STATE.assignNote='';
  for(const r of STATE.rows){ r.pick=0; r.note=''; r.conflict=false; }
  const on=document.getElementById('globalAsg');
  if(!on||!on.checked) return;
  const taken=new Map(), groups=new Map();
  for(const r of STATE.rows){
    const g=r.norm+'|'+r.su, mk=STATE.manual[r.key];
    if(mk!==undefined){ if(mk!=='-1') taken.set(mk,g); continue; }   // ручной выбор фиксирован
    if(!r.cand.length || r.cand[0].score<0.3) continue;
    if(!groups.has(g)) groups.set(g,[]);
    groups.get(g).push(r);
  }
  const G=[...groups.values()], gkey=[...groups.keys()];
  const avail=G.map((rs,gi)=>rs[0].cand.filter(c=>{ const t=taken.get(c.item.key); return t===undefined||t===gkey[gi]; }));
  // связанные компоненты: группы, у которых есть общие кандидаты; каждая решается отдельно
  const parent=G.map((_,i)=>i);
  const find=x=>{ while(parent[x]!==x){ parent[x]=parent[parent[x]]; x=parent[x]; } return x; };
  const owner=new Map();
  avail.forEach((cs,gi)=>cs.forEach(c=>{ const o=owner.get(c.item.key); if(o===undefined) owner.set(c.item.key,gi); else parent[find(gi)]=find(o); }));
  const comps=new Map();
  G.forEach((_,gi)=>{ const r=find(gi); if(!comps.has(r)) comps.set(r,[]); comps.get(r).push(gi); });
  let moved=0, conflicts=0, skipped=0;
  for(const members of comps.values()){
    if(members.length>400){ skipped+=members.length; continue; }
    const cols=[], colIdx=new Map();
    members.forEach(gi=>avail[gi].forEach(c=>{ if(!colIdx.has(c.item.key)){ colIdx.set(c.item.key,cols.length); cols.push(c.item.key); } }));
    const BIG=2, m=Math.max(cols.length, members.length, 1);
    const cost=members.map(gi=>{ const line=new Array(m).fill(BIG); avail[gi].forEach(c=>{ line[colIdx.get(c.item.key)]=1-c.score; }); return line; });
    const asg= members.length>1? hungarian(cost) : null;
    members.forEach((gi,ii)=>{
      let key=null;
      if(asg){ const j=asg[ii]; if(j>=0 && j<cols.length && cost[ii][j]<BIG) key=cols[j]; }
      else if(avail[gi].length) key=avail[gi][0].item.key;
      for(const r of G[gi]){
        const pos= key===null? -1 : r.cand.findIndex(c=>c.item.key===key);
        if(pos<0 || (pos>0 && r.cand[pos].score<0.35)){
          r.conflict=true; r.note='лучшие варианты заняты другими строками — проверьте вручную'; conflicts++;
        } else if(pos>0){ r.pick=pos; r.note='выбрано глобальным назначением'; moved++; }
      }
    });
  }
  const notes=[];
  if(moved) notes.push('переназначено строк — '+moved);
  if(conflicts) notes.push('без свободного варианта — '+conflicts);
  if(skipped) notes.push('назначение пропущено для '+skipped+' групп: слишком большой связанный блок');
  STATE.assignNote=notes.join(' · ');
}
function chosen(row){
  const key=STATE.manual[row.key];
  if(key==='-1') return null;
  if(key!==undefined){ const hit=row.cand.find(c=>c.item.key===key); if(hit) return hit; }
  const c=row.cand[row.pick]||null;
  return c && c.score>=MIN_SHOW ? c : null;     // слабый кандидат не выдаётся за найденное соответствие
}
function rescoreLearned(){
  const k=learnWeight();
  for(const row of STATE.rows){
    for(const c of row.cand){
      const p=learnedProb(c.d,c.unitOk);
      c.score = (p===null)? c.base : (1-k)*c.base+k*p;
      c.calibrated = p!==null;
    }
    row.cand.sort((x,y)=>y.score-x.score);
  }
  applyGlobalAssignment();
}

/* ============================================================
   5. ОТРИСОВКА
   ============================================================ */
const $ = s => document.querySelector(s);
const el=(t,c,txt)=>{const e=document.createElement(t); if(c)e.className=c; if(txt!==undefined)e.textContent=txt; return e;};
const pct = s => Math.round(s*100);
const chipCls = p => p>=85?'ok' : p>=50?'warn' : 'bad';   // те же границы, что в легенде и статистике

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
    <th colspan="4" class="grp">Данные из КСУ НСИ (прил. №2)</th>
  </tr>
  <tr class="h">
    <th>№</th><th>Краткий текст материала</th><th>Ед. изм.</th><th>Кол-во</th><th>Дата просчёта</th>
    <th class="grp">ЕК МТР</th><th>Полное наименование</th><th>Ед. изм.</th><th>Различия в данных, точность совпадения</th>
  </tr>`;
}
function matchCell(row, td){
  const list=row.cand, c=chosen(row);
  if(!c) td.append(el('span','muted','—'));
  else {
    const p=pct(c.score);
    const line=el('div');
    line.append(el('span','chip '+chipCls(p), p+'%'));
    if(c.calibrated) line.append(el('span','tag','калибр.'));
    td.append(line);
    const bar=el('div','bar'); const fill=el('i'); fill.style.width=Math.max(3,p)+'%'; bar.append(fill); td.append(bar);
    td.append(el('div','diff', describeDiff(row.src.unit, c) + (row.note? ' · '+row.note:'')));
  }
  if(!c && row.note) td.append(el('div','diff', row.note));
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
    addSamples(row.key, picked, list.filter(x=>x!==picked));
    rescoreLearned();
    render();
  });
  td.append(sel);
}
function render(){
  renderSlots();
  const tb=$('#tbl tbody'); tb.innerHTML='';
  const thr=+$('#thr').value; $('#thrVal').textContent=thr+'%';
  const qt=tokenize(normalize($('#q').value)), onlyFlag=$('#onlyFlag').checked;
  $('#learnState').textContent = LEARN.trained
    ? 'обучено на '+LEARN.trained+' примерах · вклад в оценку '+Math.round(learnWeight()*100)+'%'
    : (LEARN.samples.length? 'накоплено примеров: '+LEARN.samples.length+' из 8, нужных для калибровки' : 'профиль обучения пуст');
  const notes=[STATE.assignNote];
  if(STATE.lostManual) notes.push('ручной выбор сброшен в '+STATE.lostManual+' строках: позиции нет в новом прил. №2');
  $('#asgNote').textContent=notes.filter(Boolean).join(' · ');
  const more=$('#moreBtn');
  updateBusy();
  if(!STATE.rows.length){
    $('#stats').innerHTML=''; more.classList.add('hidden');
    tb.innerHTML='<tr><td colspan="9"><div class="empty-state">Загрузите исходную таблицу и приложение №2 — итоговая таблица соберётся автоматически.</div></td></tr>';
    return;
  }
  renderHead();
  let ok=0, mid=0, bad=0, manual=0, conflicts=0;
  const visible=[];
  for(const row of STATE.rows){
    const c=chosen(row), p=c? pct(c.score) : 0;
    const isManual=STATE.manual[row.key]!==undefined;
    const flagged=!isManual && (p<thr || row.conflict);   // проверенное вручную повторной проверки не требует
    if(p>=85) ok++; else if(p>=50) mid++; else bad++;
    if(isManual) manual++;
    if(row.conflict && !isManual) conflicts++;
    if(onlyFlag && !flagged) continue;
    if(qt.length){
      const hay=row.norm+' '+(c? c.item.f.norm+' '+normalize(c.item.code||'') : '');
      if(!qt.every(t=>hay.includes(t))) continue;   // все слова запроса, в любом порядке
    }
    visible.push({row,c,flagged,isManual});
  }
  const frag=document.createDocumentFragment();
  for(const {row,c,flagged,isManual} of visible.slice(0,STATE.page)){
    const tr=el('tr', isManual? 'manual' : (flagged?'flagged':''));
    tr.append(el('td','n muted', String(row.i+1)));
    tr.append(el('td','name', row.src.name));
    tr.append(el('td',null, row.src.unit||''));
    tr.append(el('td','n', fmt(row.src.qty)));
    tr.append(el('td','n muted', row.src.date||''));
    tr.append(el('td','code grp', c? (c.item.code||'—') : '—'));
    tr.append(el('td','name', c? c.item.name : ''));
    tr.append(el('td',null, c? (c.item.unit||'') : ''));
    const d=el('td'); tr.append(d); matchCell(row,d);
    frag.append(tr);
  }
  if(visible.length) tb.append(frag);
  else tb.innerHTML='<tr><td colspan="9"><div class="empty-state">Нет строк, удовлетворяющих фильтру.</div></td></tr>';
  const rest=visible.length-STATE.page;
  more.classList.toggle('hidden', rest<=0);
  if(rest>0) more.textContent='Показать ещё '+Math.min(PAGE,rest)+' (осталось '+rest+')';
  const st=$('#stats'); st.innerHTML='';
  const add=(v,l,cls)=>{ const s=el('div','stat '+(cls||'')); s.append(el('div','v',String(v))); s.append(el('div','l',l)); st.append(s); };
  add(STATE.rows.length,'позиций в исходных данных');
  add(ok,'подтверждено (≥85%)','ok');
  add(mid,'к проверке (50–84%)','warn');
  add(bad,'не найдено (<50%)','bad');
  add(manual,'выбрано вручную');
  if(conflicts) add(conflicts,'без свободного варианта при назначении','warn');
}
let renderQueued=0;
function scheduleRender(){ if(renderQueued) return; renderQueued=requestAnimationFrame(()=>{ renderQueued=0; render(); }); }

/* ============================================================
   6. ВЫГРУЗКА И ПРОФИЛЬ ОБУЧЕНИЯ
   ============================================================ */
function exportRows(){
  return STATE.rows.map(row=>{
    const c=chosen(row), mk=STATE.manual[row.key];
    let diff;
    if(c) diff=describeDiff(row.src.unit,c)+(row.note?' · '+row.note:'')+' · '+pct(c.score)+'%'+(mk!==undefined?' · выбрано вручную':'');
    else diff= mk==='-1'? 'нет соответствия (отмечено вручную)' : 'соответствие не найдено'+(row.note?' · '+row.note:'');
    return [row.i+1, row.src.name, row.src.unit||'', row.src.qty, row.src.date||'',
            c? (c.item.code||'') : '', c? c.item.name : '', c? (c.item.unit||'') : '', diff];
  });
}
const HDR2=['№','Краткий текст материала','Ед. изм.','Кол-во','Дата просчёта',
  'ЕК МТР','Полное наименование','Ед. изм.','Различия в данных, точность совпадения'];
const HDR1=['Исходные данные','','','','','Данные из КСУ НСИ (прил. №2)','','',''];

function say(msg,bad){
  const e=document.getElementById('saveMsg'); if(!e) return;
  e.textContent=msg||''; e.style.color = bad? 'var(--bad)' : 'var(--ink-3)';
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
// CSV для русского Excel: «;», десятичная запятая, защита от выполнения формул
const csvCell=v=>{
  if(v===null||v===undefined) return '""';
  if(typeof v==='number') return isFinite(v)? '"'+String(v).replace('.',',')+'"' : '""';
  let s=String(v);
  if(/^[=+\-@\t\r]/.test(s)) s="'"+s;
  return '"'+s.replace(/"/g,'""')+'"';
};
$('#csvBtn').addEventListener('click',()=>{
  const lines=[HDR1,HDR2,...exportRows()].map(r=>r.map(csvCell).join(';'));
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
// недопустимые в XML символы ломают книгу целиком; 32767 — предел длины ячейки Excel
const xesc = s => String(s)
  .replace(/[^\x09\x0A\x0D\x20-\uD7FF\uE000-\uFFFD\u{10000}-\u{10FFFF}]/gu,'')
  .slice(0,32767)
  .replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');
function sheetXml(rows){
  const colLetter=i=>{ let s='',n=i+1; while(n>0){ const r=(n-1)%26; s=String.fromCharCode(65+r)+s; n=Math.floor((n-1)/26);} return s; };
  let xml='<?xml version="1.0" encoding="UTF-8" standalone="yes"?>'+
    '<worksheet xmlns="http://schemas.openxmlformats.org/spreadsheetml/2006/main"><cols>'+
    '<col min="1" max="1" width="5"/><col min="2" max="2" width="42"/><col min="3" max="3" width="9"/><col min="4" max="4" width="10"/><col min="5" max="5" width="13"/>'+
    '<col min="6" max="6" width="12"/><col min="7" max="7" width="52"/><col min="8" max="8" width="9"/><col min="9" max="9" width="46"/></cols><sheetData>';
  rows.forEach((r,ri)=>{
    xml+='<row r="'+(ri+1)+'">';
    r.forEach((v,ci)=>{
      if(v===''||v===null||v===undefined) return;
      const ref=colLetter(ci)+(ri+1), st=' s="'+(ri<2?1:0)+'"';
      if(typeof v==='number') { if(isFinite(v)) xml+='<c r="'+ref+'"'+st+'><v>'+v+'</v></c>'; }
      else xml+='<c r="'+ref+'" t="inlineStr"'+st+'><is><t xml:space="preserve">'+xesc(v)+'</t></is></c>';
    });
    xml+='</row>';
  });
  xml+='</sheetData><mergeCells count="2"><mergeCell ref="A1:E1"/><mergeCell ref="F1:I1"/></mergeCells></worksheet>';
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

$('#profSave').addEventListener('click',()=>{
  const data={version:1, samples:LEARN.samples, w:LEARN.w, keys:FEAT_KEYS};
  download(new Blob([JSON.stringify(data)],{type:'application/json'}),'профиль_обучения_МТР.json');
});
$('#profLoad').addEventListener('click',()=>$('#profInput').click());
$('#profInput').addEventListener('change',async e=>{
  const f=e.target.files[0]; if(!f) return;
  try{
    const d=JSON.parse(await f.text());
    if(!d || !Array.isArray(d.samples)) throw new Error('в файле нет примеров');
    const F=FEAT_KEYS.length;
    const sameKeys=Array.isArray(d.keys) && d.keys.join()===FEAT_KEYS.join();
    const good=d.samples.filter(s=>s && Array.isArray(s.x) && s.x.length===F
      && s.x.every(v=>typeof v==='number'&&isFinite(v)) && (s.y===0||s.y===1));
    if(!good.length) throw new Error('нет корректных примеров');
    const wOk=sameKeys && Array.isArray(d.w) && d.w.length===F+1 && d.w.every(v=>typeof v==='number'&&isFinite(v));
    LEARN.samples=good.slice(-4000); LEARN.w= wOk? d.w : null;
    trainLearner();
    if(STATE.rows.length) rescoreLearned();
    render();
    const dropped=d.samples.length-good.length;
    say('Профиль загружен: примеров — '+good.length+(dropped? ', отброшено повреждённых — '+dropped : ''));
  }catch(err){ say('Не удалось прочитать профиль: '+err.message, true); }
  e.target.value='';
});

/* ============================================================
   7. ЗАГРУЗКА ФАЙЛОВ И УПРАВЛЕНИЕ
   ============================================================ */
async function handleFiles(list){
  const errs=[], infos=[], placedNow={};
  for(const file of list){
    try{
      const sheets=await readWorkbook(await file.arrayBuffer());
      let placed=false, skip=null;
      for(const sh of sheets){
        const kind=detectKind(sh.rows);
        if(!kind) continue;
        if(SKIPPED[kind]){ skip=SKIPPED[kind]; continue; }
        const parsed = kind===KIND.P2? parseP2(sh.rows) : parseSRC(sh.rows);
        if(!parsed.length) continue;
        if(placedNow[kind]) infos.push('два файла одного типа: '+placedNow[kind]+' заменён на '+file.name);
        placedNow[kind]=file.name;
        STATE.files[kind]=file.name; STATE.data[kind]=parsed; placed=true;
        if(parsed.every(x=>!String(x.unit||'').trim()))
          infos.push(file.name+' — колонка единицы измерения не найдена, ед. изм. не проверяется');
        break;
      }
      if(!placed){
        if(skip) infos.push(file.name+' — '+skip);
        else errs.push(file.name+' — не удалось определить тип приложения');
      }
    }catch(e){ errs.push(file.name+' — '+e.message); }
  }
  // ручной выбор не сбрасываем: он привязан к содержимому строк и переживает догрузку
  STATE.page=PAGE;
  if(STATE.data.src){ if(await buildRows()===false) return; }
  else { STATE.building++; STATE.rows=[]; }
  render();
  const msgs=[...errs, ...infos];
  $('#fileHint').textContent = msgs.length? msgs.join(' · ') : 'Файлы обработаны в браузере, никуда не отправлялись';
  $('#fileHint').style.color = errs.length? 'var(--bad)' : 'var(--ink-3)';
}
const drop=$('#drop');
['dragenter','dragover'].forEach(ev=>drop.addEventListener(ev,e=>{e.preventDefault(); drop.classList.add('hot');}));
['dragleave','drop'].forEach(ev=>drop.addEventListener(ev,e=>{e.preventDefault(); drop.classList.remove('hot');}));
drop.addEventListener('drop',e=>handleFiles([...e.dataTransfer.files]));
$('#pickBtn').addEventListener('click',()=>$('#fileInput').click());
$('#fileInput').addEventListener('change',e=>{ handleFiles([...e.target.files]); e.target.value=''; });
$('#thr').addEventListener('input',()=>{ STATE.page=PAGE; scheduleRender(); });
$('#onlyFlag').addEventListener('change',()=>{ STATE.page=PAGE; render(); });
let qTimer=0;
$('#q').addEventListener('input',()=>{ clearTimeout(qTimer); qTimer=setTimeout(()=>{ STATE.page=PAGE; render(); },180); });
$('#moreBtn').addEventListener('click',()=>{ STATE.page+=PAGE; render(); });
$('#globalAsg').addEventListener('change',()=>{ applyGlobalAssignment(); render(); });
$('#resetBtn').addEventListener('click',()=>{
  STATE.building++; STATE.busy=false; progress('');
  STATE.files={}; STATE.data={}; STATE.rows=[]; STATE.manual={}; STATE.idx=null; STATE.idxSrc=null; STATE.lostManual=0; STATE.page=PAGE;
  $('#fileInput').value=''; $('#fileHint').textContent='Поддерживаются .xlsx и .xlsm'; $('#fileHint').style.color='';
  render();
});

/* демонстрационный набор — фрагменты реальных приложений */
const DEMO={
  src:[{name:'Уголок 50х50х5',unit:'т',qty:0.8,date:'09.07.2026'},
       {name:'Розетка Nikomax',unit:'шт',qty:1,date:'09.07.2026'},
       {name:'Фиксатор NILED BIC-50.90',unit:'шт',qty:1,date:'09.07.2026'},
       {name:'Лента сигнальная ЛСЭ 450',unit:'шт',qty:2,date:'09.07.2026'},
       {name:'Клемма заземления FC37303, DKC',unit:'шт',qty:4,date:'09.07.2026'}],
  p2:[{name:'Уголок равнополочный горячекатаный 50х50х5 ГОСТ 8509-93 09Г2С ГОСТ 19281-2014',code:'665282',unit:'Тонна',row:1},
      {name:'Корпус розетки настенной, 2 порта, со шторками, цвет белый, NMC-MB2P-ST-WT, Nikomax',code:'840911',unit:'Штука',row:2},
      {name:'Фиксатор дистанционный NILED BIC-50.90',code:'783766',unit:'796 Штука',row:3},
      {name:'Лента сигнальная Электра ЛСЭ 450 с логотипом Осторожно кабель, цвет красный, 0,45х100 м ТУ 2245-002-21696750-2002',code:'944788',unit:'м',row:4},
      {name:'Клемма заземления FC37303, DKC',code:'987098',unit:'шт',row:5}]
};
$('#demoBtn').addEventListener('click',async ()=>{
  STATE.data={src:DEMO.src, p2:DEMO.p2};
  STATE.files={src:'демо · исходные данные.xlsx', p2:'демо · прил. №2.xlsx'};
  STATE.page=PAGE;
  if(await buildRows()!==false) render();
});
render();
</script>
```

## Как проверить

1. «Показать на примере». У ленты сигнальной в «Различиях» должно быть «ед. изм.: шт ≠ м», а оценка ниже, чем раньше. Единица фиксатора «796 Штука» должна совпасть с «шт» без замечаний.
2. Выберите вариант вручную в любой строке, затем перетащите тот же исходник заново. Выбор должен сохраниться.
3. Включите взаимно однозначное назначение и сделайте две строки, которые претендуют на одну позицию. Вторая строка должна получить пометку «лучшие варианты заняты» и появиться в фильтре «только требующие проверки».
4. Выгрузите CSV и откройте в Excel. Количество 0,8 должно читаться как число.
5. Загрузите большую книгу НСИ. В строке состояния должен идти процент, а страница должна прокручиваться во время расчёта.
