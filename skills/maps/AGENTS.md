# Geolonia Maps クイックリファレンス（エージェント向け）

`SKILL.md` の凝縮版。詳細は同ディレクトリの各リファレンスファイルを参照する。

## 要点

- Geolonia Maps は MapLibre GL JS の拡張。`maplibregl.*` を `geolonia.*` に置換すれば全メソッド・イベントが使える。
- CDN 埋め込み: `<script src="https://cdn.geolonia.com/embed/v6/embed?geolonia-api-key=YOUR-API-KEY"></script>`
- `class="geolonia"` を持つ `<div>`（CSS で height 指定が必要）は自動で地図に変換される（Embed API）。
- 地図の位置は `data-lat` / `data-lng`（座標）か `data-address`（日本の住所。`embed` の後に `https://cdn.geolonia.com/embed/v6/plugins/address.js` を読み込む）で決める。`data-address` は読めた範囲（都道府県、市区町村、町丁・字）を塗り、町丁・字（またはそれより細かいところ）まで読めたらマーカーを立てる。
- デフォルトのマップスタイルは `geolonia/basic-v2`。
- 動的な操作は `new geolonia.Map(...)`（JavaScript API）。

## 使い分け

- HTML の data 属性だけで表示できる → Embed API を使う
- 住所（都道府県、市区町村、町丁・字、番地）の場所を地図で見せる → `data-address`。施設名や駅名は読めないので、住所に直すか座標を使う。座標そのものが要る（保存する、計算に使う）ときだけジオコーディング（`geocoding.md`）を使う
- 動的な操作が必要 → JavaScript API（`geolonia.Map`）を使う
- Geolonia のスタイルもタイルも参照しない外部の style.json を指定する → API キーは不要。CDN の URL の `geolonia-api-key` も省ける（省くとブラウザのコンソールに `console.error` で `[Geolonia] Missing API key.` が出るが、表示には影響しない）

## Do not（やってはいけない）

- 新規実装で旧 CDN URL（`cdn.geolonia.com/v1/embed`、`embed/v5/embed`）を使わない。`embed/v6/embed` を使う。
- 住所の場所を見せるだけのために、ジオコーディングで座標を調べて `data-lat` / `data-lng` に書かない。`data-address` を使う。
- `data-address` を使うのに `plugins/address.js` を読み込み忘れない。`embed` より前に読み込むと `data-address` は無視され、`async` で読み込むと作られた後の地図ではプラグインが動かない。通常の `<script>` か `defer` で読み込む。
- `embed` を `type="module"` で読み込まない（WebGL2 が使えない環境で地図が表示されない）。
- `data-address`、`data-choropleth` や `data-extrusion` などの描き分け、`data-projection`、`data-raster-tiles`、`data-mask`、`data-api-url` を、`new geolonia.Map('#map')` で作る地図のコンテナに書いても効かない。これらは `class="geolonia"` の要素でだけ効く（`data-address` 以外は `new geolonia.Map({ ... })` のオプションで渡す）。
- `geolonia.supported()` を書かない（存在しない）。WebGL がまったく使えない環境では、地図の代わりに案内が自動で表示される（WebGL2 が無く WebGL1 だけある環境では、CDN の `embed` が自動で `embed-webgl1.js` に切り替えて地図を表示する）。文言を変えられるのは `new geolonia.Map({ errorMessage })` で作る地図だけで、`class="geolonia"`（Embed API）には対応する `data-*` 属性が無い。
- デフォルトスタイルを `geolonia/basic-v1` と仮定しない。現行の既定は `geolonia/basic-v2`。
- MapLibre の API を Geolonia 用に書き換えようとしない。名前空間を `geolonia` に置換するだけでよい。
- Google Maps や Mapbox の SDK と混在させない。
- API キーを公開リポジトリやコミットに直書きしない。
