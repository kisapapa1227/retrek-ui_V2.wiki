## 後処理を行うために、共通道具などの整理

1. 現状
   1. routeAnalyer.py : sub.txt から直接 pdf ファイルを作成する。
   1. addDb.py : sub.rxt を処理して、sList.db に登録する。
   1. readDby.py : sList.db から、pdf/pptx ファイルを作成する。
1. Revision 2.5 での変更
   1. routeAnalyzer.py はエリアス ~~~(addDb.py/readDb.py pptx/readDb.py drop)：単発探索の時は、そっと、db に登録して drop する。登録された場合のみ、drop しない。~~~
   1. addDb.py : 同一
   1. readDb.py : 基本は、同じだが、pdf/pptx 関連や、前処理部分は dbTools.py に分ける。
   1. statDb.py : 複数のレコードの比較、汎用バーツは dbTools.py を利用する。

## readDb.py 流れの確認
1. local での作業は、i.e.) 自分でやるだけなら、後処理は、わざわざ、cloud server でなく、sList.db をダウンロードして、ローカルで回した方が楽そう。
   1. _web=True/False で切り替えているが、docker container 内で sail で回せるので、debug 上は local/web の区別はない。
   1. working directory /var/www/html/public/images/tmp/ <-- defalut: がこれで、working_dir で設定可能にしよう。
   1. imageMagic (identify/convert) は　/usr/bin で共通
   1. log は作る？まあ、いいでしょ