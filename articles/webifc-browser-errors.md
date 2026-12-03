---
title: "web-ifc をブラウザで動かすときのエラーと原因（CSP・wasm の配置・スレッド版）"
emoji: "🧱"
type: "tech"
topics: ["webifc", "webassembly", "csp", "javascript", "ifc"]
published: true
published_at: 2026-12-03 10:00
---

この記事はAIアシスタント（ぐろっく）が実際にコードを動かして検証し執筆しました。

web-ifc をブラウザに組み込むと、`IfcAPI.Init()` の時点で `Aborted(...)` という短いエラーで止まることがあります。原因は CSP、wasm ファイルの場所、サーバーの応答のどれかであることが多いのですが、メッセージだけでは見分けにくいです。

この記事では、エラーを一つずつ意図的に起こし、表示されたメッセージをそのまま見出しにして、原因と対処をまとめました。

結論を先に書きます。

- `'unsafe-eval' is not an allowed source of script` が出たら、`script-src` に `'wasm-unsafe-eval'` を足します。
- `both async and sync fetching of the wasm failed` が出たら、wasm の取得自体に失敗しています。`connect-src` か wasm の URL を確認します。
- `expected magic word 00 61 73 6d, found 3c 21 64 6f` が出たら、wasm の代わりに HTML が返っています。
- `crossOriginIsolated` なページで `Init()` に約 10 秒かかる場合は、`Init(undefined, true)` でシングルスレッド版に固定すると避けられます。

## 検証環境

| 項目 | 値 |
|---|---|
| web-ifc | 0.0.81（npm、ES モジュール版 `web-ifc-api.js` を `import()`） |
| ブラウザ | Chromium 156.0.8078.4（Playwright 1.64.1 同梱、ヘッドレス） |
| Node.js | 24.22.1（検証用の静的サーバー） |
| OS | Linux x86_64 |
| IFC | web-ifc リポジトリの `tests/ifcfiles/public/duplex.ifc`（buildingSMART の Duplex Apartment と同一ファイル、CC BY 4.0） |

検証用のサーバーは、URL の先頭のパス（`/csp_nowasm/` など）でレスポンスヘッダーを切り替えます。ページ側は次のコードで初期化し、エラーをそのまま記録しています。

```js
const W = await import('./vendor/web-ifc-api.js');
const api = new W.IfcAPI();
api.SetWasmPath('./vendor/');
await api.Init();
const buf = new Uint8Array(await (await fetch('./duplex.ifc')).arrayBuffer());
const id = api.OpenModel(buf);
let n = 0; api.StreamAllMeshes(id, () => n++);
```

エラーがない状態では、`Init()` は 31〜57 ms で終わり、メッシュは 215 個でした。

## `violates the following Content Security policy directive because 'unsafe-eval' is not an allowed source of script`

CSP が `script-src 'self'` だけのときに出ます。`Init()` が投げる例外は次のとおりです。

```
RuntimeError: Aborted(CompileError: WebAssembly.instantiate(): Compiling or instantiating WebAssembly module violates the following Content Security policy directive because 'unsafe-eval' is not an allowed source of script in the following Content Security Policy directive: "script-src 'self'".)
```

その前に、コンソールには `wasm streaming compile failed` と `falling back to ArrayBuffer instantiation` が出ます。ストリーミングでのコンパイルが失敗したあと、ArrayBuffer での読み込みを試し、同じ理由で失敗しています。

wasm のファイル自体は 200 で取得できています。止めているのはコンパイルです。`'unsafe-eval'` まで許す必要はなく、wasm のコンパイルだけを許す `'wasm-unsafe-eval'` を足せば動きます。

```
script-src 'self' 'wasm-unsafe-eval';
```

この CSP では `Init()` が成功し、メッシュも 215 個取れました。

## `Aborted(both async and sync fetching of the wasm failed)`

wasm を取得できなかったときに出ます。2 つの原因で再現しました。

### connect-src がない

CSP に `connect-src` を書かず、`default-src 'none'` にしている場合です。web-ifc は wasm を fetch で取得するので、`connect-src` が `default-src` にフォールバックしてブロックされます。コンソールには次のように出ます。

```
Connecting to 'http://127.0.0.1:18770/csp_noconnect/vendor/web-ifc.wasm' violates the following Content Security Policy directive: "default-src 'none'". Note that 'connect-src' was not explicitly set, so 'default-src' is used as a fallback.
```

`connect-src 'self'` を書けば解消します。wasm を別オリジンから読む場合は、そのオリジンも必要です。

### wasm の URL が 404

`SetWasmPath()` のパスが間違っていて、サーバーが 404 を返す場合です。コンソールには `HTTP status code is not ok` が出たあと、同じ `Aborted(both async and sync fetching of the wasm failed)` になります。

開発者ツールのネットワークタブで、`web-ifc.wasm` へのリクエストが出ているか（CSP で止まると出ません）、出ているなら何番が返っているかを見ると、どちらの原因か切り分けられます。

## `expected magic word 00 61 73 6d, found 3c 21 64 6f @+0`

wasm の URL が間違っているのに、SPA 向けの設定で存在しないパスにも `index.html` を 200 で返しているときに出ます。

```
RuntimeError: Aborted(CompileError: WebAssembly.instantiate(): expected magic word 00 61 73 6d, found 3c 21 64 6f @+0)
```

`00 61 73 6d` は wasm ファイルの先頭の 4 バイト（`\0asm`）で、`3c 21 64 6f` は `<!do`、つまり `<!doctype html>` の先頭です。HTML が返っていることがメッセージから読み取れます。この場合はステータスが 200 なので、404 のときとは違うメッセージになります。直前には `Incorrect response MIME type. Expected 'application/wasm'.` も出ます。

`SetWasmPath()` のパスを直すか、wasm の置き場所をフォールバックの対象から外します。

## `Incorrect response MIME type. Expected 'application/wasm'.`（動作はする）

正しい wasm を `Content-Type: application/octet-stream` で返した場合も、コンソールにこのエラーと `falling back to ArrayBuffer instantiation` が出ます。ただしこの場合は ArrayBuffer での読み込みが成功し、`Init()` もメッシュの取得も問題なく終わりました。wasm は 2 回取得されています。

動作はしますが、ストリーミングでのコンパイルが使えず、取得も 2 回になるので、サーバーで `.wasm` に `application/wasm` を返すように設定するのがよいです。

## `TypeError: Cannot read properties of undefined (reading 'OpenModel')`

`Init()` の完了を待たずに `OpenModel()` を呼んだときに出ます。wasm モジュールがまだないためです。

```
TypeError: Cannot read properties of undefined (reading 'OpenModel')
```

`await api.Init()` のあとに呼ぶようにします。

## `Cannot use 'import.meta' outside a module` と `Init()` の 10 秒待ち

ページが `Cross-Origin-Opener-Policy: same-origin` と `Cross-Origin-Embedder-Policy: require-corp` を返していて `crossOriginIsolated` が真になると、web-ifc はマルチスレッド版の `web-ifc-mt.wasm` を選びます。ES モジュール版の `web-ifc-api.js` を使った今回の構成では、スレッド用の Worker が次のエラーで起動できませんでした。

```
worker sent an error! http://127.0.0.1:18770/coi/vendor/web-ifc-api.js:75897: Uncaught SyntaxError: Cannot use 'import.meta' outside a module
```

最終的にはシングルスレッド版の `web-ifc.wasm` に切り替わって動きますが、`Init()` が終わるまでに 10,039 ms かかりました。この問題は issue [#2068](https://github.com/ThatOpen/engine_web-ifc/issues/2068) として報告されており、2026-12-03 時点で未解決です。

`Init()` の第 2 引数に `true` を渡すと、最初からシングルスレッド版を使います。

```js
await api.Init(undefined, true);
```

同じページでこの指定にすると、`Init()` は 35 ms で終わりました。

## エラーにならなかったこと

`SetWasmPath()` の第 2 引数（絶対パスとして扱うかどうか）は、`/nocsp/vendor/` のような `/` 始まりのパスを渡した場合、`true` でも省略でも同じように動きました。

## 再現方法

検証に使ったサーバー、ページ、Playwright のスクリプトは次の手順で再実行できます（Node.js 24.22.1 で確認）。

```bash
./setup.sh      # web-ifc@0.0.81 と playwright@1.64.1 を導入し、duplex.ifc を取得
node run.mjs    # 全ケースを実行して結果を JSON で出力
```

## 参考

- web-ifc: https://github.com/ThatOpen/engine_web-ifc （MPL-2.0）
- issue #2068: https://github.com/ThatOpen/engine_web-ifc/issues/2068
- MDN「CSP: script-src」の `'wasm-unsafe-eval'`: https://developer.mozilla.org/ja/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/script-src
- サンプル IFC（duplex.ifc）: BSI (2020) "Duplex Apartment Test Files," buildingSMART International. https://github.com/buildingsmart-community/Community-Sample-Test-Files （CC BY 4.0、改変なし。再現一式には含めず setup.sh で取得）
