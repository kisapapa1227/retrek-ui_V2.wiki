## Revision 2.5 で web 上で反応を可視化する手順の検討

1. 当然、構造式は rdkit 作って置いたものを張り付ける。
1. canvas も構造化すれば、そのまま pdf/pptx の作画用に使えるのでは？ <-- 逆に、Revision 2.4 の流用が楽だろうか？

## 描画の準備とは？
1. テンポラリーの画像ファイルの単位は？
1. record が変わるたびに消すのは、非合理的に思える。
1. レコード内の日付を利用すると、重複が減らせる。
1. ファイルの容量は、破壊的に大きいわけではないので、$user/$date でディレクトリーを作ろう。
1. 及び、crone で見張って、総容量（指定可能）を超えたら、古い方（作成日時）から消す道具を回しておこう。
   1. readDb.py のマイナー変更。

## 描画場所、手順に関して
1. readDb.py/dbTools.py では、page.drawImage(dr+"/"+fn,,,)とsmiles2svg(dr=input_dir)
1. readDb.pyは、データベースから読み出すので、自己完結で問題なし。ただし、ルート public/images は固定。
1. 当然、無い時に作る、ある時は、作らない。 web で利用する場合は pdf に関係なく、svg のみを作る。
1. 流れの確認
   1. addDby.py でテーブルを作る。
   1. readDb.py で
       1. pdf/pptx の場合、ディレクトリーの存在確認し、無ければ svg 作る。
       1. web の場合、RetRekController.php で routeAnalyzer.blade.php を呼ぶ前に確認する。
       1. thumbnail/head_page は、当面、現状維持する。

## readDb.py/dbTools.py の変更 (ver 1.7)
1. 流れの確認
   1. makeSgv -> smile2svg で
   1. smile2svg ですることは
      1. ディレクトリーの作成 vs あれば、何もしないでパラメータを戻す。
      1. フォントのサイズを決める。fc
      1. cropSvg:余白を取り除き、sx,sy　画像サイズを戻す。
      1. <-- すなわち、
      1.