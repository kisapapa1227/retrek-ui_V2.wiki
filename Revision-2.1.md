## exe.py の進捗に関して

setInterval+ajax by javascript in blade.php で、exe.py の進捗具合のモニター、及び、不具合(exe.py が落ちた時）の対応をすると
ブラウザーのタブがフォーカスされていないと、(ajax がさぼるので）上手くいかない --> setInterval のタイミングで処理が行われず、プロセスがハングアップしていると誤認識する。

タブが最小化されていても、ジョブ管理が適切に出来るように、
1. 管理用プロセス(python)
1. 進捗テーブル (mysql)
で管理する。blade は、プロセスと作業結果を見に行くのではなく、データベースを読みに行く。

## 基本的な流れの確認
単一ユーザーの複数 login を制限していない、かつ、スクリプト名を分けていないので、単一ユーザで流せるのは1系統に限定しないと不具合が起きる。
タイミングとしては、スクリプトを作る段階で判別する必要あり。
また、タブを閉じてしまっても、計算は続ける。その場合、次回に接続したときに、経路探索(2)を選択したら、進捗画面に推移する。<-- これで基本的には複数作業が回避できるはず。

## pdf 作成の流れ
1. 探索（１）では、$uid/report に $substance.txt が作られる。そのファイル内に、指定した数の routes が書き込まれると
1. exe.py の中から、make_report/routeAnalyzer.py が呼び出され、$uid/report/$substance.pdf が作られる。
1. 共有データベースだと、$uid/report/$substance.pdf を report/$tableId.pdf に移動する。
   1. （これから）個人用データベースだと、$uid/report/$substance.pdf を $uid/report/$tableId.pdf とリネーム。
1. 探索(1)だと、ボタン駆動で addDb を呼び出し、RetRekController.php 経由で、make_report/addDb.py を呼び出す。
   1. データベースの置き場所は固定で、RetReKで共有が sList.db で、個人用が sList$yid.db
   1. （重複するが）routeAnalyzer と同じ作業で、$substance.txt を読みだし、整理した結果をデータベースに登録する。
   1. (これから）探索(2)でも作業は同じだが、別プロセスでのジョブ投入、データベース管理の導入で、並列管理。
1. データベース管理画面から作成する場合(pdf/pptx/db)共通で、syncPdf on RetRekController.php より
   1. make_report/readDb.py で作成する。出力ディレクトリーは -d で変更可能。ファイル名は、$tableId.pdf 

## 仕様の整理
1. multiSearch を呼んだ時、データベースを確認して

##
1.
   1. database で制限 --> log をどれだけ残そうか？ 10ぐらいにするか。
   1. レコードに：Master(userId,max_job,running,job,done),Slave(smiles,) 
1. ジョブを投入しないかわりに、jobMaster.py を起動する。
scriptも含めて、単一ユーザーの複数 login を制限していない、かつ、スクリプト名を分けていない。
   1. scripの作成前に、すでに起動済みがある場合
1. データベースに登録する。-> 複数起動の場合の識別は？
     1. userId : すでに登録がある場合？


1. askMakeScript($n,$l):変更なし
1. multiProc($request)　<-- blade からの繰り返し
    1. 初回:script を作る。
    1. 

## マルチユーザー対応
データベースをユーザーで分ける。
1. メインメニューに、共有/個人用データベースの切り替えトグルボタン。
1. データベース名にユーザーid を足す。
1. user 認識用に：const uid="{{$user['email']}}".replace(/[^a-zA-Z0-9]/g,""); in menu.blade で作成し、基本的に blade <-> controller でバケツリレー。
1. 使うデータベースの認識用に：bd_type を同様に引き渡すが、menu/singleSearch/multiSearchに切り替えボタンを作成。
1. make_report 関連にも、uid/db_type　を引数として対応。
1. exe.py からの出力ファイルは public/images/$uid/$sub.txt に作成。pdfをimages/$uid/report/$sub.pdf で作成後
   1. 共有データベース利用時には、public/images/report/$tid.pdf に移動
   1. 個人用データベース利用時には、public/images/$uid/report/$tid.pdf に移動
1. データベースのレコードの unique number を $uid として参照していたの、これを table id =$tid に変更。

## 小さく実装
1. データベースをアップロードするときに、適正なデータベースファイルかを確認する。(インチキファイルがアップロードされると、その先が動かなくなる)。
   1. RetrekContoroller で判別。read.db -db_list で、データベースでないと、テーブル名が一致せずに、stdoutにsqlite3.DatabaseError: file is not a databaseと表示されるので、これを利用する。
   1. 戻り値　prm['log']に"fn is not proper"のようなものを加え、blade で @isset($log)@else@endisset の構文が使えるので、適当な form 内に id='loadStat'を加えて、javascript で判断して alert()を表示する。