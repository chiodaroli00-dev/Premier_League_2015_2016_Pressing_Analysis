# Tactical Analysis of Possession, Pressing e High Turnovers - Premier League 2015/2016
A tactical analyitcs project in **Python** built on **StatsBomb Open Data** covering the entire **2015/2016 Premier League** season (380 matches, over 1.31 milion events). The project investigates the relationship between pressing intensity, territorial dominance, ball possession into the final third and offensive threat generated in immediate transition following high ball recoveries.

---

## Objective & Methodology

This analysis evaluates the playing models of all 20 Premier League clubs accross four operational pillars:

1. **Pressing & Counterpressing Intensity:**
  * **PPDA (*Passes Allowed per Defensive Action*):** Ration of opponent passes completed/attempted in their build-up zone (`x >= 40` from the defending team's perspective) to activate defensive actions by the pressing side (`Pressure`,`Tackle`,`Interception`,`Block`,`Challenge,`Foul Committed`). Lower values indicate a more aggressive high press aimed at disrupting early opponent build-up.
  * **% Counterpress:** Share of total actions triggered immediately after losing possession to suffocate opponent counter-attacks.
2. **Territorial Dominance (*Field Tilt %*):** Percentage share of final-third passes (`x >= 80`) completed/attempted by a team relative to the match total of final-third passes by both sides. Captures sustained territorial control beyond sterile possession.
3. **Ball Progression:** Per-90-minute volume of entries into the final third (`x >= 80`) broken down by completed progressive/vertical passes (`Carry`).
4. **Offensive Impact of High Turnovers (*Shot-Ending High Turnovers*):** Isolation of ball recoveries (`Ball Recovery`) in the attacking half ('x >= 60') that lead to non-penalty shot within **12 seconds** within the same possession sequence, measuring transition via cumulative **Non-Penalty Expected Goals (`npxG`)**.

---

## Tactical Insights & Key Findings

### 1. Pressing Intensity vs Territorial Dominance ('PPDA' vs 'Field Tilt %') 

![Premier League 2015/2016: Pressing and Territorial Dominance](img/pl_ppda_field_tilt.png)


The four-quadrant distribution highlights clear tattical archetypes across the league:

* **High Pressing & Territorial Dominance (Top-Right Quadrant):** Two distinct sub-profiles emerge. On one side, **Liverpool** (PPDA `2.20`, % Counterpress `24.17%`) and **Tottenham Hotspur** (`2.23`, Counterpress `23.50%`) exemplify relentless *gegenpressing* built around immediate ball recovery and counterpressing; on the other, **Manchester United** (Field Tilt `65.65%`), **Manchester City** (`64.36%`), and **Arsenal** (`61.01%`) pair organized pressing structures with sustained positional occupation of the attacking third (over `60–62` final-third entries per 90').
* **Low/Mid-Block & Vertical Transitions (Bottom-Left Quadrant):** The standout case study is title-winning **Leicester City**. With a **Field Tilt of `43.41%`** and a **PPDA of `3.12`**, Claudio Ranieri's side deliberately conceded territorial control, defending in a compact mid-to-low block before exploiting vertical space immediately upon regaining possession. In the same quadrant—though with far lower offensive efficiency—sit more conservative sides such as **West Bromwich Albion** (PPDA `3.61`) and **Sunderland** (Field Tilt `37.56%`).

---

### 2. Spatial Geography of High Recoveries: Leicester City vs Thottenham Hotspur

![Comparative Analysis of Ball Recovery Zone](img/pl_pressing_map_comparison.png)


Comparing spatial distribution via *KDE heatmaps* two contrasting apporaches to out-of-possession defending in the attacking half (`x >= 60`):

* **Thottenham Hotspur (`27.45` High Turnovers p90, `15.08` in the final third):** The heatmap displays pronounced desnity deep inside the final third (`x >= 80`) and across teh half-spaces, reflecting a **high defensive line** and **coordinated pressing triggers** against opponent center-backs and goalkeepers
* **Leicester City (`26.79` High Turnovers p90, `14.53` in the final third):** Despite an higher PPDA and signifcantly lower Field Tilt, the *Foxes* post a **high-turnover volume** nearly matching *Spurs*, but concentrated closer to the halfway line and wide channels. Rather than chasing the ball carrrier into the opposition penalty area, Leicester **screened central passing lanes** to force turnovers in the mid-to-high transition zone in order to be able to launch **rapid vertical breaks**

### Why Leicster City and Tottenham Hotspur?

The two teams were selected for the spatial comparision because they embody two distinct, easily recognizable, tactical identies in the 2016/2016 Premier League:

* **Sharp Stylistic Constrast:** Pochettino's Tottenham operated, as seen, an aggressive **high press and a higher defensive line**, whereas Ranieri's title-winning Leicester paired a **compact mid-to-low block** with selective ball recoveries and **rapid vertical transitions**.
* **Clear Visual & Scouting Value:** Plotting two sides with constrasting out-of-possession apporaches on the pitch makes it immediately intuitive to see *where* recoveries occour and how defensive positioning shapes transition opportunities.
* **Consistency Across Metrics:** Both teams stand out in the season-log dataset -notably in the effective high turnovers and `npxG` generated within 12 seconds og high recovery - so the pitch comparision directly renforces the boarder findings of the project.

---

### 3. Transition Threat from High Turnovers

![Quality of Offensive Transitions from High Turnovers](img/pl_high_turnovers_npxg.png)

Pressing volume alone is incomplete without evaluating the shot quality created against an unsettled defense:

* **Tottenham Hotspur (`24.33 npxG` from `232` shot-ending recoveries, `6.11` p90)** lead the league in offensive output within 12 seconds of high turnover, confirming that their immediate counterpressing translates directly into high-probability scoring chances.
* **West Ham United (`23.57 npxG` from `198` shot-ending recoveries)** stands out as the sharpest tactical outlier: despite sitting in the lower-back quadrant (PPDA `3.40`, Field Tilt `47.14%`), the *Hammers* converted midifeld/attacking-third regains into rapid, high-yield tranisitions, outperforming far more possession-dominant sides such as **Manchester City (`23.08 npxG`)** and **Arsenal (`21.49 npxG`)**.
* **Leicester City (`19.94 npxG` from `197` shot-ending recoveries, `5.18` p90)** rank comfortably inside the league's top-five teams for transition threat after high regains, showing that a selective mid-block can generate nearly as much shot quality in transition as the league's most positional sides.

---

## Interactive Dashboard

An interactive dashboard was created in order to analyze simultaneously two teams. In addition, it has been added a top-4 list of the most dangerous palyers for the opponent team selected.

As example, the opponent team choosed (Tottenham Hotspur) is far more dangerous in the last third than our team (Leicetster City) but, from an high-turnover point of view, the two teams equal theirselves. The player that will need most of our defense attention will be Harry Keane (with an average of 8.7 goal occasion created per match).

![Example Of the Interactive Dashboard](img/Team_Comparision.png)

Explore the complete analysis in Google Colab:

[![Open in Colab]([https://colab.research.google.com/github/chiodaroli00-dev/Premier_League_2015_2016_Pressing_Analysis/blob/main/pl_2015_16_pressing_possession.ipynb#scrollTo=69db8680](https://colab.research.google.com/github/chiodaroli00-dev/Premier_League_2015_2016_Pressing_Analysis/blob/main/pl_2015_16_pressing_possession.ipynb#scrollTo=8mVn7ij3sdVb))]


## Repository Structure

* `pl_2015_16_pressing_possession.ipynb` — End-to-end Jupyter/Colab notebook covering `statsbombpy` data ingestion, coordinate extraction, tactical metric computation, and visualization.
* `team_pressing_metrics.csv` — Team-level pressing metrics (`PPDA`, `Field Tilt %`, `High Turnovers p90`, `% Counterpress`).
* `team_full_tactical_profile.csv` — Full tactical dataset combining ball progression (`Passes/Carries into Final Third`) and high-turnover `npxG`.
* `pl_ppda_field_tilt.png` — Four-quadrant scatter plot of *PPDA vs. Field Tilt %*.
* `pl_pressing_map_comparison.png` — Side-by-side pitch KDE comparison (`mplsoccer`) between Leicester City and Tottenham Hotspur.
* `pl_high_turnovers_npxg.png` — League ranking by cumulative `npxG` generated within 12 seconds of a high turnover.
* `Team_Comparison.png` : An screenshot of the interactive dashboard that make possible a two-team comparison
---

## Methodological Limitations

* **Event Data vs Tracking Data:** StatsBomb event data captures on-ball actions and direct pressing events (`Pressure`), but does not track the continuous off-ball coordinates of all 22 players. Consequently, inter-line compactness and off-ball passing-lane screening cannot be measured directly.
* **Game-State Effects:** Metrics are aggregated across the full season without adjusting for scoreline or match each minute (teams leading late in matches naturally drop their defensive block, raising their PPDA).
