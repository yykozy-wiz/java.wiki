### 1. windows7 64bitにoracle11gインストール
```
oracleインストール
oracle11g R2(互換性テストモードで)

NCAでリスナ作成
sqlplus system/password
alter system set local_listener='(ADDRESS=(PROTOCOL=TCP)(HOST=192.168.51.112)(PORT=1521))';
alter system register;
※IPで指定すべし
lsnrctl stat リスナ名で引けるか
C:\Users\k.yoshinari\Desktop\db\db>lsnrctl stat ORCL

LSNRCTL for 32-bit Windows: Version 11.2.0.1.0 - Production on 10-2月 -2016 15:14:28

Copyright (c) 1991, 2010, Oracle.  All rights reserved.

(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=192.168.51.112)(PORT=1521))(CONNECT_DATA=(SERVER=DEDICATED)(SERVICE_NAME=orcl.168.51.112)))に接続中
リスナーのステータス
------------------------
別名                      LISTENER
バージョン                TNSLSNR for 32-bit Windows: Version 11.2.0.1.0 - Production
開始日                    10-2月 -2016 14:55:52
稼働時間                  0 日 0 時間 18 分 35 秒
トレース・レベル          off
セキュリティ              ON: Local OS Authentication
SNMP                      OFF
パラメータ・ファイル      D:\oracle\product\11.2.0\dbhome_1\network\admin\listener.ora
ログ・ファイル            d:\oracle\diag\tnslsnr\DESKTOP-P66PVIF\listener\alert\log.xml
リスニング・エンドポイントのサマリー...
  (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=192.168.51.112)(PORT=1521)))
サービスのサマリー...
サービス"CLRExtProc"には、1件のインスタンスがあります。
  インスタンス"CLRExtProc"、状態UNKNOWNには、このサービスに対する1件のハンドラがあります...
サービス"orcl.168.51.112"には、1件のインスタンスがあります。
  インスタンス"orcl"、状態READYには、このサービスに対する1件のハンドラがあります...
サービス"orclXDB.168.51.112"には、1件のインスタンスがあります。
  インスタンス"orcl"、状態READYには、このサービスに対する1件のハンドラがあります...
コマンドは正常に終了しました。


引けたらインポート

```
### 2. ユーザ作成
```
sqlplus system/password1!
create tablespace hoge datafile 'c:\data\hoge.dbf' size 100m autoextend on;
create user hoge identified by hoge default tablespace hoge temporary tablespace temp;
grant create session to hoge;
grant dba to hoge;
```

### 3. データインポート
```imp hoge/[passwd] tablespaces=hoge file=[path_to]\hoge.DMP full=y```