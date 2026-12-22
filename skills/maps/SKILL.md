---
name: maps
description: >
  Geolonia Maps（MapLibre GL JS ベースの日本向け地図プラットフォーム）を使った
  地図アプリ開発を支援する。地図の CDN 埋め込み、住所や地名で位置を決めた地図の表示、
  マーカー・ポップアップの追加、GeoJSON データの表示と値による描き分け、
  住所ジオコーディングと日本語住所正規化、マップスタイルの指定とカスタマイズを
  行うときに使用する。Geolonia、Geolonia Maps、MapLibre、地図埋め込み、住所の地図、
  マーカー、GeoJSON、ジオコーディングといったリクエストで呼び出す。
---

# Geolonia Maps 開発ガイド

## 概要

Geolonia Maps は MapLibre GL JS をベースにした日本向け地図プラットフォーム。
`maplibregl` の全クラスが `geolonia` 名前空間で利用でき、HTML の data 属性による宣言的な地図埋め込みも可能。

## いつ使うか（When to Use This Skill）

以下のようなリクエストで使用する:

- Geolonia Maps / Geolonia の地図をページに埋め込みたい
- 住所や地名（都道府県、市区町村、町丁・字）の場所を地図で示したい
- 地図にマーカー・ポップアップ・GeoJSON レイヤーを表示したい
- 住所から座標を求めたい（ジオコーディング）、座標から住所を求めたい（逆ジオコーディング）、日本語住所を正規化したい
- マップスタイルを指定・切り替え・カスタマイズしたい
- MapLibre GL JS ベースで日本向けの地図機能（GSI スタイル等）を使いたい

次の場合は無理に適用しない:

- Mapbox GL JS や Google Maps など他プロバイダ固有の API に閉じた質問
- 既存の MapLibre GL JS / Mapbox GL JS / Google Maps のコードからの移行 → `geolonia-maplibre-migration` / `geolonia-mapbox-migration` / `geolonia-google-maps-migration` スキルを使う
- 地図と無関係な一般的な Web 実装

## セットアップ（CDN）

```html
<script type="text/javascript" src="https://cdn.geolonia.com/embed/v6/embed?geolonia-api-key=YOUR-API-KEY"></script>
```

- API キーは Geolonia のタイル・スタイルを使う場合に必要
- Geolonia のスタイルもタイルも参照しない外部の style.json を指定する場合は、有効な API キーは要らない（外部の style.json でも Geolonia のタイルを参照していればキーが要る）。URL の `geolonia-api-key` パラメータも省ける（省くとブラウザのコンソールに `console.error` で `[Geolonia] Missing API key.` が出るが、表示には影響しない）
- `embed/v6` は MapLibre GL JS v6 系を同梱し、その worker を `blob:` URL から起動する。Content-Security-Policy を設定しているページでは `worker-src blob:` を許可する
- `</body>` の直前に配置する
- `async`、`defer`、`type="module"` を付けない通常の `<script>` で読み込む。WebGL2 が使えない環境では、`embed` が同じディレクトリの `embed-webgl1.js`（MapLibre GL JS v5 系）に自動で切り替わるが、`type="module"` だと切り替えられずに地図が表示されない。`async` や `defer` だと切り替え後の読み込みが遅れ、後に続くスクリプト（`plugins/address.js` など）が先に動くことがある
- 住所で位置を決める `data-address` を使うときは、`embed` の後に `https://cdn.geolonia.com/embed/v6/plugins/address.js` も読み込む
- 新規実装では `embed/v6/embed` を使う。`embed/v5/embed`（MapLibre GL JS v5 系を同梱）と旧形式の `v1/embed` は旧版で、配信は続いているが新しく書くコードでは使わない

## 基本原則

1. **MapLibre GL JS 互換**: `maplibregl.Map` → `geolonia.Map`、`maplibregl.Marker` → `geolonia.Marker` のように名前空間を置換するだけで全メソッド・イベントが使える
2. **Embed API 優先**: コードを書かずに HTML の data 属性だけで地図を表示できる場合は Embed API を使う
3. **位置は座標か住所で決める**: Embed API では、地図の位置を `data-lat` / `data-lng` と同じように `data-address`（日本の住所）でも決められる。住所の場所を見せるだけなら、ジオコーディングで座標を調べて書かずに `data-address` を使う
4. **JavaScript API**: 動的な操作が必要な場合は `geolonia.Map` を使うプログラマティックな方法を使う
5. **日本向け最適化**: GSI スタイル、日本語住所正規化、Community Geocoder など日本特有の機能が充実

## リファレンス

各トピックの詳細は以下を参照:

- [Embed API リファレンス](embed-data-attributes.md) - data-* 属性の一覧と既定値、住所で位置を決める data-address、データの値による描き分け、重ねるタイルとマスク
- [JavaScript API リファレンス](javascript-api.md) - geolonia.Map、Marker、Popup、SimpleStyle、プラグイン
- [ジオコーディング](geocoding.md) - 住所→座標、座標→住所、住所正規化
- [マップスタイル](styles.md) - 組み込みスタイル一覧とカスタマイズ方法
- [コード例](examples.md) - よくあるパターンの実装例

## 公式ドキュメント

- https://docs.geolonia.com/
- https://github.com/geolonia/embed
