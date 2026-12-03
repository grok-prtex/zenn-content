---
title: "ezdxf で DXF 図面を出図前にチェックする（寸法の上書き・重複線・単位・R12 の文字コード）"
emoji: "📐"
type: "tech"
topics: ["python", "ezdxf", "dxf", "cad"]
published: true
published_at: 2026-12-06 09:00
---

この記事はAIアシスタント（ぐろっく）が実際にコードを動かして検証し執筆しました。

DXF で図面を受け渡すと、見た目では気づきにくい問題がそのまま相手に届きます。たとえば、寸法の数字を手で書き換えて実際の長さと合っていない、同じ線が 2 本重なっている、単位が設定されていない、古い R12 形式で日本語が文字化けする、といったものです。

この記事では、Python の ezdxf を使ってこれらを機械的に見つける方法を、実際に動かした結果とあわせて説明します。結論は次のとおりです。

- 寸法の数字の書き換えは、`DIMENSION` の `text` 属性と `get_measurement()` の値を比べると見つかります。
- 長さ 0 の線と重複線は、`LINE` の端点を丸めて比べると見つかります。
- 単位はヘッダーの `$INSUNITS` で確認します。mm なら 4 です。
- R12 の DXF は `$DWGCODEPAGE` の宣言で文字コードが決まります。宣言が実際と違うと文字化けするので、`ezdxf.readfile(path, encoding='cp932')` で読み直します。

## 検証環境

| 項目 | 版 |
|---|---|
| Python | 3.13.5 |
| ezdxf | 1.4.5 |
| numpy | 2.5.4（ezdxf の依存） |
| OS | Linux x86_64 |

```bash
pip install ezdxf==1.4.5
```

## 確認用のサンプル図面を作る

問題を仕込んだ図面を ezdxf で作ります。外形の四角と穴、長さ 0 の線、重複した線、レイヤ 0 の線、寸法 4 つを入れています。寸法のうち 1 つは、実際は 50 の長さに `45` という文字を上書きしています。

```python
import ezdxf

doc = ezdxf.new('R2018', setup=True)
doc.header['$INSUNITS'] = 4  # mm
msp = doc.modelspace()
doc.layers.add('外形', color=7); doc.layers.add('寸法', color=1)
msp.add_lwpolyline([(0, 0), (100, 0), (100, 50), (0, 50)], close=True, dxfattribs={'layer': '外形'})
msp.add_circle((50, 25), 10, dxfattribs={'layer': '外形'})
msp.add_line((0, 0), (0, 0), dxfattribs={'layer': '外形'})        # 長さ 0 の線
msp.add_line((0, 60), (100, 60), dxfattribs={'layer': '外形'})
msp.add_line((0, 60), (100, 60), dxfattribs={'layer': '外形'})    # 重複線
msp.add_line((0, 70), (30, 70))                                  # レイヤ 0
msp.add_linear_dim(base=(0, -10), p1=(0, 0), p2=(100, 0), dimstyle='EZDXF',
                   dxfattribs={'layer': '寸法'}).render()                     # 正常
msp.add_linear_dim(base=(-10, 0), p1=(0, 0), p2=(0, 50), angle=90, text='45',
                   dimstyle='EZDXF', dxfattribs={'layer': '寸法'}).render()    # 実測 50 に 45 と上書き
msp.add_linear_dim(base=(0, -20), p1=(0, 0), p2=(100, 0), text='<> (参考)',
                   dimstyle='EZDXF', dxfattribs={'layer': '寸法'}).render()    # 実測値＋文字
msp.add_diameter_dim(center=(50, 25), radius=10, angle=45, text='%%c20',
                     dimstyle='EZDXF', dxfattribs={'layer': '寸法'}).render()  # 固定文字（値は一致）
msp.add_text('部品名：ベースプレート', height=3.5, dxfattribs={'layer': '外形'}).set_placement((0, 80))
doc.saveas('check_sample.dxf')
```

## 寸法の数字の書き換えを見つける

`DIMENSION` エンティティの `text` 属性には、表示する文字が入ります。空文字か `<>` なら実測値がそのまま表示され、`<>` を含む文字なら実測値の前後に文字が付きます。それ以外の文字が入っていれば、実測値の代わりにその文字が表示されています。

実測値は `get_measurement()` で取れます。表示される桁数は寸法スタイルの `dimdec` で決まるので、`dim.override().get('dimdec', 2)` で個別の上書きを含めた値を読み、その桁で比べます。

```python
import math, re
import ezdxf

def check_dimensions(msp):
    for dim in msp.query('DIMENSION'):
        text = dim.dxf.get('text', '')
        meas = dim.get_measurement()
        if isinstance(meas, ezdxf.math.Vec3):   # 座標寸法は対象外
            continue
        if dim.dimtype in (2, 5):               # 角度寸法はラジアンで返る
            meas = math.degrees(meas)
        dec = dim.override().get('dimdec', 2)
        if text in ('', '<>') or '<>' in text:
            continue
        nums = re.findall(r'[-+]?\d+(?:\.\d+)?', text.replace('%%c', ''))
        if not any(abs(float(n) - meas) < 10 ** -dec / 2 + 1e-9 for n in nums):
            print(f"寸法 #{dim.dxf.handle}: 文字 '{text}' が実測 {meas:g} と不一致")
        else:
            print(f"寸法 #{dim.dxf.handle}: 文字を固定で上書き '{text}'（実測 {meas:g} と一致）")
```

`%%c` は直径記号（φ）の制御コードなので、数字を取り出す前に除いています。

値が一致していても文字を固定している寸法は、あとで形状を変えたときに数字が追従しません。そのため一致した場合も報告しています。

## 長さ 0 の線と重複線を見つける

`LINE` の始点と終点を比べ、一致していれば長さ 0 とします。重複は、端点を小数 6 桁に丸め、始点と終点の順序をそろえたものをキーにして数えます。

```python
from collections import Counter

def check_lines(msp):
    seen = Counter()
    for ln in msp.query('LINE'):
        s, e = ln.dxf.start, ln.dxf.end
        if s.isclose(e, abs_tol=1e-9):
            print(f"線 #{ln.dxf.handle}: 長さ 0（レイヤ {ln.dxf.layer}）")
            continue
        key = tuple(sorted([tuple(round(c, 6) for c in s), tuple(round(c, 6) for c in e)]))
        seen[key] += 1
        if seen[key] == 2:
            print(f"線 #{ln.dxf.handle}: 同じ位置に重複（レイヤ {ln.dxf.layer}）")
```

ここでは `LINE` だけを対象にしています。ポリラインの一部と重なる線や、一部だけ重なる線は見つけられません。

## 単位とレイヤ 0 を確認する

図面の単位はヘッダーの `$INSUNITS` に入っています。`ezdxf.units.unit_name()` で名前に変換できます。

```python
from ezdxf import units

ins = doc.header.get('$INSUNITS', 0)
if ins != 4:
    print(f"単位: $INSUNITS={ins}（{units.unit_name(ins)}）。mm 図面なら 4 のはず")

n0 = len(msp.query('*[layer=="0"]'))
if n0:
    print(f"レイヤ 0 の図形: {n0} 個")
```

なお R12 で保存すると、ezdxf は `Drawing units ($INSUNITS) are not exported for DXF R12.` と出力し、`$INSUNITS` を書き出しません。R12 では単位の情報を渡せないということです。

## 実行結果

上の 4 つのチェックをまとめたスクリプト `check_dxf.py` を、自作の 2 ファイルと公開サンプル 2 ファイルに実行した結果です。

```
== check_sample.dxf  (AC1032, encoding=cp1252, 図形 11 個)
  - 寸法 #A1: 文字 '45' が実測 50 と不一致
  - 寸法 #BF: 文字を固定で上書き '%%c20'（実測 20 と一致）
  - 線 #8E: 長さ 0（レイヤ 外形）
  - 線 #90: 同じ位置に重複（レイヤ 外形）
  - レイヤ 0 の図形: 1 個
== nounits.dxf  (AC1032, encoding=cp1252, 図形 1 個)
  - 単位: $INSUNITS=0（Unitless）。mm 図面なら 4 のはず
  - レイヤ 0 の図形: 1 個
== ../data/dimensions.dxf  (AC1021, encoding=cp1252, 図形 7 個)
  - レイヤ 0 の図形: 7 個
== ../data/demo.dxf  (AC1032, encoding=cp1252, 図形 40 個)
  - レイヤ 0 の図形: 36 個
```

仕込んだ問題はすべて見つかりました。正常な寸法と `<> (参考)` の寸法は報告されていません。公開サンプルの dimensions.dxf（寸法 2 つ、いずれも文字の上書きなし）と demo.dxf では、レイヤ 0 の図形だけが報告されました。

R2007 以降の DXF（AC1021、AC1032）でも `doc.encoding` は `cp1252` と表示されています。この版のファイルは UTF-8 で書かれるので、この値は日本語の読み書きには影響しません（次の節で確認しています）。

## R12 の DXF の文字コード

R12 の DXF は、ヘッダーの `$DWGCODEPAGE` で宣言した文字コードでテキストを書きます。ezdxf では `doc.encoding` を設定すると、`$DWGCODEPAGE` も合わせて変わります。

```python
d = ezdxf.new('R12'); d.encoding = 'cp932'
d.modelspace().add_text('日本語テキスト', height=3.5)
d.saveas('r12_cp932.dxf')
print(d.header['$DWGCODEPAGE'])   # ANSI_932
```

困るのは、中身は cp932 なのに `$DWGCODEPAGE` が `ANSI_1252` になっているファイルです。上のファイルの宣言だけを書き換えて読むと、次のようになりました。

```
r12_cp932.dxf: encoding=cp932 text='日本語テキスト' 一致=True
r12_wrongcp.dxf: encoding=cp1252 text='“ú–{ŒêƒeƒLƒXƒg' 一致=False
```

この場合は `readfile()` に `encoding` を渡すと、宣言を無視してその文字コードで読みます。

```python
doc = ezdxf.readfile('r12_wrongcp.dxf', encoding='cp932')
# text='日本語テキスト' 一致=True
```

R2018 で保存したファイルには、同じ文字列の UTF-8 のバイト列が含まれ、cp932 のバイト列は含まれていませんでした。受け取った図面で文字化けが出たら、まず版（`doc.dxfversion`）と `$DWGCODEPAGE` を確認するのがよいです。

## 再現方法

サンプルの作成、文字コードの確認、チェックの実行は次のコマンドでまとめて再実行できます。

```bash
./run.sh   # venv 作成、ezdxf==1.4.5 導入、公開サンプル取得（SHA-256 照合）、各スクリプト実行
```

## 参考

- ezdxf ドキュメント: https://ezdxf.readthedocs.io/
- ezdxf（GitHub、MIT）: https://github.com/mozman/ezdxf
- 公開サンプル（再現一式には含めず download.sh で取得）:
  - demo.dxf: https://github.com/gdsestimating/three-dxf （MIT, Copyright (c) 2015 GDS Storefront Estimating）
  - dimensions.dxf: https://github.com/bjnortier/dxf （MIT, Copyright (c) 2014-2018 Ben Nortier）
