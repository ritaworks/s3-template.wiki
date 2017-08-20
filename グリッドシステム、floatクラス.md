## グリッド
.rowクラスで囲みます また、中の要素はclass=”col{columns}-{prefix}”で設定します。(PCはprefixの指定は不要) .rowの中のcolumnsは合計12です。12を超えたものに関しては下に落ちますので注意してください。
（columnsの合計値/user/theme/THEME-NAME/media/sass/_settings.scssで変更可能です。）
レスポンシブ時はコードの上にあるものがそのまま上になります。
```html
<div class="row">
  <div class="col1">
    col1
  </div>
  <div class="col2">
    col2
  </div>
  <div class="col3">
    col3
  </div>
  <div class="col6">
    col6
  </div>
</div>
```

横幅がタブレット以下の指定はcolX-tbを、
スマートフォン以下の指定はcoxX-spを指定してください。
Xは任意の数
基本はタブレット指定で構いません。
```html
<div class="row">
  <div class="col4 col12-tb">
    col4 col12-tb
  </div>
  <div class="col4 col12-tb">
    col4 col12-tb
  </div>
  <div class="col4 col12-tb">
    col4 col12-tb
  </div>
</div>
```

オフセット（余白を設定することもできます。）
オフセットはcol{columns}-offsetで指定することができます。(タブレット以下はcol{columns}-{prefix}-offsetです)
また、オフセットで指定する数値も全体のcolumnsの合計に含まれるので注意してください。
```html
<div class="row">
  <div class="col5 col2-offset">
    col5 col2-offset
  </div>
  <div class="col5">
    col5
  </div>
</div>
```

その他説明は下記urlから確認してください。<br>
[確認ページに飛びます](http://media-sweet.heteml.jp/test/template-example/s3-template-grid/)

## float
.floatは２つ以上の要素を横に並べる際に使います。<br>
.left-boxは左に寄せるためのクラスです。<br>
.right-boxは右に寄せるためのクラスです。<br>
レスポンシブ時はコードの順番によって上下の関係が決まります。

```html
<div class="float">
  <div class="left-box" style="width: 325px;">
    <img src="https://placehold.jp/3d4070/ffffff/325x200.png?text=.left-box" alt="" class=="w100">
  </div>
  <div class="right-box bg-red" style="width: 665px;">
    <p>.right-box</p>
  </div>
</div>
```

また、３つ以上のものを並べることも可能です。<br>
同方向のfloatを当てる場合はmarginを使い、余白を作成してください。
```html
<div class="float">
  <div class="left-box mr25" style="width: 325px;">
    <img src="https://placehold.jp/3d4070/ffffff/325x200.png?text=.left-box" alt="" class=="w100">
  </div>
  <div class="left-box bg-red" style="width: 315px;">
    <p>.left-box</p>
  </div>
  <div class="right-box" style="width: 315px;">
    <p>.right-box</p>
  </div>
</div>
```
[確認ページに飛びます](http://media-sweet.heteml.jp/test/template-example/s3-template-float/)