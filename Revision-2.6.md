## マイナー変化
1. mySql に web 経由での、 root/sail のアクセス権限がなくなる場合の対応
1. 探索時間の上限を設けて、そこまでで正常終了（表示、保存）の機能を追加する。
1. exe.py がメモリーで落ちた場合
   1. 1000 以上ある場合にするか、
   1. 二度目が一度目と同じところで落ちたら、それだとする。
1. バックエンドの負荷を表示する。

## mySql に関して-> about mySql を参照。
1. リモートサーバーの ./mysqlTools を /var/mysqlTools にマウントする。
   1. docker exe で mysql を動かすスクリプトを作成する。
   1. ユーザリストの一覧、ユーザー追加の sql file を作成する。
   1. ユーザのリストを取って、無ければ、create するスクリプトを作成する。
1. cron で回している、mysqlWatcher.sh にscriptを加える。

## メモリーを見張ると意外と落ちない！

## routeEvaluation のチェック（データ数が多いと挙動があやしい）

## データベースの復元時の対応
1. 初期化を行い、関係のないpdf を消す。
1. pdf の作成を行う。
1. pri/com の再確認

## 検索時間の上限を設ける件
1. singleSearch.blade.php に upper_time を加える。
   1. route=0 の時は時間制御にする。
1. ReTReKController.php で受け取り、exe.py に渡す。exe.py の終了条件に時間制限を加える。
1. proc.blade.php の表示を変える。
1. 時間制限で打ち切った場合、そこまで回った route 数を反映させる。
   1. addDb.py -n total_root で exe.py から引き渡す。
1. dbTools.py makeObject(page,connect,image_size) が落ちる。バグ修正 <-- dbTools.py を参照。

## CPUの負荷のチェック
1. vmstat で、free memory と cpu $id を返す。

## 変更ファイル
1. docker-composer.yml
1. mysqlWatcher.sh mysqlTools
1. ReTReKController.php exe.py
1. singleSearch.blade.php proc.blade.php