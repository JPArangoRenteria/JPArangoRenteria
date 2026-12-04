<h1 align="center">Hola, I'm Juan Pablo 👋</h1>

<p align="center">
  <i>A mathematician turned engineer turned neuroscience data person.</i><br>
  I build the pipelines that help researchers see what's hiding in brain scans and biological signals.
</p>

<p align="center">
  📍 Toronto, Canada &nbsp;·&nbsp; 🇨🇴 Colombian-born &nbsp;·&nbsp; 🗣️ Spanish · English · Français &nbsp;·&nbsp; 🌙 Way too much insomnia
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/juan-pablo-arango-0380b0191/"><img src="https://img.shields.io/badge/LinkedIn-Let's%20talk-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://jparangorenteria.github.io"><img src="https://img.shields.io/badge/Website-jparangorenteria.github.io-1e2327?logo=githubpages&logoColor=white" alt="Website"></a>
  <img src="https://img.shields.io/badge/Open%20to-opportunities-2ea44f" alt="Open to opportunities">
</p>

---

## 🧭 My path (the short version)

I started in **Applied Mathematics at Waterloo**, where I fell for numerical methods, stochastic modelling, and the idea that a good model can say something true about a messy world. I then moved into **Communication Engineering at Carleton** (co-op), which took me into industry and taught me to build software that other people depend on every day.

### 📡 Ericsson: Cloud RAN Systems Designer (intern)

I worked on 5G radio systems, from RF link budgets and TRX architecture to the infrastructure that keeps the software honest.

- **Real-time test dashboard.** I built a live dashboard that pulled git data from the team's current projects and turned it into statistics on test failures. It tied together Jenkins and OpenSearch Dashboards, so engineers could see at a glance what was breaking and where. I took it to a near-finished state during my internship.
- **Infrastructure upkeep.** I maintained Kubernetes and Docker code, plus the CI/CD pipelines the team relied on.

### 🔧 Nokia: Embedded Software Engineer (intern)

- **Embedded C maintenance.** I maintained and optimized embedded C/C++ communication code, cutting latency by 25%.
- **A helper for C programmers.** I built a code-helper tool to make everyday C work easier for the other developers on the team.
- **Testing tools.** I wrote network performance testing tools in Unix environments.

### 🩺 Neurobotx: Full Stack Developer (contract)

I built real-time communication and REST interfaces for a biomedical device.

That last one planted a seed. Signals, graphs, and statistics are the same tools whether you point them at a wireless network or a human brain, so I pointed them at the brain.

## 🛰️ Featured project: LEO satellite network simulator

My Carleton engineering capstone. Instead of simulating one piece of a satellite network, I built the **whole stack from the sky down to the packets**:

```mermaid
flowchart TB
    A["🌍 Orbit simulation<br/>LEO satellites moving over time"] --> B["📶 Layer 1: Physical<br/>RF link budgets"]
    B --> C["🔗 Layer 2: Data link"]
    C --> D["🧭 Layer 3: Network<br/>OSPF routing"]
    D --> E["🤖 ML performance prediction"]
```

- **Orbits.** I simulated satellite orbits so the network's shape changes realistically over time, because in a low-earth-orbit system the links are always moving.
- **OSI layers 1 to 3.** Every layer is modelled in one connected simulation: the physical layer (RF link budget modelling), the data link layer, and the network layer (OSPF routing across the changing topology).
- **Machine learning.** On top of the simulation, I trained models to predict network performance, turning simulated results into something you can forecast.

It's where my math background, my communications training, and my ML interests met.

## 🧠 What I'm doing now

I'm a **Research Analyst at the [Hodaie Lab](https://www.uhn.ca/KrembilResearch)** (Krembil Brain Institute, UHN / University of Toronto), where I build computational pipelines for chronic pain research.

- 🔬 **Tractometry at scale**: automated along-tract analysis of the trigeminal nerve across a **120-patient cohort**, mapping where along a nerve microstructure changes instead of settling for one global average
- 🧲 **7T imaging**: contributing to an ultra-high-field study of the trigeminal nuclei and their connections
- 🧬 **Rare disease, small samples**: built the tractography workflow for a glossopharyngeal neuralgia case series, where the nerve is tiny and sits right next to its neighbours
- 🗺️ **Heatmaps clinicians can read**: turning tract statistics into 3D visualizations for neurosurgical use
- 🤖 **Models with a purpose**: linking imaging features to pain laterality and surgical outcomes, with explainability built in
- 🗄️ **The unglamorous essentials**: helping move the lab's data from DataLad to TrueNAS, and keeping our GitHub repos documented so the next person can reproduce the work without needing me

On the side, at Carleton I work on **graph neural networks + reinforcement learning** for wireless resource scheduling, and on **ML for sleep apnea and hypopnea detection** from physiological signals.

📄 **Output so far:** 2 manuscripts in review and 3 abstracts at the WSSFN 2026 World Congress in Marseille.

## 🛠️ Toolbox

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?logo=jenkins&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)

| | |
|---|---|
| **Neuroimaging** | MRtrix3 · FSL · FreeSurfer · MNE-Python · 3D Slicer · PyRadiomics · SimpleITK |
| **Signals & ML** | Spectral analysis · digital filter design · feature engineering · GNNs · explainable AI |
| **Statistics** | Bayesian hierarchical models · GLMs · permutation tests · nonparametric methods · FDR |
| **Engineering** | C/C++ · embedded systems · CI/CD · Kubernetes · REST APIs · network simulation |
| **Also** | MATLAB · SQL · AWS · Prometheus · Grafana · OpenSearch · DataLad · TrueNAS |

## 📂 Projects worth a look

| Project | What it is |
|---|---|
| [CapstoneProjectSatHalim](https://github.com/JPArangoRenteria/CapstoneProjectSatHalim) | LEO satellite network simulator: orbits, OSI layers 1 to 3, OSPF routing, ML performance prediction |
| [MilitaryBattleVisualization](https://github.com/JPArangoRenteria/MilitaryBattleVisualization) | Data visualization in Python |
| [VotingSystem](https://github.com/JPArangoRenteria/VotingSystem) | Exploring how different voting systems behave, simulator planned |
| [jparangorenteria.github.io](https://jparangorenteria.github.io) | My personal site |

> Most of my current research code touches clinical data, so it lives in private lab repositories. I'm always happy to talk through the methods and design decisions.

## 🤝 Let's work together

I'm looking for roles where **biomedical data, machine learning, and careful engineering** meet: research analyst, data scientist, ML engineer, or computational neuroscience positions. If you have a messy dataset and a question worth asking, I'd love to hear about it.

👉 The best way to reach me is on [LinkedIn](https://www.linkedin.com/in/juan-pablo-arango-0380b0191/) or by [email](mailto:juan.pablo.arango.renteria@gmail.com).

<p align="center"><sub>Built with coffee and a suspicious number of overnight jobs.</sub></p>
