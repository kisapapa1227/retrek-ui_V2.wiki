## Laravel の関数で、public のダウンロード機能があるので、データベースの保守に利用

### ダウンロードは、Controller 内で
```
use Illuminate\Support\Facades\Storage;

/var/www/html/RetReKpy/sList.db
return response->download($src,$dst); <-- ブラウザーが出て、一発。/var/www/html からの絶対ぱす。
```

### アップロードは、少し手間
blade.php に隠しフォームを作成。
```
<form action="{{ route('dropDb') }}" method="POST" id="dropDbForm" enctype="multipart/form-data">
@csrf
<div style="display:none">
        <input type="file" name="a" id="loadA">
        <input type="text" name="oper" value="db_load" id="dropDbId">
        <input type="submit" id="loadB">
<div>
</form>
```

Controle.PHP 側に

```
public function dropDb(Request $request){
$request->file('a')->storeAs('','test.db');
```

javascript で動的にファイルセレクターを出す。
```
const input = document.createElement('input');
input.type='file';
input.click();
```
