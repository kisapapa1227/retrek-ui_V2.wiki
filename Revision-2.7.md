## 探索結果の整理

## 見た目に関して(済)
1. menu.blade.php のボタンが一画面を超過するようになったので、経路探索、データベース、解析の３項目でポップアップのプルダウンメニュー形式で表示する。
   1. SMILES等パラーメータを直接入力する、ファイルより各種パラメータを読み込む。
   1. pdf/pptx ファイルを作成する、データベースの保存、初期化、編集を行う。
   1. （新規）経路を整理して表示する、原料物資の有無で経路を選別する、（新規）検索パラメータによる比較を行う。
のように分けよう。
1. css js の手順
   1. formは不可視、メニューボタンは、hover で可視、不可視でポップアップメニュー風にできる。

1. 経路を整理して表示する。routeRearrange.blade.php
   1.　下に手順を表記する。

# 探索経路（生成物のつながり）で整理

1. 例えば、483 variations from 27 routes over 700 queries
   1. 全 27 route の一番目を羅列する。
   1. #n 番目の全経路を表示する。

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
   1. routeEvaluation を拡張すれば良いのでは？(済)
   1. 一次元比較、二次元比較：主成分分析、そこまでは難しいか？
   1. あるパラメータ(*1)を棒グラフで比較する(*2)。
       1. *1:検索数、検索率、平均ステップ数、出現物質数
   1. そもそも、何が意味があるかを定義しないと、意味のある解析はできない
   1. インターフェース
       1. 横軸の選択に関しては、そのままクリックで行ける。
       1. 縦軸は、探索数、探索率、平均ステップ数、物質種類数とか
       1. 表が必要：canvas (chart.js)で作画
       1. execl (openpyxl)で保存する。図を書くだけのデータはあるので、そのまま渡すか？。
           1. データーとは？x,y1,y2,y3,y4 どこまで渡すか？元データを全て渡すのか、例えば、平均値のみか？
           1. 全データと言うほどの厚みはないが、統計値を増やした場合の手間を考えると、statDb.py で完結が楽。
       1. statDb.py の受け取り、type=3, db_type, uid, tid、label

# bug fix
1. tableのレコードで stat には含まれるが、recorde が落ちている物があり。（済）
   1. 探索経路無しで、ReTReKController.php/statDb.py が no-route を戻している。（どうする？）
       1. 取り除く/NA でも表示しとくか？ NA にすると、処理は ReTReKController.php が担当しよう。

1. 表の作り方
   1. ``` <table id="retTable"></table> ```はあらかじめ
   1. クリックされる、Trueなら増やす、Falseなら減らす。
   1. 登録：そんなの関係ない。毎回消して、毎回書く。

1. 変更、及び、追加
   1. menu.blade.php, routeRearrange.blade.php
   1. web.php
   1. ReTReKController.php
   1. statDb.py
   1. Dockerfile:openpyxl==3.1.2 (最新 3.1.5 だと、ラベルと軸がデフォルトでは出て来ない）

## bug fix
1. dbManage.blade.php、レコード削除が、レコード保存の後に行うと、挙動不審な件
   1. 受け渡しオペラントが不一致 del vs dropDb <-- db_drop に変更
   1. 消した後の再描画：テーブルの読み込みが行われないので、色々オークワード
   1. ~~db_load の場合は再描画行えているので、これに準じた処理に変える。~~
   1. データベース/レコードが大きい(1000)だと問題がおきて、100だと起きない。
      1. statDb.py -db_list のデータ受け渡しが、stdout 経由でバッファーオーバーフローしてる。
      1. ファイル経由に変更：-> stat$uid.stdout : ReTReKController.php で読んだら、削除する。
1. statDb.py 描画データが作られていないと落ちる！(済）
   1. svgFile.info の有無を判断して、readDB.py を呼び出し、作成する。
   1. chkProc in dbTools.py <-- ディレクトリーの有無で判断していたのが、処理を中途で止めた場合に、ディレクトリーはあるが、svgFile.info が作られていないことがるのが、不具合の原因
1. ~~routeStatics.blade.php で、特定のレコード（特に、探索数が多い場合)で、グラフの作成が行えない。~~ 探索経路数=0 の処理を追加する。（済）
  1. データの一部が欠けている？table[fname[8]][id-1]が undefined (なぜ？）<- table （record番号）と fnameの番号が一致してない。（済）
  1. ? レコード番号は必要？、ここで完結させれば、このテーブルに表示している番号で良いのでは?連想記憶を作って置こう。(済)
  1. ~~blade 側は対応。ただし、stat[record#n]が含まれないこと（可能性）がある。これは statDb.py/ReTReKController.php 側の問題。stat になければ、そのレコードはテーブルに加えないように、エラートラップを作成する。~~ 探索経路数=0 の処理を追加する。

## statDb.py 
落ちてる？ 回収できたが、原因不明。