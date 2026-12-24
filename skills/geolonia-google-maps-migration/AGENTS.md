# Geolonia Google Maps 移行 クイックリファレンス（エージェント向け）

`SKILL.md` の凝縮版。記述は `@geolonia/maps-suite` **v3.0.0** 時点。詳細は同ディレクトリの
`references/` を参照する。

**常に最新版を使う。** インストール済みの版がここより新しい場合は、この文書ではなく
`node_modules/@geolonia/maps-suite/dist/npm/index.d.ts` を正とする。

## 要点

- 移行先は `@geolonia/maps-suite`（`npm install @geolonia/maps-suite "maplibre-gl@$(npm view @geolonia/maps-suite peerDependencies.maplibre-gl)"`）。
  Google Maps 互換クラスを `geolonia.maps.*` として提供する。ESM 専用で、`maplibre-gl` は
  maps-suite が完全一致で固定した版（v3.0.0 では 6.23.1）が必要。worker は同梱されているので設定は要らない。
- CSS はエントリポイントで `import 'maplibre-gl/dist/maplibre-gl.css'` と `import '@geolonia/maps-core/css'` の 2 つを読み込む。
- script タグで Google Maps を読み込んでいるページは、CDN の `maps-suite/v3`（`<script src="https://cdn.geolonia.com/maps-suite/v3/maps-suite.js?key=YOUR-API-KEY">`）に移し、`const { geolonia } = GeoloniaMapsSuite;` で使う。CSS と worker は同梱。`callback=` は無いので、`async` / `defer` / `type="module"` を付けずに読み込み、後に続く `<script>` で地図を作る。
- `@vis.gl/react-google-maps` などの React のラッパーには `@geolonia/maps-react` があるが、Google Maps 互換の API ではない（`center` は `[lng, lat]`、`<Marker lat lng>`、`zoom` は MapLibre GL JS の数え方で Google Maps の値より 1 小さい）。
- ローダーは `import { geolonia } from '@geolonia/maps-suite'`。
  `geolonia.maps.importLibrary()` も使えるが、`geolonia.maps.*` を直接参照する方が
  書き分けが要らず簡単。
- API キーは [app.geolonia.com](https://app.geolonia.com/) のコンソールで発行する
  （組織内に共有デモキーは無い）。プレースホルダーキーでも `geolonia/gsi` 等のベースタイル
  は表示されるため、UI ロジックの動作確認自体は実キー無しでも進められる。
- 図形（クリックと `zIndex` を含む）・マーカーの `label` / `zIndex`・ベクター記号アイコン・
  カメラ操作・GeoJSON（`map.data`）はすべて公式 API がある。
  **古い回避策（自前レイヤーで線を引く・クリックを取る / SVG data URI で丸マーカーや
  文字入りマーカーを作る / `easeTo` に手でまとめる）を新規コードに書かない。**
- `zoom` / `minZoom` / `maxZoom` / `getZoom()` / `setZoom()` は Google Maps と同じ数え方。値を足し引きせずに移す。
  土台の MapLibre GL JS（`map.getGeoloniaMap()`、レイヤーの `minzoom` / `maxzoom`、式の `["zoom"]`）では 1 小さい値になる。
  引いて 0 以下になるレイヤーの `minzoom` / `maxzoom` は書かない（代わりの書き方は `references/api-differences.md`）。
- 土台に降りるときは公開 API を使う（`map.getGeoloniaMap()` / `marker.getMapLibreMarker()` /
  `map.whenReady()`）。

## 対応表（詳細は references/api-differences.md）

| Google Maps | @geolonia/maps-suite |
| ---------------------------------------- | ---------------------------------------------------------------------------------------- |
| `new google.maps.Map(el, opts)` | `new geolonia.maps.Map(el, { ...opts, style, apiKey })` |
| `new google.maps.Marker(opts)` | `new geolonia.maps.Marker(opts)`（ほぼ同じ） |
| `icon: { path: SymbolPath.CIRCLE, ... }` | 同じ書き方でよい（`geolonia.maps.SymbolPath`） |
| `new google.maps.InfoWindow(opts)` | `new geolonia.maps.InfoWindow(opts)`（`content` のみ） |
| `infoWindow.open({ map, anchor })` | 同じ書き方でよい（`open(map, anchor)` も可） |
| `marker.setLabel()` / `setZIndex()` | 同名で使える（`label` / `zIndex` オプションも） |
| `new MarkerClusterer({ map, markers })` | `new geolonia.maps.MarkerClusterer({ map, markers })` |
| `new google.maps.Polyline(...)` | `new geolonia.maps.Polyline(...)`（Polygon / Rectangle / Circle も同様） |
| `polygon.addListener('click', ...)` | 同じ書き方でよい（`e.latLng` / `e.domEvent`）。図形上のクリックで地図の `click` は発火しない |
| `map.data.addListener('click', ...)` | **発火しない**。`map.getGeoloniaMap()` で自前レイヤーを描いて `impl.on('click', layerId, ...)` |
| `map.moveCamera({...})` / `setHeading()` | 同名で使える（`setTilt()` も） |
| `new google.maps.Geocoder()` | `new geolonia.maps.Geocoder()`。日本の住所 → 位置のみ（逆ジオコーディングは無い）。特定できれば結果は 1 件。`componentRestrictions` 等で結果は絞れない |
| `DirectionsService` / `PlacesService` | **存在しない**（`importLibrary("places")` は空オブジェクト） |
| `map.data.addGeoJson(...)` | 同名で使える（`geolonia.maps.Data`。`setStyle` / `toGeoJson` も） |

## Do not（やってはいけない）

- 棚卸し（サービス系 API・`map.data` のクリック・`draggable`/`editable` の有無）をせずに
  移行を始めない。実装の途中で「無い」と気づくと手戻りが大きい。
- `MapOptions` に `mapTypeId` / `restriction` / `fullscreenControl` / `streetViewControl` を
  渡さない（存在しないフィールド）。既定 UI を消すなら `disableDefaultUI: true` で一括指定する。
  `gestureHandling` / `minZoom` / `maxZoom` は使える。
- `require()` で読み込まない（ESM 専用）。`maplibregl.setWorkerUrl()` も書かない（worker は同梱）。
- `maplibre-gl` を版を書かずに入れない。`maplibre-gl` の最新版が maps-suite の固定の版より新しくなると `ERESOLVE` で止まる。`--legacy-peer-deps` や `--force` で固定を外さない（worker と版が食い違い、地図が読み込まれないことがある）。
- `Geocoder` に `location`（逆ジオコーディング）や `placeId` を渡さない。`INVALID_REQUEST` で reject される。
  CSP のあるページでは `https://japanese-addresses-v2.geoloniamaps.com` を `connect-src` に足す。
- `center` / `zoom` の指定漏れを放置しない。既定値は `{ lat: 0, lng: 0 }` / `zoom: 1`（全球）。
  Google Maps と違い、省略してもエラーにならず静かに全球表示になる。
- maps-suite の `zoom` に MapLibre GL JS 向けの補正（`zoom - 1`）を書かない。maps-suite が変換する。v2 で動いていたコードを上げるときだけ値を見直す（`references/api-differences.md` の「ズームレベルの数え方」）。
- 平面表示前提の UI で `threeDimensional` を省略しない。既定で 3D 建物が **ON**。
- `panTo()` と `setZoom()` の間に `await` や `setTimeout` を挟まない。同じ同期処理の中で
  続けて呼べば 1 回のカメラ操作にまとまるが、間が空くとパンが中断される。まとめたいときは
  `moveCamera({ center, zoom })`。
- `Point` / `Size` のインスタンスを後から書き換えない（凍結されている。作り直す）。
- 新規コードに `_getImpl()` / `_whenReady()` を書かない。公開 API の
  `map.getGeoloniaMap()` / `marker.getMapLibreMarker()` / `map.whenReady()` を使う。
  降りる前に、まず公式 API で書けないか確かめる。
- `references/known-gaps.md`（ライブラリ側の既知の制限）を確認せずに「バグかもしれない」
  挙動を延々自前のコードだけデバッグしない。ライブラリ単体の最小再現 HTML で先に切り分ける。
