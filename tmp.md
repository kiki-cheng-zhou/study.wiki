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
```#④教師TBL
CREATE TABLE T_TEACHAERS
(
TEA_NO INT(3) NOT NULL,
TEA_NAME VARCHAR(4) NOT NULL,
TEA_SEX_KBN CHAR(1) NOT NULL,
TEA_PROF_KBN CHAR(1) NOT NULL,
TEA_DEPART INT(5),
PRIMARY KEY (TEA_NO)
);
```

# 挿入
```
select * FROM T_TEACHAERS;
INSERT INTO T_TEACHAERS
VALUES
('301','吉田','1','△','200'),
('302','李','1','3','201'),
('303','Lisa','1','2','202'),
('304','阿部','△','△','205'),
('305','森','△','△','203'),
('306','木村','△','△','204'),
('307','中島','1','1','206'),
('308','小野','1','3','206'),
('309','中山','△','△','207')
```
```
①教師「中島」の等級を「教師」に変更する	
UPDATE T_TEACHAERS 
	SET TEA_PROF_KBN= '△'
	WHERE TEA_NAME LIKE '中島';		
②教師TBLから「小野」のデータを削除する

DELETE FROM T_TEACHAERS WHERE TEA_NAME = '小野';

③成績が「75」より小さいのデータを削除する	
DELETE FROM T_SCORES WHERE SCO_DEGREE <=75;			
④学生コードが「103」のデータに対して、所在クラスを「90003」に変更する
UPDATE T_STUDENTS 
	SET STU_CalSS= '90003'
	WHERE STU_NO =103;

⑦成績TBLからデータを「課程コード」項目で降順、「成績」項目で昇順に抽出する
SELECT *
FROM T_SCORES
ORDER BY COU_NAME desc,SCO_DEGREE ASC;
```

