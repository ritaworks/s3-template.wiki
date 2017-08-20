## ファイル構造
```html
s3-template/
├── index.html
├── user/
│   ├── media/
│   │   └── THEME-NAME/
│   │       ├── page/
│   │       ├── common/
│   │       └── layout/
│   │           ├── footer/
│   │           ├── header/
│   │           └── side/
│   └── theme/
│       └── THEME-NAME/
│           ├── config.php/
│           ├── preview.png/
│           └── media/
│               ├── img/
│               ├── js/
│               │   ├── <a href="#">common.js</a>
│               │   └── [module/](https://github.com/ritaworks/s3-template/wiki/%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E3%81%AE%E6%A6%82%E8%A6%81%5Bedit%5D#module%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA)
│               │       └── ****.js
│               └── sass/
│                   ├── import.scss
│                   ├── _settings.scss
│                   ├── module/
│                   │   └── ****.scss
│                   ├── base/
│                   │   ├── _base.scss [no-edit]
│                   │   └── _cms.scss [no-edit]
│                   ├── core/
│                   │   ├── _class.scss [no-edit]
│                   │   ├── _core.scss [no-edit]
│                   │   ├── _float.scss [no-edit]
│                   │   ├── _grid.scss [no-edit]
│                   │   └── mixins/
│                   │       ├── _utility.scss [no-edit]
│                   │       └── _grid-system.scss [no-edit]
│                   └── style/
│                       ├── _common.scss
│                       ├── _editor.scss
│                       ├── _style.scss
│                       └── _variable.scss
├── Gemfile
├── Gemfile.lock
├── koala-config.json
├── mac_init
├── mac_root_relative
└── README.md
```
[no-edit] = 原則編集禁止<br>_ファイル名.scss = パーシャルファイル（CSSとしては吐き出されない、SCSSのimportで読み込むファイル。）

## ディレクトリ説明
### moduleディレクトリ
毎回ではないが、よく使うjsやscssを格納しているファイル（必要に応じて使う）
```html
<!--js-->
s3-template/
└── user/
    └── theme/
        └── THEME-NAME/
            └── media/
                └── js/
                    └── module/
```
```html
<!--scss-->
s3-template/
└── user/
    └── theme/
        └── THEME-NAME/
            └── media/
                └── sass/
                    └── module/
```

### 画像格納ディレクトリ
基本的にcssで指定する画像以外の画像は以下に格納する
```html
s3-template/
└── user/
    └── media/
        └── THEME-NAME/
            ├── page/
            │   └──****/（各ページで使う画像を格納。ファイルはページURLと合わせる）
            ├── common/（コンテンツ部分の共通で使う画像を格納）
            └── layout/
                ├── footer/（フッターで使う画像を格納）
                ├── header/（ヘッターで使う画像を格納）
                └── side/（カラムで使う画像を格納）
```


### 背景画像格納ディレクトリ
CSSで指定する背景画像に関しては以下のディレクトリに格納する
```html
s3-template/
└── user/
    └── theme/
        └── THEME-NAME/
            └── media/
                └── img/
```

### js/jqueryライブラリ格納ディレクトリ
js/jqueryライブラリを使用する際に必要なjsファイルは以下のディレクトリに格納してください。
```html
s3-template/
└── user/
    └── theme/
        └── THEME-NAME/
            └── media/
                └── js/
```

### js/jqueryを記載するファイル
ライブラリなどではなくjs/jqueryを書きたい時は以下のファイルに書いてください。
```html
s3-template/
└── user/
    └── theme/
        └── THEME-NAME/
            └── media/
                └── js/
                    └── common.js/
```

**core**

編集してはいけないファイルは基本ここに配置。 リセットCSS等の記述もここ。

**module**

今までは10回中10回使うものしかテンプレートには含んでいませんでした。
なので、再利用出来るコード等も、それを以前書いたサイトに飛んでコピー・ペーストするというような形を取られていたと思います。
Sassでは、cssとして吐き出す記述やファイルを選択できるので後々省くコードも問題なくテンプレートに置いておく事が可能です。

ボタンやページャーのような10回中10回使うわけではないけれども、10回中3回ぐらい使う物をここに追加していくようにしたいと思っています。
なおmoduleの役割上、個々のファイルのみで自己完結出来るよう他の要素（core.scssのリセットを除く）に影響されない書き方にするのを必須とします。

**style**

基本的に編集するのはこのディレクトリ

## SASSファイル説明

[no-edit] = 原則編集禁止 _ファイル名.scss = パーシャルファイル（CSSとしては吐き出されない、SCSSのimportで読み込むファイル。）

**import.scss [no-edit]**

読み込むファイルを定義する。 CSSに変換されるのはこのファイルのみ。

**core.scss [no-edit]**

リセットやノーマライズを適用する。

**grid.scss [no-edit]**

グリッドシステムの記述。

**base.scss [no-edit]**

以下デフォルト値の記述
フォント、フォントサイズ
リンク色、スタイル
設定の変更はsettings.scssから

**cms.scss [no-edit]**

LightCMS（のみ）に必須の記述 設定の変更はsettings.scssから

**settings.scss**

sassの変数に対する設定を記述する

**style.scss**

基本的に書き込むのはこのファイル

**common.scss**

見出しや色々な箇所で使い回すクラスはここに記載

**variable.scss**

style.scssやcommon.scssで使う変数は基本的にここに記載

**editor.scss**

CMS内のエディタで上の方に表示させるクラス（テーブル、ボタン等）はここに記載。
