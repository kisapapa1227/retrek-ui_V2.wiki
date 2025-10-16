## server への移植に伴う変更
1. localhost から、ip アドレスへの変更<br>
~~PHPでの、コード自体は　$IP = $_SERVER['REMOTE_ADDR'];~~ blade.php では関数 asset が使える。
1. 関連ファイルは、multiSearch.blade.php,db.blade.php,dbManage.blade.php,
let path="{{asset('images')}}";
1. 表に　scores:                  "RDScore\t"
                  "CDScore\t"
                  "STScore\t"
                  "ASScore\t"
                  "IntermediateScore\t"
                  "TemplateScore")CC(C(=O)NO)c1ccoc1C(C)C(=O)NO の説明を加える。

## mysql につながらなくなった件
docker 起動で翌日に接続したら、データベースがつながらない。<br>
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
mysql コンテーナーが、shutdown されているのが原因 (Debian linux)。

何故か、mySql container と cloud server の相性が悪い。
不具合、及び、その対応は、[mySql の不具合まとめ](https://github.com/kisapapa1227/retrek-ui_V2/wiki/mySql-%E3%81%AB%E9%96%A2%E3%81%97%E3%81%A6)に記載する。

## register 後に、自動ログインで menu へ進む
1. auth.php に<br>
Route::get('/dummyEntry', [RetrekController::class, 'dummyEntry'])->name('dummyEntry');
を追加
1. Auth/RegisteredUserController.phpの<br>
public function store()...の戻り値を<br>
return redirect('dummyEntry')に変更

## データベースの管理 (dbManage)
1. レコードの削除
1. ダウンロード（ローカルへの保存）
2. アップロード
3. 削除
4. zip に固めて、pdfとtxtを一括ダウンロード。

削除を行ってから、アップロードをおこなう。削除時に、reports 内の pdf 等を消さないと、pdf の整合性が保てない。

## 小さなバグ：見落とし、想定外
1. mupltiProc.blade.view でl137
index('#')==-1 だと、三重結合を含む SMILES が表示されないので、.startsWith('#')==falseに変更
1. 検索経路が、妥当な時間で見つからなかった場合の対応。
    1. 通常は、 countUp: multiProc.blade.php で表示をして
    1. p_count/p_time ; count が変化した時の時間を更新する。count up せずに一定時間経過したら強制終了
1. 非同期処理の exe.py が落ちてしまう。終わらない job を待ち続けて無限ループ。
    1. askProc で (ps aux | grep sail | grep exe.py)で プロセスが起動していなければ、type=let 再実行
    1. 一定時間を経過しても、p_count が増加しない場合は exe.py を強制終了する。type=abort
    1. 通常終了では、type=next
    1. 処理自体は、multiProc.click() で統一。