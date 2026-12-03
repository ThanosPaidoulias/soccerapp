<p align="center">
  <a href="https://thanospaidoulias.shinyapps.io/soccerapp/"><img src="assets/banner.png" alt="SocceRapp: football scouting dashboard built on my MSc thesis" width="100%"></a>
</p>

<p align="center">
  <a href="https://thanospaidoulias.shinyapps.io/soccerapp/"><b>Open the live app</b></a> ·
  <a href="#what-it-does">What it does</a> ·
  <a href="#the-research-behind-it">The research</a> ·
  <a href="#technology">Technology</a> ·
  <a href="#about">About</a>
</p>

<p align="center">
  <img alt="R" src="https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white">
  <img alt="Shiny" src="https://img.shields.io/badge/Shiny-276DC3?style=flat-square&logo=rstudioide&logoColor=white">
  <img alt="Plotly" src="https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white">
  <img alt="Data" src="https://img.shields.io/badge/data-Wyscout%20open%20event%20data-e0b400?style=flat-square">
  <img alt="Live" src="https://img.shields.io/badge/status-live-2ea44f?style=flat-square">
</p>

---

**SocceRapp** is an interactive scouting dashboard for football players, built in **R Shiny** on the findings of my MSc thesis in
Applied Statistics, *Use of event data to predict player performance in soccer*. It covers the **2017-18 season of the big five
European leagues** (Premier League, LaLiga, Bundesliga, Serie A and Ligue 1) and turns the research into tools a scout can use:
filter the market, compare two players, find similar players, build a best XI, and see who performs consistently.

## What it does

### Scout: filter the market

Filter outfield players by role, age, height, weight, market value, minutes, matches and stronger foot, and by the thesis's
**performance rating**; choose which attributes to show, and sort the results.

<p align="center"><img src="assets/scout.png" alt="The Scout view with filters by role, age, physique, value and minutes, and the results table" width="100%"></p>

### 1 vs 1: two players head to head

A radar per player on the attributes you choose, and side-by-side bars for the metrics you pick (here: Mohamed Salah against
Neymar on shots, goals and dribbles).

<p align="center"><img src="assets/1vs1.png" alt="Salah and Neymar compared on radars and bar charts" width="100%"></p>

### Similar players

Pick a player and get the most similar ones, with a **similarity score**, within the age, value, matches and minutes you set (here:
the players most similar to Salah: Lukaku, Rodrigo, Kane, Volland and Agüero).

<p align="center"><img src="assets/similar.png" alt="Players most similar to Mohamed Salah with similarity scores" width="100%"></p>

### Best 11

Choose a league, team(s), a formation and an age range: the app picks the best eleven by performance rating.

<p align="center"><img src="assets/best11.png" alt="The best eleven of the big five leagues in a 4-4-2" width="100%"></p>

### Performance consistency

Every player's performance level against how consistent it was over the season (the spread of his match-by-match ratings, scaled
so that more consistent is further right), sized and coloured by minutes played; highlight any player.

<p align="center"><img src="assets/consistency.png" alt="Scatter of evaluation index against consistency for every player" width="100%"></p>

### Info

The thesis summary, the data, the references and the author, inside the app.

<p align="center"><img src="assets/info.png" alt="The Info page with the thesis summary, data and references" width="100%"></p>

## The research behind it

The app is built on my MSc thesis at the Athens University of Economics and Business, supervised by Prof. Dimitris Karlis
([thesis record](https://pyxida.aueb.gr/items/a37809bb-4fc4-47d2-88c6-388a23688b11)). The thesis studies what drives a player's
performance and how hard it is to predict:

- **Rating performance from event data**: valuing what a player's actions contribute in a match, in the spirit of action-value
  methods such as VAEP (Decroos et al., 2019), to give every player a performance rating.
- **Playing styles and roles**: clustering players by how they play, which gives the roles the app filters by (centre back, wing
  back, central midfielder, attacking midfielder, forward). Goalkeepers and players with under 360 minutes are left out of the role
  analysis.
- **Predicting performance**: models to estimate players' future performance, drawing on Bayesian hierarchical approaches (Egidi
  and Gabry, 2018).
- **Style similarity**: characterising a player's style from spatio-temporal events (Manfredi and Snijders, 2021), the idea behind
  "similar players".

**Data**: the open Wyscout soccer-logs (Pappalardo et al., 2019, *Scientific Data*), the largest open collection of football event
data: passes, shots, duels, fouls and more, with position, time, outcome and players for every event, for the 2017-18 season of
the five leagues.

## Technology

| Area | Built with |
|---|---|
| Language | R |
| App | Shiny (tabbed layout, light and dark mode, reactive filters, reset buttons) |
| Charts and tables | Plotly (radars, bar charts, consistency scatter), interactive data tables with per-column filters |
| Hosting | shinyapps.io |

## About

Built by **Thanos Paidoulias**, data scientist with a focus on football analytics: MSc Applied Statistics (AUEB).
[LinkedIn](https://www.linkedin.com/in/thanos-paidoulias/) · [GitHub](https://github.com/ThanosPaidoulias)

More football work: **[Backroom AI](https://github.com/ThanosPaidoulias/backroom-ai)** ·
**[WFC Analytics](https://github.com/ThanosPaidoulias/wfc-analytics-showcase)** ·
**[EPL Transfers dashboard](https://github.com/ThanosPaidoulias/epl-transfers-dashboard)**

---

<sub>© 2026 Thanos Paidoulias. This repository contains documentation and images of a public app. Event data: Pappalardo et al.
(2019), Wyscout open data. Club and player names belong to their owners.</sub>
