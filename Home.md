## コマンド例

```sh
# 対象のフォルダ以下をgitのリポジトリ化する (対象のディレクトリ上で実行すること)
cd {your project path}
git init

# 現在のリポジトリと､github上のリポジトリを一対一対応させる
git remote add origin {github上のURL}
```

## 参考サイト

#### .gitignoreファイルについて
* `.gitignore`ファイルとは､特定形式のファイルを､gitの追跡対象外にするための設定ファイル｡
* Unityプロジェクトの場合､バイナリ形式のファイルや､エディタ側で勝手に生成するファイルを追跡対象外にしたりするのが普通｡
* [gitignore に書くべきでないものは gitignore_global へ](https://qiita.com/elzup/items/4c92a2abdab56db3fb4e)
    * .gitignore設定を､PC上の全リポジトリに適用する方法
* [.gitignore.io](https://www.gitignore.io/)
    * .gitignoreファイルを自動生成してくれるWebサービス

## TODO
* 参考になりそうなサイトを列挙する
* .gitignoreをグローバルに設定する方法