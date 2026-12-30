<!--
這是副本。正本在遊戲專案（使用者電腦上）：SixSidedSummer/docs/blog-brief.md
由遊戲專案的 Claude 維護；遊戲有大改時，請它更新正本，再同步到這裡。
格式依照 docs/games/_template.md。
-->

# 《希戟羅戰記 Sigiroll Chronicles》部落格素材

最後更新：2026-12-08

> **給要寫文章的 Claude（或任何人）**
> - 這份是對外介紹遊戲用的素材。寫部落格、社群貼文前先讀這份。
> - **對外口徑**：遊戲還在很早期。定位是「骰子戰鬥遊戲，目前在測試玩法是否可行」。
> - **不要提**：「遊戲中的遊戲」、外層的《六面的夏天配置》、陳宥辰、海城市、小哲、暑假生活、Dice 大賽。
> - 不確定的資訊標「待確認」，不要自己猜。
> - 遊戲有大改（規則、關卡、平台）時，記得更新這份檔案和上面的日期。

## 固定資訊

- 正式名稱：《希戟羅戰記 Sigiroll Chronicles》（英文結尾有 s）
- 試玩：https://hayamamkt.itch.io/sigiroll-chronicles
- 問卷：已關閉（2026-12-20）。文章結尾不要再放「itch.io 試玩＋填問卷」那段，中英日三語都一樣。
- 英文用詞（以遊戲翻譯檔為準，2026-11-30 確認）：骰塔 Tower、碎片 Shards、門檻 Threshold、日月雙子 Sun & Moon Twins、鐵壁巨像 Bulwark Colossus、炸彈怪 Bomb Monster、大炸彈怪 Big Bomb Monster、炸彈怪王 Bomb Monster King（12/8 從「炸彈蟲 Bomb Bug」改名）

## 一句話介紹

回合制的骰子戰鬥遊戲：你的骰子不只拿來打怪，還能拿來強化角色，每顆骰子要用在哪裡，都是取捨。

## 基本玩法

- 每回合先看敵人這回合要出什麼招，再從手上挑骰子放進「骰塔」（一次能放幾顆有上限）。
- 骰子不是比總和，是看「達標」：每顆點數 ≥ 門檻，就打 1 傷害，並觸發那顆骰子上的符號效果。
- 把敵人血量打到 0 就贏；自己血量 0 就輸，也可以逃跑。
- 骰子每用一次會磨損（完整度 -1），磨光了要花碎片修理。打怪掉碎片，再拿去鍛造新骰子。

## 特色系統

- **骰子三個維度**：形狀（D4～D20，面越多越容易達標）、符號（劍、盾、血滴、爆炸、詛咒、眼睛、火、毒、閃電、流星……十幾種）、材質（木、石、鐵、骨、水晶、黃金、黑曜石，各有特性和耐久）。
- **骰子＝角色數值**：把骰子放進血量、門檻、速度、幸運、骰塔容量等「數值槽」就能變強，但放進去的骰子就不能上場戰鬥。放進去的符號還有隱藏效果。
- **會分岔的關卡地圖**：從稻草人出發，分成樹精、石怪、刺蝟、哥布林、史萊姆等好幾條路線，越往右越難，還有日月雙子、鐵壁巨像這類頭目。怪物是扁平可愛風，各有攻擊動畫。

## 目前可玩內容

- 能玩：戰鬥、準備畫面（關卡地圖、骰子配置、鍛造、保養、兌換、圖鑑）、新手教學、中文／英文切換、自動存檔。
- 數值平衡還在調，2026-11-29 開始給朋友試玩。
- 關卡、怪物的確切數量：待確認。

## 遊玩方式

- 平台：電腦網頁瀏覽器，在 itch.io 直接玩，不用下載、不用登入。
- 操作：鍵盤為主，滑鼠、手把也可以。
- 手機能不能玩：待確認（沒測過）。
- 大概玩多久：待確認。

## 截圖

路徑都在遊戲專案根目錄底下，1280×720。雲端的 Claude 讀不到，要請使用者直接傳。

- `tests/shots/01_title.png`：標題畫面（電腦版，有「離開遊戲」按鈕；網頁版沒有）
- `tests/shots/11_battle_roll.png`：戰鬥，骰子放進骰塔（畫面上有教學對話框，提到小哲的名字，對外使用前要注意）
- `tests/shots/12_battle_resolve.png`：戰鬥結算
- `tests/shots/03_hub_stage.png`：準備畫面「配置」分頁，骰子和數值槽
- `tests/shots/04_hub_loadout.png`：準備畫面
- `tests/shots/monsters.png`：全部怪物一張圖（2026-11-24，可能少幾隻新怪）

## 每天的開發進度

- 放在 `docs/devlog/`，一天一份，檔名是日期（例如 `docs/devlog/2026-12-01.md`）。
- 每份有「做了什麼（含為什麼）」「決定」「還沒做」。要寫某天的開發日誌文章，就讀那天的檔案。
- 截圖：日誌提到的截圖在 `tests/shots/`（例如 3D 試作流程 `flow_all.png`）。
- **注意**：日誌是內部筆記，會寫到上面「不要提」的東西（像六夏、假手機）。寫文章時照上面的對外口徑，那些跳過。

## 已發佈文章

- 2026-11-29：https://blog.hayama.one/p/sigiroll-chronicles/
  - 英文版：https://blog.hayama.one/en/p/sigiroll-chronicles/
  - 日文版：https://blog.hayama.one/ja/p/sigiroll-chronicles/
- 2026-11-30：https://blog.hayama.one/p/sigiroll-3d-style/（開發日誌：想把骰子遊戲變 3D）
  - 英文版：https://blog.hayama.one/en/p/sigiroll-3d-style/
  - 日文版：https://blog.hayama.one/ja/p/sigiroll-3d-style/
- 2026-12-01：https://blog.hayama.one/p/sigiroll-3d-battle/（開發日誌：把骰子戰鬥做成 3D、炸彈蟲改名炸彈怪）
  - 英文版：https://blog.hayama.one/en/p/sigiroll-3d-battle/
  - 日文版：https://blog.hayama.one/ja/p/sigiroll-3d-battle/
- 2026-12-02：https://blog.hayama.one/p/sigiroll-3d-monsters/（開發日誌：定案混搭畫風、怪物全面 3D 化）
  - 英文版：https://blog.hayama.one/en/p/sigiroll-3d-monsters/
  - 日文版：https://blog.hayama.one/ja/p/sigiroll-3d-monsters/
- 2026-12-03：https://blog.hayama.one/p/sigiroll-blender/（開發日誌：用 Blender 把怪物和背景全部換掉）
  - 英文版：https://blog.hayama.one/en/p/sigiroll-blender/
  - 日文版：https://blog.hayama.one/ja/p/sigiroll-blender/
- 2026-12-06：https://blog.hayama.one/p/sigiroll-hedgehog/（開發日誌：定下希戟羅風、刺蝟修成麻糬、骷髏第一版翻車）
  - 英文版：https://blog.hayama.one/en/p/sigiroll-hedgehog/
  - 日文版：https://blog.hayama.one/ja/p/sigiroll-hedgehog/
- 2026-12-07：https://blog.hayama.one/p/sigiroll-lowpoly/（開發日誌：骷髏重做成食人花安全帽、全部怪物改低面數、哥布林偷竊）
  - 英文版：https://blog.hayama.one/en/p/sigiroll-lowpoly/
  - 日文版：https://blog.hayama.one/ja/p/sigiroll-lowpoly/
- 2026-12-08：https://blog.hayama.one/p/sigiroll-monster-clinic/（開發日誌：稻草人、史萊姆、骯髒哥布林、寶箱怪、炸彈怪改低面數，桌機版改橫的）
  - 英文版：https://blog.hayama.one/en/p/sigiroll-monster-clinic/
  - 日文版：https://blog.hayama.one/ja/p/sigiroll-monster-clinic/
- 2026-12-09：https://blog.hayama.one/p/sigiroll-new-tricks/（開發日誌：巨大寶箱怪、狂暴哥布林換新造型＋新招保密，黑線改只描外框，樹精改低面數）
  - 英文版：https://blog.hayama.one/en/p/sigiroll-new-tricks/
  - 日文版：https://blog.hayama.one/ja/p/sigiroll-new-tricks/
- 2026-12-10：https://blog.hayama.one/p/sigiroll-rock-golem/（開發日誌：骷髏散成骨頭堆＋捕蠅草逃走、樹精改成四種樹、石怪轉生成石頭人）
  - 英文版：https://blog.hayama.one/en/p/sigiroll-rock-golem/
  - 日文版：https://blog.hayama.one/ja/p/sigiroll-rock-golem/
- 2026-12-15：https://blog.hayama.one/p/sigiroll-first-look/（開發日誌：沒見過的怪物情報分三段看到、初見挑戰保密）
  - 英文版：https://blog.hayama.one/en/p/sigiroll-first-look/
  - 日文版：https://blog.hayama.one/ja/p/sigiroll-first-look/
- 2026-12-16：https://blog.hayama.one/p/girl-pick-dice/（主角是小女孩試作；文末一段是希戟羅的初見規則做進 2D 版）
  - 英文版：https://blog.hayama.one/en/p/girl-pick-dice/
  - 日文版：https://blog.hayama.one/ja/p/girl-pick-dice/
- 2026-12-17：https://blog.hayama.one/p/sigiroll-island-guests/（開發日誌：三隻怪物匯出給 hayama.one 的島，島上做什麼是驚喜；經濟規則翻新，材質、符號新效果保密）
  - 英文版：https://blog.hayama.one/en/p/sigiroll-island-guests/
  - 日文版：https://blog.hayama.one/ja/p/sigiroll-island-guests/
- 2026-12-18：https://blog.hayama.one/p/sigiroll-until-you-win/（開發日誌：初見規則定案，打贏前都算初見、門檻要有中有沒中、圖鑑挑戰頁；挑戰內容、眼睛隱藏效果保密）
  - 英文版：https://blog.hayama.one/en/p/sigiroll-until-you-win/
  - 日文版：https://blog.hayama.one/ja/p/sigiroll-until-you-win/
- 2026-12-19：https://blog.hayama.one/p/sigiroll-lamppost/（開發日誌：新敵人路燈怪、材質開放順序重排、史萊姆每種材質一隻用核心分；路燈怪戰鬥規則、核心特性保密）
  - 英文版：https://blog.hayama.one/en/p/sigiroll-lamppost/
  - 日文版：https://blog.hayama.one/ja/p/sigiroll-lamppost/
- 2026-12-20：https://blog.hayama.one/p/sigiroll-ui-cleanup/（開發日誌：3D 戰鬥 UI 分三堆大掃除、3D 骰子改成轉到對的面；截圖中眼睛隱藏效果的文字已模糊）
  - 英文版：https://blog.hayama.one/en/p/sigiroll-ui-cleanup/
  - 日文版：https://blog.hayama.one/ja/p/sigiroll-ui-cleanup/
- 2026-12-23：https://blog.hayama.one/p/sigiroll-newbie/（開發日誌：新手開局、多丟骰子三段教學與「可能會摔壞」紅牌、骰子多時的試作、稻草人帽子挖空）
  - 英文版：https://blog.hayama.one/en/p/sigiroll-newbie/
  - 日文版：https://blog.hayama.one/ja/p/sigiroll-newbie/
- 2026-12-24：https://blog.hayama.one/p/sigiroll-tutorial/（開發日誌：3D 戰鬥 UI 用新手眼光再整理、怪物打你的提示、教學三課；龍的招式截圖、路燈怪規則沒寫；番外寫 hayama.one 作品陳列館）
  - 英文版：https://blog.hayama.one/en/p/sigiroll-tutorial/
  - 日文版：https://blog.hayama.one/ja/p/sigiroll-tutorial/
- 2026-12-25：https://blog.hayama.one/p/sigiroll-lessons/（開發日誌：骰子精靈的表情、教學第 3～7 課、門檻改名防禦與新規則、七個數值新圖示；眼睛隱藏效果、小哲、許願石塔沒寫）
  - 英文版：https://blog.hayama.one/en/p/sigiroll-lessons/
  - 日文版：https://blog.hayama.one/ja/p/sigiroll-lessons/
- 2026-12-26：https://blog.hayama.one/p/sigiroll-life-die/（開發日誌：小火苗、被打只演一次、尖角黑線、血量骰、打中改用圖；血滴放血量槽的隱藏效果、希戟羅之塔沒寫）
  - 英文版：https://blog.hayama.one/en/p/sigiroll-life-die/
  - 日文版：https://blog.hayama.one/ja/p/sigiroll-life-die/
- 2026-12-27：https://blog.hayama.one/p/sigiroll-real-slash/（開發日誌：劍真的砍、快 5 點砍兩刀、沒打中／被擋住分開演、補血 +1、第 1～4 課也換、選課畫面；寶箱怪山洞沒寫）
  - 英文版：https://blog.hayama.one/en/p/sigiroll-real-slash/
  - 日文版：https://blog.hayama.one/ja/p/sigiroll-real-slash/
- 2026-12-28：https://blog.hayama.one/p/sigiroll-one-take/（開發日誌：台詞表、教學第 1～8 課接成一段、iPhone 試玩與卡頓、骰子直接丟在畫面上、對話整理與臉部特寫）
  - 英文版：https://blog.hayama.one/en/p/sigiroll-one-take/
  - 日文版：https://blog.hayama.one/ja/p/sigiroll-one-take/
- 2026-12-29：https://blog.hayama.one/p/sigiroll-battle-dice/（開發日誌：一般戰鬥骰子壓在畫面上、第 8 課精靈擋最後一擊、手機版等待畫面噗溜、開啟瘦身與 iPhone 試開；噗溜英文 Puliu、日文 プリウ）
  - 英文版：https://blog.hayama.one/en/p/sigiroll-battle-dice/
  - 日文版：https://blog.hayama.one/ja/p/sigiroll-battle-dice/
- 2026-12-30：https://blog.hayama.one/p/sigiroll-new-rules/（開發日誌短文：3D 正式戰鬥改用教學新規則；當天其餘是外層遊戲，沒寫、沒放圖）
  - 英文版：https://blog.hayama.one/en/p/sigiroll-new-rules/
  - 日文版：https://blog.hayama.one/ja/p/sigiroll-new-rules/
