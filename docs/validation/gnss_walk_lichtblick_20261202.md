# GNSS単体の屋外記録とLichtblick再生確認（2026-12-01〜02）

## 記録の範囲

2026-12-01に屋内GNSS単体接続、CIT補正の受信機への到達確認、ユーザーによる屋外歩行記録を行い、
2026-12-02に同じbagをROS 2から再生してLichtblickで表示した。
ロボットのbringup・走行指令は使用していない。再生時にUSB受信機・NTRIPは起動していない。
屋外でRTK Fixedになったことはユーザーから報告された。今回の軽いbag確認では
全期間のFixed率や絶対精度は解析していない。

操作手順の正本は [記録・再生とLichtblick](../gnss_recording_lichtblick.md)。
この文書は当時の条件と観測結果を残すもので、最新ビルドの受け入れ試験結果ではない。

## ソース・バイナリ・環境

- 作業時の `src/ublox_dgnss` HEAD：`4af3d9697e17b6b452554876eaeff04f7fb417c3`。
  作業時のtracked dirty diffは空。今回の追記はドキュメント・レイアウトのみ。
- Ubuntu 22.04.5 LTS、Linux `6.8.0-149-generic`、Python 3.10.12、ROS 2 Humble。
- `ROS_DOMAIN_ID=216`、`ROS_LOCALHOST_ONLY=1`。ブリッジは `127.0.0.1:8765` のみ。
- 受信機：USB `1546:01a9`、u-blox F9P。アンテナ接続・ロボットから分離しての使用はユーザー申告。
  受信機・アンテナ・衛星マスクの採用条件は [受信機設定](../receiver_configuration.md) を参照。
- 既存バイナリを使用。受信機ドライバは通常install、出力変換・メッセージは
  `install/gnss_reset_clean` を優先。初回屋内試験では通常installの古い変換ノードに
  `/gnss/status` が無かったため、Lichtblick確認には2026-11-17の既存成果物を使用した。
  新規ビルドはしておらず、作業時HEADだけでバイナリ由来を保証しない。
- Lichtblick 1.31.0：公式Linux x64 tar配布物をユーザー領域へ展開。
  SHA-256 `5425ec437f10deb863ca233e0fa38b5aaf396dc576234261e8cc94e0c86f2f6b` を
  GitHubリリースのdigestと照合。導入記録は
  `~/.local/share/lichtblick/installation.json`。
- Foxglove Bridge 3.6.3とrosx-introspection 2.3.0はROSのdeb配布物をユーザー領域へ展開。
  システム全体へのインストールやsudoは使用していない。
- ブリッジにローカル限定のCDPポート9223を付けたアプリを使用して画面・レイアウトを確認した。
  これは当日の操作確認用であり、通常の利用手順には不要。

## 入力と軽い保存確認

| 項目 | 値 |
| --- | --- |
| bag | ワークスペース直下 `data/gnss_rtk_walk_20261201_211216/` |
| 形式 | rosbag2 SQLite3 |
| 記録時間（JST） | 2026-12-01 21:12:17.288791〜21:20:19.552540 |
| 期間 | 482.26374958秒 |
| DB容量 | 9,609,216 bytes |
| 総メッセージ | 44,477 |
| `/gnss/fix` | 1,974 |
| `/gnss/fix_velocity` | 1,974 |
| `/gnss/status` | 14,473 |
| `/ntrip_client/rtcm` | 9,877 |
| `/ubx_rxm_rtcm` | 2,693 |
| `/ubx_nav_sat` / `/ubx_nav_sig` | 各482 |

metadata.yamlを先に確認し、SQLiteをread-onlyで開いた。
`SELECT count(*) FROM messages` は44,477件でmetadataと一致、
`PRAGMA quick_check` は `ok`。SQLite確認コマンドの終了コードは0。
ペイロード全件の精度・品質解析は実施していない。
最初の別bag `gnss_rtk_walk_20261201_210918` はネットをテザリングへ切り替える前に
ユーザー指示で停止・削除したため、上表の入力には含まれない。

## 実行と結果

記録には次を使用した（パスは当日の値）。

```bash
ros2 bag record --storage sqlite3 \
  --output data/gnss_rtk_walk_20261201_211216 \
  --regex '^/(gnss/.*|ubx_.*|ntrip_client/rtcm)$'
```

このbagはユーザーのターミナルから実行。終了コードの直接取得はしていない。
確認時には記録プロセスが無く、metadata.yamlが生成済みだった。

再生コマンド：

```bash
ros2 bag play data/gnss_rtk_walk_20261201_211216 --rate 1.0 --clock
```

- 入力はread-onlyで開かれ、レート1で再生した。
- 保存済みの `GNSS outdoor test` レイアウトを開き、Mapの位置と共分散表示、
  `RECEIVING` / `DIFFERENTIAL` 表示とRaw Messagesの時刻更新を確認。
- 初回はRaw Messagesだけ更新され、MapとIndicatorが購読できていなかった。
  トピックが存在する状態で画面を再読み込みすると、`/gnss/fix` の購読が成立し表示が復帰した。
- ブリッジは最初 `use_sim_time=false` で起動した後、
  `ros2 param set /foxglove_bridge use_sim_time true` を実行し成功（終了コード0）。
  手順書は再生用に起動時からtrueを指定する形に整理した。この整理後のコマンドは
  文書確認のためには再実行していない。
- 表示が揃った後に再生を先頭からやり直し、ユーザーの確認完了指示で途中停止した。
  当日の再生全期間の目視完走を主張しない。
- プレイヤー・ブリッジ・GUIはすべて終了コード0で停止。
  PIDと8765/9223の待ち受けが残っていないことも確認した。

## 失敗・未確認条件

- 実機ドライバは一部CFG-VALGETにNAK・10キーの取得タイムアウトを出し、
  partial initializationで継続した。保存済みマスクの現在値をROSパラメータ経由で
  再確認できなかったことは、過去のBBR/Flash保存が未実施という意味ではない。
- 実機ドライバ終了時に `malloc_consolidate(): unaligned fastbin chunk detected`、
  終了コード-6が再発した。プロセスは停止したが原因修正は未実施。
  bagはこのドライバ終了より先に保存済み。
- 屋外の基準座標、歩行ルートの正解、絶対位置誤差、Fixed継続率、長時間安定性、
  通信断復帰、電源再投入後のマスク保持、他PCへの移植は未検証。
- 再生は記録データの表示確認であり、新たなハードウェア検証やシミュレーションではない。
- 自動テスト・ビルド：当日は未実施。今回の文書追加もそれらを再実行しない。

## 保存したログ

以下はワークスペース直下の生成物であり、Gitにbag・認証値・全ログを複製しない。

- `log/gnss_rtk_indoor_20261201/`：屋内45秒観測、RTCM受信、バイナリdigestと来歴。
- `log/lichtblick_gnss_20261201/`：実機receiver/bridge/GUIログ、表示確認、終了記録。
- `log/lichtblick_gnss_replay_20261202/`：bridge/GUI/playbackログ、`provenance.json`、
  `replay.png`。停止時刻は2026-12-02 14:03:11 JST。

原コマンドと終了コードは各provenance.jsonも参照する。
今回の文書整備ではローカルリンク・JSON構造・シェル構文・diffだけを確認し、
受信機、NTRIP、再生、GUIを再起動しない。

文書チェック結果：ローカルリンク36件、bash構文ブロック11件、レイアウト5パネルの
参照対応を確認し、エラー0件・終了コード0。`git diff --check` も終了コード0。
ログと最終dirty diffは `log/gnss_lichtblick_docs_20261202/` に保存。
