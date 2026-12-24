# Geolonia Skill

Geolonia Maps を使った地図アプリ開発を支援する [Claude Code](https://code.claude.com/) プラグインです。

## 含まれるスキル

### maps

Geolonia Maps（MapLibre GL JS ベース）を使った地図アプリの開発を支援します。

- **Embed API**: HTML の `data-*` 属性による宣言的な地図埋め込み。位置は座標か住所（`data-address`）で決める。データの値による描き分け、ラスタタイルの重ね合わせ、範囲外のマスク
- **JavaScript API**: `geolonia.Map` / `Marker` / `Popup` / `SimpleStyle` によるプログラマティックな操作
- **ジオコーディング**: Community Geocoder（住所→座標）、Reverse Geocoder（座標→住所）、住所正規化
- **マップスタイル**: 組み込みスタイル一覧とカスタマイズ方法

セットアップは CDN 埋め込みに統一しています。記述は CDN の `embed/v6`（`@geolonia/embed` v6.4.0）の時点です。

### geolonia-google-maps-migration

Google Maps JavaScript API から `@geolonia/maps-suite`（Google Maps 互換 API を持つ
MapLibre GL JS ベースのライブラリ）への移行を支援します。

- **移行先**: npm でバンドルしているコードは `@geolonia/maps-suite`、script タグで Google Maps を読み込んでいるページは CDN の `maps-suite/v3`、React のラッパーは `@geolonia/maps-react`（API 互換ではない）
- **移行手順**: 棚卸し → インストール → API キー取得 → 地図初期化 → マーカー/InfoWindow/
  クラスタリング → 図形 → GeoJSON → カメラ操作 → ビルド・動作確認
- **API 対応表**: `google.maps.*` と `geolonia.maps.*` のクラス・メソッド対応
- **既知のギャップ**: `map.data` のフィーチャがクリックイベントを発火しない、図形・マーカーに
  `editable`/`draggable` 等が無い、`MapOptions` に `mapTypeId`/`restriction` 等が無い、
  サービス系 API（Directions/Places）が未実装、Geocoder は日本の住所の検索のみ、とその回避策

記述は `@geolonia/maps-suite` v3.0.0 時点。互換の範囲はリリースごとに広がるため、
常に最新版を使い、記述より新しい版が入っている場合はインストール済みパッケージの
型定義を正とする方針をスキル側に書いています。

### geolonia-mapbox-migration

Mapbox GL JS から Geolonia Maps への移行を支援します。MapLibre GL JS は Mapbox GL JS v1.13 から分岐したライブラリなので、v1 時代からある API は名前空間の置き換えだけで動きます。このスキルは、置き換えだけでは済まない部分を扱います。

- **移行先**: npm の `mapbox-gl` は `@geolonia/maps-core`、script タグの Mapbox GL JS は CDN の `embed/v6`
- **移行手順**: 棚卸し、インストール、import と CSS、worker の設定、地図の初期化、既定値の確認、スタイルの置き換え、Mapbox 固有 API の書き換え、動作確認
- **Mapbox 固有の機能**: `mapbox://` のスタイルとタイルのスキーマ、`setFog`・FreeCamera などの名前の違い、Standard スタイルの設定 API や 3D モデルレイヤーなど対応するものが無い機能、Mapbox の REST API とプラグイン

記述は `@geolonia/maps-core` v0.10.3（`maplibre-gl` v6 系）と CDN の `embed/v6`（`@geolonia/embed` v6.4.0、MapLibre GL JS v6.21.0）の時点です。

### geolonia-maplibre-migration

MapLibre GL JS で書かれたコードを Geolonia Maps へ移行するのを支援します。`@geolonia/maps-core` の `GeoloniaMap` は `maplibregl.Map` を継承しているので、地図を作るクラスとスタイルを置き換えれば、ほかのコードはおおむねそのまま動きます（`maplibre-gl` を v6 系に上げる場合は、`import maplibregl from 'maplibre-gl'` を `import * as maplibregl from 'maplibre-gl'` に書き換えるなど、v6 の変更への対応も要ります）。Geolonia のスタイルを素の `maplibregl.Map` に渡す使い方はサポートの対象外なので、このスキルはクラスの置き換えを本線にします。

- **移行先**: npm の `maplibre-gl` は `@geolonia/maps-core`、script タグの MapLibre GL JS は CDN の `embed/v6`、`react-map-gl/maplibre` は `@geolonia/maps-react`（API 互換ではない）
- **置き換えるもの**: OpenStreetMap のラスタータイルやほかの配信元のスタイル、自分で書いていた出典、ベースマップのソースとレイヤーの ID、API キー、worker の設定
- **範囲外**: Leaflet で書かれたコード（API がまったく違うため）

記述は `@geolonia/maps-core` v0.10.3（`maplibre-gl` v6 系）と CDN の `embed/v6`（`@geolonia/embed` v6.4.0、MapLibre GL JS v6.21.0）の時点です。

## 要件

- Claude Code v1.0.33 以降

## インストール

マーケットプレイスから追加してインストールします。

```text
/plugin marketplace add geolonia/geolonia-agent-skills
/plugin install geolonia@geolonia
```

## 使い方

地図関連のリクエストをすると、Claude が自動的にスキルを読み込みます。

```text
「Geolonia Maps で東京タワーにマーカーを置いた地図を作って」
```

明示的に呼び出す場合はスラッシュコマンドを使います。

```text
/geolonia:maps
```

## ローカル開発

リポジトリをクローンして `--plugin-dir` フラグで直接読み込みます。

```bash
git clone git@github.com:geolonia/geolonia-agent-skills.git
```

任意のプロジェクトディレクトリで Claude Code を起動する際にプラグインを指定します。

```bash
cd /path/to/your-project
claude --plugin-dir /path/to/skill
```

スキルファイルを編集した場合は、Claude Code を再起動すると変更が反映されます。

### バリデーション

プラグインの構成が正しいか検証できます。

```bash
claude plugin validate /path/to/skill
```

## プラグイン構成

```text
.claude-plugin/
└── plugin.json                # プラグイン定義
skills/
├── maps/
│   ├── SKILL.md               # メインスキル定義（自動呼び出し条件 + 基本原則）
│   ├── embed-data-attributes.md # Embed API リファレンス（data-* 属性一覧、data-address）
│   ├── javascript-api.md      # JavaScript API リファレンス
│   ├── geocoding.md           # ジオコーディング（住所↔座標変換・住所正規化）
│   ├── styles.md              # マップスタイル一覧とカスタマイズ
│   └── examples.md            # よくあるパターンのコード例
├── geolonia-google-maps-migration/
│   ├── SKILL.md               # メインスキル定義（移行手順 + 振り返り）
│   ├── AGENTS.md              # 凝縮版クイックリファレンス
│   └── references/
│       ├── known-gaps.md      # maps-suite に無い機能と回避策
│       ├── api-differences.md # 細部が異なる API（InfoWindow.open() など）
│       ├── marker-icons.md    # マーカーアイコン（SymbolPath / 画像 URL）
│       └── shapes.md          # 図形（Polyline/Polygon/Rectangle/Circle）の移行
├── geolonia-mapbox-migration/
│   ├── SKILL.md               # メインスキル定義（移行先の選び方 + 移行手順）
│   ├── AGENTS.md              # 凝縮版クイックリファレンス
│   └── references/
│       ├── api-differences.md # import・worker 設定・GeoloniaMap の既定値・CDN の場合の差分
│       └── known-gaps.md      # Mapbox 固有の機能と、その代わりに使うもの
└── geolonia-maplibre-migration/
    ├── SKILL.md               # メインスキル定義（移行先の選び方 + 移行手順）
    ├── AGENTS.md              # 凝縮版クイックリファレンス
    └── references/
        ├── api-differences.md # import・古い版から上げる場合・worker 設定・GeoloniaMap の既定値・CDN の場合の差分
        └── style-replacement.md # スタイル・出典・ベースマップの ID の置き換え
```

## ライセンス

MIT
