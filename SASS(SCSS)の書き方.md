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


* ＆の使い方
擬似クラスやセレクタの前に記述する

css
```css
a {
  color: red;
  text-decoration: none;
  font-size: 16px;
}

a:hover {
  text-decoration: underline;
}

a.btn01 {
  color: blue;
  font-size: 20px;
  padding: 5px 10px;
  border: 1px solid blue;
  border-radius: 4px;
}

a.btn01:hover {
  color: white;
  background-color: blue;
}
```
sass(scss)
```sass
a {
  color: red;
  text-decoration: none;
  font-size: 16px;
  &:hover {
    tex-decoration: underline;
  }
  &.btn01 {
    color: blue;
    font-size: 20px;
    padding: 5px 10px;
    border: 1px solid blue;
    border-radius: 4px;
    &:hover {
      color: white;
      background-color: blue;
    }
  }
}
```

**セレクタの後に記述する**

css
```css
p {
  color: black;
  font-size: 16px;
}

div p {
  font-size: 20px;
  font-weight: bold;
}
```
sass(scss)
```sass
p {
  color: black;
  font-size: 16px;
  div & {
    font: {
      size: 20px;
      weight: bold;
    }
  }
}
```