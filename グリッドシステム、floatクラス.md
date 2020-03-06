# グリッドシステム
グリッドシステムは横幅を12等分にしたレイアウトのシステムです。12の振分けをいくつにするかでカラムが決まります。<br>
例えば8:4の2カラムとか、3:6:3などの3カラムとかも簡単に作成できます。 また、ブレイクポイントが3箇所標準で設定されていて、各サイズでどのように表示するかも指定できます。<br>
<p>※このグリッドシステムはcssフレームワークのbootstrapを元に作成しておりますので、わからない部分があればbootstrapの説明をwebで見ていただければと思います。<br>ただし、bootstrapと一部クラス名やPCファーストの書き方については相違がありますのでご注意ください。</p>

## グリッドシステムのブレイクポイント
### 3箇所のブレイクポイント
ブレイクポイントは480px,768px,769px以上に用意されており480px以下、768px以下、769px以上の3種類でレイアウトを切り替えることが可能です。<br>
それぞれcol[数字]-[prefix]というクラスで指定することで該当のブレイクポイントでレイアウトを変更できます。それぞれで指定するクラス名は下記表を参照してください。<br>
<p>※prefixとは日本語で「接頭辞」という意味で文字の先頭あたりに使われる特別な意味を持った言葉みたいな物らしいです。こちらだとspはsmartphone、tbはtabletの略で使われているものです。</p>

### ブレイクポイント
解像度ではなくブラウザの表示サイズが基準です。

<table>
    <tr>
        <th></th>
        <th>スマホ（480px以下）</th>
        <th>タブレット（768px以下）</th>
        <th>PC（769px以上）</th>
    </tr>
    <tr>
        <td>class名prefix</td>
        <td>.col*-sp</td>
        <td>.col*-tb</td>
        <td>.col*</td>
    </tr>
    <tr>
        <td>カラム数</td>
        <td colspan="4">12</td>
    </tr>
</table>

上記の設定は_settings.scssにて変更することもできます。

## グリッドシステムの基本
### レイアウト方法
グリッドシステムを利用してレイアウトしていくためのルール
```
.container（固定枠）または.container-fluid（流動枠で外枠を設定）
.rowで行を設定
.col[数字]-[prefix]でカラムを設定
[prefix]でブレイクポイントの接頭辞（spやtbなど）を指定。
[数字]でカラムの幅を設定。基本prefixごとに合計で12になるように指定します。12以上になるといわゆるカラム落ちで表示されます。
```
分かりづらい部分もあるかもしれませんが、例えばPCサイズ以下で8:4の2カラムを設定したい場合は下記のようなソースになります。


```html
<!--設定例-->
<div class="container">
    <div class="row">
    <div class="col8">text</div>
    <div class="col4">text</div>
    </div>
</div>
```
タブレット時とスマホ時にcolの設定をしていないと、そのままPCのcolの指定が引き継がれるのも憶えておくと良いと思います。


## グリッドシステムの様々な設定例
### ブレイクポイントごとにカラムを設定
例えばタブレットでは4カラム、スマホでは2カラムで表示したい場合などは複数クラスを指定することで設定できます。
<br><br>
![例](https://user-images.githubusercontent.com/26105568/76072304-126f9300-5fdb-11ea-8e9e-afc33292552a.jpg)
<br>
```html
<!--設定例-->
<div class="container">
    <div class="row">
    <div class="col3-tb col6-sp">.col3-tb .col6-sp</div>
    <div class="col3-tb col6-sp">.col3-tb .col6-sp</div>
    <div class="col3-tb col6-sp">.col3-tb .col6-sp</div>
    <div class="col3-tb col6-sp">.col3-tb .col6-sp</div>
    </div>
</div>
```

上記の設定[デモ](http://media-sweet.heteml.net/test/template-example/demo01/index.html)を用意しましたので表示の確認をしてみてください。

### カラムを入れ子にした設定
カラムを入れ子にしてカラムの中にカラムを設定することも可能です。
<br><br>
![例](https://user-images.githubusercontent.com/26105568/76072310-13082980-5fdb-11ea-9bfc-54ef9d664f0a.jpg)
<br>

```html
<!--設定例-->
<div class="row">
    <div class="col9">Level 1: .col9
    <div class="row">
    <div class="col8">Level 2: .col8</div>
    <div class="col4">Level 2: .col4</div>
    </div>
    </div>
    <div class="col3">Level 1: .col3</div>
</div>
```

### カラムのオフセット
途中に空欄を設けた形でカラムを設置することも可能です。
<br><br>
![例](https://user-images.githubusercontent.com/26105568/76072311-14395680-5fdb-11ea-939b-f988b39e3127.jpg)
<br>
```html
<!--設定例-->
<div class="row">
    <div class="col4">.col4</div>
    <div class="col4 col4-offset">.col4 .col4-offset</div>
</div>
```

### カラムの順序
普通は先に記述したカラムが左にきますが、.col[数字]-push-[prefix]と.col[数字]-pull-[prefix]クラスを使うことで表示される順序を変更することができます。
<br><br>
![例](https://user-images.githubusercontent.com/26105568/76072312-14395680-5fdb-11ea-87d9-80e23d5d4046.jpg)
<br>
```html
<!--設定例-->
<div class="row">
    <div class="col9 col3-push">.col9 .col3-push</div>
    <div class="col3 col9-pull">.col3 .col9-pull</div>
</div>
```



# floatクラス
floatクラスを利用してレイアウトしていくためのルール
* .floatは２つ以上の要素を横に並べる際に使います。<br>
* .left-boxは左に寄せるためのクラスです。<br>
* .right-boxは右に寄せるためのクラスです。<br>
* レスポンシブ時はコードの順番によって上下の関係が決まります。
* 横幅のサイズ指定は直接styleでタグに指定してください。
* タブレット以下の時には自動的に1カラムになるようになっております。

2カラムの場合の例は以下になります。
各スタイルの横幅を変えることで比率を変えることができます。
```html
<div class="float">
    <div class="left-box" style="width: 315px;">
    .left-box
    </div>
    <div class="right-box" style="width: 665px;">
    .right-box
    </div>
</div>
```
[デモ](http://media-sweet.heteml.net/test/template-example/demo02/index.html)

また、３つ以上のものを並べることも可能です。<br>
同方向のfloatを当てる場合はmarginを使い、余白を作成してください。
```html
<div class="float">
    <div class="left-box mr25" style="width: 325px;">
    .left-box
    </div>
    <div class="left-box" style="width: 315px;">
    .left-box
    </div>
    <div class="right-box" style="width: 315px;">
    .right-box
    </div>
</div>
```
[デモ](http://media-sweet.heteml.net/test/template-example/demo03/index.html)