## 探索パラメータの影響を可視化するための比較表の作成

## 基本的な流れと、草案
1. readDb.py をバージョンアップ対応か、独立にするか？
1. 入力はデータベースからの読み込み。
1. head_page、比較表を作成、反応系は書かない。
1. 注目点など変更する自由度を残しておこう。統計値の取り方は要件等
   1. similarityで整理、反応数で整理、とか、i.e. カップリングの有無とか
   1. <-- パラメターの設定画面が必要になる。
1. 複数のレコードを相手にすることになるので、readDb.py の骨組みでは対応困難
   1. i.e.) 目的の生成物が同一で、探索パラメータが異なる。
--> 個人用データベースから汎用データベースへ、レコード移動ができると、最低限の編集機能が実装できる。
1. readDb.py から主要パーツは流用する。
   1. --> 切り離して dbTools.py にまとめておこう。

## routeAnalyer を (addDb.py+readDb.py+dbTools.py)に書き換える。
1. exe.py から呼び出しの、routeAnalyzer.py を置き変える。
   1. ```db=tmp${uid}.db``` が存在するなら、消去する。
   1. ```addDby.py -u $uid -s acync.sh -d /var/www/html/public/images -database $db```
   1. ```readBy.py -u $uid -id 1 -d /var/www/html/public/images/${uid}/report/ -database $db -chem $substance```
1. データベースに追加する。addDb (RetRekController.php)
   1. ~~無駄だけど、放置で良いのでは　```addDb.py ... -database sList${uid}.db```~~
   1. 後で、編集機能が必要なので、作っておく。 ``` editDd.py -rm/cp/mv -id 1 2 3 -src src.db -dst dst.db ``` 
   1. routeAnalyzer.py との互換性で、標準出力に substance#1:name を出力する。

## インターフェースの検討 statDb.py
1. 入口として
   1. recordの受け取りが複数で、headPage が作れるか検討しよう。
1. 頑張って、readDb.py の汎用部分を切り離して、dbTools.py を作成しよう。
1. 

## 変更ファイル
1. exe.py
1. addDb.py/readDb.py/dbTools.py
1. RetReKController.php