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
- month : false or false<br>
デフォルト: false<br>
diff_numを日数ではなく月数として扱う

## タブ切り替え
### 使い方（公式サイト）
[https://github.com/rin316/jquery.tab/blob/gh-pages/jquery.tab.js](https://github.com/rin316/jquery.tab/blob/gh-pages/jquery.tab.js)
### デモサイト
[http://rin316.github.com/jquery.tab/](http://rin316.github.com/jquery.tab/)