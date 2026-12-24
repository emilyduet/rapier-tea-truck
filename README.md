# 茶山小貨車｜手機打開就能玩的 3D 物理小遊戲

> Drive a little blue truck down a misty Taiwanese tea mountain with 16 loose crates in the back. Gravel bends, a plank bridge that really sags, potholes, a steep slope and a jump ramp. Vehicle suspension, crates and bridge run in Rapier; engine, planks and birds are synthesised with Tone.js. Rendering by three.js. Made by Claude Opus 5.6.

清晨有霧的茶山，藍色小貨車載著 16 箱茶葉下山。箱子沒有綁，一路上有石子路、木橋、坑洞路、大斜坡和跳台，送到越多箱分數越高。

**直接玩（手機、電腦都可以，不用下載）：https://emilyduet.github.io/rapier-tea-truck/**

影片：https://youtu.be/JZE2aey_zB8

![飛過跳台，箱子浮起來](media/jump.jpg)

## 怎麼玩

1. 手指按住畫面右邊前進、按住左邊煞車倒退，左右拖控制方向；電腦可以用滑鼠或方向鍵。
2. 16 箱茶葉沒有綁，過彎太快、過坑洞、落地太重都會掉。
3. 攻略：石子路彎道放慢、坑洞路靠邊閃開、跳台前加速。

| 木橋會往下沉 | 手機直式，過彎掉箱子 |
|---|---|
| ![木橋會往下沉](media/bridge.jpg) | ![手機直式，過彎掉箱子](media/phone.jpg) |

## 我們的實測

- Claude Opus 5.6 做這一款花了 34 分 22 秒，輸出 147,036 個 token，遊戲程式 424 行。
- 手機尺寸：照攻略開，16 箱全部送到，34.7 秒，2,213 分，每秒 59 格，0 個錯誤。
- 電腦尺寸：送到 14 箱，34.6 秒，1,499 分，每秒 60 格，0 個錯誤。
- 最高時速 18／22／25／29／32／36／43／踩到底，平均送到 10.0／10.3／12.2／12.1／10.3／8.3／6.8／3.1 箱（各 20 趟）。
- 坑洞靠邊閃開＋跳台加速：平均 14.7 箱，20 趟有 8 趟全部送到。
- 用電腦模擬的手機觸控（390x844）和滑鼠（1280x720）玩過，沒有在每一種實體手機上測過，有問題歡迎開 issue。

## 踩到的坑

- **還沒到橋就剩 7 箱**：箱子太滑、彎道太急。摩擦力從 0.62 加到 0.85，彎道放緩。
- **遠山像發亮的板子**：遠山被切掉一塊，改霧的顏色，山脊再往外斜下去。
- **過坑看不出在晃**：量車身只歪不到 3 度，把坑加深拉長，又太兇，再收回一點。
- **掉箱子的聲音聽不到**：每種聲音分開量才發現，調大 14 分貝。

## 自己改

1. 按右上角 Code → Download ZIP，解壓縮。
2. 在資料夾裡開一個本機網站（直接點兩下 index.html 不行，瀏覽器會擋）：有 Python 就執行 `python -m http.server 8000`，再打開 http://localhost:8000 。
3. 把 `prompt.txt` 和 `KIT.md` 貼給 Claude Code，說你想改什麼。

網址加 `?demo=1` 會自動玩，加 `?perf=1` 會顯示 fps 和物理花的時間。

## 裡面有什麼

- `index.html`：整個遊戲
- `vendor/kit.js`：我們寫的小工具，把畫面、物理、聲音接起來（用法看 `KIT.md`）
- `prompt.txt`：給 Claude 的題目原文
- `design-notes.md`：Claude 做完自己寫的筆記
- `vendor/rapier`、`vendor/tone`、`vendor/three`：原專案的檔案和授權

## 授權

我們寫的部分採 [CC BY-NC 4.0](LICENSE)：歡迎玩、改、分享，請標示 EmilyDuet 並附上這個專案的連結，不可以商業使用。

[Rapier](https://github.com/dimforge/rapier.js)（Apache-2.0）、[Tone.js](https://github.com/Tonejs/Tone.js)（MIT）、[three.js](https://github.com/mrdoob/three.js)（MIT）照原專案的授權。這是個人研究作品，跟這三個專案沒有合作關係。

製作：[EmilyDuet](https://www.youtube.com/channel/UC3T-DiCgDp4_JdcTGE6ZIFQ)
