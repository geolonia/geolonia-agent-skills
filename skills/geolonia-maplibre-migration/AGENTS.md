# Geolonia MapLibre 移行 クイックリファレンス（エージェント向け）

`SKILL.md` の凝縮版。記述は `@geolonia/maps-core` **v0.10.3**（`maplibre-gl` v6 系）と CDN の `embed/v6`（`@geolonia/embed` v6.4.0、MapLibre GL JS v6.21.0）の時点。詳細は同ディレクトリの `references/` を参照する。

インストール済みの版がここより新しい場合は、この文書ではなく `node_modules/@geolonia/maps-core/dist/npm/index.d.ts` と `node_modules/maplibre-gl/dist/maplibre-gl.d.ts` を正とする。

## 要点

- `GeoloniaMap` は `maplibregl.Map` を継承している。移行は `new maplibregl.Map(...)` を `new GeoloniaMap(...)` に置き換え、スタイルを Geolonia のものにして `apiKey` を渡すこと。`addSource`、`addLayer`、`Marker`、`Popup`、イベント、式はそのまま動く。
- Geolonia のスタイルやタイルを素の `maplibregl.Map` から読み込む使い方はサポートの対象外。スタイルの URL だけを差し替えて済ませない。
- npm の `maplibre-gl` は `@geolonia/maps-core` に移す（`npm install @geolonia/maps-core maplibre-gl@6`）。`maplibre-gl` は v6 系か 5.24.1 以降の v5 系が要り、古い版が入っていると maps-core だけを入れようとしても peer dependency の衝突で失敗する。v6 系では `setWorkerUrl()` が要る。v5 系では要らないが、CSP では `worker-src blob:` を許可する。ESM 専用。
- script タグの MapLibre GL JS は CDN の `embed/v6` に移す（`geolonia.Map`）。MapLibre の `<script>` と `<link>` は消す。worker と CSS は同梱。`<script>` には `async` / `defer` / `type="module"` を付けない。
- `react-map-gl/maplibre` には `@geolonia/maps-react` があるが、API 互換ではない（`center` / `zoom` / `style`、`<Marker lng lat>`）。`maplibre-gl` は v6 系だけ。
- 出典は Geolonia のスタイルの分が自動で出る。自前のデータの出典はソースの `attribution` に書く。

## 対応表（詳細は references/）

| MapLibre GL JS | Geolonia Maps |
| --- | --- |
| `new maplibregl.Map({...})` | `new GeoloniaMap({...})`（`import { GeoloniaMap } from '@geolonia/maps-core'`） |
| `maplibre-gl/dist/maplibre-gl.css` だけ | `maplibre-gl/dist/maplibre-gl.css` と `@geolonia/maps-core/css` |
| `style: { version: 8, sources: { osm: { type: 'raster', ... } } }` | `style: 'geolonia/basic-v2'` など（`style` は文字列だけ）。同じオブジェクトにあった自前のソースとレイヤーは `load` の後に足し直す |
| `style: 'https://tiles.openfreemap.org/...'`、`api.maptiler.com`、`demotiles.maplibre.org` | `style: 'geolonia/basic-v2'` など。その style.json に自前で足したソースとレイヤーは `load` の後に足し直す。配信元の API キーは、ほかのソースにもジオコーディングなど地図以外の機能にも使っていなければ消す |
| ソースの `attribution: '© OpenStreetMap contributors'`（置き換えたベースマップの分） | 消す（Geolonia のスタイルの出典は自動で出る） |
| `attributionControl: { customAttribution: '...' }` | 自前のデータのソースの `attribution` に書く |
| `source: 'openmaptiles'` | 移行先のスタイルのソース ID（`geolonia/basic-v2` では `geolonia`） |
| `addLayer(layer, 'waterway_label')` などの `beforeId` | 移行先のスタイルのレイヤー ID |
| `map.addControl(new NavigationControl())` | 既定で出るので消すか、`navigationControl: false` |
| `<script src=".../maplibre-gl.js">` と `new maplibregl.Map` | `<script src="https://cdn.geolonia.com/embed/v6/embed?geolonia-api-key=...">` と `new geolonia.Map` |
| `import maplibregl from 'maplibre-gl'`（v5 以前） | `import * as maplibregl from 'maplibre-gl'`（v6 に default export は無い） |

## Do not（やってはいけない）

- 素の `maplibregl.Map` に Geolonia のスタイルの URL（`https://cdn.geolonia.com/style/...`）や Geolonia のタイルの URL を渡すコードを提案しない。サポートの対象外で、動作も保証されない。`GeoloniaMap`（CDN では `geolonia.Map`）を使う。
- `GeoloniaMap` の `style` にオブジェクトを渡さない（例外になる）。OpenStreetMap のラスタータイルなどを書いたスタイルのオブジェクトは Geolonia のスタイル名に置き換え、同じオブジェクトにあった自前のソースとレイヤーは `load` の後に `addSource` / `addLayer` で足し直す。
- API キーを渡さないのに `style` を省略しない（既定の Geolonia のスタイルになり、例外になる）。
- Geolonia のスタイルの出典を自分で書き足したり、出典のコントロールを消したり隠したりしない。`attributionControl` のオプションは `GeoloniaMap` では使われない。
- `maplibre-gl` v6 系の npm 版を `setWorkerUrl()` を書かずに使わない。エラーも出ないまま地図が表示されなくなる。
- embed を読み込むページに MapLibre GL JS の `<script>` を残さない。読み込む順番によっては `window.maplibregl` が素の MapLibre に戻る。
- `GeoloniaMap` の既定値を素の `maplibregl.Map` と同じだと思い込まない。ズームのコントロール、Geolonia のロゴ、ローディング表示、ジェスチャ操作（スクロールするページで 2 本指や修飾キーを求める）が既定で有効。`geoloniaControl: false` でもロゴは消えない（v0.10.3 でも位置だけ変えられる）。
- MapLibre の API を Geolonia 用に書き換えようとしない。`GeoloniaMap` は `maplibregl.Map` そのもののメソッドとイベントを持つ。
- Leaflet のコードをこのスキルで移そうとしない。API がまったく違うので、地図の部分を `geolonia-map` スキルで書き直す。
- API キーを公開リポジトリやコミットに直書きしない。
