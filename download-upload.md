## Laravel の関数で、public のダウンロード機能があるので、データベースの保守に利用

ダウンロードは、Controller 内で
```
use Illuminate\Support\Facades\Storage;

/var/www/html/RetReKpy/sList.db
return response->download($src,$dst); <-- ブラウザーが出て、一発。/var/www/html からの絶対ぱす。
```