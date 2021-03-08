## HTML基本用法
```html
1. <h數字> word </h數字>  ==>標題
     數字範圍為: 1~6(大~小)
2. <p> word </p>  ==>段落
3. <br/>  ==>強制換行
4. &nbsp;  ==>加空白
5. <hr/>  ==>水平線
6. <pre>內文</pre>  ==>不格式化內文，意旨內文長怎樣，呈現就會是怎樣
7. <div>內文</div>  ==>加入邊框(會換行)
8. <span>內文</span>  ==>加入邊框(不會換行)
```
<hr/>

## HTML Forms
* [HTML Forms](https://github.com/yucing/wp109b/wiki/forms.md)
<hr/>

## HTML Input Type
* [Input Type](https://github.com/yucing/wp109b/wiki/InputType.md)
<hr/>

## HTML CSS
```html
<head>
  <style>

    1. n {background-color: 顏色/#色碼;}  ==>將所有n標記的背景改變顏色
    2. n {color: 顏色/#色碼;}  ==>將所有n標記的字改變顏色
    3. <link rel="名稱" href="網址">  ==>將設定在外面的檔案拉進來
    4. n {font-family: 字型;}  ==>將所有n標記改變字形
    5. n {font-size: xxx%;}  ==>將所有n標記的字放大縮小
    6. n {border: 數字px 線的種類 顏色/#色碼;}  ==>將所有n標記的字將邊框 
    7. n {padding/margin: 數字px;}  ==>在物件外面/邊框外面加空白
    8. table {border-collapse: collapse;}  ==>將上下表格框線合併
    9. n {text-align: 位置;}  ==>將所有n標記的物件靠左/靠右/置中(left/right/center)
    10. n :nth-child(偶數/奇數) {background-color: 顏色/色碼;}  ==>將所有n標記的偶數/奇數行改變顏色(even/odd)

  </style>
</head>
```
<hr/>

## List
```html
1. <ul>
      <li>內文<li>
           。
           。
           。
   </ul>  ==>無順序的列表(* * * ...etc)
2. <ol>
      <li>內文<li>
      <li>內文<li>
           。
           。
           。
   </ol>  ==>有順序的列表(1. 2. 3....etc)
```
<hr/>

## Table
```html
1. <table>內文</table>  ==>表格
2. <tr>內文</tr>  ==>一列
3. <th>內文</th>  ==>表格標題
4. <td>內文</td>  ==>表格內文
```
<hr/>

## Quatation
```html
1. <blockquote cite="網址">內文</blockquote>  ==>引文
2. <q>內文</q>  ==>加入雙引號，EX:<q>Hello!</q>，將呈現"Hello!"
3. <abbr title="英文全名">縮寫</abbr>  ==>縮寫(字下面會有底線表示)
4. <address>地址</address>  ==>顯示地址
5. <cite>內文</cite>  ==>引用
6. <bdo dir="rtl">內文</bdo>  ==>將內文倒過來印出
7. <!-- 內文 -->  ==>新增註解(不會顯示出來)
```
<hr/>

## Formatting
```html
1. <b>內文</b>  ==>加粗體
2. <strong>內文</strong>  ==>(粗體)強調內文
3. <i>內文</i>  ==>斜體
4. <em>內文</em>  ==>(斜體)強調內文
5. <mark>內文</mark>  ==>標記內文
6. <small>內文</small>  ==>將內文變小
7. <del>內文</del>  ==>將內文加刪除線
8. <ins>內文</ins>  ==>插入內文
9. <sub>內文</sub>  ==>將內文改為下標
10. <sup>內文</sup>  ==>將內文改為上標
```
<hr/>

## Hyperlink
```html
1. <a href="網址">名稱</a>  ==>超連結
2. <a href="網址" target="_開啟方式">名稱</a>  ==>選擇如何開啟網址
    (self 將原畫面換掉/blank 開啟新分頁/parent 副視窗/top 最頂層視窗)
```
<hr/>

## Image
```html
1. <img src="照片名稱.jpg" width="寬" height="長">  ==>放上圖片(指定圖片高度)
2. <img src="照片名稱.jpg" alt="名稱" style="width:數字px;height:數字px;">  ==>放上圖片(指定圖片高度) ★如要指定高度，較推薦使用這個★
3. <img src="照片名稱.jpg">  ==>放上圖片(放上原圖)
4. <img src="照片名稱.jpg" alt="字" width="寬" height="長">  ==>照片跑不出來，會顯示alt""中的字
5. <a href="網址">
   <img src="照片名稱.gif" alt="名稱" style="width:數字px;height:數字px;">
   </a>  ==>在圖片插入超連結
6. <map name="名稱">
   <area shape="形狀" coords="範圍(初)範圍(末)" alt="名稱" href="網址">
   </map>  ==>在圖片的特定範圍插入超連結
     (形狀:rect 方形/circle 圓形/poly 不規則)
```
<hr/>

## Hint
```html
1. <h數字 title="提示">標題</h數字>  ==>游標移到標題時，會顯示提示
2. <p title="提示">段落</p>  ==>將游標移到段落時，會顯示提示
```
<hr/>

## Color
```html
1. <p style="color:顏色;">字</p>  ==>將字的顏色改變
2. <p style="color:#色碼;">字</p>  ==>將字的顏色改變
3. <body style="background-color:顏色;">  ==>改變背景顏色
4. <h數字 style="background-color:顏色;">標題</h數字>  ==>將標題背景改變顏色
5. <p style="background-color:顏色;">段落</p>  ==>將段落背景改變顏色
```

### Color色碼
```
1. #xxxxxx
2. rgb(x,x,x)
3. hsl(x,x%,x%)
4. rgba(x,x,x,x)
5. hsla(x,x%,x%,x)
```
<hr/>

## Size
```html
1. <h1 style="font-size:數字px;">標題</h1>  ==>改變字的大小
2. <h數字 style="font-size:xxx%;">標題</h數字>  ==>將標題放大x倍，Ex:300% -> 3倍
3. <p style="font-size:xxx%;">段落</p>  ==>將段落放大x倍
```
<hr/>

## Font
```html
1. <h1 style="font-family:字體;">標題</h1>  ==>將標題改變字體
2. <p style="font-family:字體;">段落</p>  ==>將段落改變字體
```
<hr/>

## Alignment
```html
1. <h數字 style="text-align:位置;">標題</h數字>  ==>將標題靠左/靠右/置中(位置:left/center/right)
2. <p style="text-align:位置;">段落</p>  ==>將段落靠左/靠右/置中(位置:left/center/right)
```
<hr/>

## Border
```html
1. <h數字 style="border: 數字px 線的種類 顏色/色碼;">標題</h數字>  ==>將標題加入邊框(數字為粗細大小)
         (solid 實線/dotted虛線(點)/dashed 虛線(條狀))
2. <h1 style="位置: 數字px;">標題</h1>  ==>在物件外面/邊框外面加空白(位置:padding/margin)
```
![](https://github.com/yucing/wp109b/blob/main/%E7%85%A7%E7%89%87/1.png)