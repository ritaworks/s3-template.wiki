## アコーディオン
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
```html
$('.accordion-box dt').accordion();
```