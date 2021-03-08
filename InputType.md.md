## 輸入文字
```html
<form action="/action_page.php">
  <label for="fname">First name:</label><br>
  <input type="text" id="fname" name="fname"><br>
  <label for="lname">Last name:</label><br>
  <input type="text" id="lname" name="lname"><br><br>
  <input type="submit" value="Submit">
</form>
```
![](https://github.com/yucing/wp109b/blob/main/%E7%85%A7%E7%89%87/11.png)
<hr/>

## 輸入密碼
```html
<form action="/action_page.php">
  <label for="username">Username:</label><br>
  <input type="text" id="username" name="username"><br>
  <label for="pwd">Password:</label><br>
  <input type="password" id="pwd" name="pwd"><br><br>
  <input type="submit" value="Submit">
</form>
```
![](https://github.com/yucing/wp109b/blob/main/%E7%85%A7%E7%89%87/12.png)
<hr/>

## 重設
```html
<form action="/action_page.php">
  <label for="fname">First name:</label><br>
  <input type="text" id="fname" name="fname" value="John"><br>
  <label for="lname">Last name:</label><br>
  <input type="text" id="lname" name="lname" value="Doe"><br><br>
  <input type="submit" value="Submit">
  <input type="reset">
</form> 
```
![](https://github.com/yucing/wp109b/blob/main/%E7%85%A7%E7%89%87/13.png)
<hr/>

## 選顏色
```html
<form action="/action_page.php">
  <label for="favcolor">Select your favorite color:</label>
  <input type="color" id="favcolor" name="favcolor" value="#ff0000">
  <input type="submit" value="Submit">
</form>
```
![](https://github.com/yucing/wp109b/blob/main/%E7%85%A7%E7%89%87/14.png)
<hr/>

## 選日期
```html
<form action="/action_page.php">
  <label for="birthday">Birthday:</label>
  <input type="date" id="birthday" name="birthday">
  <input type="submit" value="Submit">
</form>
```
![](https://github.com/yucing/wp109b/blob/main/%E7%85%A7%E7%89%87/15.png)
<hr/>

## 輸入email
```html
<form action="/action_page.php">
  <label for="email">Enter your email:</label>
  <input type="email" id="email" name="email">
  <input type="submit" value="Submit">
</form>
```
![](https://github.com/yucing/wp109b/blob/main/%E7%85%A7%E7%89%87/16.png)
<hr/>

## 上傳檔案
```html
<form action="/action_page.php">
  <label for="myfile">Select a file:</label>
  <input type="file" id="myfile" name="myfile"><br><br>
  <input type="submit" value="Submit">
</form>
```
![](https://github.com/yucing/wp109b/blob/main/%E7%85%A7%E7%89%87/17.png)
<hr/>

## 輸入數字
```html
<form action="/action_page.php">
  <label for="quantity">Quantity (between 1 and 5):</label>
  <input type="number" id="quantity" name="quantity" min="1" max="5">
  <input type="submit" value="Submit">
</form>
```
![](https://github.com/yucing/wp109b/blob/main/%E7%85%A7%E7%89%87/18.png)
<hr/>

## 輸入手機
```html
<form action="/action_page.php">
  <label for="phone">Enter a phone number:</label><br><br>
  <input type="tel" id="phone" name="phone" placeholder="123-45-678" pattern="[0-9]{3}-[0-9]{2}-[0-9]{3}" required><br><br>
  <small>Format: 123-45-678</small><br><br>
  <input type="submit" value="Submit">
</form>
```
![](https://github.com/yucing/wp109b/blob/main/%E7%85%A7%E7%89%87/19.png)