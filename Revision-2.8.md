## 諸々のバグ、想定外の対応

##  探索経路無しのテーブルの解析での扱い（済）
1. ReTReKController.php/statDb.py が no-route を戻して、*.blade.php 側の処理ができない。（どうする？）
    1. tableのレコードで stat には含まれるが、record がないことになる。（済）
    1. 取り除く/NA でも表示しとくか？ NA にすると、処理は ReTReKController.php が担当しよう。

## dbManage.blade.php、レコード削除が、レコード保存の後に行うと、挙動不審な件
1. 受け渡しオペラントが不一致 del vs dropDb <-- db_drop に変更
1. 消した後の再描画：テーブルの読み込みが行われないので、色々オークワード
1. ~~db_load の場合は再描画行えているので、これに準じた処理に変える。~~
1. データベース/レコードが大きい(1000)だと問題がおきて、100だと起きない。
   1. statDb.py -db_list のデータ受け渡しが、stdout 経由でバッファーオーバーフローしてる。
   1. データ受け渡しをファイル経由に変更：-> stat$uid.stdout
1. statDb.py 描画データが作られていないと落ちる！(済）
   1. svgFile.info の有無を判断して、readDB.py を呼び出し、作成する。
   1. chkProc in dbTools.py <-- ディレクトリーの有無で判断していたのが、処理を中途で止めた場合に、ディレクトリーはあるが、svgFile.info が作られない <-- 不具合の原因
1. ~~routeStatics.blade.php で、特定のレコード（特に、探索数が多い場合)で、グラフの作成が行えない。~~ 探索経路数=0 の処理を追加する。（済）
  1. データの一部が欠けている？table[fname[8]][id-1]が undefined (なぜ？）<- table （record番号）と fnameの番号が一致してない。（済）
  1. ? レコード番号は必要？、ここで完結させれば、このテーブルに表示している番号で良いのでは?連想記憶を作って置こう。(済)
  1. ~~blade 側は対応。ただし、stat[record#n]が含まれないこと（可能性）がある。これは statDb.py/ReTReKController.php 側の問題。stat になければ、そのレコードはテーブルに加えないように、エラートラップを作成する。~~ 探索経路数=0 の処理を追加する。

## multiSearch が、前回のバージョンアップでの変更の影響で芳しくない。(済)
1. 道具を作成: 管理用のデータベースの内容の確認をする。
   1. jobMaster.py が進捗状態 Ready/Searching/Completed/Aborted と書くはずが、exe.py に引きずられて落ちると、Searching の状態で繰り返されるのが問題。
1. exe.py が abort の処理
   1. 再投入する。
   1. jobMaster.py 投入時に、データベースより以下の操作を行う。
      1. テーブルの abort=abort+1となるように変更。
      1. exe.py が落ちた思われる条件（検索数が最後まで行っていない）では、jobMaster.py が $substance.txt の末尾に searched: $substance を追加する。
   1. -restart オプションの場合も有効

## multiProc が自動で戻らない件 (済)
1. countUp (in multiProc.blade.php): data.pid==-2 で戻るはず。
1. askMaster (in ReTRekController.php)が担当
   1. jobMaster.py -ask -uid $uid の戻り値より、$pid (=$now)
   1. askRunningId : データベースより読み出す。更新ができていない? 書き忘れか。
   1. 対応 closeJob (in jobMaster.py) に、データベース update を追加。

## readArrange.blace.php の修正
1. 合成経路の並び替えで、検索数が少ない場合に表示できない問題に対応
1. [異なる合成経路でリストを作る]を5列まで表示する指定で、
   1. 要素が5列以下の合成経路は無視するで、作ってあったが、全て5列以下の場合に何も表示できずに不具合があるので
   1. 要素が5列以下の場合は、無い列は最後の列で代用する。
   1. 最大の列の長さが5以下の場合は、最大の列の長さまで表示する。

## exe.py の不具合に関して
'''
Route:943
>,[Li]c1ccc(C(=O)C(=O)Cl)cc1,
[Li]c1ccc(C(=O)C(=O)Cl)cc1,>,[Li]c1ccc(C(=O)OC)cc1,
'''
開始物質が出て来ない？コード上は NULL を返しえるのか？ない物はしょうがないので、なし
1. statDb.py : '>' を開始物質して認識してる。メンドだなぁ
1. 開始物質がない場合は、プルトニウム[Pu]を足しておく。(in statDb.py)
1. readDb.py を対処

## exe.py が落ちた時の jobMaster.py の追加
1. exe.py が落ちた時に、log file (/var/www/html/public/images/report/) に情報を残す。
1. 

## bug じゃないけど、pdf のタイトル $substance を付ける。

## 修正したファイル
1. dbTools.py, jobMaster.py, readDb.py, statDb.py
1. RetrekController.php