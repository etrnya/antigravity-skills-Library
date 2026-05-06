---
name: algorithmic-art
description: "Creating algorithmic art using p5.js with seeded randomness and interactive parameter exploration. Use this when users request creating art using code, generative art, algorithmic art, flow fields, or particle systems. Also trigger when user wants to visualize data as art, create interactive visual experiences, or generate variations of a visual concept. Create original algorithmic art rather than copying existing artists' work."
source: ported-from-claude-skills
date_added: "2026-05-06"
---

# 演算法藝術 Skill（Algorithmic Art）

使用 p5.js 創建有種子隨機性的生成式藝術，並提供互動參數探索介面。

此 Skill 分兩步完成：
1. **演算哲學創作**（.md 文件）
2. **用 p5.js 表達**（.html 互動頁面）

---

## 步驟一：建立演算哲學

### 核心概念
演算哲學不是靜態圖像或模板，而是一個將透過程式碼表達的「計算美學運動宣言」。

### 怎麼生成演算哲學

**命名運動**（1-2 個詞）：「Organic Turbulence」/「Quantum Harmonics」/「Emergent Stillness」

**哲學內容**（4-6 段）需涵蓋：
- 計算過程和數學關係如何表達這個哲學？
- 噪音函數和隨機模式如何運用？
- 粒子行為和場動態如何設計？
- 時間演化和系統狀態如何呈現？
- 參數變化如何創造湧現複雜性？

**關鍵準則：**
- 避免重複：每個演算概念只提一次
- **多次強調工藝性**：反覆強調最終演算法要看起來像是經過無數次迭代、由頂尖專家精心打磨的作品
- 給下一步留有創意空間：方向明確但不過度限制

### 哲學範例

**「Organic Turbulence」**
混沌受自然法則約束，秩序從無序中浮現。流場由疊加的 Perlin 噪音驅動。數千個粒子沿著向量力場移動，它們的軌跡積累成有機密度圖。顏色從速度和密度中湧現——快速粒子燃燒明亮，緩慢粒子消退陰影。這是一個由頂尖計算美學大師精心調校的演算法，每個參數都經過無數次迭代的精煉。

---

## 步驟二：識別概念種子

**關鍵步驟**：在實作前，識別原始請求中的微妙概念線索。

這個概念是**嵌入在演算法本身中的微妙、小眾參照**——不總是字面的，但始終是精緻的。熟悉該主題的人應該能憑直覺感受到它，而其他人只是體驗一個精湛的生成作品。

---

## 步驟三：p5.js 實作

### 技術要求

**種子隨機性（Art Blocks 模式）**：
```javascript
// 始終使用種子確保可重現性
let seed = 12345;
randomSeed(seed);
noiseSeed(seed);
```

**參數結構**：
```javascript
let params = {
  seed: 12345,           // 始終包含種子
  // 根據你的演算法添加：
  // - 數量（多少個？）
  // - 尺度（多大？多快？）
  // - 概率（多可能？）
  // - 比例（什麼比例？）
  // - 閾值（什麼時候行為改變？）
};
```

**畫布設置**：
```javascript
function setup() {
  createCanvas(1200, 1200);
  // 初始化你的系統
}

function draw() {
  // 你的生成演算法
  // 可以是靜態（noLoop）或動畫
}
```

### 工藝要求
- **平衡**：複雜而無視覺噪音，有序而不僵硬
- **色彩和諧**：精心設計的調色板，而非隨機 RGB
- **構圖**：即使在隨機中也保持視覺層次和流動感
- **性能**：流暢執行，動畫時優化為實時渲染
- **可重現性**：相同種子必定產生相同輸出

### 輸出格式

單一自包含 HTML 文件：
```html
<!DOCTYPE html>
<html>
<head>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.7.0/p5.min.js"></script>
  <style>
    /* 所有樣式內嵌 */
  </style>
</head>
<body>
  <div id="canvas-container"></div>
  <div id="controls">
    <!-- 種子控制 -->
    <!-- 參數滑桿 -->
    <!-- 操作按鈕 -->
  </div>
  <script>
    // 所有 p5.js 程式碼內嵌
    // 參數物件、類別、函數
    // setup() 和 draw()
    // UI 處理器
  </script>
</body>
</html>
```

### 互動功能（必須包含）

**1. 種子導航**
- 顯示當前種子號碼
- 上一個 / 下一個 / 隨機種子按鈕
- 輸入框直接跳到指定種子

**2. 參數控制**
- 為每個參數提供滑桿
- 參數變化時實時更新
- 重置按鈕恢復預設值

**3. 下載功能**
- Download PNG 按鈕

---

## 哲學到程式碼的思維方式

不要問「我應該使用哪種模式？」，而要問「如何用程式碼表達這個哲學？」

- 若哲學關於**有機湧現**：使用隨時間積累的元素、受自然法則約束的隨機過程、反饋循環
- 若哲學關於**數學之美**：使用幾何關係、三角函數、精確計算產生意想不到的模式
- 若哲學關於**受控混沌**：使用嚴格邊界內的隨機變化、分叉和相變

**演算法從哲學中流淌出來，而非從選項菜單中選取。**

## When to Use
當用戶要求用程式碼創作藝術、生成式藝術、算法藝術、流場、粒子系統時使用。

## Limitations
- 避免直接複製現有藝術家的風格（版權問題）
- 輸出為自包含 HTML，需要瀏覽器來查看互動效果
