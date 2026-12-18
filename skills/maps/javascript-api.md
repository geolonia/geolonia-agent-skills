# JavaScript API リファレンス

CDN スクリプト読み込み後、グローバル変数 `geolonia` が利用可能になる。
MapLibre GL JS の全クラスが `geolonia` 名前空間で提供される。

## Map

```javascript
const map = new geolonia.Map('#map');
```

コンストラクタの引数はセレクタ文字列、または MapLibre GL JS の `MapOptions` オブジェクト:

```javascript
const map = new geolonia.Map({
  container: 'map',
  style: 'geolonia/basic-v2',
  center: [139.7671, 35.6812],
  zoom: 14,
  pitch: 30,
  bearing: 0
});
```

`geolonia.Map` は `maplibregl.Map` の拡張クラスなので、全メソッド・イベント・プロパティが使える。
MapLibre GL JS のドキュメント: https://maplibre.org/maplibre-gl-js/docs/API/classes/Map/

### 主要イベント

```javascript
map.on('load', () => { /* マップ読み込み完了 */ });
map.on('click', (e) => { console.log(e.lngLat); });
map.on('moveend', () => { console.log(map.getCenter()); });
map.on('zoomend', () => { console.log(map.getZoom()); });
```

### 地図を表示できない環境

WebGL がまったく使えないなどで地図の描画を初期化できないと（WebGL2 が無く WebGL1 だけある環境では、CDN の `embed` が自動で `embed-webgl1.js` に切り替えて地図を表示する）、地図のコンテナに原因と利用者が試せる手順を示す案内が自動で表示される（`geolonia.supported()` のような判定用の関数は無い）。`new geolonia.Map()` で作る地図では、文言を `errorMessage` オプションで変えられ（`class="geolonia"` の地図には対応する `data-*` 属性が無い）、`false`（または `'off'`）にすると何も表示しない。案内を表示したうえでコンストラクタは例外を投げるので、地図の後に続く処理を止めたくない場合は `try` / `catch` で囲む。

```javascript
let map;
try {
  map = new geolonia.Map({
    container: 'map',
    errorMessage: '地図を表示できませんでした。別のブラウザでお試しください。', // HTML ではなく文字列として表示される
  });
} catch (e) {
  // WebGL を初期化できなかった場合は、案内がコンテナに表示済み。
  // コンテナが見つからない、API キーが無いのに Geolonia のスタイルを指定した、などの場合は案内は出ないので、ログに残す
  console.error(e);
}

if (map) {
  map.on('load', () => {
    // 地図に依存する処理
  });
}
```

## Marker

```javascript
const marker = new geolonia.Marker({ color: '#FF0000' })
  .setLngLat([139.7671, 35.6812])
  .addTo(map);
```

カスタム HTML マーカー:

```javascript
const el = document.createElement('div');
el.className = 'custom-marker';
el.style.width = '30px';
el.style.height = '30px';
el.style.backgroundImage = 'url(marker.png)';
el.style.backgroundSize = 'cover';

new geolonia.Marker({ element: el })
  .setLngLat([139.7671, 35.6812])
  .addTo(map);
```

## Popup

```javascript
const popup = new geolonia.Popup({ offset: 25 })
  .setHTML('<h3>東京駅</h3><p>丸の内</p>');

// マーカーにポップアップを紐付け
marker.setPopup(popup);

// 地図上に直接ポップアップを表示
new geolonia.Popup()
  .setLngLat([139.7671, 35.6812])
  .setHTML('<p>ここ</p>')
  .addTo(map);
```

## SimpleStyle（GeoJSON 表示）

GeoJSON データを SimpleStyle 仕様で地図に表示する Geolonia 独自の機能:

```javascript
map.on('load', () => {
  fetch('./data.geojson')
    .then(res => res.json())
    .then(geojson => {
      new geolonia.SimpleStyle(geojson)
        .addTo(map)
        .fitBounds();
    });
});
```

SimpleStyle は GeoJSON の `properties` に設定されたスタイル属性（`marker-color`, `stroke`, `fill` など）を自動で反映する。

## データの値で描き分ける・重ねる

Embed API の `data-choropleth` などの属性に当たる機能は、`new geolonia.Map()` のオプションで渡す。下の例はそれぞれ別の地図で、コンテナ（`#map`、`#map2` など）がページにある前提。値の扱い（既定の色、数字の文字列を数値と見なさないことなど）は [Embed API リファレンス](embed-data-attributes.md) の同名の属性と同じ:

```javascript
const map = new geolonia.Map({
  container: 'map',
  geojson: './cities.geojson',
  // ポリゴンを population の値で塗り分ける
  choropleth: { property: 'population', colors: ['#FFF2CC', '#B3261E'], range: [0, 1000000] },
});

new geolonia.Map({ container: 'map2', geojson: './shops.geojson', heatmap: 'sales' }); // true ならすべて同じ重み
new geolonia.Map({
  container: 'map3',
  geojson: './shops.geojson',
  // 値ごとの色はオブジェクトで渡す
  circle: { size: 'sales', color: 'status', colors: { normal: '#3b82f6', danger: '#ef4444' } },
});
new geolonia.Map({ container: 'map4', geojson: './cities.geojson', pitch: 60, extrusion: 'population' });
new geolonia.Map({ container: 'map5', projection: 'globe', zoom: 2 });
new geolonia.Map({
  container: 'map6',
  rasterTiles: { url: 'https://cyberjapandata.gsi.go.jp/xyz/seamlessphoto/{z}/{x}/{y}.jpg', opacity: 0.7, maxZoom: 18 },
});
new geolonia.Map({ container: 'map7', mask: { geojson: './city.geojson', outline: true } });
```

`SimpleStyle` にも `choropleth`、`heatmap`、`circle`、`extrusion` を渡せる:

```javascript
// geojson オプションを付けずに作った地図に足す（geojson オプションの地図には、同じ ID の SimpleStyle が既にある）
const plainMap = new geolonia.Map({ container: 'map8' });
plainMap.on('load', async () => {
  const geojson = await fetch('./cities.geojson').then((res) => res.json());
  new geolonia.SimpleStyle(geojson, { choropleth: 'population' }).addTo(plainMap).fitBounds();
});
```

`new geolonia.Map('#map')` のようにコンテナのセレクタだけを渡すと、コンテナの data 属性のうち、位置・表示、スタイル、マーカー、`data-geojson`、`data-simple-vector`、UI コントロールなどの基本の属性だけを読む。`data-choropleth`、`data-heatmap`、`data-circle-*`、`data-extrusion`、`data-projection`、`data-raster-tiles`、`data-mask`、`data-api-url` は読まないので、上のようにオプションで渡す。`data-geojson` は読むが、セレクタが指す要素に中身があって JSON として読めないと、警告して無視せずに例外になり、地図が作られない（警告して無視するのは `class="geolonia"` の要素だけ）。住所で位置を決める `data-address` は Embed API のプラグインなので、`new geolonia.Map()` では使えない（`class="geolonia"` の要素に書く）。

## NavigationControl / その他コントロール

```javascript
map.addControl(new geolonia.NavigationControl(), 'top-right');
map.addControl(new geolonia.GeolocateControl(), 'top-right');
map.addControl(new geolonia.ScaleControl(), 'bottom-left');
map.addControl(new geolonia.FullscreenControl(), 'top-right');
```

## ソース・レイヤー操作

MapLibre GL JS と同じ API でソースとレイヤーを操作:

```javascript
map.on('load', () => {
  map.addSource('points', {
    type: 'geojson',
    data: {
      type: 'FeatureCollection',
      features: [
        {
          type: 'Feature',
          geometry: { type: 'Point', coordinates: [139.7671, 35.6812] },
          properties: { title: '東京駅' }
        }
      ]
    }
  });

  map.addLayer({
    id: 'points-layer',
    type: 'circle',
    source: 'points',
    paint: {
      'circle-radius': 8,
      'circle-color': '#FF0000'
    }
  });
});
```

## プラグイン

Embed API のプラグインシステム:

```javascript
const myPlugin = (map, target, atts) => {
  // map: MapLibre GL JS Map インスタンス
  // target: コンテナ DOM 要素
  // atts: data-* 属性のオブジェクト
  console.log('Map loaded at', map.getCenter());
};

window.geolonia.registerPlugin(myPlugin);
```

プラグインスクリプトは Embed API のスクリプトより後に、`async` を付けずに読み込む（`DOMContentLoaded` より前に登録しないと、作られた後の地図ではプラグインが動かない。読み込み順の注意は [Embed API リファレンス](embed-data-attributes.md) の「住所で位置を決める」を参照）:

```html
<script src="https://cdn.geolonia.com/embed/v6/embed?geolonia-api-key=YOUR-API-KEY"></script>
<script src="my-plugin.js"></script>
```
