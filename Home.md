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
