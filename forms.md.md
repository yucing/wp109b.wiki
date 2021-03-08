## 填空式表單
```html
<form action="/action_page.php">
  <label for="fname">First name:</label><br>
  <input type="text" id="fname" name="fname" value="John"><br>
  <label for="lname">Last name:</label><br>
  <input type="text" id="lname" name="lname" value="Doe"><br><br>
  <input type="submit" value="Submit">
</form> 
```
![](https://github.com/yucing/wp109b/blob/main/%E7%85%A7%E7%89%87/2.png)
<hr/>

## 勾選式表單
```html
<form>
  <input type="radio" id="male" name="gender" value="male">
  <label for="male">Male</label><br>
  <input type="radio" id="female" name="gender" value="female">
  <label for="female">Female</label><br>
  <input type="radio" id="other" name="gender" value="other">
  <label for="other">Other</label>
</form> 
```
![](https://github.com/yucing/wp109b/blob/main/%E7%85%A7%E7%89%87/3.png)
<hr/>

## 多選式表單
```html
<form action="/action_page.php">
  <input type="checkbox" id="vehicle1" name="vehicle1" value="Bike">
  <label for="vehicle1"> I have a bike</label><br>
  <input type="checkbox" id="vehicle2" name="vehicle2" value="Car">
  <label for="vehicle2"> I have a car</label><br>
  <input type="checkbox" id="vehicle3" name="vehicle3" value="Boat">
  <label for="vehicle3"> I have a boat</label><br><br>
  <input type="submit" value="Submit">
</form> 
```
![](https://github.com/yucing/wp109b/blob/main/%E7%85%A7%E7%89%87/4.png)
<hr/>

## 選單式表單
```html
<form action="/action_page.php">
  <label for="cars">Choose a car:</label>
  <select id="cars" name="cars">
    <option value="volvo">Volvo</option>
    <option value="saab">Saab</option>
    <option value="fiat">Fiat</option>
    <option value="audi">Audi</option>
  </select>
  <input type="submit">
</form>
```
![](https://github.com/yucing/wp109b/blob/main/%E7%85%A7%E7%89%87/5.png)
<hr/>

## 列表式表單
```html
<form action="/action_page.php">
  <label for="cars">Choose a car:</label>
  <select id="cars" name="cars" size="3">
    <option value="volvo">Volvo</option>
    <option value="saab">Saab</option>
    <option value="fiat">Fiat</option>
    <option value="audi">Audi</option>
  </select><br><br>
  <input type="submit">
</form>
```
![](https://github.com/yucing/wp109b/blob/main/%E7%85%A7%E7%89%87/6.png)
<hr/>

## 列表式選單(可多選)
```html
<form action="/action_page.php">
  <label for="cars">Choose a car:</label>
  <select id="cars" name="cars" size="4" multiple>
    <option value="volvo">Volvo</option>
    <option value="saab">Saab</option>
    <option value="fiat">Fiat</option>
    <option value="audi">Audi</option>
  </select><br><br>
  <input type="submit">
</form>
```
![](https://github.com/yucing/wp109b/blob/main/%E7%85%A7%E7%89%87/7.png)
<hr/>

## 填充格
```html
<form action="/action_page.php">
  <textarea name="message" rows="10" cols="30">The cat was playing in the garden.</textarea>
  <br><br>
  <input type="submit">
</form>
```
![](https://github.com/yucing/wp109b/blob/main/%E7%85%A7%E7%89%87/8.png)
<hr/>

## 按鈕
```html
<button type="button" onclick="alert('Hello World!')">Click Me!</button>
```
![](https://github.com/yucing/wp109b/blob/main/%E7%85%A7%E7%89%87/9.png)
<hr/>

## 可下拉也可自填表單
```html
<form action="/action_page.php">
  <input list="browsers" name="browser">
  <datalist id="browsers">
    <option value="Internet Explorer">
    <option value="Firefox">
    <option value="Chrome">
    <option value="Opera">
    <option value="Safari">
  </datalist>
  <input type="submit">
</form>
```
![](https://github.com/yucing/wp109b/blob/main/%E7%85%A7%E7%89%87/10.png)