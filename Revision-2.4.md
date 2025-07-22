## 反応経路の整理に関して readDb.py v1.5

1. 大きな場合には別ページにしたら！
1. 横軸を similarity にするか、なるべく、左向きの矢印がない様に並べる。
    1. 同じレベルの物は同じ軸にして良いのでは。
    1. 交差すると見にくいので、ここらへんも検討すべき。

## readDb.py　(v1.5)
(本当は addDb.py で済ませたいが、互換性の問題もあるので、ここでやろう）
1. smiles 

1. head_page での描画情報
   1. ```head=[chemical,allData[int(routes[0])]['smiles'],hint]```
   1. ```hint=[deepArrange(parent[show]),dummyParent(parent),easy]```
   1. ```easy=str(len(parent['total']))+" variations from "+str(len(sim))+" routes over "+str(maxLoop)+" queries"```
   1. ```head[1][-1][-1] : 生成物の smiles```
   1. ```head[2][0]```
1. '''deepArrange(parent[show])```

## getReactionSummary()の戻り値
1. hint[0]
1. ~~~cv[0]=[15, 14, 13, 12, 11, 10, 9, 8, 7, 6, 5, 4, 3, 2, 1, 0]~~~ 反応のつながり方
1. 

## pdf の画像サイズを適切にできないか？

## 完全合成モード
