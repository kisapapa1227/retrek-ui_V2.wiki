## server への移植の伴う変更
1. localhost から、ip アドレスへの変更<br>
PHPでの、コード自体は　$IP = $_SERVER['REMOTE_ADDR'];
$IP = $_SERVER['REMOTE_ADDR'];
1. 関連ファイルは、multiSearch.blade.php
