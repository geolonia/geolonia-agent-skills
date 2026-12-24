# Google Maps と @geolonia/maps-suite の細かい API の違い

記述は `@geolonia/maps-suite` v3.0.0 時点。**常に最新版を使い、インストール済みの版が
これより新しい場合は `node_modules/@geolonia/maps-suite/dist/npm/index.d.ts` を正とする。**

見た目は「ほぼ同じ」だが、そのまま移植すると壊れる細部をまとめる。「存在しない機能」は
[`known-gaps.md`](known-gaps.md) を参照。

## インストールと読み込み

```sh
npm install @geolonia/maps-suite "maplibre-gl@$(npm view @geolonia/maps-suite peerDependencies.maplibre-gl)"
```

- `maplibre-gl` は peer dependency で、maps-suite に同梱される worker と同じ版に**完全一致で固定**されている（v3.0.0 では `6.23.1`）。worker とメインスレッドがやり取りするクラスの集合は minor 版の間でも変わることがあり、版が違うと地図が読み込まれないことがあるため。固定の版はリリースごとに変わるので、上のように `npm view` で取り出して指定する。
- `maplibre-gl` の版を書かずに `npm install @geolonia/maps-suite maplibre-gl` とすると、`maplibre-gl` の最新版が固定の版より新しくなった時点で `ERESOLVE` で止まる。v5 以前など別の版が入っているプロジェクトも、上のコマンドで固定の版に揃う。maps-suite を上げるときも、同じコマンドを実行し直す。
- 理由があって maps-suite の版を固定する場合は、`npm view` にも同じ版を指定する（`npm install @geolonia/maps-suite@3.0.0 "maplibre-gl@$(npm view @geolonia/maps-suite@3.0.0 peerDependencies.maplibre-gl)"`）。`npm view @geolonia/maps-suite` は最新版の peer を返すので、固定した版の peer と違うと `ERESOLVE` で止まる。固定する版は v3.0.0 以降にする。v2 はズームの数え方が違う（下の「ズームレベルの数え方」）。
- パッケージは **ESM 専用**。`require('@geolonia/maps-suite')` では読めないので、
  `import` で読み込む（CommonJS のコードは移行時に ESM へ書き換える）。
- MapLibre の worker はパッケージに同梱されていて、最初の `Map` を作る前に自動で設定される。
  `maplibregl.setWorkerUrl()` を書く必要は無い。worker は Blob URL から動くので、
  Content-Security-Policy を設定しているページでは `worker-src blob:` を許可する。
- CSS は、アプリのエントリポイントで次の 2 つを必ず読み込む。どちらかが欠けると、コントロールやポップアップ、読み込み中の表示などの見た目が崩れる。`@geolonia/maps-core/css`（maps-suite の依存の `@geolonia/maps-core` の CSS）は maps-suite が読み込まない。これが無いと、読み込み中の表示やエラーの表示などに見た目が付かない。

  ```js
  import 'maplibre-gl/dist/maplibre-gl.css';
  import '@geolonia/maps-core/css';
  ```

  `@geolonia/maps-core` は maps-suite の依存として入る。依存を巻き上げない pnpm などで `@geolonia/maps-core/css` が解決できない場合は、`@geolonia/maps-core` も直接インストールする（版は `npm ls @geolonia/maps-core` で maps-suite が使っている版に合わせる）。
- `--legacy-peer-deps` や `--force` で固定と違う版の `maplibre-gl` が入ると、両方の版を示す警告がコンソールに出る。版の組み合わせによっては地図が読み込まれず、`can't deserialize unregistered class` などのエラーが出る。警告が示す版の `maplibre-gl` を入れ直す。

## モジュールの取得方法

```js
// Before（Google Maps）
import { setOptions, importLibrary } from '@googlemaps/js-api-loader';
setOptions({ key: API_KEY, v: 'weekly' });
const { Map } = await importLibrary('maps');
```

`@geolonia/maps-suite` の npm パッケージは名前付きエクスポートが `geolonia` ひとつだけ。

```js
// After（@geolonia/maps-suite）
import { geolonia } from '@geolonia/maps-suite';

// geolonia.maps.Map / Marker / InfoWindow / MarkerClusterer / AdvancedMarkerElement /
// Polyline / Polygon / Rectangle / Circle / OverlayView / LatLng / LatLngBounds /
// Point / Size / SymbolPath / MVCObject / MVCArray / event / Geocoder / importLibrary が使える
```

`geolonia.maps.importLibrary(name)` という非同期ローダーもある。

| 名前 | 返すもの |
| --------------------------------------------------- | ------------------------------------------------------------------------------ |
| `"maps"` | `Map`, `MapElement`, `OverlayView`, `Polyline`, `Polygon`, `Rectangle`, `Circle`, `InfoWindow`, `Data` |
| `"marker"` | `Marker`, `AdvancedMarkerElement`, `MarkerClusterer` |
| `"core"` | `LatLng`, `LatLngBounds`, `Point`, `Size`, `MVCObject`, `event`, `MapsRequestError` |
| `"geocoding"` | `Geocoder`, `GeocoderStatus`, `GeocoderLocationType` |
| `"places"` / `"geometry"` / `"drawing"` / `"visualization"` | **空オブジェクト**（`console.warn` を出すだけで実装は無い） |

`"places"` 等は空オブジェクトを返すため、分割代入した変数が実行時に `undefined` になる。

`DataFeature` は `importLibrary("maps")` の戻り値には含まれないが、`geolonia.maps.DataFeature`
として公開されている。`map.data` の `add` / `getFeatureById` / `forEach` が返すのがこの型で、
`setStyle` に関数を渡した場合の引数もこれ。直接 `new` する場面は少ないが、型注釈を書くときや
`instanceof` で判定するときに参照する。

## `Map` コンストラクタ

```js
// Before（Google Maps）
const map = new google.maps.Map(document.getElementById('map'), {
  center: { lat, lng },
  zoom,
});

// After（@geolonia/maps-suite）
const map = new geolonia.maps.Map(document.getElementById('map'), {
  center: { lat, lng },
  zoom,
  style: 'geolonia/gsi', // または 'geolonia/basic-v2' など
  apiKey: API_KEY,
  threeDimensional: false, // Google Maps の既定と同じ平面の表示にする（省略すると 3D の建物が出る）
});
```

第一引数は必ず `HTMLElement`。文字列 ID を渡すと例外になる。

`MapOptions` で使えるのは以下だけ。

| フィールド | 既定値 | 備考 |
| ------------------- | ----------------- | ------------------------------------------------------------------------ |
| `center` | `{ lat: 0, lng: 0 }` | 省略時は「全球」表示になる。Google Maps と違い省略してもエラーにならない |
| `zoom` | `1` | 同上。数え方は Google Maps と同じ（下の「ズームレベルの数え方」） |
| `tilt` | `0` | MapLibre の pitch にマッピングされる |
| `heading` | `0` | MapLibre の bearing にマッピングされる |
| `style` | maps-core の既定 | Geolonia のスタイル識別子またはスタイル URL |
| `apiKey` | なし | `<script src="...?key=XXX">` からの自動取得にも対応 |
| `threeDimensional` | `true` | **3D 建物が既定で有効**。切るなら `false` を明示する |
| `disableDefaultUI` | `false` | `true` で既定コントロール（ナビ・現在地・全画面・スケール・ロゴ）を一括非表示 |
| `gestureHandling` | `"auto"` と同じ | `"cooperative"` / `"greedy"` / `"none"` / `"auto"`。`"cooperative"` は常に Ctrl/⌘ + スクロールや 2 本指の操作を求める。`"auto"` は、ページがスクロールできる場合と地図が iframe の中にある場合に `"cooperative"`、それ以外は `"greedy"` と同じ動作。全画面表示のあいだは `"cooperative"` でも `"greedy"` と同じ動作になる |
| `minZoom` | `-1` | ズームの下限。数え方は `zoom` と同じ |
| `maxZoom` | `23` | ズームの上限。数え方は `zoom` と同じ |

Google Maps の `mapTypeId` / `restriction` / コントロール個別指定（`zoomControl` など）は
型に存在しないため、TypeScript ではコンパイルエラーになる（削除が必要）。JavaScript から
渡した場合の扱いは保証されないので、いずれにせよ削除すること。既定コントロールの出し分けは `disableDefaultUI` による一括指定のみ。

移行時に見落としやすいのは**既定値**。Google Maps では `center`/`zoom` は実質必須で、
省略すると地図が出ないので気づける。maps-suite は省略してもエラーにならず、
`{ lat: 0, lng: 0 }` / `zoom: 1` の全球表示になる。条件分岐で省略しうるコードは、
移行時に必ず既定値を補う。3D 建物も既定 ON なので、平面表示を前提にした UI では
`threeDimensional: false` を明示する。

## ズームレベルの数え方

`zoom` / `minZoom` / `maxZoom` / `getZoom()` / `setZoom()` / `moveCamera()` と `<geolonia-map>` の `zoom` 属性は、Google Maps と同じ数え方（ズームレベル 0 の世界全体が 256 px 四方）。Google Maps のコードにある値を、足し引きせずにそのまま移す。`getZoom()` の値と比べている数値（`if (map.getZoom() >= 15)` など）もそのままでよい。

土台の MapLibre GL JS は世界全体を 512 px 四方として数えるので、同じ範囲を表す値が 1 小さい。次の値は MapLibre GL JS の数え方で書く。

- `map.getGeoloniaMap()` が返すインスタンスの `getZoom()` の値。`map.getZoom()` が 15 のとき 14 になる
- `getGeoloniaMap()` で足すレイヤーの `minzoom` / `maxzoom` と、式の `["zoom"]`
- 自作の style.json の `minzoom` / `maxzoom` と `["zoom"]`

```js
// Google Maps のズームレベル 15 以上でだけ表示するレイヤー
map.whenReady().then(() => {
  const impl = map.getGeoloniaMap();
  impl.addSource('details', { type: 'geojson', data: featureCollection });
  impl.addLayer({ id: 'details', type: 'line', source: 'details', minzoom: 14 });
});
```

レイヤーの `minzoom` / `maxzoom` に書けるのは 0 から 24 まで。Google Maps の値が 1 以下のときは、1 を引くと 0 以下になるので、次のようにする。

- `minzoom`: 省く。負の値を書くとスタイルの検証でエラーになり、レイヤーが追加されない。
- `maxzoom`: 書かずに、`map.addListener('zoom_changed', ...)` の中で `map.getZoom()` を見て、`setLayoutProperty(id, 'visibility', ...)` で表示を切り替える（追加した直後にも 1 回呼ぶ）。負の値は `minzoom` と同じくエラーになり、`0` は指定なしと同じ扱いで、どのズームでも表示される。

### maps-suite の v2 から上げる場合

v2 は値を変換せずに MapLibre GL JS へ渡していたので、同じ `zoom` でも Google Maps より 1 段拡大された範囲が表示されていた。v3 に上げると、同じ値で表示される範囲が縦横とも 2 倍に広がる。npm で v3 を入れるか、`<script>` の URL を `maps-suite/v2/` から `maps-suite/v3/` に変えるまでは変わらない。コードの状態に合わせて直す。

| v2 のコード | v3 に上げるとき |
| --- | --- |
| Google Maps の値をそのまま渡している | 変更しない。Google Maps と同じ範囲になる |
| v2 の表示に合わせて選び直した値で、いまの見た目を保ちたい | `zoom` / `minZoom` / `maxZoom` / `setZoom()` / `moveCamera()` の値と、`getZoom()` と比べている数値に 1 を足す |
| Google Maps に合わせるため `zoom - 1` のような補正を入れている | 補正を消す |

`zoom` を省いた地図の見た目は変わらないが、`getZoom()` の値は 0 から 1 に変わる。`getGeoloniaMap()` に渡している値とスタイルの中の値は、MapLibre GL JS の数え方のままなので変更しない。

## カメラ操作

```js
map.setCenter({ lat, lng }); // 即時
map.panTo({ lat, lng }); // アニメーション
map.setZoom(15);
map.setTilt(45); // 度。MapLibre の pitch
map.setHeading(90); // 度（北から時計回り）。MapLibre の bearing
map.moveCamera({ center, zoom, tilt, heading }); // まとめて即時反映
```

同じ同期処理の中で複数呼ぶと 1 回の `easeTo()`/`jumpTo()` にまとめられる。つまり Google Maps
と同じ `panTo()` → `setZoom()` の書き方がそのまま動く（詳細は
[`known-gaps.md`](known-gaps.md)）。`await` や `setTimeout` を挟むとまとまらないので、
続けて動かしたいときは同じ関数内で連続して呼ぶか `moveCamera()` を使う。

## `InfoWindow.open()` の引数

Google Maps と同じオプションオブジェクト形式と、旧来の位置引数形式のどちらでも呼べる。

```js
infoWindow.open({ map, anchor: marker });
infoWindow.open(map, marker); // 同じ意味
```

`infoWindow.close()` は同じ。`addListener('closeclick', handler)` も同じ。
`InfoWindowOptions` は `content` のみで、`maxWidth` / `pixelOffset` / `position` は無い。

## `Marker`

`position` / `map` / `title` / `icon` / `label` / `zIndex` が使える。`icon` は画像 URL
（`{ url }`）とベクター記号（`{ path: SymbolPath.CIRCLE, scale, fillColor, ... }`）の両方に
対応し、`label` は文字列か `MarkerLabel` を受け付ける（[`marker-icons.md`](marker-icons.md)）。
`getPosition()` は `LatLng` インスタンス（`.lat()`/`.lng()` メソッド）を返す点は Google Maps と同じ。`position` オプションと
`setPosition()` は `{lat, lng}` literal と `LatLng` インスタンスの両方を受け付ける（`Geocoder` の
`results[0].geometry.location` をそのまま渡せる）。

## `Geocoder`

```js
// Before（Google Maps）
const geocoder = new google.maps.Geocoder();
const { results } = await geocoder.geocode({ address: '東京都台東区上野公園7-7' });

// After（@geolonia/maps-suite）
const geocoder = new geolonia.maps.Geocoder();
const { results } = await geocoder.geocode({ address: '東京都台東区上野公園7-7' });
map.fitBounds(results[0].geometry.viewport);
new geolonia.maps.Marker({ position: results[0].geometry.location, map });
```

書き方は同じだが、中身は日本の住所専用のジオコーダー（住所の解釈は
[normalize-japanese-addresses](https://github.com/geolonia/normalize-japanese-addresses)）。

- 対応するのは `address` による検索だけ。`location`（逆ジオコーディング）や `placeId` を渡すと
  `INVALID_REQUEST` で reject される。逆ジオコーディングは [`geolonia-map`](../../maps/SKILL.md)
  スキルの `geocoding.md`（Open Reverse Geocoder）を使う。ただし取得できるのは都道府県・
  市区町村名までで、町名や番地は得られない。
- `bounds` / `componentRestrictions` / `language` / `region` は受け付けるが、結果には影響しない。
  これらで検索範囲を絞っている既存コードは、範囲外の結果を受け取りうるので、条件ごとに
  アプリ側で確かめる。
  - `componentRestrictions.administrativeArea` / `locality`、`bounds`: `address_components` の
    都道府県（`administrative_area_level_1`）や市区町村（`locality`）、`geometry.location` で確かめる。
  - `componentRestrictions.country` / `region`: 結果は常に日本（`country` の `short_name` は `JP`）。
    日本以外を指定していたコードは、そもそも移行先として使えない。
  - `componentRestrictions.postalCode`: 結果に郵便番号（`postal_code`）は含まれないので、
    結果だけでは確かめられない。郵便番号との照合が必要なら、別の郵便番号データを使う。
- 住所を特定できた場合の結果は 1 件。`fulfillOnZeroResults: true` で特定できなかった場合は
  `results` が空なので、`results[0]` の前に件数を確かめる。`formatted_address` は `日本、東京都台東区上野公園7-7` のように `日本、` で始まる
  （`日本` だけを入力した場合は国を表す `日本`）。郵便番号だけの入力は `ZERO_RESULTS` になる。
  `place_id` は常に空文字列。
- `geometry.location_type` は、住居表示住所か地番の位置まで特定できたときが `ROOFTOP`、
  町字・市区町村・都道府県の代表点のときが `APPROXIMATE`。入力より粗い位置しか得られなかった
  場合、建物名などが残った場合、都道府県を省いた市区町村名に同じ名前の別の市区町村がある場合（`中央区`、`府中市` など）は `partial_match: true` になる。
  同じ名前の市区町村があるかどうかは住所データ API から取得する一覧で調べるので、一覧を取得できなかったときは、同じ名前の別の市区町村があってもそれを理由に `true` にはならない。
- 住所を特定できないと `code` が `ZERO_RESULTS` の `MapsRequestError` で reject される。
  reject させずに空の `results` を受け取りたいときは `fulfillOnZeroResults: true` を渡す。
  住所データの取得に失敗したときは `code` が `ERROR` になる。ただし取得の失敗をすべて検出できる
  わけではなく、住居表示住所のデータが取れなかった場合は `ERROR` にならず、粗い `APPROXIMATE` の
  結果が返ることがある。
  コールバック形式（`geocode(request, (results, status) => { ... })`）も使える。
- 住所データは検索のたびに `https://japanese-addresses-v2.geoloniamaps.com` から必要な分だけ
  取得するため、ある都道府県や市区町村で最初の検索は 2 回目以降より遅い。Content-Security-Policy を
  設定しているページでは、この origin を `connect-src` に足す。

## `Polyline` / `Polygon` / `Rectangle` / `Circle`

クラス名を差し替えるだけでほぼ移植できる。`click` イベントと `zIndex` にも対応している。
`editable` / `draggable` は未対応（[`shapes.md`](shapes.md)）。

## `Point` / `Size`

`new geolonia.maps.Point(x, y)` / `new geolonia.maps.Size(width, height)`。
**インスタンスは実行時に凍結される**（`Object.freeze`）ため、Google Maps のように
`point.x = 10` と後から書き換えるコードは silent に無視される（strict mode では例外）。
新しいインスタンスを作り直すこと。

## `MarkerClusterer`

`new geolonia.maps.MarkerClusterer({ map, markers })` / `addMarker(s)` /
`removeMarker(s)` / `clearMarkers()` はほぼ同じ形。ただし、マーカーの表示/非表示の再計算は
地図の `idle`/`moveend` イベントで行われるため、`addMarkers()` を呼んだ直後ではなく
次の `idle` を待つ必要がある（テストで「マーカーがまだクラスタ化されていない」ように
見える場合はこれが原因）。クラスタをクリックすると、クラスタがほどけるズームまで拡大する。

## 座標の形式

Google Maps と同じく `{ lat, lng }` の literal を使う（Mapbox/MapLibre のような
`[lng, lat]` 配列ではない）。ただし `map.getGeoloniaMap()` で取得した生の MapLibre インスタンスに
直接触る場合は MapLibre の作法通り `[lng, lat]` の配列を使う必要があるので混同しないこと。

## イベント

`map.addListener("click", handler)` / `marker.addListener("click", handler)` は
Google Maps と同じ書き方で動く（`MVCObject.addListener` がベース）。`click` イベントの
`e.latLng` は `LatLng` インスタンス（`.lat()`/`.lng()`）。図形クラスの `click` も同じ形で、
加えて元の DOM イベントが `e.domEvent` に入る。図形の上をクリックしたときは地図の `click` は
発火しない。`map.data` のフィーチャは `click` を発火しない。

## script タグで読み込んでいる場合

`<script src="https://maps.googleapis.com/maps/api/js?key=...">` で読み込んでいるページは、CDN の `maps-suite/v3` に置き換える。npm 版と同じクラスが、グローバル変数 `GeoloniaMapsSuite` の `geolonia.maps.*` から使える。

```html
<!-- Before（Google Maps） -->
<div id="map" style="height: 400px"></div>
<script>
  function initMap() {
    const position = { lat: 35.681236, lng: 139.767125 };
    const map = new google.maps.Map(document.getElementById('map'), { center: position, zoom: 15 });
    new google.maps.Marker({ position, map, title: '東京駅' });
  }
</script>
<script src="https://maps.googleapis.com/maps/api/js?key=GOOGLE-API-KEY&callback=initMap" async defer></script>

<!-- After（maps-suite の CDN） -->
<div id="map" style="height: 400px"></div>
<script src="https://cdn.geolonia.com/maps-suite/v3/maps-suite.js?key=YOUR-API-KEY"></script>
<script>
  const { geolonia } = GeoloniaMapsSuite;
  const position = { lat: 35.681236, lng: 139.767125 };
  // Google Maps の既定（mapId なし）と同じ平面の表示にするため、3D の建物を切る
  const map = new geolonia.maps.Map(document.getElementById('map'), { center: position, zoom: 15, threeDimensional: false });
  new geolonia.maps.Marker({ position, map, title: '東京駅' });
</script>
```

- API キーは `<script>` の URL の `key` で渡す（Google Maps と同じパラメータ名）。`MapOptions` の `apiKey` で渡してもよい。
- `callback=initMap` の仕組みは無い。`<script>` に `async` / `defer` / `type="module"` を付けずに読み込み、後に続く `<script>` で地図を作る。`async` / `defer` を残すと、後に続くインラインの `<script>` が動く時点で `GeoloniaMapsSuite` がまだ無いことがある。`type="module"` を付けると `GeoloniaMapsSuite` がグローバル変数にならず、URL の `key` も読まれない。
- MapLibre の CSS と worker は同梱されているので、`<link>` も `setWorkerUrl()` も要らない。worker は Blob URL から動くので、Content-Security-Policy を設定しているページでは `worker-src blob:` を許可する。
- `google.maps.X` は `geolonia.maps.X` に置き換える。クラスとメソッドの違いは、このページのほかの節と [`known-gaps.md`](known-gaps.md) がそのまま当てはまる。
- この節の動作は、記述の時点で `cdn.geolonia.com/maps-suite/v3/maps-suite.js` が配信していたものを、`localhost` で `YOUR-API-KEY` を使って確かめた。
