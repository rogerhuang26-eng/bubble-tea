---
name: installable-web-app
description: 把一個網頁（例如 Claude Artifact 範例）做成可安裝的網頁 app（PWA），放上 GitHub Pages，並帶使用者在電腦（Edge／Chrome）和手機（Android／iPhone）上安裝。使用者說「做成 app」「Install as app」「可以安裝」「加到主畫面」「放上 GitHub Pages」「離線也能用」時使用。
---

# 可安裝的網頁 app（PWA）＋ GitHub Pages

這份流程是從「珍奶熱量計算」實作整理出來的。成品在：
- 網址：https://rogerhuang26-eng.github.io/bubble-tea/
- 程式碼：https://github.com/rogerhuang26-eng/bubble-tea（`index.html`、`manifest.webmanifest`、`sw.js`、`icons/` 可以直接拿來當範本）

## 先講清楚的事

- **Artifact 本身不能安裝**：claude.ai 的 Artifact 在沙盒裡跑，不能用 service worker，也不能有自己的 manifest。瀏覽器的「安裝」按鈕會裝成 claude.ai，不會裝成那一頁。要能安裝，就得把它改成獨立網頁，放到自己的網址。
- 退而求其次的做法：手機「加入主畫面」（只是捷徑，要登入 claude.ai，不能離線），或把 Artifact 釘選在 claude.ai 側邊欄。

## 步驟 1：把頁面改成獨立網頁

從 Artifact 的 HTML 改成完整的 `index.html`：
- 補上 `<!doctype html>`、`<html lang="zh-Hant">`、`<meta charset>`、`<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`。
- 加上 `<link rel="manifest" href="manifest.webmanifest">`、`theme-color`（淺色、深色各一）、`<link rel="apple-touch-icon" href="icons/apple-touch-icon.png">`、`apple-mobile-web-app-capable`、`apple-mobile-web-app-title`。
- 拿掉 Artifact 專用的東西（`window.claude.*`、`claude:viewport-fit-sides`）。要記住使用者的狀態，就改用 `localStorage`，讀寫都包 try/catch。
- 拿掉「這頁是 Artifact」之類的說明區塊。

## 步驟 2：manifest、圖示、service worker

`manifest.webmanifest` 要有 `name`、`short_name`、`start_url: "./"`、`scope: "./"`、`display: "standalone"`、`background_color`、`theme_color`，還有圖示：
- `icons/icon-192.png`、`icons/icon-512.png`
- `icons/icon-maskable-512.png`（`"purpose": "maskable"`，主體縮到 80%，四周留同色底）
- `icons/apple-touch-icon.png`（180×180，不透明背景）

圖示先畫成 SVG，再用 Playwright 截圖轉成 PNG（`setContent` 放 SVG → `screenshot({omitBackground:true})`）。

`sw.js`：**有網路時先拿最新版（network-first），沒網路才用快取**，第一行放版本號：

```js
const VERSION = 'v1';   // 每次改版都要 +1
const CORE = ['./', 'index.html', 'manifest.webmanifest', 'icons/icon.svg', 'icons/icon-192.png', 'icons/icon-512.png'];
// install: caches.open(VERSION).addAll(CORE) + skipWaiting
// activate: 刪掉舊版快取 + clients.claim
// fetch: 先 fetch，成功就存一份到快取並回傳；失敗（離線）才回快取，換頁請求找不到時回 index.html
```

**不要用「先拿快取」（cache-first）**。這次就踩到這個坑：已安裝的 app 打開時一直顯示舊版面，使用者看到的永遠是上一版，修了也像沒修。

在 `index.html` 註冊：`navigator.serviceWorker.register('sw.js')`。

## 步驟 3：網頁裡一定要有「安裝 App」按鈕

**這是最重要的一課。** 叫使用者自己去網址列找安裝圖示很容易卡住：Edge 網址列裡的「田＋」圖示，跟工具列上的「應用程式」按鈕（點了會跳到 `edge://apps`）長得幾乎一樣，選單路徑在不同版本也不一樣。最後是靠在網頁上加按鈕才解決。

```html
<div class="install" id="installBox" hidden>
  <button type="button" id="installBtn">安裝 App</button><span id="installTip"></span>
</div>
```

```js
const box=document.getElementById('installBox'),btn=document.getElementById('installBtn'),tip=document.getElementById('installTip');
const standalone=matchMedia('(display-mode: standalone)').matches||navigator.standalone;
const ios=/iphone|ipad|ipod/i.test(navigator.userAgent);
let ev=null;
if(!standalone&&ios){box.hidden=false;btn.hidden=true;tip.textContent='iPhone 安裝：按 Safari 下方的分享按鈕 →「加入主畫面」';}
window.addEventListener('beforeinstallprompt',e=>{e.preventDefault();ev=e;box.hidden=false;btn.hidden=false;tip.textContent='';});
btn.onclick=async()=>{if(!ev)return;ev.prompt();const r=await ev.userChoice;ev=null;
  tip.textContent=r.outcome==='accepted'?'安裝好了！':'想裝的時候重新整理再按一次。';if(r.outcome==='accepted')btn.hidden=true;};
window.addEventListener('appinstalled',()=>{box.hidden=false;btn.hidden=true;tip.textContent='安裝好了！';});
```

已經裝過的話，瀏覽器不會觸發 `beforeinstallprompt`，按鈕就不會出現。這是正常的，可以請使用者在開始選單搜尋 app 名稱確認。

## 步驟 4：本機檢查（推上去之前）

用 Playwright：
- 測 1280×650、1280×800、720×800、390×844 四種尺寸：主圖要整個在第一個畫面裡，`scrollWidth` 不能超過視窗寬度，也不能有 `pageerror`。
- 用 `python3 -m http.server` 開起來，確認 service worker 是 active、快取裡有 `v1`。
- 離線測試：`context.setOffline(true)` 後重新整理，畫面要照常顯示。
- 安裝條件：用 CDP 的 `Page.getInstallabilityErrors`，回傳要是空陣列。
- 安裝按鈕：自己 dispatch 一個假的 `beforeinstallprompt`（帶 `prompt` 和 `userChoice`），確認按鈕會出現、按了會有反應。

版面注意：**裝成 app 之後，整個畫面要一頁放得下、不用捲**，尤其是結果（熱量、糖量）。這次的做法：
- `html,body{height:100%}`，外層用 flex 直排，標題一行（說明文字和安裝按鈕放在標題旁邊）。
- 寬視窗用 grid areas：左邊整欄是主圖，右邊依序是選項、結果、說明；`max-height:700px`，避免大螢幕右下留白。
- 寬視窗的選項分組，標籤放在按鈕左邊（`grid-template-columns:4.2em 1fr`），每組省下一行高度。
- 手機（≤760px）：主圖和結果並排在上面（主圖高度約 26svh），選項排在下面，隱藏說明文字。
- 量測尺寸要包含 1912×1010（最大化的 app 視窗）、1280×650、1024×600、390×760、390×844，確認 `scrollHeight` 等於視窗高度。

## 步驟 5：放上 GitHub Pages

**哪些要使用者自己做、哪些 Claude 做得到：**

| 步驟 | 誰做 |
|---|---|
| 註冊 GitHub、建 **Public** repo（例如 `bubble-tea`，什麼都不要勾） | 使用者 |
| 把 GitHub 連到 Claude：https://claude.ai/customize/connectors?auth_start=github&auth_start_force=1 | 使用者 |
| 安裝 Claude GitHub App 到這個 repo：https://github.com/apps/claude/installations/select_target → Only select repositories → 勾 repo → Install/Save | 使用者（沒做的話 push 會回 403） |
| `add_repo`（access: push）→ clone → 放檔案 → commit → push 到 `main` | Claude |
| 打開 Pages：`https://github.com/<帳號>/<repo>/settings/pages` → Deploy from a branch → `main` / `(root)` → Save | **使用者**（Pages API 被 proxy 擋住，Claude 做不到） |
| 確認部署：`gh api repos/<帳號>/<repo>/deployments` → 看 statuses 的 `state` 是不是 `success` | Claude |

網址會是 `https://<帳號>.github.io/<repo>/`。

**雲端環境預設連不到 `*.github.io`**：要自己打開線上網址檢查，先用 `get_environment`，再用 `create_environment` 建一個以 repo 命名的個人環境，`allowed_hosts` 只放 `<帳號>.github.io`，`switch_session: "network_only"`。不要去改 Default 環境。

推上去之後，用 Monitor 等新版上線：`until curl -s https://<帳號>.github.io/<repo>/sw.js | grep -q "'vN'"; do sleep 10; done`

## 步驟 6：帶使用者安裝

先請他按網頁上的「**安裝 App**」按鈕。按鈕沒出現時，再照下面的平台說明：

**電腦**
- Edge：網址列框框**裡面**、藍色星星**左邊**的「田＋」圖示 → 安裝。不要點工具列上那個沒有＋的「田」，那是 `edge://apps` 管理頁。或者用 ⋯ →（更多工具）→ 應用程式 → 將此網站安裝為應用程式。
- Chrome：網址列右邊「螢幕加向下箭頭」的圖示，或 ⋮ → 投放、儲存及分享 → 安裝網頁為應用程式。
- 要確認有沒有裝好：Windows 鍵搜尋 app 名稱。

**手機**
- Android（Chrome）：按頁面上的「安裝 App」，或 ⋮ → 加到主畫面／安裝應用程式。
- iPhone：**一定要用 Safari**。按下方分享按鈕 → 加入主畫面 → 新增。
- 從 LINE 點開的連結，是用 LINE 內建的瀏覽器開的，裡面不能安裝。要先按 ⋯ →「用預設瀏覽器開啟」。

## 改版

1. 改 `index.html`（或其他檔案）。
2. `sw.js` 的 `VERSION` +1（`v1` → `v2`）。
3. commit、push，等 Pages 更新完。
4. 告訴使用者：網頁按 `Ctrl + Shift + R`；已安裝的 app 關掉再打開一次。

## 溝通上的教訓

- 使用者說「看一下」卻沒附圖時，不要一直請他描述畫面。直接自己打開線上網址檢查，把截圖傳給他看。
- 同一個操作講了兩次還是沒成功，就換個做法（例如在網頁上加按鈕），不要第三次重講同一段說明。
- 使用者看到的檔案路徑在他的電腦上，`/home/user/...` 是雲端環境裡的路徑。要給檔案就用 SendUserFile 傳，或直接推到 GitHub。
