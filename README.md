# UbikeStationList
iOS Swift Project (MVVM + Combine)

專案目標：取得並展示台北市所有 YouBike 2.0 站點即時資訊。

### 專案亮點
- **架構設計**：採用 MVVM 模式，透過 Combine framework 處理異步數據流與 UI 綁定。
- **核心功能**：
  - 獲取 YouBike 2.0 即時 API 數據。
  - 支援依行政區 (sarea) 分類顯示。
  - 支援站點名稱 (sna) 模糊搜尋功能。

| 站點列表 | 搜尋區域 |
| :---: | :---: |
| ![站點列表](https://raw.github.com/PersonZhang01/UbikeStationList/main/Screenshot/StationList.png) | ![搜尋區域](https://raw.github.com/PersonZhang01/UbikeStationList/main/Screenshot/SearchArea.png) |

---
*   [Request](#request)
*   [Response](#response)

<h2 id="request">Request</h2>

*   method: Get
*   url: https://tcgbusfs.blob.core.windows.net/dotapp/youbike/v2/youbike_immediate.json

<h2 id="response">Response</h2>

```json
[
    {
        "sno": String, //站點編號
        "sna": String, //站點名稱
        "tot": Int, //站點總停車格數
        "sbi": Int, //目前車輛數
        "sarea": String, //行政區 ex.大安區、中山區
        "mday": String, //微笑單車各場站來源資料更新時間
        "lat": Double, //緯度
        "lng": Double, //經度
        "ar": String, //地址
        "sareaen": String, //英文行政區 ex.大安區、中山區
        "snaen": String, //英文站點名稱
        "aren": String, //英文地址
        "bemp": Int, //空位數量
        "act": String, //站點目前是否禁用 ex."0"禁用中, "1"啟用中
        "srcUpdateTime": String, //微笑單車系統發布資料更新的時間
        "updateTime": String, //北市府交通局數據平台經過處理後將資料存入DB的時間
        "infoTime": String, //微笑單車各場站來源資料更新的時間
        "infoDate": String //微笑單車各場站來源資料更新的時間
    }
]
```