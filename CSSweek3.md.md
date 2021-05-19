```html
selector {property:value; property:value};
1. 
#名稱{};
<p id="名稱">段落</p>
==>有名稱標記的段落套用(★同個id,最好只使用一次★)

2.
.名稱{};
<h1 class="名稱">標題</p>
<p class="名稱">段落</p>
==>有名稱標記的段落套用

3.
*{};
==>將所有版面套用

4.
p#名稱{};
<p id="名稱">段落</p>
==>含有p及名稱才可套用(★同個id,最好只使用一次★)

5.
p.名稱{};
<h1 class="名稱">標題</p>
==>不會套用
<p class="名稱">段落</p>
==>含有p及名稱才可套用

6.
<p class="名稱 名稱">段落</p>
==>套用兩個class

7. /*註解*/ ==>CSS註解

8. n {opacity:n; (0<=n<=1)} ==>透明程度

9. n {background-image:url("照片")} ==>將背景設為照片

10. n {background-repeat:repeat-x;} ==>僅在水平重複

11. n {background-repeat:no-repeat;} ==>不要重複

12. n {background-position: 位置} ==>將背景圖片放在指定位置(位置:center/right/left)

13. n {border-style:樣式;} ==>改變邊線樣式

14. n {border-width:nxp;} ==>改變邊線粗細

15. n {border-width:nxp nxp;} ==>改變邊線粗細(前面改變上下，後面改變前後)

16.
n {
  border-top-style: 樣式;
  border-right-style: 樣式;
  border-bottom-style: 樣式;
  border-left-style: 樣式;
}
==>改變四邊邊線

17. n {border: npx 樣式 顏色;} ==>一次宣告全部

18. n {border: 數字px 線的種類 顏色/#色碼;}  ==>將所有n標記的字加邊框

19. table {border-collapse: collapse;}  ==>將上下表格框線合併

20. n :nth-child(偶數/奇數) {background-color: 顏色/色碼;}  ==>將所有n標記的偶數/奇數行改變顏色(even/odd)

21.
n {
 margin-top: npx;
 margin-bottom: npx;
 margin-right: npx;
 margin-left: npx;
}
==>改變四邊空白寬度

22.
n {
padding-top: npx;
padding-right: npx;
padding-bottom: npx;
padding-left: npx;
}
==>改變四邊的空白寬度

23. n {padding/margin: 數字px;}  ==>在物件外面/邊框外面加空白

24.
n {
height: npx;
width: npx;
}
==>固定高度及寬度

25. n {outline-style:樣式;} ==>改變外框的樣式

26. n {color:顏色/色碼;} ==>改變標記n字的顏色

27. n {text-align:位置;} ==>改變標記n字的位置 (位置:center/left/right)

28.
n {
direction:rtl;
unicode-bidi:bidi-override;
}
==>將字倒過來

29.img {vertical-align:位置;} ==>改變照片在字中間的位置 (位置:top/middle/bottom)

30.
n {
text-decoration:none;
}
==>將字的底線取消

31.
n {
text-decoration:位置;
}
==>將字的底線放在指定位置 (位置:overline/line-through/underline)

32.
n {
text-transform:uppercase/lowercase/capitalize;
}
==>將所有字轉成大寫/轉成小寫/第一個字改成大寫

33.
n {
text-indent:npx;
}
==>將開頭留白

34.
n {
letter-spacing:npx;
}
==>調整字跟字間的大小

35.
n {
line-height: n;
}
==>調整字的間距

36. n {font-family: 字型;}  ==>將所有n標記改變字形

37. n {font-size: xxx%;}  ==>將所有n標記的字放大縮小

38. n {text-shadow: n1px n2px} ==>將字加入陰影 (n1:x移動 n2:y移動)

39. n {text-shadow: n1px n2px 顏色} ==>將字加入顏色陰影 (n1:x移動 n2:y移動)

40. n {text-shadow: n1px n2px n3px 顏色} ==>將字加入顏色陰影 (n1:x移動 n2:y移動 n3:霧化)
```