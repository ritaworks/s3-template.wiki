# Flexクラス、mixinについて
## Flex関係のmixinについて
以下のmixinが存在しています。
### flex-direction デフォルト(row)
```sass
//呼び出し
@include f-direction; //または
@include f-direction();

//値を変更する場合(例)
@include f-direction(column);
```
### flex-wrap デフォルト(wrap)
```sass
//呼び出し
@include f-wrap; //または
@include f-wrap();

//値を変更する場合（例）
@include f-wrap(nowrap);
```
### justify-content デフォルト(flex-start)
```sass
//呼び出し
@include j-content; //または
@include j-content();

//値を変更する場合（例）
@include j-content(space-between);
```
### align-items デフォルト(stretch)
```sass
//呼び出し
@include a-items; //または
@include a-items();

//値を変更する場合
@include a-items(center);
```

///#flex関係のショートハンド
上記の４つのmixinを呼び出し、
```sass
display: flex;
```
を設定するmixinです。
```sass
//mixin
@mixin flex($f-direction: row, $f-wrap: wrap, $j-content: flex-start, $a-items: stretch) {
  @include f-direction($f-direction);
  @include f-wrap($f-wrap);
  @include j-content($j-content);
  @include a-items($a-items);
  display: flex;
}

//呼び出し
@include flex; //または
@include flex();

//値を変更する場合
@include flex(column,　nowrap,　space-between,　center); //全て指定する場合
@include flex($f-wrap: nowrap); //個別に指定する場合
@include flex($f-direction: column,　$f-wrap: wrap); //複数指定も可能
```

## mixin関係のクラスについて
### .flex
```sass(class.scss)
.flex {
  @include flex;
}
```

### .fd--xxx(flex-direction)
```css(import.css)
.fd--row {
  flex-direction: row
}

.fd--column {
  flex-direction: column
}
```

### .fw--xxx(flex-wrap)
```css(import.css)
.fw--nowrap {
  flex-wrap: nowrap
}

.fw--wrap {
  flex-wrap: wrap
}
```

### .jc--xxx(justify-content)
```css(import.css)
.jc--start {
  justify-content: flex-start
}

.jc--end {
  justify-content: flex-end
}

.jc--center {
  justify-content: center
}

.jc--between {
  justify-content: space-between
}

.jc--around {
  justify-content: space-around
}

.jc--evenly {
  justify-content: space-evenly
}
```

### .ai--xxx(align-items)
```css(import.css)
.ai--start {
  align-items: flex-start
}

.ai--end {
  align-items: flex-end
}

.ai--center {
  align-items: center
}
```

.flex以外の上記クラスについては.fXXpx等と同様-tb,-spをつけたクラスを用意しています。

###　使用例
```html
<div class="flex jc--between fd--column-tb">
  <div style="width: 300px;">left</div>
  <div style="width: 500px;">right</div>
</div>
```