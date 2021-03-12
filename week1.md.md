# 第一週筆記

## Github
### 抓下
```
1. pwd  ==>查看所在資料夾

2. git clone 網址  ==>將檔案抓下
```
### 推回
```
1. pwd  ==>查看所在資料夾

2. cd 回推資料夾名稱/  ==>切換資料夾

3. git add -A  ==>將所有檔案加入儲存庫

4. git commit -m "內容"

5. git push origin main
```
<hr/>

## HTML基本用法
```html
1. <h數字> word </h數字>  ==>標題

     數字範圍為: 1~6(大~小)

2. <p> word </p>  ==>段落

3. <br/>  ==>強制換行

4. <a href="網址">名稱</a>  ==>超連結
```
<hr/>

## Wiki
```
1. #  ==>h1，##  ==>h2 (以此類推)

2. * [名稱](網址)

3. ‵‵‵  ==>顯示原始碼
```
<hr/>

## 超連結
```html
<!DOCTYPE html>
<html>
<body>

<h2>HTML Links</h2>
<p>HTML links are defined with the a tag:</p>

<a href="https://www.w3schools.com">This is a link</a>

</body>
</html>
```
<hr/>

## Markdown
* [維基百科](markdown1.md)

```md
# 一级標題

## 二级標題

段落以空白行分隔。

行末兩個空格  産生斷行。

文本屬性：_斜體_、
**粗體**、`等寬字型Monospace`。

水平線：

---

列表：

  * 張三
  * 李四
  * 王二

編號列表：

  1. 不論
  2. 三七
  3. 二十一

[連結](http://example.com)

![圖](Icon-pictures.png "icon")

> Markdown使用電郵用字元「>」來引用。

行間<abbr title="Hypertext Markup Language">HTML</abbr>亦受支援。
```