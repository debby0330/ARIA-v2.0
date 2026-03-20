# ARIA v2.0 - 全自動區域受災衝擊評估系統（地形整合版）

## 📋 專案概述

ARIA v2.0 是升級版的災害風險評估系統，整合了 **內政部地政司 20m DEM** 地形資料，從單純的河川距離分析進化為 **複合風險評估**（河川距離 + 地形因素）。

### 🎯 核心功能

- **地形分析**：20m 解析度 DEM 坡度計算與高程分析
- **空間統計**：避難所 500m 緩衝區內的地形統計（Zonal Statistics）
- **複合風險**：結合河川距離、坡度、高程的多維度風險評估
- **視覺化輸出**：DEM 地形圖 + 避難所風險疊加圖表

## 🗂️ 檔案結構

```
hw4/
├── ARIA_v2.ipynb              # 主分析筆記本
├── README.md                  # 專案說明文件
├── .gitignore                 # Git 忽略檔案
├── .env                      # 環境變數設定
├── data/                     # 資料目錄
│   ├── 避難收容處所點位檔案v9 (1).csv
│   ├── riverpoly/            # 水利署河川面 Shapefile
│   ├── 鄉(鎮、市、區)界線1140318/  # 國土測繪中心行政界線
│   ├── 分幅_臺北市20MDEM(2025)/   # 內政部 20m DEM 分幅資料
│   ├── dem_taipei_merged.tif  # 合併後的 DEM GeoTIFF（程式產出）
│   └── terrain_risk_audit.json # 地形風險清單（程式產出）
├── terrain_risk_map.png       # 風險評估地圖（程式產出）
└── risk_analysis_charts.png  # 統計分析圖表（程式產出）
```

## 🚀 快速開始

### 1. 環境設定

安裝必要套件：
```bash
pip install rioxarray rasterstats geopandas python-dotenv matplotlib
```

### 2. 環境變數設定

建立 `.env` 檔案：
```env
SLOPE_THRESHOLD=30
ELEVATION_LOW=50
BUFFER_HIGH=500
TARGET_COUNTY=臺北市
```

### 3. 執行分析

```bash
jupyter notebook ARIA_v2.ipynb
```

依序執行所有 cells，系統將自動：
1. 合併 DEM 分幅資料
2. 載入並處理向量資料
3. 執行地形分析與風險評估
4. 產出視覺化結果與風險清單

## 📊 分析結果

### 風險分級標準

| 風險等級 | 判定條件 |
|---------|----------|
| **極高風險** | 距河川 < 500m **且** 最大坡度 > 30° |
| **高風險** | 距河川 < 500m **或** 最大坡度 > 30° |
| **中風險** | 距河川 < 1000m **且** 平均高程 < 50m |
| **低風險** | 其餘 |

### 產出檔案

- **`terrain_risk_audit.json`**：完整避難所地形風險清單
- **`terrain_risk_map.png`**：DEM 地形與避難所風險疊加地圖
- **`risk_analysis_charts.png`**：高風險避難所統計分析圖表
- **`dem_taipei_merged.tif`**：合併後的 DEM GeoTIFF（供後續重用）

## 🔧 技術架構

### 資料來源

1. **向量資料**
   - 水利署河川面 Shapefile
   - 消防署避難收容所 CSV
   - 國土測繪中心鄉鎮市區界線

2. **網格資料**
   - 內政部地政司 20m DEM（GRD 格式）
   - 坐標系統：EPSG:3826（TWD97/TM2）

### 核心演算法

- **坡度計算**：`numpy.gradient(dem, 20)` - 20m 解析度梯度計算
- **Zonal Statistics**：`rasterstats.zonal_stats()` - 緩衝區地形統計
- **空間分析**：`geopandas.sjoin()` - 空間連接與距離計算

## 🐛 AI 診斷日誌

### 🔍 已解決的技術問題

#### 1. GRD 格式 CRS 缺失問題
**問題**：內政部提供的 DEM 分幅檔案（.grd）沒有嵌入 CRS 資訊，導致 `rioxarray` 載入後 `rio.crs` 為 `None`。

**錯誤訊息**：
```
MissingCRS: CRS not found. Please set the CRS with 'rio.write_crs()'.
```

**解決方案**：
```python
# 手動設定 CRS
dem = dem.rio.write_crs('EPSG:3826')
```

**診斷**：GRD 格式通常不含 CRS metadata，必須根據 .hdr 檔案資訊手動設定。

---

#### 2. Windows 環境 Surrogate 字元問題
**問題**：在 Windows 環境下，DEM metadata 包含 surrogate 字元，導致 JSON 序列化或顯示錯誤。

**錯誤現象**：中文字元顯示為亂碼或拋出編碼錯誤。

**解決方案**：
```python
def clean_attrs(attrs: dict) -> dict:
    """清理 rasterio metadata 中的 surrogate 字元"""
    cleaned = {}
    for k, v in attrs.items():
        if isinstance(v, str):
            v = v.encode('utf-8', errors='replace').decode('utf-8')
        cleaned[k] = v
    return cleaned

# 應用清理
dem.attrs = clean_attrs(dem.attrs)
```

**診斷**：Windows 環境下的中文路徑或 metadata 常見問題，需進行編碼清理。

---

#### 3. 多幅 DEM 鑲嵌合併問題
**問題**：內政部 DEM 為分幅格式，直接對單一分幅分析會造成邊界不連續。

**技術挑戰**：
- GRD 格式的 pixel height 為正值（Y 軸從下往上）
- `rasterio.merge` 要求 pixel height 為負值（從上往下）

**解決方案**：
```python
def flip_raster_to_temp(src_path: Path) -> Path:
    """翻轉 GRD 格式方向以符合 rasterio.merge 要求"""
    with rasterio.open(str(src_path)) as src:
        data = src.read()
        meta = clean_attrs(src.meta.copy())
        t = src.transform
        
        if t.e > 0:  # 需要翻轉
            data = data[:, ::-1, :]  # 垂直翻轉資料
            new_top = t.f + t.e * src.height
            new_transform = affine_mod.Affine(
                t.a, 0, t.c,
                0, -t.e, new_top
            )
            meta.update({
                'driver': 'GTiff',
                'crs': 'EPSG:3826',
                'transform': new_transform,
            })
    
    # 寫入暫存檔並返回路徑
```

**診斷**：不同 GIS 軟體對 Y 軸方向定義不同，需進行坐標轉換。

---

#### 4. Zonal Statistics 返回 NaN 問題
**問題**：部分避難所的 zonal statistics 結果為 NaN，影響風險評估完整性。

**可能原因**：
1. CRS 不一致（向量與柵格坐標系不同）
2. 避難所緩衝區超出 DEM 範圍

**解決方案**：
```python
# 1. 確保 CRS 一致
assert str(dem.rio.crs) == 'EPSG:3826', "DEM CRS 不是 EPSG:3826"

# 2. DEM 裁切時加 1000m 緩衝區
county_buffer_geom = county_boundary.buffer(1000)
dem_clipped = dem.rio.clip([county_buffer_geom.geometry.iloc[0]], 
                         county_buffer_geom.crs)

# 3. 檢查 NaN 統計結果
valid_count = shelters_in_county['mean_elevation'].notna().sum()
nan_count = shelters_in_county['mean_elevation'].isna().sum()
```

**診斷**：邊緣避難所的 500m 緩衝區可能超出原始 DEM 範圍，需預先擴展裁切區域。

---

#### 5. 坡度計算結果不合理問題
**問題**：初始坡度計算結果過高，平均值達數百度。

**原因分析**：`numpy.gradient` 的 `spacing` 參數未正確設定。

**解決方案**：
```python
# 錯誤：忽略 spacing 參數
dy, dx = np.gradient(dem_values)  # 預設 spacing=1

# 正確：設定 20m 解析度
dy, dx = np.gradient(dem_values, 20)  # spacing=20m

# 計算坡度（度）
slope = np.degrees(np.arctan(np.sqrt(dx**2 + dy**2)))
```

**診斷**：gradient spacing 必須對應實際像素解析度，否則坡度會嚴重高估。

---

### 📈 效能優化

#### 記憶體管理
- **問題**：全台 DEM > 500MB，直接載入會耗盡記憶體
- **解決**：先合併並裁切至目標縣市範圍，大幅減少記憶體使用

#### 重複計算避免
- **問題**：DEM 合併耗時，每次執行都重複計算
- **解決**：合併結果存為 `dem_taipei_merged.tif`，後續執行直接讀取

## 📈 分析成果（臺北市案例）

### 基本統計
- **分析避難所**：311 個
- **河川覆蓋**：363 個河川面
- **DEM 解析度**：20m × 20m

### 風險分佈
- **高風險**：126 個 (40.5%)
- **低風險**：89 個 (28.6%)
- **極高風險**：60 個 (19.3%)
- **中風險**：36 個 (11.6%)

### 關鍵發現
1. **地形因素顯著**：19.3% 避難所同時面临河川與坡度雙重威脅
2. **空間聚集性**：高風險避難所多分布於山區與河岸帶
3. **複合風險價值**：純距離分析會低估實際風險，地形整合提供更準確評估

## 🤝 貢獻指南

1. Fork 專案
2. 建立功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交變更 (`git commit -m 'Add some AmazingFeature'`)
4. 推送分支 (`git push origin feature/AmazingFeature`)
5. 開啟 Pull Request

## 📄 授權條款

本專案僅供學術研究使用，資料來源請參考原始機構授權。

## 🙏 致謝

- **內政部地政司**：20m DEM 資料提供
- **水利署**：河川面資料提供
- **消防署**：避難收容所資料提供
- **國土測繪中心**：行政界線資料提供

---

*"The professional disaster engineer doesn't just look at location — they measure environmental intensity. This week, we evolve from 'seeing maps' to 'computing risk.'"*
