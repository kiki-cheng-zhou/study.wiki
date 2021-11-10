## Brew関連
### インストール，下記スクリプトをターミナルで実行
`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"`
### 操作確認
```brew -v```
### よく使うコマンド
* brew update: 更新
* brew upgrade: 更新を実行
* brew list: インストール済みのformulaを見る
* brew install: formulaをインストール
* brew uninstall [formula name]: アンインストール
* brew info [formula name]: 情報を見る

## MySQLをDLする
* インストール：
`brew install mysql@5.7`
* ログイン `mysql --user=root --password`
* ログアウト　　`exit`
* 停止：`brew services stop mysql@5.7`

## workbench 実行
### MySQLサーバーに接続
`mysql.server start`
### よく使うコマンド
```
CREATE DATABASE AAAA;#作る
USE AAAA;　#dataベースを使う
SHOW tables;　#作成したテーブルを見る
DESCRIBE users;　#テーブルの構造を表示する
SELECT * FROM users;
INSERT INTO users(name) VALUES ('にんじゃわんこ');
SELECT * FROM users;
```
　# テーブル作成
```

```

