## server への移植の伴う変更
1. localhost から、ip アドレスへの変更<br>
~~PHPでの、コード自体は　$IP = $_SERVER['REMOTE_ADDR'];~~ blade.php では関数 asset が使える。<br>
a.href="{{asset('images/report/template.csv'}}":
1. 関連ファイルは、multiSearch.blade.php,db.blade.php,dbManage.blade.php,
let path="{{assect('images')}}";
