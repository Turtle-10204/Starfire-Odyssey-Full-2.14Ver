# HANDOFF（最新在最上面）

## 2026-12-06 --- Claude --- 新道具圖（星火碎片、星火餘燼、星火聖焰、星翼披風、疾風星屑）

-   倉庫：`Starfire-Odyssey-Full-2.12Ver`。GitHub `main` = `0c55220`（未變動）。
-   本地分支：`item_art`，基準 `bd7220e`（殘影修整與新動作接入，GPT 已通過）。
-   新增：`ui_art/item_starcoin.png`、`item_starcoin_blue.png`（收集過的藍色版）、`item_mushroom.png`、`item_fire.png`、`item_feather.png`、`item_speed.png`（128×128，去背、去洋紅色影子）。
-   改動：`assets.js`（`itemArt` 載入）、`ui_hud.js`（`drawItemArt`、`getItemArtMotion`、`drawPowerupIcon` 有圖就畫圖）、`level_tiles.js`（`drawStarCoinGraphic` 有圖就畫圖，照樣左右旋轉）、`miniboss_knight.js`（特大碎片中間換成星火碎片圖，周圍彩光照舊）、README、AI_TEAM_RULES、本檔。
-   動畫：道具上下飄（±1.6px）、輕微呼吸；星火餘燼、星火聖焰多一點火焰跳動。只改畫的位置，撿取判定不變。
-   沒有新圖的道具（無敵星星、時之沙漏、仙人掌等）照舊。道具名稱 config.js 早已是新名字，這次沒改。
-   測試：新增 `item_art_test.py` 9/9；回歸見交付說明。
-   實測：**尚未實機測試**。
-   檔案鎖：上列檔案由 Claude 修改中，等 GPT 審查。

## 2026-12-06 --- Claude --- 蹲走殘影修整（GPT）＋新動作接入＋下落／蹲下／走路步伐／發射時機（總製作人）

-   倉庫：`Starfire-Odyssey-Full-2.12Ver`。GitHub `main` = `0c55220`（未變動）。
-   本地分支：`anim_fix2`，基準 `119628f`（角色動畫順化；GPT：程式可接受，請修三格殘影）。
-   GPT 指定的殘影：`aria_big/squatMove` 索引 1、5，`leon/squatMove` 索引 1。改成重複前一格原圖，格數與播放總時間不變。同一條裡同類型的殘影也一起處理（`aria_big` 索引 9、`leon` 索引 9）。前後對照圖：`殘影修整前後對照.png`。
-   新動作（總製作人 12/6 提供）：艾莉雅小 蹲下、蹲著走、往前跳、死亡；萊昂 往前跳、死亡。已切格、統一比例、對齊、補幀，有殘影的格改用原圖。艾莉雅小的蹲著走拿掉第 1 格（蹲到底的姿勢，循環時會一蹲一起），所以是 5 格原圖＋補幀＝10 格。三個角色都不再使用代替動作。
-   邏輯（只影響新圖，舊圖退路不變）：
    1. 下落：依下落速度挑格，不循環（原本 3 格循環像在抽搐）。
    2. 蹲下：從蹲著走停下或轉身時，直接停在蹲到底那格，不重播蹲下去的過程。
    3. 走路／蹲著走：依實際移動距離換格（`stride`，從走路圖量腳的間距），每幀最多前進一格。艾莉雅小的步伐比移動速度小很多，就算每幀換一格也還是會有點滑。
    4. 發射時機：每個角色設 `fireFrame = 4`，也就是放出法術的那格（覺醒版火球爆開、艾莉雅小指尖閃光、萊昂法杖炫彩）。
-   沒動到：`getCharacterAirFrame()` 的跳躍挑格、火球邏輯（照 GPT 要求）。這次只在 `getCharacterAirFrame()` 裡新增 falling 的分支。
-   改動檔案：`characters/aria_big/squatMove.png`、`characters/leon/squatMove.png`、`characters/aria_small/{squat,squatMove,jumpMove,dead}.png`（新增）、`characters/leon/{jumpMove,dead}.png`（新增）、`character_sprites.js`、`sketch.js`、本檔。其他圖片沒有重新輸出（處理流程重跑結果與現有檔案逐位元相同）。
-   測試：`characters_test.py` 32/32；回歸見交付說明。
-   實測：**尚未實機測試**。
-   檔案鎖：`sketch.js`、`character_sprites.js`、`characters/` 由 Claude 修改中，等 GPT 審查。

## 2026-12-06 --- Claude --- 角色動畫順化（對齊、補幀、空中依速度挑格）＋火球碰撞補測

-   倉庫：`Starfire-Odyssey-Full-2.12Ver`。GitHub `main` = `0c55220`（未變動）。
-   本地分支：`anim_smooth`，基準 `422b16d`（命數、金幣、密室、火球、特效；GPT 審查：不需重做，請補測火球）。
-   改動檔案：`characters/*/*.png`（三組全部重新輸出）、`character_sprites.js`（格數、`getCharacterAirFrame()`）、`sketch.js`（空中挑格 6 行）、本檔。
-   做了什麼：
    1. 對齊：每一格的身體位置對齊（走路、跳躍以頭為準；站立、攻擊、蹲下以腳為準；死亡不動），動作內與動作之間不再左右跳。
    2. 補幀：用光流在兩格之間補出中間格，約兩倍格數（站立 8、走路 12、蹲走 12、攻擊／跳／蹲下 7、往前跳 11、死亡 11）；兩格差太多的不補（一次性動作重複前一格，循環動作用棋盤格過渡）；下落維持 3 格。播放總時間不變。
    3. 空中挑格：新圖的「原地跳」「往前跳」改成依垂直速度挑格，不再照時間循環；空中不會出現起跳蹲姿，原地跳到最高點就接下落。舊圖不受影響。
    4. 火球補測（GPT 要求，未改程式）：核對 `checkCollision()` 實作（全部是方格，遊戲裡沒有斜坡），補測左右兩個方向、一格台階、落到平台上彈跳、往下的落差、上升中與下落中撞牆。
-   測試：`characters_test.py` 24/24（新增空中挑格 J1～J3）、`fixes_1207_test.py` 26/26（新增火球 F5～F9 左右各一）；回歸見交付說明。
-   實測：**尚未實機測試**。
-   檔案鎖：`sketch.js`、`character_sprites.js`、`characters/` 由 Claude 修改中，等 GPT 審查。

## 2026-12-06 --- Claude --- 命數上限、金幣換命、密室時光倒流 bug、火球撞牆、新特效圖（總製作人 12/6）

-   倉庫：`Starfire-Odyssey-Full-2.12Ver`。GitHub `main` = `0c55220`（未變動）。
-   本地分支：`fixes_1207`，基準 `43ae093`（角色精靈圖接入，GPT 已通過）。修改後的 commit 編號請看交付說明。
-   改動檔案：`entities.js`、`miniboss_knight.js`、`input.js`、`maps_world1.js`、`player.js`、`assets.js`、`action/special_effects/muzzle_flash.png`、`hit_effect.png`（新增）、README、本檔。
-   做了什麼：
    1. 命數上限 99（`LIVES_MAX`，所有加命都走 `addLives()`：1UP、金幣換命、商店、騎士獎勵）。
    2. 金幣 100 枚換 1 命（`COINS_PER_LIFE`，原本 10 枚）。打倒騎士的大碎片：金幣照樣彈 30 枚、照一般規則累計，另外固定 +3 命（`KNIGHT_REWARD_LIVES`）。
    3. 密室 bug：時之沙漏的回溯點存的是上一張地圖的座標，進 2-1 地下秘室後被咬，會被傳到秘室的同一座標；主關卡走過第 122 欄以後才掉進秘室，就會直接碰到紅旗通關。已重現。修法：`loadLevelMap()` 換地圖時清空回溯點（進出所有密室、補給站都適用）；剛進秘室還沒有回溯點時，被咬就照一般受傷。
    4. 火球：拿掉自動追蹤（Gemini 先前加的），改成直線拋物線＋落地彈跳；前方碰到牆就消失並冒一下小火花。
    5. 新特效圖：槍口特效、擊中特效換成總製作人提供的圖（去粉邊、縮成跟舊圖一樣 124×124）。舊圖檔還在資料夾裡、已不再使用。
-   測試：新增 `fixes_1207_test.py` 16/16；回歸結果見交付說明。
-   實測：**尚未實機測試**。
-   檔案鎖：上列程式檔由 Claude 修改中，等 GPT 審查；`character_sprites` 那包已通過，等總製作人合併。

## 2026-12-06 --- Claude --- 原創角色精靈圖接入（艾莉雅小、艾莉雅覺醒、萊昂）

-   倉庫：`Starfire-Odyssey-Full-2.12Ver`。GitHub `main` = `0c55220`（12/6 20:17 `git ls-remote` 確認，未變動）。
-   本地分支：`character_sprites`，基準 `5d7f361`（雙擊進關修正，GPT 已通過）。修改後的 commit 編號請看交付說明。
-   新增：`character_sprites.js`、`characters/aria_small|aria_big|leon/*.png`。
-   改動：`sketch.js`（畫主角改用新圖、倍率與播放速度換算、死亡與變身閃爍）、`ui_hud.js`（頭像）、`ui_worldmap.js`（地圖主角）、`assets.js`（呼叫載入）、`index.html`（`character_sprites.js` 接在 `assets.js` 後面）、README、AI_TEAM_RULES、本檔。
-   做了什麼：總製作人提供的三組圖由 Claude 切格、去粉邊、統一比例（每組以站立圖為準，所有動作同一倍率；萊昂的皮膚洋紅色污染改成膚色）。站立顯示高度：大 80px、小 53px（和原本一樣）。格數跟舊圖不同時，播放速度換算成一輪總時間不變；火球仍在攻擊動作的中段發出。
-   暫時代替（等 Gemini 補圖）：艾莉雅小 蹲下→站立圖壓扁、蹲走→走路、前跳→跳躍、死亡→下落；萊昂 前跳→跳躍、死亡→下落。補圖後只要放進 `characters/` 並在 `CHARACTER_SPRITE_SETS` 加一行。
-   舊的 `action/` 圖仍保留，只在新圖沒載入時當退路；要不要在比賽前刪掉由總製作人決定。
-   測試：新增 `characters_test.py` 20/20；回歸結果見交付說明。
-   實測：**尚未實機測試**。
-   檔案鎖：`sketch.js`、`character_sprites.js`、`ui_hud.js`、`ui_worldmap.js`、`assets.js`、`index.html` 由 Claude 修改中，等 GPT 審查；`input.js`、`worldmap_art.js` 的雙擊修正已通過審查，等總製作人合併後釋放。
-   給下一位：審查通過後由總製作人實機看三個角色各動作的大小與動作速度。

## 2026-12-06 --- Claude --- 大地圖雙擊進關判定修正（GPT 12/6 修正要求）

-   倉庫：`Starfire-Odyssey-Full-2.12Ver`。GitHub `main` = `0c55220`（未變動）。
-   本地分支：`worldmap_art`。基準 `34b491e`（大地圖美術接入）→ 修改後的 commit 就是包含這份 HANDOFF 的那一個（commit 編號沒辦法寫進自己裡面，請看交付說明）。
    -   候選版本鏈（都還沒上傳、沒合併）：`0c55220` → `a33272a` → `5c10151` 騎士第二版 → `fe20f46` 場景原創化 → `94020cc` 新 logo＋騎士暴怒 → `efc371a` 騎士收尾＋開場動畫 → `34b491e` 大地圖美術 → 本次雙擊修正。
-   改動檔案：`input.js`（只改大地圖點擊判定）、`AIteamDocs/HANDOFF.md`。
-   做了什麼：雙擊紀錄改成「只有真的選中已解鎖關卡才建立 { 關卡、世界、時間、螢幕座標 }」，第二下必須在 0.8 秒內、離第一下的螢幕位置 42px 內、而且那一關仍是目前選中的關卡；任何其他點擊（空白處、未解鎖關卡、按鈕、方向鍵）都會讓紀錄失效。
-   測試：新增 `worldmap_tap_test.py`（實際滑鼠／觸控點擊）18/18；大地圖、啟動、場景等相關舊測試重跑通過。
-   實測：**尚未實機測試**。
-   檔案鎖：`input.js`、`ui_worldmap.js`、`worldmap_art.js` 由 Claude 修改中，等 GPT 審查與總製作人決定；其他檔案無人佔用。
-   給下一位：審查通過後由總製作人實機驗收，再決定是否合併。

---

# （舊）HANDOFF 補寫與狀態修正（2026-12-04，Claude）

**用途**：把漏記的交接紀錄補上，並修正過期的狀態。請把第二節貼到 HackMD 的「交接紀錄」最上面，再依第三節逐條修改舊紀錄。

**資料來源與限制**
-   根據 GitHub `main` 的 git 紀錄與程式差異，由 Claude 靜態分析寫成，**不是原實作者寫的**。「修改者」與「實測結果」我無法得知，標為待填。
-   HackMD 原文我只讀到工具整理的摘要，不是全文。如果某筆在原文其實已經有紀錄，請略過那一筆。
-   12/03 有幾筆 commit 互相覆蓋（例如先刪掉 `LEVEL_FIREBARS` 又加回來），下面寫的是**最後淨結果**，不是逐筆過程。

---

## 一、目前基準

-   **最新 commit：`2e14204`（12/03 23:31，已在 GitHub `main`）**。HANDOFF 原本寫「最新為 `808fbf4`、`2e14204` 未上傳」，已過期。
-   檔案鎖：目前無人佔用。

---

## 二、補寫的交接紀錄（由新到舊，貼到最上面）

### 2026-12-04 --- Claude --- 12/03 版靜態審查與自動化測試（未改程式）

-   基準：`2e14204`
-   改動檔案：無（只做審查與測試）
-   做了什麼：
    -   以載入順序合併全部 20 個 js 檔做靜態掃描：沒有拼錯或未定義的變數、沒有重複宣告。
    -   在無頭瀏覽器實際執行遊戲：1-1～1-4、2-1～2-5、2-1 秘室共 10 個場景，每關讓角色跑跳數秒，**沒有任何執行期錯誤**。
    -   地圖編輯器 V3.6：匯入遊戲的 `world_maps.js`，7 個場景逐一「合併匯出」，再與原檔逐欄比對：**磚塊、敵人、移動平台全部相同**（無損）。編輯器會自動補上起點欄位，實測只影響開場高度，落地位置相同。
    -   實測跳躍：大小隻都約 6 格高、走路跳水平約 6.3 格（無頭瀏覽器量測，實機可能略有差異）。
-   發現的問題（尚未修）：
    1.  **2-1 背景沒跟上新地圖**：2-1 已是 28 列，但 `world2_atmosphere.js` 的金字塔、棕櫚樹、石門底座寫死在 y=520（15 列時代的地面），也沒有跟著垂直鏡頭。實際地面在第 15、25 欄為第 20 列，第 118、126 欄為第 10 列，棕櫚樹會浮空或埋入地下。
    2.  **編輯器跳躍輔助線偏低**：框只畫 4.5 格（大隻）／3.5 格（小隻），實際約 6 格，且大小隻相同。
-   實測：靜態掃描＋無頭瀏覽器自動化測試；**沒有測音效、手機操作、遊玩手感**；測試時直接跳過開場畫面，開場流程未驗證。
-   給下一位：下一個任務是修第 1 項（Claude 實作，GPT 審查）。

### 2026-12-03 --- 修改者待填 --- 星幣跨房間同步、流沙行為調整、2-1 與秘室改用編輯器資料（9 筆 commit）

-   基準：`808fbf4` → 結果：`2e14204`（`23b5cb5`、`2ab928a`、`ebb98c5`、`1da3729`、`c99ea48`、`c529d2b`、`fbd9d86`、`b17cd1f`、`2e14204`）
-   淨改動：6 個檔案，+764／−332 行
-   改動檔案與函式：
    -   `level_tiles.js`
        -   星幣：新增 `getCurrentStarCoinRoomKey`、`countStarCoinsInMapStrings`、`getStageStarCoinLayoutInfo`、`resetRunStarCoinCache`，新增全域 `runCollectedStarCoinIndices`、`_lastScannedRoomKey`；修改 `getCurrentStarCoinStageKey`、`syncStarCoinsFromLevelMap`、`updateAndDrawStarCoins`、`commitStageStarCoins`。主地圖與秘室的星幣編號接續計算，本局在秘室吃到的星幣，回主地圖後仍算已吃。
        -   `checkFlagpole`：世界 2 的紅色秘密終點旗 `H` 現在也能走一般旗桿流程（設定 `isSecretClear`、固定 10000 分、顯示「SECRET GOAL!」）。原本函式前段就有一段專門偵測 `H` 的程式，兩條路徑都會處理 `H`；第二條有 `gameState !== "PLAYING"` 的檢查，靜態看不會重複觸發。
        -   `drawMovingPlatforms`：先畫移動軌道（虛線＋端點），再畫平台；支援 `waypoints` 與垂直範圍 `minY/maxY`。
        -   新增 `drawWorld2SandstoneTile`（世界 2 砂岩磚紋理）；修改 `drawMap`、`drawSecretBgLayer`、`drawSecretWallLayer`。
    -   `sketch.js` `updatePlayerPhysicsAndInput`：
        -   **流沙行為修正（總製作人已確認為刻意修改）**：
            -   原因：舊版只要按住跳躍鍵，每一幀都直接把角色往上搬 12 像素，沒有經過碰撞檢查，電腦版連按空白鍵會變成無限跳躍並穿牆卡住。
            -   現在改由按下跳躍鍵時觸發一次（`triggerJumpAction` 內的流沙「掙扎小跳」），不會再每幀觸發。
            -   下沉速度上限 0.42 → 0.65。
            -   移除「流沙！連跳脫困」提示文字，與特殊流沙統一。
            -   時光沙漏狀態只能站在流沙**最上層表面**，垂直流沙柱與按住 ↓ 時會下沉。
        -   仙人掌柱 `K`：腳底那一格也會判定；受傷後向上彈開，避免無敵結束後卡在刺上連續扣血。
    -   `level_flow.js`：`startLevel`、`exitToWorldMapRestoreEntry` 開頭呼叫 `resetRunStarCoinCache()`；世界 1 讀取 `LEVEL_PLATFORMS` 時補上 `dx: 0` 與 `_heightAdjustedForExpandedMap` 標記。
    -   `maps_world1.js`：`loadLevelMap` 在世界 2 把 `H` 當成旗桿欄；1-4 刪除 2 支與其他火棒重疊的火棒（原本 `cx` 1540 與 4100），只影響火球顆數，不影響遊戲進程（總製作人已確認）。
    -   `ui_hud.js` `drawNSMBHUD`：星幣狀態列改為主地圖＋秘室共用同步顯示。
    -   `world_maps.js`：**2-1 主關卡與 2-1 秘室改由編輯器資料接管**（新增 `__EDITOR_LEVEL_2_1`、`__EDITOR_CUSTOM_SUB_2_1`）。2-1：245×28、起點（第 2 欄、第 17 列）、假牆 193 格、敵人 13、平台 1、檢查點第 122 欄。秘室：135×22、起點（第 4 欄、第 3 列）、敵人 10、平台 0。原本的建關程式碼仍留在檔案裡，但這兩關不會再執行。
-   已上傳 GitHub：是（`2e14204`）
-   實測：待填
-   給下一位：
    -   2-1 與秘室之後**只能用編輯器改**，不要再改 `buildWorld2Level` 裡的舊程式碼（改了也不會生效）。
    -   commit 訊息是 GitHub 自動產生的（例如「Update print statement from 'Hello' to 'Goodbye'」實際是 `level_tiles.js` 改了 600 多行），追查時請以本紀錄為準。

### 2026-11-27～28 --- 修改者待填 --- 秘室專屬檢查點、垂直鏡頭、自訂出生點（7 筆 commit）

-   基準：`787af6a` → 結果：`ba6997a`（`495a024`、`4f5cf38`、`2bf5eba`、`0e33042`、`4eb6b75`、`be9448b`、`ba6997a`）
-   改動檔案與函式：
    -   `level_flow.js`：新增 `enterSubSecret`（進入秘室共用函式，首次進入與重生都用它）、`resetAllCheckpoints`、`getDefaultMapSpawnY`；新增 `window.subSecretCheckpointState`（秘室檢查點與主關卡分開存）；讀取地圖資料的 `spawnCol/spawnRow` 作為出生點；修改 `startLevel`、`exitToWorldMapRestoreEntry`。
    -   `sketch.js`：新增 `updateCameraPosition` 與全域 `cameraY`（**垂直鏡頭**，支援高於 15 列的地圖）；移除 `pipeFadeAlpha`；修改 `draw`、`updatePlayerPhysicsAndInput`。
    -   `level_tiles.js`：修改 `checkEnterPipe`、`checkFlagpole`（碰到秘室的 `R` 寫入秘室檢查點）、`drawPipesOnly`、`drawMap`（城堡材質選擇）。
    -   `ui_worldmap.js` `enterSelectedMapNode`：進入關卡時重設檢查點。
-   對應任務單：《任務單_秘室專屬檢查點》，並完成垂直鏡頭。
-   已上傳 GitHub：是
-   實測：待填（Claude 12/04 自動化測試已涵蓋秘室載入，無錯誤；**秘室內死亡重生沒有測**）

### 2026-11-26 --- 修改者待填 --- 2-1 秘室美術收尾（8 筆 commit）

-   基準：`521773c` → 結果：`787af6a`（`6d40983`、`2567642`、`2bebd48`、`69b66ca`、`04d2c69`、`7c9ecac`、`cdbe70b`、`787af6a`）
-   改動檔案與函式：
    -   `sketch.js`：新增 `applySkyBackground`（天空顏色判斷合併成一個函式，秘室有自己的深色）；修改 `draw`、`drawDeathAnimation`、`updatePlayerPhysicsAndInput`。
    -   `assets.js` `buildTexturePack`：新增世界 2 砂岩城堡材質（`CASTLE_SAND_TOP/WALL/DOOR`）。
    -   `level_tiles.js` `drawMap`：世界 2 城堡改用砂岩材質等。
    -   `world2_atmosphere.js`：背景與秘室美術（+109 行）。
    -   `world2_sandworm.js` `updateSandwormBoss`（+18 行）。
    -   `world_maps.js` `buildWorld2SubSecretMap`：秘室地圖重寫。
-   對應任務單：《任務單_2-1秘室美術收尾》（任務 0 清除殘留平台、任務 1 天空顏色、任務 4 砂岩城堡等）。
-   已上傳 GitHub：是
-   實測：待填

---

## 三、舊紀錄的狀態修正清單

「實際」欄的 commit 是該功能第一次出現在 `main` 的位置（`git log` 查得）。**「已在 main」只代表程式已上傳，不代表已實機測試**，實測欄請總製作人依實際情況填。

| 舊紀錄 | HANDOFF 目前寫 | 實際 |
|---|---|---|
| 版本基準 | 最新 `808fbf4`，`2e14204` 未上傳 | 最新是 `2e14204`，已上傳 |
| 12-01 Gemini 火棒／Boss 筆刷 | 待驗證 1-4 與編輯器匯入匯出 | 已上傳（`5b1b800`～`808fbf4`）。編輯器匯入匯出 Claude 12/04 已驗證世界 2 無損；**1-4 火棒仍待實機**（12/03 刪除的 2 支是重疊火棒，屬正常） |
| 11-30 Gemini 城堡門洞、1-3 平台高度、`LEVEL_PLATFORMS` 雙向讀寫 | 否／未測 | 已上傳（`a3e084e` 11-30、`0e72c90` 11-30、`23b5cb5` 12-03） |
| 11-29 Gemini 星星大金幣 `Z`、未通關回溯、洞窟藍磚 | 否／部分已測 | 已上傳（`ac7b78c` 11-29），12/03 又擴充成跨房間同步 |
| 11-29 Gemini 假牆 `X` 系列、三層密室 | 否／均未測 | 已上傳（`ac7b78c` 11-29 起） |
| 11-25 Gemini 2-1 主關卡、秘室美術、遺漏補齊 | 否／待驗收 | 已上傳（`bba0996`、`521773c` 11-25，`cdbe70b` 11-26）；**2-1 背景已不符合 12/03 的新地圖**（見 12-04 紀錄） |
| 11-24 DeepSeek 死亡與變身動畫補畫單向平台 | 否／未測 | 已上傳（`4a83cd6`） |
| 待辦：編輯器 V3.5 需要遊戲端支援動態高度、垂直鏡頭、`spawnCol`、秘室檢查點 | 待辦 | 遊戲端都已實作（11-27～28） |
| 待辦：用合併覆蓋檔實測 2-1～2-5、秘室、補給室 | 待辦 | Claude 12/04 已做自動化匯入匯出比對（無損）；**仍需實機遊玩** |

---

## 四、之後上傳的建議

-   **commit 訊息請寫一句真正的說明**，例如「修正 2-1 背景高度」，不要用 GitHub 自動產生的訊息。HANDOFF 靠 commit 代號追查，訊息錯了很難找。
-   一次任務盡量一次上傳，或在 HANDOFF 寫清楚「這個任務涵蓋哪幾個 commit」。
