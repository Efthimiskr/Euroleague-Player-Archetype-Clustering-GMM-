# 🏀 EuroLeague Player Archetypes: Unsupervised Clustering with GMM

**MSc in Data Science Mini-Project | Malmö University**

Traditional basketball positions (`PG`, `SG`, `SF`, `PF`, `C`) rarely capture how players actually function in modern EuroLeague basketball. A stretch big like Georgios Papagiannis and a pure rim-runner like Walter Tavares share the same nominal position, yet play completely different roles on the floor.

This project uses **Gaussian Mixture Models (GMM)** to classify EuroLeague players purely by their on-court statistical tendencies, producing soft-clustered player archetypes, interactive 2D PCA visualizations, and a lightweight player scouting tool.

---

## 📊 Methodology

### 1. Data & Filtering
* **Source:** EuroLeague Player Statistics (`euroleague_players.csv` via Kaggle).
* **Sample Selection:** Filtered for players with at least **15 games played** and **10 minutes per game** to eliminate small-sample noise while retaining mid-season transfers.

### 2. Feature Engineering
Selected **11 rate and per-40-minute metrics** across five functional categories:
* **Playmaking & Usage:** `USG%`, `AS%`, `TOV%`
* **Shooting Profile:** `3PAr`, `FTr`
* **Rebounding:** Offensive & Defensive rebounding rates
* **Defense & Physicality:** Steals, blocks, and fouls per 40 minutes

Skewed features were log-transformed and all inputs were standardized (`StandardScaler`) prior to modeling.

### 3. Model Selection & Regularization
Evaluated `tied` and `diag` covariance structures across $k \in [3, 11]$ using **BIC** and **AIC**:
* **Optimal Model:** `diag` covariance with **$k=8$** achieved the lowest global BIC (**22,301.4**), outperforming the best `tied` configuration ($k=4$, BIC: **22,342.9**) while delivering distinct, basketball-interpretable roles.
* **Handling Zero-Variance Collapse:** Applied `reg_covar=0.05` to prevent cluster covariance matrices from collapsing to zero on single features (e.g., preventing a non-shooting center with a single end-of-quarter three-point heave from being misclassified as a stretch big).
* **Soft Clustering:** Unlike hard clustering (e.g., K-Means), GMM outputs probability distributions per player-season, allowing clear separation between **Pure Specialists** ($\ge 85\%$ confidence) and **Hybrid Builds**.

---

## 🧬 Final EuroLeague Player Archetypes (`diag`, $k=8$)

| Cluster | Archetype | Representative Players |
| :--- | :--- | :--- |
| **0** | **All-Around Scoring Forwards** | Vladimir Lučić, Cedi Osman, Nigel Hayes-Davis, Zach LeDay, Will Clyburn |
| **1** | **Stretch & Mobile Bigs** | Aleksej Pokusevski, Mike Tobey, Usman Garuba, Georgios Papagiannis, Sertaç Şanlı |
| **2** | **Ball-Moving / Defensive Playmakers** | Alessandro Pajola, Thomas Walkup, Nick Calathes, Leandro Bolmaro, PJ Dozier |
| **3** | **High-Volume Perimeter Shooters** | Markus Howard, Andreas Obst, Tamir Blatt, Sergio Llull, Marco Belinelli |
| **4** | **Pure Rim-Runners / Defensive Anchors** | Youssoupha Fall, Walter Tavares, Khalifa Koumadje, Khem Birch, Bryant Dunston |
| **5** | **3&D Guards / Wings** | Branko Lazić, Alberto Abalde, Yakuba Ouattara, Niels Giffey, Melvin Ajinca |
| **6** | **High-Usage / Interior Scoring Bigs** | Mathias Lessort, Chima Moneke, Filip Petrušev, Johnathan Motley, Marcio Santos |
| **7** | **Lead Ball-Handlers** | TJ Shorts, Sylvain Francisco, Theo Maledon, Nadir Hifi, Justin Robinson |

---

## 📈 Visualizations & Interactive Scouting

* **2D PCA Projection:** Projects the 11-dimensional standardized feature space onto `PC1` and `PC2` with both a publication-ready static export (`euroleague_archetypes_pca.png`) and an interactive **Plotly** scatter plot (`euroleague_archetypes_interactive.html`) featuring hover cards with player names, seasons, and assignment confidence.
* **Player Scouting Function (`scout()`):** Look up any EuroLeague player to view their multi-season "Archetype DNA" and see whether they profile as a `PURE` specialist or a `HYBRID` build.

```text
🏀 WALKUP, THOMAS (E2024) [PURE]
  2: Ball Moving / Def. Playmakers |██████████████░| 99.8%
```

---

## 🛠️ Tech Stack & Setup

**Libraries used:** `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`, `plotly`, `adjustText`

1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```
2. Install dependencies:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn plotly adjustText
   ```
3. Open the notebook in Jupyter or Google Colab and run all cells.

---

## ⚠️ Limitations & Future Work

* **Box-Score Blindness:** Clustering relies solely on box-score rate statistics and does not incorporate physical attributes (height/wingspan), defensive matchup difficulty, or shot-creation context (catch-and-shoot vs. pull-up threes).
* **Next Steps:** Incorporating play-by-play lineup data (on/off impact) and spatial shot-chart coordinates (`euroleague_api`) to evaluate how different archetype combinations perform together on the floor.

---

## 📚 References

1. **Kalman, S., & Bosch, J.** *NBA Lineup Analysis on Clustered Player Tendencies: A New Approach to the Positions of Basketball & Modeling Lineup Efficiency*. MIT Sloan Sports Analytics Conference.
2. **O’Donnell, H., & Overstall, A. M. (2026).** *Clustering professional football players using Gaussian mixture models: A case study of the English Premier League 2024/25*. arXiv preprint arXiv:2611.17024v1 [stat.AP].
3. **Samothrakis, B.** *EuroLeague & EuroCup Datasets* (`euroleague_players.csv`). Kaggle.
