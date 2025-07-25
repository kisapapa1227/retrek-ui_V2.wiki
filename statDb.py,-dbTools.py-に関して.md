## 後処理を行うために、共通道具などの整理

1. 現状
   1. routeAnalyer.py : sub.txt から直接 pdf ファイルを作成する。
   1. addDb.py : sub.rxt を処理して、sList.db に登録する。
   1. readDby.py : sList.db から、pdf/pptx ファイルを作成する。
1. Revision 2.5 での変更
   1. routeAnalyzer.py はエリアス (addDb.py/readDb.py pptx/readDb.py drop)：単発探索の時は、~~そっと、db に登録して drop する。「データベースに登録する」ボタンでフラグファイルを作って、${uid}Keep、戻るとき、消す、消さないを準備する？作業的にはエレガントだが、データベース上の unique id が不連続になるのでアグリー~~
      1. 使い捨てデータベース、${uid}tmp.db を作る。ここからデータを複製、戻る時にはデータベースを削除する。
   1. addDb.py : 同一
   1. readDb.py : 基本は、同じだが、pdf/pptx 関連や、前処理部分は dbTools.py に分ける。
   1. statDb.py : 複数のレコードの比較、汎用バーツは dbTools.py を利用する。

## readDb.py 流れの確認
1. local での作業は、i.e.) 自分でやるだけなら、後処理は、わざわざ、cloud server でなく、sList.db をダウンロードして、ローカルで回した方が楽そう。
   1. _web=True/False で切り替えているが、docker container 内で sail で回せるので、debug 上は local/web の区別はない。
   1. working directory /var/www/html/public/images/tmp/ <-- defalut: がこれで、working_dir で設定可能にしよう。
      1. ここに sail 以外で書き込むと、permission の問題が生じて、sail で上書きが出来なくなる。要注意
   1. imageMagic (identify/convert) は　/usr/bin で共通
   1. log は作る？　readDb$pid$Normal.log があるし、いいでしょ
1. 処理：drop/thumbnail/db_list

1. 移動する関数
   1. smiles2svg(dr)が必要　<- デフォルト引数は外す。-> smiles2svg(smiles,name,dr,size=200)
       1. 自分(readDb.py 内)で関数化しておく。dr=getDW()
   1. class openReport:
      1. scale, _magic_x, ppx,ppy
1. 作る関数
   1. ~~getWD()/setWD() : svg を保存しておく temporary:デフォルト引数はロード時の値を用いるので関数化は無理！~~
   1. 