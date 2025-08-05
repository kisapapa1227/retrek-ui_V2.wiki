## Revision 2.5 で web 上で反応を可視化する手順の検討

1. 当然、構造式は rdkit 作って置いたものを張り付ける。
1. canvas も構造化すれば、そのまま pdf/pptx の作画用に使えるのでは？ <-- 逆に、Revision 2.4 の流用が楽だろうか？
1. 画像ファイルは、$uid/$date/route/#n.. に保存する。ここから、pdf/pptx/web で利用する。画像容量を計算して、例えば、20Gbを超えた場合、古い物か削除する。
     1. (cron 登録は手作業で)、make_report/cleanSvg.py を一日一回くら動かそう。 

## 描画の準備とは？
1. テンポラリーの画像ファイルの単位は？
1. record が変わるたびに消すのは、非合理的に思える。
1. レコード内の日付を利用すると、重複が減らせる。
1. ファイルの容量は、破壊的に大きいわけではないので、$user/$date でディレクトリーを作ろう。
1. 及び、crone で見張って、総容量（指定可能）を超えたら、古い方（作成日時）から消す道具を回しておこう。
   1. readDb.py のマイナー変更 (--> v1.7)。
   1. 下記に、makeSvg/smile2svg/cropSvg の流れを考えると、svgFiles.info　を作って、ファイル名、画像サイズ(sx,sy)を保存する。

## 描画場所、手順に関して
1. readDb.py/dbTools.py では、page.drawImage(dr+"/"+fn,,,)とsmiles2svg(dr=input_dir)
1. readDb.pyは、データベースから読み出すので、自己完結でパラメータを渡す必要なし。ルートは public/images で固定。
1. 当然、無い時に作る、ある時は、作らない。 web で利用する場合は pdf に関係なく、svg のみを作る。
1. 流れの確認
   1. addDby.py でテーブルを作る。
   1. readDb.py で
       1. pdf/pptx の場合、ディレクトリーの存在確認し、無ければ svg 作る。
       1. web の場合、RetRekController.php で routeAnalyzer.blade.php を呼ぶ前に確認する。
       1. thumbnail/head_page は、当面、現状維持する。
   1. 対案？
       1. まさに、smile2svg(fn) で svgFiles.info に記述があれば、そこから戻すで ok では。これなら、実装のコスト無し。
       1. table update の場合、pdf がないので、作成するで問題なし。
       1. pdf の route のループの最後に　du でも取って、total ***** と date ***** を入れれば ok

## readDb.py/dbTools.py の変更 (ver 1.7)
1. 流れの確認
   1. makeSvg -> smile2svg で
   1. smile2svg ですることは
      1. ディレクトリーの作成 vs あれば、何もしないでパラメータを戻す。
      1. 表示サイズを決める。fc:現状では分子量の1/2乗を基準としているが、どうだろうか？
      1. cropSvg:余白を取り除き、sx,sy　画像サイズを戻す。
      2. 上の対案？で行ける。
1. 実装での引数の変更
   1. uid,date,route が必要 -> まとめれば、dr=uid+"/"+date; #route
   1. makeSvg(smilesのみ):一か所のみ
   1. smile2svg(smiles,fn,size,dr=dr),page.drawImage(dr+fn,x0,y0)
      1. makeSvg/smile2svg に引数を付ける。他の箇所との互換性がちょっと怖い。
      1. makeSvg に付けよう。

## （準備ができたので）頑張って
1. 