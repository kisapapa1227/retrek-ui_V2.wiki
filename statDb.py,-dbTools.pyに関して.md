## 後処理を行うために、共通道具などの整理
version 1.6

1. 現状
   1. routeAnalyer.py : sub.txt から直接 pdf ファイルを作成する。
   1. addDb.py : sub.txt を処理して、sList.db に登録する。
   1. readDby.py : sList.db から、pdf/pptx ファイルを作成する。
1. Revision 2.5 での変更
   1. routeAnalyzer.py はエリアス化 (addDb.py/readDb.py pptx/readDb.py drop)：単発探索の時は、~~そっと、db に登録して drop する。「データベースに登録する」ボタンでフラグファイルを作って、${uid}Keep、戻るとき、消す、消さないを準備する？作業的にはエレガントだが、データベース上の unique id が不連続になるのでアグリー~~
      1. 使い捨てデータベース、${uid}tmp.db を作る。ここからデータを複製、戻る時にはデータベースを削除する。
   1. addDb.py : 同一
   1. readDb.py : 同一機能だが、pdf/pptx 関連、前処理部分は dbTools.py に分ける。
   1. statDb.py : 複数のレコードの比較、汎用パーツは dbTools.py を利用する。

## readDb.py 流れの確認
1. local での作業は、i.e.) 自分でやるだけなら、後処理は、わざわざ、cloud server でなく、sList.db をダウンロードして、ローカルで回した方が楽そう。
   1. _web=True/False で切り替えているが、docker container 内で sail で回せるので、debug 上は local/web の区別はない。
   1. working directory /var/www/html/public/images/tmp/ <-- defalut: がこれで、working_dir で設定可能にしよう。
      1. ここに sail 以外で書き込むと、permission の問題が生じて、sail で上書きが出来なくなる。要注意
   1. imageMagic (identify/convert) は　/usr/bin で共通
   1. log は作る？　readDb$pid$Normal.log があるし、いいでしょ
1. dbTools.py との分離 <-- ok
1. statDb.py の検討
   1. とりあえず、dbTools も利用して、独立したルート数、生成物の種類、独立したルート数(部分集合を除く）
```
python3 make_reports/statDb.py -ids 1 2 3 -database sListyukiyuki.db
{
1: {'routeNumber': 43, 'chemicalNumber': 48, 'fullRouteNumber': 35}, 
2: {'routeNumber': 51, 'chemicalNumber': 53, 'fullRouteNumber': 43}, 
3: {'routeNumber': 51, 'chemicalNumber': 53, 'fullRouteNumber': 43}}
```
      1. routeNumber:得られたルート数、chemicalNumber: 反応に関与する物質の数、fullRouteNumber: 部分集合の除去後
   1. 分子骨格の推移: [p1,p2,p3,p4]=analyzeCoreChanges(mols)
      1. p1: 骨格が反応により変化したか？ oxooooo とか
      1. p2: 変化した回数
      1. p3: 骨格内の環状構造外の原子数：結合構造の変化
      1. p4: 環状構造の数

