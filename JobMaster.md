## JobMaster のまとめ

1. jobMaster.db 
1. multiSearch.blade.php --> exepy (in RetrekController.php) (if fromCSV) -> $this-> multiProc()
    1. /var/www/html/ReTReKpy　に　$uid_async#n.sh で実行するクリプトができる。
    1. jobMaster.py -start -uid $uid -max_loop $max_loop -db_type $db_type を easyProcess で実行する。
    1. データベースに登録する:まず、$uid に関連する物を消してから、登録する;jobMasetr.lock に $uid を加える。
    1. crontab -l に jobWatcher.py を加える。
    1. 設定ファイルの不具合でファイルが落ちる場合の対処を検討して方が良いかもしれない。
1. browser から止められない。何で？
    1. multiProc.blade.php --> kRet (in RetrekController.php) --> $this-> killIt()：基本的に対応していないのでは？
    1. killIt では、ps aux | grep sail | grep python | grep $uid のプロセスを止める。
    1. jobMaster.lock に　実行中の $uid が入っている。
    1. closeJob (in jobMaster.py) の役割
        1. jobMaster.lock から $uid を削除して、
        1. 他の $uid が存在しなければ、crontab から、jobWacher.py を取り除く。
    1. 止めるに、jobMaster -stop -uid $uid を検討しよう。--> closeJob($uid)を回すだけで行ける。+ 実行中のjobを止める。

## 原因不明だが
1. exe.py に引きずられて、jobMaster.py が落ちる。試行回数の制限で、abort にできずに、jobMaster.py -restart になって無限ループ！
    1. 投入時に(-start/-restart)、足す！
    1. subprocess.run を try すればよいのでは？しないと落ちる、よそりゃ。
1. jobMaster.py -ask -uid $uid
    1. 実行中のジョブの情報を渡す
1. jobWatcher.py の役割
    1. jobMaster.lock を確認して、$uid があれば、jobMaster が動いていなければ、再起動 (-restart)する。
1. abort (再起動の管理に関して)
    1. try : except で、受け止めれば、その後の処理に回せるのでは？ 
    1. abort された情報を、どこに書き止めるを検討する。
    1. table slave に abort 回数を記録する。execpt 入れれば必要ないように思えるが、jobMaster.py が落ちた時の対処
    1. いずれにせよ、実行回数が基底回数（3回？）を超えたら、$substance.txt が存在すれば、その後に searched を加える。
1. 関数 analyze の仕事
    1. 戻り値が、smiles,name,done,e
    1. スクリプトファイルを解析して、埋め込み情報を取得する。SMILES やパラメータが不正な場合は abort: 理由 を拾ってくる。通常はdone='ready'

1. 終わり方に関して
    1. 現状の終わり方
        1. updateSlave で、r と route が同じ場合に
    1. たまたまの理由で落ちることはあるのだろうか、毎回、落ちるのだろうか？
    1. 通常通りのループを抜けた後(投入したが、無くなっている)
        1. Searched: が書かれているかでわかるよ。--> 1回目なら再投入、2回目ならSearched: を加える。

1. updataSlave の役割とは？
    1. 終了時間を概算して、データベースの書き込む
    1. ~~探索数が指定値なら、データベースに done="Completed" として、 データベースに書き込む。~~
    1. データベース関連は、jobStart に持っていく。
