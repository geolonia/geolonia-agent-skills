# Embed API リファレンス

`class="geolonia"` を持つ要素は、自動的に地図に変換される。要素には CSS で高さ（height）を指定する必要がある。

記述は `@geolonia/embed` v6.4.0（CDN の `embed/v6/embed`）の実装に合わせている。

## 最小構成

```html
<div class="geolonia" style="height: 400px;"></div>
```

## 地図の位置を決める

地図の位置は、座標（`data-lat` と `data-lng`）か、住所（`data-address`）で決める。どちらも書かなければ、`data-geojson`、`data-simple-vector`、`data-mask` のデータの範囲に合わせるか、世界全体を表示する。

```html
<!-- 座標で決める -->
<div class="geolonia" data-lat="35.6812" data-lng="139.7671" data-zoom="16" style="height: 400px;"></div>

<!-- 住所で決める（plugins/address.js が要る。下の「住所で位置を決める」を参照） -->
<div class="geolonia" data-address="東京都台東区上野公園" style="height: 400px;"></div>
```

住所の座標を自分で調べて `data-lat` と `data-lng` に書く必要は無い。住所（都道府県から町丁・字や番地まで）から地図を表示するときは `data-address` を使う。駅名や施設名は住所として読めないので、座標を使う。

## マーカーにポップアップを追加

div の中に HTML を書くと、マーカーのポップアップとして表示される:

```html
<div class="geolonia" data-lat="35.6812" data-lng="139.7671" data-zoom="16" style="height: 400px;">
  <h3>東京駅</h3>
  <p>東京都千代田区丸の内1丁目</p>
</div>
```

`data-address` で町丁・字（またはそれより細かいところ）まで読めたときも、同じようにマーカーとポップアップが出る。

## data 属性一覧

- 値はすべて文字列で書く。on/off の属性は小文字の `on` か `off` を書く。大文字小文字を区別する属性が多く、たとえば `data-hash="ON"` は同期せず、`data-loader="OFF"` はローディング表示を消さない（区別しないのは、UI コントロールの属性、`data-heatmap`、`data-mask-outline` だけ）。
- 通常の埋め込みで指定しない `data-stage` は載せていない。
- 一覧に無い `data-*` 属性もそのまま Embed プラグインに渡る（[JavaScript API リファレンス](javascript-api.md) のプラグインの節を参照）。

### 位置・表示

| 属性 | 説明 | デフォルト |
| --- | --- | --- |
| `data-lat` | 地図の中心の緯度。`data-lng` と両方あるときだけ使う | - |
| `data-lng` | 地図の中心の経度。`data-lat` と両方あるときだけ使う | - |
| `data-address` | 地図を置く日本の住所。`plugins/address.js` を読み込んだときだけ効く。`data-lat` と `data-lng` の両方があるときは無視される（下の「住所で位置を決める」を参照） | - |
| `data-zoom` | ズームレベル。`data-address` のときも、数値を書けばこちらが優先する | `0` |
| `data-bearing` | 地図の回転角度（度） | `0` |
| `data-pitch` | 地図の傾き（度） | `0` |
| `data-projection` | 投影法。`globe` で地球儀、`mercator` で平面。前後の空白は取り除く。それ以外の値はコンソールにエラーを出して無視する | スタイルの投影法（無ければ `mercator`） |
| `data-hash` | 地図の表示位置を URL のハッシュと同期する（`on` / `off`） | `off` |
| `data-min-zoom` | 最小ズームレベル | 指定なし |
| `data-max-zoom` | 最大ズームレベル | `20` |

`data-lat` と `data-lng` も `data-address` も書かず、`data-geojson`、`data-simple-vector`、`data-mask` のどれかを指定すると、地図はそのデータの範囲に合わせて表示される。

### 住所で位置を決める

`data-address` に日本の住所を書くと、その位置に地図を置く。住所は都道府県や市区町村まででもよい（`東京都`、`東京都千代田区` など）。政令指定都市は区まで書く（`神奈川県横浜市` は神奈川県として読まれ、`神奈川県横浜市中区` で市区町村まで読まれる）。読めるのは住所だけで、施設名や駅名（`渋谷駅`、`上野公園` など）は見つからない扱いになる。`東京タワー` のように先頭が地名に見える名前は、その地名（ここでは東京都）として読まれ、`ok` のまま都道府県全体を塗る。公園などの場所を示すときは、`東京都台東区上野公園` のように都道府県から住所として書くか、座標を使う。別ファイルのプラグインなので、`embed` の後に `plugins/address.js` を読み込む:

```html
<div class="geolonia" data-address="東京都台東区上野公園" style="height: 400px;"></div>
<script src="https://cdn.geolonia.com/embed/v6/embed?geolonia-api-key=YOUR-API-KEY"></script>
<script src="https://cdn.geolonia.com/embed/v6/plugins/address.js"></script>
```

| 属性 | 説明 | デフォルト |
| --- | --- | --- |
| `data-address` | 地図を置く日本の住所 | - |
| `data-address-color` | 塗る範囲の色。塗り（不透明度 15%）と輪郭線の両方に使う。MapLibre GL JS が読める色（`#E4402F`、`rgb(228, 64, 47)`、`tomato` など）を書く。読めない値は `console.warn` で警告して既定の色にする | `#1e6ec8` |
| `data-address-status` | プラグインが結果を書き込む属性（自分では書かない）。`ok`、`not-found`、`error` のどれか | - |
| `data-address-level` | プラグインが、住所をどこまで読めたかを書き込む属性（自分では書かない）。`1`（都道府県）、`2`（市区町村）、`3`（町丁・字、街区）、`8`（住居表示・地番）のどれか。`not-found` や `error` のときと、`data-address` を空にしたときは消える | - |

住所をどこまで読めたかで、塗る範囲とマーカーが変わる:

| 読めたところ | 塗る範囲 | マーカー | 表示 |
| --- | --- | --- | --- |
| 都道府県 | 都道府県 | 立てない | 都道府県の範囲に合わせる |
| 市区町村 | 市区町村 | 立てない | 市区町村の範囲に合わせる |
| 町丁・字、街区 | 町丁・字 | 立てる | 町丁・字の範囲に合わせる |
| 住居表示・地番 | 町丁・字 | 立てる | 位置にズーム `18` で寄る |

- 範囲に合わせられないとき（町丁・字の範囲が見つからず市区町村の範囲を塗ったときや、範囲のデータを読めないとき）は、位置の細かさに合ったズーム（都道府県 `9`、市区町村 `12`、町丁・字 `15`）で位置に寄る。範囲のデータを読めないときは塗らない。
- 町丁・字の位置が分からず、その範囲も見つからないときは、マーカーは市区町村の代表点に立ち、町丁・字の場所からずれることがある。
- 塗っている間は、範囲のデータの出典（国土数値情報、または e-Stat）を地図の出典表示に出す。
- マーカーとポップアップは、`data-lat` と `data-lng` のときと同じように動く。`data-marker`、`data-marker-color`、`data-custom-marker`、`data-custom-marker-offset`、`data-open-popup`、要素の中に書いた HTML（ポップアップの中身）が使える。
- `data-lat` と `data-lng` の両方があるときは、座標が優先し、`data-address` は無視される。片方だけのときは住所を使う。
- 最初に住所が見つかるまでは、調べている間、既定の位置の地図が一瞬見えないよう地図の絵を隠す。
- まだ一度も住所が見つかっていない地図で、住所が見つからないとき、または住所データが 10 秒以内に応答しないときは、地図は既定の位置のまま、マーカーも出さない。コンソールに `console.error` で `[Geolonia] data-address: ...` を出す。
- JavaScript で `data-address` を書き換えると、新しい住所へ動く。一度住所が見つかった後はアニメーションで動く（住所の入力欄と組み合わせる例は [コード例](examples.md) を参照）。空にすると、マーカーと範囲を消し、住所で動かしたことがあれば日本全体に戻す。新しい住所が見つからないときは、前の住所の範囲とマーカーが残る。`data-address-color` だけを書き換えると、住所は調べ直さずに色だけが変わる。
- `data-geojson`、`data-mask`、`data-simple-vector` とは組み合わせない。どれも自分のデータの範囲に表示を合わせるので、後に終わったほうが表示を決める。
- `new geolonia.Map()` で作る地図では使えない。`class="geolonia"` の要素だけに効く。
- 住所は [`@geolonia/normalize-japanese-addresses`](https://github.com/geolonia/normalize-japanese-addresses) で読む（プラグインに同梱）。住所データは `https://japanese-addresses-v2.geoloniamaps.com`、塗る範囲は `https://cdn.geolonia.com` から取得する。Content-Security-Policy を設定しているページでは、両方を `connect-src` に加える。

読み込み順の注意:

- プラグインは `DOMContentLoaded` より前に登録する必要がある。通常の `<script>` か `defer` で読み込む。`async` だと、作られた後の地図ではプラグインが動かない。
- `embed` より前に読み込むと、`[Geolonia] plugins/address.js must be loaded after embed. data-address is ignored.` が出て、`data-address` は無視される。
- WebGL2 が使えない環境に対応するページでは、`embed` を `async` や `defer` を付けない通常の `<script>` で読み込む（[SKILL.md](SKILL.md) のセットアップを参照）。

### スタイル

| 属性 | 説明 | デフォルト |
| --- | --- | --- |
| `data-style` | スタイル名（`geolonia/basic-v2` など）、style.json の URL、または相対パス | `geolonia/basic-v2` |
| `data-lang` | ラベルの言語。`ja` と `ja-jp` は日本語、`auto` と空の値はブラウザの言語、それ以外の値は英語になる（大文字小文字を区別するので `ja-JP` は英語）。スクロール時の操作案内の言語も同じ値で決まる。ラベルの言語が切り替わるのは `data-style` が Geolonia のスタイル名のときだけで、style.json の URL や相対パスを指定したときはその URL をそのまま使う。日本語で表示したいときは、日本語版の style.json を `data-style` に指定する | ブラウザの言語（`auto` と同じ） |
| `data-3d` | 対応するスタイルで建物などを 3D で描く（`on` / `off`） | `off` |

指定できるスタイル名は [マップスタイル](styles.md) を参照する。

### マーカー

| 属性 | 説明 | デフォルト |
| --- | --- | --- |
| `data-marker` | 地図の中心にマーカーを表示する（`on` / `off`）。`data-lat` と `data-lng` があるときか、`data-address` で町丁・字（またはそれより細かいところ）まで読めたときだけ表示される | `on` |
| `data-marker-color` | マーカーの色（CSS カラー値） | `#E4402F` |
| `data-open-popup` | 読み込み時にマーカーのポップアップを開く（`on` / `off`） | `off` |
| `data-custom-marker` | マーカーとして使う要素の CSS セレクタ | 指定なし |
| `data-custom-marker-offset` | カスタムマーカーのずらし量。`"x, y"` 形式のピクセル値 | `0, 0` |

要素の中に書いた HTML は、マーカーのポップアップの中身になる（上の「マーカーにポップアップを追加」を参照）。マーカーが表示されないとき、中の HTML は表示されずに消える。

### GeoJSON

| 属性 | 説明 | デフォルト |
| --- | --- | --- |
| `data-geojson` | GeoJSON の URL、またはページ内の要素（`<script type="application/json">` など）を指す CSS セレクタ。URL は `http://` か `https://` で始まる絶対 URL か、`./`、`../`、`/` で始まる相対 URL にする。要素は中身が GeoJSON の FeatureCollection でなければならない。それ以外の値（`data.geojson` のような `./` の無い相対パス、JSON の文字列、何も指さないセレクタ、中身が空か JSON でない要素など）は `console.warn` で警告して無視し、地図はデータ無しで表示される | 指定なし |
| `data-cluster` | ポイントをクラスタリングする（`on` / `off`） | `on` |
| `data-cluster-color` | クラスタの円の色 | `#ff0000` |
| `data-simple-vector` | simplestyle で描くベクトルタイルの TileJSON（tiles.json）の絶対 URL、または Geolonia のカスタムタイルの ID。描くのは `g-simplestyle-v1` レイヤーだけ。`https://`、`http://`、`geolonia://` で始まらない値はカスタムタイルの ID とみなす | 指定なし |

GeoJSON をページに直接書くときは、JSON の文字列を `data-geojson` に入れず、`<script type="application/json">` に書いてそのセレクタを指定する:

```html
<script type="application/json" id="points">
  { "type": "FeatureCollection", "features": [] }
</script>
<div class="geolonia" data-geojson="#points" style="height: 400px;"></div>
```

`.` で始まる値は、何も指さないセレクタでも相対 URL として取得する（`.missing` は URL `.missing` を取りに行く。`#missing` は警告して無視する）。

GeoJSON の地物の色や線の太さは、地物の properties に [simplestyle-spec](https://github.com/mapbox/simplestyle-spec) のキー（`marker-color`、`fill`、`stroke` など）を書いて指定する。

### データの値で描き分ける

GeoJSON の properties の値に応じて、色や大きさ、高さを変えて描く。MapLibre の式を書かずに済む。どれも `data-geojson` と組み合わせて使う。

これらの属性は `class="geolonia"` の要素でだけ効く。`new geolonia.Map()` で作る地図では属性を読まないので、`choropleth`、`heatmap`、`circle`、`extrusion` のオプションで渡す（[JavaScript API リファレンス](javascript-api.md) を参照）。

| 属性 | 説明 |
| --- | --- |
| `data-choropleth` | ポリゴンを、このプロパティの値で塗り分ける（コロプレス図） |
| `data-choropleth-colors` | 塗り分けの色。値の小さい側から順にカンマで区切る。`値:色` の組を書くと、値ごとに色を決める（下を参照）。既定は `#FFF2CC, #FFAB40, #EA5C0D, #B3261E` |
| `data-choropleth-range` | 色を割り当てる値の範囲。`"最小,最大"` 形式。省くか、読めない値（最小が最大以上など）のときはデータの最小値と最大値を使う。`値:色` の組で色を決めたときは使わない |
| `data-heatmap` | ポイントをヒートマップで描く。`on` ならすべて同じ重み。プロパティ名を書くと、その値をデータの最小値で 0、最大値で 1 とした重みにする（最小値の地点は重み 0 で描かれない）。`off` か空なら描かない |
| `data-heatmap-colors` | ヒートマップの色。密度の低い側から順にカンマで区切る。既定は `#FABF3D, #FFAB40, #EA5C0D, #B3261E` |
| `data-circle-size` | ポイントを円で描き、このプロパティの値で円の大きさ（半径 3〜11 ピクセル）を変える |
| `data-circle-color` | ポイントを円で描き、このプロパティの値で円の色を変える。値がすべて数値なら連続した色、それ以外は値ごとに別の色にする |
| `data-circle-colors` | `data-circle-color` に使う色をカンマで区切る。数値なら小さい側から、カテゴリなら出現順に割り当てる。`値:色` の組も書ける。`data-circle-color` が無いと使われない。既定は、数値なら `#FFF2CC, #FFAB40, #EA5C0D, #B3261E`、カテゴリなら `#EA5C0D, #2B6CB0, #FABF3D, #5B8C2A, #9A5B1E, #7A4FA0, #E8402F, #6B7280`。カテゴリが色の数より多いと色を繰り返す |
| `data-extrusion` | ポリゴンを、このプロパティの値に応じた高さで立体的に描く。色も、`data-extrusion-color` が無ければ同じプロパティで変える。真上から見ると平らに見えるので、`data-pitch` も指定する |
| `data-extrusion-max-height` | 値の範囲を 0 から何メートルの高さに当てはめるか。既定は `3000` |
| `data-extrusion-height-scale` | 値 1 あたりの高さ（メートル）。指定すると `data-extrusion-max-height` は使わず、データの範囲によらない高さになる |
| `data-extrusion-height-range` | 高さを当てはめる値の範囲。`"最小,最大"` 形式。省くか、最小が最大以上のときは、0 からデータの最大値（最小値が負ならデータの最小値から最大値） |
| `data-extrusion-color` | 色を変えるのに使うプロパティ。既定は `data-extrusion` と同じプロパティ |
| `data-extrusion-colors` | 立体の色。`data-choropleth-colors` と同じ書き方で、`値:色` の組も書ける |
| `data-extrusion-color-range` | 色を割り当てる値の範囲。`"最小,最大"` 形式。`値:色` の組で色を決めたときは使わない |

`値:色` の組で、値ごとの色を決められる（`data-choropleth-colors`、`data-circle-colors`、`data-extrusion-colors`）:

```html
<div
  class="geolonia"
  data-geojson="./facilities.geojson"
  data-circle-color="status"
  data-circle-colors="normal:#3b82f6, warning:#eab308, danger:#ef4444"
  style="height: 400px;"
></div>
```

- 1 つでも `値:色` の組があれば、値と色の対応表として読む。組になっていない項目と色が空の組は `console.warn` で警告して無視する。
- 地物の値を文字列にして表から探すので、データの並び順に左右されない。表に無い値の地物は、simplestyle の色（`data-circle-*` では `marker-color`、`data-choropleth` と `data-extrusion` では `fill`）か既定の色になる。
- `data-choropleth` で対応表を使うと、数値の連続した色ではなく値ごとの色になり、`data-choropleth-range` は使われない。

```html
<!-- 人口で市区町村のポリゴンを塗り分ける -->
<div
  class="geolonia"
  data-geojson="./cities.geojson"
  data-choropleth="population"
  data-choropleth-colors="#FFF2CC, #B3261E"
  data-choropleth-range="0,1000000"
  style="height: 400px;"
></div>

<!-- 店舗の売上でヒートマップを描く -->
<div class="geolonia" data-geojson="./shops.geojson" data-heatmap="sales" style="height: 400px;"></div>

<!-- 売上で円の大きさ、業種で円の色を変える -->
<div
  class="geolonia"
  data-geojson="./shops.geojson"
  data-circle-size="sales"
  data-circle-color="category"
  style="height: 400px;"
></div>

<!-- 人口で市区町村を立体的に描く -->
<div
  class="geolonia"
  data-geojson="./cities.geojson"
  data-extrusion="population"
  data-pitch="60"
  style="height: 400px;"
></div>
```

- `-colors`、`-range` などの補助の属性は、描き分けを有効にする属性が無いと無視される。`data-choropleth-*` には `data-choropleth`、`data-heatmap-colors` には `data-heatmap`、`data-circle-colors` には `data-circle-color`、`data-extrusion-*` には `data-extrusion` が要る。
- 色はカンマで区切るが、`rgb(0, 0, 0)` のように括弧の中にあるカンマは区切りとして扱わない。
- 描き分けは、地物の simplestyle の `fill` や `marker-color` より優先する。`data-choropleth`、`data-circle-size`、数値で色分けするときの `data-circle-color` では、値が数値でない地物は simplestyle の見た目に戻る。`data-heatmap` では、重みの値が数値でない地物は重み 0 になる（数値の値が 1 件も無いか、すべて同じ値のときは、全地物が同じ重みになる）。
- `data-choropleth` では、`fill-opacity` を持たないポリゴンは背景の地図が透けるよう不透明度 0.7 で描く。
- `data-extrusion` は `data-choropleth` と simplestyle の `fill` より優先する。平らな塗りは描かないので、simplestyle の `fill-opacity` と `stroke` も効かない。立体は不透明度 0.9 で描く。高さの値が数値でないポリゴンは平らに描く。
- `data-heatmap`、`data-circle-size`、`data-circle-color` はクラスタリングを止める。`data-heatmap` と `data-circle-size` / `data-circle-color` を両方指定すると、ヒートマップだけを描き、円は描かない。`data-heatmap` はポイントのマーカーを描かない。`data-circle-*` は `marker-symbol` を持つポイントも含めてすべて円で描き、アイコンとタイトルは出さない。
- `"12"` のような数字の文字列は、どの属性でも数値として扱わない。`data-choropleth` と `data-circle-size` では simplestyle の見た目に、`data-heatmap` では重み 0（重みの値がすべて数字の文字列なら、全地物が同じ重み）に、`data-circle-color` ではカテゴリになる。数値で描き分けたい値は、properties に数値型で書く。`data-circle-color` では、`値:色` の対応表を使わない限り、オブジェクトや配列の値は色分けしない。

### 重ねる・範囲を強調する

| 属性 | 説明 | デフォルト |
| --- | --- | --- |
| `data-raster-tiles` | 他の配信元のラスタタイル（ハザードマップ、地理院タイルなど）を 1 枚重ねる。`{z}`、`{x}`、`{y}` を含む URL のテンプレートを書く（TileJSON の URL は使えず、警告が出て重ならない）。ラベルが上に残るよう、スタイルの最初の文字のレイヤーの下に重ねる（文字のレイヤーが無いスタイルでは、すべてのレイヤーの上に重ねる）。下になるスタイルのレイヤー（一部のスタイルの 3D の建物など）は、不透明度を下げないと隠れる | 指定なし |
| `data-raster-tiles-attribution` | 重ねたタイルの出典。HTML を書けるが、リンクと基本的な書式のタグ以外は取り除かれる | 指定なし |
| `data-raster-tiles-opacity` | 不透明度（0〜1。範囲外の値は 0〜1 に収める） | `1` |
| `data-raster-tiles-size` | タイルの大きさ（ピクセル） | `256` |
| `data-raster-tiles-min-zoom` | タイルが配信されている最小ズーム | 指定なし |
| `data-raster-tiles-max-zoom` | タイルが配信されている最大ズーム。これより拡大するとタイルを引き伸ばす | 指定なし |
| `data-mask` | 境界の GeoJSON の URL。その範囲の外側を暗くする。`http://` か `https://` で始まる URL か、`/` か `.` で始まるパスを書く | 指定なし |
| `data-mask-color` | 外側を塗る色 | `#000000` |
| `data-mask-opacity` | 外側を塗る不透明度（0〜1） | `0.3` |
| `data-mask-outline` | 境界線も描く（`on` / `off`）。線は 2 ピクセルで `data-mask-color` の色 | `off` |

```html
<!-- 地理院タイルの写真を 70% の不透明度で重ねる -->
<div
  class="geolonia"
  data-lat="35.6812"
  data-lng="139.7671"
  data-zoom="14"
  data-raster-tiles="https://cyberjapandata.gsi.go.jp/xyz/seamlessphoto/{z}/{x}/{y}.jpg"
  data-raster-tiles-attribution="<a href='https://maps.gsi.go.jp/development/ichiran.html'>地理院タイル</a>"
  data-raster-tiles-opacity="0.7"
  data-raster-tiles-max-zoom="18"
  style="height: 400px;"
></div>

<!-- 市の境界の外を暗くし、境界線を描く -->
<div class="geolonia" data-mask="./city.geojson" data-mask-outline="on" style="height: 400px;"></div>
```

- `data-raster-tiles-attribution` には、ページの作者が書いた値だけを入れる。URL のパラメータなど外から受け取った値を入れない（取り除かれずに残るリンクや画像は表示される）。
- `data-mask` は、`data-lat` と `data-lng`、`data-geojson`、`data-simple-vector` が無ければ、地図を境界の範囲に合わせる。地名のラベルも含めて外側を暗くする。

### UI コントロール

位置を指定する属性には `on`、`off`、または表示位置（`top-right`、`top-left`、`bottom-right`、`bottom-left`）を書く。ただし `data-geolonia-control` は `off` にしても消えない。

| 属性 | 説明 | デフォルト |
| --- | --- | --- |
| `data-navigation-control` | ズームと回転のコントロール | `on` |
| `data-geolocate-control` | 現在地のコントロール | `off` |
| `data-fullscreen-control` | 全画面のコントロール | `off` |
| `data-scale-control` | スケールバー | `off` |
| `data-geolonia-control` | Geolonia のロゴのコントロール。表示位置だけ変えられ、`off` を指定してもロゴは消えない | `on` |

### その他

| 属性 | 説明 | デフォルト |
| --- | --- | --- |
| `data-key` | API キー。CDN の URL の `geolonia-api-key` の代わりに要素ごとに指定する。`data-key` を持つ要素を初期化すると、そのキーがページ内で共有するキーに置き換わり、後から初期化する `data-key` の無い地図もそのキーを使う。ページ内で複数のキーを使い分けるときは、すべての要素に `data-key` を書く | 初期化の時点でページ内で共有しているキー（最初は URL のキー。URL に無ければ、ページ内で最初に `data-key` を持つ要素のキー） |
| `data-gesture-handling` | スクロールできるページで、地図の操作に 2 本指などを求める（`on` / `off`） | `on` |
| `data-loader` | 地図の読み込み中にローディング表示を出す（`on` / `off`） | `on` |
| `data-lazy-loading` | 要素が画面に入るまで地図の初期化を遅らせる。`off` にするとページの読み込み時にすぐ初期化する | `on` |
| `data-api-url` | Geolonia API のベース URL（`/sources` の取得先）。自前の API や開発用の API を指すときだけ書く。相対 URL はページの URL を基準にする。`http://` か `https://` でない値は `console.warn` で警告して無視し、既定の API を使う | `https://api.geolonia.com/v1` |
| `data-plugin` | プラグインに渡す値。embed 自身はこの値を見ず、`atts.plugin` としてプラグインに渡す。どの値で何をするかはプラグインが決める | `off` |
