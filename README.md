# Tactical Analysis of Possession, Pressing e High Turnovers - Premier League 2015/2016
A tactical analyitcs project in **Python** built on **StatsBomb Open Data** covering the entire **2015/2016 Premier League** season (380 matches, over 1.31 milion events). The project investigates the relationship between pressing intensity, territorial dominance, ball possession into the final third and offensive threat generated in immediate transition following high ball recoveries.

---

## Objective & Methodology

This analysis evaluates the playing models of all 20 Premier League clubs accross four operational pillars:

1. **Pressing & Counterpressing Intensity:**
  * **PPDA (*Passes Allowed per Defensive Action*):** Ration of opponent passes completed/attempted in their build-up zone ('x >= 40' from the defending team's perspective) to activate defensive actions by the pressing side ('Pressure,'Tackle','Interception','Block','Challenge','Foul Committed'). Lower values indicate a more aggressive high press aimed at disrupting early opponent build-up.
  * **% Counterpress:** Share of total actions triggered immediately after losing possession to suffocate opponent counter-attacks.
2. **Territorial Dominance (*Field Tilt %*):** Percentage share of final-third passes ('x >= 80') completed/attempted by a team relative to the match total of final-third passes by both sides. Captures sustained territorial control beyond sterile possession.
3. **Ball Progression:** Per-90-minute volume of entries into the final third ('x >= 80') broken down by completed progressive/vertical passes ('Carry').
4. **Offensive Impact of High Turnovers (*Shot-Ending High Turnovers*):** Isolation of ball recoveries ('Ball Recovery') in the attacking half ('x >= 60') that lead to non-penalty shot within **12 seconds** within the same possession sequence, measuring transition via cumulative **Non-Penalty Expected Goals ('npxG')**.

---

## Tactical Insights & Key Findings

### 1. Pressing Intensity vs Territorial Dominance ('PPDA' vs 'Field Tilt %') 
