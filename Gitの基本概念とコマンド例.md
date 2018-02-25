## 1.用語と概念
#### 用語
|用語|意味|
|---|---|
|リポジトリ||
|ブランチ||
|ステージングエリア||
|コミット||
|プッシュ||

#### 手元の修正をGitHub上に反映するまで

`手元で書き換えたコード(modified)`<br/>
    |<br/>
    |(git add --all)<br/>
    |<br/>
    v<br/>
`コードがステージングエリアに載る(staged)`<br/>
    |<br/>
    |(git commit -m 'スコア機能を追加')<br/>
    |<br/>
    v<br/>
`1つのコミットとして変更が確定される`<br/>
    |<br/>
    |(git push origin master)<br/>
    |<br/>
    v<br/>
`リモートリポジトリまで変更が反映される!`<br/>



## 2.よく使うコマンド例

#### あるプロジェクトをgitのリポジトリ化する時
```sh
# 対象のフォルダ以下をgitのリポジトリ化する (対象のディレクトリ上で実行すること)
cd {your project path}
git init

# 現在のリポジトリと､github上のリポジトリを一対一対応させる
git remote add origin {github上のURL}
```

#### ローカルPCの変更を確定し､リモートリポジトリ(GitHub)上まで反映したい時

```sh
# リポジトリの現在の状態を確認
git status

# 変更したファイルを､ステージングエリアまであげる(全て上げる場合は--allオプションを付ける)
git add {ファイル名}
git add --all

# ステージング済み(git add済み)のファイルをコミットする
git commit -m '{コミット時のメッセージ}'

# ローカルのブランチの状態を､リモートリポジトリ上のブランチに反映する(最初の間は､masterブランチしか使わない)
git push origin {ブランチ名}
git push origin master
```

#### リモートリポジトリ(GitHub上のリポジトリ)を､ローカルPCにコピーしたい時

```sh
cd {リポジトリを作りたいディレクトリの1つ上のディレクトリ}
git clone {github上のURL}
```

#### リモートリポジトリ(GitHub上のリポジトリ)の変更を､ローカルPCに取り入れたい時

```sh
# リモートリポジトリの現在の状態を取得する
git fetch -p

# ローカルPCの状態を､リモートリポジトリ上のブランチの状態に合わせる(ローカルPC上で変更したソースは全て捨てられるので注意！)
git reset --hard origin {ブランチ名}
git reset --hard origin master
```

## 3.参考サイト

## 4.補足
#### .gitignoreファイルについて
* `.gitignore`ファイルとは､特定形式のファイルを､gitの追跡対象外にするための設定ファイル｡
* Unityプロジェクトの場合､バイナリ形式のファイルや､エディタ側で勝手に生成するファイルを追跡対象外にしたりするのが普通｡
* [gitignore に書くべきでないものは gitignore_global へ](https://qiita.com/elzup/items/4c92a2abdab56db3fb4e)
    * .gitignore設定を､PC上の全リポジトリに適用する方法
* [.gitignore.io](https://www.gitignore.io/)
    * .gitignoreファイルを自動生成してくれるWebサービス