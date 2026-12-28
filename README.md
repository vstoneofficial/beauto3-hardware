# beauto3-hardware

ビュートローバー3をはじめとする、ビュート3シリーズのハードウェア関連データを公開するリポジトリです。

## 公開データ

| フォルダ | 製品 | 内容 |
|---|---|---|
| [BeautoRover3](BeautoRover3) | ビュートローバー3 | 3D モデル（STEP）、部品表（CSV） |

## ダウンロード

GitHub の「Code」→「Download ZIP」で、すべてのデータをまとめてダウンロードできます。
git を使う場合は、次のように clone してください。

```
git clone https://github.com/vstoneofficial/beauto3-hardware.git
```

## ビュートローバー3

3D モデルは STEP 形式（`.stp`）で、単位は mm です。STEP に対応した 3D CAD ソフトで開けます。
全体の形を見るときは `BeautoRover3.stp` を、部品ごとに使うときは各部品のファイルを開いてください。

### 組み立て品

| ファイル | 内容 | 数 |
|---|---|---|
| [BeautoRover3.stp](BeautoRover3/BeautoRover3.stp) | ビュートローバー3 全体 | ― |
| [wheel_asm_l.stp](BeautoRover3/wheel_asm_l.stp) | 左の車輪ユニット（車輪、TT モータ、モータマウント） | 1 |
| [wheel_asm_r.stp](BeautoRover3/wheel_asm_r.stp) | 右の車輪ユニット（車輪、TT モータ、モータマウント） | 1 |
| [VS-WRC082.stp](BeautoRover3/VS-WRC082.stp) | 基板 VS-WRC082 | 2 |

### 部品

| ファイル | 内容 | 数 |
|---|---|---|
| [main_frame.stp](BeautoRover3/main_frame.stp) | メインフレーム | 1 |
| [motor_mount_l.stp](BeautoRover3/motor_mount_l.stp) | モータマウント（左） | 1 |
| [motor_mount_r.stp](BeautoRover3/motor_mount_r.stp) | モータマウント（右） | 1 |
| [TT_motor.stp](BeautoRover3/TT_motor.stp) | TT モータ | 2 |
| [wheel.stp](BeautoRover3/wheel.stp) | 車輪 | 2 |
| [stand.stp](BeautoRover3/stand.stp) | スタンド | 2 |
| [battery_box.stp](BeautoRover3/battery_box.stp) | 電池ボックス | 1 |
| [battery_mount.stp](BeautoRover3/battery_mount.stp) | 電池ボックス用マウント | 1 |
| [circuit_mount.stp](BeautoRover3/circuit_mount.stp) | 基板用マウント | 1 |
| [VS-WRC081.stp](BeautoRover3/VS-WRC081.stp) | ロボット制御基板 VS-WRC081 | 1 |

「数」は、ビュートローバー3 1台に含まれる数です。車輪ユニットに含まれる部品も数えています。
各部品の大きさと体積は、部品表 [parts.csv](BeautoRover3/parts.csv) にまとめています。

## 関連リポジトリ

| リポジトリ | 内容 |
|---|---|
| [vs-wrc081](https://github.com/vstoneofficial/vs-wrc081) | ロボット制御基板 VS-WRC081 用の Arduino ライブラリ |
| [nano-studio](https://github.com/vstoneofficial/nano-studio) | Arduino Nano / Nano ESP32 と VS-WRC081 用の開発環境 |

Copyright 2026 Vstone Co., Ltd.
