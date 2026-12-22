---
name: geolonia-maplibre-migration
description: >
  MapLibre GL JS を使ったコードを Geolonia Maps へ移行するときに使用する。
  npm の maplibre-gl で作った地図の @geolonia/maps-core への移行、script タグで読み込んだ MapLibre GL JS から
  Geolonia Maps の CDN 埋め込み（embed/v6）への移行、react-map-gl/maplibre を使ったコードの扱い、
  OpenStreetMap のラスタータイルやほかの配信元のスタイル（OpenFreeMap、MapTiler、MapLibre のデモ用タイルなど）から
  Geolonia のスタイルへの置き換え、"MapLibre で日本の地図をきれいに表示したい" "MapLibre から Geolonia に移行したい"
  "maplibregl.Map で Geolonia のスタイルを使いたい" といったリクエストで呼び出す。
---

# Geolonia MapLibre 移行ガイド

## 概要

Geolonia Maps は MapLibre GL JS を土台にしている。`@geolonia/maps-core` の `GeoloniaMap` は `maplibregl.Map` を継承したクラスで、CDN の `embed/v6` もその上に作られている。そのため、MapLibre GL JS で書いたコードの大部分（`addSource`、`addLayer`、`Marker`、`Popup`、イベント、式）は書き換えずに動く。

移行で手を入れるのは主に次の 3 つ。

- **地図を作るクラス**: `new maplibregl.Map(...)` を `new GeoloniaMap(...)`（CDN では `new geolonia.Map(...)`）に置き換える。
- **配信元に依存するもの**: スタイルの URL、自分で書いていた出典（attribution）、ベースマップのソースやレイヤーの ID を参照しているコード
- **Geolonia Maps 固有の差分**: API キー、`GeoloniaMap` の既定値（コントロール、ジェスチャ操作）、MapLibre v6 の worker 設定

**このスキルの記述は `@geolonia/maps-core` v0.10.3（`maplibre-gl` v6 系）と CDN の `embed/v6`（`@geolonia/embed` v6.4.0、MapLibre GL JS v6.21.0 を同梱）の時点のもの。** インストールした版がこれより新しい場合は、インストール済みパッケージの型定義（`node_modules/@geolonia/maps-core/dist/npm/index.d.ts` と `node_modules/maplibre-gl/dist/maplibre-gl.d.ts`）を正とする。

## まず知っておくこと: Geolonia のスタイルは素の `maplibregl.Map` に渡さない

Geolonia のスタイル（`https://cdn.geolonia.com/style/...` など）やタイルを、素の `maplibregl.Map` や、ほかのライブラリから直接読み込む使い方は、Geolonia Maps のサポートの対象外（[利用のルール](https://docs.geolonia.com/explanation/usage-rules/)）。動作は保証されず、問い合わせにも答えてもらえない。移行は「スタイルの URL を Geolonia のものに差し替える」ことではなく、「地図を作るクラスを `GeoloniaMap` に置き換える」ことで行う。`GeoloniaMap` は `maplibregl.Map` そのものなので、MapLibre の API はそのまま使い続けられる。

## 移行先の選び方

| 移行元のコード | 移行先 |
| --- | --- |
| npm の `maplibre-gl` を `import` している | `@geolonia/maps-core`（`GeoloniaMap` は `maplibregl.Map` を継承）。このスキルの本線 |
| `<script src="https://unpkg.com/maplibre-gl@...">` などで MapLibre GL JS を読み込んでいる | CDN の `embed/v6`（`geolonia.Map`）。差分は [`references/api-differences.md`](references/api-differences.md) の「script タグで読み込んでいる場合」 |
| `react-map-gl/maplibre` を使っている | `@geolonia/maps-react` があるが、`react-map-gl` と API 互換ではない（たとえば `<Map>` は `initialViewState` と `mapStyle` ではなく `center` / `zoom` と `style` を受け取り、`<Marker>` の座標は `longitude` / `latitude` ではなく `lng` / `lat`）。対応表はこのスキルの範囲外なので、パッケージの README を読んで書き換える。`maplibre-gl` は v6 系だけに対応し、worker の設定（下の手順 4）はこちらでも必要 |

## いつ使うか（When to Use This Skill）

- MapLibre GL JS（`maplibregl.*`）で書かれたコードを Geolonia Maps へ移行したい
- OpenStreetMap のラスタータイル、OpenFreeMap、MapTiler、MapLibre のデモ用タイル（`demotiles.maplibre.org`）などで表示している地図を、Geolonia のスタイルに切り替えたい
- MapLibre GL JS で Geolonia のスタイルを使いたい（このスキルの「まず知っておくこと」のとおり、`GeoloniaMap` に置き換える）

次の場合は無理に適用しない:

- 新規実装（MapLibre からの移行ではない）→ [`geolonia-map`](../maps/SKILL.md) スキルを使う
- Mapbox GL JS からの移行 → [`geolonia-mapbox-migration`](../geolonia-mapbox-migration/SKILL.md) スキルを使う
- Google Maps JavaScript API からの移行 → [`geolonia-google-maps-migration`](../geolonia-google-maps-migration/SKILL.md) スキルを使う
- Leaflet で書かれたコードの移行。Leaflet は API がまったく違い、クラスの置き換えでは済まないので、このスキルの範囲外。地図の部分を [`geolonia-map`](../maps/SKILL.md) スキルで新しく書き直す

## 移行手順（npm の maplibre-gl から @geolonia/maps-core へ）

1. **棚卸し（最初にやる）**: 次の文字列でコードを検索し、置き換えが要るものを洗い出す。
   - `new maplibregl.Map`、`new Map(`（`maplibre-gl` から `Map` を名前付きで import している場合）
   - `style:` に渡している URL かオブジェクト（`tile.openstreetmap.org`、`tiles.openfreemap.org`、`api.maptiler.com`、`demotiles.maplibre.org` など）
   - `attribution`、`attributionControl`、`customAttribution`
   - `source: 'openmaptiles'` などベースマップのソース ID、`'source-layer'`、`addLayer` の第 2 引数（`beforeId`）
   - `setWorkerUrl`、`addProtocol`、`package.json` の `maplibre-gl` の版
2. **インストール**: `npm install @geolonia/maps-core maplibre-gl@6`。`maplibre-gl` は peer dependency で、v6 系（または 5.24.1 以降の v5 系）が要る。それより古い版が `package.json` に入っていると、`@geolonia/maps-core` だけを入れようとしても peer dependency の衝突で失敗するので、このように同じコマンドで上げる（コードの書き換えは手順 3）。WebGL 1 しか使えない端末も対象にするなら v5 系（`maplibre-gl@5`）を選べる。どちらにするかはインストール時に決まり、実行時には切り替わらない。v5 では手順 4 の worker の設定は要らないが、worker は Blob URL から動くので、Content-Security-Policy を設定しているページでは `worker-src blob:` を許可する。どちらも **ESM 専用**（`require()` では読めない）。
3. **古い MapLibre GL JS から上げる場合**: v6 には default export が無いので、`import maplibregl from 'maplibre-gl'` は `import * as maplibregl from 'maplibre-gl'` か名前付きの import に書き換える。そのほかの戻り値やオプションの違いは [`references/api-differences.md`](references/api-differences.md) の「古い MapLibre GL JS から上げる場合」と、MapLibre の [v5 から v6 への移行ガイド](https://maplibre.org/maplibre-gl-js/docs/guides/v5-to-v6-migration-guide/)を読む。
4. **worker の設定**: `maplibre-gl` v6 は worker を実際の URL から読み込むので、多くのバンドラでは最初の地図を作る前に `setWorkerUrl()` が必要。これを忘れると、エラーも出ずに地図がいつまでも表示されない。すでに `setWorkerUrl()` を書いているなら、そのまま残す。バンドラごとの書き方は [`references/api-differences.md`](references/api-differences.md)。
5. **地図の初期化**: `new maplibregl.Map({...})` を `new GeoloniaMap({...})` に置き換える。`import { GeoloniaMap } from '@geolonia/maps-core'` を足し、CSS は `maplibre-gl/dist/maplibre-gl.css` に加えて `@geolonia/maps-core/css` も読み込む。`Marker`、`Popup`、`NavigationControl` などのクラスは `maplibre-gl` からの import のままでよい。
6. **スタイルと API キー**: `style` を Geolonia のスタイル（`'geolonia/basic-v2'` など）にし、`apiKey` を渡す。API キーは [app.geolonia.com](https://app.geolonia.com/) のコンソールで発行する。`style` を省略すると既定の Geolonia のスタイルになり、API キーが無いと例外になる。`style` は文字列しか受け付けないので、`{ version: 8, sources: { osm: { type: 'raster', ... } }, layers: [...] }` のようにスタイルをオブジェクトで書いていた場合は、そのオブジェクトを Geolonia のスタイル名に置き換える。自前のソースとレイヤー（GeoJSON など）も同じオブジェクトに書いていた場合は、ベースマップのソースとレイヤーだけを外し、自前のものは `map.on('load', ...)` の中で `addSource` / `addLayer` で足し直す（オブジェクトごと置き換えると自前のものも消える）。ほかの配信元の style.json の URL を置き換える場合も、その style.json に自前で足したソースとレイヤー（配信元の編集画面で足したものなど）があれば、同じように取り出して足し直す。自前のスタイルのオブジェクトを使い続ける場合の扱いは [`references/style-replacement.md`](references/style-replacement.md)。
7. **出典の表示を整理する**: Geolonia のスタイルの出典は自動で表示される。OpenStreetMap のラスタータイルなどのために自分で書いていた出典は、そのソースと一緒に消す。`attributionControl` のオプション（`customAttribution` など）は `GeoloniaMap` では使われないので、残したい出典は、そのデータのソースの `attribution` に書く（[`references/style-replacement.md`](references/style-replacement.md)）。出典のコントロールを消したり隠したりしない。
8. **ベースマップを参照しているコードを直す**: ベースマップのソース ID はスタイルごとに違う（`geolonia/basic-v2` では `geolonia`、OpenFreeMap のスタイルでは `openmaptiles`）。移行前のスタイルのソースを参照して足していたレイヤーは、移行先のスタイルの `map.getStyle().sources` で ID を確かめて `source` を書き換える。`addLayer(layer, beforeId)` の `beforeId` も、移行先のスタイルのレイヤー ID に合わせる。自前の GeoJSON やタイルから作ったレイヤーはそのまま動く（[`references/style-replacement.md`](references/style-replacement.md)）。
9. **既定値の違いを確認する**: `GeoloniaMap` は既定でズームのコントロール、Geolonia のロゴ、ローディング表示、スクロールするページでのジェスチャ操作（地図を動かすのに 2 本指や修飾キーを求める）が有効。自分で `map.addControl(new NavigationControl())` していたら、既定のものと二重になるので、どちらかを消す。ロゴ以外は `false` を渡せば消せる。Geolonia のロゴは v0.10.3 でも `geoloniaControl: false` では消えず、表示位置だけ変えられる。
10. **ビルド・動作確認**: ブラウザで地図が表示され、右下に Geolonia のスタイルの出典が出ること、自前のレイヤー、マーカー、ポップアップ、クリックイベントが動くことを確かめる。地図が真っ白なままでエラーも出ない場合は、まず手順 4 の worker の設定を疑う（`maplibre-gl` v6 系の場合）。

## 手を動かす前に知っておくべきこと

- 置き換えるのは地図を作るクラスとスタイルだけで、MapLibre の API を Geolonia 用に書き換えようとしない。`GeoloniaMap` は `maplibregl.Map` のメソッドとイベントをすべて持つ。
- npm の `@geolonia/maps-core` も CDN の `embed/v6` も、通常は MapLibre GL JS v6 系の上で動く（`embed/v6` は内部で `@geolonia/maps-core` を使っている）。CDN 版は WebGL 1 しか使えない端末では v5 系の版に自動で切り替わる。npm 版（v6 系）はバンドラと worker の設定が要り、CDN 版は `<script>` 1 行で worker も同梱されている。
- `GeoloniaMap` は `pmtiles://` のプロトコルを最初の地図を作るときに自動で登録する。最初の地図を作る前に自分で `addProtocol('pmtiles', ...)` を呼んでいた場合は、その登録は maps-core の登録で上書きされる（`addProtocol` は後から呼んだほうが残る）。
- API キーを公開リポジトリやコミットに直書きしない。

## リファレンス

- [`references/api-differences.md`](references/api-differences.md): インストールと import、worker の設定、古い MapLibre GL JS から上げる場合、`GeoloniaMap` の既定値、script タグで読み込んでいる場合の差分
- [`references/style-replacement.md`](references/style-replacement.md): 置き換え前のスタイルの種類ごとの扱い、出典の表示、ベースマップのソースとレイヤーの ID

## 関連スキル

- [`geolonia-map`](../maps/SKILL.md): 移行後の実装で Embed API / JavaScript API / ジオコーディングを使う際の一般的なガイド
- [`geolonia-mapbox-migration`](../geolonia-mapbox-migration/SKILL.md): Mapbox GL JS からの移行。`GeoloniaMap` のオプションの一覧と、`setStyle()` でスタイルを差し替えるときの手順も、こちらの `references/api-differences.md` にある
- [`geolonia-google-maps-migration`](../geolonia-google-maps-migration/SKILL.md): Google Maps JavaScript API からの移行
