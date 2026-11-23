# Assets — hình còn thiếu (cây trồng, thủy sản, công trình làng và phố)

Danh sách hình **còn thiếu**: 16 cây trồng mới (trong tổng 22 cây) và phân bón (mục 1–2), thủy sản (mục 3), công trình khu làng và khu phố (mục 4). Trong lúc chưa có hình, game tạm dùng hình vẽ bằng code: cây non tô xanh, cây chín tô vàng, biểu tượng là gói hạt hoặc hình tròn có màu.
Cách vẽ, cách lưu và cách nạp vào game giống hệt `ASSET_LIST.md`: đính kèm `assets/reference.jpg`, dán prompt, lưu đúng tên file, rồi chạy `python3 scripts/art/import_assets.py`.

## Tóm tắt

| Loại | Còn thiếu | Lưu vào |
|---|---|---|
| Cây trồng (dải 5 giai đoạn, 160 x 64) | 16 | `assets/crops/<id>.png` |
| Biểu tượng vật phẩm (32 x 32) | 33 + 11 thủy sản | `assets/icons/<id>.png` |
| Công trình làng, phố và đồ phố (mục 4) | 35 | `assets/buildings/`, `assets/props/`, `assets/tiles/` |

## Bảng kiểm

| Cây | Dải cây trồng | Biểu tượng hạt | Biểu tượng nông sản |
|---|---|---|---|
| Lúa (`rice`) | ✅ | ✅ | ✅ |
| Khoai tây (`potato`) | ✅ | ✅ | ✅ |
| Cải xanh (`mustard_greens`) | ⬜ | ⬜ | ⬜ |
| Xà lách (`lettuce`) | ⬜ | ⬜ | ⬜ |
| Súp lơ (`cauliflower`) | ✅ | ✅ | ✅ |
| Dâu tây (`strawberry`) | ✅ | ✅ | ✅ |
| Đậu que (`green_bean`) | ✅ | ✅ | ✅ |
| Ngô (`corn`) | ⬜ | ⬜ | ⬜ |
| Dưa hấu (`watermelon`) | ⬜ | ⬜ | ⬜ |
| Dưa leo (`cucumber`) | ⬜ | ⬜ | ⬜ |
| Rau muống (`water_spinach`) | ⬜ | ⬜ | ⬜ |
| Đậu đũa (`long_bean`) | ⬜ | ⬜ | ⬜ |
| Lúa nếp (`glutinous_rice`) | ⬜ | ⬜ | ⬜ |
| Khoai lang (`sweet_potato`) | ⬜ | ⬜ | ⬜ |
| Bí đỏ (`pumpkin`) | ⬜ | ⬜ | ⬜ |
| Cà tím (`eggplant`) | ⬜ | ⬜ | ⬜ |
| Ớt (`chili`) | ⬜ | ⬜ | ⬜ |
| Cải bắp (`cabbage`) | ⬜ | ⬜ | ⬜ |
| Su hào (`kohlrabi`) | ⬜ | ⬜ | ⬜ |
| Củ cải trắng (`parsnip`) | ✅ | ✅ | ✅ |
| Cà rốt (`carrot`) | ⬜ | ⬜ | ⬜ |
| Tỏi (`garlic`) | ⬜ | ⬜ | ⬜ |
| Phân bón (`fertilizer`) | — | — | ⬜ |

## 1. Cây trồng (5 giai đoạn)

### Cải xanh

- **File:** `assets/crops/mustard_greens.png`  ·  **Kích thước file:** 160 x 64 px  ·  **Trong game:** 1 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Pixel grid: 160 x 64 pixels (the picture must look like a 160 x 64 pixel sprite scaled up, every art pixel a clean square). Crop growth strip of a Vietnamese mustard greens plant (cải xanh): 5 frames side by side, each 32 x 64 pixels (whole strip 160 x 64), the plant rooted at the bottom middle of each frame. Frame 1 a few seeds in a little mound of soil, frame 2 a tiny sprout, frame 3 a young plant, frame 4 a full grown plant, frame 5 ripe and ready to harvest. Plain pure white (#FFFFFF) background, no soil tile.
```

### Xà lách

- **File:** `assets/crops/lettuce.png`  ·  **Kích thước file:** 160 x 64 px  ·  **Trong game:** 1 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Pixel grid: 160 x 64 pixels (the picture must look like a 160 x 64 pixel sprite scaled up, every art pixel a clean square). Crop growth strip of a lettuce plant: 5 frames side by side, each 32 x 64 pixels (whole strip 160 x 64), the plant rooted at the bottom middle of each frame. Frame 1 a few seeds in a little mound of soil, frame 2 a tiny sprout, frame 3 a young plant, frame 4 a full grown plant, frame 5 ripe and ready to harvest. Plain pure white (#FFFFFF) background, no soil tile.
```

### Ngô

- **File:** `assets/crops/corn.png`  ·  **Kích thước file:** 160 x 64 px  ·  **Trong game:** 1 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Pixel grid: 160 x 64 pixels (the picture must look like a 160 x 64 pixel sprite scaled up, every art pixel a clean square). Crop growth strip of a corn (maize) plant: 5 frames side by side, each 32 x 64 pixels (whole strip 160 x 64), the plant rooted at the bottom middle of each frame. Frame 1 a few seeds in a little mound of soil, frame 2 a tiny sprout, frame 3 a young plant, frame 4 a full grown plant, frame 5 ripe and ready to harvest. Plain pure white (#FFFFFF) background, no soil tile.
```

### Dưa hấu

- **File:** `assets/crops/watermelon.png`  ·  **Kích thước file:** 160 x 64 px  ·  **Trong game:** 1 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Pixel grid: 160 x 64 pixels (the picture must look like a 160 x 64 pixel sprite scaled up, every art pixel a clean square). Crop growth strip of a watermelon vine: 5 frames side by side, each 32 x 64 pixels (whole strip 160 x 64), the plant rooted at the bottom middle of each frame. Frame 1 a few seeds in a little mound of soil, frame 2 a tiny sprout, frame 3 a young plant, frame 4 a full grown plant, frame 5 ripe and ready to harvest. Plain pure white (#FFFFFF) background, no soil tile.
```

### Dưa leo

- **File:** `assets/crops/cucumber.png`  ·  **Kích thước file:** 160 x 64 px  ·  **Trong game:** 1 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Pixel grid: 160 x 64 pixels (the picture must look like a 160 x 64 pixel sprite scaled up, every art pixel a clean square). Crop growth strip of a cucumber vine climbing a small bamboo stake: 5 frames side by side, each 32 x 64 pixels (whole strip 160 x 64), the plant rooted at the bottom middle of each frame. Frame 1 a few seeds in a little mound of soil, frame 2 a tiny sprout, frame 3 a young plant, frame 4 a full grown plant, frame 5 ripe and ready to harvest. Plain pure white (#FFFFFF) background, no soil tile.
```

### Rau muống

- **File:** `assets/crops/water_spinach.png`  ·  **Kích thước file:** 160 x 64 px  ·  **Trong game:** 1 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Pixel grid: 160 x 64 pixels (the picture must look like a 160 x 64 pixel sprite scaled up, every art pixel a clean square). Crop growth strip of a water spinach (rau muống) plant: 5 frames side by side, each 32 x 64 pixels (whole strip 160 x 64), the plant rooted at the bottom middle of each frame. Frame 1 a few seeds in a little mound of soil, frame 2 a tiny sprout, frame 3 a young plant, frame 4 a full grown plant, frame 5 ripe and ready to harvest. Plain pure white (#FFFFFF) background, no soil tile.
```

### Đậu đũa

- **File:** `assets/crops/long_bean.png`  ·  **Kích thước file:** 160 x 64 px  ·  **Trong game:** 1 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Pixel grid: 160 x 64 pixels (the picture must look like a 160 x 64 pixel sprite scaled up, every art pixel a clean square). Crop growth strip of a yardlong bean vine climbing a bamboo stake: 5 frames side by side, each 32 x 64 pixels (whole strip 160 x 64), the plant rooted at the bottom middle of each frame. Frame 1 a few seeds in a little mound of soil, frame 2 a tiny sprout, frame 3 a young plant, frame 4 a full grown plant, frame 5 ripe and ready to harvest. Plain pure white (#FFFFFF) background, no soil tile.
```

### Lúa nếp

- **File:** `assets/crops/glutinous_rice.png`  ·  **Kích thước file:** 160 x 64 px  ·  **Trong game:** 1 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Pixel grid: 160 x 64 pixels (the picture must look like a 160 x 64 pixel sprite scaled up, every art pixel a clean square). Crop growth strip of a glutinous rice plant: 5 frames side by side, each 32 x 64 pixels (whole strip 160 x 64), the plant rooted at the bottom middle of each frame. Frame 1 a few seeds in a little mound of soil, frame 2 a tiny sprout, frame 3 a young plant, frame 4 a full grown plant, frame 5 ripe and ready to harvest. Plain pure white (#FFFFFF) background, no soil tile.
```

### Khoai lang

- **File:** `assets/crops/sweet_potato.png`  ·  **Kích thước file:** 160 x 64 px  ·  **Trong game:** 1 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Pixel grid: 160 x 64 pixels (the picture must look like a 160 x 64 pixel sprite scaled up, every art pixel a clean square). Crop growth strip of a sweet potato vine with purple-red tubers at frame 5: 5 frames side by side, each 32 x 64 pixels (whole strip 160 x 64), the plant rooted at the bottom middle of each frame. Frame 1 a few seeds in a little mound of soil, frame 2 a tiny sprout, frame 3 a young plant, frame 4 a full grown plant, frame 5 ripe and ready to harvest. Plain pure white (#FFFFFF) background, no soil tile.
```

### Bí đỏ

- **File:** `assets/crops/pumpkin.png`  ·  **Kích thước file:** 160 x 64 px  ·  **Trong game:** 1 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Pixel grid: 160 x 64 pixels (the picture must look like a 160 x 64 pixel sprite scaled up, every art pixel a clean square). Crop growth strip of a pumpkin vine: 5 frames side by side, each 32 x 64 pixels (whole strip 160 x 64), the plant rooted at the bottom middle of each frame. Frame 1 a few seeds in a little mound of soil, frame 2 a tiny sprout, frame 3 a young plant, frame 4 a full grown plant, frame 5 ripe and ready to harvest. Plain pure white (#FFFFFF) background, no soil tile.
```

### Cà tím

- **File:** `assets/crops/eggplant.png`  ·  **Kích thước file:** 160 x 64 px  ·  **Trong game:** 1 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Pixel grid: 160 x 64 pixels (the picture must look like a 160 x 64 pixel sprite scaled up, every art pixel a clean square). Crop growth strip of an eggplant plant: 5 frames side by side, each 32 x 64 pixels (whole strip 160 x 64), the plant rooted at the bottom middle of each frame. Frame 1 a few seeds in a little mound of soil, frame 2 a tiny sprout, frame 3 a young plant, frame 4 a full grown plant, frame 5 ripe and ready to harvest. Plain pure white (#FFFFFF) background, no soil tile.
```

### Ớt

- **File:** `assets/crops/chili.png`  ·  **Kích thước file:** 160 x 64 px  ·  **Trong game:** 1 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Pixel grid: 160 x 64 pixels (the picture must look like a 160 x 64 pixel sprite scaled up, every art pixel a clean square). Crop growth strip of a chili pepper bush: 5 frames side by side, each 32 x 64 pixels (whole strip 160 x 64), the plant rooted at the bottom middle of each frame. Frame 1 a few seeds in a little mound of soil, frame 2 a tiny sprout, frame 3 a young plant, frame 4 a full grown plant, frame 5 ripe and ready to harvest. Plain pure white (#FFFFFF) background, no soil tile.
```

### Cải bắp

- **File:** `assets/crops/cabbage.png`  ·  **Kích thước file:** 160 x 64 px  ·  **Trong game:** 1 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Pixel grid: 160 x 64 pixels (the picture must look like a 160 x 64 pixel sprite scaled up, every art pixel a clean square). Crop growth strip of a cabbage plant: 5 frames side by side, each 32 x 64 pixels (whole strip 160 x 64), the plant rooted at the bottom middle of each frame. Frame 1 a few seeds in a little mound of soil, frame 2 a tiny sprout, frame 3 a young plant, frame 4 a full grown plant, frame 5 ripe and ready to harvest. Plain pure white (#FFFFFF) background, no soil tile.
```

### Su hào

- **File:** `assets/crops/kohlrabi.png`  ·  **Kích thước file:** 160 x 64 px  ·  **Trong game:** 1 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Pixel grid: 160 x 64 pixels (the picture must look like a 160 x 64 pixel sprite scaled up, every art pixel a clean square). Crop growth strip of a kohlrabi plant: 5 frames side by side, each 32 x 64 pixels (whole strip 160 x 64), the plant rooted at the bottom middle of each frame. Frame 1 a few seeds in a little mound of soil, frame 2 a tiny sprout, frame 3 a young plant, frame 4 a full grown plant, frame 5 ripe and ready to harvest. Plain pure white (#FFFFFF) background, no soil tile.
```

### Cà rốt

- **File:** `assets/crops/carrot.png`  ·  **Kích thước file:** 160 x 64 px  ·  **Trong game:** 1 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Pixel grid: 160 x 64 pixels (the picture must look like a 160 x 64 pixel sprite scaled up, every art pixel a clean square). Crop growth strip of a carrot plant: 5 frames side by side, each 32 x 64 pixels (whole strip 160 x 64), the plant rooted at the bottom middle of each frame. Frame 1 a few seeds in a little mound of soil, frame 2 a tiny sprout, frame 3 a young plant, frame 4 a full grown plant, frame 5 ripe and ready to harvest. Plain pure white (#FFFFFF) background, no soil tile.
```

### Tỏi

- **File:** `assets/crops/garlic.png`  ·  **Kích thước file:** 160 x 64 px  ·  **Trong game:** 1 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Pixel grid: 160 x 64 pixels (the picture must look like a 160 x 64 pixel sprite scaled up, every art pixel a clean square). Crop growth strip of a garlic plant: 5 frames side by side, each 32 x 64 pixels (whole strip 160 x 64), the plant rooted at the bottom middle of each frame. Frame 1 a few seeds in a little mound of soil, frame 2 a tiny sprout, frame 3 a young plant, frame 4 a full grown plant, frame 5 ripe and ready to harvest. Plain pure white (#FFFFFF) background, no soil tile.
```

## 2. Biểu tượng vật phẩm

### Hạt cải xanh (`mustard_greens_seeds`)

- **File:** `assets/icons/mustard_greens_seeds.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A small folded paper seed packet tied with string, with a little picture of a bundle of fresh green mustard greens on it, a few seeds spilling out.
```

### Hạt xà lách (`lettuce_seeds`)

- **File:** `assets/icons/lettuce_seeds.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A small folded paper seed packet tied with string, with a little picture of a fresh round head of lettuce on it, a few seeds spilling out.
```

### Ngô giống (`corn_seeds`)

- **File:** `assets/icons/corn_seeds.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A small folded paper seed packet tied with string, with a little picture of one ear of fresh corn with green husk on it, a few seeds spilling out.
```

### Hạt dưa hấu (`watermelon_seeds`)

- **File:** `assets/icons/watermelon_seeds.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A small folded paper seed packet tied with string, with a little picture of one big striped green watermelon on it, a few seeds spilling out.
```

### Hạt dưa leo (`cucumber_seeds`)

- **File:** `assets/icons/cucumber_seeds.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A small folded paper seed packet tied with string, with a little picture of one fresh green cucumber on it, a few seeds spilling out.
```

### Hạt rau muống (`water_spinach_seeds`)

- **File:** `assets/icons/water_spinach_seeds.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A small folded paper seed packet tied with string, with a little picture of a tied bunch of water spinach on it, a few seeds spilling out.
```

### Hạt đậu đũa (`long_bean_seeds`)

- **File:** `assets/icons/long_bean_seeds.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A small folded paper seed packet tied with string, with a little picture of a tied bunch of long green yardlong beans on it, a few seeds spilling out.
```

### Nếp giống (`glutinous_rice_seeds`)

- **File:** `assets/icons/glutinous_rice_seeds.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A small folded paper seed packet tied with string, with a little picture of a sheaf of golden glutinous rice on it, a few seeds spilling out.
```

### Dây khoai lang giống (`sweet_potato_seeds`)

- **File:** `assets/icons/sweet_potato_seeds.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A small folded paper seed packet tied with string, with a little picture of one purple-red sweet potato on it, a few seeds spilling out.
```

### Hạt bí đỏ (`pumpkin_seeds`)

- **File:** `assets/icons/pumpkin_seeds.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A small folded paper seed packet tied with string, with a little picture of one big orange pumpkin on it, a few seeds spilling out.
```

### Hạt cà tím (`eggplant_seeds`)

- **File:** `assets/icons/eggplant_seeds.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A small folded paper seed packet tied with string, with a little picture of one long purple eggplant on it, a few seeds spilling out.
```

### Hạt ớt (`chili_seeds`)

- **File:** `assets/icons/chili_seeds.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A small folded paper seed packet tied with string, with a little picture of a small bunch of red chili peppers on it, a few seeds spilling out.
```

### Hạt cải bắp (`cabbage_seeds`)

- **File:** `assets/icons/cabbage_seeds.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A small folded paper seed packet tied with string, with a little picture of one round green cabbage on it, a few seeds spilling out.
```

### Hạt su hào (`kohlrabi_seeds`)

- **File:** `assets/icons/kohlrabi_seeds.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A small folded paper seed packet tied with string, with a little picture of one pale green kohlrabi bulb with leaf stems on it, a few seeds spilling out.
```

### Hạt cà rốt (`carrot_seeds`)

- **File:** `assets/icons/carrot_seeds.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A small folded paper seed packet tied with string, with a little picture of one orange carrot with green top on it, a few seeds spilling out.
```

### Tỏi giống (`garlic_seeds`)

- **File:** `assets/icons/garlic_seeds.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A small folded paper seed packet tied with string, with a little picture of one white garlic bulb on it, a few seeds spilling out.
```

### Cải xanh (`mustard_greens`)

- **File:** `assets/icons/mustard_greens.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A bundle of fresh green mustard greens.
```

### Xà lách (`lettuce`)

- **File:** `assets/icons/lettuce.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A fresh round head of lettuce.
```

### Ngô (`corn`)

- **File:** `assets/icons/corn.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). One ear of fresh corn with green husk.
```

### Dưa hấu (`watermelon`)

- **File:** `assets/icons/watermelon.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). One big striped green watermelon.
```

### Dưa leo (`cucumber`)

- **File:** `assets/icons/cucumber.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). One fresh green cucumber.
```

### Rau muống (`water_spinach`)

- **File:** `assets/icons/water_spinach.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A tied bunch of water spinach.
```

### Đậu đũa (`long_bean`)

- **File:** `assets/icons/long_bean.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A tied bunch of long green yardlong beans.
```

### Lúa nếp (`glutinous_rice`)

- **File:** `assets/icons/glutinous_rice.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A sheaf of golden glutinous rice.
```

### Khoai lang (`sweet_potato`)

- **File:** `assets/icons/sweet_potato.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). One purple-red sweet potato.
```

### Bí đỏ (`pumpkin`)

- **File:** `assets/icons/pumpkin.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). One big orange pumpkin.
```

### Cà tím (`eggplant`)

- **File:** `assets/icons/eggplant.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). One long purple eggplant.
```

### Ớt (`chili`)

- **File:** `assets/icons/chili.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A small bunch of red chili peppers.
```

### Cải bắp (`cabbage`)

- **File:** `assets/icons/cabbage.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). One round green cabbage.
```

### Su hào (`kohlrabi`)

- **File:** `assets/icons/kohlrabi.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). One pale green kohlrabi bulb with leaf stems.
```

### Cà rốt (`carrot`)

- **File:** `assets/icons/carrot.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). One orange carrot with green top.
```

### Tỏi (`garlic`)

- **File:** `assets/icons/garlic.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). One white garlic bulb.
```

### Phân bón (`fertilizer`)

- **File:** `assets/icons/fertilizer.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A small woven bamboo scoop holding dark brown crumbly manure fertilizer with a few white fertilizer granules.
```

## 3. Thủy sản — giá 2000, đợt 2

10 loài cá mới và túi thức ăn cá. Trong lúc chưa có hình, game tạm dùng hình cá vẽ bằng code (mỗi loài một màu).

| Vật phẩm | Biểu tượng |
|---|---|
| Cá rô phi (`tilapia`) | ⬜ |
| Cá mè (`silver_carp`) | ⬜ |
| Cá linh (`linh_fish`) | ⬜ |
| Cá nục (`scad`) | ⬜ |
| Cá ngừ (`tuna`) | ⬜ |
| Cá chim (`pomfret`) | ⬜ |
| Cá hồng (`red_snapper`) | ⬜ |
| Cá bạc má (`indian_mackerel`) | ⬜ |
| Cá hố (`hairtail`) | ⬜ |
| Cá chẽm (`barramundi`) | ⬜ |
| Thức ăn cá (`fish_feed`) | ⬜ |

### Cá rô phi (`tilapia`)

- **File:** `assets/icons/tilapia.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A grey-green tilapia fish with faint dark vertical bands and a spiny dorsal fin.
```

### Cá mè (`silver_carp`)

- **File:** `assets/icons/silver_carp.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A silvery bighead silver carp with a large head and small low-set eyes.
```

### Cá linh (`linh_fish`)

- **File:** `assets/icons/linh_fish.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A tiny slim silvery Mekong linh fish (Henicorhynchus), a little shiny minnow.
```

### Cá nục (`scad`)

- **File:** `assets/icons/scad.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A slim blue-green round scad sea fish with a silver belly.
```

### Cá ngừ (`tuna`)

- **File:** `assets/icons/tuna.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A stout dark navy blue tuna with a silver belly and small yellow finlets.
```

### Cá chim (`pomfret`)

- **File:** `assets/icons/pomfret.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A flat round silvery pomfret fish with a deeply forked tail.
```

### Cá hồng (`red_snapper`)

- **File:** `assets/icons/red_snapper.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A bright pinkish red snapper fish with a silver-pink belly.
```

### Cá bạc má (`indian_mackerel`)

- **File:** `assets/icons/indian_mackerel.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A small Indian mackerel with blue-green back, faint dark stripes and a silver belly.
```

### Cá hố (`hairtail`)

- **File:** `assets/icons/hairtail.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A long thin ribbon-like silver hairtail fish with sharp teeth, curled in an S shape to fit.
```

### Cá chẽm (`barramundi`)

- **File:** `assets/icons/barramundi.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). An olive-grey barramundi (Asian sea bass) with a large mouth and silver flanks.
```

### Thức ăn cá (`fish_feed`)

- **File:** `assets/icons/fish_feed.png`  ·  **Kích thước file:** 32 x 32 px
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one inventory icon, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). A small tied burlap sack of chopped trash-fish feed with a few bits spilling out.
```

## 4. Công trình khu làng và khu phố (yêu cầu 2026-11-22)

Quy tắc đặt (xem PLAN.md):
- **Khu làng:** mọi nơi có làng đều có đủ bộ công trình làng (gộp cột "Làng" và "Làng 2" trong file của bạn): tạp hóa, chợ dân sinh, hạt giống, phân bón, thức ăn chăn nuôi, thuốc thú y, quần áo, điện nước, vật liệu xây dựng, bưu điện, nhà văn hóa, trạm y tế.
- **Khu phố:** mỗi góc của mỗi tỉnh có một khu phố, đủ 15 công trình của cột "Phố": tạp hóa, chợ dân sinh, hạt giống, phân bón, thức ăn chăn nuôi, thú y, chợ gia súc, chợ thủy sản, quần áo, thể thao, điện nước, vật liệu xây dựng, bưu điện, ngân hàng, công viên.
- Trước đây bộ hình cố ý **không** có bưu điện và dãy nhà phố (xem `ASSET_LIST.md` mục 12). Yêu cầu này đổi lại: phố là khu riêng ở góc tỉnh, còn làng vẫn giữ chất làng quê.
- **Dùng lại hình có sẵn:** tiệm hạt giống làng (`seed_shop.png`), chợ dân sinh làng (các sạp chợ ô dù, sạp gạo, sạp rau), ghế đá công viên (`stone_bench.png`), cây phượng hàng cây vỉa hè.
- Nhà phố dùng prompt có thêm câu "a small provincial town of central Vietnam around the year 2000" để Gemini vẽ nhà ống, không vẽ nhà làng.
- Biển hiệu chỉ có hình, không có chữ, như mọi hình khác. Tên cửa hàng hiện trong game bằng chữ của game.

| Nhóm | Số hình | Lưu vào |
|---|---|---|
| A. Công trình khu làng | 10 | `assets/buildings/` |
| B. Công trình khu phố | 15 | `assets/buildings/` |
| C. Nhà ở trong phố | 2 | `assets/buildings/` |
| D. Đồ trang trí phố và công viên | 5 | `assets/props/` |
| E. Mặt đất phố (tile 32 x 32) | 3 | `assets/tiles/` |

| Hình | File | Tình trạng |
|---|---|---|
| Quán tạp hóa (làng) | `assets/buildings/grocery_village.png` | ⬜ |
| Cửa hàng phân bón (làng) | `assets/buildings/fertilizer_shop_village.png` | ⬜ |
| Đại lý thức ăn chăn nuôi (làng) | `assets/buildings/feed_shop_village.png` | ⬜ |
| Cửa hàng thuốc thú y (làng) | `assets/buildings/vet_shop_village.png` | ⬜ |
| Tiệm may / quần áo (làng) | `assets/buildings/clothes_shop_village.png` | ⬜ |
| Cửa hàng điện nước (làng) | `assets/buildings/hardware_shop_village.png` | ⬜ |
| Cửa hàng vật liệu xây dựng (làng) | `assets/buildings/building_supply_village.png` | ⬜ |
| Bưu điện văn hóa xã | `assets/buildings/post_office_village.png` | ⬜ |
| Nhà văn hóa thôn | `assets/buildings/culture_house_village.png` | ⬜ |
| Trạm y tế xã | `assets/buildings/clinic_village.png` | ⬜ |
| Nhà phố — quán tạp hóa | `assets/buildings/grocery_town.png` | ⬜ |
| Nhà lồng chợ | `assets/buildings/market_hall_town.png` | ⬜ |
| Nhà phố — hạt giống | `assets/buildings/seed_shop_town.png` | ⬜ |
| Nhà phố — phân bón, thuốc nông nghiệp | `assets/buildings/fertilizer_shop_town.png` | ⬜ |
| Nhà phố — đại lý thức ăn chăn nuôi | `assets/buildings/feed_shop_town.png` | ⬜ |
| Nhà phố — thuốc thú y | `assets/buildings/vet_shop_town.png` | ⬜ |
| Chợ gia súc | `assets/buildings/livestock_market_town.png` | ⬜ |
| Chợ thủy sản | `assets/buildings/fish_market_town.png` | ⬜ |
| Nhà phố — cửa hàng quần áo | `assets/buildings/clothes_shop_town.png` | ⬜ |
| Nhà phố — cửa hàng thể thao | `assets/buildings/sports_shop_town.png` | ⬜ |
| Nhà phố — điện nước | `assets/buildings/hardware_shop_town.png` | ⬜ |
| Cửa hàng vật liệu xây dựng (phố) | `assets/buildings/building_supply_town.png` | ⬜ |
| Bưu điện (phố) | `assets/buildings/post_office_town.png` | ⬜ |
| Ngân hàng | `assets/buildings/bank_town.png` | ⬜ |
| Cổng công viên | `assets/buildings/park_gate_town.png` | ⬜ |
| Nhà phố ở (hai tầng, xanh) | `assets/buildings/tube_house_blue.png` | ⬜ |
| Nhà phố ở (ba tầng, vàng) | `assets/buildings/tube_house_yellow.png` | ⬜ |
| Đài phun nước công viên | `assets/props/park_fountain.png` | ⬜ |
| Bồn hoa công viên | `assets/props/park_flowerbed.png` | ⬜ |
| Cột đèn đường | `assets/props/street_lamp.png` | ⬜ |
| Cột điện | `assets/props/power_pole.png` | ⬜ |
| Thùng rác công cộng | `assets/props/trash_bin.png` | ⬜ |
| Vỉa hè lát gạch | `assets/tiles/sidewalk.png` | ⬜ |
| Đường nhựa | `assets/tiles/asphalt.png` | ⬜ |
| Sân xi măng | `assets/tiles/concrete.png` | ⬜ |

### A. Công trình khu làng

### Quán tạp hóa (làng)

- **File:** `assets/buildings/grocery_village.png`  ·  **Kích thước file:** 160 x 160 px  ·  **Trong game:** chân đế 5 x 5 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one building, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 160 x 160 pixels (the picture must look like a 160 x 160 pixel sprite scaled up, every art pixel a clean square). A small village grocery shop in the front room of an old tiled house: wooden shutters folded open, glass jars of candy, bottles of fish sauce and cooking oil, packets of noodles and incense on a low wooden counter, a red signboard with a picture of a jar and a bag. Any signboard shows only a simple picture, never letters or numbers.
```

### Cửa hàng phân bón (làng)

- **File:** `assets/buildings/fertilizer_shop_village.png`  ·  **Kích thước file:** 160 x 160 px  ·  **Trong game:** chân đế 5 x 5 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one building, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 160 x 160 pixels (the picture must look like a 160 x 160 pixel sprite scaled up, every art pixel a clean square). A small village fertilizer shop: a low tiled house with an open front, stacked white woven plastic sacks of fertilizer, a few sacks of dark manure, a hand scale on the floor, a green signboard with a picture of a sack and a sprout. Any signboard shows only a simple picture, never letters or numbers.
```

### Đại lý thức ăn chăn nuôi (làng)

- **File:** `assets/buildings/feed_shop_village.png`  ·  **Kích thước file:** 160 x 160 px  ·  **Trong game:** chân đế 5 x 5 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one building, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 160 x 160 pixels (the picture must look like a 160 x 160 pixel sprite scaled up, every art pixel a clean square). A small village animal feed shop: a tiled house with an open front, piles of printed feed sacks and bran sacks, a wooden bin of rice bran, a bamboo chicken basket by the door, a yellow signboard with a picture of a pig and a chicken. Any signboard shows only a simple picture, never letters or numbers.
```

### Cửa hàng thuốc thú y (làng)

- **File:** `assets/buildings/vet_shop_village.png`  ·  **Kích thước file:** 160 x 160 px  ·  **Trong game:** chân đế 5 x 5 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one building, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 160 x 160 pixels (the picture must look like a 160 x 160 pixel sprite scaled up, every art pixel a clean square). A tiny village veterinary medicine shop: a narrow tiled house with a glass cabinet of small medicine bottles and syringes, a wooden counter, a white signboard with a picture of a cow and a green cross. Any signboard shows only a simple picture, never letters or numbers.
```

### Tiệm may / quần áo (làng)

- **File:** `assets/buildings/clothes_shop_village.png`  ·  **Kích thước file:** 160 x 160 px  ·  **Trong game:** chân đế 5 x 5 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one building, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 160 x 160 pixels (the picture must look like a 160 x 160 pixel sprite scaled up, every art pixel a clean square). A small village tailor and clothes shop: a tiled house with an open front, an old pedal sewing machine, bolts of cloth on shelves, áo bà ba shirts and conical hats hanging on a bamboo pole, a pink signboard with a picture of a shirt. Any signboard shows only a simple picture, never letters or numbers.
```

### Cửa hàng điện nước (làng)

- **File:** `assets/buildings/hardware_shop_village.png`  ·  **Kích thước file:** 160 x 160 px  ·  **Trong game:** chân đế 5 x 5 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one building, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 160 x 160 pixels (the picture must look like a 160 x 160 pixel sprite scaled up, every art pixel a clean square). A small village electrical and plumbing shop: a tiled house with an open front, coils of wire, plastic water pipes leaning by the door, light bulbs, buckets and a hand water pump on display, a blue signboard with a picture of a light bulb and a water drop. Any signboard shows only a simple picture, never letters or numbers.
```

### Cửa hàng vật liệu xây dựng (làng)

- **File:** `assets/buildings/building_supply_village.png`  ·  **Kích thước file:** 224 x 160 px  ·  **Trong game:** chân đế 7 x 5 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one building, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 224 x 160 pixels (the picture must look like a 224 x 160 pixel sprite scaled up, every art pixel a clean square). A village building materials yard: a simple tiled shed beside an open yard with stacks of red bricks, piles of sand and gravel, cement bags under a tarpaulin, bundles of bamboo and roof tiles, a grey signboard with a picture of a brick wall. Any signboard shows only a simple picture, never letters or numbers.
```

### Bưu điện văn hóa xã

- **File:** `assets/buildings/post_office_village.png`  ·  **Kích thước file:** 192 x 160 px  ·  **Trong game:** chân đế 6 x 5 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one building, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 192 x 160 pixels (the picture must look like a 192 x 160 pixel sprite scaled up, every art pixel a clean square). A small commune post office and reading room of around 2000: a modest one-storey building with yellow lime-washed walls and a red tiled roof, a green-framed door, a yellow letter box on a post outside, a public telephone booth beside it, a signboard with a picture of an envelope. Any signboard shows only a simple picture, never letters or numbers.
```

### Nhà văn hóa thôn

- **File:** `assets/buildings/culture_house_village.png`  ·  **Kích thước file:** 224 x 192 px  ·  **Trong game:** chân đế 7 x 6 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one building, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 224 x 192 pixels (the picture must look like a 224 x 192 pixel sprite scaled up, every art pixel a clean square). A village cultural house: a plain one-storey hall with a red tiled roof, yellow walls, wide wooden double doors, a raised front porch with columns, a few long wooden benches visible inside, a small flower bed in front.
```

### Trạm y tế xã

- **File:** `assets/buildings/clinic_village.png`  ·  **Kích thước file:** 224 x 160 px  ·  **Trong game:** chân đế 7 x 5 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one building, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 224 x 160 pixels (the picture must look like a 224 x 160 pixel sprite scaled up, every art pixel a clean square). A commune health station: a long one-storey building with white walls, a red tiled roof, green window shutters, a porch with a wooden bench for waiting patients, a big red cross painted on a white sign over the door. Any signboard shows only a simple picture, never letters or numbers.
```

### B. Công trình khu phố

### Nhà phố — quán tạp hóa

- **File:** `assets/buildings/grocery_town.png`  ·  **Kích thước file:** 128 x 192 px  ·  **Trong game:** chân đế 4 x 5 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one building, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 128 x 192 pixels (the picture must look like a 128 x 192 pixel sprite scaled up, every art pixel a clean square). Set in a small provincial town of central Vietnam around the year 2000 (not the village): A narrow two-storey tube house shop: ground floor a busy grocery with shelves of goods, crates of soft drinks and a glass counter, a small balcony with potted plants upstairs, a signboard with a picture of a basket of goods. Any signboard shows only a simple picture, never letters or numbers.
```

### Nhà lồng chợ

- **File:** `assets/buildings/market_hall_town.png`  ·  **Kích thước file:** 320 x 224 px  ·  **Trong game:** chân đế 10 x 7 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one building, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 320 x 224 pixels (the picture must look like a 320 x 224 pixel sprite scaled up, every art pixel a clean square). Set in a small provincial town of central Vietnam around the year 2000 (not the village): A provincial covered market hall: a long building with a high corrugated metal roof on concrete pillars, open sides showing rows of stalls with vegetables, fruit, meat and baskets, a wide arched front entrance.
```

### Nhà phố — hạt giống

- **File:** `assets/buildings/seed_shop_town.png`  ·  **Kích thước file:** 128 x 192 px  ·  **Trong game:** chân đế 4 x 5 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one building, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 128 x 192 pixels (the picture must look like a 128 x 192 pixel sprite scaled up, every art pixel a clean square). Set in a small provincial town of central Vietnam around the year 2000 (not the village): A narrow two-storey tube house shop selling seeds: ground floor with open steel shutters, rows of seed packets on a board, sacks of rice seed and seedlings in trays on the pavement, a signboard with a picture of a sprouting seed. Any signboard shows only a simple picture, never letters or numbers.
```

### Nhà phố — phân bón, thuốc nông nghiệp

- **File:** `assets/buildings/fertilizer_shop_town.png`  ·  **Kích thước file:** 128 x 192 px  ·  **Trong game:** chân đế 4 x 5 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one building, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 128 x 192 pixels (the picture must look like a 128 x 192 pixel sprite scaled up, every art pixel a clean square). Set in a small provincial town of central Vietnam around the year 2000 (not the village): A narrow two-storey tube house shop selling fertilizer and farm chemicals: stacks of white woven fertilizer sacks at the front, sprayer tanks and bottles on shelves, a signboard with a picture of a sack and a leaf. Any signboard shows only a simple picture, never letters or numbers.
```

### Nhà phố — đại lý thức ăn chăn nuôi

- **File:** `assets/buildings/feed_shop_town.png`  ·  **Kích thước file:** 160 x 192 px  ·  **Trong game:** chân đế 5 x 5 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one building, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 160 x 192 pixels (the picture must look like a 160 x 192 pixel sprite scaled up, every art pixel a clean square). Set in a small provincial town of central Vietnam around the year 2000 (not the village): A wide two-storey tube house animal feed dealer: printed feed sacks piled high at the front, a small three-wheeled delivery cart, a signboard with a picture of a pig and a chicken. Any signboard shows only a simple picture, never letters or numbers.
```

### Nhà phố — thuốc thú y

- **File:** `assets/buildings/vet_shop_town.png`  ·  **Kích thước file:** 128 x 192 px  ·  **Trong game:** chân đế 4 x 5 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one building, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 128 x 192 pixels (the picture must look like a 128 x 192 pixel sprite scaled up, every art pixel a clean square). Set in a small provincial town of central Vietnam around the year 2000 (not the village): A narrow two-storey tube house veterinary pharmacy: glass cabinets of medicine bottles, a clean tiled floor, a signboard with a picture of a cow and a green cross. Any signboard shows only a simple picture, never letters or numbers.
```

### Chợ gia súc

- **File:** `assets/buildings/livestock_market_town.png`  ·  **Kích thước file:** 320 x 224 px  ·  **Trong game:** chân đế 10 x 7 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one building, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 320 x 224 pixels (the picture must look like a 320 x 224 pixel sprite scaled up, every art pixel a clean square). Set in a small provincial town of central Vietnam around the year 2000 (not the village): An open livestock market yard at the edge of town: a dirt yard with wooden hitching posts and a few buffalo, cows and pigs in bamboo pens, two simple sheds with tin roofs, a big hanging scale, straw on the ground.
```

### Chợ thủy sản

- **File:** `assets/buildings/fish_market_town.png`  ·  **Kích thước file:** 256 x 192 px  ·  **Trong game:** chân đế 8 x 6 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one building, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 256 x 192 pixels (the picture must look like a 256 x 192 pixel sprite scaled up, every art pixel a clean square). Set in a small provincial town of central Vietnam around the year 2000 (not the village): A fish market shed: a long open building with a tin roof on pillars, concrete counters with fish, shrimp and crabs on ice in plastic baskets, blue water tanks, wet floor, wooden boxes stacked at the side.
```

### Nhà phố — cửa hàng quần áo

- **File:** `assets/buildings/clothes_shop_town.png`  ·  **Kích thước file:** 128 x 192 px  ·  **Trong game:** chân đế 4 x 5 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one building, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 128 x 192 pixels (the picture must look like a 128 x 192 pixel sprite scaled up, every art pixel a clean square). Set in a small provincial town of central Vietnam around the year 2000 (not the village): A narrow two-storey tube house clothes shop: shirts, áo dài and trousers hanging on racks at the open front, a mannequin, folded clothes on a glass counter, a signboard with a picture of a shirt. Any signboard shows only a simple picture, never letters or numbers.
```

### Nhà phố — cửa hàng thể thao

- **File:** `assets/buildings/sports_shop_town.png`  ·  **Kích thước file:** 128 x 192 px  ·  **Trong game:** chân đế 4 x 5 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one building, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 128 x 192 pixels (the picture must look like a 128 x 192 pixel sprite scaled up, every art pixel a clean square). Set in a small provincial town of central Vietnam around the year 2000 (not the village): A narrow two-storey tube house sports shop: footballs in a net bag, badminton rackets and shuttlecocks, a shuttlecock-kicking feather toy, sports shoes on shelves, a signboard with a picture of a football. Any signboard shows only a simple picture, never letters or numbers.
```

### Nhà phố — điện nước

- **File:** `assets/buildings/hardware_shop_town.png`  ·  **Kích thước file:** 128 x 192 px  ·  **Trong game:** chân đế 4 x 5 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one building, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 128 x 192 pixels (the picture must look like a 128 x 192 pixel sprite scaled up, every art pixel a clean square). Set in a small provincial town of central Vietnam around the year 2000 (not the village): A narrow two-storey tube house electrical and plumbing shop: rolls of electric wire, plastic pipes, electric fans and light bulbs on display at the open front, a signboard with a picture of a light bulb and a water drop. Any signboard shows only a simple picture, never letters or numbers.
```

### Cửa hàng vật liệu xây dựng (phố)

- **File:** `assets/buildings/building_supply_town.png`  ·  **Kích thước file:** 256 x 192 px  ·  **Trong game:** chân đế 8 x 6 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one building, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 256 x 192 pixels (the picture must look like a 256 x 192 pixel sprite scaled up, every art pixel a clean square). Set in a small provincial town of central Vietnam around the year 2000 (not the village): A town building materials store: a two-storey shop house beside a fenced yard with stacks of bricks, cement bags, steel rods, ceramic tiles and sand piles, a small truck parked in the yard, a signboard with a picture of a brick wall. Any signboard shows only a simple picture, never letters or numbers.
```

### Bưu điện (phố)

- **File:** `assets/buildings/post_office_town.png`  ·  **Kích thước file:** 256 x 224 px  ·  **Trong game:** chân đế 8 x 7 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one building, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 256 x 224 pixels (the picture must look like a 256 x 224 pixel sprite scaled up, every art pixel a clean square). Set in a small provincial town of central Vietnam around the year 2000 (not the village): A provincial town post office: a two-storey building with pale yellow walls, tall green-shuttered windows, a wide entrance with steps, yellow letter boxes and two telephone booths outside, a signboard with a picture of an envelope. Any signboard shows only a simple picture, never letters or numbers.
```

### Ngân hàng

- **File:** `assets/buildings/bank_town.png`  ·  **Kích thước file:** 224 x 224 px  ·  **Trong game:** chân đế 7 x 7 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one building, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 224 x 224 pixels (the picture must look like a 224 x 224 pixel sprite scaled up, every art pixel a clean square). Set in a small provincial town of central Vietnam around the year 2000 (not the village): A small provincial bank branch: a solid two-storey building with cream walls, a tiled front, tinted glass doors behind a metal security gate, barred windows, a signboard with a picture of a gold coin. Any signboard shows only a simple picture, never letters or numbers.
```

### Cổng công viên

- **File:** `assets/buildings/park_gate_town.png`  ·  **Kích thước file:** 192 x 128 px  ·  **Trong game:** chân đế 6 x 2 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one building, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 192 x 128 pixels (the picture must look like a 192 x 128 pixel sprite scaled up, every art pixel a clean square). Set in a small provincial town of central Vietnam around the year 2000 (not the village): A town park entrance gate: two low brick pillars with a curved wrought-iron arch between them, small lamps on the pillars, a low fence going off to each side.
```

### C. Nhà ở trong phố (nhà nền, không vào được)

### Nhà phố ở (hai tầng, xanh)

- **File:** `assets/buildings/tube_house_blue.png`  ·  **Kích thước file:** 128 x 192 px  ·  **Trong game:** chân đế 4 x 5 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one building, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 128 x 192 pixels (the picture must look like a 128 x 192 pixel sprite scaled up, every art pixel a clean square). Set in a small provincial town of central Vietnam around the year 2000 (not the village): A narrow two-storey family tube house: pale blue walls, a steel folding door on the ground floor with a motorbike parked inside, a small balcony with a clothes line and potted plants, a flat roof with a water tank.
```

### Nhà phố ở (ba tầng, vàng)

- **File:** `assets/buildings/tube_house_yellow.png`  ·  **Kích thước file:** 128 x 224 px  ·  **Trong game:** chân đế 4 x 5 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one building, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 128 x 224 pixels (the picture must look like a 128 x 224 pixel sprite scaled up, every art pixel a clean square). Set in a small provincial town of central Vietnam around the year 2000 (not the village): A narrow three-storey family tube house: yellow walls, a wooden front door, small balconies with iron railings and bougainvillea, a flat roof with a water tank and a TV antenna.
```

### D. Đồ trang trí phố và công viên

### Đài phun nước công viên

- **File:** `assets/props/park_fountain.png`  ·  **Kích thước file:** 96 x 96 px  ·  **Trong game:** 3 x 3 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one object, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 96 x 96 pixels (the picture must look like a 96 x 96 pixel sprite scaled up, every art pixel a clean square). Set in a small provincial town of central Vietnam around the year 2000 (not the village): A round stone fountain basin with a small spout in the middle and blue water, a little wet stone rim.
```

### Bồn hoa công viên

- **File:** `assets/props/park_flowerbed.png`  ·  **Kích thước file:** 64 x 64 px  ·  **Trong game:** 2 x 2 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one object, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 64 x 64 pixels (the picture must look like a 64 x 64 pixel sprite scaled up, every art pixel a clean square). Set in a small provincial town of central Vietnam around the year 2000 (not the village): A round brick flower bed full of red, yellow and pink flowers with green leaves.
```

### Cột đèn đường

- **File:** `assets/props/street_lamp.png`  ·  **Kích thước file:** 32 x 96 px  ·  **Trong game:** 1 x 1 ô (cao 3 ô)
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one object, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 96 pixels (the picture must look like a 32 x 96 pixel sprite scaled up, every art pixel a clean square). Set in a small provincial town of central Vietnam around the year 2000 (not the village): A tall grey concrete street lamp post with a single curved arm and a lamp head.
```

### Cột điện

- **File:** `assets/props/power_pole.png`  ·  **Kích thước file:** 32 x 128 px  ·  **Trong game:** 1 x 1 ô (cao 4 ô)
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one object, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 128 pixels (the picture must look like a 32 x 128 pixel sprite scaled up, every art pixel a clean square). Set in a small provincial town of central Vietnam around the year 2000 (not the village): A square concrete electricity pole with a crossbar, a few insulators and sagging black wires cut off at the edges.
```

### Thùng rác công cộng

- **File:** `assets/props/trash_bin.png`  ·  **Kích thước file:** 32 x 32 px  ·  **Trong game:** 1 x 1 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw exactly one object, centered and fully visible, on a plain pure white (#FFFFFF) background with nothing else in the image: no ground, no scenery, only a small soft oval shadow right under it. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). Set in a small provincial town of central Vietnam around the year 2000 (not the village): A small green public trash bin on a short post.
```

### E. Mặt đất phố (tile 32 x 32 px, ghép liền)

### Vỉa hè lát gạch

- **File:** `assets/tiles/sidewalk.png`  ·  **Kích thước file:** 32 x 32 px  ·  **Trong game:** 1 x 1 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw a seamless, tileable square ground texture that fills the whole image edge to edge, with no border, no frame, no objects and no perspective, seen straight from above, so it repeats in every direction without visible seams. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). Red and grey square concrete sidewalk tiles in a neat grid, a little worn and dusty.
```

### Đường nhựa

- **File:** `assets/tiles/asphalt.png`  ·  **Kích thước file:** 32 x 32 px  ·  **Trong game:** 1 x 1 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw a seamless, tileable square ground texture that fills the whole image edge to edge, with no border, no frame, no objects and no perspective, seen straight from above, so it repeats in every direction without visible seams. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). Dark grey worn asphalt road surface with small cracks and pebbles.
```

### Sân xi măng

- **File:** `assets/tiles/concrete.png`  ·  **Kích thước file:** 32 x 32 px  ·  **Trong game:** 1 x 1 ô
```
Original pixel art game asset for a cozy farming game set in a humble Vietnamese countryside village of the old days. Match the art style of the attached reference image (assets/reference.jpg): a high top-down three-quarter view looking down at about 45 degrees, like an illustrated pixel-art town map, so roofs and tops are clearly visible and fronts are seen below them; bright, saturated, cheerful colours (lush greens, turquoise water, warm terracotta roof tiles, sandy orange earth, grey cobblestone, golden rice and straw); a thin dark outline around every shape with soft cel shading and a light top-left highlight; rich small details at a small scale (planks, tiles, leaves, baskets) but readable; clean square pixels, no anti-aliasing, no blur, no photo texture. No text, letters, signs with writing, logos or watermark. Original design: learn only the look of the reference, do not copy its layout or any existing game. Draw a seamless, tileable square ground texture that fills the whole image edge to edge, with no border, no frame, no objects and no perspective, seen straight from above, so it repeats in every direction without visible seams. Pixel grid: 32 x 32 pixels (the picture must look like a 32 x 32 pixel sprite scaled up, every art pixel a clean square). Plain light grey cement ground with faint trowel marks and a few stains.
```
