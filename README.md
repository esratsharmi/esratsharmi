<h1 align="center">Most Esrat Jahan Sharmi</h1>

<p align="center">
  Mathematics graduate · University of Dhaka<br/>
  Spectral graph theory · Combinatorial optimization · Data science
</p>

<p align="center">
  <a href="https://github.com/esratsharmi/esratsharmi/blob/main/Most_Esrat_Jahan_Sharmi_CV.pdf"><img src="https://img.shields.io/badge/Download%20CV-1F3A5F?style=flat-square&logo=adobeacrobatreader&logoColor=white" alt="CV" /></a>
  <a href="https://www.linkedin.com/in/most-esrat-jahan-sharmi-61a960342/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://arxiv.org/abs/2608.14755"><img src="https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white" alt="arXiv" /></a>
  <a href="mailto:mostesrat-2021112038@math.du.ac.bd"><img src="https://img.shields.io/badge/Email-C5221F?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://github.com/esratsharmi/Loss-of-Wetland-Ecosystem"><img src="https://img.shields.io/badge/Open%20Dataset-2E7D5B?style=flat-square&logo=github&logoColor=white" alt="Dataset" /></a>
</p>

---

## About

I am a mathematics graduate of the University of Dhaka (B.Sc. examinations completed, results pending), starting an M.Sc. in January 2027 and **applying for PhD programs** in mathematics and data science.

My work sits between theory and application: spectral bounds and optimization for graph coloring, resource allocation in wireless and space networks, and data science for environmental problems.

> [!NOTE]
> **Open for PhD applications.** Interested in supervision in spectral graph theory, combinatorial optimization, statistical learning and scientific machine learning. Please feel free to email me.

A result my thesis builds on is the Hoffman bound, which turns the spectrum of a graph into a lower bound on its chromatic number:

$$\chi(G) \ge 1 + \frac{\lambda_1}{|\lambda_n|}$$

where $\lambda_1$ and $\lambda_n$ are the largest and smallest adjacency eigenvalues. The standard LP relaxation cannot see this: its root bound is exactly $2$ for every graph.

- **Currently working on:** a manuscript on wetland loss, amphibian decline and mosquito risk in Dhaka (open dataset below)
- **Open to collaborate on:** spectral graph theory, optimization, data science, machine learning and scientific machine learning
- **Looking for:** PhD supervisors and funding in graph theory, combinatorial optimization and statistical learning
- **Learning:** analytics modeling (Georgia Tech, edX), deep learning, Google Earth Engine

---

## Research Interests

| Graph theory and optimization | Networks and resource allocation | Data science and ML |
| :--- | :--- | :--- |
| Spectral bounds on the chromatic number, graph coloring, integer programming, branch-and-cut | 5G channel planning, deep-space link scheduling, conflict graphs | Remote sensing (Sentinel-2, JRC), landscape metrics, Random Forest, statistical learning |

```mermaid
flowchart LR
    A["Spectral graph theory"] --> B["Graph coloring bounds"]
    B --> C["5G channel planning"]
    B --> D["Space network scheduling"]
    E["Remote sensing and statistics"] --> F["Wetland and vector-risk ecology"]
    G["Machine learning"] --> D
    G --> F
```

---

## Selected Work

### Undergraduate thesis
**A Unified Spectral Graph Coloring Framework for Static and Dynamic Resource Allocation**
MTH 490, University of Dhaka, 2026. Supervisor: Prof. Dr. Salma Nasrin.

Graph-coloring solvers start from a first lower bound of 2 colors whatever the graph. This thesis explains why, repairs it with one eigenvalue-based cut, proves exactly when the repair helps, and applies it to 5G channel planning.

![Root gap closed](https://img.shields.io/badge/Root%20gap%20closed-6%20of%2011%20benchmarks-1F3A5F?style=flat-square)
![Extra colors](https://img.shields.io/badge/Extra%20colors-188%20vs%20221-2A7F8E?style=flat-square)
![Optimal 5G plans](https://img.shields.io/badge/Optimal%205G%20plans-18%20of%2021-7A4E8C?style=flat-square)
![Throughput](https://img.shields.io/badge/Throughput-%2B20.3%25-C27C1A?style=flat-square)

- The LP root bound of the standard assignment integer program is exactly **2** for every graph (proved). On 11 benchmark graphs (30 to 64 vertices, χ = 3 to 9, proved with CP-SAT) the solver's first bound was 2 on all of them.
- One added cut Σ<sub>f</sub> y<sub>f</sub> ≥ L, with L a Hoffman, Bilu or clique lower bound, lifts the root bound to max{2, L} and closes the root gap completely on **6 of 11** benchmarks.
- A dichotomy theorem: if L = χ the cut certifies optimality at the root, otherwise it prunes nothing the bound had not already pruned. Also corrected a commonly quoted normalized-Laplacian bound (5-cycle counterexample).
- **Eigen-DSATUR** (tie-breaking by Perron or Fiedler eigenvector entries) used **188** extra colors against **221** for DSATUR over 750 random graphs (sign test p ≈ 0.0008). On DIMACS the difference is not significant (p = 0.18).
- In 21 simulated 50-cell 5G deployments, 18 plans were proved optimal; throughput rose **20.3%** over sequential greedy and 2.3% over DSATUR.
- Stated limit: the spectral bound never beat the clique bound on random or DIMACS graphs.

### Preprint
**Resilient Spectrum Scheduling for Colocated Space Networks**
[arXiv:2608.14755](https://arxiv.org/abs/2608.14755), 14 August 2026. Supervisor: Prof. Md Kamrujjaman.

- Modeled Deep Space Network handover sequences as perfect interval conflict graphs, making channel assignment an optimal coloring problem; one reserve channel (k = 4) allows static offline preallocation with no transponder retuning.
- Built a Robust Space Communication Graph (R-SCG), added O(1) amortized distributed recoloring with Random Forest predictive reassignment, and showed the joint ground–space graph stays chordal.
- A 10-day orbital simulation recovered up to **2.7 hours** of telemetry over reactive handover.

### Manuscript in preparation
**Multidecadal Wetland Loss Triggers Landscape Percolation Collapse, Amphibian Extirpation, and Vector Mosquito Release in Greater Dhaka, Bangladesh**
Open dataset: [Loss-of-Wetland-Ecosystem](https://github.com/esratsharmi/Loss-of-Wetland-Ecosystem)

| Indicator | Result |
| :--- | :--- |
| Surface water, JRC Global Surface Water (30 m) | 82.9 km² (2000) → 24.3 km² (2021), −70.7% |
| Surface water, Sentinel-2 dry season (MNDWI and AWEI) | 12.2 km² (2020) → 9.2 km² (2025) |
| Largest-patch index of water | 18.9% → 0.8% |
| Amphibian specialist share of records | 88.9% (1945–58) → 19.0% (2017–26) |

---

## Education

| | |
| :--- | :--- |
| **Jan 2027** | M.Sc. in Mathematics, University of Dhaka (commencing) |
| **2022 – 2026** | B.Sc. in Mathematics, University of Dhaka (examinations completed; results pending) |
| 2019, 2021 | SSC and HSC, Cantonment Public School & College, Rangpur |

<details>
<summary>Coursework (all required courses completed)</summary>

<br/>

- **Analysis and geometry:** Real Analysis I–II, Measure Theory, Functional and Complex Analysis, Topology, Differential Geometry
- **Algebra:** Linear Algebra I–II, Abstract Algebra, Discrete Mathematics, Number Theory
- **Optimization, probability and statistics:** Optimization, Stochastic Optimization, Stochastic Calculus, Probability, Mathematical Statistics, Mathematical Finance
- **Differential equations and modeling:** ODEs I–II, PDEs, Population Dynamics, Mechanics, Fluid Dynamics, Mathematical Methods
- **Computation:** Numerical Analysis I–II, Programming Fundamentals, Math Labs (Mathematica, MATLAB, FORTRAN)

</details>

<details>
<summary>Certificates</summary>

<br/>

| Date | Certificate |
| :--- | :--- |
| Dec 2026 | Introduction to Analytics Modeling (ISYE6501x), Georgia Tech via edX, MicroMasters in Analytics |
| Sep 2026 | Google Data Analytics Professional Certificate, 9 courses, Coursera |
| Jun 2026 | Neural Networks and Deep Learning, DeepLearning.AI, Coursera |

</details>

---

## Skills

**Languages and tools**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=flat-square&logo=mathworks&logoColor=white)
![Mathematica](https://img.shields.io/badge/Mathematica-DD1100?style=flat-square&logo=wolframmathematica&logoColor=white)
![Fortran](https://img.shields.io/badge/Fortran-734F96?style=flat-square&logo=fortran&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white)
![Earth Engine](https://img.shields.io/badge/Earth%20Engine-4285F4?style=flat-square&logo=googleearth&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white)
![SPSS](https://img.shields.io/badge/SPSS-052FAD?style=flat-square)
![Jamovi](https://img.shields.io/badge/Jamovi-2F6FAB?style=flat-square)

**Methods:** spectral graph theory, graph coloring, integer and linear programming, Monte Carlo simulation, Random Forest, neural networks, remote sensing

---

## Honors and Conferences

<details>
<summary>Honors and awards</summary>

<br/>

| Date | Honor |
| :--- | :--- |
| Nov 2026 | Certificate of Achievement, National Undergraduate Women's Mathematics Olympiad 2026 |
| 2026 | Idea selected for the next phase, Grameenphone FutureMakers 2026 |
| Sep 2026 | **Champion**, Insight 2.0 Datathon 2026 (Team NeurAps), IASDS Students' Club, University of Dhaka |
| Feb 2026 | Special Honour, International Physics Competition (IPhyC) |
| Dec 2024 | 9th Place, 15th National Undergraduate Mathematics Olympiad |
| Mar 2023 | 3rd Place, Math Contest for the International Day of Mathematics |
| Earlier | National Camp Invitee (2017) and Second Runner-Up, Junior (2016, 2017), Bangladesh Mathematical Olympiad; Champion, Intercant Mathematics Olympiad (2018); 1st Place, Rangpur Zila School Science Carnival Math Contest (2018); Achiever, International Youth Math Challenge |

</details>

<details>
<summary>Conferences and presentations</summary>

<br/>

| Date | Event |
| :--- | :--- |
| Jul 2026 | ICJR-II, 2nd International Conference on the July Revolution, University of Dhaka: presented a research paper as author (Certificate of Appreciation) |
| Jul 2026 | ICATH-LMIC 2026, University of Dhaka: participant |

</details>

---

## Leadership

<details>
<summary>Secretary General, Dhaka University Mathematics Network (DU MathNET), 2026 – present</summary>

<br/>

- Direct operations and executive committees of a university-wide mathematics student network.
- Plan, budget and run academic seminars, workshops and outreach programs, including the *AI for Career Development* seminar (December 2026).
- Oversee an online resource hub of curated study materials, research updates and events; run member surveys and post-event evaluations.
- Secured funding through partnerships with campus organizations and corporate sponsors.

</details>

<details>
<summary>Academic Team Member, Bangladesh Mathematical Olympiad (BdMO), 2022 – 2023</summary>

<br/>

- Developed academic content and designed test papers for national mathematics competitions.
- Scored more than 500 problem-solving submissions across five nationwide contests, using LaTeX and analysis tools against quantitative rubrics.

</details>

---

<p align="center">
  <a href="https://www.linkedin.com/in/most-esrat-jahan-sharmi-61a960342/">LinkedIn</a> ·
  <a href="mailto:mostesrat-2021112038@math.du.ac.bd">Email</a> ·
  <a href="https://arxiv.org/abs/2608.14755">arXiv</a><br/>
  <sub>References available on request.</sub>
</p>
