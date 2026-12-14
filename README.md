# Soccer_Score_Progression_Analysis

　サッカーの試合中のスコアの推移を確率モデルで表し、*Dixon&Robinson* (1998)モデルの改善を目指す修士研究のリポジトリ。

## 研究の目的
　*Dixon&Robinson* (1998)モデルは、試合中のスコアの遷移に二変量の出生過程を仮定し、
0-0、1-0のようなスコア状況ごとに得点のハザードを変化させることで、得点の推移を表現している。

　本研究の目的は、このモデルの改善である。
StatsBombのイベントデータを用いて得点間の待ち時間を経験的に分析し、スコア状況の区分以外にハザードに影響する特徴を抽出する。
抽出した特徴をモデルに組み込み、元のモデルとAIC・BICや、尤度比検定、その他モデルの適合度を定量的に判断できるような手法を用いて比較する。

## 研究の流れ
1. **Empirical_Analysis**：我々が定性的に作成して得点の起こりやすさに影響を与える要因と得点数、得点までの待ち時間との関連を経験えきな分析によって明らかにする。
2. **Models**：見つけた特徴をハザードに組み込んだモデルや新しい形の確立過程モデルを作り、*Dixon&Robinson* (1998)モデルと比較する。

## リポジトリ構成
```
Soccer_Score_Progression_Analysis/
├── README.md
├── DATAAVAILABILITY.md       # 使用データ（StatsBomb Open Data）について
├── Empirical_Analysis/       # 得点間の待ち時間の経験的分析
│   ├── Skill_Gap/            # 実力差による違い
│   ├── Match_Status/         # 試合状況（スコア・直近の得点者）による違い
│   ├── Time_Zone/            # 時間帯による違い
│   └── League_Progress/      # リーグの進捗率（シーズンの序盤・中盤・終盤）による違い
└── Models/                   # 確率モデルの実装と推定
```

## Empirical_Analysis
　得点間の待ち時間に影響を与える要因を、**実力差**・**試合状況**・**時間帯**・**リーグの進捗**の4つに分けて分析する。
詳細は [Empirical_Analysis/README.md](Empirical_Analysis/README.md) を参照。

- **Skill_Gap（実力差）**：両チームの実力差によって、次の得点までの待ち時間がどう変わるかを分析する。
- **Match_Status（試合状況）**：スコア差や直前に得点したチーム、レッドカードの有無など、試合状況によって次の得点までの待ち時間がどう変わるかを分析する。
- **Time_Zone（時間帯）**：試合の時間帯によって得点の起こりやすさがどう変わるかを分析する。
- **League_Progress（リーグの進捗）**：シーズンの進み具合（進捗率）によって、得点の起こりやすさがどう変わるかを分析する。

## Models
　**Empirical_Analysis** で抽出した特徴をハザードに組み込み、*Dixon&Robinson* (1998)モデルと比較する。
詳細は [Models/README.md](Models/README.md) を参照。

## 主な結果（途中経過）
　現時点で分かっていることをまとめる。研究は進行中のため、今後変わる可能性がある。

### Empirical_Analysis

#### 1. 最終勝点の差によって、次の得点までの待ち時間が違う
　実力差を、シーズン終了時の1試合あたり勝ち点の差（自チーム − 相手チーム、*gap*）で表し、7つの区分に分けた。
区分ごとに、自チームが次に得点するまでの待ち時間をKaplan-Meier曲線で比べた（相手の得点と試合終了は打ち切りとして扱う）。

- 自チームの勝ち点が相手より多い区分ほど、生存確率（まだ次の得点が起きていない割合）の下がり方が速い。
- 生存確率が0.5を下回るまでの時間（生存時間中央値）は、*gap* が最も大きい区分で約24分、最も小さい区分では100分までに0.5を下回らなかった。
- 7区分をまとめたログランク検定では、区分間に差があった（χ² = 1420.6、自由度6、p < 0.005）。
- 2区分ずつの検定（21通り、Bonferroni補正）では、18通りでp < 0.01、1通りでp < 0.05だった。有意でなかったのは、中央付近の隣り合う区分の2通り（−0.11〜0.11と0.11〜0.39、−0.11〜0.11と−0.39〜−0.11）である。
- *gap* はシーズン終了後に決まる値なので、試合前に分かる実力の指標ではない。

| *gap*（1試合あたり勝ち点の差） | 観測数 | 生存時間中央値（分） |
|---|---|---|
| −2.63〜−0.82 | 3026 | 100分までに0.5を下回らず |
| −0.82〜−0.39 | 2685 | 68.5 |
| −0.39〜−0.11 | 2527 | 55.9 |
| −0.11〜0.11 | 2501 | 51.4 |
| 0.11〜0.39 | 2472 | 45.6 |
| 0.39〜0.82 | 2621 | 34.6 |
| 0.82〜2.63 | 3018 | 24.3 |

![最終勝点の差の区分別Kaplan-Meier曲線](Empirical_Analysis/Skill_Gap/figures/survival_final_point_gap_km_curves_overlay.png)

#### 2. 状態によって、次の得点までの待ち時間の分布が違う
　「リード・同点・ビハインド」×「直前に得点したのは自チームか相手か」の7区分で、次の得点までの待ち時間をKaplan-Meier曲線で比べた。
区分ごとに曲線の形が違い、スコア差だけでなく直前の得点の状況もハザードに関係しそうなことが分かる。
この結果をもとに、*Dixon&Robinson* (1998)モデルのスコア状況の区分を7区分に置き換えた「直近得点者モデル」を作った。

![直近の得点状況・リード状況別のKaplan-Meier曲線](Empirical_Analysis/Match_Status/figures/survival_recent_score_km_curves_overlay.png)

#### 3. シーズンの序盤と最終盤で、得点数が少し違う
　シーズンの進み具合（進捗率 = そのチームの何試合目か ÷ 全試合数）を、チーム試合数がほぼ同じになるように6つに分け、区分ごとの1チーム1試合あたりの得点数を比べた。
序盤（0〜18%）は1.334で、ほかの区分（1.40〜1.47）より低い。

![進捗率の区分別の1チーム1試合あたり得点](Empirical_Analysis/League_Progress/figures/scores_by_progress.png)

　序盤と終盤が中盤と違うかを、**条件付き二項検定**（片側）で調べた。各チーム試合の得点数が互いに独立なポアソン分布に従うとし、2つの群の得点数の合計を固定すると、一方の得点数が二項分布に従うことを使う。
中盤は、区分2〜5をまとめたもの（1チーム1試合あたり1.419）とした。

| 比較 | 対立仮説 | 1チーム1試合あたり得点 | p値 |
|---|---|---|---|
| 区分1（0〜18%）と区分2〜5 | 区分1のほうが少ない | 1.334 と 1.419 | 0.0350（5%で有意） |
| 区分6（85〜100%）と区分2〜5 | 区分6のほうが多い | 1.471 と 1.419 | 0.1358（有意でない） |
| 最終盤（残り1〜5試合）と区分2〜5 | 最終盤のほうが多い | 1.496 と 1.413 | 0.0383（5%で有意） |

- 序盤は中盤より得点が少なく、最終盤（残り1〜5試合）はやや多いという結果になった。
- 最終盤との比較では、区分2〜5から最終盤にあたる試合を除いている。区分6（進捗率85〜100%）との比較では有意差は出なかった。
- 3つの検定に、多重性の補正はしていない。


#### 4. リーグごとにシーズン進捗度毎の得点数をみると、異なる結果に

　イングランドの4リーグ（E0〜E3、2021/22〜2024/25の4シーズン）について、各チームの何試合目かごとに、1チーム1試合あたりの得点数を比べた。
データは [Football-Data.co.uk](https://football-data.co.uk/) のものを使い、StatsBombのデータとは分けて集計した。

![イングランド4リーグの何試合目かごとの1チーム1試合あたり得点](Empirical_Analysis/League_Progress/figures/tendency_england_2122_all.png)

- 得点数は試合ごとに上下が大きく、シーズンを通して一様に増えていく形には見えない。ただし、E2・E3のように最終盤で高くなっているリーグもある。

**考察（仮説、未検証）**：シーズン終盤に得点数が増えたのは見かけ上の効果で、実際には、各チームのリーグ順位に応じた行動の変化（昇格争いや残留争いなど）が、得点数を上下させていたのではないかと考えられる。
今後は、試合前の時点の順位や勝ち点の状況で分けて、得点数を比べる必要がある。

### Models

#### 

## データ
　[StatsBomb Open Data](https://github.com/statsbomb/open-data) の以下の大会・シーズンを使用している。
データ本体はリポジトリに含めていない。詳細とクレジットは [DATAAVAILABILITY.md](DATAAVAILABILITY.md) を参照。

- 男子：Premier League、La Liga、Serie A、Ligue 1（いずれも2015/16）、Indian Super League 2021/22
- 女子：FA Women's Super League（2018/19、2019/20、2020/21、2023/24）、Liga F 2023/24、Frauen-Bundesliga 2023/24

## 参考文献
- Maher, M. J. (1982). Modelling association football scores. *Statistica Neerlandica*, 36(3), 109–118.
- Dixon, M. J. and Coles, S. G. (1997). Modelling association football scores and inefficiencies in the football betting market. *Journal of the Royal Statistical Society: Series C (Applied Statistics)*, 46(2), 265–280.
- Dixon, M. J. and Robinson, M. E. (1998). A birth process model for association football matches. *Journal of the Royal Statistical Society: Series D (The Statistician)*, 47(3), 523–538.
- Rue, H. and Salvesen, Ø. (2000). Prediction and retrospective analysis of soccer matches in a league. *Journal of the Royal Statistical Society: Series D (The Statistician)*, 49(3), 399–418.
- Karlis, D. and Ntzoufras, I. (2005). Bivariate Poisson and diagonal inflated bivariate Poisson regression models in R. *Journal of Statistical Software*, 14(10), 1–36.
- Volf, P. (2009). A random point process model for the score in sport matches. *IMA Journal of Management Mathematics*, 20, 121–131.
- Pollock, J. (2015). *Statistical modelling and Bayesian inference for match outcomes and team behaviour in association football.* PhD thesis, Heriot-Watt University.
- Boshnakov, G., Kharrat, T. and McHale, I. G. (2017). A bivariate Weibull count model for forecasting association football scores. *International Journal of Forecasting*, 33(2), 458–466.
- Zou, Q., Li, Q., Guo, H. and Shi, J. (2018). A discrete-time and finite-state Markov chain model for association football matches. *Communications in Statistics - Simulation and Computation*, 47, 2476–2485.
- Zou, Q., Song, K. and Shi, J. (2020). A Bayesian in-play prediction model for association football outcomes. *Applied Sciences*, 10(8), 2904.
- Michels, R., Ötting, M. and Karlis, D. (2024). Extending the Dixon and Coles model: an application to women's football data. *Journal of the Royal Statistical Society: Series C (Applied Statistics)*.
