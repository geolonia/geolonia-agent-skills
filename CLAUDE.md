# Geolonia Skill

## 目的

Geolonia Maps を使った地図アプリの開発を Claude Code で支援するためのプラグイン。
Geolonia Maps の Embed API、JavaScript API、ジオコーディング、マップスタイルなどの知識を Claude に提供し、正確なコード生成を可能にする。

## 構成

```text
.claude-plugin/
└── plugin.json                # プラグイン定義（名前・バージョン・著者）
skills/
├── maps/
│   ├── SKILL.md               # メインスキル定義（自動呼び出し条件 + 基本原則）
│   ├── embed-data-attributes.md # Embed API リファレンス（data-* 属性一覧、data-address）
│   ├── javascript-api.md      # JavaScript API リファレンス
│   ├── geocoding.md           # ジオコーディング（住所↔座標変換・住所正規化）
│   ├── styles.md              # マップスタイル一覧とカスタマイズ
│   └── examples.md            # よくあるパターンのコード例
├── geolonia-google-maps-migration/
│   ├── SKILL.md               # Google Maps → @geolonia/maps-suite 移行手順 + 振り返り
│   ├── AGENTS.md              # 凝縮版クイックリファレンス
│   └── references/            # 既知のギャップ・API差異・回避策の実装例
├── geolonia-mapbox-migration/
│   ├── SKILL.md               # Mapbox GL JS → @geolonia/maps-core / CDN 移行手順
│   ├── AGENTS.md              # 凝縮版クイックリファレンス
│   └── references/            # API の違い・Mapbox 固有機能の代替
└── geolonia-maplibre-migration/
    ├── SKILL.md               # MapLibre GL JS → @geolonia/maps-core / CDN 移行手順
    ├── AGENTS.md              # 凝縮版クイックリファレンス
    └── references/            # API の違い・スタイルと出典の置き換え
```

## 方針

- セットアップは CDN 埋め込みに統一（npm install は使わない）。ただし
  `geolonia-google-maps-migration` は `@geolonia/maps-suite` の npm パッケージ利用を本線にし
  （Google Maps からの移行元コードが npm ベースであることが多いため）、
  script タグで読み込んでいるコードには CDN の `maps-suite/v2` を、
  `@vis.gl/react-google-maps` を使っているコードには `@geolonia/maps-react` を案内する。
  `geolonia-mapbox-migration` も同じ理由で `@geolonia/maps-core` の npm パッケージ利用を本線にし、
  script タグで読み込んでいるコードには CDN の `embed/v6` を案内する。`geolonia-maplibre-migration` も同じ。
  素の `maplibregl.Map` に Geolonia のスタイルを渡す使い方はサポートの対象外なので、`GeoloniaMap` への置き換えを本線にする
- SKILL.md は軽量に保ち、詳細は参照ファイルに分離する
- Geolonia Maps は MapLibre GL JS の拡張であることを前提とする
- `@geolonia/maps-suite` の既知の未実装機能・互換性バグはライブラリ側の課題管理で追跡し、
  解消されるまで `geolonia-google-maps-migration/references/known-gaps.md` に回避策を明記する。
  **このリポジトリは public なので、非公開リポジトリの issue 番号・URL・内部パスは書かない**
- `@geolonia/maps-suite` はリリースごとに Google Maps 互換の範囲が広がる。
  バージョンが上がったら移行スキルの記述と回避策を追随させる（対象バージョンを明記する）
