# API Documentation
## 通用心得
#### 目錄
- [/api/get/study](https://github.com/JiaAnTW/NCKU_Trans/wiki/Backend#apigetstudyfromidnumnum-%E5%8F%96%E5%BE%97%E6%89%80%E6%9C%89%E9%80%9A%E7%94%A8%E5%BF%83%E5%BE%97)
- [/api/post/study](https://github.com/JiaAnTW/NCKU_Trans/wiki/Backend#apipoststudy-%E6%96%B0%E5%A2%9E%E9%80%9A%E7%94%A8%E5%BF%83%E5%BE%97)
### /api/get/study?from={id}&num={num} (取得所有通用心得)
- url: `/api/get/study?from={id}&num={num}`
    - from: 從哪個uuid開始，若為空字串，則預設從最新開始
    - num: 要取得的數量
- header: none
- body: none
- Response: 心得排序是依照建立時間從最新到最舊

|Name       | Type  | Description|
|-----------|-------|------------|
| data      | Array | 所有通用心得資料 |
| - id        | Integer | 通用心得的 uuid |
| - title     | String | 心得標題 |
| - content   | String | 心得內文 |
| - timestamp | UNIX time | 心得建立時間 |
| - category  | Array | 此心得所有分類項目 |
| -- id        | Integer | 項目的 uuid |
| -- name      | String | 分類項目名稱 |
| - statistic | Array | 此心得所有統計數據資料 |
| --  id        | Integer | 統計數據的 uuid |
| --  name      | String | 統計數據名稱 |
| --  value     | String | 統計數據數值 |
| - confirm     | String | 審核結果 |

<details>

<summary>範例 :</summary>
<br>
<pre>
"data": [
        {
            "id": 1,
            "title": "心得1",
            "content": "test",
            "timestamp": 1642662371,
            "category": [
                {
                    "id": 3,
                    "name": "出國交換"
                },
                {
                    "id": 2,
                    "name": "QA"
                }
            ],
            "statistic": [
                {
                    "id": 1,
                    "name": "TOEFL",
                    "value": "110"
                },
                {
                    "id": 2,
                    "name": "GPA4.3",
                    "value": "4.2"
                }
            ]
        },
        {
            "id": 2,
            "title": "心得2",
            "content": "test",
            "timestamp": 1642662371,
            "category": [
                {
                    "id": 4,
                    "name": "實習"
                },
                {
                    "id": 2,
                    "name": "QA"
                }
            ],
            "statistic": [
                {
                    "id": 3,
                    "name": "TOEIC",
                    "value": "700"
                },
                {
                    "id": 3,
                    "name": "GPA4.3",
                    "value": "3.7"
                }
            ]
        }
    ]
}
</pre>
</details>

### /api/post/study (新增通用心得)
- url: `/api/post/study`
- header: 
   - Content-Type: application/json
- body: 

|Name       | Type  | Description|
|-----------|-------|------------|
| title     | String | 心得標題 |
| content   | String | 心得內文 |
| category | Array(category)| 此心得所有分類項目 |
| statistic  | Array(statistic) | 此心得所有統計數據資料 |


