## ファイル構造
```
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
│               │   ├── common.js
│               │   └── module/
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

### 画像格納ディレクトリ
基本的にcssで指定する画像以外の画像は以下に格納する
```html
s3-template/
└── user/
    └── media/
        └── THEME-NAME/
            ├── page/
            │   └──****/ （各ページで使う画像を格納。ファイルはページURLと合わせる）
            ├── common/ （コンテンツ部分の共通で使う画像を格納）
            └── layout/
                ├── footer/ （フッターで使う画像を格納）
                ├── header/ （ヘッターで使う画像を格納）
                └── side/ （カラムで使う画像を格納）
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

### import.scssファイルについて
読み込むscssファイルを定義するファイル。 コンパイル時はこのscssファイルのみをコンパイルする。
```html
s3-template/
└── user/
    └── theme/
        └── THEME-NAME/
            └── media/
                └── sass/
                    └── import.scss
```

### 初期設定ファイルについて
プレークポイントやデフォルトのフォントサイズなどを設定するファイルです。
```html
s3-template/
└── user/
    └── theme/
        └── THEME-NAME/
            └── media/
                └── sass/
                    └── _settings.scss
```

### styleディレクトリについて
基本的に編集していくディレクトリがこのディレクトリになります。
```html
s3-template/
└── user/
    └── theme/
        └── THEME-NAME/
            └── media/
                └── sass/
                    └── style/
                        ├── _common.scss （見出しや色々な箇所で使い回すクラスはここに記載）
                        ├── _editor.scss （CMS内のエディタ上に表示させるクラス（テーブル、ボタン）はここに記載。）
                        ├── _style.scss （基本的に自由に書き込んでいくファイル）
                        └── _variable.scss （_style.scssやcommon.scssで使う変数を指定するファイル）
```

### moduleディレクトリについて
毎回ではないが、よく使うjsやscssを格納しているファイル（必要に応じて使ってください）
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

### baseディレクトリについて （原則編集禁止ディレクトリ）
_settings.scssで指定したフォント、フォントサイズ、リンク色、cmsのエディタ内のコンテンツ幅などの設定ファイルが格納されているフォルダになります。
```html
s3-template/
└── user/
    └── theme/
        └── THEME-NAME/
            └── media/
                └── sass/
                    └── base/
                        └── _base.scss （ベースのフォントサイズなどの設定ファイル）
                        └── _cms.scss （cmsのエディタ内のコンテンツ幅の設定ファイル）
```

### coreディレクトリについて （原則編集禁止ディレクトリ）
使い回し用のクラスやグリッドシステムなどの設定ファイルが格納されているフォルダになります。
```html
s3-template/
└── user/
    └── theme/
        └── THEME-NAME/
            └── media/
                └── sass/
                    └── core/
                        └── _class.scss　（使い回し用のクラスを記載している場所）
                        └── _core.scss （cssのリセットやノーマライズの設定を記載している場所）
                        └── _float.scss （フロートシステムの設定を記載している場所）
                        └── _grid.scss （グリッドシステムの設定を記載している場所）
```