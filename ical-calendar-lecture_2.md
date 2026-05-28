# 📅 iCal 行事曆系統開發講義

## Vue 3 + Google Sheets + iCal 格式整合實作

---

## 目錄

1. [iCal 格式規格](#一ical-格式規格)
2. [專案架構設計](#二專案架構設計)
3. [iCal 解析器實作](#三ical-解析器實作)
4. [iCal 產生器實作](#四ical-產生器實作)
5. [Vue 3 Composition API 核心](#五vue-3-composition-api-核心)
6. [Google Sheets 後端設定](#六google-sheets-後端設定)
7. [前後端 API 整合](#七前後端-api-整合)
8. [月曆 UI 實作](#八月曆-ui-實作)
9. [匯入匯出流程](#九匯入匯出流程)
10. [Vue vs React 語法對照](#十vue-vs-react-語法對照)

---

## 一、iCal 格式規格

### 1.1 iCal 是什麼？

iCal（iCalendar）是 RFC 5545 定義的行事曆資料交換標準格式，副檔名為 `.ics`。

Google 日曆、Apple 行事曆、Outlook 都支援此格式，是行事曆互通的通用語言。

### 1.2 檔案結構

```
BEGIN:VCALENDAR          ← 行事曆開始
VERSION:2.0              ← iCal 版本
PRODID:-//產品名稱//語言  ← 產品識別碼
CALSCALE:GREGORIAN       ← 曆法（公曆）
METHOD:PUBLISH           ← 發布方式
X-WR-CALNAME:行事曆名稱  ← 自訂屬性
X-WR-TIMEZONE:Asia/Taipei ← 時區

  BEGIN:VEVENT           ← 事件開始
  DTSTART;VALUE=DATE:20260910  ← 開始日期
  DTEND;VALUE=DATE:20260911    ← 結束日期（通常+1天）
  DTSTAMP:20260528T135131Z     ← 建立時間戳記（UTC）
  UID:cal-11-20260910@calendar ← 唯一識別碼
  SUMMARY:【學生活動】新生開學典禮  ← 事件標題
  CATEGORIES:學生活動           ← 分類標籤
  DESCRIPTION:克難坡巡禮、系務講習  ← 詳細說明
  END:VEVENT             ← 事件結束

END:VCALENDAR            ← 行事曆結束
```

### 1.3 日期時間格式

| 格式 | 範例 | 說明 |
|---|---|---|
| 純日期 | `DTSTART;VALUE=DATE:20260910` | 全天事件 |
| 含時間 | `DTSTART:20260910T090000` | 特定時間（本地） |
| UTC 時間 | `DTSTART:20260910T010000Z` | UTC+0 標準時間 |

### 1.4 關鍵屬性清單

| 屬性 | 必填 | 說明 |
|---|---|---|
| `DTSTART` | ✅ | 開始日期/時間 |
| `DTEND` | 建議 | 結束日期/時間 |
| `SUMMARY` | ✅ | 事件標題 |
| `UID` | ✅ | 全域唯一識別碼 |
| `DTSTAMP` | ✅ | 物件建立時間 |
| `CATEGORIES` | 選填 | 分類 |
| `DESCRIPTION` | 選填 | 詳細說明 |
| `LOCATION` | 選填 | 地點 |
| `RRULE` | 選填 | 重複規則 |

---

## 二、專案架構設計

### 2.1 系統架構圖

```
┌─────────────────────────────────────────────────────┐
│                    使用者瀏覽器                        │
│                                                       │
│  ┌─────────────────────────────────────────────────┐ │
│  │           Vue 3 前端應用程式                       │ │
│  │                                                   │ │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────┐   │ │
│  │  │ 月曆視圖  │  │ 事件列表  │  │ 匯入/匯出    │   │ │
│  │  └──────────┘  └──────────┘  └──────────────┘   │ │
│  │                                                   │ │
│  │  ┌─────────────────────────────────────────────┐ │ │
│  │  │         iCal 解析器 / 產生器                  │ │ │
│  │  └─────────────────────────────────────────────┘ │ │
│  │                                                   │ │
│  │  ┌─────────────────────────────────────────────┐ │ │
│  │  │         Google Sheets API 連接層              │ │ │
│  │  └─────────────────────────────────────────────┘ │ │
│  └─────────────────────────────────────────────────┘ │
│                          │                            │
│                    localStorage                       │
└──────────────────────────┼──────────────────────────┘
                           │ HTTPS fetch
                           ▼
         ┌─────────────────────────────────┐
         │   Google Apps Script Web App    │
         │     (作為 REST API 後端)         │
         └─────────────────────────────────┘
                           │
                           ▼
         ┌─────────────────────────────────┐
         │        Google Sheets            │
         │  (行事曆資料庫)                   │
         └─────────────────────────────────┘
```

### 2.2 元件結構

```
App（根元件）
├── TopBar（頂列）
│   ├── 匯入 iCal 按鈕
│   ├── 匯出 iCal 按鈕
│   └── 新增事件按鈕
├── SettingsPanel（Google Sheets 設定）
├── CalendarView（月曆視圖）
│   ├── MonthNavigator（月份導覽）
│   ├── CalendarGrid（月曆格）
│   └── EventDetail（右側詳情）
├── EventList（事件列表）
│   ├── FilterBar（篩選列）
│   └── EventItem × N（事件項目）
└── AddEventModal（新增事件彈窗）
```

---

## 三、iCal 解析器實作

```javascript
// ── iCal 解析器 ──
function parseICS(text) {
  const events = [];
  
  // 步驟一：分割 VEVENT 區塊
  const vevents = text.split('BEGIN:VEVENT').slice(1);

  for (const block of vevents) {
    // 步驟二：處理行折疊（長行用空格縮排延續）
    const unfolded = block
      .replace(/\r\n\s/g, '')   // CRLF + 空格 → 合併
      .replace(/\n\s/g, '');    // LF + 空格 → 合併

    const lines = unfolded.split(/\r?\n/).filter(Boolean);

    // 步驟三：解析每個屬性
    const get = (key) => {
      const line = lines.find(l =>
        l.startsWith(key + ':') || l.startsWith(key + ';')
      );
      if (!line) return '';
      // 取冒號後的值
      return line.replace(/^[^:]+:/, '').trim();
    };

    // 步驟四：提取關鍵欄位
    const dtstart = get('DTSTART').replace(/[T\-]/g,'').slice(0,8);
    const uid     = get('UID') || ('ev-' + Math.random().toString(36).slice(2));
    const summary = get('SUMMARY');
    const cats    = get('CATEGORIES') || '其他';
    const desc    = get('DESCRIPTION');

    if (!dtstart || !summary) continue;

    // 步驟五：格式化日期 YYYYMMDD → YYYY-MM-DD
    const y = dtstart.slice(0,4);
    const m = dtstart.slice(4,6);
    const d = dtstart.slice(6,8);

    events.push({
      uid,
      title:       summary,
      category:    cats,
      dtstart:     `${y}-${m}-${d}`,
      description: desc,
    });
  }

  return events;
}
```

**解析流程說明：**

```
iCal 文字
   │
   ▼ split('BEGIN:VEVENT')
各個 VEVENT 區塊
   │
   ▼ unfold（合併折疊行）
乾淨的屬性行
   │
   ▼ get('DTSTART'), get('SUMMARY')...
各屬性值
   │
   ▼ 格式化 & 驗證
JavaScript 事件物件
```

---

## 四、iCal 產生器實作

```javascript
// ── iCal 產生器 ──
function generateICS(events) {
  // RFC 5545：時間戳格式 YYYYMMDDTHHMMSSZ
  const ts = new Date().toISOString()
    .replace(/[-:.]/g,'').slice(0,15) + 'Z';

  // 行事曆標頭
  const lines = [
    'BEGIN:VCALENDAR',
    'VERSION:2.0',
    'PRODID:-//校園行事曆//ZH',
    'CALSCALE:GREGORIAN',
    'METHOD:PUBLISH',
    'X-WR-CALNAME:校園行事曆',
    'X-WR-TIMEZONE:Asia/Taipei',
  ];

  for (const ev of events) {
    // YYYYMMDD 格式
    const dtstart = ev.dtstart.replace(/-/g,'');

    // 結束日期 = 開始日期 + 1（全天事件規範）
    const nextDay = new Date(ev.dtstart);
    nextDay.setDate(nextDay.getDate() + 1);
    const dtend = nextDay.toISOString().slice(0,10).replace(/-/g,'');

    lines.push('BEGIN:VEVENT');
    lines.push(`DTSTART;VALUE=DATE:${dtstart}`);
    lines.push(`DTEND;VALUE=DATE:${dtend}`);
    lines.push(`DTSTAMP:${ts}`);
    lines.push(`UID:${ev.uid}`);
    lines.push(`SUMMARY:【${ev.category}】${ev.title}`);
    lines.push(`CATEGORIES:${ev.category}`);
    if (ev.description) {
      // 換行符號需跳脫
      lines.push(`DESCRIPTION:${ev.description.replace(/\n/g,'\\n')}`);
    }
    lines.push('END:VEVENT');
  }

  lines.push('END:VCALENDAR');

  // RFC 5545 規定行尾用 CRLF（\r\n）
  return lines.join('\r\n');
}

// ── 觸發下載 ──
function downloadICS(events) {
  const content = generateICS(events);
  const blob = new Blob([content], { type: 'text/calendar;charset=utf-8' });
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'calendar.ics';
  a.click();
  URL.revokeObjectURL(a.href);
}
```

---

## 五、Vue 3 Composition API 核心

### 5.1 ref vs computed vs watch

```javascript
// ── 響應式資料 ──
const events      = ref([]);         // 事件列表（陣列）
const calYear     = ref(2026);       // 當前年份
const calMonth    = ref(7);          // 當前月份（0-indexed）
const selectedDate= ref('');         // 選取的日期
const searchQ     = ref('');         // 搜尋關鍵字

// ── 計算屬性（自動追蹤依賴）──
const filteredEvents = computed(() => {
  return events.value.filter(ev => {
    const searchOk = !searchQ.value ||
      ev.title.toLowerCase().includes(searchQ.value.toLowerCase());
    return searchOk;
  });
});

// ── 副作用（監聽變化）──
watch(gsUrl, (newUrl) => {
  localStorage.setItem('gsUrl', newUrl);
  testGsConnection();  // 自動重新測試連線
});

// ── 生命週期 ──
onMounted(() => {
  loadLocalStorage();   // 頁面載入時讀取本地資料
  testGsConnection();   // 嘗試連接 Google Sheets
});
```

### 5.2 同 React 的對應概念

| 功能 | Vue 3 | React |
|---|---|---|
| 響應式資料 | `ref(初始值)` | `useState(初始值)` |
| 計算值 | `computed(() => ...)` | `useMemo(() => ..., [deps])` |
| 副作用 | `watch(source, fn)` | `useEffect(fn, [deps])` |
| 掛載後執行 | `onMounted(fn)` | `useEffect(fn, [])` |
| 讀取值 | `events.value` | `events`（直接） |
| 修改值 | `events.value = [...]` | `setEvents([...])` |

### 5.3 月曆格計算（純函式）

```javascript
function buildCalCells(year, month) {
  const first = new Date(year, month, 1);    // 本月第1天
  const last  = new Date(year, month+1, 0);  // 本月最後一天
  const today = fmtDate(new Date());
  const cells = [];

  // ① 補前月尾巴（第一天是星期幾就補幾格）
  for (let i = 0; i < first.getDay(); i++) {
    const d = new Date(year, month, 1 - first.getDay() + i);
    cells.push({ date:fmtDate(d), day:d.getDate(), cur:false, isToday:false });
  }

  // ② 本月所有天
  for (let d = 1; d <= last.getDate(); d++) {
    const dt = new Date(year, month, d);
    const ds = fmtDate(dt);
    cells.push({ date:ds, day:d, cur:true, isToday:ds===today });
  }

  // ③ 補後月頭（補滿42格 = 6週）
  const rem = 42 - cells.length;
  for (let i = 1; i <= rem; i++) {
    const d = new Date(year, month+1, i);
    cells.push({ date:fmtDate(d), day:d.getDate(), cur:false, isToday:false });
  }

  return cells;  // 共 42 個格子
}
```

---

## 六、Google Sheets 後端設定

### 6.1 建立 Google Sheets

1. 開啟 [Google Sheets](https://sheets.google.com)，建立新試算表
2. 第一列設定表頭（A~H）：

```
A: uid | B: title | C: category | D: dtstart | E: dtend | F: description | G: created | H: source
```

### 6.2 部署 Google Apps Script

點選「擴充功能 → Apps Script」，貼入以下程式碼：

```javascript
// ── Google Apps Script 後端（支援 JSONP + no-cors）──
const SHEET_NAME = '事件';

// doGet：支援 JSONP callback 參數（解決 file:// CORS 問題）
function doGet(e) {
  const action   = e.parameter.action   || 'get';
  const callback = e.parameter.callback || '';

  let result;
  if (action === 'ping') {
    result = { status: 'ok', timestamp: new Date().toISOString() };
  } else if (action === 'get') {
    const events = getAllEvents();
    result = { status: 'ok', events, count: events.length };
  } else {
    result = { status: 'error', message: '未知操作' };
  }

  const json = JSON.stringify(result);

  // JSONP 模式（callback 有值）→ 回傳 callbackName(json)
  if (callback) {
    return ContentService
      .createTextOutput(callback + '(' + json + ')')
      .setMimeType(ContentService.MimeType.JAVASCRIPT);
  }
  return ContentService.createTextOutput(json)
    .setMimeType(ContentService.MimeType.JSON);
}

// doPost：接受 text/plain body（no-cors 只能送 simple content-type）
function doPost(e) {
  let body;
  try {
    body = JSON.parse(e.postData.contents);
  } catch {
    return jsonRes({ status: 'error', message: 'JSON 解析失敗' });
  }

  const action = body.action;
  if (action === 'add')    { addEvent(body.event);          return jsonRes({ status:'ok', message:'新增成功' }); }
  if (action === 'setAll') { setAllEvents(body.events||[]); return jsonRes({ status:'ok', message:'更新完成' }); }
  if (action === 'delete') { deleteEventByUid(body.uid);    return jsonRes({ status:'ok', message:'刪除成功' }); }
  return jsonRes({ status: 'error', message: '未知操作' });
}

function getSheet() {
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  let sh = ss.getSheetByName(SHEET_NAME);
  if (!sh) {
    sh = ss.insertSheet(SHEET_NAME);
    sh.appendRow(['uid','title','category','dtstart','dtend','description','created']);
  }
  return sh;
}

function getAllEvents() {
  const sh = getSheet();
  const data = sh.getDataRange().getValues();
  if (data.length <= 1) return [];
  const headers = data[0];

  // 將 Google Sheets Date 物件轉為 YYYY-MM-DD 字串
  function toDateStr(val) {
    if (!val) return '';
    if (val instanceof Date) {
      // Sheets 回傳的 Date 物件，格式化為 YYYY-MM-DD
      const y = val.getFullYear();
      const m = String(val.getMonth() + 1).padStart(2, '0');
      const d = String(val.getDate()).padStart(2, '0');
      return `${y}-${m}-${d}`;
    }
    return String(val);
  }

  const DATE_COLS = new Set(['dtstart', 'dtend', 'created']);

  return data.slice(1).map(row => {
    const ev = {};
    headers.forEach((h, i) => {
      ev[h] = DATE_COLS.has(h) ? toDateStr(row[i]) : (row[i] || '');
    });
    return ev;
  }).filter(ev => ev.uid);
}

function addEvent(ev) {
  getSheet().appendRow([ev.uid, ev.title, ev.category, ev.dtstart,
    ev.dtend||ev.dtstart, ev.description||'', new Date().toISOString()]);
}

function setAllEvents(events) {
  const sh = getSheet();
  sh.clearContents();
  sh.appendRow(['uid','title','category','dtstart','dtend','description','created']);
  events.forEach(ev => sh.appendRow([ev.uid, ev.title, ev.category, ev.dtstart,
    ev.dtend||ev.dtstart, ev.description||'', new Date().toISOString()]));
}

function deleteEventByUid(uid) {
  const sh = getSheet(), data = sh.getDataRange().getValues();
  for (let i = data.length-1; i >= 1; i--) {
    if (data[i][0] === uid) { sh.deleteRow(i+1); break; }
  }
}

function jsonRes(data) {
  return ContentService.createTextOutput(JSON.stringify(data))
    .setMimeType(ContentService.MimeType.JSON);
}
```

### 6.3 部署為 Web App

1. 點選「部署 → 新增部署作業」
2. 類型選「網頁應用程式」
3. 設定：
   - **誰可以執行**：`所有人`
   - **存取身份**：`以我的身分執行`
4. 複製部署 URL（格式：`https://script.google.com/macros/s/xxxxx/exec`）
5. 貼入前端的「Google Apps Script URL」欄位

### 6.4 CORS 注意事項

Apps Script 預設允許跨域存取，但若出現問題，在 `doGet` 和 `doPost` 中加入：

```javascript
function setCORSHeaders(response) {
  return response
    .setHeader('Access-Control-Allow-Origin', '*')
    .setHeader('Access-Control-Allow-Methods', 'GET, POST')
    .setHeader('Access-Control-Allow-Headers', 'Content-Type');
}
```

---

## 七、前後端 API 整合

### 7.1 API 端點規格

| 操作 | 方法 | 參數 | 說明 |
|---|---|---|---|
| 測試連線 | GET | `?action=ping` | 回傳 `{status:"ok"}` |
| 取得所有事件 | GET | `?action=get` | 回傳事件陣列 |
| 新增單一事件 | POST | `{action:"add", event:{...}}` | 新增一筆 |
| 覆蓋全部事件 | POST | `{action:"setAll", events:[...]}` | 全部更新 |
| 刪除事件 | POST | `{action:"delete", uid:"..."}` | 依 UID 刪除 |

### 7.2 前端 API 呼叫範例

```javascript
// ── 測試連線 ──
async function testGsConnection() {
  try {
    const res = await fetch(gsUrl.value + '?action=ping');
    const data = await res.json();
    gsConnected.value = data.status === 'ok';
  } catch {
    gsConnected.value = false;
  }
}

// ── 從 GS 同步 ──
async function syncFromGS() {
  const res = await fetch(gsUrl.value + '?action=get');
  const data = await res.json();
  if (data.events) {
    events.value = data.events.sort((a,b) =>
      a.dtstart.localeCompare(b.dtstart)
    );
    localStorage.setItem('calendarEvents', JSON.stringify(events.value));
  }
}

// ── 推送至 GS ──
async function pushToGS() {
  await fetch(gsUrl.value, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      action: 'setAll',
      events: events.value
    })
  });
}
```

---

## 八、月曆 UI 實作

### 8.1 月曆格樣板（Vue 模板語法）

```html
<div class="cal-grid">
  <!-- 星期標題列 -->
  <div class="cal-wdays">
    <div class="cal-wd" v-for="d in ['日','一','二','三','四','五','六']" :key="d">
      {{ d }}
    </div>
  </div>

  <!-- 日期格（42格 = 6週）-->
  <div class="cal-days">
    <div
      v-for="cell in calCells"
      :key="cell.key"
      class="cal-cell"
      :class="{
        'other-month': !cell.cur,    ← 非本月（灰淡）
        'today': cell.isToday,       ← 今天（藍底）
        'selected': cell.date === selectedDate  ← 選取（淺藍）
      }"
      @click="selectedDate = cell.date"
    >
      <div class="day-num">{{ cell.day }}</div>

      <!-- 事件膠囊（最多顯示3個）-->
      <div
        v-for="(ev, i) in getEventsForDate(cell.date)"
        v-if="i < 3"
        :key="ev.uid"
        class="ev-pill"
        :style="{ background: catColor(ev.category) }"
      >
        {{ ev.title }}
      </div>

      <!-- 超過3個顯示 +N -->
      <div class="ev-more" v-if="getEventsForDate(cell.date).length > 3">
        +{{ getEventsForDate(cell.date).length - 3 }}
      </div>
    </div>
  </div>
</div>
```

### 8.2 事件篩選邏輯

```javascript
// computed 屬性：多條件篩選
const filteredEvents = computed(() => {
  return events.value.filter(ev => {
    // 條件一：類別篩選
    const catOk = filterCat.value === '全部' ||
                  ev.category === filterCat.value;

    // 條件二：關鍵字搜尋
    const q = searchQ.value.toLowerCase();
    const searchOk = !q ||
      ev.title.toLowerCase().includes(q) ||
      (ev.description || '').toLowerCase().includes(q);

    return catOk && searchOk;
  });
});
```

---

## 九、匯入匯出流程

### 9.1 匯入 iCal 完整流程

```
使用者選擇 .ics 檔案
        │
        ▼ FileReader.readAsText()
取得 iCal 文字內容
        │
        ▼ parseICS(text)
解析為 JavaScript 事件陣列
        │
        ▼ 去重合併（比對 UID）
合併至現有事件列表
        │
        ├─▶ 更新 localStorage（本地持久化）
        └─▶ 若 GS 已連接 → 自動推送
```

### 9.2 匯出 iCal 完整流程

```
使用者點選「匯出 iCal」
        │
        ▼ generateICS(events)
產生 iCal 文字內容（符合 RFC 5545）
        │
        ▼ new Blob([content], {type:'text/calendar'})
建立二進位物件
        │
        ▼ URL.createObjectURL(blob)
產生暫時 URL
        │
        ▼ a.click()（程式觸發下載）
瀏覽器儲存 .ics 檔案
        │
        ▼ URL.revokeObjectURL()
釋放記憶體
```

### 9.3 與 Google 日曆互通

```
                  匯出 .ics
本系統 ──────────────────────▶ Google 日曆（匯入）

Google 日曆匯出 .ics
       ────────────────────────▶ 本系統（匯入）
```

---

## 十、Vue vs React 語法對照

| 功能 | Vue 3 模板 | React JSX |
|---|---|---|
| 資料綁定 | `{{ text }}` | `{text}` |
| 條件顯示 | `v-if="show"` | `{show && <div/>}` |
| 列表渲染 | `v-for="x in list" :key` | `{list.map(x => <el key/>)}` |
| 事件綁定 | `@click="fn"` | `onClick={fn}` |
| 動態 class | `:class="{ active: ok }"` | `className={ok?'active':''}` |
| 動態樣式 | `:style="{ color: c }"` | `style={{ color: c }}` |
| 雙向綁定 | `v-model="val"` | `value={val} onChange={setVal}` |
| 響應式資料 | `ref(0)` / `.value` | `useState(0)` |
| 計算屬性 | `computed(() => ...)` | `useMemo(() => ..., [])` |
| 副作用 | `watch(src, fn)` | `useEffect(fn, [src])` |
| 初始化 | `onMounted(fn)` | `useEffect(fn, [])` |

---

## 附錄：類別顏色對照

| 類別 | 顏色代碼 | 說明 |
|---|---|---|
| 假日 | `#ef4444` | 紅色 |
| 行政會議 | `#3b82f6` | 藍色 |
| 教學活動 | `#10b981` | 綠色 |
| 招生相關 | `#f59e0b` | 橘色 |
| 學生活動 | `#8b5cf6` | 紫色 |
| 重要截止 | `#ec4899` | 粉紅 |
| 學期課程 | `#06b6d4` | 青色 |
| 其他 | `#6b7280` | 灰色 |

---

*版本：2026年度 ｜ 課程：Web 程式設計與實習 ｜ 使用技術：Vue 3 + Google Sheets API + iCal RFC 5545*
