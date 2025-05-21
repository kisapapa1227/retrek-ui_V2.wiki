## server への移植の伴う変更
1. localhost から、ip アドレスへの変更<br>
~~PHPでの、コード自体は　$IP = $_SERVER['REMOTE_ADDR'];~~ blade.php では関数 asset が使える。let path="{{assect('images')}}";
1. 関連ファイルは、multiSearch.blade.php,db.blade.php,dbManage.blade.php,
let path="{{assect('images')}}";
1. scores:                  "RDScore\t"
                  "CDScore\t"
                  "STScore\t"
                  "ASScore\t"
                  "IntermediateScore\t"
                  "TemplateScore")CC(C(=O)NO)c1ccoc1C(C)C(=O)NO

## 何故が？mysql につながらなくなった件
前日には問題なく、そのまま翌日に接続したら、データベースがつながらない。<br>
SQLSTATE[HY000] [2002] php_network_getaddresses: getaddrinfo for mysql failed: Name or service not known
select count(*) as aggregate from `users` where `email` = kisa@kisa

sh InstallStep4.sh;sh InstallStep3.sh と再インストールすると、<br>
```
   WARN  The database 'retrek_ui' does not exist on the 'mysql' connection.

 ┌ Would you like to create it? ────────────────────────────────┐
 │ Yes                                                          │
 └──────────────────────────────────────────────────────────────┘

   INFO  Preparing database.
```
