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
```