# CLAUDE.md

## 概要

Seeeduino XIAO BLE (nRF52840) ベースの左右分離型 ZMK キーボード `roBa` のファームウェア設定 (`sunagawasei/zmk-config-roBa`)。

- **右手 (`roBa_R`)**: セントラル (親機)。PMW3610 トラックボール搭載、ZMK Studio 対応 (`studio-rpc-usb-uart` snippet あり)。
- **左手 (`roBa_L`)**: ペリフェラル (子機)。ロータリーエンコーダー搭載。

## ビルド・デプロイ

CI は持たない。Apple `container` + `zmkfirmware/zmk-build-arm` と dotfiles の `scripts/cmd/zmk-build` を使ってローカルでビルドする (デプロイ手順は `.claude/skills/zmk-deploy/SKILL.md` を参照)。

```bash
cd ~/.config/scripts && go build -o ~/.local/bin/zmk-build ./cmd/zmk-build   # 初回のみ
zmk-build              # roBa_R / roBa_L / settings_reset を firmware/ へ出力
zmk-build R            # 右手のみ (左手は zmk-build L)
zmk-build flash R      # bootloader モード (リセット 2 回押し) のキーボードへ書き込み
```

- **ターゲット**: `roBa_R` / `roBa_L` / `settings_reset` (BLE ペアリングリセット用)。定義元は `zmk-build` の `targets`。
- **書き込み時の挙動**: 書き込み先ボリュームは `XIAO-SENSE` (または `NO NAME`)。UF2 コピー直後に即再起動するため、`could not copy extended attributes` が出ても正常。
- **キャッシュと初回コスト**: 初回はイメージ取得 (約 630MB) と `west update` に数分かかる。west 作業ディレクトリ `~/.cache/zmk-roBa` は次回以降再利用される。
- **既知の罠 (`index.lock: File exists`)**: 前回の中断コンテナが残っているときに起きる。`container ls` で残存コンテナを `container stop` してから、`~/.cache/zmk-roBa` 配下の `.git/index.lock` を削除する。
- **生成物**: `firmware/` は `.gitignore` 対象でコミットしない。キーマップ図 (`keymap-drawer/`) は自動生成されないため、更新時は手元で `keymap-drawer` を実行する。

## 編集先の対応

| 変更内容 | 対象ファイル |
|---|---|
| キーマップ・コンボ・マクロ | `config/roBa.keymap` |
| トラックボール感度・動作 | `boards/shields/roBa/roBa_R.conf` (`CONFIG_PMW3610_*`) |
| 物理配線・マトリクス | `boards/shields/roBa/roBa.dtsi` (`kscan0` / `default_transform`) |
| 外部モジュール (ZMK / ドライバ) | `config/west.yml` |

## キーマップとハードウェアの要点

### レイヤー構成

| # | 名前 | 役割 |
|---|---|---|
| 0 | `default_layer` | QWERTY 配列 |
| 1 | `FUNCTION` | ファンクションキー・スクリーンショット |
| 2 | `NUM` | 数字・記号 |
| 3 | `ARROW` | カーソル移動・Home/End |
| 4 | `MOUSE` | マウスボタン (`automouse-layer` で自動遷移) |
| 5 | `SCROLL` | トラックボールスクロールモード |
| 6 | `layer_6` | Bluetooth 設定 (`BT_SEL 0-4` / `BT_CLR`)・ブートローダー |

### 構造上の注意

- `combo` の `key-positions` は、keymap の全キーを左から右・上から下へ 0 始まりで振った連番。
- `lt_to_layer_0` はホールドで指定レイヤーへ `mo`、タップで layer 0 に戻るカスタムホールドタップ。
- `automouse-layer` はトラックボール移動検知時に自動で layer 4 (`MOUSE`) へ遷移し、タイムアウト後に default へ戻る。
- `scroll-layers` は layer 5 (`SCROLL`) でトラックボールをスクロール入力として扱う。
- `mt` グローバル設定は `tap-preferred`・tapping-term `200ms` (`config/roBa.keymap` 先頭)。

### PMW3610 トラックボール (右手側)

- 主要調整パラメータ (実値は `boards/shields/roBa/roBa_R.conf`):
  - `CONFIG_PMW3610_CPI`: 通常時のカーソル感度
  - `CONFIG_PMW3610_AUTOMOUSE_TIMEOUT_MS`: 移動検知後に MOUSE レイヤーを維持する時間 (ms)
  - `CONFIG_PMW3610_MOVEMENT_THRESHOLD`: `automouse-layer` 遷移に必要な最小移動量
  - `CONFIG_PMW3610_SCROLL_TICK`: スクロール 1 ステップあたりの移動量
- SPI ピン配線 (nRF52840): `SCK=P0.5`、`MOSI/MISO=P0.4` (半二重共用)、`CS=P0.9`、`IRQ=P0.2`。
