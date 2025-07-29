## データベースの編集機能強化
1. 当面の用途は、
   1. singleSearch で tmp${uid}.db に書き出したレコードを sList${uid}.db に追加する。
   1. 個人用データベースのレコードから必要な物を、共通用データベースにまとめる。。など
1. データベースのおさらい
   1. tables:searchList, parent, {sTable}
      1. searchList(id integer primary key, user text, uname text, email text, smiles text, cSmiles text, date text, substance text, loop integer, factors text, options text);
      1. parent(id integer, total text, sub text)
      1. {sTable}" (route int, connect_list text, smiles_list text, info_list text)
1. searchList が検索条件で、primary id の割り当て
1. parent ??: id で紐づけ、total/sub ,生成物/触媒含むの経路の要約
1. {sTable}=sTable#id : 探索ルートの結合データー

## editDb.py の流れ、草案 (easy)
1. 結合（レコードの複製、移動）に関して
   1. 入力側 src.db ids=[#i1,,]; sTable#i1
   1. 出力側 dst.db oids=[#o1,,,]; sTable#o1 <-- #o1 は、
