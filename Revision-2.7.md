## 探索結果の整理

## 見た目に関して(済)
1. menu.blade.php のボタンが一画面が超過するようになったので、経路探索、データベース、解析の３項目でポップアップする。
   1. SMILES等パラーメータを直接入力する、ファイルより各種パラメータを読み込む。
   1. pdf/pptx ファイルを作成する、データベースの保存、初期化、編集を行う。
   1. （新規）経路を整理して表示する、原料物資の有無で経路を選別する、（新規）検索パラメータによる比較を行う。
のように分けよう。
1. css js の手順
   1. formは不可視、メニューボタンは、hover で可視、不可視でポップアップメニュー風にできる。

1. 経路を整理して表示する。routeRearrange.blade.php
   1. 

# 探索経路（生成物のつながり）で整理

1. 例えば、483 variations from 27 routes over 700 queries
   1. 全 27 route の一番目を羅列する。
   1. #n 番目の全経路を表示する。
   1. 初めの物質で整理する

1. 作成手順など
   1. routeEvaluation.blade.php をパクリ
   1. 入力データは stat を流用
   1. プルダウンメニューは、"record1":"#route path1#1,2,3,,##route path2,,,",
   1. 変更なし、"draw1"... 
   1. RetRekController.php へ、size を渡す。
1. 変更は容易 (pptx)も付けよう(済)。

1. statDb.py （済）
   1. -type 2 で、プルダウンメニューのデータ作成
   1. 作るのは statDb.py
   1. key1##depthN#route,,, <- stat[i][key]

1. 検索パラメータによる比較に関して
   1. routeEvaluation を拡張すれば良いのでは？
   1. 一次元比較、二次元比較：主成分分析、そこまでは難しいか？
   1. あるパラメータ(*1)を棒グラフで比較する(*2)。
       1. *1:検索数、
   1. そもそも、何が意味があるかを定義しないと、意味のある解析はできない
   1. インターフェース
       1. 横軸の選択に関しては、そのままクリックで行ける。
       1. 
       1.
       1.

1. 変更、及び、追加
   1. menu.balde.php, routeRearrange.blade.php
   1. web.php
   1. ReTReKController.php
   1. statDb.py
