## グリッド

[外部ページに飛びます](http://media-sweet.heteml.jp/test/template-example/s3-template-grid/)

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