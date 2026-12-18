<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F4C5C,50:2A9D8F,100:A8DADC&height=220&section=header&text=Most%20Esrat%20Jahan%20Sharmi&fontSize=40&fontColor=ffffff&fontAlignY=38&desc=Mathematics%20%C2%B7%20Spectral%20Graph%20Theory%20%C2%B7%20Data%20Science&descSize=17&descAlignY=60&animation=fadeIn" alt="header" />

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=3200&pause=900&color=0F4C5C&center=true&vCenter=true&width=720&lines=Spectral+graph+theory+%26+combinatorial+optimization;Data+science%2C+machine+learning+%26+scientific+ML;Resource+allocation+for+wireless+and+space+networks;Applying+for+PhD+programs+in+mathematics+and+data+science" alt="Typing SVG" /></a>

<br/>

*B.Sc. in Mathematics, University of Dhaka (results pending) · M.Sc. begins January 2027*

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0F4C5C?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/most-esrat-jahan-sharmi-61a960342/)
[![arXiv](https://img.shields.io/badge/arXiv-2608.14755-2A9D8F?style=for-the-badge&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2608.14755)
[![Email](https://img.shields.io/badge/Email-Contact-3FA7A0?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mostesrat-2021112038@math.du.ac.bd)
[![Dataset](https://img.shields.io/badge/Open%20Dataset-Wetland%20Loss-6BBFB8?style=for-the-badge&logo=github&logoColor=white)](https://github.com/esratsharmi/Loss-of-Wetland-Ecosystem)

</div>

<br/>

<table align="center">
  <tr>
    <td align="center" width="200"><h3>🏆</h3><b>Champion</b><br/><sub>Insight 2.0 Datathon 2026</sub></td>
    <td align="center" width="200"><h3>📄</h3><b>arXiv preprint</b><br/><sub>Space network scheduling</sub></td>
    <td align="center" width="200"><h3>🎓</h3><b>M.Sc. Mathematics</b><br/><sub>University of Dhaka, Jan 2027</sub></td>
    <td align="center" width="200"><h3>🧮</h3><b>10 years</b><br/><sub>of mathematics olympiads</sub></td>
  </tr>
</table>

<br/>

## ✨ About Me

> 🎓 **Mathematics graduate** (B.Sc., University of Dhaka; examinations completed, results pending), starting an M.Sc. in January 2027 and **applying for PhD programs** in mathematics and data science.
>
> 🔭 **Currently working on** a manuscript on wetland loss, amphibian decline and mosquito risk in Dhaka (open dataset on my GitHub), and PhD applications in mathematics and data science.
>
> 👯 **Looking to collaborate on** spectral graph theory, graph coloring and optimization for wireless and space networks; remote-sensing data science; data science, machine learning and scientific machine learning.
>
> 🤝 **Looking for help with** finding PhD supervisors and funding in graph theory, combinatorial optimization and statistical learning.
>
> 🌱 **Currently learning** analytics modeling (Georgia Tech on edX), deep learning and Google Earth Engine.
>
> 💬 **Ask me about** graph coloring, spectral bounds, Python and MATLAB, and mathematics olympiads.
>
> ⚡ **Fun fact** I have competed in mathematics olympiads for ten years, from 2016 to 2026.

<br/>

## 🎯 Research Focus

<table>
  <tr>
    <td width="33%" valign="top">

**🕸️ Graph theory and optimization**<br/>
Spectral bounds on the chromatic number, graph coloring, integer programming, branch-and-cut

</td>
    <td width="33%" valign="top">

**📡 Networks and resource allocation**<br/>
5G channel planning, deep-space link scheduling, conflict graphs

</td>
    <td width="33%" valign="top">

**🌍 Data science and ML**<br/>
Remote sensing (Sentinel-2, JRC), landscape metrics, Random Forest, statistical learning

</td>
  </tr>
</table>

<br/>

## 🚀 Featured Work

### 🧩 Undergraduate Thesis
**A Unified Spectral Graph Coloring Framework for Static and Dynamic Resource Allocation**

`MTH 490` · `University of Dhaka` · `Supervisor: Prof. Dr. Salma Nasrin` · `2026`

Graph-coloring solvers start from a first lower bound of **2 colors** whatever the graph. This thesis explains why, repairs it with one eigenvalue-based cut, proves exactly when the repair helps, and applies it to 5G channel planning.

| 6 of 11 | 188 vs 221 | 18 of 21 | +20.3% |
| :---: | :---: | :---: | :---: |
| benchmark graphs: root gap closed completely | extra colors, Eigen-DSATUR vs DSATUR best-of-4 (750 graphs, p ≈ 0.0008) | 5G plans proved optimal | throughput over sequential greedy |

<details>
<summary><b>Read the details</b></summary>

<br/>

| | |
| :--- | :--- |
| **Problem** | The LP root bound of the standard assignment integer program is exactly **2** for every graph (proved). On 11 benchmark graphs (30 to 64 vertices, χ = 3 to 9, proved with CP-SAT) the solver's first bound was 2 on all of them. |
| **Method** | One added cut Σ<sub>f</sub> y<sub>f</sub> ≥ L, with L a Hoffman, Bilu or clique lower bound, lifts the root bound to max{2, L} without losing any valid coloring. **Eigen-DSATUR** breaks DSATUR ties with Perron or Fiedler eigenvector entries. |
| **Theory** | A dichotomy theorem: if L = χ the cut certifies optimality at the root, otherwise it prunes nothing the bound had not already pruned. Extended to four further coloring rules; corrected a commonly quoted normalized-Laplacian bound (5-cycle counterexample). |
| **Results** | Eigen-DSATUR is not significant on DIMACS (p = 0.18). In 21 simulated 50-cell 5G deployments, 18 plans were proved optimal; throughput rose 20.3% over sequential greedy and 2.3% over DSATUR. |
| **Honest limit** | The spectral bound never beat the clique bound on random or DIMACS graphs, and is reported as such. |

</details>

<br/>

### 🛰️ Preprint
**Resilient Spectrum Scheduling for Colocated Space Networks**

[![arXiv](https://img.shields.io/badge/arXiv-2608.14755-2A9D8F?logo=arxiv&logoColor=white)](https://arxiv.org/abs/2608.14755) `Supervisor: Prof. Md Kamrujjaman` · `14 August 2026`

Deep Space Network handovers cost 4 to 8 minutes of carrier-lock reacquisition each, causing telemetry blackouts on cislunar flights.

- Modeled handover sequences as **perfect interval conflict graphs**, making channel assignment an optimal coloring problem; one reserve channel (k = 4) allows static offline preallocation with no transponder retuning.
- Built a **Robust Space Communication Graph (R-SCG)** (four channels survive any single node failure), added O(1) amortized distributed recoloring with **Random Forest** predictive reassignment, and showed the joint ground–space graph stays **chordal** (3 + c channels for c assets).
- A 10-day orbital simulation recovered **up to 2.7 hours** of telemetry over reactive handover.

<br/>

### 🌿 Manuscript in preparation
**Multidecadal Wetland Loss Triggers Landscape Percolation Collapse, Amphibian Extirpation, and Vector Mosquito Release in Greater Dhaka, Bangladesh**

[![Dataset](https://img.shields.io/badge/Open%20Dataset-Loss--of--Wetland--Ecosystem-6BBFB8?logo=github&logoColor=white)](https://github.com/esratsharmi/Loss-of-Wetland-Ecosystem)

Satellite water mapping, landscape fragmentation metrics, amphibian occurrence records and dengue surveillance for the 304 km² Dhaka city-corporation area.

| Indicator | Result |
| :--- | :--- |
| Surface water, JRC Global Surface Water (30 m) | 82.9 km² (2000) → 24.3 km² (2021), **−70.7%** |
| Surface water, Sentinel-2 dry season (MNDWI and AWEI) | 12.2 km² (2020) → 9.2 km² (2025) |
| Largest-patch index of water | 18.9% → 0.8% |
| Amphibian specialist share of records | 88.9% (1945–58) → 19.0% (2017–26) |

<br/>

## 🛠️ Skills

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=for-the-badge&logo=mathworks&logoColor=white)
![Mathematica](https://img.shields.io/badge/Mathematica-DD1100?style=for-the-badge&logo=wolframmathematica&logoColor=white)
![Fortran](https://img.shields.io/badge/Fortran-734F96?style=for-the-badge&logo=fortran&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white)
![Google Earth Engine](https://img.shields.io/badge/Earth%20Engine-4285F4?style=for-the-badge&logo=googleearth&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![SPSS](https://img.shields.io/badge/SPSS-052FAD?style=for-the-badge)
![Jamovi](https://img.shields.io/badge/Jamovi-2F6FAB?style=for-the-badge)

*spectral graph theory · graph coloring · integer and linear programming · Monte Carlo simulation · Random Forest · neural networks · remote sensing*

</div>

<br/>

## 🎓 Education

| When | What |
| :--- | :--- |
| **Jan 2027** | **M.Sc. in Mathematics**, University of Dhaka (commencing) |
| **2022 – 2026** | **B.Sc. in Mathematics**, University of Dhaka (final examinations completed; results pending) |
| 2019, 2021 | SSC and HSC, Cantonment Public School & College, Rangpur |

<details>
<summary><b>📚 Coursework (all required courses completed)</b></summary>

<br/>

- **Analysis and geometry:** Real Analysis I–II, Measure Theory, Functional and Complex Analysis, Topology, Differential Geometry
- **Algebra:** Linear Algebra I–II, Abstract Algebra, Discrete Mathematics, Number Theory
- **Optimization, probability and statistics:** Optimization, Stochastic Optimization, Stochastic Calculus, Probability, Mathematical Statistics, Mathematical Finance
- **Differential equations and modeling:** ODEs I–II, PDEs, Population Dynamics, Mechanics, Fluid Dynamics, Mathematical Methods
- **Computation:** Numerical Analysis I–II, Programming Fundamentals, Math Labs (Mathematica, MATLAB, FORTRAN)

</details>

<details>
<summary><b>📜 Certificates</b></summary>

<br/>

| Date | Certificate |
| :--- | :--- |
| Dec 2026 | Introduction to Analytics Modeling (ISYE6501x), Georgia Tech via edX, MicroMasters in Analytics |
| Sep 2026 | Google Data Analytics Professional Certificate, 9 courses, Coursera |
| Jun 2026 | Neural Networks and Deep Learning, DeepLearning.AI, Coursera |

</details>

<br/>

## 🏆 Honors and Conferences

<details>
<summary><b>Honors and awards</b></summary>

<br/>

| Date | Honor |
| :--- | :--- |
| Nov 2026 | **Certificate of Achievement**, National Undergraduate Women's Mathematics Olympiad 2026 |
| 2026 | **Idea selected for the next phase**, Grameenphone FutureMakers 2026 |
| Sep 2026 | 🏆 **Champion**, Insight 2.0 Datathon 2026 (Team NeurAps), IASDS Students' Club, Institute of Applied Statistics and Data Science, University of Dhaka |
| Feb 2026 | **Special Honour**, International Physics Competition (IPhyC) |
| Dec 2024 | **9th Place**, 15th National Undergraduate Mathematics Olympiad |
| Mar 2023 | **3rd Place**, Math Contest for the International Day of Mathematics |
| Earlier | National Camp Invitee (2017) and Second Runner-Up, Junior (2016, 2017), Bangladesh Mathematical Olympiad; Champion, Intercant Mathematics Olympiad (2018); 1st Place, Rangpur Zila School Science Carnival Math Contest (2018); Achiever, International Youth Math Challenge |

</details>

<details>
<summary><b>Conferences and presentations</b></summary>

<br/>

| Date | Event |
| :--- | :--- |
| Jul 2026 | **ICJR-II**, 2nd International Conference on the July Revolution, University of Dhaka: presented a research paper as author (Certificate of Appreciation) |
| Jul 2026 | **ICATH-LMIC 2026**, University of Dhaka: participant |

</details>

<br/>

## 🤝 Leadership

<details>
<summary><b>Secretary General, Dhaka University Mathematics Network (DU MathNET), 2026 – present</b></summary>

<br/>

- Direct operations and executive committees of a university-wide mathematics student network.
- Plan, budget and run academic seminars, workshops and outreach programs, including the *AI for Career Development* seminar (December 2026).
- Oversee an online resource hub of curated study materials, research updates and events; run member surveys and post-event evaluations.
- Secured funding through partnerships with campus organizations and corporate sponsors.

</details>

<details>
<summary><b>Academic Team Member, Bangladesh Mathematical Olympiad (BdMO), 2022 – 2023</b></summary>

<br/>

- Developed academic content and designed test papers for national mathematics competitions.
- Scored more than 500 problem-solving submissions across five nationwide contests, using LaTeX and analysis tools against quantitative rubrics to identify top performers.

</details>

<br/>

<div align="center">

📫 **Let's connect** · [LinkedIn](https://www.linkedin.com/in/most-esrat-jahan-sharmi-61a960342/) · [Email](mailto:mostesrat-2021112038@math.du.ac.bd) · [arXiv](https://arxiv.org/abs/2608.14755)

*References available on request.*

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:A8DADC,50:2A9D8F,100:0F4C5C&height=110&section=footer" alt="footer" />

</div>
