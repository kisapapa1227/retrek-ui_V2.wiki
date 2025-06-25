# 主な変更：job管理用システム（プロセス、データベース）の導入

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
投げっぱなしで ok 。
1. Controller でスクリプトを作成して、userId を渡して jobMaster を起動する。
   1. データベースへ情報の受け渡し方法は？　<-- なんちゃって中間ファイルか、鬼のような引数か？
   1. 引数で行こう: -init uid blah bl で開始、jobMaster -ask uid で情報を戻す。
   1. uid_async.sh を読めば、必要な情報は拾えるはず。
1. jobMaster.db のテーブル
   1. Master(userId,max_job,job,done)
   1. Slave(userId,#,smiles,available,done)
1. multiSearch/SingleSearch を呼んだ時、検索中なら、進捗画面へ移動する。
   1. Master where userId で 実行中がないか確認する。-> multiProc へ飛ぶ
1. （ありえないけど）jobMaster が落ちたら再起動する？<-- 誰が？ sail で実行か？
   1. cron で再起動する。*1
1. multiProc のボタンを
   1. 実行中のMasterを落として、戻る。
   1. 実行のまま menu に戻る。1. 

## cron の仕事
1.
1. ジョブを投入しないかわりに、jobMaster.py を起動する。
scriptも含めて、単一ユーザーの複数 login を制限していない、かつ、スクリプト名を分けていない。
   1. scripの作成前に、すでに起動済みがある場合
1. データベースに登録する。-> 複数起動の場合の識別は？
     1. userId : すでに登録がある場合？


1. askMakeScript($n,$l):変更なし
1. multiProc($request)　<-- blade からの繰り返し
    1. 初回:script を作る。
    1. 