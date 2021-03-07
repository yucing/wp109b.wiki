## HTML基本用法
```html
1. <h數字> word </h數字>  ==>標題
     數字範圍為: 1~6(大~小)
2. <p> word </p>  ==>段落
3. <br/>  ==>強制換行
4. &nbsp;  ==>加空白
5. <hr/>  ==>水平線
6. <pre>內文</pre>  ==>不格式化內文，意旨內文長怎樣，呈現就會是怎樣
```

## Formatting
```html
1. <b>內文</b>  ==>加粗體
2. <strong>內文</strong>  ==>強調內文
3. 
```

## Hyperlink
```html
1. <a href="網址">名稱</a>  ==>超連結
```

## Photo
```html
1. <img src="照片名稱.jpg" width="寬" height="長">  ==>放上圖片(指定圖片高度)
2. <img src="照片名稱.jpg">  ==>放上圖片(放上原圖)
3. <img src="照片名稱.jpg" alt="字" width="500" height="600">  ==>照片跑不出來，會顯示alt""中的字
```

## Hint
```html
1. <h數字 title="提示">標題</h數字>  ==>游標移到標題時，會顯示提示
2. <p title="提示">段落</p>  ==>將游標移到段落時，會顯示提示
```

## Color
```html
1. <p style="color:顏色;">字</p>  ==>將字的顏色改變
2. <p style="color:#色碼;">字</p>  ==>將字的顏色改變  (色碼為6位數，每兩個一組，範圍為0~9.a~f，Ex:#ff0000.#ffffff.#000000)
3. <body style="background-color:顏色;">  ==>改變背景顏色
4. <h數字 style="background-color:顏色;">標題</h數字>  ==>將標題背景改變顏色
5. <p style="background-color:顏色;">段落</p>  ==>將段落背景改變顏色
```
## Size
```html
1. <h1 style="font-size:數字px;">標題</h1>  ==>改變字的大小
2. <h數字 style="font-size:xxx%;">標題</h數字>  ==>將標題放大x倍，Ex:300% -> 3倍
3. <p style="font-size:xxx%;">段落</p>  ==>將段落放大x倍
```
## Font
```html
1. <h1 style="font-family:字體;">標題</h1>  ==>將標題改變字體
2. <p style="font-family:字體;">段落</p>  ==>將段落改變字體
```

## Alignment
```html
11. <h數字 style="text-align:位置;">標題</h數字>  ==>將標題靠左/靠右/置中(位置:left/center/right)
12. <p style="text-align:位置;">段落</p>  ==>將段落靠左/靠右/置中(位置:left/center/right)
```