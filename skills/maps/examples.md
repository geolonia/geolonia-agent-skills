# コード例

## 基本: 地図を表示する

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Geolonia Map</title>
</head>
<body>
  <div class="geolonia"
    data-lat="35.6812"
    data-lng="139.7671"
    data-zoom="14"
    style="width: 100%; height: 400px;">
  </div>
  <script type="text/javascript" src="https://cdn.geolonia.com/embed/v6/embed?geolonia-api-key=YOUR-API-KEY"></script>
</body>
</html>
```

## 住所で地図を表示する

座標の代わりに `data-address` に住所を書く。`plugins/address.js` を `embed` の後に読み込む:

```html
<div class="geolonia"
  data-address="東京都千代田区丸の内一丁目"
  style="width: 100%; height: 400px;">
  <p>東京都千代田区丸の内一丁目</p>
</div>
<script type="text/javascript" src="https://cdn.geolonia.com/embed/v6/embed?geolonia-api-key=YOUR-API-KEY"></script>
<script type="text/javascript" src="https://cdn.geolonia.com/embed/v6/plugins/address.js"></script>
```

町丁・字まで読めたので、その範囲を塗り、マーカーを立て、中の HTML をポップアップにする。`東京都` や `東京都千代田区` のように都道府県や市区町村までなら、その範囲を塗るだけでマーカーは立てない。

入力欄の住所へ地図を動かすときは、`data-address` を書き換える。結果はプラグインが `data-address-status`（`ok`、`not-found`、`error`）に書く:

```html
<form id="search">
  <label for="address">住所</label>
  <input type="text" id="address" placeholder="東京都千代田区丸の内一丁目">
  <button type="submit">表示</button>
</form>
<p id="message" role="status"></p>
<div class="geolonia" id="map" data-address="東京都" style="width: 100%; height: 400px;"></div>

<script type="text/javascript" src="https://cdn.geolonia.com/embed/v6/embed?geolonia-api-key=YOUR-API-KEY"></script>
<script type="text/javascript" src="https://cdn.geolonia.com/embed/v6/plugins/address.js"></script>
<script>
  const container = document.getElementById('map');
  const message = document.getElementById('message');

  // 「表示」で調べ始めた結果だけを表示する（最初の data-address="東京都" の結果などは表示しない）
  let waiting = false;
  const messages = {
    ok: '',
    'not-found': '住所が見つかりませんでした',
    error: '住所を調べられませんでした。時間をおいて試してください',
  };

  // plugins/address.js が読み込まれていないと data-address-status は書かれず、「検索中…」のままになる
  document.getElementById('search').addEventListener('submit', (event) => {
    event.preventDefault();
    const address = document.getElementById('address').value.trim();
    if (!address) {
      waiting = false;
      message.textContent = '住所を入力してください';
      return;
    }
    waiting = true;
    message.textContent = '検索中…';
    container.dataset.address = address;
  });

  // 結果が前と同じ値でも、属性が書き込まれるたびに呼ばれる
  new MutationObserver(() => {
    if (!waiting) return;
    waiting = false;
    message.textContent = messages[container.dataset.addressStatus] ?? '';
  }).observe(container, { attributes: true, attributeFilter: ['data-address-status'] });
</script>
```

## 複数マーカーを GeoJSON で表示

```html
<div id="map" class="geolonia"
  data-geojson="./markers.geojson"
  data-cluster="on"
  data-cluster-color="#FF6600"
  data-marker="off"
  style="width: 100%; height: 500px;">
</div>
```

markers.geojson:

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "geometry": { "type": "Point", "coordinates": [139.7671, 35.6812] },
      "properties": { "title": "東京駅", "description": "東京都千代田区" }
    },
    {
      "type": "Feature",
      "geometry": { "type": "Point", "coordinates": [135.5023, 34.6937] },
      "properties": { "title": "大阪駅", "description": "大阪府大阪市" }
    }
  ]
}
```

## JavaScript でマーカーとポップアップを追加

```html
<div id="map" style="width: 100%; height: 500px;"></div>
<script type="text/javascript" src="https://cdn.geolonia.com/embed/v6/embed?geolonia-api-key=YOUR-API-KEY"></script>
<script>
  const map = new geolonia.Map({
    container: 'map',
    style: 'geolonia/basic-v2',
    center: [139.7671, 35.6812],
    zoom: 12
  });

  const locations = [
    { lngLat: [139.7671, 35.6812], title: '東京駅' },
    { lngLat: [139.7016, 35.6580], title: '渋谷駅' },
    { lngLat: [139.7006, 35.6902], title: '新宿駅' }
  ];

  locations.forEach(loc => {
    const popup = new geolonia.Popup({ offset: 25 })
      .setHTML(`<h3>${loc.title}</h3>`);

    new geolonia.Marker()
      .setLngLat(loc.lngLat)
      .setPopup(popup)
      .addTo(map);
  });
</script>
```

## 3D ビル表示

```html
<div class="geolonia"
  data-lat="35.6812"
  data-lng="139.7671"
  data-zoom="16"
  data-pitch="45"
  data-3d="on"
  style="width: 100%; height: 500px;">
</div>
```

## 住所検索付き地図（座標を使う場合）

地図の位置を変えるだけなら、上の「住所で地図を表示する」のように `data-address` を書き換えるほうが短い。座標そのものが要るとき（`new geolonia.Map()` で作った地図を動かす、座標を保存するなど）は、ジオコーディングで座標を求める:

```html
<div style="margin-bottom: 8px;">
  <input type="text" id="address" placeholder="住所を入力" style="width: 300px; padding: 4px;">
  <button id="search">検索</button>
</div>
<div id="map" style="width: 100%; height: 500px;"></div>

<script type="text/javascript" src="https://cdn.geolonia.com/embed/v6/embed?geolonia-api-key=YOUR-API-KEY"></script>
<script src="https://cdn.geolonia.com/community-geocoder.js"></script>
<script>
  const map = new geolonia.Map({
    container: 'map',
    style: 'geolonia/basic-v2',
    center: [139.7671, 35.6812],
    zoom: 12
  });

  let currentMarker = null;

  // plugins/address.js が読み込まれていないと data-address-status は書かれず、「検索中…」のままになる
  document.getElementById('search').addEventListener('submit', (event) => {
    event.preventDefault();
    const address = document.getElementById('address').value;
    if (!address) return;

    getLatLng(address, (result) => {
      const lngLat = [result.lng, result.lat];

      map.flyTo({ center: lngLat, zoom: 16 });

      if (currentMarker) currentMarker.remove();

      currentMarker = new geolonia.Marker()
        .setLngLat(lngLat)
        .setPopup(
          new geolonia.Popup().setHTML(
            `<p>${result.pref}${result.city}${result.town}${result.addr}</p>`
          )
        )
        .addTo(map)
        .togglePopup();
    }, (error) => {
      alert('住所が見つかりませんでした');
    });
  });
</script>
```

## クリック位置の逆ジオコーディング

```html
<div id="map" style="width: 100%; height: 500px;"></div>
<div id="result"></div>

<script type="text/javascript" src="https://cdn.geolonia.com/embed/v6/embed?geolonia-api-key=YOUR-API-KEY"></script>
<script src="https://cdn.jsdelivr.net/npm/@geolonia/open-reverse-geocoder@latest/dist/index.js"></script>
<script>
  const map = new geolonia.Map({
    container: 'map',
    style: 'geolonia/basic-v2',
    center: [139.7671, 35.6812],
    zoom: 10
  });

  map.on('click', async (e) => {
    const { lng, lat } = e.lngLat;
    const result = await openReverseGeocoder([lng, lat]);
    document.getElementById('result').textContent =
      `${result.prefecture}${result.city} (${lat.toFixed(4)}, ${lng.toFixed(4)})`;
  });
</script>
```

## GeoJSON レイヤーの動的追加

```javascript
const map = new geolonia.Map({
  container: 'map',
  style: 'geolonia/basic-v2',
  center: [139.7671, 35.6812],
  zoom: 10
});

map.on('load', () => {
  // SimpleStyle で簡単に追加
  fetch('./areas.geojson')
    .then(res => res.json())
    .then(geojson => {
      new geolonia.SimpleStyle(geojson)
        .addTo(map)
        .fitBounds();
    });
});
```

## GSI スタイルで日本地図を表示

```html
<div class="geolonia"
  data-style="geolonia/gsi"
  data-lat="36.0"
  data-lng="138.0"
  data-zoom="5"
  style="width: 100%; height: 500px;">
</div>
```
