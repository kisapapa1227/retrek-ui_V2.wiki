## マイナーチェンジ
1. mySql に web 経由での、 root/sail のアクセス権限がなくなる場合の対応
1. 探索時間の上限を設けて、そこまで結果を（表示、保存）する機能を追加する。
1. exe.py がメモリーで落ちた場合
   1. 1000 以上ある場合にするか、
   1. 二度目が一度目と同じところで落ちたら、それだとする。
1. バックエンドの負荷を表示する。

## 経路探索(2)に関して
1. メモリーで落ちる場合、
   1. 一回目は許す。二回目以降は、$sub.txt を読みに行き、前回の route を確認する。
   1. <-- 実行中の swap 情報をデータベースに書き出し、メモリ使い切りで落ちたと思われる場合は、$sub.txt をレスキューで先に進める。
1. メモリー枯渇の原因が、自分でなく、別ユーザーの場合は話が違ってくる。。。
   1. exe.py を投入前に、実メモリー 0 の場合は、ペンディング状態にする。
   1. 誰がメモリーを調べる？
      1. 王道は、jobMaster.py が PID で ps aux だと思う。exe.py 本体は行わない。
1. まとめると、投入前
   1. 投入前に、メモリー残量を調べる。
   1. 最低限必要な ルート数で メモリーを概算する。<-- 例えば、100-1000なら数ギガと概算する。
   1. 無理なら、ペンディングする。
1. 投入後には、
   1. やばかったら止める？落ちるまでやる？
   1. 

## mySql に関して-> about mySql を参照 （済）
1. リモートサーバーの ./mysqlTools を /var/mysqlTools にマウントする。
   1. docker exe で mysql を動かすスクリプトを作成する。
   1. ユーザリストの一覧、ユーザー追加の sql file を作成する。
   1. ユーザのリストを取って、無ければ、create するスクリプトを作成する。
1. cron で回している、mysqlWatcher.sh にscript (mysqlChk.py) を加える。

## routeEvaluation のチェック
1. 解決。
1. 特定物質を含まないに関して、GUI で出来るといいなぁ(済)。

## GUI に関して（済）
1. 画像を click すると、"この物質を取り除きますか?"と表示する。~~<-- 含ませますか？は"難しい"かな~~
1. click で、イベント発生、座標入手は簡単
1. 座標と物質名の関連付けをするために、putReactions()で参照データを作成する。
   1. ROIs=[x,y,wx,wy,smiles]で座標を判別する。
1. smiles と secondSelect の関連づけをしたいが、グローバル変数で smiles[] と一致させれば解決
1. undo を追加

## 開始物質で選別する (済)
1. 開始物質限定は面倒なので、全物質を選択できるようにする。

## データベースの管理 (済)
1. 選択したレコードの削除
   1. mkScriptForDrop (ReTReKController) -> readDb.py (-drop)
1. 初期化を行い、関係のない pdf を消す。
   1. 上と同じだが、id='all' の場合は、id=#1,#2,#3 <- getPids() と言う関数を準備する。
1. database の load をした時に pdf の作成を行う。
   1. ~~getPids()を使って、readDb.py の内部での処理も可能だが、同期感が満載でハングアップ感が怖い！~~
   1. 多スレッド・メモリーのリソースを考えれば、多重実行防止のフラグを立て、並列処理を行う。
      1. ReTReKController.php で readDb.py -getTids でレコード番号を入手する。
      1. $this->runIt() で非同期処理。ただし、多重実行防止は、1)lockfile、2)database どちらにするとよいか？
      1. ReTRekController.php で管理しよう。
      1. lockfile　<-- images/report/readDb.lock
         1. db名:Tid <-- readDb.py が自分で解決か？例えば、-lock 
         1. chkUnlock.py : readDb/addDb.py が動いていなかったら、readDb/addDb.lock は消去する。

## 検索時間の上限を設ける件　(済)
1. singleSearch.blade.php に upper_time を加える。
   1. route=0 の時は時間制御にする。
1. ReTReKController.php (exepy) で受け取り exe.py に渡す。exe.py の終了条件に時間制限を加える。
1. proc.blade.php の表示を変える。
1. 時間制限で打ち切った場合でも、(askProc) で Route がカウントできる。以下の処理はsubstance.txt に
   1. exe.py は 'searched:$sub' を加える。
   1. 'seached:" で　addDb.py -n total_root で 'addDB_done' を加える。
   1. 'addDB_done' で、readDb.py、基本的な手順は一緒。$this->runtIt() で非同期投入する。
   1. runIt() では、ps | grep sail | grep addDb/readDb | grep $uid で起動を確認後、5秒待ってから戻る。待たないと、落ちる、原因不明。
1. dbTools.py makeObject(page,connect,image_size) が落ちる。バグ修正 <-- dbTools.py を参照。

## CPUの負荷のチェック:メモリーを見張ると意外と落ちない！（済）
1. vmstat で、free memory と cpu $id, used_swap, swap_in, swap_out を返す。
1. ルート数 1000 スワップ、3000まで in/out を出しながら動く。
1. exe.py の終了後にも、swap in/out が残るのが、微妙？ ubuntu がインチキくさい...

## CPU exe.py から呼び出すと落ちる件:検索時間の上限を設ける件と重複　（済）
1. exe.py が限界までメモリーを使い、内部では解放しないので、最後にsubprocess で、addDb.py/readDb.py を投げると落ちる！
  1. 'searched'をトリガーに、addDb/readDb を非同期実行する。

## 同様に 検索2 での対応 (済)
1. jobMaster.py に addDb.py の記述あり。exe.py と重複していたが、データベースへの登録は行える。
1. readDb.py の処理を加える。同期処理で問題なし。
1. 表記に関して、multiProc.blade.php/jobMaster.py を調整する。

## memray での解析
1. memray run exe.py blah-blah
1. /usr/bin/python3.10 -m memray flamegraph /var/www/html/ReTReKpy/memray-exe.py.4272.bin
1. 本当に、あの勢いでメモリーを消費するのか？それとも、gabage collection すれば、妥当になるのか？

## 変更ファイル
1. docker-composer.yml
1. mysqlWatcher.sh mysqlTools
1. ReTReKController.php exe.py
1. singleSearch.blade.php proc.blade.php dbManage.blade.php routeEvaluation.blade.php multiProc.blade.php
1. addDb.py readDb.py dbTools.py jobMaster.py statDb.py