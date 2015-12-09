### 1. windows7 64bitにoracle11gインストール

### 2. ユーザ作成
```
sqlplus system/password1!
create tablespace hoge datafile 'c:\data\hoge.dbf' size 100m autoextend on;
create user hoge identified by hoge default tablespace hoge temporary tablespace temp;
```

### 3. データインポート
```imp hoge/[passwd] tablespaces=hoge file=[path_to]\hoge.DMP full=y```