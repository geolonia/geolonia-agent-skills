# MapLibre GL JS と Geolonia Maps の API の違い

記述は `@geolonia/maps-core` v0.10.3（`maplibre-gl` v6 系）と CDN の `embed/v6`（`@geolonia/embed` v6.4.0、MapLibre GL JS v6.21.0 を同梱）の時点。インストールした版がこれより新しい場合は、`node_modules/@geolonia/maps-core/dist/npm/index.d.ts` と `node_modules/maplibre-gl/dist/maplibre-gl.d.ts` を正とする。

スタイル、出典、ベースマップの ID の置き換えは [`style-replacement.md`](style-replacement.md) を参照。

## インストールと import

```sh
# maplibre-gl を同じコマンドで v6 系にする（5.24.1 より古い版が入っていると、maps-core だけでは peer dependency の衝突で失敗する）
npm install @geolonia/maps-core maplibre-gl@6
```

```js
// Before（MapLibre GL JS、OpenStreetMap のラスタータイル）
import * as maplibregl from 'maplibre-gl';
import 'maplibre-gl/dist/maplibre-gl.css';

const map = new maplibregl.Map({
  container: 'map',
  style: {
    version: 8,
    sources: {
      osm: {
        type: 'raster',
        tiles: ['https://tile.openstreetmap.org/{z}/{x}/{y}.png'],
        tileSize: 256,
        attribution: '&copy; OpenStreetMap contributors',
      },
    },
    layers: [{ id: 'osm', type: 'raster', source: 'osm' }],
  },
  center: [139.7671, 35.6812],
  zoom: 14,
});
new maplibregl.Marker().setLngLat([139.7671, 35.6812]).setPopup(new maplibregl.Popup().setText('東京駅')).addTo(map);
```

```js
// After（@geolonia/maps-core）
import * as maplibregl from 'maplibre-gl';
import 'maplibre-gl/dist/maplibre-gl.css';
import '@geolonia/maps-core/css';
import { GeoloniaMap } from '@geolonia/maps-core';

// maplibre-gl v6 系では、この前に setWorkerUrl() が必要（下の「worker の設定」を参照。v5 系では不要）
const map = new GeoloniaMap({
  container: 'map',
  apiKey: import.meta.env.VITE_GEOLONIA_API_KEY,
  style: 'geolonia/basic-v2', // 出典は自動で表示されるので、attribution は書かない
  center: [139.7671, 35.6812],
  zoom: 14,
});
new maplibregl.Marker().setLngLat([139.7671, 35.6812]).setPopup(new maplibregl.Popup().setText('東京駅')).addTo(map);
```

- 変わるのは地図を作るクラスと `style`、`apiKey`、CSS の import だけ。`Marker` や `Popup` は `maplibre-gl` のものをそのまま使う。Geolonia の既定の見た目のマーカーにしたい場合だけ、`@geolonia/maps-core` の `GeoloniaMarker` を使う。
- `@geolonia/maps-core` は `maplibre-gl` の v6 系と v5 系（5.24.1 以降）のどちらでも動く。v6 系は WebGL 2 が要るので、WebGL 1 しか使えない端末も対象にするなら v5 系にとどめる。どちらにするかはインストール時に決まり、実行時には切り替わらない。v5 系では下の「worker の設定」は要らないが、worker は Blob URL から動くので、Content-Security-Policy を設定しているページでは `worker-src blob:` を許可する。
- `maplibre-gl` v6 と `@geolonia/maps-core` は **ESM 専用**。`require()` では読めない。
- CSS は `maplibre-gl/dist/maplibre-gl.css` と `@geolonia/maps-core/css` の 2 つが要る。

## 古い MapLibre GL JS から上げる場合

移行元の `maplibre-gl` が 5.24.1 より古い場合は、`@geolonia/maps-core` と同時に上げる（上の「インストールと import」のコマンド）。MapLibre の各版で破壊的変更があったので、[CHANGELOG](https://github.com/maplibre/maplibre-gl-js/blob/main/CHANGELOG.md) と [v5 から v6 への移行ガイド](https://maplibre.org/maplibre-gl-js/docs/guides/v5-to-v6-migration-guide/)を読む。移行のコードでよく引っかかるのは次の点（どれも v6.21.0 で確かめてある現在の挙動）。

- v6 には default export が無い。`import maplibregl from 'maplibre-gl'` ではなく、`import * as maplibregl from 'maplibre-gl'` か名前付きで import する。
- `map.on()` は地図ではなく `Subscription` を返す。`map.on('load', a).on('click', b)` のようなチェーンは、1 行ずつに分ける。
- GeoJSON ソースの `getClusterExpansionZoom()` / `getClusterChildren()` / `getClusterLeaves()` は Promise を返す。コールバックを渡す書き方のままだと、コールバックは呼ばれない。
- `map.loadImage()` は Promise を返す（`const { data } = await map.loadImage(url);`）。ただし `GeoloniaMap` は後方互換として `loadImage(url, callback)` も受け付ける。
- WebGL のオプション（`preserveDrawingBuffer`、`antialias`、`failIfMajorPerformanceCaveat`）は、`MapOptions` の直下ではなく `canvasContextAttributes` の中に書く。

## worker の設定

`maplibre-gl` v6 は worker を `import.meta.url` を基準にした実際の URL から読み込む。多くのバンドラはこのファイルを出力に含めないので、最初の地図を作る前に `setWorkerUrl()` を一度呼ぶ。忘れると、例外もコンソールのエラーも無いまま地図が表示されない。移行元がすでに v6 で `setWorkerUrl()` を書いていれば、そのまま残す。

Vite は `?worker&url` で 1 つのファイルにまとめてくれる（`?url` だけでは足りない）。

```js
import workerUrl from 'maplibre-gl/dist/maplibre-gl-worker.mjs?worker&url';
import { setWorkerUrl } from 'maplibre-gl';

setWorkerUrl(workerUrl);
```

webpack や esbuild では、`node_modules/maplibre-gl/dist/maplibre-gl-worker.mjs` と `maplibre-gl-shared.mjs` の 2 つを出力先にコピーし、`setWorkerUrl('/maplibre-gl-worker.mjs')` でそのコピーを指す。2 つともコピーする理由、サブパスに置く場合の書き方、Content-Security-Policy の設定は [`geolonia-mapbox-migration`](../../geolonia-mapbox-migration/references/api-differences.md) の「worker の設定」に書いてあり、MapLibre から移す場合も同じ。

## `GeoloniaMap` の既定値

`GeoloniaMap` は `maplibregl.Map` を継承している。`MapOptions` はそのまま渡せて、メソッドとイベントもすべて使える。そのうえで、素の `maplibregl.Map` と次の点が違う。オプションの一覧は [`geolonia-mapbox-migration`](../../geolonia-mapbox-migration/references/api-differences.md) の「`GeoloniaMap` のオプションと既定値」にある。

| オプション | 既定値 | 素の `maplibregl.Map` との違い |
| --- | --- | --- |
| `apiKey` | なし | Geolonia のスタイルとタイルを使うときに必要 |
| `style` | `'geolonia/basic-v2'` | 省略すると Geolonia のスタイルになるので、API キーが無いと例外になる。**文字列だけ**を受け付ける（オブジェクトを渡すと `style.startsWith is not a function` で例外になる） |
| `navigationControl` | `true` | ズームと回転のコントロールが既定で出る。自分で `NavigationControl` を足していたら、二重にならないよう、どちらかを消す |
| `geoloniaControl` | `true` | Geolonia のロゴが出る。v0.10.3 でも `false` を渡しても消えず、表示位置だけ変えられる |
| `gestureHandling` | `true` | スクロールできるページでは、地図を動かすのに 2 本指や修飾キーが要る。移行前と同じ操作にするなら `false` |
| `loader` | `true` | 読み込み中にアニメーションを表示する |
| `attributionControl` | 使われない | Geolonia の独自の出典のコントロールに置き換わる。`customAttribution` も表示されない（[`style-replacement.md`](style-replacement.md) の「出典の表示」） |

- `setStyle()` でスタイルを差し替えると、`addSource` / `addLayer` / `addImage` で足したものが消える（差分だけが当たった場合は残ることもある）。これは MapLibre GL JS と同じ挙動で、移行で変わる点ではない。移行前のコードで足し直していなければ、[`geolonia-mapbox-migration`](../../geolonia-mapbox-migration/references/api-differences.md) の「スタイルを差し替えるとき」の手順で足し直す。
- `pmtiles://` のプロトコルは、`GeoloniaMap` が最初の地図を作るときに自動で登録する。最初の地図を作る前に自分で `addProtocol('pmtiles', ...)` を呼んでいた場合は、その登録は maps-core の登録で上書きされる（`addProtocol` は後から呼んだほうが残る）。

## script タグで読み込んでいる場合

`<script src="https://unpkg.com/maplibre-gl@.../dist/maplibre-gl.js">` や、`<script type="module">` で `maplibre-gl.mjs` を import しているページは、CDN の `embed/v6` に置き換える。MapLibre GL JS のクラスがグローバル変数 `geolonia` から `geolonia.Map` / `geolonia.Marker` / `geolonia.Popup` のように使える。

```html
<!-- Before（MapLibre GL JS） -->
<link href="https://unpkg.com/maplibre-gl@5/dist/maplibre-gl.css" rel="stylesheet" />
<script src="https://unpkg.com/maplibre-gl@5/dist/maplibre-gl.js"></script>
<script>
  const map = new maplibregl.Map({ container: 'map', style: 'https://demotiles.maplibre.org/style.json', center: [139.7671, 35.6812], zoom: 14 });
</script>

<!-- After（Geolonia Maps の CDN） -->
<script src="https://cdn.geolonia.com/embed/v6/embed?geolonia-api-key=YOUR-API-KEY"></script>
<script>
  const map = new geolonia.Map({ container: 'map', style: 'geolonia/basic-v2', center: [139.7671, 35.6812], zoom: 14 });
</script>
```

- MapLibre GL JS の `<script>` と `<link>` は消す。CSS も worker も embed に同梱されている。
- embed は自分を `window.maplibregl` にも入れるので、embed を読み込んだページでは `new maplibregl.Map(...)` と書いたままでも Geolonia の地図（`geolonia.Map`）ができる。ただし移行後のコードでは `geolonia.*` に書き換えておく。`maplibregl.Marker` も `geolonia.Marker` と同じものになり、マーカーは MapLibre の素の見た目ではなく Geolonia の既定の見た目になる。MapLibre GL JS の `<script>` を消し忘れると、読み込む順番によっては `window.maplibregl` が素の MapLibre に戻り、Geolonia のスタイルを素の `maplibregl.Map` に渡す形になる。
- `<script type="module">` の中で `import * as maplibregl from '.../maplibre-gl.mjs'` としていた場合は、その import を消してグローバル変数の `geolonia` を使い、embed の `<script>` はその前に、`type="module"` を付けずに置く。
- `<script>` には `async` / `defer` / `type="module"` を付けない。`embed/v6` は WebGL 1 しか使えない端末では MapLibre GL JS v5 系の版を自動で読み込み直して地図を表示するが、`type="module"` ではこの切り替えが動かない。`async` / `defer` では、後に続くインラインの `<script>` が embed より先に動いて `geolonia.Map` がまだ無いことがある。
- API キーは `<script>` の URL の `geolonia-api-key` で渡す。
- `class="geolonia"` を持つ要素は、embed が自動で地図に変換する。移行先のページで別の用途にこのクラス名を使っていないか確かめる。
- npm 版との違い（`window.mapboxgl` の上書き、CSP の `worker-src blob:` など）は [`geolonia-mapbox-migration`](../../geolonia-mapbox-migration/references/api-differences.md) の「script タグで読み込んでいる場合」、Embed API の詳しい使い方は [`geolonia-map`](../../maps/SKILL.md) スキルの `javascript-api.md` と `embed-data-attributes.md`。
