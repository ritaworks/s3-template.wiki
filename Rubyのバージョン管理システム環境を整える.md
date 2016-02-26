**自己責任で行って下さい**  
※今のところrubyのバージョン管理を行う必要はありません。

### Macの場合
1. ターミナル.appを開きます。

2. $ xcode-select --installと入力してコマンドラインツールをインストール。

3. $ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" と入力してHomebrewをインストール。  
この時コマンドラインツールの同意書に同意する必要がある場合はパスワードを入力する。

4. $ brew updateと入力してアップデート情報を更新する。

5. $ brew upgradeと入力してHomebrewのアップデートを行う

6. $ brew install rbenv ruby-buildと入力してrubyのバージョン管理ツールをインストール

7. $ touch ~/.bash_profileと入力してbashの設定ファイルを作成。

8. $ export PATH="/usr/local/bin:$PATH" >> ~/.bash_profileと入力してHomebrewでインストールしたものをMacにデフォルトでインストールされているものより優先的に読みこむようにPATHを通す。

9. $ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profileと入力して環境変数値にPATHを通す。

10. $ echo 'eval "$(rbenv init - bash)"' >> ~/.bash_profileと入力してrbenvにルビー管理させられるようにする。

12. $ source .bash_profileと入力してステップ8、9、10、で行った設定を読み込む。

13. $ rbenv install x.x.x （インストールしたいバージョン）と入力してrubyをインストール。

14. $ rbenv global x.x.xと入力してMacデフォルトで入っているrubyではなく、ステップ13でインストールしたrubyを基本的に使うように設定。

15. $ rbenv exec gem install bundlerと入力してx.x.xバージョンのrubyに対してgemパッケージマネージャであるbunderをインストール。

16. $ rbenv rehashと入力してbundlerのリンクを設定する。

17. 完了





