mixinは/sass/core/mixins/_utility.scssに記載しています。<br>
以下に記載していないものに関しては、あまり使わないです。

# clearfix
## 概要
インクルードした要素をclearfixを設定する<br>
引数は無し
### コンパイル前
```scss
div {
  @include clearfix();
}
```
### コンパイル後
```css
div:before,
div:after{
  content:" ";
  display:table;
}
div:after{
  clear:both;
}
```

# gradient
## 概要
設定した要素にグラデーションを設定する<br>
引数は３つ<br>
- $start-color(開始色)
- $end-color（終了色）
- $orientation（向き）　vertical or horizontal or ''<br>
※$orientationに''を設定した場合は円形になります。
### コンパイル前
```scss
div {
  @include gradient($start-color: #000, $end-color: #fff, $orientation: vertical);
}
```
### コンパイル後
```css
div {
  background: -moz-linear-gradient(top, #000 0%, #fff 100%);
  background: -webkit-gradient(linear, left top, left bottom, color-stop(0%,#000), color-stop(100%,#fff));
  background: -webkit-linear-gradient(top, #000 0%, #fff 100%);
  background: -o-linear-gradient(top, #000 0%, #fff 100%);
  background: -ms-linear-gradient(top, #000 0%, #fff 100%);
  background: linear-gradient(to bottom, #000 0%, #fff 100%);
  filter: progid:DXImageTransform.Microsoft.gradient( startColorstr='#000', endColorstr='#fff',GradientType=0 );
}
```

# flex関係
[Flex関係](https://github.com/ritaworks/s3-template/wiki/Flex%E9%96%A2%E4%BF%82#flex%E9%96%A2%E4%BF%82%E3%81%AEmixin%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)も合わせて確認してください。
## flex-direction デフォルト(row)
### コンパイル前
```scss
div {
  @include f-direction;
}
```
### コンパイル後
```scss
div {
  flex-direction: row；
}
```
## flex-wrap デフォルト(wrap)
### コンパイル前
```scss
div {
  @include f-wrap(nowrap);
}
```
### コンパイル後
```scss
div {
  flex-wrap: nowrap;
}
```
## justify-content デフォルト(flex-start)
### コンパイル前
```scss
div {
  @include j-content();
}
```
### コンパイル後
```scss
div {
  justify-content: flex-start;
}
```
## align-items デフォルト(stretch)
### コンパイル前
```scss
div {
  @include a-items();
}
```
### コンパイル後
```scss
div {
  align-items: flex-start;
}
```