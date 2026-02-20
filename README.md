# 📈 r-value-optimizer

[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![SciPy](https://img.shields.io/badge/SciPy-1.11+-8CAAE6.svg)](https://scipy.org/)
[![NetworkX](https://img.shields.io/badge/NetworkX-3.1+-orange.svg)](https://networkx.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.28+-FF4B4B.svg)](https://streamlit.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> **Carbon reduction prioritization engine using R-Value scoring, marginal abatement cost curves, and portfolio optimization to identify the highest-impact decarbonization interventions across supplier networks.**
>
> ---
>
> ## 📋 Overview
>
> **r-value-optimizer** is a supply chain decarbonization strategy tool that answers the most important question in corporate climate action: *"Given our budget and supplier network, which interventions should we pursue first to maximize carbon reduction per dollar invested?"*
>
> Inspired by the physics concept of thermal resistance (R-value = resistance to heat flow), the carbon R-Value measures a supplier's **resistance to decarbonization** — a composite score combining emission intensity, strategic importance, reduction potential, transition difficulty, and cost per tonne of CO2 avoided.
>
> This framework enables:
>
> - **R-Value scoring** across the entire supplier portfolio using multi-dimensional optimization
> - - **Marginal Abatement Cost (MAC) curve** generation for all intervention options
>   - - **Portfolio optimization** to maximize emission reduction under budget, time, and relationship constraints
>     - - **Science-Based Target (SBT) pathway modeling** to assess gap to 1.5°C and 2°C targets
>       - - **Interactive Streamlit dashboard** for scenario planning and executive reporting
>        
>         - ---
>
> ## 🏗️ Architecture Diagram
>
> ```
> ╔═══════════════════════════════════════════════════════════════════╗
> ║           R-VALUE OPTIMIZER — ANALYTICAL FRAMEWORK                ║
> ╠═══════════════════════════════════════════════════════════════════╣
> ║                                                                   ║
> ║  INPUT DATA                                                       ║
> ║  ┌──────────────────────┐   ┌──────────────────────────────────┐  ║
> ║  │  Supplier Inventory  │   │  Emission Reduction Options      │  ║
> ║  │  • Supplier ID       │   │  • Technology upgrades           │  ║
> ║  │  • Spend (USD)       │   │  • Renewable energy switch       │  ║
> ║  │  • Emission tCO2e    │   │  • Transport mode shift          │  ║
> ║  │  • Category (1–15)   │   │  • Supplier switching            │  ║
> ║  │  • Strategic score   │   │  • Process efficiency            │  ║
> ║  └──────────┬───────────┘   └──────────────────────────────────┘  ║
> ║             │                                │                     ║
> ║             └────────────────────────────────┘                     ║
> ║                                 │                                   ║
> ║  SCORING ENGINE                 ▼                                   ║
> ║  ┌─────────────────────────────────────────────────────────────┐  ║
> ║  │  R-VALUE COMPUTATION                                        │  ║
> ║  │                                                             │  ║
> ║  │  R = w1*EmissionIntensity + w2*StrategicImportance          │  ║
> ║  │      + w3*ReductionPotential - w4*TransitionDifficulty      │  ║
> ║  │      - w5*CostPerTonne                                      │  ║
> ║  │                                                             │  ║
> ║  │  Where weights are calibrated via multi-objective           │  ║
> ║  │  optimization (SciPy SLSQP with business constraints)       │  ║
> ║  └─────────────────────────────┬───────────────────────────────┘  ║
> ║                                 │                                   ║
> ║        ┌────────────────────────┼────────────────────────┐         ║
> ║        │                        │                        │         ║
> ║        ▼                        ▼                        ▼         ║
> ║  ┌──────────────┐   ┌───────────────────────┐   ┌────────────────┐║
> ║  │  MAC Curve   │   │  Portfolio Optimizer   │   │  SBT Pathway   │║
> ║  │  Generator   │   │  (MILP via PuLP)       │   │  Modeler       │║
> ║  │              │   │                        │   │                │║
> ║  │  • Sort by   │   │  • Budget constraint   │   │  • 1.5°C align │║
> ║  │    $/tCO2e   │   │  • Supplier capacity   │   │  • 2°C align   │║
> ║  │  • Plotly    │   │  • Min reduction %     │   │  • Gap analysis│║
> ║  │    waterfall │   │  • Risk diversif.      │   │  • Milestones  │║
> ║  └──────┬───────┘   └────────────┬──────────┘   └────────┬───────┘║
> ║         └────────────────────────┴──────────────────────── ┘        ║
> ║                                 │                                   ║
> ║                     ┌───────────▼────────────┐                      ║
> ║                     │  STREAMLIT DASHBOARD   │                      ║
> ║                     │  • R-Value heatmap     │                      ║
> ║                     │  • MAC curve (Plotly)  │                      ║
> ║                     │  • Portfolio table     │                      ║
> ║                     │  • SBT progress track  │                      ║
> ║                     │  • Export to PDF/Excel │                      ║
> ║                     └────────────────────────┘                      ║
> ╚═══════════════════════════════════════════════════════════════════╝
> ```
>
> ---
>
> ## ❗ Problem Statement
>
> ### The Decarbonization Prioritization Problem
>
> Companies with thousands of suppliers and limited sustainability budgets face a classic optimization problem: which decarbonization actions to pursue, in what order, with what resources? Without a systematic prioritization framework, companies default to:
>
> - **Chasing the biggest emitters** — ignoring feasibility, cost, and strategic importance
> - - **Equal-effort across all suppliers** — massive dilution of impact
>   - - **Low-hanging fruit only** — missing the structural interventions that bend the trajectory
>     - - **No portfolio thinking** — treating each supplier in isolation
>      
>       - | Approach | Typical Outcome | vs. R-Value Optimizer |
>       - |---|---|---|
>       - | **Top emitters by volume** | High effort, low conversion | R-Value ranks by achievable impact |
>       - | **Spend-weighted approach** | Biased toward large suppliers | R-Value weights reduction potential |
>       - | **Category-based** | Ignores supplier-level variation | R-Value scores each supplier individually |
>       - | **McKinsey MAC curve** | Static, consultant-built | R-Value is dynamic, data-driven, automated |
>      
>       - > *"Climate strategy without mathematical optimization is just corporate storytelling. The MAC curve tells you what to do. The R-Value tells you who can actually do it."*
>         >
>         > ---
>         >
>         > ## ✅ Solution Overview
>         >
>         > ### R-Value Scoring Methodology
>         >
>         > The R-Value is a composite score (0–100) calculated for each supplier across five weighted dimensions:
>         >
>         > **Dimension 1: Emission Intensity (30%)** — Scope 3 emissions per dollar of spend, normalized against sector benchmarks. High emission intensity relative to peers = high R-Value priority.
>         >
>         > **Dimension 2: Strategic Importance (20%)** — Combination of spend volume, supply chain criticality, and relationship depth. High strategic importance suppliers get prioritized because we can influence them.
>         >
>         > **Dimension 3: Reduction Potential (25%)** — Gap between current and best-available technology (BAT) emission performance in the sector. High gap = high reduction opportunity.
>         >
>         > **Dimension 4: Transition Feasibility (15%)** — Inverse of transition difficulty. Factors include supplier financial health, technology readiness, geographic constraints, and regulatory environment.
>         >
>         > **Dimension 5: Cost Efficiency (10%)** — Inverse of cost per tonne CO2 avoided. More cost-efficient options score higher.
>         >
>         > ---
>         >
>         > ## 💻 Code, Installation & Analysis
>         >
>         > ### Prerequisites
>         >
>         > | Requirement | Version |
>         > |---|---|
>         > | Python | 3.9+ |
>         > | RAM | 4 GB minimum |
>         >
>         > ### Installation
>         >
>         > ```bash
>         > git clone https://github.com/virbahu/r-value-optimizer.git
>         > cd r-value-optimizer
>         >
>         > python -m venv .venv
>         > source .venv/bin/activate
>         >
>         > pip install -r requirements.txt
>         >
>         > # Launch interactive dashboard
>         > streamlit run app/dashboard.py
>         > ```
>         >
>         > ### Computing R-Values
>         >
>         > ```python
>         > from optimizer.r_value import RValueScorer
>         > from optimizer.mac_curve import MarginalAbatementCurve
>         > from optimizer.portfolio import PortfolioOptimizer
>         >
>         > import pandas as pd
>         >
>         > # Load supplier emission inventory
>         > suppliers = pd.read_csv("data/supplier_inventory.csv")
>         >
>         > # Compute R-Values
>         > scorer = RValueScorer(
>         >     weights={
>         >         "emission_intensity": 0.30,
>         >         "strategic_importance": 0.20,
>         >         "reduction_potential": 0.25,
>         >         "transition_feasibility": 0.15,
>         >         "cost_efficiency": 0.10
>         >     },
>         >     benchmarks="sector_median"
>         > )
>         >
>         > r_values = scorer.score(suppliers)
>         > print(r_values.sort_values("r_value", ascending=False).head(10))
>         >
>         > #    supplier_id  r_value  em_intensity  reduction_potential  cost_usd_per_tco2e
>         > #    SUP_CN_142     87.3        94.1%            68.2%                  $18.40
>         > #    SUP_IN_089     83.1        89.7%            71.4%                  $22.10
>         > #    SUP_MX_033     79.4        78.3%            62.8%                  $15.70
>         > ```
>         >
>         > ### Generating MAC Curve
>         >
>         > ```python
>         > # Build intervention options
>         > interventions = [
>         >     {"supplier": "SUP_CN_142", "action": "coal_to_gas", "cost_usd": 250000, "reduction_tco2e": 12400},
>         >     {"supplier": "SUP_CN_142", "action": "renewable_ppa", "cost_usd": 180000, "reduction_tco2e": 8200},
>         >     {"supplier": "SUP_IN_089", "action": "efficiency_audit", "cost_usd": 45000, "reduction_tco2e": 3100},
>         >     # ... more options
>         > ]
>         >
>         > mac = MarginalAbatementCurve(interventions)
>         > mac.plot()  # Waterfall chart sorted by $/tCO2e
>         >
>         > # Run portfolio optimization under budget constraint
>         > optimizer = PortfolioOptimizer(mac, budget_usd=2_000_000)
>         > portfolio = optimizer.solve(
>         >     min_reduction_tco2e=50000,
>         >     max_suppliers=15
>         > )
>         >
>         > print(f"Optimal portfolio: {portfolio.total_reduction_tco2e:,.0f} tCO2e at ${portfolio.total_cost_usd:,.0f}")
>         > print(f"Cost efficiency: ${portfolio.avg_cost_per_tco2e:.2f}/tCO2e")
>         > # >> Optimal portfolio: 67,842 tCO2e at $1,947,300
>         > # >> Cost efficiency: $28.70/tCO2e
>         > ```
>         >
>         > ---
>         >
>         > ## 📦 Dependencies
>         >
>         > ```toml
>         > [tool.poetry.dependencies]
>         > python = "^3.9"
>         > scipy = "^1.11"
>         > networkx = "^3.1"
>         > pulp = "^2.7"
>         > pandas = "^2.0"
>         > numpy = "^1.24"
>         > plotly = "^5.17"
>         > streamlit = "^1.28"
>         > scikit-learn = "^1.3"
>         > openpyxl = "^3.1"
>         > ```
>         >
>         > ---
>         >
>         > ## 👤 Author
>         >
>         > **Virbahu Jain** — Founder & CEO, [Quantisage](https://quantisage.com)
>         >
>         > > *Building the AI Operating System for Scope 3 emissions management and supply chain decarbonization.*
>         > >
>         > > | | |
>         > > |---|---|
>         > > | 🎓 **Education** | MBA, Kellogg School of Management, Northwestern University |
>         > > | 🏭 **Experience** | 20+ years across manufacturing, life sciences, energy & public sector |
>         > > | 🌍 **Scope** | Supply chain operations on five continents |
>         > > | 📝 **Research** | Peer-reviewed publications on AI in sustainable supply chains |
>         > > | 🔬 **Patents** | IoT and AI solutions for manufacturing and logistics |
>         > >
>         > > [![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?logo=linkedin)](https://linkedin.com/in/virbahu)
>         > > [![GitHub](https://img.shields.io/badge/GitHub-virbahu-181717?logo=github)](https://github.com/virbahu)
>         > >
>         > > ---
>         > >
>         > > ## 📄 License
>         > >
>         > > MIT License — see [LICENSE](LICENSE) for details.
>         > >
>         > > ---
>         > >
>         > > <div align="center">
<sub>Part of the <strong>Quantisage Open Source Initiative</strong> | AI × Supply Chain × Climate</sub>
</div>
