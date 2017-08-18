前提条件としてcssの知識がある方向けの説明になります。


## cssとscssの書き方の違い
### セレクタのネストが使える
 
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

### 名前空間のネストが使える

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


### ＆の使い方

**擬似クラスやセレクタの前に記述する**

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


## 変数の使い方
次のように、変数は予め任意の名前で定義しておくことで任意の場所で呼び出すことが出来ます。<br>

css
```css
a {
  color: #00ccff;
}
.btn {
  background-color: #00ccff;
}
.box {
  border: solid 1px #00ccff;
}
```
sass(scss)
```sass
$blue: #00ccff;
a {
  color: $blue;
}
.btn {
  background-color: $blue
}
.box {
  border: solid 1px $blue;
}
```


## extendの使い方


## mixinの使い方

### 作成方法
```scss
//初期値を設定することができる
@mixin border($color:#666) {
  border-bottom: 1px solid $color;
}
```

### 使用方法

```scss
#header {
  @include border; //通常の呼び出し

  #gnav {
    overflow: hidden;
    @include border(#999); //初期値を上書きして呼び出す
  }
}
```
```css
#header {
  border-bottom: 1px solid #666666;
}

#header #gnav {
  overflow: hidden;
  border-bottom: 1px solid #999999;
}
```