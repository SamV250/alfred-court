# Alfred Court 🏀

**Graph-theoretic analysis of NBA offensive structure**  
*New York Knicks · 2025–26 Season · 40 games*

---

## What is this?

Alfred Court models NBA team offense as a **weighted directed interaction graph** — players are nodes, ball-movement actions are edges. Standard network metrics (PageRank, betweenness centrality, Louvain community detection) are then used to characterize *how* a team moves the ball, not just *how much*.

The project runs in three phases:

| Phase | Description | Notebook |
|-------|-------------|----------|
| **1** | Season-level graph construction & player metrics | `notebooks/alfred_court_phase1_knicks.ipynb` |
| **2** | Game-level variation, win/loss correlations, cross-team comparison | `notebooks/alfred_court_phase2_knicks.ipynb` |
| **3** | Graph Convolutional Network trained on per-game graphs | `notebooks/alfred_court_phase3_knicks.ipynb` |

---

## Key Findings

### Brunson vs. Towns — two different kinds of centrality

**Karl-Anthony Towns** carries the highest total interaction weight (922) and anchors 4 of the top 5 duo pairings. He is the *volumetric* center.

**Jalen Brunson** leads in PageRank (0.129) — passes to him generate the most downstream scoring activity. He is the *influential* center.

These are different things, and the distinction matters for game-planning.

### McCullar as hidden structural asset

Kevin McCullar Jr.'s betweenness centrality (0.339) is **4.5× higher** than the next player — despite being a bench contributor. He is the connective bridge between the starting-lineup community and the reserve unit. His absence fragments ball flow more than any starter.

### The Boston problem

Across 2 games against Boston, the Knicks' graph modularity collapsed to near zero (0.000 and 0.011) — the lowest readings in 40 games by a wide margin. No other opponent came close. Boston's defense specifically forces the Knicks into single-community, hub-dependent ball movement with no separable offensive units.

### Style ≠ Success (the intentional null result)

Graph topology metrics (modularity, clustering, betweenness) do **not** significantly predict game outcome (all p > 0.3). Points scored does (r = 0.509, p = 0.001). This is the expected finding: graph metrics measure offensive *style*, not offensive *success*.

### Cross-team comparison

NYK leads BOS, IND, GSW, and OKC in modularity (0.097), indicating the most disruption-resistant offensive structure of the five. Indiana has the highest star dependence (top PageRank 0.327) — their primary ball-handler is the clearest single-player defensive target in the group.

---

## Figures

| | |
|---|---|
| ![Interaction Graph](figures/fig1_interaction_graph.png) | ![Radar](figures/fig2_radar_wins_losses.png) |
| *Fig 1: Season-level player interaction graph. Node size = PageRank; color = community; edge width = interaction frequency.* | *Fig 2: Wins vs. losses graph profile. The near-identical shapes confirm graph topology does not differ by outcome.* |
| ![Scatter](figures/fig3_modularity_scatter.png) | ![Team Comparison](figures/fig4_team_comparison.png) |
| *Fig 3: Per-game modularity vs. points scored. Green = win, red = loss.* | *Fig 4: Cross-team graph metrics comparison (10 games each).* |

![Team Radar](figures/fig5_team_radar.png)
*Fig 5: Five-team offensive graph profile radar.*

---

## Data

All data retrieved from the NBA Stats API via [`nba_api`](https://github.com/swar/nba_api).

```
outputs/
  alfred_court_report_knicks.json   # Phase 1 aggregate metrics
  alfred_court_phase2_knicks.json   # Phase 2 per-game and cross-team metrics
```

---

## Setup

```bash
pip install nba_api networkx pandas numpy scikit-learn matplotlib python-louvain
```

Phase 3 (GCN) additionally requires:
```bash
pip install torch torch-geometric
```

Notebooks are designed to run on **Google Colab** (T4 GPU recommended for Phase 3). See the nba_api header fix cell in Phase 3 — required for Colab environments.

---

## Paper

A full write-up of Phase 1 and Phase 2 findings is available in [`alfred_court_paper.docx`](outputs/alfred_court_paper.docx) (targeting JQAS / MIT Sloan submission).

---

## Methodology

```
Play-by-play events (PlayByPlayV3)
         ↓
Filter to team players only (BoxScoreTraditionalV2)
         ↓
Build weighted directed graph per game (NetworkX)
         ↓
Compute: PageRank · Betweenness · Clustering · Louvain communities
         ↓
Aggregate across games → season fingerprint
         ↓
Phase 2: correlate with outcome, compare across teams
         ↓
Phase 3: GCN trained on PyTorch Geometric graph objects
```

---

## Structure

```
alfred-court/
├── notebooks/
│   ├── alfred_court_phase1_knicks.ipynb
│   ├── alfred_court_phase2_knicks.ipynb
│   └── alfred_court_phase3_knicks.ipynb
├── figures/
│   ├── fig1_interaction_graph.png
│   ├── fig2_radar_wins_losses.png
│   ├── fig3_modularity_scatter.png
│   ├── fig4_team_comparison.png
│   └── fig5_team_radar.png
├── outputs/
│   ├── alfred_court_report_knicks.json
│   └── alfred_court_phase2_knicks.json
└── README.md
```

---

*Built with NetworkX · nba_api · PyTorch Geometric · Plotly*
