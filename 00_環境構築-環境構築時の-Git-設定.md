# 環境構築時の Git 設定
## 更新日・更新者
2023-12-12 古林
## 目的
環境差分による不具合混入抑止
## 概要
製造差分をなくすため、Git 設定を各環境で揃え、環境差分をなくす
## 参照
[Git のカスタマイズ - Git の設定](https://git-scm.com/book/ja/v2/Git-%E3%81%AE%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%9E%E3%82%A4%E3%82%BA-Git-%E3%81%AE%E8%A8%AD%E5%AE%9A)
## Git 設定
### 名前とメールアドレス
コミットコメントなどで利用される<br>
global オプションをつけておけば、すべてのプロジェクトで参照される<br>
逆に、このプロジェクトは xxx 名義にしたい、という場合はそのプロジェクトルートで global オプション抜きで設定することも可能<br>
`git config --global user.name "古林 弘之"`<br>
`git config --global user.email h-kobayashi@9point.co.jp`<br>
### Windows 改行コード自動変換抑止
下記コマンド実行<br>
`git config --global core.autocrlf false`
### Windows ファイルパーミッションの変更を無視
Linux と Windows ではファイルのパーミッションの扱いが異なり、<br>
Linux で作成したスクリプトファイル（パーミッション:0755）を、<br>
Windows でgit diffしたときに、パーミッションが0644に変わっている、ということが発生する<br>
<br>
プロジェクト単位で無視するか・しないかを検討、周知及び徹底する<br>
（サードパーティに対しても）<br>
デフォルト挙動は filemode true: 無視しない、となっている<br>
確認コマンド<br>
`git config -l | grep filemode`<br>
無視するようコマンド実行<br>
`git config core.filemode false`<br>
### MAC他 .DS_Store を Git 管理から外す、他
以下設定ファイルを作成後、git 設定を更新することでいちいち .gitignore に記載しなくても<br>
全てのプロジェクトにおいて .DS_Store を無視するようになる<br>
`# ~/.gitignore_global 除外ファイル`<br>
`*~`<br>
`.DS_Store`<br>
`git config --global core.excludesfile ~/.gitignore_global`<br>
もちろん .env, *.log, *.local.sh 等リモートに上げたくないものを一律除外しておいてもよい 
### ファイル名の大文字・小文字の変更を検知
プロジェクト単位で検知するか・しないかを検討、周知及び徹底する<br>
（サードパーティに対しても）<br>
デフォルト挙動は ignorecase true: 検知しない、となっている<br>
確認コマンド<br>
`git config -l | grep core.ignorecase`<br>
検知するようコマンド実行<br>
`git config core.ignorecase false`<br>
**Tips. もし誤ってローカルとリモートで差分を発生させてしまったら**<br>
名前空間に関するエラーが発生する<br>
問題のファイルを Git 管理外にバックアップし削除した後、git push<br>
リモートのファイルが削除されたことを確認し、バックアップから復旧
### エディタ
git pull 時等、何らかのメッセージを残すよう Git から要求されることがある<br>
その際のエディタは VSCODE になっていると思われるが、<br>
一応下記コマンドで確認及び修正が可能<br>
`git config --global core.editor`<br>
`git config --global core.editor code # vscode の場合`
### コミット時のデフォルトメッセージ
プロジェクト内で定型的なメッセージをコミットメッセージとして利用している場合、<br>
以下設定ファイルを作成後、git 設定を更新することでコミット時にメッセージのテンプレートを作成する<br>
`# .gitmessage.txt コミット時のデフォルトメッセージ`<br>
`{課題タイトル}`<br>
<br>
`{改修内容}`<br>
<br>
`[{課題番号}]{URL}`<br>
`git config commit.template .gitmessage.txt`
### 外部のマージツールおよび diff ツール
詳細調査中、使いこなせれば強いか<br>