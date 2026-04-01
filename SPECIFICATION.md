# Snake-114 規格書（AS-IS）

## 1. 文件資訊
- 專案名稱：Snake-114
- 文件型態：功能規格書（依現有程式碼）
- 版本：v1.0
- 日期：2026-04-01
- 依據檔案：
  - [index.html](index.html)
  - [main.js](main.js)
  - [style.css](style.css)

## 2. 需求清單對照（依目前程式碼）
- [x] 根據專案程式碼寫出規格書
- [x] 資料結構
- [x] 地圖繪製
- [x] 方向鍵移動
- [x] 產生食物
- [x] 吃到食物變長
- [x] 吃到自己會死
- [x] 重新開始（以 `Start` 按鈕重新開局）
- [x] 暫停遊戲
- [x] 轉為 `.md` 文件

> 註：目前 UI 沒有獨立「Restart」按鈕，但 `Start` 會重置狀態並重新開始，功能上可視為重新開始。

## 3. 系統概述
此專案為單頁前端貪食蛇遊戲，使用原生 JavaScript 進行狀態管理與迴圈更新。玩家透過方向鍵控制蛇移動，吃到食物累加分數並加速；撞到自身時遊戲結束。

## 4. 資料結構規格
以下為 [main.js](main.js) 的核心狀態：

- `GRID_SIZE: number`
  - 固定值 `30`，定義地圖寬高（30x30）。

- `snake: Array<{x:number, y:number}>`
  - 蛇身座標陣列，索引 `0` 為蛇頭。

- `direction: {x:number, y:number}`
  - 當前移動方向向量。

- `nextDirection: {x:number, y:number}`
  - 下一個 tick 套用方向，避免同 tick 多次覆寫。

- `food: {x:number, y:number}`
  - 食物座標。

- `score: number`
  - 目前分數。

- `speed: number`
  - 迴圈間隔（ms），初始 `200`，最低 `10`。

- `gameInterval: number | null`
  - `setInterval` 回傳 ID；暫停時為 `null`。

- `isRunning: boolean`
  - 遊戲是否處於進行可更新狀態。

## 5. 地圖繪製規格

### 5.1 地圖初始化
- 函式：`initBoard()`
- 行為：
  1. 清空 `#gameBoard` 內容
  2. 依 `GRID_SIZE` 產生 30x30 共 900 個 `.cell`
  3. 每格寫入 `data-x`、`data-y` 供後續定位

### 5.2 畫面更新
- 函式：`draw()`
- 流程：
  1. `clearBoard()`：移除所有格子的 `snake`/`food` 類別
  2. `drawFood()`：把食物座標格加上 `food`
  3. `drawSnake()`：把蛇身座標格加上 `snake`

### 5.3 視覺規格
- 棋盤：`#gameBoard` 固定 `600x600`，CSS Grid 30x30
- 蛇身：`.snake` 背景為 `--primary`
- 食物：`.food` 背景為 `--accent`

## 6. 移動控制規格（方向鍵）

### 6.1 輸入來源
- 事件：`window.keydown`
- 函式：`handleKey(e)`
- 支援按鍵：`ArrowUp`、`ArrowDown`、`ArrowLeft`、`ArrowRight`

### 6.2 反向限制
- 條件：若新方向與目前 `direction` 相反，則忽略輸入。
- 目的：避免蛇立即 180 度折返。

### 6.3 實際位移
- 函式：`moveSnake()`
- 行為：
  1. `direction = nextDirection`
  2. 以蛇頭 + 方向向量得到新頭座標
  3. 經 `wrapPosition()` 套用邊界傳送

## 7. 食物機制規格

### 7.1 食物產生
- 函式：`randomFood()`
- 行為：在 `[0, GRID_SIZE-1]` 的 x/y 隨機取整數。

### 7.2 吃到食物
- 函式：`handleFood(head)`
- 當 `head` 與 `food` 重疊時：
  1. `score += 1`
  2. 更新 `#score`
  3. `food = randomFood()`
  4. `speed = max(10, speed - 2)`
  5. 重新建立 interval 套用新速度
  6. 回傳 `true`
- 未吃到回傳 `false`

## 8. 蛇成長規格
- 在 `update()` 中先 `snake.unshift(newHead)`。
- 若 `handleFood(newHead)` 回傳 `false`，執行 `snake.pop()`（長度不變）。
- 若回傳 `true`，不執行 `pop`（長度 +1）。

## 9. 死亡判定規格（吃到自己）
- 函式：`isCollision({x,y})`
- 規則：新蛇頭若與任一現有蛇身座標相同，判定死亡。
- 死亡處理：
  1. `clearInterval(gameInterval)`
  2. `isRunning = false`
  3. `alert('Game Over')`

## 10. 重新開始規格
- 介面：`#startBtn` 綁定 `startGame()`
- 行為：每次點擊皆重置整局：
  - 清除舊 interval
  - 重新初始化地圖
  - 蛇重置為 `[{2,0},{1,0},{0,0}]`
  - 方向重置為向右
  - 分數重置 0
  - 速度重置 200
  - 重新生成食物
  - `isRunning = true`
  - 啟動新 interval

## 11. 暫停遊戲規格
- 介面：`#pauseBtn` 綁定 `togglePause()`
- 前置：`isRunning` 必須為 `true`
- 行為：
  - 若 `gameInterval` 存在：清除 interval 並設 `null`（暫停）
  - 若 `gameInterval` 不存在：重新 `setInterval`（恢復）

## 12. 邊界與限制（現況）
- 邊界採穿牆：超出地圖會從對側出現（非撞牆死亡）。
- 食物目前可能生成在蛇身上（未做排除）。
- 棋盤固定 600px，未做小螢幕 RWD 調整。
- 結束提示使用阻塞式 `alert`。

## 13. 穩定性檢核清單
- [x] 可建立棋盤
- [x] 可開始新局
- [x] 方向鍵可控制移動
- [x] 可產生並顯示食物
- [x] 吃食物可加分、加速、變長
- [x] 自撞可正確結束
- [x] `Start` 可重新開始
- [x] `Pause` 可暫停/恢復

---

## 14. TO-BE 改版規格（下一版）

### 14.1 功能 A：獨立 Restart 按鈕
- 目標：提供明確的「重新開始」操作，不與 Start 混用。
- UI 規格：
  - 在 `#controls` 新增 `#restartBtn`，文案為 `Restart`。
  - 按鈕樣式沿用既有 `#controls button` 規則。
- 行為規格：
  - 點擊 `Restart` 時，必須執行完整重置，效果等同 `startGame()`。
  - 遊戲進行中、暫停中、結束後皆可點擊並成功重開。

### 14.2 功能 B：食物不得生成於蛇身
- 目標：避免食物出現在蛇身上造成不可見或不合理狀態。
- 邏輯規格：
  - 產生食物時需檢查是否與任何 `snake` 節點重疊。
  - 若重疊則重新抽取座標，直到取得可用座標。
- 邊界規格：
  - 當蛇佔滿全地圖時，食物不再生成，遊戲可視需求改為勝利結束（預設：顯示 `You Win` 並停止迴圈）。

### 14.3 功能 C：碰牆模式切換
- 目標：在「穿牆模式」與「撞牆死亡模式」間切換。
- UI 規格：
  - 新增模式切換控制（按鈕或選單擇一，預設採按鈕）。
  - 顯示當前模式：`Wrap` 或 `Wall-Death`。
- 邏輯規格：
  - `Wrap`：沿用現況 `wrapPosition()`。
  - `Wall-Death`：蛇頭超出邊界時直接觸發 Game Over，不執行包裹傳送。

### 14.4 TO-BE 驗收準則
- Restart：
  - Given 任一狀態（進行/暫停/結束）
  - When 點擊 `Restart`
  - Then 地圖、蛇、分數、速度、食物皆重置，並立即開始新局
- 食物避開蛇身：
  - Given 任意蛇長度
  - When 生成新食物
  - Then 食物座標不得等於任何蛇身座標
- 撞牆模式切換：
  - Given 模式為 `Wall-Death`
  - When 蛇頭超出邊界
  - Then 立即 Game Over
  - Given 模式為 `Wrap`
  - When 蛇頭超出邊界
  - Then 蛇頭應從對側出現

### 14.5 穩定性完成定義（Definition of Done）
- 無 JS 錯誤（Console 無未處理例外）。
- 核心流程連續執行 3 分鐘無卡死：開始、移動、進食、加速、暫停、恢復、重開。
- 三項 TO-BE 功能驗收案例全數通過。
