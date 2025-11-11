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
