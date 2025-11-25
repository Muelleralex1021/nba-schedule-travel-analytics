# NBA Schedule & Travel Analytics

This project is an end-to-end NBA schedule and travel analytics study I built to explore how rest, back-to-backs, and travel shape regular-season performance. Using historical schedule and travel data, I engineered schedule-based features, visualized trends over time, and trained a model to estimate how many wins each team gained or lost purely due to their schedule.

The notebook is written as if I were supporting a front office and coaching staff, with front-office style briefs for specific teams (e.g., OKC and DEN) and tooling they could use to evaluate future schedules.

---

## Key Questions I Answered

- How often do teams face **4-games-in-6-nights (4-in-6) stretches**, and how does that vary across seasons and franchises?
- For a given team (e.g., OKC 2024–25 draft schedule), **how many 4-in-6 stretches** are on the schedule and where do they cluster?
- League-wide from 2014–15 to 2023–24:
  - What is the **average number of 4-in-6 stretches** per team per season (normalized to 82 games)?
  - Which team has the **most** and **fewest** 4-in-6 stretches on average?
- For a specific team/season (e.g., 2023–24 BKN), how does **defensive effective field goal percentage (eFG%)** change when the opponent is on the second night of a back-to-back?
- Using a schedule visualization tool:
  - What are the **best and worst parts** of a team’s draft schedule?
  - How can this be summarized for coaches and front-office decision makers?
- Over 2019–20 to 2023–24, how many wins did each team **gain or lose due purely to schedule factors**, after controlling for underlying team strength?

---

## What I Built

- **Feature engineering for schedule difficulty**
  - 4-in-6 markers, back-to-backs, rest days, and travel mileage.
  - Per-82-game normalization for cross-team, cross-season comparisons.
- **Exploratory data analysis and trend visualizations**
  - League-wide distributions of 4-in-6 stretches over time.
  - Team-level comparisons for “rest disadvantage” and dense schedule pockets.
  - Visual summaries of schedule density and travel for specific teams.
- **Schedule visualization tool**
  - An interactive season-level plotting tool (e.g., using Plotly) that highlights:
    - Heavy vs. light stretches.
    - Back-to-backs and 4-in-6 runs.
    - Travel-heavy segments.
  - Applied specifically to the 80-game draft 2024–25 schedules for OKC and DEN (with the remaining 2 NBA Cup games intentionally left blank).
- **Modeling schedule impact on wins**
  - Built a regression-based model to separate underlying team strength from schedule effects.
  - Estimated total wins added or lost due to schedule for each team from 2019–20 through 2023–24.
  - Identified teams most helped and most hurt by their schedules and summarized results in a compact table and narrative.

---

## Tech Stack

- **Language:** Python
- **Libraries:** pandas, NumPy, scikit-learn, Jupyter, Matplotlib/Plotly
- **Focus Areas:** data cleaning, feature engineering, regression modeling, sports analytics, visualization