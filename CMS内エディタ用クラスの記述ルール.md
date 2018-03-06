## button,table等の記述ルール

button,tableはclass単体でデザインが付与されるようにコーディングをおこなう。

```html
<a class="button01">button01</a>

<table class="table01">
  <tr>
    <th>th</th>
    <td>td</td>
  </tr>
</table>
```
## h3,4,5の記述ルール

h3以降の見出しに関してはclassを当てなくてもデザインが付与されるようにする。<br>
なお、直下に来る要素との空きも予め設定しておく。
```html
<h3>h3</h3>

<style>
h3 {margin:0 0 15px 0;}
</style>

```