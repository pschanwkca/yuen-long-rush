# 可以拎嚟用嘅嘢（來自《視界之外》）

> 做法、檔案同示範都喺另一個 repo：
> - 示範（可以即刻玩）：https://pschanwkca.github.io/beyond-the-horizon/kit/
> - 說明：https://github.com/pschanwkca/beyond-the-horizon/tree/main/kit
>
> 呢份只係指引，冇改過呢隻遊戲任何嘢。要用邊樣，就將嗰幾個檔案抄入嚟。

## 啱呢隻遊戲用嘅

1. **慳返手機**（`js/merge.js`）：唔郁嘅嘢按材質同路段合埋一齊畫，影子另外用一塊皮。《視界之外》條街由 1,003 次 draw call 減到 498 次。呢隻遊戲最怕手機唔夠記憶體，呢個最值得先試。
2. **途人**（`kit/human.js`）：真人行路、企、講嘢，套入任何人形骨架。成條街啲人唔再似機械人。
3. **街上嘅嘢**（`kit/street.js`）：垃圾桶、路障、街燈、枱凳、花盆。樓係歐陸款，唔啱元朗，用啲細嘢同牆身貼圖（磚、批盪、鐵閘）就好。
4. **爛玻璃、亮燈嘅窗、水漬同牆腳泥**（`js/paris.js` 嘅 `glassMat`、`litMat`、`worn`）：唐樓外牆用得上。
5. **聲**（`kit/sound.js`）同 **天色**（`kit/sky.js`）。

## 要記住

- 呢隻遊戲用 `<script>` 載入 three（`window.THREE`）。import map 將 `three` 指去 `kit/three-global.js` 就可以直接用工具包。
- 用咗街道嘅嘢要鳴謝：Amazon Lumberyard Bistro, Open Research Content Archive (ORCA), CC BY 4.0。
