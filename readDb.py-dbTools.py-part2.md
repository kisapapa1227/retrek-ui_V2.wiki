## readDb.py/dbTools.py version 1.9 (for RetRek-ui v2.9)

### 複数の収束反応が含まれる場合の対処（不具合解決）
1. dbTools.py -> shiftForBranch を修正する。
1. shiftForBrancht(obj)とは

```
def shiftForBranch(objs):

    for i in range(1,len(objs)):
        x0=objs[i][-1]['pos'][0][0]
        x1=objs[i][ 0]['pos'][0][0]+objs[i][ 0]['size'][0]
        ty=-topH();by=topH()
        for item in objs[i]:
            if item['type']==2:
                yy=item['pos'][0][1]+item['size'][1]
                if ty<yy:
                    ty=yy
        for item in objs[0]:
            if item['type']==1:
                p0=item['pos'][0][0]
                p1=item['pos'][0][0]+item['size'][0]
                if p0<x1 and x0<p1:
                    yy=item['pos'][0][1]-item['size'][1]/2
                    if by>yy:
                        by=yy
        shift=ty-by+100
        fool=0
        for item in objs[i]:
            if fool==0:
                item['pos'][0][1]-=shift
                fool+=1
                continue
            item['pos'][0][1]-=shift
            if item['type']==2:
                item['pos'][1][1]-=shift
```

```
コードの追加
shift=0
...
shift=shift+ty-by+100
```
で解決

## 不具合対応(20251127)
触媒が描かれない（空間もないので、消えてる！）
1. 描画手順の確認
   1. allData から、route 毎に必要なデータを切り出す。-> connect, smiles, info
   1. connect
```
connect [['COc1ccc(N)cc1NCc1c[nH]c(=O)cc1C(F)(F)F', [3], [], 1, -36, 0, 1, [0]], ['Nc1ccc(O)c(NCc2c[nH]c(=O)cc2C(F)(F)F)c1', [3], [0], 2, -33, 0, 0, [1]], ['CC(C)(C)OC(=O)Nc1ccc(O)c(NCc2c[nH]c(=O)cc2C(F)(F)F)c1', [4], [1], 3, -30, 0, 0, [1, 2]], ['CC(C)(C)OC(=O)Nc1ccc(O)c(NC(=O)c2c[nH]c(=O)cc2C(F)(F)F)c1', [3], [2], 4, -26, 0, 0, [1]], ['Nc1ccc(O)c(NC(=O)c2c[nH]c(=O)cc2C(F)(F)F)c1', [3], [3], 5, -23, 0, 0, [0]], ['COc1ccc(N)cc1NC(=O)c1c[nH]c(=O)cc1C(F)(F)F', [3], [4], 6, -20, 0, 0, [1]], ['COc1ccc(Br)cc1NC(=O)c1c[nH]c(=O)cc1C(F)(F)F', [4], [5], 7, -17, 0, 0, [0, 1]], ['O=C(Nc1cc(Br)ccc1O)c1c[nH]c(=O)cc1C(F)(F)F', [4], [6], 8, -13, 0, 0, [0, 2]], ['O=C(Nc1cc(Br)ccc1Cl)c1c[nH]c(=O)cc1C(F)(F)F', [3], [7], 9, -9, 0, 0, [1]], ['CN1CCN(c2ccc(Br)cc2NC(=O)c2c[nH]c(=O)cc2C(F)(F)F)CC1', [4], [8], 11, -6, 0, 0, [0, 2]], ['OB(O)c1cccc(N2CCOCC2)c1', [3], [], 12, -5, -1, 1, [0]], ['CN1CCN(c2ccc(-c3cccc(N4CCOCC4)c3)cc2NC(=O)c2c[nH]c(=O)cc2C(F)(F)F)CC1', [3], [9], -1, -2, 0, 0, []], ['', [-1], [10], -1, -2, -1, 0, []]]'''

## データベースから読み込んだ描画情報に関して
1. connect <br>　# 反応のつながりの記述
[a0,[a1],[a2],a3,a4,a5,a6,[a7]]
1. a0: 開始の smiles
1. a1: 生成物 #id i.e.)smiles[n][#id]
1. a2: 親の番号：[],len(a2)<1 なら開始の反応
1. a3: 子の番号：a3<0 なら終了=成果物
1. a4: 成果物からさかのぼった反応数=相対的なｘ座標 (ver1.0 では利用していたが不要）
1. a5: 相対的な y座標 (ver1.0 では利用していたが不要）
1. a6: 開始の場合にどれがstarting material かを決める(分子量・similarity)
1. a7:

1. connect にはある。obj で抜けてる。
   1. makeObject の問題 (e12x2)、getCatObject で抜けてる。ある条件で、収束合成が抜けてる！
   1. データベースに登録済みの、connect 情報がおかしいが、収束合成が最後に着くと、出入りの番号を間違えている。
      1. dbTool.py にパッチで解決（データベース上のデータおかしなまま）

## 不具合対応(20251128)
繫がらない、枠に収まらない。
1. connect には問題なさそう。
1. retrekS71C:route5 など
   1. tmp_goal で回す方が、sub と cal の順番が逆になってる(修正)。
   1. 収束合成の側鎖に繋がる、収束合成の座標がおかしい。
   1. makeObject を goal と tmp_goal に分けていたのを、同じループで処理をように手順を変更
   1. shiftForBranch : 副鎖に分岐があると上手くいかない手順らしい。再検討
      1. 複数分岐に対応できない手抜きのロジック（対応）
      1. つながり先のシフト幅に合わせて、矢印の終点も要変更（対応）
   1. lineBraker もおかしい。
      1. 主鎖 (objs[0])しか考えていないが、objs[0]以外が、左端になる条件がある。
      1. 主鎖を辿れば開始物質（右端）になるように組み換える。ここじゃない、objsは座標のみ、関連性はShiftBranch の前にやる必要がある。
      1. 根が深いぞ、意外と。makeObject と同等の操作をしないと、line の本数も、各々の line の右端の座標もわからんが、
      1. object になっていると、繋がりは、ivt でわかる。
      1. shiftForBranch の前に行う。分岐が付いたままでは処理が困難。
   1. (却下)object の順番を入れ替える(lineCommutator)。
      1. objs[0]の開始が、左端の場合は処理なし（現状通り）。
      1. 本来、右（最終生成物）からの順番になっているので、どこから、どこからどこまでを入れ替えるかを考える。
      1. 右端をもつオブジェクト(#3)を対象にする。(つながり先を見みて、入れ替える=新しく作る。)
          1. #3がつながるオブジェクト番号 #2 igv に保存してある。
          1. #2 のつながる場所を知るには
          1. #2 のつながる場所までを upObjに append する。
   1. makeObject で分岐、tmp_goal にスタックする枝を選択する方がエレガント
```
18 ['CC1COCN1c1cc(C2(S(C)(=O)=O)CC2)nc(-c2ccc3[nH]ccc3c2)n1', [3], [17], -1, -3, 0, 0, [1]], <-- これがスタート
17 ['CC1COCN1c1cc(C2(S(C)(=O)=O)CC2)nc(Cl)n1', [4], [16, 20], 18, -7, 0, 0, [0, 2]],
 

20 の方が長いので、こちらに分岐するが
20 ['', [-1], [15], 17, -9, -1, 0, []] これは書かないで、tmp_goal にいれる。
(16が復路)
16 の cat を書く。
入れる前に [15]を取り出し、[16]に変える
n=15 で次に進む。
```

```
def stackGoal(connect,n,line,tag,i=1):

    ret=[connect[n][2][i],line,tag]
    if len(connect[n][7])>0:
        ret[2]=ret[2]+1

    return ret
'''
tmp_goal の情報は、[開始のconnect番号、繋がるobjectの番号、object内の番号]

## 不具合修正：一か所に二つ以上収束合成になる（想定していない）