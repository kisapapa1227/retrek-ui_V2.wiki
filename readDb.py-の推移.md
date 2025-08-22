## ver1.3 -> ver1.4

## 流れ
1. addDb.py で解析、データベースに smiles と connectを登録する。
    1. smiles は RetReK の出力、```[[smiles11, smiles12, > , semile13],[],,,]```
    1. ```connect [[smiles, [a1],[a2],a3, a4,a5, a6, [a7],,,]``` 
1. connect の説明
    1. smiles 生成前の smiles
    1. ```[a1]:含まれる物資数(smiles+">"):主に生成物のe{n+1}x{a1+1}.svgのファイル名に利用する。```
    1. ```[a2]:前の反応番号。空だと開始反応```
    1. a3:次の反応番号。 負だと生成物（原理上一つ）
    1. a4: 使わない、a5: 使わない：簡易描画時の(x,y)座標
    1. a6: starting matrial の時の開始物質
    1. ```[a7]``` : 触媒の番号
##  readDb.py での処理 
1. 描画準備：描画サイズに合わせて、個々の要素の描画座標を計算する。
    1. item が　一つの描画単位 type=1 生成物、type=2 触媒
    1. 下流から一筆書きの経路が object (obj.append(item)
    1. 分岐があれば、分岐部から末端までが次の object (objs.append(obj))
1. smilew/connect から object を作る。
    1. 全部の connect から a3 が負の要素を探す: これが最終生成物 #n
    1. 
    1. a2=[上流の反応]を調べる。
       1. len(a2)>1:すなわち、分岐の場合：tmp_goal.append(a2[1],line,tag)として分岐の片側を保存。
          1
       1. ==1:(line,tag)はつながり先の情報、line はobject 番号、tag は順番
       1. ==0:終了が終了 (
    1. #n　最終反応から生成開始まで辿る。
       1. この反応の生成物のオブジェクトを作る。<--#a3 の connect のsmiles：サイズ xx は計算
       1. 親の位置から xx だけ左にずらすし、オブジェクトとして登録。
       1. この反応の触媒のオブジェクトを作る。

## --> ver1.5
1. 標記上の Route の番号を、出現順でなく、整頓した後の番号に変える。
1. head page の表示を改良する。
1. データベース上の route#id との変換テーブルを、readDB${tid}index.txt としてpdfと同じディレクトリーに作成する。

## --> ver1.6
1. class 管理、汎用描画ルーチンなどは、dbTool.py に分離する。

## --> ver1.7
1. （時間のかかる）svgの作成、public/images/$uid/$data　にためておく。<-- svg + readDb.info (作成日+容量）
1. 消す道具に関して、svgClean.py -G 10 -d public/images <-- 10G に収まるように、古いファイルから削除する。
1. 詳しくは Revision 2.5 Canvas に記載

## --> ver1.8
1. Revision 2.5 に対応：選択メニュー RouteEvaluation で選んだ route のみを描画する。
1. 反応系が一ページに収まらないときの対処。
   1. pdf の座標系が、左下が原点。
   1. オブジェクトをスタックして、ｙ座標でソートして、yの小さいほうから描画して、改ページを入れる。
   1. 縦軸の微調整
1. (dbTools.py）
   1. drawImage/drawLine で、逐次描画するのではなく、一端スタック(page.stack)に貯めて、stroke で一括描画に変更。
   1. readDb.info に smiles を加える。
