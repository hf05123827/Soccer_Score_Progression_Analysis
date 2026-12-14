# Data Availability

本プロジェクトでは、**StatsBomb**が提供するイベントデータ
（[StatsBomb Open Data](https://github.com/statsbomb/open-data)）を使用しています。
本データは研究・分析目的のStatsBomb Open Dataを非商業目的で使用しています。

- **データソース:** StatsBomb (https://statsbomb.com)
- **対象大会・シーズン:**
  - Premier League 2015/16
  - Serie A 2015/16
  - Ligue 1 2015/16
  - Liga F 2023/24
  - La Liga 2015/16
  - Indian Super League 2021/22
  - Frauen-Bundesliga 2023/24
  - FA Women's Super League 2018/19, 2019/20, 2020/21, 2023/24

<a href="https://statsbomb.com"><img src="assets/hudl-statsbomb-logo-default.png" alt="Hudl StatsBomb" width="240"></a>

> Data provided by [StatsBomb](https://statsbomb.com)

## イングランドのリーグデータ

イングランドのリーグの分析には、[Football-Data.co.uk](https://football-data.co.uk/) の試合結果データを使用しています。
データ本体はリポジトリに含めていません。

- **データソース:** Football-Data.co.uk (https://football-data.co.uk/englandm.php)
- **対象大会・シーズン:**
  - Premier League（E0）、Championship（E1）、League One（E2）、League Two（E3）の2021/22〜2024/25
- **加工:** 各チームにとって何試合目かを表す列（`home_match_week`、`away_match_week`）を追加しています

---

# Data Availability (English)

This project uses event data provided by **StatsBomb**
([StatsBomb Open Data](https://github.com/statsbomb/open-data)).
This data is used for research and analysis purposes, on a non-commercial basis.

- **Data source:** StatsBomb (https://statsbomb.com)
- **Competitions / seasons covered:**
  - Premier League 2015/16
  - Serie A 2015/16
  - Ligue 1 2015/16
  - Liga F 2023/24
  - La Liga 2015/16
  - Indian Super League 2021/22
  - Frauen-Bundesliga 2023/24
  - FA Women's Super League 2018/19, 2019/20, 2020/21, 2023/24

<a href="https://statsbomb.com"><img src="assets/hudl-statsbomb-logo-default.png" alt="Hudl StatsBomb" width="240"></a>

> Data provided by [StatsBomb](https://statsbomb.com)

## English league data

The analysis of the English leagues uses match result data from [Football-Data.co.uk](https://football-data.co.uk/).
The data files are not included in this repository.

- **Data source:** Football-Data.co.uk (https://football-data.co.uk/englandm.php)
- **Competitions / seasons covered:**
  - Premier League (E0), Championship (E1), League One (E2), League Two (E3), 2021/22 to 2024/25
- **Processing:** Columns giving each team's match number in the season (`home_match_week`, `away_match_week`) have been added
