## 探索パラメータの影響を可視化するための比較表の作成

## 基本的な流れと、草案
1. ~~readDb.py をバージョンアップ対応か、独立にするか？~~ 統計用に statDb.py を作成。詳しくは Annex 参照。 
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

## 方法の修正：統計をするまえに個々のルート解析の質を上げる
1. statDb.py でフィルターを掛けて、route を表示する。
```
ooooooxxooo [1][2][2] [0][1][2] <-- 299 1 2
ooooooxxooo [1][2][2] [0][1][2] <-- 293 5 2
oooooxxooo [1][2][2] [0][1][2] <-- 300 7 2
oooooxxooo [1][2][2] [0][1][2] <-- 292 12 2
oxooxooo [1][2][2] [0][1][2] <-- 294 57 2
oxoooooo [1][2] [0][2] <-- 291 152 1
oooooooo [2] [2] <-- 290 77 0
oooooooo [2] [2] <-- 288 97 0
```
1. 出力は順番に
   1. 反応で分子の骨組みが変化しているかを表示、x のところで変化
   1. 変化した時に、環状構造の数が変化したかをチェック
   1. 骨組み内の原子で環状構造に含まれない物の数
   1. オリジナルの route番号
   1. pdf 一覧で表示される route番号
   1. 骨組みが変化した回数
1. すなわち、
   1. vi が 0 だと、側鎖のみの修飾で合成される。
   1. ii が増加するときは、カップリング(?)と言える。
   1. ii が減少するときは、分解合成
   1. ii が変わらずに、iii が変化する時は
1. easy だが、vi が 0 の反応は退屈なので除く。
1. 合成物の特徴が重要では？今回例では
   1. 環状構造がいくつあるか？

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
1. ルートを解析する。ページを作る。
   1. routeEvaluation (menu.blade.php, web.php, RetReKController.php, routeEvaluation.blade.php) 
1. dbManage.blade.php などと流れは一緒
   1. レコード毎に、routes のデータは違うので、処理できるだけのデーターは受け取っておこう。

## 変更ファイル
1. exe.py
1. addDb.py/readDb.py/dbTools.py
1. RetReKController.php