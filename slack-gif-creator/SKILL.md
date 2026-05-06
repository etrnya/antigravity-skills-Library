---
name: slack-gif-creator
description: "Create animated GIFs optimized for Slack — emoji GIFs (128x128) or message GIFs (480x480). Use when user requests animated GIFs for Slack, like 'make me a GIF of X doing Y for Slack', 'create a Slack emoji', or 'make an animated GIF'. Uses Python PIL to generate frame-by-frame animations."
source: ported-from-claude-skills
date_added: "2026-05-06"
---

# Slack GIF 製作 Skill

使用 Python PIL 建立針對 Slack 優化的動態 GIF。

---

## Slack 規格要求

| 類型 | 尺寸 | FPS | 建議顏色數 | 最長時間 |
|------|------|-----|-----------|---------|
| Emoji GIF | 128x128 | 10-15 | 48 | 3 秒 |
| 訊息 GIF | 480x480 | 15-30 | 64-128 | 無限制 |

---

## 基本工作流程

```python
from PIL import Image, ImageDraw
import math

# 設定
WIDTH, HEIGHT = 128, 128
NUM_FRAMES = 12
FPS = 10

frames = []

for i in range(NUM_FRAMES):
    # 計算動畫進度（0.0 到 1.0）
    t = i / NUM_FRAMES
    
    # 建立新畫格
    frame = Image.new('RGB', (WIDTH, HEIGHT), (240, 248, 255))  # 淺藍背景
    draw = ImageDraw.Draw(frame)
    
    # === 在這裡畫你的動畫 ===
    # 例如：一個跳動的圓
    y_offset = int(math.sin(t * 2 * math.pi) * 20)
    center_x, center_y = WIDTH // 2, HEIGHT // 2 + y_offset
    draw.ellipse(
        [center_x - 20, center_y - 20, center_x + 20, center_y + 20],
        fill=(255, 100, 100),
        outline=(200, 50, 50),
        width=3
    )
    
    frames.append(frame)

# 儲存 GIF
frames[0].save(
    'output.gif',
    save_all=True,
    append_images=frames[1:],
    duration=int(1000 / FPS),  # 毫秒/畫格
    loop=0,                     # 0 = 無限循環
    optimize=True
)
```

---

## 繪圖方法（PIL 基礎）

```python
draw = ImageDraw.Draw(frame)

# 圓形/橢圓
draw.ellipse([x1, y1, x2, y2], fill=(r, g, b), outline=(r, g, b), width=3)

# 星形、三角形、任意多邊形
points = [(x1, y1), (x2, y2), (x3, y3)]
draw.polygon(points, fill=(r, g, b), outline=(r, g, b), width=2)

# 線條
draw.line([(x1, y1), (x2, y2)], fill=(r, g, b), width=4)

# 矩形
draw.rectangle([x1, y1, x2, y2], fill=(r, g, b), outline=(r, g, b), width=2)
```

---

## 動畫概念

### 跳動（Bounce）
```python
y = int(abs(math.sin(t * math.pi)) * -40)  # 向上跳
```

### 脈衝（Pulse）
```python
scale = 1.0 + 0.2 * math.sin(t * 2 * math.pi)
radius = int(base_radius * scale)
```

### 旋轉（Spin）
```python
angle = t * 360  # 完整旋转
frame = base_image.rotate(angle, resample=Image.BICUBIC)
```

### 淡入淡出（Fade）
```python
alpha = int(255 * t)  # 0 到 255
frame = Image.new('RGBA', (WIDTH, HEIGHT), (255, 0, 0, alpha))
```

### 滑動（Slide）
```python
import math
# Ease out：快速移動然後減速
x = start_x + (end_x - start_x) * (1 - (1-t)**3)
```

### 粒子爆炸
```python
particles = [{'x': cx, 'y': cy, 'vx': math.cos(a)*5, 'vy': math.sin(a)*5}
             for a in [i * 2*math.pi/8 for i in range(8)]]

for frame_i in range(NUM_FRAMES):
    frame = Image.new('RGB', (WIDTH, HEIGHT), 'black')
    draw = ImageDraw.Draw(frame)
    for p in particles:
        p['x'] += p['vx']
        p['y'] += p['vy']
        draw.ellipse([p['x']-3, p['y']-3, p['x']+3, p['y']+3], fill='yellow')
```

---

## 讓 GIF 看起來精緻

- **線條要夠粗**：width=2 以上，細線看起來業餘
- **加視覺深度**：漸層背景、多層形狀
- **讓形狀更有趣**：星形加光暈（在後面畫更大的半透明版本）
- **注意色彩**：使用鮮豔、互補的顏色
- **複雜形狀**（心形、雪花）：用橢圓和多邊形組合

---

## 檔案大小優化

當需要縮小檔案時：

```python
# 最大優化（適合 emoji）
frames[0].save(
    'emoji.gif',
    save_all=True,
    append_images=frames[1:],
    duration=100,      # 10 FPS
    loop=0,
    optimize=True,
    colors=48          # 減少顏色數
)
```

優化策略（按效果排序）：
1. 減少畫格數（降低 FPS 或縮短時長）
2. 減少顏色數（48 取代 128）
3. 縮小尺寸（128x128 取代 480x480）
4. 刪除重複畫格

---

## 依賴套件

```bash
pip install pillow
```

## When to Use
當用戶需要為 Slack 建立動態 GIF（表情符號或訊息圖）時使用。

## Limitations
- 不支援 emoji 字體渲染（跨平台不可靠）
- 複雜動畫需要較多畫格，可能增加檔案大小
