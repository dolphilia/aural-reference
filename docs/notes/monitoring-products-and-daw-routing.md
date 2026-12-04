# 先行製品とDAWのモニター経路

2026年12月4日調査。公式マニュアル・開発元の公開資料で確認した機能を記載する。製品の実機動作や定位改善の効果は比較試験で確認する。

## 先行製品

| 製品 | 公式資料で確認した内容 | 比較に使う点 |
| --- | --- | --- |
| HEARS Perfection | 左右それぞれのテスト音に対し、聞こえたかを回答して個人補正を作る。複数プロファイル、補正強度、バイパスに対応。リマインダー有効中は、補正が有効であることを定期的なノイズで知らせる。[公式マニュアル](https://files.plugin-alliance.com/products/hears_perfection/hears_perfection_manual.pdf) | 閾値ベースの補正を比較する第一候補。比較用セッションではリマインダーの状態を記録し、書き出しからの除外はDAWの経路で確保する。 |
| Altitude FullScale／ARIA ONE／ARIA Studio | FullScaleで測定し、ARIA ONEからARIA Studioへ結果を渡す手順を公開。Studioには左右独立モード、左右の差を制限する設定、標準／HQのFIRモードがある。[FullScaleマニュアル](https://altitude.audio/fullscale-hearing-test/manual)、[ARIA Studioマニュアル](https://altitude.audio/aria-studio/manual) | 測定と処理を分ける設計、対応機器別の校正、補正上限とカーブ処理を比較する。参照マニュアルのモード記述はFIRであり、IIRとの切り替えは確認できていない。 |
| EarFix | 左右別のオージオグラムを入力し、Half-Gainや音楽向けラウドネス補正を使うオープンソース実装。リポジトリのライセンス表記はMIT。[ソースとREADME](https://github.com/sneakinhysteria/EarFix) | オージオグラムの取り扱いと補正・ダイナミクス処理の実装を読む。ソースを設計の根拠に使う際は参照したリビジョンを残す。 |
| TrueHear | Logic Pro向けの開発元資料に帯域の可視化、周波数移動による確認、オフラインバウンス時の自動バイパスの記述がある。バイパスの記述はJUCEの `isNonRealtime()` を根拠とする。[開発元マニュアル](https://singularitylabs.music/truehear-manual.html) | 聞き取りづらい成分を可視化するUIと、書き出し経路に関する機能の比較。オフライン・実時間の両方を個別に検証する。 |
| EQer | macOSのアプリ単位の再生音処理。左右別のオージオグラム、11バンドEQ、独立トリム、出力機器別の処理有効化設定を公開。[開発元の機能一覧](https://www.gingerbeardman.com/apps/eqer/) | DAW外で補正する構成を調べる。使用中のオーディオドライバー・出力経路で補正が届くか、出力変更時の挙動もテスト対象にする。 |
| FabFilter Pro-Q 4 | EQバンドごとに左／右を指定でき、1バンドを左右別の2バンドに分割できる。[Stereo options](https://www.fabfilter.com/help/pro-q/using/stereo) | 自作プラグインの前に測定結果を手入力し、左右固定ゲインと帯域別補正を比較する。 |
| SoundID Reference | ヘッドホンの機種別プロファイルと、個体を測定したプロファイルの適用を案内。[ヘッドホン設定](https://support.sonarworks.com/hc/en-us/articles/360020144340-Setting-up-with-SoundID-Reference-on-headphones)、[個体測定プロファイル](https://support.sonarworks.com/hc/en-us/articles/360019782780-Setting-up-with-Individual-Headphone-Calibration) | 機器補正を固定して聴取者側の補正の有無を比較する。両方を使う場合、測定時と再生時の機器補正の有効状態を一致させる。 |
| Apple ヒアリングチェック／Mimi Hearing Test | Appleは対象のAirPods ProとiPhone／iPadでのヒアリングチェックおよび結果の確認方法、Mimiは対応ヘッドホンと検査の取り扱いを案内。[Appleサポート（日本）](https://support.apple.com/ja-jp/120991)、[MimiのFAQ](https://mimi.io/faq/hearing-test-app) | 参考となる閾値データを得る候補。中央定位のPSEと同じデータ項目として扱わない。 |

比較ログには、製品名・版、OS、DAW・プラグイン形式、出力機器、ヘッドホン、機器補正、補正強度、使用した測定・入力データを残す。同じ素材と経路で [中央定位と既知パンの評価](headphone-lateralization-research.md#補正を採用するための評価) を行う。

## DAWでの分岐

```text
マスター処理 → 楽曲のメーター ┬→ 書き出し／納品
                              └→ モニター専用経路
                                   → 個人補正・機器補正
                                   → モニター出力
```

| 経路 | 確認した仕様と試作上の注意 |
| --- | --- |
| REAPER Monitoring FX | 公式ガイド §6.13 によると、ハードウェア出力用のFXでレンダー結果に入らず、プロジェクトファイルにも保存されない。試験時はホスト側の構成と適用プロファイルを別途記録する。[REAPER User Guide](https://dlx.reaper.fm/userguide/html/) |
| Cubase Pro Control Room | Monitorごとの後段インサートを利用できる。書き出し側はExport Audio Mixdownで指定する出力または対象チャンネルを確認する。[Monitor Inserts](https://www.steinberg.help/r/cubase-pro/15.0/en/cubase_nuendo/topics/control_room/control_room_setup_insert_effects_r.html)、[Export Audio Mixdown](https://www.steinberg.help/r/cubase-pro/15.0/en/cubase_nuendo/topics/export_audio_mixdown/export_audio_mixdown_options_r.html) |
| Ardour Monitor Section | セッション単位で有効化でき、通常はMaster Busから受ける。インライン処理とモニター出力があり、ソロ・試聴時は経路が変わりうる。[Ardour Manual](https://manual.ardour.org/ardours-interface/the-monitor-section/) |
| Studio One Listen Bus | PreSonusの資料はStudio One 5とStudioLive Series IIIの構成例を説明している。使用版で通常再生からListen Busに至る接続と、別出力での挙動を確認してから候補にする。[PreSonusの構成例](https://support.presonus.com/hc/en-us/articles/360057684971-StudioLive-Series-III-Setting-up-the-Studio-One-5-Listen-Bus-for-Solo-and-Pre-fader-Listening) |
| ホストのオフライン通知 | `isNonRealtime()` はオフライン処理としてホストが通知する状態を取得する。補助バイパスとして利用し、実時間バウンスやループバック収録を含む経路の独立性は別に確認する。[JUCE AudioProcessor](https://docs.juce.com/master/classjuce_1_1AudioProcessor.html) |

### 書き出しに補正が混入しないことの確認

1. 同一のモノ信号を左右に送ったテストWAVを用意し、モニター経路に片側だけを明確に減衰させるテスト設定を入れる。モニター経路の前後を測り、設定のオン・オフで出力に差が出ることを確認する。
2. ディザやランダムに変動する処理を無効にしたセッションで、補正オン・オフの両方を書き出す。オフラインと実時間が選べる場合はそれぞれ行い、サンプル位置をそろえてPCMを差分比較する。対象の書き出し条件で補正による差分が残らないことを受入条件とする。
3. ステム、トラックのバウンス、外部レコーダーやインターフェースのループバックを使う場合は、それぞれ実際に選ぶ信号源で試験する。ループバックの取り出し位置によってはモニター補正後の信号を収録する。
4. 製品名、DAWの版、プラグイン形式、選択したバス、書き出しモード、サンプルレートを記録する。プロジェクト再読込や機器切替後は、モニター経路と補正プロファイルが意図どおり復元されるかを確認する。
