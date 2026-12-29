# Chilean Primera División Analysis (2018–2026)

## Project Overview

This project analyzes nine seasons of the Chilean Primera División, from 2018 through 2026, to examine club performance, league standings, and individual player contributions.

Using football statistics from FBref, the analysis explores championship results, cumulative club performance, seasonal standings, top goal scorers, and leading assist providers.

The project follows the Google Data Analytics case study framework, applying data preparation, cleaning, analysis, and visualization techniques to identify meaningful trends and findings.

## Business Task

Analyze the Chilean Primera División across nine seasons (2018–2026) to identify club performance trends and outstanding player contributions.

The analysis compares individual seasons and the overall study period, focusing on league championships, wins, points, goals scored, and leading goal scorers and assist providers.

## Business Questions

This analysis addresses the following business questions:

1. Which clubs won the most championships between 2018 and 2026?
2. Which clubs accumulated the most wins and points across the nine seasons?
3. Which clubs scored the most goals during the study period?
4. How did club performance and league standings change from season to season?
5. Who were the top goal scorers in each season?
6. Which players scored the most goals and provided the most assists across the nine seasons?

## Stakeholder

The primary stakeholder for this analysis is the Asociación Nacional de Fútbol Profesional (ANFP), the governing organization responsible for professional football in Chile.

## Data Sources

The data for this project was obtained from FBref – Liga de Primera Seasons, which provides historical statistics and league information for the Chilean Primera División.

The analysis covers nine seasons, from 2018 through 2026, using two main datasets collected for each season:

- **Player Standard Stats:** Individual player performance statistics, including appearances, goals, and assists.
- **League Standings:** Club standings and performance statistics, including matches played, wins, points, and goals scored and conceded.

The datasets were exported from FBref for analysis. Raw and processed CSV files were retained locally and are not included in the public project repository.

## Methodology

The analysis followed the Google Data Analytics case study framework:

1. **Ask:** Defined the business task, questions, and stakeholder.
2. **Prepare:** Collected the seasonal datasets and examined their structure and completeness.
3. **Process:** Cleaned and organized the datasets, then combined the nine seasons into consolidated datasets.
4. **Analyze:** Examined club performance, championship results, seasonal standings, and individual player contributions.
5. **Share:** Communicated the findings through summaries and visualizations.
6. **Act:** Developed recommendations based on the analysis.

## Data Preparation and Cleaning

Before conducting the analysis, the player statistics and league standings datasets for all nine seasons (2018–2026) were inspected, cleaned, and organized. This process helped ensure that the datasets were consistent and suitable for combining and analyzing club and player performance across the study period.

### Player Data

The Player Standard Stats datasets were cleaned using the following steps:

- Removed the unnecessary `Matches` column.
- Renamed the `-9999` column to `FBref_Player_ID` to provide a consistent player identifier.
- Checked for missing values and duplicate records.
- Retained missing demographic information, such as age, birth year, and position, rather than estimating or filling in values.
- Used FBref player IDs to distinguish players with identical names and identify players who represented multiple clubs during the same season.

### League Standings Data

The League Standings datasets were prepared by:

- Removed unnecessary columns: Attendance, Top Team Scorer, Goalkeeper, and Notes.
- Retained the main club performance statistics, including matches played, wins, draws, losses, goals scored, goals conceded, goal difference, points, and points per match.
- Checked for missing values and duplicate records.
- Verified data consistency by checking that wins, draws, and losses added up to matches played, and that goals scored minus goals conceded equaled goal difference.

### Consolidating the Datasets

After cleaning, the datasets from all nine seasons were combined into two consolidated datasets: one containing player statistics and another containing league standings.

The final consolidated datasets contained:

- **Player statistics:** 4,340 records across nine seasons.
- **League standings:** 147 club-season records across nine seasons.

These consolidated datasets provided the foundation for the subsequent analysis.

## Analysis and Findings

This section presents the results of the analysis of the Chilean Primera División across nine seasons (2018–2026). It examines championship results, cumulative club performance, season-by-season standings, and individual player contributions to identify the most successful clubs and players during the study period.

### League Championship Winners

The championship results across the nine seasons show that U. Católica was the most successful club, winning four titles between 2018 and 2026. Colo-Colo followed with three championships, while Huachipato and Coquimbo Unido each won one.

The season champions were:

| Season | Champion |
|---|---|
| 2018 | U. Católica |
| 2019 | U. Católica |
| 2020 | U. Católica |
| 2021 | U. Católica |
| 2022 | Colo-Colo |
| 2023 | Huachipato |
| 2024 | Colo-Colo |
| 2025 | Coquimbo Unido |
| 2026 | Colo-Colo |

These results highlight the sustained success of U. Católica and Colo-Colo, which together accounted for seven of the nine championships.

### Cumulative Club Performance

The cumulative club statistics highlight U. Católica and Colo-Colo as the strongest overall performers across the nine-season study period.

**Total Wins**

U. Católica recorded the most wins with 144, followed by Colo-Colo with 137 and Universidad de Chile with 117. Palestino ranked fourth with 106 wins.

**Total Points**

U. Católica also led in total points with 493, followed by Colo-Colo with 477 and Universidad de Chile with 419. Palestino ranked fourth with 390 points. Huachipato, Audax Italiano, and Unión La Calera tied for fifth with 363 points each.

**Total Goals Scored**

U. Católica led in goals scored with 451, followed by Colo-Colo with 417. Palestino and Universidad de Chile tied for third with 399 goals each, while Audax Italiano ranked fifth with 360.

Overall, U. Católica and Colo-Colo consistently occupied the top two positions across all three cumulative performance measures.

### Club Performance by Season

The season-by-season standings reveal changes in competitive performance throughout the study period.

U. Católica and Colo-Colo demonstrated the greatest consistency, each achieving seven top-five finishes across the nine seasons.

Universidad de Chile and Palestino followed with five top-five finishes each, while Coquimbo Unido achieved four.

Other clubs also had notable individual seasons, including Huachipato, which won the 2023 championship, and Coquimbo Unido, which claimed the 2025 title.

These results show that although a small group of clubs consistently performed well, different teams also achieved significant success throughout the period.

### Individual Player Performance

Individual player statistics highlight the contributions of some of the most influential attacking players across the nine seasons.

**Seasonal Top Goal Scorers**

Fernando Zampedri was the leading goal scorer in seven of the nine seasons. He also shared the top scoring position with Gonzalo Sosa in 2021, when both players scored 23 goals.

Zampedri's highest-scoring season during the study period was 2026, with 30 goals.

**Cumulative Goals**

Fernando Zampedri led the cumulative goals ranking with 143 goals, followed by Cristian Palacios with 68 and Patricio Rubio with 65.

**Cumulative Assists**

Cristián Zavala led the cumulative assists ranking with 33, followed by Jonathan Benítez with 31 and Juan Cornejo with 30.

These findings highlight Zampedri's exceptional scoring consistency and the contributions of other players who played important roles in creating and finishing attacking opportunities.

## Visualizations and Key Takeaways

The following visualizations provide a visual representation of the key findings from the nine-season analysis. They highlight championship results, club performance, seasonal achievements, and individual player contributions.

### Supporting Visualizations

![League Championships by Club](../Visualizations/League%20Championships%20by%20Club.png)

This visualization shows the distribution of league championships across the nine seasons, highlighting U. Católica as the most successful club with four titles, followed by Colo-Colo with three.

![Top 10 Clubs by Total Wins](../Visualizations/Top%2010%20Clubs%20by%20Total%20Wins.png)

This visualization compares the ten clubs with the most wins across the nine seasons, showing U. Católica in first place with 144 wins, followed by Colo-Colo with 137.

![Top-Five Finishes by Club](../Visualizations/Top-Five%20Finishes%20by%20Club.png)

This visualization highlights the clubs with the most top-five finishes between 2018 and 2026, with U. Católica and Colo-Colo leading the ranking with seven appearances each.

![Seasonal Top Goal Scorers](../Visualizations/Seasonal%20Top%20Goal%20Scorers.png)

This visualization compares the leading goal scorer in each season from 2018 to 2026, highlighting Fernando Zampedri's dominance as the top scorer in seven of the nine seasons, including a 30-goal performance in 2026.

![Top 15 Players by Cumulative Goals](../Visualizations/Top%2015%20Players%20by%20Cumulative%20Goals.png)

This visualization ranks the 15 players with the most goals across the nine seasons, with Fernando Zampedri leading the ranking with 143 goals, well ahead of the other players.

![Top 15 Players by Cumulative Assists](../Visualizations/Top%2015%20Players%20by%20Cumulative%20Assists.png)

This visualization ranks the 15 players with the most assists across the nine seasons, with Cristián Zavala leading the ranking with 33 assists, followed by Jonathan Benítez with 31.

### Key Takeaways

The analysis highlights the sustained success of U. Católica and Colo-Colo, which together won seven of the nine championships and consistently ranked among the strongest clubs.

Fernando Zampedri stood out as the leading goalscorer, while Cristián Zavala led the cumulative assists ranking.

Overall, the findings demonstrate both the consistency of leading clubs and the significant individual contributions that shaped the Chilean Primera División between 2018 and 2026.

### Data Limitations

Several considerations should be kept in mind when interpreting the results:

- The number of matches varied between seasons, which may affect comparisons of cumulative club statistics.
- Players who represented multiple clubs during a season were consolidated using their FBref player IDs to avoid treating them as separate individuals.
- Some player demographic information, including age, birth year, and position, contained missing values. These were retained because they did not affect the performance statistics analyzed.
- The analysis relies on the statistics and coverage available through FBref.
- Club names and league formats varied across the study period and should be considered when interpreting historical comparisons.
- Cumulative player statistics reflect only the seasons covered by this analysis (2018–2026), not players' entire careers.

## Recommendations

Based on the findings, the following recommendations could help support the evaluation and understanding of the Chilean Primera División:

- Continue monitoring club performance across multiple seasons to identify consistent success and changes in competitiveness.
- Consider both cumulative totals and per-match statistics when comparing clubs, particularly when the number of matches varies between seasons.
- Monitor individual player contributions, including goals and assists, to identify outstanding attacking performances.
- Maintain consistent historical records of club names, league formats, and player identifiers to support accurate comparisons in future analyses.

These recommendations provide a foundation for further analysis and may help stakeholders better understand long-term trends in Chilean professional football.

## Conclusion

This project applied the Google Data Analytics process to historical football statistics, demonstrating how data can be prepared, analyzed, and visualized to answer meaningful questions about league performance.

Working across nine seasons also highlighted the importance of data consistency, reliable player identification, and accounting for differences in league formats when interpreting historical results.

The project provides a foundation for further analysis of Chilean professional football and demonstrates the value of using data to better understand sporting performance.

## References

- FBref. [Liga de Primera – Historical Seasons (2018–2026)](https://fbref.com/en/comps/35/history/Liga-de-Primera-Seasons). Sports Reference.