# GNSSの記録・再生とLichtblick表示

2026-12-01〜02にこのPCで使った手順。GNSS単体を対象とし、ロボットのbringupは起動しない。
保存データの再生には受信機・アンテナ・NTRIP接続は不要。
実機起動と再生は同じROSドメインで同時に行わない。

RTK接続先・認証・再接続の仕様は [RTK資料](rtk_tsudanuma.md)、
位置・品質・共分散の意味は [GNSS出力契約](gnss_output_contract.md) を参照する。
今回の実測と再生確認の範囲は [確認記録](validation/gnss_walk_lichtblick_20261202.md) に分けた。

## このPCの構成

| 項目 | 値 |
| --- | --- |
| OS / ROS | Ubuntu 22.04.5 LTS / ROS 2 Humble |
| ROS環境 | `ROS_DOMAIN_ID=216`、`ROS_LOCALHOST_ONLY=1` |
| 表示アプリ | Lichtblick 1.31.0、`~/.local/bin/lichtblick` |
| 中継 | Foxglove Bridge 3.6.3、`127.0.0.1:8765` |
| ブリッジのローカル配置 | `~/.local/share/lichtblick/ros_bridge/root/opt/ros/humble` |
| 保存済みレイアウト名 | `GNSS outdoor test` |
| レイアウト移植用ファイル | [layouts/gnss_outdoor_test.json](layouts/gnss_outdoor_test.json) |

Foxglove BridgeはROS 2をWebSocketへ中継する。Foxgloveアプリやアカウントは不要。
ブリッジは同じPC内でのみ待ち受ける。背景地図の読み込みにはネット接続が必要。

以下はこのPCの既存installを使う手順。`install/gnss_reset_clean` は2026-11-17の
出力変換・メッセージのビルド成果物であり、別PCやクリーンなチェックアウトに存在する保証はない。
存在しない場合は [ビルド手順](../../../docs/BUILD.md) と
[出力契約のビルド・検証](gnss_output_contract.md#オフライン検証) に従って準備する。
当日のソースSHAと既存バイナリの来歴を同一視しない。

## 各ターミナルの共通準備

記録・再生・ブリッジ・トピック確認に使う各ターミナルで実行する。

```bash
cd ~/ros2_ws
source /opt/ros/humble/setup.bash
source install/setup.bash
source install/gnss_reset_clean/local_setup.bash
export ROS_DOMAIN_ID=216
export ROS_LOCALHOST_ONLY=1
```

別ターミナルが既定ドメイン0のままだと、GNSSトピックは見えない。
確認には `ros2 topic list --no-daemon` を使う。

## 実機の受信を記録する

実機を使用するときだけ、共通準備済みのターミナルでGNSS単体を起動する。
PyGPSClientなど、同じ受信機を直接開くアプリは終了しておく。
既にGNSSが起動しているときは二重に起動しない。

```bash
ros2 launch ublox_dgnss gnss_rtk.launch.py frame_id:=gnss_antenna_link
```

CIT局の認証ファイルやネット接続の条件は [RTK資料](rtk_tsudanuma.md) を参照。
受信機に保存済みの衛星マスクはこの手順では変更しない。

別ターミナルで共通準備後、次を実行する。

```bash
ros2 bag record --storage sqlite3 \
  --output "data/gnss_rtk_walk_$(date +%Y%m%d_%H%M%S)" \
  --regex '^/(gnss/.*|ubx_.*|ntrip_client/rtcm)$'
```

`Recording...` が出たら開始。終了は記録ターミナルで **Ctrl+C**。
終了を待ち、`metadata.yaml` が生成されたことを確認する。
記録停止はGNSS・NTRIPの停止とは別である。

記録対象は位置・速度・品質、受信機のUBX出力、NTRIP補正データ。
受信機が配信していないUBXトピックは0件でも正常で、購読できたことだけでは記録成功としない。
`/parameter_events` は対象外。認証情報を記録ファイルやコマンドへ書かない。

保存結果は対象パスを明示して確認する。

```bash
ros2 bag info data/gnss_rtk_walk_20261201_211216
```

実施した屋外歩行の記録はワークスペース直下の
`data/gnss_rtk_walk_20261201_211216/`。
再生開始から終了まで約482.264秒、総44,477件、`/gnss/fix` は1,974件。
絶対位置の正解データは付いていない。

## 保存したrosbagを再生する

受信機ドライバとNTRIPクライアントを終了した状態で、共通準備済みのターミナルから実行する。

```bash
ros2 bag play data/gnss_rtk_walk_20261201_211216 --rate 1.0 --clock
```

通常速度で1回再生し、約8分2秒で終了する。途中終了は **Ctrl+C**。
先頭から見直すときは、同じコマンドをもう一度実行する。
実際のターミナルで起動した場合はSpaceで一時停止・再開できる。
再生しても元のbagは変更されない。

この表示は「記録した実機データの再生」であり、現在の受信状態やシミュレーションではない。
画面の `RECEIVING` や `RTK FIXED` も記録当時の状態。

## Lichtblickへ表示する

### 1. ブリッジを起動

別ターミナルで共通準備を行い、次を実行する。

```bash
bridge_prefix="$HOME/.local/share/lichtblick/ros_bridge/root/opt/ros/humble"
export AMENT_PREFIX_PATH="$bridge_prefix:$AMENT_PREFIX_PATH"
export LD_LIBRARY_PATH="$bridge_prefix/lib:$LD_LIBRARY_PATH"

ros2 launch foxglove_bridge foxglove_bridge_launch.xml \
  address:=127.0.0.1 port:=8765 num_threads:=2 \
  use_sim_time:=true sysinfo:=false \
  capabilities:='[connectionGraph]' \
  topic_whitelist:='["^/gnss/.*$", "^/ubx_nav_status$", "^/ubx_rxm_rtcm$"]'
```

上記は `--clock` を使う再生用。実機表示では **`use_sim_time:=false`** にする。
同じポートでブリッジを二重起動しない。表示に使うトピックだけを公開する。

### 2. アプリを開く

再生トピックが出始めてから開くと、初回の購読が安定した。

```bash
~/.local/bin/lichtblick --defaultLayout='GNSS outdoor test' \
  'lichtblick://open?ds=foxglove-websocket&ds.url=ws://127.0.0.1:8765/'
```

既存アプリで接続を選ぶ場合は、Foxglove WebSocketのURLを
`ws://127.0.0.1:8765/` にする。Lichtblick自体にROSのsourceは不要。
レイアウトが無ければ左サイドバーの **Layouts → Import from file…** から
[レイアウトJSON](layouts/gnss_outdoor_test.json) を読み込む。
インポートされた名前が異なる場合は、アプリでそのレイアウトを選択する。

| パネル | 使用データ |
| --- | --- |
| Map | `/gnss/fix`：位置と共分散。Follow topicも同じトピック |
| Receiver input | `/gnss/status.receiving` |
| GNSS solution | `/gnss/status.solution` |
| Raw Messages | `/gnss/status`：有効性・観測時刻・共分散 |
| Raw Messages | `/ubx_rxm_rtcm`：受信機側の補正受信・使用状態 |

背景はOpenStreetMap。初期中心は津田沼キャンパス近傍で、有効な位置を受けると追従する。
初期中心の座標は現在位置を示さない。地図の拡大縮小は左上の + / − やホイールで行う。

### 表示されないとき

- 生メッセージは更新されるのにMapの点が出ない、Indicatorが `WAITING` のままの場合、
  ソース接続後にパネルの購読が揃っていないことがあった。
  トピックが存在する状態で 画面の再読み込み（通常 **Ctrl+R**）を行い、必要なら再生し直す。
  2026-12-02には画面の再読み込みでMap・Indicatorの両方が復帰した。
- `/gnss/fix` は有効な位置だけが配信される。NO FIX中に点が増えないのは出力契約どおり。
- `/gnss/status` の共分散に数値が残っていても、`position_valid=false` なら有効位置として使わない。
- 再生終了・切断後も最後の表示が残る場合がある。表示ラベルだけで現在も受信中とは判断せず、
  メッセージ時刻の進行と再生プロセスを確認する。
- 地図の点や受信機の共分散は絶対精度の検証ではない。共分散と実際のばらつきも区別する。

## 終了

1. 再生または記録のターミナルでCtrl+Cし、終了を待つ。
2. ブリッジのターミナルでCtrl+C。
3. Lichtblickのウィンドウを閉じる。
4. 実機表示の場合だけ、GNSS起動ターミナルでもCtrl+CしてNTRIP・受信機ドライバを止める。

保存したbagとレイアウトは削除しない。
受信機ドライバには終了時にメモリエラーが出る既知の未解決事象がある。
詳細と保存ログは [確認記録](validation/gnss_walk_lichtblick_20261202.md) を参照する。
