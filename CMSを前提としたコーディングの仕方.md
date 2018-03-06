## 独自タグに置き換わるものなどにstyleやclassを指定しない

### h1
h1はCMS組込時独自タグを使用する。<br>
&lt;h1&gt;〜〜〜&lt;/h1&gt;の様式で吐き出される為<br>
h1にはclassをあてず、h1にcssを指定する。

```html
<h1>h1</h1>

<style>
h1 {font-size:16px;}
</style>

```

### お知らせなど

#### ダメな例

```html
<ul class="news-list">
  <li>
    <a href="#"><img src="img/img01.jpg" class="w100"></a>
    <p><a href="#">お知らせのタイトルが入ります。</a></p>
  </li>
</ul>
```

#### 良い例

```html
<ul class="news-list">
  <li>
    <a href="#"><img src="img/img01.jpg" ></a>
    <p><a href="#">お知らせのタイトルが入ります。</a></p>
  </li>
</ul>
```

#### 独自タグに置き換えたもの

```html
{% NEWSAREA %}
<ul class="news-list">
  {% PAGES %}
  <li>
    <a href="{% CURRENT_PAGE_URL %}">{% CURRENT_PAGE_THUMB %}</a>
    <p><a href="{% CURRENT_PAGE_URL %}">{% CURRENT_PAGE_LINKTEXT %}</a></p>
  </li>
  {% /PAGES %}
</ul>
{% /NEWSAREA %}
```

### お問い合わせ

#### 悪い例

```html
<table class="table01">
  <tr>
    <th>お名前</th>
    <td><input type="text" style="width: 600px;"></td>
  </tr>
  <tr>
    <th>ふりがな</th>
    <td><input type="text" style="width: 600px;"></td>
  </tr>
  <tr>
    <th>メールアドレス</th>
    <td><input type="text" style="width: 600px;"></td>
  </tr>
  <tr>
    <th>お問い合わせ種別</th>
    <td>
　　　　　　　　　　<label><input type="radio">資料請求</label>
　　　　　　　　　　<label><input type="radio">ご質問</label>
     <label><input type="radio">その他</label>
    </td>
  </tr>
  <tr>
    <th>自由入力欄</th>
    <td><textarea style="width: 100%; height: 140px;"></textarea></td>
  </tr>
</table>
```

#### 良い例

```html
<table class="table01">
  <tr>
    <th>お名前</th>
    <td><input type="text" id="FORM_INPUT_INQ01"></td>
  </tr>
  <tr>
    <th>ふりがな</th>
    <td><input type="text" id="FORM_INPUT_INQ02"></td>
  </tr>
  <tr>
    <th>メールアドレス</th>
    <td><input type="text" id="FORM_INPUT_INQ03"></td>
  </tr>
  <tr>
    <th>お問い合わせ種別</th>
    <td>
　　　　　　　　　　<input type="radio" id="FORM_INPUT_INQ04_0"><label for="FORM_INPUT_INQ04_0">資料請求</label>
　　　　　　　　　　<input type="radio" id="FORM_INPUT_INQ04_1"><label for="FORM_INPUT_INQ04_1">ご質問</label>
     <input type="radio" id="FORM_INPUT_INQ04_2"><label for="FORM_INPUT_INQ04_2">その他</label>
    </td>
  </tr>
  <tr>
    <th>自由入力欄</th>
    <td><textarea  id="FORM_INPUT_INQ05"></textarea></td>
  </tr>
</table>
```

フォームの独自タグは、特有のidが付与されるので、

```css
#FORM_INPUT_INQ01 {
  width: 600px;
}
```

のようにstyleを設定する

#### 独自タグで置き換えたもの

```html
<table class="table01">
  <tr>
    <th>{% FORM_LABEL_INQ01 %}</th>
    <td>{% FORM_INPUT_INQ01 %}</td>
  </tr>
  <tr>
    <th>{% FORM_LABEL_INQ02 %}</th>
    <td>{% FORM_INPUT_INQ02 %}</td>
  </tr>
  <tr>
    <th>{% FORM_LABEL_INQ03 %}</th>
    <td>{% FORM_INPUT_INQ03 %}</td>
  </tr>
  <tr>
    <th>{% FORM_LABEL_INQ04 %}</th>
    <td>{% FORM_INPUT_INQ04 %}</td>
  </tr>
  <tr>
    <th>{% FORM_LABEL_INQ05 %}</th>
    <td>{% FORM_INPUT_INQ05 %}</td>
  </tr>
</table>
```


## クラスのネスト

#### ダメな例

```scss
.l-main {
  margin: 20px 0 60px;
  .box {
    border: 1px solid $gray;
    padding: 10px;
  }
}
```

#### 良い例
```scss
.l-main {
  margin: 20px 0 60px;
}
.box {
  border: 1px solid $gray;
  padding: 10px;
}
```
cmsのエディター内では
```css
.l-main
.l-page
.l-side
```
のクラスで囲まれることはないので実際の表示では綺麗に表示されていても<br>
エディターではstyleが設定されません。