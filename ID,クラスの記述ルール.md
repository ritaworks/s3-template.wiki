## 基本ルール
* 基本的にはidは使わずclassでスタイルシートを指定する
* JavaScriptとアンカーリンク（ページ内リンク）を使用している場合はidを使用してもかまいません。

## CMS内エディタ用クラスのルール
### button,table等の記述ルール

CMS利用者を考慮する。<br>
button,tableはclass単体で動くようにする。

```html
<a class="button01">button01</a>

<table class="table01">
  <tr>
    <th>th</th>
    <td>td</td>
  </tr>
</table>
```
### h●の記述ルール

h1はCMS組込時独自タグを使用する。<br>
&lt;h1&gt;〜〜〜&lt;/h1&gt;の様式で吐き出される為<br>
h1にはclassをあてず、h1にcssを指定する。

```html
<h1>h1</h1>

<style>
h1 {font-size:16px;}
</style>

```

h3以降の見出しに関してはclassを当てずに動くようにする。<br>
なお、直下に来る要素との空きも予め設定しておく。
```html
<h3>h3</h3>

<style>
h3 {margin:0 0 15px 0;}
</style>

```

