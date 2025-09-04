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

## statDb.py
1. easyGetReaction (pid,cur)
1. getLink <-- 反応を生成物で数値化する。
```
newInfo[route#id]=[9, 8, 7, 6, 5, 4, 3, 2, 1, 0]
index=
{'COc1ccc(C(=O)c2ccc(OC)cc2O)c(O)c1': 0, 'COc1ccc(C(=O)c2ccc(C(=O)Cl)cc2O)c(O)c1': 1, 'COc1ccc(C(=O)c2ccc(C(=O)O)cc2O)c(O)c1': 2, 'COc1ccc(C(=O)c2ccc(C#N)cc2O)c(O)c1': 3, 'COc1ccc(C(O)c2ccc(C#N)cc2O)c(O)c1': 4, 'N#Cc1ccc(Br)c(O)c1': 5, 'N#Cc1cccc(O)c1': 6, 'COc1cccc(C#N)c1': 7, 'COc1cccc(C(N)=O)c1': 8, 'N': 9}
```
   1. あるルートでの生成物[9, 8, 7, 6, 5, 4, 3, 2, 1, 0]とは、'N','COc1cccc(C(N)=O)c1'と推移する。
1. newList,idx=getNewList(newInfo)
```
newList=
[[[9, 8, 7, 6, 5, 4, 3, 2, 1, 0], [300]], [[9, 11, 10, 5, 4, 3, 2, 1, 0], [297]], 
```
   1. 上を固めた物。idx=[300,297,,,,]と参照用リスト
1. getReactionSummary
```
[[[[300], [0, 42, 2, 40, 43, 44, 46, 37, 48, 26]], [[297], [0, 30, 3, 43, 44, 46, 37, 48, 26]], [[296, 295], [1, 31, 40, 43, 44, 46, 37, 48, 26]],
```
   1. 同じ生成物の物をまとめた。
```
1. 結果として、
   1. hint[0]は、getReactionSummary
   1. hint[1]は、
   1. hint[2]は、
   1. hint[3]は、すべてのルート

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

## dbTools.py makeObject()が落ちる！ 20250904
connect

```
[
['Nc1ccc(CO)c(O)c1', [3], [], 1, -40, 0, 0, [1]], 
['Nc1ccc(CBr)c(O)c1', [2], [0], 3, -37, 0, 0, []], 
['OC(Cl)Cl', [3], [], 15, -37, -1, 1, [0]], 
['Nc1ccc(COC(Cl)Cl)c(O)c1', [4], [1], 5, -35, 0, 0, [2]], 
['CC(C)(C)OC(=O)Cl', [3], [], 5, -35, -2, 0, [1]], 
['CC(C)(C)OC(=O)Nc1ccc(COC(Cl)Cl)c(O)c1', [4], [3, 4, 15], 6, -32, 0, 0, [2]], 
['COc1cc(O)ccc1C(=O)c1ccc(NC(=O)OC(C)(C)C)cc1O', [3], [5], 7, -29, 0, 0, [0]], 
['COc1cc(O)ccc1C(=O)c1ccc(N)cc1O', [3], [6], 8, -26, 0, 0, [0]], 
['COc1cc(O)ccc1C(=O)c1ccc(Br)cc1O', [4], [7], 9, -23, 0, 0, [0, 1]], 
['COc1cc(O)ccc1C(=O)c1ccc(C#N)cc1O', [3], [8], 10, -19, 0, 0, [1]], 
['N#Cc1ccc(C(=O)c2ccc(O)cc2O)c(O)c1', [3], [9], 11, -16, 0, 0, [1]], 
['COc1ccc(C(=O)c2ccc(C#N)cc2O)c(O)c1', [3], [10], 12, -13, 0, 0, [1]], 
['COc1ccc(C(=O)c2ccc(C(=O)O)cc2O)c(O)c1', [4], [11], 13, -10, 0, 0, [0, 2]], 
['COc1ccc(C(=O)c2ccc(C(=O)Cl)cc2O)c(O)c1', [3], [12], 14, -6, 0, 0, [1]], 
['COc1ccc(C(=O)c2ccc(OC)cc2O)c(O)c1', [3], [13], -1, -3, 0, 0, [0]], 
['', [-1], [2], 5, -34, -1, 0, []]
]
```
n=connect[n][2][0] <- n=4 で落ちる。
```
['CC(C)(C)OC(=O)Cl', [3], [], 5, -35, -2, 0, [1]], 
[]がまずいが、そもそもが、、connect の [] とは
[smiles,含まれる物資数,前の反応番号、次の反応番号、使わない、starting material の時の開始物質,触媒の番号]
```
i.e.) 開始物質なのに、前の反応がないのが問題。何故？今更こんなことが？