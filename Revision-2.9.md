# Crosscoupling の抽出

## 解析作業の効率化
1. 解析条件のテーブルをダウンロードする。<-- statDb.py に加える。
    1. コーディングの効率化から行くと、downloadStatics (in RetRekController.php)の流用が楽だが
    1. routeRearrange.blade.php に、それ用 formを作成して、oper=get_excel/get_table で判断して、type=3/4で、downloadStatics を呼び出す。
    1. 場合によっては、表がでかくなりすぎるので、表示する項目を選択する。二段にするのも手なのか？
       1. ~~デフォルトか聞く？デフォルトでない場合は、選択画面に移動して -> yes/no でも、元を呼び出す。~~
       1. details で、ボタンは折りたたんでおく。
    1. 画像を貼るときに、ちょっとずれるけど勘弁してほしい。

## bug-fix : 収束反応が二つ入ってると上手くいかない！
1. readDb.py/dbTools.py (v19)で対応 <-- 意外とちょろかった

## cross-coupling に関して
1. 反応に有機ハロゲンが含まれ、生成物には無いで、行ける。
   1. 前の生成物と  > の前の化合物に有機ハロゲンがあるかどうか？ -> ハロゲンの数も覚えておく。
   1. 生成物にハロゲンがあるかどうか？ <-- ハロゲンを複数含む場合の対応が必要
   1. 始まり、flag=False、0, 0 (前の物質）
   1. for i range(0,-2)
1. routeRearrange.blade.php に着けよう。
   1. データの扱い（保持方法）は？ key2 として辞書で渡す。
   1. setItems;procItems,putItems
1. どの反応が対象なのかを示さないと、わかりにくい。
   1. 他でも使えるので、json の viewer ルーチンを作る。
   1. 表示場所は、details か別tabか？

## cross-coupling に関して
1. R1-F + R2-R3 -> R1-R3 (R2-F) がクロスカップリング
1. R1-R2-F + R3-R4 -> R1-R4 (R3-R2-F)　となると、ハロゲンが求核反応ではないので除外。
   1. すなわち、 R1-F の R1- が生成物に含まれるのが、判別基準
1. アルゴリズムに関して
   1. 反応前の物資に ハロゲンが含まれるか、確認する。(R1-F)　複数ある場合を想定して、リストで戻す。
   1. ハロゲンを除いた R1 (ハロゲンは単結合なので、複数存在しても全部除く)を作る。
   1. 生成物に R1 が含まれれば、カップリング反応。R1-F + R2-R3 -> R1-R3 (R2-F)
   1. R2=Hの場合は撥ねよう。生成物から、R1 を引いて、R3を求めて、もう一つから R2 を引けば求まる。
   1. ハロゲンの数を確認する。別の場所で結合している物も含まれてる。NH2-R1-F + R2-R3 -> R2-NH-R1-F (R2-H)
      1. R1-F に含まれるFの数。R1-R3 に含まれるFの数。
 
```
isOrganic ['F', 'Cl'] O=C(Cl)N1CCC(CNc2ncccn2)C(F)C1
dest: Cc1ccc(COC(=O)N2CCC(CNc3ncccn3)C(F)C2)cc1 O=C(Cl)N1CCC(CNc2ncccn2)CC1
dest: Cc1ccc(COC(=O)N2CCC(CNc3ncccn3)C(F)C2)cc1 O=CN1CCC(CNc2ncccn2)C(F)C1
-----> O=C(Cl)N1CCC(CNc2ncccn2)C(F)C1 Cc1ccc(COC(=O)N2CCC(CNc3ncccn3)C(F)C2)cc1
```

## 別タブで　json viewer を開く
1. json=$json($json)で受け取り。
   1. title は持たせよう。
   1. 汎用性を考えて、基本は tag を含ませる。