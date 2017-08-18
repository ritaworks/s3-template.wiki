## sassのコンパイルルール

### 前提条件
* Koalaを用いてコンパイルを行う
* gulp-sassなどKoala以外のものを用いてコンパイルを行う場合も以下の設定に従うこと

### オプション
#### Source Map

* あると便利なのでチェックをつける(ブラウザの要素の検証など)

#### Line Comments

* cssファイルの容量を削るために追加しない

#### Auto Prefix

* css3ではベンダープレフィックスは不要だと思われるのでチェックはつけない
* 必要な場合は個別に書く

#### Output Style

* cssファイルの容量を削るためにcompressedにする

#### その他

* とりあえずチェックは不要

#### 参考画像(Mac版Koala)

![koala](http://tanpopo.moraimon.com/coding-rule/koala.png)

## FTPにアップする際のルール
### システム情報ファイル及びテンプレート内のアップロード時に不要なファイルの除外
```
.DS_Store
.Trashes
Thumbs.db
._*
.git*
.keep
README.md
GEMFILE*
koala-config.json
mac_*
```
はサーバーにアップロードされないよう、使用するFTPソフトで除外フィルターを設定すること。