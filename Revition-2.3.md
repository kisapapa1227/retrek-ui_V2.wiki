## exe.py でルートが見つからない場合の対処

1. 見つからない場合でも、検索条件をデータベースに登録する。
1. 結果の head_pdf を作成する。名称、smilesの文字＋画像
1. pptx は作らない。

## pdf作成のパラメータの確認
```
def head_page(head,page,hope): 
```
1. head [呼称、反応系、制御]
1. 反応系で[[r_first],,[r_last]]
1. reactionは [s_first,sub2,s_last]
1. 反応式の最後を持ってくると、合成目的の smiles になる。smiles=head[1][-1][-1]
1. Trueで止める、他の場合は、制御の配列が入っている。
