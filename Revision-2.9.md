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

## cross-coupling に関して(とっかかり)
1. 反応に有機ハロゲンが含まれ、生成物には無いで、まず絞る。
   1. 前の生成物と  > の前の化合物に有機ハロゲンがあるかどうか？ -> ハロゲンの数も覚えておく。
   1. 生成物にハロゲンがあるかどうか？ <-- ハロゲンを複数含む場合の対応が必要
   1. 始まり、flag=False、0, 0 (前の物質）
   1. for i range(0,-2)
1. routeRearrange.blade.php に着けよう。
   1. データの扱い（保持方法）は？ key2 として辞書で渡す。
   1. setItems;procItems,putItems
1. どの反応が対象なのかを示さないと、わかりにくい。使えない。
   1. 他でも使えるので、json の viewer ルーチンを作る。
   1. 表示場所は、details か別tabか？

## cross-coupling に関して（検討）
1. R1-F + M-R2 -> R1-R2 (M-F) がクロスカップリング。面倒な自作の構造解析アルゴリズムなしに、出来合いのライブラリーでの解決を模索する。
1. len(smiles) > 3 が必須: R1-F -> R2 では話にならん。len(smiles)-1==3 に限定、
1. 右に有機ハロゲン (R1-F)を含み、生成物のハロゲンの数が減少している(M-F)。
1. R1 が有機物質 (炭素を1以上含む：R1＝Hは除外、CH2-F とかでも良いのだろうか？）
1. M が有機金属：M- の切れるところが、金属と認識できれば完璧だが、アルゴリズムが組めるのか？
1. アルゴリズムに関して
   1. 反応前の物資に 有機ハロゲンが含まれるか、確認する。(R1-F)
      1. 炭素数2以上で、複数ある場合を想定して、リストで戻す。
   1. R1 (ハロゲンは単結合なので、複数存在しても全部除く)を作る。
   1. 生成物に R1 が含まれれば、カップリング反応。R1-F + M-R2 -> R1-R2 (M-F) の可能性が高い。
   1. R2=H では、いわゆる、カップリング反応ではないので、R2 の炭素数をチェックする。(R3も同様)
      1. ~~生成物から、R1 を引いて、R3を求めて、もう一つから R3 を引けば求まる。~~　複数含まれる場合に、上手くいかない。
      1. 生成物ともう一つとの共通部分を R3 とする。
      1. R2=product sub R1, M=another_material sub R2
   1. ハロゲンの数を確認する。別の場所で結合している物も含まれてる。
      1. R1-R3 に含まれるFの数。
1. NH2-R1-F + R2-R3 -> R2-NH-R1 (R2-H, HF)
   1. 別の場所と結合して、同時に、ハロゲンが落ちた可能性は否定できない。

1. データの受け渡しに関して
   1. statDb.py : Coupling の判別を行うが　(-ids 0) で全 id を調べる。
      1. JSON を表示するために、fullCouplingList -> isOrganicHalogen で絞って、chkCoupling で R1-F + R2-R3 -> R1-R3 (where both R1 & R2 are organic material)

## 別タブで　json viewer を開く
1. json=@json($json)で受け取り。
   1. title は持たせよう。
   1. 汎用性を考えて、基本は tag を含ませる。

## 変更ファイル
1. readDb.py/dbTools.py
1. RetrekController.php/routeRearrange.blade.php/showJson.blade.php/web.php

