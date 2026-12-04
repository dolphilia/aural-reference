# 聴力検査の種類と検査結果の読み方

成人の聴覚を調べる検査を、純音の聞き取り、語音の理解、外耳・中耳・内耳・聴覚路の評価に分けて整理する。音楽制作では、臨床で得た検査結果を背景情報として使い、制作時の音量での左右ラウドネス差や中央定位は [心理音響測定](psychoacoustic-hearing-measurements.md) で別に求める。

## 検査の全体像

| 検査 | 主に測るもの | 結果と用途 |
| --- | --- | --- |
| 問診・耳鏡検査 | 聞こえ方の経過、騒音曝露、耳の症状、外耳道や鼓膜の状態 | 測定条件の選択や他の検査結果の解釈に使う。耳垢や外耳道の状態は測定にも影響する。[ASHA 成人の聴覚評価](https://www.asha.org/practice-portal/clinical-topics/hearing-loss/) |
| 純音聴力検査・気導 | イヤホン／ヘッドホンで提示した周波数別の検出閾値 | 左右別の `dB HL`。外耳から聴覚路までを経た反応で、オージオグラムの基礎になる。[日本聴覚医学会の純音測定法](https://www.jstage.jst.go.jp/article/audiology1968/51/3/51_3_241/_article/-char/ja/)、[ASHAの純音手順](https://www.asha.org/policy/gl2005-00014/) |
| 純音聴力検査・骨導 | 骨導振動子で刺激した際の周波数別の検出閾値 | 原則として同じ耳の気導と比較する。耳を特定するには適切なマスキング条件が重要。[ASHAの純音手順](https://www.asha.org/policy/gl2005-00014/) |
| 音場聴力検査 | 校正したスピーカーからの信号への閾値反応 | 補聴器装用時などの評価に使う。両耳が使える条件では、耳別の結果と区別して保存する。[ISO 8253-2](https://www.iso.org/standard/51997.html)、[日本聴覚医学会の補聴器適合検査](https://audiology-japan.jp/hochouki-tekigou-kensa/shishin/) |
| 語音聴力検査 | 単語・単音節・数字・文の検出や識別 | 語音聴取閾値、提示レベルごとの正答率、雑音下の必要SNRなど。語表、言語、提示・採点方法を記録する。[ISO 8253-3](https://www.iso.org/standard/74049.html)、[日本聴覚医学会 67-S語表](https://audiology-japan.jp/c/c-%E2%85%B5-4/) |
| ティンパノメトリー・音響反射 | 外耳道圧を変えたときの中耳の音響特性と、音刺激に対する反射 | ピーク圧、アドミタンス、外耳道容積の推定、反射の有無や閾値など。中耳の状態と反射経路の評価に使う。[BSAの検査指針](https://www.thebsa.org.uk/wp-content/uploads/2026/11/BSA-Recommended-Procedure-Tympanometry-and-ART-Nov-2026-minor-revision.pdf) |
| 耳音響放射（OAE） | 耳道内のプローブで測る蝸牛由来の微弱な音 | 一過性誘発耳音響放射（TEOAE）や歪成分耳音響放射（DPOAE）を測る。主に外有毛細胞機能の指標で、外耳・中耳の伝達やプローブの条件にも左右される。[BSAのOAE指針](https://www.thebsa.org.uk/wp-content/uploads/2025/06/Practice-Guidance-Clinical-Application-of-Otoacoustic-Emissions-June-2025.pdf)、[DPOAEの臨床比較研究](https://pubmed.ncbi.nlm.nih.gov/9416447/) |
| 聴性脳幹反応（ABR）・聴性定常反応（ASSR） | 音刺激に対する電気生理学的反応 | ABRでは波形・潜時や反応が得られる刺激レベル、ASSRでは変調に同期する反応から周波数別閾値を推定できる。結果には刺激、推定法、使用単位を伴わせる。[ASHA 成人の聴覚評価](https://www.asha.org/practice-portal/clinical-topics/hearing-loss/)、[ASHA 小児の聴覚評価](https://www.asha.org/practice-portal/clinical-topics/hearing-loss-in-children/) |

検査の目的は、所定条件で要精査を拾う**スクリーニング**、周波数ごとの閾値や原因を調べる**診断・精査**、同一手順で変化を見る**経過観察**で異なる。新生児では自動ABRやOAE、発達段階に応じた小児の閾値測定では視覚強化聴力検査（VRA）や遊戯聴力検査（CPA）が使われる。ここで扱う制作向けの自己測定は、成人が刺激を聞いて回答できる条件を想定する。[ASHA 成人スクリーニング](https://www.asha.org/practice-portal/professional-issues/adult-hearing-screening/)、[ASHA 小児の聴覚評価](https://www.asha.org/practice-portal/clinical-topics/hearing-loss-in-children/)、[CDC 新生児スクリーニング](https://www.cdc.gov/hearing-loss-children-guide/parents-guide/newborn-hearing-screening.html)

## 純音聴力検査の設計

- **周波数と提示方法。** ASHAの手動気導検査例は250、500、1000、2000、3000、4000、6000、8000 Hzを基本とし、条件により125 Hzも加える。骨導は別の周波数範囲と振動子を使う。9〜16 kHz程度の拡張高周波（EHF）は、対応トランスデューサーと別途の基準を使う。[ASHAの測定手順](https://www.asha.org/policy/gl2005-00014/)、[ISO 389-5](https://www.iso.org/standard/40535.html)
- **反応から閾値を決める。** 手動法の例では、反応があれば10 dB下げ、反応がなければ5 dB上げる上昇系列を反復する。ASHAは上昇系列の少なくとも半数で反応が得られた最も低いレベルを採用し、同レベルで3回中2回の反応を最低限の例としている。1000 Hzの再測定など、手順内の確認もある。これは校正された検査系での手順で、制作向けの左右二択法には別の判定基準を用いる。[日本聴覚医学会の測定法](https://www.jstage.jst.go.jp/article/audiology1968/51/3/51_3_241/_article/-char/ja/)、[ASHAの測定手順](https://www.asha.org/policy/gl2005-00014/)、[ISO 8253-1](https://www.iso.org/standard/43601.html)
- **交叉聴取を制御する。** 一方の耳に提示した音に反対耳が反応することがある。検査対象の耳を特定するために、必要に応じて非検査耳へマスキング雑音を提示する。マスキング要否と有効レベルは気導／骨導、トランスデューサー、左右の閾値などで異なる。マスキングの有無が違う値は区別して取り込む。[ASHAの測定手順](https://www.asha.org/policy/gl2005-00014/)、[BSAのマスキングを含む純音検査手順](https://www.thebsa.org.uk/wp-content/uploads/2024/01/Recommended-Procedure-Pure-Tone-Audiometry-2018.pdf)
- **気骨導差（ABG）。** 同じ耳と周波数での `気導閾値 − 骨導閾値`。気導が骨導より悪い場合は外耳・中耳の伝音成分を検討する材料になる。骨導閾値の上昇は感音成分の評価に使い、両者と耳鏡・中耳検査などを組み合わせて伝音性、感音性、混合性を鑑別する。[ASHA 成人の聴覚評価](https://www.asha.org/practice-portal/clinical-topics/hearing-loss/)

### オージオグラムの取り込み

- 横軸は周波数（Hz、対数配置）、縦軸は聴力レベル（dB HL、下に行くほど閾値が高い）。非マスキング気導の代表記号は右 `O`、左 `X`。骨導・マスキング・無反応は別記号で、無反応は矢印で表示される。記号や色は凡例と照合し、原票を参照できるようにする。[ASHA Audiometric Symbols](https://www.asha.org/policy/gl1990-00006/)
- 測定結果は、検査日、耳、周波数、気導／骨導／音場、閾値、単位、マスキング状態を保持する。無反応時はその周波数での提示上限と無反応フラグを保存する。未測定は欠測として区別する。`0 dB HL` や負の値も測定値として扱う。[ASHAの測定手順](https://www.asha.org/policy/gl2005-00014/)
- 純音平均（PTA）は、採用した周波数、耳、計算式を明示して保存する。例えば500、1000、2000、4000 Hzの算術平均を使う場合も、元の左右別・周波数別データを残す。年齢別統計は集団比較の参照として独立して扱う。[ISO 7029:2017](https://www.iso.org/standard/42916.html)、[2024年修正票](https://www.iso.org/standard/86637.html)
- 拡張高周波の研究では雑音下音声との関連が報告され、職業音楽家の研究では音曝露と閾値の関係が調べられている。制作向けには、経験年数や曝露などの背景を記録し、帯域を追加する価値を検討する資料になる。個人の補正量は別の聴取課題で評価する。[Motlagh Zadehほか（2019）](https://pmc.ncbi.nlm.nih.gov/articles/PMC6876232/)、[Schmidtほか（2014）](https://pubmed.ncbi.nlm.nih.gov/24603543/)

## 語音、閾値より上の検査、複数検査の突き合わせ

- **語音検出閾値（SDT）と語音聴取閾値（SRT）。** SDTは語音の存在を検出できるレベル、SRTは規定の語を約50%認識できるレベルを求める。静寂下のSRTは純音検査との突き合わせにも使う。結果を取り込む際は課題名とレベル単位を明記する。[ASHA Determining Threshold Level for Speech](https://www.asha.org/policy/gl1988-00008/)
- **語音明瞭度・単語認識。** 指定レベルで提示した語音の正答率。レベルを変えて測れば、観測した範囲での最高明瞭度とその提示レベルも得られる。語表の種類、項目数、録音、採点単位を保存し、例えば日本語の57-Sと67-Sは識別して扱う。[日本聴覚医学会 67-S語表](https://audiology-japan.jp/c/c-%E2%85%B5-4/)、[日本語語表の比較研究](https://www.jstage.jst.go.jp/article/audiology/63/5/63_314/_article/-char/ja)
- **雑音下語音。** 所定の正答率に達するための `dB SNR` や、規定の対照値に対するSNR損失などを求める。音声と雑音の内容・空間配置・採点法によって意味が変わるため、静寂下SRTや異なる方式の結果とは別に扱う。[ISO 8253-3](https://www.iso.org/standard/74049.html)、[QuickSINの開発研究](https://pubmed.ncbi.nlm.nih.gov/15532670/)
- **快適・不快レベル、蝸牛死領域の評価。** 臨床には快適に聞けるレベルや不快閾値（UCL／LDL）などの測定、マスキング雑音下の閾値で蝸牛死領域を調べるTEN(HL)などがある。測定の目的は刺激と判定法ごとに異なり、自己実験では快適域の比較から始める。[ASHA 成人の聴覚評価](https://www.asha.org/practice-portal/clinical-topics/hearing-loss/)、[TEN(HL)開発研究](https://pubmed.ncbi.nlm.nih.gov/15599194/)
- **解釈は組み合わせで行う。** 純音、語音、中耳検査、OAE、ABRは互いに異なる情報を提供する。制作プロジェクトでは測定値と聴取条件を記録し、原因の鑑別や急な聴力変化の評価は耳鼻咽喉科の検査に委ねる。[日本耳鼻咽喉科頭頸部外科学会の突発性難聴解説](https://owned.jibika.or.jp/suddendeafness)、[NIDCD Sudden Deafness](https://www.nidcd.nih.gov/health/sudden-deafness)
