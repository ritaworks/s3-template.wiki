## ファイル構造
```vbs
▾ user/
  ▾ media/THEME-NAME/
    ▾ common/ '共通で使う画像を格納'
    ▾ layout/
      ▾ footer/ 'footerで使う画像を格納'
      ▾ header/ 'headerで使う画像を格納'
      ▾ side/ 'sideで使う画像を格納'
    ▾ page/ '各ページで使う画像を格納（urlでファイルを作成）'
  ▾ theme/THEME-NAME/
    ▾ media/
      ▾ css/
          import.css　'コンパイル後に生成される'
      ▾ img/ 'backgroundで使う画像を格納'
      ▾ js/
          common.js '共通で使うjsを記載する'
      ▾ sass/
        ▾ base/
            _base.scss 'setting.scssで設定した値をbody等に反映する'
            _cms.scss 'cmsを使用する場合のみ使用、cms内のcss設定などを行う'
        ▾ core/
          ▾ mixins/
              _utility.scss 'mixinが設定されている'
              _grid-system.scss 'グリッドシステム用のmixinが記載されている'
            _class.scss 'gridや、float以外の汎用性のあるクラスの記載がされている'
            _core.scss 'reset.cssと同義'
            _float.scss 'floatのクラスを生成'
            _grid.scss 'グリッドシステム用のクラスを生成'
        ▾ module/ 'import.scssでコメントアウト状態なので、使用する場合はコメントアウトは外す'
          ▾ button/
              _button01.scss
              _button02.scss
          ▾ pager/
              _pager01.scss　'.pager01クラスを作成する'
              _pager02.scss　'.pager02クラスを作成する'
            _img-cover.scss　'現状使われていません'
        ▾ style/
            _common.scss '汎用性のあるクラスを記載する'
            _editor.scss 'CMSのエディター用のクラスをここに書いていく'
            _style.scss　'スタイルを追加する基本的なファイル'
            _variable.scss '変数を追加するファイル、クラスは追加しないで下さい'
          _settings.scss 'mixin等で使用する変数などが記載されている、デフォルトのフォントサイズを変える場合はこのファイルで行う'
          import.scss '上記のファイルを全て含んだcssファイルを生成するために使用する'
      config.php 'CMSの設定ファイル'
      preview.png 'CMSのpreview画像'
  Gemfile
  Gemfile.lock
  index.html
  README.md
```
[ディレクトリ図](http://media-sweet.heteml.jp/test/template-example/images/directory.jpg)

## SASSディレクトリ説明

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
