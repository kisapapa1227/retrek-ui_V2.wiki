## 後処理を行うために、共通道具などの整理

1. 現状
  1. routeAnalyer.py : sub.txt から直接 pdf ファイルを作成する。
  1. addDb.py : sub.rxt を処理して、sList.db に登録する。
  1. readDby.py : sList.db から、pdf/pptx ファイルを作成する。
1. Revision 2.5 での変更
  1. routeAnalyzer.py は廃止：単発探索の時は、そっと、db に登録して drop する。登録された場合のみ、drop しない。
  1. addDb.py : 同一
  1. readDb.py : 基本は、同じだが、pdf/pptx 関連や、前処理部分は dbTools.py に分ける。
  1. statDb.py : 複数のレコードの比較、汎用バーツは dbTools.py を利用する。