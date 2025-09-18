## 探索結果の整理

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
1. 変更は容易 (pptx)も付けよう。

1. statDb.py
   1. -type 2 で、プルダウンメニューのデータ作成
   1. 作るのは stat
   1. key1##depthN#route,,, <- stat[i][key]
   1. key2

1. 変更、及び、追加
   1. menu.balde.php, routeRearrange.blade.php
   1. web.php
   1. ReTReKController.php
   1. statDb.py
