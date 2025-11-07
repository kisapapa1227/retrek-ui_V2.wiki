## Crosscoupling の抽出

# 解析作業の効率化
1. 解析条件のテーブルをダウンロードする。<-- statDb.py に加える。
    1. コーディングの効率化から行くと、downloadStatics (in RetRekController.php)の流用が楽だが
    1. routeRearrange.blade.php に、それ用 formを作成して、oper=get_excel/get_table で判断して、type=3/4で、downloadStatics を呼び出す。
    1. 場合によっては、表がでかくなりすぎるので、表示する項目を選択する。二段にするのも手なのか？
       1. ~~デフォルトか聞く？デフォルトでない場合は、選択画面に移動して -> yes/no でも、元を呼び出す。~~
       1. 隠れボタンを作っておく。