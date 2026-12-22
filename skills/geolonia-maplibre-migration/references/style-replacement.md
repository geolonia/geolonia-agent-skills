# スタイル、出典、ベースマップの ID の置き換え

記述は `@geolonia/maps-core` v0.10.3（`maplibre-gl` v6 系）と CDN の `embed/v6`（`@geolonia/embed` v6.4.0、MapLibre GL JS v6.21.0 を同梱）の時点。

## 置き換え前のスタイルの種類ごとの扱い

どれも、移行先は Geolonia のスタイル（`geolonia/basic-v2`、`geolonia/gsi`、`geolonia/midnight` など。一覧は [`geolonia-map`](../../maps/SKILL.md) スキルの `styles.md`）にして、`apiKey` を渡す。Geolonia のスタイルのタイル・スプライト・フォントの URL は `GeoloniaMap` が解決するので、自分では書かない。

| 移行元 | 見分け方 | 扱い |
| --- | --- | --- |
| OpenStreetMap のラスタータイル | `style` のオブジェクトに `type: 'raster'` と `tile.openstreetmap.org` などのタイル URL | スタイルのオブジェクトを `style: 'geolonia/basic-v2'` などに置き換える。`GeoloniaMap` の `style` はオブジェクトを受け付けない。自前のソースとレイヤー（GeoJSON など）も同じオブジェクトに書いていた場合は、ベースマップのソースとレイヤーだけを外し、自前のものは `map.on('load', ...)` の中で `addSource` / `addLayer` で足し直す（オブジェクトごと置き換えると自前のものも消える） |
| ほかの配信元の style.json（OpenFreeMap、MapTiler、tile.openstreetmap.jp など） | `style` に配信元の URL。MapTiler などは URL に配信元の API キーが入っている | URL を Geolonia のスタイル名に置き換える。移行前の style.json に自前で足したソースとレイヤー（配信元の編集画面で足したものなど）があれば、style.json から取り出して、`load` の後に `addSource` / `addLayer` で足し直す（URL を置き換えると一緒に消える）。配信元の API キーは、ほかで使っていない（同じ配信元のタイルを重ねていない、ジオコーディングなど地図以外の機能にも使っていない）ことを確かめてから、環境変数や設定ファイルからも消す |
| MapLibre のデモ用タイル | `https://demotiles.maplibre.org/style.json` | Geolonia のスタイル名に置き換える。デモ用タイルは世界の国境程度しか描かれていない |
| 自前で作ったスタイルのオブジェクト | `style` に `{ version: 8, ... }` を直接書き、自前のデータのソースだけを持つ | ベースマップが要らないなら、style.json として配信して URL を渡すか、有効なスタイルの URL で地図を作ってから `map.setStyle(obj)` で渡す。ベースマップが要るなら、Geolonia のスタイルで地図を作り、`load` の後に自前のソースとレイヤーを `addSource` / `addLayer` で足す |

ほかの配信元のスタイルの URL を `GeoloniaMap` にそのまま渡しても地図は表示される（Geolonia のスタイルもタイルも参照しない外部の style.json なら API キーも要らない）。ただしそれは Geolonia のスタイルへの移行ではないので、目的が「日本の地図をきれいに表示したい」なら Geolonia のスタイルに置き換える。

## 出典の表示

- Geolonia のスタイルの出典（「© Geolonia」「© OpenStreetMap」など）は、`GeoloniaMap` が右下に自動で表示する。自分で書き足さない。
- OpenStreetMap のラスタータイルなど、置き換えて使わなくなったソースのために書いていた `attribution` は、そのソースと一緒に消す。
- `GeoloniaMap` は MapLibre の `attributionControl` を使わず、独自の出典のコントロールを置く。`attributionControl: { customAttribution: '...' }` を渡しても表示されない。
- 自前のデータやほかの配信元のタイルを重ねていて、その出典を出したい場合は、`map.addSource()` に渡すソースの `attribution` に書く。Geolonia のスタイルの出典と同じ右下の場所に並んで表示される。

```js
// Before（MapLibre GL JS）
const map = new maplibregl.Map({
  container: 'map',
  style: 'https://tiles.openfreemap.org/styles/liberty',
  attributionControl: { customAttribution: '避難所データ: ○○市' },
});

// After（@geolonia/maps-core）
const map = new GeoloniaMap({ container: 'map', apiKey, style: 'geolonia/basic-v2' });
map.on('load', () => {
  map.addSource('app-shelters', { type: 'geojson', data: '/shelters.geojson', attribution: '避難所データ: ○○市' });
  map.addLayer({ id: 'app-shelters', type: 'circle', source: 'app-shelters' });
});
```

- 出典のコントロールを CSS などで消したり隠したりしない。地図データの提供元の利用条件で、表示が求められている（[利用のルール](https://docs.geolonia.com/explanation/usage-rules/)）。

## ベースマップのソースとレイヤーの ID

移行前のスタイルのベースマップを参照して足していたレイヤーは、移行先のスタイルに合わせて書き直す。自前の GeoJSON やタイルから作ったソースとレイヤーは、そのまま動く。

- **ソース ID**: スタイルごとに違う。`geolonia/basic-v2` や `geolonia/midnight` のベクトルタイルは `geolonia`、OpenFreeMap のスタイルは `openmaptiles`。`geolonia/gsi` のように複数のソースを持つスタイルもあるので、移行先のスタイルを読み込んだ後に `map.getStyle().sources` で確かめて、`source` を書き換える。
- **`source-layer`**: Geolonia のタイルは OpenMapTiles 互換のスキーマで、OpenFreeMap のスタイルが使うレイヤー名（`transportation`、`building`、`place`、`poi` など）は Geolonia のタイルにもある。ただし属性の値まで同じとは限らないので、フィルタを書いたレイヤーは表示を確かめる。
- **`beforeId`**: `addLayer(layer, beforeId)` で自前のレイヤーをラベルの下に入れていた場合は、`beforeId` を移行先のスタイルのレイヤー ID に合わせる。`map.getStyle().layers` で ID の一覧を確かめる。
- **`icon-image` と `text-font`**: 移行前のスタイルのスプライトにある画像を指していたら、移行先のスプライトに同じ名前の画像があるかを確かめ、無ければ `map.addImage()` で足す。`text-font` は Geolonia のフォント（`Noto Sans CJK JP Regular` / `Noto Sans CJK JP Bold` など）のうち 1 つにする（[`geolonia-mapbox-migration`](../../geolonia-mapbox-migration/references/known-gaps.md) の「`mapbox://` のスタイル・ソース・スプライト・グリフ」に一覧がある）。
