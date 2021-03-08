# 第二週筆記
## CSS Box Model
![](https://github.com/yucing/wp109b/blob/main/1.png)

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
    9. n {text-align: 位置;}  ==>將x Model
![](https://github.com/yucing/wp109b/blob/main/1.png)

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

## HTML基本用法
```html
1. <img src="照片名稱.jpg" width="寬" height="長">  ==>放上圖片(指定圖片高度)
2. <img src="照片名稱.jpg">  ==>放上圖片(放上原圖)
3. <img src="照片名稱.jpg" alt="字" width="500" height="600">  ==>照片跑不出來，會顯示alt""中的字
4. <p style="color:顏色;">字</p>  ==>將字的顏色改變
5. <p style="color:#色碼;">字</p>  ==>將字的顏色改變
6. <h數字 title="提示">標題</h數字>  ==>游標移到標題時，會顯示提示
7. <p title="提示">段落</p>  ==>將游標移到段落時，會顯示提示
8. <h1 style="font-size:數字px;">標題</h1>  ==>改變字的大小
9. &nbsp;  ==>加空白
10. <hr/>  ==>水平線
11. <pre>內文</pre>  ==>不格式化內文，意旨內文長怎樣，呈現就會是怎樣
12. <body style="background-color:顏色;">  ==>改變背景顏色
13. <h數字 style="background-color:顏色;">標題</h數字>  ==>將標題背景改變顏色
14. <p style="background-color:顏色;">段落</p>  ==>將段落背景改變顏色
15. <h數字 style="font-family:字體;">標題</h數字>  ==>將標題改變字體
16. <p style="font-family:字體;">段落</p>  ==>將段落改變字體
17. <h數字 style="font-size:xxx%;">標題</h數字>  ==>將標題放大x倍，Ex:300% -> 3倍
18. <p style="font-size:xxx%;">段落</p>  ==>將段落放大x倍
19. <h數字 style="text-align:位置;">標題</h數字>  ==>將標題靠左/靠右/置中(位置:left/center/right)
20. <p style="text-align:位置;">段落</p>  ==>將段落靠左/靠右/置中(位置:left/center/right)
21. <b>內文</b>  ==>加粗體
22. <strong>內文</strong>  ==>(粗體)強調內文
23. <i>內文</i>  ==>斜體
24. <em>內文</em>  ==>(斜體)強調內文
25. <mark>內文</mark>  ==>標記內文
26. <small>內文</small>  ==>將內文變小
27. <del>內文</del>  ==>將內文加刪除線
28. <ins>內文</ins>  ==>插入內文
29. <sub>內文</sub>  ==>將內文改為下標
30. <sup>內文</sup>  ==>將內文改為上標
31. <blockquote cite="網址">內文</blockquote>  ==>引文
32. <q>內文</q>  ==>加入雙引號，EX:<q>Hello!</q>，將呈現"Hello!"
33. <abbr title="英文全名">縮寫</abbr>  ==>縮寫(字下面會有底線表示)
34. <address>地址</address>  ==>顯示地址
35. <cite>內文</cite>  ==>引用
36. <bdo dir="rtl">內文</bdo>  ==>將內文倒過來印出
37. <!-- 內文 -->  ==>新增註解(不會顯示出來)
38. <h數字 style="border: 數字px 線的種類 顏色/色碼;">標題</h數字>  ==>將標題加入邊框(數字為粗細大小)
39. <a href="網址" target="_開啟方式">名稱</a>  ==>選擇如何開啟網址
40. <h1 style="位置: 數字px;">標題</h1>  ==>在物件外面/邊框外面加空白(位置:padding/margin)
41. <img src="照片名稱.jpg" alt="名稱" style="width:數字px;height:數字px;">  ==>放上圖片(指定圖片高度)
42. <a href="網址">
      <img src="照片名稱.gif" alt="名稱" style="width:數字px;height:數字px;">
    </a>  ==>在圖片插入超連結
43. <map name="名稱">
      <area shape="形狀" coords="範圍(初)範圍(末)" alt="名稱" href="網址">
    </map>  ==>在圖片的特定範圍插入超連結
44. <table>內文</table>  ==>表格
45. <tr>內文</tr>  ==>一列
46. <th>內文</th>  ==>表格標題
47. <td>內文</td>  ==>表格內文
```

## Color
```
1. #xxxxxx
    R G B  (紅/綠/藍)
(色碼為十六進位，每兩個一組，範圍為0~9.a~f，Ex:#ff0000.#ffffff.#000000)
Ex:
#ffffff/白
#000000/黑
#ff0000/紅
#00ff00/綠
#0000ff/藍
2. rgb(x,x,x)
       R G B (紅/綠/藍)
(色碼為十進位，範圍為0~255，Ex:rgb(255,10,5))
3. hsl(x,x%,x%)
  (圓半徑,彩度,亮度)
4. rgba(x,x,x,x)
     (紅/綠/藍/透度)
(透度範圍為: 0~1)
5. hsla(x,x%,x%,x)
  (圓半徑,彩度,亮度,透度)
(透度範圍為: 0~1)
```

## Border
```
1. solid  ==>實線
2. dotted  ==>虛線(點)
3. dashed  ==>虛線(條狀)
```
## Hyperlink
```
1. self  ==>將原畫面換掉
2. blank  ==>開啟新分頁
3. parent  ==>副視窗
4. top  ==>最頂層視窗
```

## Shape
```
1. rect  ==>方形
2.circle  ==>圓形
3. poly  ==>不規則
```