# mmd2gltf エコシステム 全体図

[English](ECOSYSTEM.en.md)

mmd2gltf の各リポジトリの関係を、この 1 ページにまとめています。各 README の冒頭にある表は入口の案内で、
データの流れ・物理エンジンの移植関係・対応するスキーマの版・一致の確かめ方はここが正本です。

## データの流れ

```mermaid
flowchart LR
  src["PMX / VMD"] -->|変換| gui["mmd2gltf-gui<br/>Python 版 GUI / CLI"]
  src -->|変換 + 物理ベイク| cs["mmd2gltf-cs<br/>C# 版"]
  gui --> glb[".glb + extras.mmd"]
  cs --> glb
  glb --> unity["Unity<br/>mmd2gltf-unity-physics-importer"]
  glb --> ue5["UE5<br/>mmd2gltf-ue5-physics-importer"]
  glb --> blender["Blender<br/>mmd2gltf-blender-physics-importer"]
  glb --> facet["FacetGL<br/>ビューア"]
```

変換は 1 回だけです。glTF で表せない MMD 固有のデータ(剛体・ジョイント・トゥーン・スフィアなど)は
`extras.mmd` に元の値のまま入り、各インポーターがそれを読んで再構築します。
`extras.mmd` の仕様の正本は [extrasMmd_schema.md](mmd2gltf/extrasMmd_schema.md) です。

## 物理エンジンの系統

```mermaid
flowchart TD
  core["mmd2gltf-cs-physics<br/>C# ・ Bullet 2.75 互換 ・ 正本"]
  core -->|submodule| cs["mmd2gltf-cs<br/>ベイクに使用"]
  core -->|ソースの複製| unity["Unity<br/>Assets/MMD_Scripts/MmdPhysics"]
  core -->|C++ へ移植| ue5["UE5<br/>MmdPhysicsCore"]
  ue5 -->|無改変で同梱| blender["Blender<br/>native/vendor/MmdPhysicsCore"]
  core -->|TypeScript へ移植| facet["FacetGL<br/>src/physics/engine"]
```

エンジンを直すときは、まず mmd2gltf-cs-physics を直し、そこから下流へ反映します。

| 下流 | 形 | 一致の確かめ方 |
|---|---|---|
| mmd2gltf-cs | submodule | submodule の参照先を更新 |
| Unity | ソースの複製 | SyncGuard(コメント・空白を除いた内容の比較)。cs-physics の CI が毎日、Unity の CI が複製を変えたときに実行 |
| UE5 | C++ 移植 | C# 版と 300 フレーム後の全剛体がビット単位で一致することを自動テストで確認(モデルが必要なためローカルで実行) |
| Blender | UE5 のコアを無改変で同梱 | `sync_check.py` で UE5 と比較。UE5 の CI が、コアを変えたときに Blender 側のビルドとテストを Windows / macOS で実行 |
| FacetGL | TypeScript 移植 | `npm run parity` で C# 版とビット単位で比較(モデルが必要なためローカルで実行) |

Blender の自作エンジンは Windows x64 / macOS arm64 のみです。それ以外の環境では自動で Blender 内蔵の
Bullet 方式になり、動きは近いものの完全には一致しません。

## 各リポジトリ

| リポジトリ | 役割 | `extras.mmd` の版 | 物理 |
|---|---|---|---|
| [mmd2gltf-gui](https://github.com/masaka1024/mmd2gltf-gui) | 変換(Python 版、Windows EXE あり)。仕様書の正本を置く | 出力: V1.3.0 | 簡易ベイク(試験機能) |
| [mmd2gltf-cs](https://github.com/masaka1024/mmd2gltf-cs) | 変換(C# 版) | 出力: [V1.3.0](https://github.com/masaka1024/mmd2gltf-gui/blob/V1.3.0/mmd2gltf/extrasMmd_schema.md) | cs-physics でベイク |
| [mmd2gltf-unity-physics-importer](https://github.com/masaka1024/mmd2gltf-unity-physics-importer) | Unity へ取り込み | 読む: [V1.2.0](https://github.com/masaka1024/mmd2gltf-gui/blob/V1.2.0/mmd2gltf/extrasMmd_schema.md)(V1.3.0 の出力も読める) | cs-physics の複製 |
| [mmd2gltf-ue5-physics-importer](https://github.com/masaka1024/mmd2gltf-ue5-physics-importer) | UE5 へ取り込み | 読む: [V1.3.0](https://github.com/masaka1024/mmd2gltf-gui/blob/V1.3.0/mmd2gltf/extrasMmd_schema.md) | C++ 移植 |
| [mmd2gltf-blender-physics-importer](https://github.com/masaka1024/mmd2gltf-blender-physics-importer) | Blender へ取り込み | 読む: [V1.2.0](https://github.com/masaka1024/mmd2gltf-gui/blob/V1.2.0/mmd2gltf/extrasMmd_schema.md)(V1.3.0 の出力も読める) | UE5 の C++ 版を同梱 / Blender 内蔵 Bullet |
| [FacetGL](https://github.com/masaka1024/facetgl) | ビューア(Web 版あり) | 読む: [V1.3.0](https://github.com/masaka1024/mmd2gltf-gui/blob/V1.3.0/mmd2gltf/extrasMmd_schema.md) | TypeScript 移植(試験機能) |
| [mmd2gltf-cs-physics](https://github.com/masaka1024/mmd2gltf-cs-physics) | 物理エンジン本体(直接は使わない) | — | 正本 |

スキーマの版は mmd2gltf-gui のリリースタグです。版ごとの変更は
[extrasMmd_schema.md の「仕様の版」](mmd2gltf/extrasMmd_schema.md) にあります。

このページを変えたときは、各 README 冒頭の表と食い違っていないかも確認してください。
