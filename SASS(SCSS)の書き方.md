## 記述の仕方
### 前提条件
* cssの知識がある

### 書き方
#### cssとscssの書き方の違い
* セレクタのネストが使える
 
css
```css
.ttl {
  font-size: 17px;
  border-bottom: 1px solid #ddd;
}
.ttl span {
  font-size: 23px;
  font-weight: bold;
}
```
sass(scss)
```sass
.ttl {
  font-size: 17px;
  border-bottom: 1px solid #ddd;
  span {
    font-size: 23px;
    font-weight: bold;
  }
}
```
* 名前空間のネストが使える

css
```css
p {
  font-size: 17px;
  padding: 10px 5px 25px;
  font-weight: bold;
  text-align: center;
}
```
sass(scss)
```sass
p {
  font: {
　　　　  size: 17px;
    weight: bold;
  }
  padding: 10px 0 25px;
  text-align: center;
}
```
