# Template Post Form
<details>
<summary>層級關係：</summary>
<pre>
{
  // id ,confirm , pageMap 必須要存在此層級
  id: -1,
  confirm: false,
  pageMap:{
    //此層級為分頁（subPage）並且key需從 1 開始（key >= 1）
    1:{
      //此層級為組合物件層key可從0開始
      0:{
        //此層級為原子物件層下方物件欄見各種物件
        0:{
        }
      },
      .
      .
      .
    },
    2:{},
    .
    .
    .
  }
}
</pre>
</details>

<details>
<summary>物件</summary>
<h2>灰色原子物件與組合物件處於灰色地帶</h2>
<h3>名稱對照表</h3>

| 變數                   | 注解                                 |
|------------------------|--------------------------------------|
| value                  | 值                                   |
| keyName                | 代號                                 |
| type                   | 類型                                 |
| wording                | 標題                                 |
| options                | 選項                                 |
| remark                 | 下方會出現的備註（固定為紅色不可改） |
| color                  | 字體顔色                             |
| align                  | 對齊 e.g.（left,right,center)        |
| size                   | 字體大小                             |
| display                | 是否顯示標簽                         |
| style                  | 輸入樣式（CSS 格式）                 |
| customHandleChange     | 將(state,index,value)傳入此函數處理  |
| customHandleClick      | 將(state,instance)傳入此函數處理     |
| customAnyValueRemark   | type為string此值將取wording的值作為toggleButton有值時的顯示   |
| handleClick            | 按鈕被點擊時的動作同customHandleClick格式一致 |
| selectedStatistic      | 選擇了多少筆資料 |
| alertWord              | 出現在是否有任何已選選項之提示 |
| instance               | 產生物件並且為原子物件 |

<details>
<summary>原子物件</summary>
<h4> 類型(type)務必相對應！否則一律以input(預設值)顯示</h4>
<h4> * 代表可不輸入 ， # 為預設值</h4>
<h4>結構同樣不可變！</h4>

標籤
<pre>
{
  value: '', 
  type: 'label', 
  * color: '', # rgba(0, 0, 0, 0.54)
  * align: '', # center
  * size: '',  # 15px
  * display:'' # flex
}
</pre>

輸入
<pre>
{
  value: "",
  elementAttrs: {
    type: "", // normally is number 
    min: 0, // minimun value
    max: 100, // maximum value
  },
  keyName: "",
  type: "input",
  wording: "",
  * customAnyValueRemark: ()=>{}
}
</pre>

選項按鈕
<pre>
{
  value: '',
  keyName: '',
  type: 'select', 
  wording: '',
  options: [],
  remark: '',
  * customHandleChange:()=>{}
}
</pre>

textArea 輸入
<pre>

{
  value: '',
  keyName: '',
  type: 'textarea',
  wording: '',
  elementAttrs: {
  * style: {
      //css code here
    }
  * customHandleChange:()=>{}
}
</pre>

自定義輸入
<pre>
{
    value: { title: '', value: '' },
    keyName: '',
    type: 'pair_input',
    wording: '',
    subWording: {
      0: '',
      1: '',
    },
    remark: '',
    * customHandleChange:()=>{}
}
</pre>
</details>
<details>
<summary>灰色原子物件</summary>

toggle 按鈕
<pre>
{
  title:"",
  * value: boolean, // 當此值不存在是將會變作普通按鈕，存在即是是否已被點擊
  * customHandleClick: ()=>{}, // 此函式必需存在，如不存在組合物件見
  * instance : {},  // 如此按鈕為生成物件使用需傳入此參數以讓handleClick獲取
  type: 'toggle_button'
}
</pre>

toggleArr 按鈕
<pre>
{
  value: { 
      // key>= 0 組合物件有所不同
    0: {
        title:"",
        * value: boolean, // 當此值不存在是將會變作普通按鈕，存在即是是否已被點擊
        * customHandleClick: ()=>{}, // 此函式必需存在，如不存在組合物件見
        * instance : {}  // 如此按鈕為生成物件使用需傳入此參數以讓handleClick獲取
    },
    .
    .
    .
  type: "toggle_button_group"
}
</pre>
</details>
<details>
<summary>組合物件</summary>
輸入層與toggle按鈕之area綁定（基於toggle_button_group、toggle_button原子物件以及redux-store【action：TOGGLE_STATIS_DATA】組合而成)
<pre>
{
  // 此組合物件不建議加入自定義原子物件(有幾率出錯)，即獨立一區
  selectedStatistic: 0,
  0: {
    //此為toggleArr 按鈕，不同之處為value中起始key必須 >=1
    //當toggleArr中的button無customHandleClick時必須擁有instance 同時默認產生位置為上一層級
  },
  //默認產生位置
  * alertWord: { 不存在則不顯示
      value: '',
      type: 'label',
      color: '',
      align: '',
  },
}
</pre>
</details>
</details>
      