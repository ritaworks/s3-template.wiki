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
$('.accordion-box dt').accordion();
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