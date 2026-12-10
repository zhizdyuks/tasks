## Почему в «Ед. изм.» везде «не найдено» (п. 3)

Ошибка во втором `<script>`, который дорисовывает таблицу. Он ищет ячейку с процентом совпадения по жёстко заданному индексу `[7]`. Индексы считаются с нуля, поэтому `7` — это 8-я колонка, «Ед. изм.» из КСУ НСИ, а не 9-я «Различия…». Чипа с процентом в этой ячейке нет, и скрипт вставляет туда заглушку `chip bad` с текстом «не найдено». По той же причине у настоящих чипов в колонке «Различия» не было подписи «подтверждено / проверить».

Индексы колонок всё равно меняются из-за п. 2, поэтому я ищу ячейку по классу `td.match`, а не по номеру.

## Правки

### CSS (в `<style>`)

**1.** В `:root` замените строку с `--c1w`/`--c2w`:
```css
  --c1w:calc(var(--fs-scale)*64px); --c2w:calc(var(--fs-scale)*128px); --c3w:calc(var(--fs-scale)*224px);
```

**2.** Строку для крупных размеров шрифта:
```css
:root[data-text-size^="ax"]{--pin:static; --c1w:auto; --c2w:auto; --c3w:auto}
```

**3.** В `.tablewrap` замените `scroll-padding-left:...` на:
```css
scroll-padding-left:calc(var(--c1w) + var(--c2w) + var(--c3w));
```

**4.** Колонка «Различия» теперь 8-я:
```css
thead tr.h th:nth-child(8){white-space:normal; min-width:200px}
```
(вместо строки с `nth-child(9), nth-child(12)`)

**5.** `thead tr.h th:nth-child(-n+2){white-space:normal}` → `thead tr.h th:nth-child(-n+3){white-space:normal}`

**6. (п. 1)** Блок закреплённых колонок `@media (min-width:721px){ thead tr.h th:nth-child(1)... }` замените целиком. Разделитель был в `border-right` у 2-й колонки, здесь его нет:
```css
@media (min-width:721px){
  thead tr.h th:nth-child(1), tbody td:not([colspan]):nth-child(1){position:var(--pin,sticky); left:0; width:var(--c1w); min-width:var(--c1w); max-width:var(--c1w)}
  thead tr.h th:nth-child(2), tbody td:not([colspan]):nth-child(2){position:var(--pin,sticky); left:var(--c1w); width:var(--c2w); min-width:var(--c2w); max-width:var(--c2w)}
  thead tr.h th:nth-child(3), tbody td:not([colspan]):nth-child(3){position:var(--pin,sticky); left:calc(var(--c1w) + var(--c2w)); width:var(--c3w); min-width:var(--c3w); max-width:var(--c3w)}
  tbody td:not([colspan]):nth-child(-n+3){z-index:2}
  thead tr.h th:nth-child(-n+3){z-index:5}
}
```

**7.** В мобильном блоке `@media (max-width:720px)` наименование теперь 3-я ячейка:
```css
  tbody td:nth-child(3){font-size:var(--fz-15); font-weight:600; padding-top:2px}
```
(вместо `tbody td:nth-child(2){...}`)

**8. (п. 5)** После правил `select.pick ...` добавьте:
```css
select.pick.inline{margin-top:0; width:auto; min-width:64px}
```

### HTML (п. 5)

В `.toolbar` сразу после `<label>` с `#globalAsg` вставьте:
```html
      <label class="f">вариантов в списке подбора
        <select class="pick inline" id="topN">
          <option>1</option><option>2</option><option>3</option><option>4</option><option>5</option>
          <option selected>6</option><option>7</option><option>8</option><option>9</option><option>10</option>
        </select>
      </label>
```

### Второй `<script>` (enhancer)

**9.** `var GROUP_AT={0:0,5:1};` → `var GROUP_AT={0:0,4:1};`

**10. (п. 3)** Замените блок `[7].forEach(function(k){ ... });` на:
```js
    var td=tr.querySelector('td.match');
    if(td){
      var chip=td.querySelector(':scope > div > .chip');
      if(chip){
        var c=chip.classList.contains('ok')?'ok':chip.classList.contains('warn')?'warn':'bad';
        chip.setAttribute('data-word',WORD[c]);
      } else {
        var s=document.createElement('span'); s.className='chip bad'; s.setAttribute('data-word',WORD.bad); s.setAttribute('data-synth','1');
        td.insertBefore(s,td.firstChild);
      }
    }
```

**11.** Функцию `headCells` замените так, чтобы она делила группу из 4 колонок на 3 закреплённые и 1 обычную:
```js
  function headCells(){
    var SRC_COLS=4, PIN=3;
    var g=th.querySelector('tr.g th:first-child');
    if(g && g.getAttribute('colspan')===String(SRC_COLS)){
      g.setAttribute('colspan',String(PIN));
      var x=document.createElement('th'); x.setAttribute('colspan',String(SRC_COLS-PIN)); x.setAttribute('aria-hidden','true'); x.className='gx';
      g.parentNode.insertBefore(x,g.nextSibling);
    }
  }
```

### Основной `<script>`

**12.** В `detectKind` после строки с `'краткий текст материала'` добавьте:
```js
  if(flat.includes('наименование материала поставщика')) return KIND.SRC;
```

**13. (п. 2)** `parseSRC` целиком. Теперь функция читает номер заявки, а количество и дату не читает. Поиск колонки наименования принимает и старый, и новый заголовок:
```js
function parseSRC(rows){
  const isName=c=>c.includes('краткий текст материала')||c.includes('наименование материала поставщика');
  const h=findRow(rows,r=>r.some(isName));
  if(h<0) return [];
  const hdr=rows[h];
  const cName=hdr.findIndex(c=>isName(low(c)));
  const cUnit=unitCol(hdr);
  const cReq=colWith(hdr,'номер заявки','№ заявки','заявк');
  const items=[];
  for(let i=h+1;i<rows.length;i++){
    const r=rows[i]; if(!r||!String(r[cName]||'').trim()) continue;
    items.push({name:String(r[cName]), unit:cUnit>=0? String(r[cUnit]||'') : '', req:cReq>=0? String(r[cReq]||'').trim() : '', row:i+1});
  }
  return items;
}
```

**14. (п. 5)** Кандидатов теперь считается до 10, а в списке показывается столько, сколько выбрано. В `buildRows` замените `matchAll(af,su,STATE.idx,6)` на `matchAll(af,su,STATE.idx,10)`.

**15. (п. 4)** В `renderSlots`: `[KIND.SRC,'Исходные данные']` → `[KIND.SRC,'Предложение поставщика']`.

**16. (пп. 2, 4)** `renderHead`:
```js
function renderHead(){
  $('#tbl thead').innerHTML=`
  <tr class="g">
    <th colspan="4">Предложение поставщика</th>
    <th colspan="4" class="grp">Данные из КСУ НСИ (прил. №2)</th>
  </tr>
  <tr class="h">
    <th>№</th><th>Номер заявки</th><th>Наименование материала поставщика</th><th>Ед. изм.</th>
    <th class="grp">ЕК МТР</th><th>Полное наименование</th><th>Ед. изм.</th><th>Различия в данных, точность совпадения</th>
  </tr>`;
}
```

**17. (п. 5)** Начало `matchCell` до строки `const sel=el('select','pick');` замените на:
```js
function matchCell(row, td){
  const c=chosen(row);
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
  if(!row.cand.length) return;
  const list=row.cand.slice(0, +$('#topN').value||6);
  if(c && !list.includes(c)) list.push(c);   // выбранный вариант виден всегда, даже если он дальше N
```
Остаток функции не меняется.

**18.** В `render()`:
- оба `colspan="9"` в пустых состояниях замените на `colspan="8"`;
- в поиске добавьте номер заявки:
  ```js
  const hay=row.norm+' '+normalize(row.src.req||'')+' '+(c? c.item.f.norm+' '+normalize(c.item.code||'') : '');
  ```
- сборку ячеек строки замените на:
  ```js
    tr.append(el('td','n muted', String(row.i+1)));
    tr.append(el('td','code', row.src.req||''));
    tr.append(el('td','name', row.src.name));
    tr.append(el('td',null, row.src.unit||''));
    tr.append(el('td','code grp', c? (c.item.code||'—') : '—'));
    tr.append(el('td','name', c? c.item.name : ''));
    tr.append(el('td',null, c? (c.item.unit||'') : ''));
    const d=el('td','match'); tr.append(d); matchCell(row,d);
  ```
- `add(STATE.rows.length,'позиций в исходных данных');` → `add(STATE.rows.length,'позиций в предложении поставщика');`

**19.** Выгрузка:
```js
    return [row.i+1, row.src.req||'', row.src.name, row.src.unit||'',
            c? (c.item.code||'') : '', c? c.item.name : '', c? (c.item.unit||'') : '', diff];
```
(конец `exportRows`)
```js
const HDR2=['№','Номер заявки','Наименование материала поставщика','Ед. изм.',
  'ЕК МТР','Полное наименование','Ед. изм.','Различия в данных, точность совпадения'];
const HDR1=['Предложение поставщика','','','','Данные из КСУ НСИ (прил. №2)','','',''];
```
В `sheetXml` замените блок `<cols>` и объединения ячеек:
```js
    '<col min="1" max="1" width="5"/><col min="2" max="2" width="14"/><col min="3" max="3" width="42"/><col min="4" max="4" width="9"/>'+
    '<col min="5" max="5" width="12"/><col min="6" max="6" width="52"/><col min="7" max="7" width="9"/><col min="8" max="8" width="46"/></cols><sheetData>';
```
```js
  xml+='</sheetData><mergeCells count="2"><mergeCell ref="A1:D1"/><mergeCell ref="E1:H1"/></mergeCells></worksheet>';
```

**20.** В `handleFiles` после проверки единиц измерения добавьте предупреждение об отсутствии колонки заявки:
```js
        if(kind===KIND.SRC && parsed.every(x=>!x.req))
          infos.push(file.name+' — колонка «Номер заявки» не найдена');
```

**21.** Обработчик для списка вариантов (рядом с остальными, например после `#globalAsg`):
```js
$('#topN').addEventListener('change',()=>render());
```

**22.** В демо-данных `DEMO.src` замените поля `qty`/`date` на `req`, например:
```js
  src:[{name:'Уголок 50х50х5',unit:'т',req:'З-0141'},
       {name:'Розетка Nikomax',unit:'шт',req:'З-0141'},
       {name:'Фиксатор NILED BIC-50.90',unit:'шт',req:'З-0142'},
       {name:'Лента сигнальная ЛСЭ 450',unit:'шт',req:'З-0142'},
       {name:'Клемма заземления FC37303, DKC',unit:'шт',req:'З-0143'}],
```

## Что я решил сам и что ещё стоит проверить

- **Закрепление колонок.** Раньше при горизонтальной прокрутке слева оставались «№» и наименование. Теперь закреплены «№», «Номер заявки» и «Наименование материала поставщика», то есть все колонки группы, кроме «Ед. изм.».
- **Без разделителя** закреплённые колонки при прокрутке вправо сливаются с остальной таблицей. Скрипт уже ставит класс `is-scrolled` на `.tablewrap`, когда таблица прокручена. Если захотите показывать линию только в этот момент, хватит одной строки CSS: `.is-scrolled tbody td:nth-child(3){box-shadow:1px 0 0 var(--grp-line)}`.
- **Входной файл.** Колонка наименования ищется и по «Краткий текст материала», и по «Наименование материала поставщика». Номер заявки ищется по заголовку, где есть «заявк».
- **Глобальное назначение** теперь выбирает из 10 кандидатов вместо 6. Иногда это может дать другое назначение, чем раньше. Если назначение выбрало вариант дальше выбранного N, он всё равно добавится в список.
- **Поиск** теперь находит строки и по номеру заявки. Об этом вы не просили, отключается удалением `normalize(row.src.req||'')` из `hay`.
- **Кнопка «Проверить на ваших данных»** в разделе диагностики не работает: в коде нет её обработчика. Я её не трогал.

Код я не запускал, правки сверены только по тексту. После вставки проверьте на демо-примере, что «не найдено» пропало из колонки «Ед. изм.».
