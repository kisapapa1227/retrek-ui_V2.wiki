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
1. jobMaster.py -ask -uid $uid
    1. 実行中のジョブの情報を渡す
1. jobWatcher.py の役割
    1. jobMaster.lock を確認して、$uid があれば、jobMaster が動いていなければ、再起動 (-restart)する。