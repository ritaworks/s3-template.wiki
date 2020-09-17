## アコーディオン
### 概要
```html
<dl class="accordion-box">
  <dt>見出し</dt>
  <dd>内容</dd>
  <dt>見出し</dt>
  <dd>内容</dd>
  <dt>見出し</dt>
  <dd>内容</dd>
  <dt>見出し</dt>
  <dd>内容</dd>
</dl>
```
上記の様なhtmlで内容をアコーディオンで表示したい場合
```javascript
$(function(){
  $('.accordion-box dt').accordion();
});
```
を記述するとアコーディオンを実装できます。

### オプション
- otherClose: true or false<br>
デフォルト: false<br>
アコーディオンを展開した時に他のアコーディオンを閉じる<br><br>
- addClass: クラス名<br>
デフォルト: active<br>
アコーディオン展開時見出しにつけるクラス<br><br>
- open: 数値（複数指定可）<br>
デフォルト: []<br>
ページ読み込み時に何番目のアコーディオンを展開するか<br><br>
- speed: 数値<br>
デフォルト: 300<br>
アコーディオンの展開するスピード


## latestClass
### 概要
お知らせの日付から新しいかどうか判断し、クラスを追加するプラグインです。
```html
<ul class="news-list">
  <li><span class="date">2018.4.13</span><a href="#">リンクテキストが入ります。</a></li>
  <li><span class="date">2018.3.29</span><a href="#">リンクテキストが入ります。</a></li>
  <li><span class="date">2018.3.17</span><a href="#">リンクテキストが入ります。</a></li>
  <li><span class="date">2018.2.28</span><a href="#">リンクテキストが入ります。</a></li>
  <li><span class="date">2018.1.21</span><a href="#">リンクテキストが入ります。</a></li>
</ul>
```
上記の様なhtmlでlatestを実行した際に
```javascript
$(function(){
  $('.news-list').latestClass();
});
```
を記述すると以下のようになります。（2018/4/19実行）
```html
<ul class="news-list">
  <li class="new"><span class="date">2018.4.13</span><a href="#">リンクテキストが入ります。</a></li>
  <li><span class="date">2018.3.29</span><a href="#">リンクテキストが入ります。</a></li>
  <li><span class="date">2018.3.17</span><a href="#">リンクテキストが入ります。</a></li>
  <li><span class="date">2018.2.28</span><a href="#">リンクテキストが入ります。</a></li>
  <li><span class="date">2018.1.21</span><a href="#">リンクテキストが入ります。</a></li>
</ul>
```

### オプション
- daySelector : セレクター名<br>
デフォルト： ".date"<br>
日付を取得するセレクター<br><br>
- addClass: クラス名<br>
デフォルト： "new"<br>
追加するクラス名<br><br>
- diff_num : 数値<br>
デフォルト： 7<br>
日数指定<br><br>
- separator : 文字列<br>
デフォルト： "."<br>
日付の区切り文字<br><br>
- month : true or false<br>
デフォルト: false<br>
diff_numを日数ではなく月数として扱う

## タブ切り替え
### 使い方（公式サイト）
[https://github.com/rin316/jquery.tab/blob/gh-pages/jquery.tab.js](https://github.com/rin316/jquery.tab/blob/gh-pages/jquery.tab.js)
### デモサイト
[http://rin316.github.com/jquery.tab/](http://rin316.github.com/jquery.tab/)

## タブ切り替え(2020/01/27)

### 概要

タブ機能にて使用されることを想定したプラグインです。

### 使い方

■タブリストの親要素に対して下記jsを出力すると動作します。

```javascript
$('.news-tab').tab();
```

■競合回避のためタブリストのa要素に設定するhref属性はdata-href要素にする必要があります。<br>
タブリストソースコード例

```html
<ul class="news-tab -sub mb15">
  <li><a data-href="#tab01">全て</a></li>
  <li><a data-href="#tab02">タブ1</a></li>
  <li><a data-href="#tab03">タブ2</a></li>
</ul>
```
記data-hrefがクリックされた際に、クリックされたdata-hrefと同様のIDを持つ要素が表示され、その他のIDを持つ要素が非表示になります。

■外部ページからのリンクについて

```html
<a href="/news/index.html#tab02"></a>
```
上記のようにリンクを設定すると該当のタブを開いた状態でページをリンクさせることができます。

### パラメータ
現在以下のパラメータが使用できます。

```javascript
$('.news-tab').tab({
  // スクロール位置調整（デフォルト：0）
  position: 400,

  // お知らせ等ページャー使用時（デフォルト：false）
  pager: true,

  // レスポンス位置調整（デフォルト：769/768）
  PC_WIDTH: 1000,
  SP_WIDTH: 999,

  // ヘッダー高さ指定（デフォルト：0）
  PC_Fixed: 100,
  SP_Fixed: 60
});
```

■position
外部ページからリンクする際にリンクする高さpx単位で調整できます。(デフォルトはタブリストの真上)

■PAGER
trueを設定した場合、CMSのPAGERのリンク先に#"タブID名"tabと入力すれば設定されたタブが開く。<br>(デフォルトはfalse)
ソースコード例
```html
<div id="tab01">
  <p class="pager">
    {% PREV_PAGER %}
    <a href="{% PREV_PAGER_URL %}#tab02tab" class="prev">
      <i class="mdi mdi-chevron-left"></i>
    </a>
    {% /PREV_PAGER %}
    {% PAGER %}
    {% PAGER_LINKS LIMIT='4' %}{% SELECTED_PAGER %}
    <span>{% CURRENT_PAGER_NO %}</span>
    {% /SELECTED_PAGER %}{% UNSELECT_PAGER %}
    <a href="{% CURRENT_PAGER_URL %}#tab02tab">{% CURRENT_PAGER_NO %}</a>
    {% /UNSELECT_PAGER %} {% /PAGER_LINKS %}{% /PAGER %} {% NEXT_PAGER %}
    <a href="{% NEXT_PAGER_URL %}#tab02tab" class="next">
      <i class="mdi mdi-chevron-right"></i>
    </a>
    {% /NEXT_PAGER %}{% /NEWSAREA %}
  </p>
</div>
```

■PC_Fixed / SP_Fixed
ヘッダー固定の時にヘッダー高さ指定

### デモサイト
[http://parts-template2.light-cms.com/javascript/test0001.html](http://parts-template2.light-cms.com/javascript/test0001.html)