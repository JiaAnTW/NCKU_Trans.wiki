# 通用心得

## 取得所有通用心得
```
/api/get/study
```
**Response**
心得排序是依照建立時間從最新到最舊

|Name       | Type  | Description|
|-----------|-------|------------|
| data      | Array | 所有通用心得資料 |
| id        | Integer | 通用心得的 uuid |
| title     | String | 心得標題 |
| content   | String | 心得內文 |
| timestamp | UNIX time | 心得建立時間 |
| category  | Array | 此心得所有分類項目 |
| > > > id        | Integer | 項目的 uuid |
| > name      | String | 分類項目名稱 |
| statistic | Array | 此心得所有統計數據資料 |
| > id        | Integer | 統計數據的 uuid |
| > name      | String | 統計數據名稱 |
| > value     | String | 統計數據數值 |

