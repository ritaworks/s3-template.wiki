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
- otherClose: true or false
デフォルト: false
アコーディオンを展開した時に他のアコーディオンを閉じる
- addClass: クラス名
デフォルト: active
アコーディオン展開時見出しにつけるクラス
- open: 数値（複数指定可）
デフォルト: []
ページ読み込み時に何番目のアコーディオンを展開するか
- speed: 数値
デフォルト: 300
アコーディオンの展開するスピード