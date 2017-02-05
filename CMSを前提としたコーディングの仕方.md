## 独自タグに置き換わるものなどにstyleやclassを指定しない

### お知らせなど

#### ダメな例

```html
<ul class="news-list">
  <li>
    <a href="#"><img src="img/img01.jpg" style="width: 100%;"></a>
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