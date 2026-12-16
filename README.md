<p align="center">
  <img src="https://www.paradoxailab.com/favicon.svg" width="96" alt="ParadoxAI Lab logo">
</p>

<h1 align="center">ParadoxAI Lab</h1>

<p align="center">
  <b>The operating system for the physical world.</b><br>
  Open world models that forecast how the physical world behaves: air quality, weather and traffic, starting with India.
</p>

<p align="center">
  <a href="https://paradoxailab.com"><img src="https://img.shields.io/badge/Website-paradoxailab.com-111111?style=for-the-badge" alt="Website"></a>
  <a href="https://atlaswebapp.paradoxailab.com"><img src="https://img.shields.io/badge/Atlas-Live%20%26%20free-2f9e44?style=for-the-badge" alt="Atlas live"></a>
  <a href="https://huggingface.co/PARADOXAIlabs"><img src="https://img.shields.io/badge/Hugging%20Face-ParadoxAI%20Lab-f6c700?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face"></a>
</p>

<p align="center">
  <a href="https://discord.gg/t5wuqGX2me"><img src="https://img.shields.io/badge/Discord-ParadoxAI%20Lab-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://paradoxailab.medium.com"><img src="https://img.shields.io/badge/Medium-ParadoxAI%20Lab-000000?logo=medium&logoColor=white" alt="Medium"></a>
  <a href="https://x.com/paradoxailab"><img src="https://img.shields.io/badge/X-%40paradoxailab-000000?logo=x&logoColor=white" alt="X"></a>
  <a href="https://www.linkedin.com/company/paradoxai-lab/"><img src="https://img.shields.io/badge/LinkedIn-ParadoxAI%20Lab-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://www.youtube.com/@paradoxailab"><img src="https://img.shields.io/badge/YouTube-%40paradoxailab-FF0000?logo=youtube&logoColor=white" alt="YouTube"></a>
  <a href="https://www.instagram.com/paradoxailab/"><img src="https://img.shields.io/badge/Instagram-%40paradoxailab-E4405F?logo=instagram&logoColor=white" alt="Instagram"></a>
  <a href="https://paradoxailab.substack.com"><img src="https://img.shields.io/badge/Substack-ParadoxAI%20Lab-FF6719?logo=substack&logoColor=white" alt="Substack"></a>
  <a href="https://www.reddit.com/user/paradoxailab/"><img src="https://img.shields.io/badge/Reddit-u%2Fparadoxailab-FF4500?logo=reddit&logoColor=white" alt="Reddit"></a>
  <a href="https://join.slack.com/t/paradoxai-lab/shared_invite/zt-4kth91hbk-PdMxwFvLgVUwtmYfKHtGzg"><img src="https://img.shields.io/badge/Slack-ParadoxAI%20Lab-4A154B?logo=slack&logoColor=white" alt="Slack"></a>
  <a href="mailto:info@paradoxailab.com"><img src="https://img.shields.io/badge/Email-info%40paradoxailab.com-555555?logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

## 🌍 What we do

Every physical system on Earth, from traffic to rainfall to supply lines, is a forecasting problem. We build **one family of open world models** that predicts how it will behave, and we **score every forecast against what then happens, in public**.

Not a map and not a dashboard: one live, open model of how the physical world moves, that cities, governments and industry can ask questions of, and trust the answers.

| Domain | Status | What it forecasts |
|---|---|---|
| 🌫️ Air | Built | Station-level PM2.5, 24 hours ahead |
| 🌡️ Weather | Built | 0–24 h station weather |
| 🚦 Traffic | Built | Next-hour traffic, and what-if before it happens |
| 🌧️ Water | Next | Rainfall, rivers and the monsoon |
| 🏙️ Land | In development | Buildings, roads and every change since 2014 |
| 🛰️ Space | Live in Atlas | Aircraft, ships and satellites on one live globe |

## 🧠 Our models

Compact, trained only on real sensor data, and **grown, not restarted**: each generation starts from the last and must beat it on the same frozen tests before it ships.

| Model | Parameters | What it does | Headline result |
|---|---|---|---|
| **Atlas-100M** | 98.6M | Weather, air quality and traffic in one model | Wins 100/100 weather comparisons against ten zero-shot opponents |
| **Atlas-5K** | 0.97M · 9.64M · 24.1M | 24 h station weather (WEATHER-5K, 709 stations) | 50/50 paired wins against nine foundation-model configurations |
| **Atlas-India** | 0.97M | 24 h PM2.5 across 14 Indian networks, 263 stations | 6.1% lower error than Google's TimesFM 2.5 |
| **Atlas-Earth-10M** | 9.9M | One model of seven Earth elements | 155 WIN · 33 TIE · 48 LOSS on 2025, losses published |
| **PWM-Dyn** | ≈0.3M | Traffic and rainfall dynamics | Best on 4 of 6 traffic networks on ParadoxBench |
| **Atlas 250M** | 250M | Next generation | ⏳ In training |

**73 models in seven families**, weights on [Hugging Face](https://huggingface.co/PARADOXAIlabs), code and every result in [paradox-world-model](https://github.com/paradoxailab/paradox-world-model).

### 📊 WEATHER-5K, 24 h ahead (2023 test, lower is better)

| # | Model | Params | Error E |
|---|---|---|---|
| 1= | **Atlas-5K 25M (ours)** | 24.1M | **0.2742** |
| 1= | **Atlas-100M (ours)** | 98.6M | **0.2742** |
| 3 | Atlas-5K 10M (ours) | 9.64M | 0.2770 |
| 4 | Atlas-5K v2c (ours) | 0.97M | 0.2822 |
| 5 | TimesFM 3.0 (Google) | 0.3B | 0.3303 |
| 6 | Chronos-2 multivariate (Amazon) | 120M | 0.3313 |
| 9 | TimesFM 2.5 (Google) | 200M | 0.3355 |

<sub>Foundation models run zero-shot with 512 h of history; Atlas uses 48. Full table, conditions and losses: [paradox-world-model](https://github.com/paradoxailab/paradox-world-model).</sub>

## 🏆 Benchmarks

We publish our own open leaderboards and enter other groups' benchmarks under their rules: **[atlas-benchmarks](https://github.com/paradoxailab/atlas-benchmarks)** — ParadoxBench (traffic and rainfall, incl. real sensor outages), PIAB (India PM2.5, 263 stations), Atlas World Dynamics 2025 (Earth system vs ECMWF, NOAA, CAMS) and Atlas-WX 2025 (8,791 stations). Anyone can submit.

| External benchmark | Our entry | Status |
|---|---|---|
| [WEATHER-5K](https://github.com/taohan10200/WEATHER-5K) | Atlas-5K 25M: below every model on their public leaderboard at 24 h | [submitted](https://github.com/taohan10200/WEATHER-5K/issues/6) |
| [GIFT-Eval](https://github.com/SalesforceAIResearch/gift-eval) | Atlas-TS (trained per dataset) | pre-registered, running |
| [WeatherReal](https://github.com/microsoft/WeatherReal-Benchmark) | Atlas-WX | planned |

## 🛰️ Atlas: a live digital twin of India

**Atlas 1.16 is live and free in your browser → [atlaswebapp.paradoxailab.com](https://atlaswebapp.paradoxailab.com)**

- **Six workspaces:** Global · National · City · Monitor · Simulation · Assistant
- **Simulation Studio** for what-if scenarios
- **Atlas API** with 160 endpoints · [docs](https://www.paradoxailab.com/docs.html)

## 📄 Research

- **Beyond Scaling**: the limits of compute-centric AI and the case for world models (39-page thesis) · [PDF](https://www.paradoxailab.com/docs/beyond-scaling.pdf)
- **When Does a Small Sensor-Only Model Beat Time-Series Foundation Models?** Pre-registered evaluation on Indian air quality · [PDF](https://www.paradoxailab.com/docs/atlas-india-air-quality.pdf)
- **Atlas-F**: pre-registered PM2.5 forecasting across India · [PDF](https://www.paradoxailab.com/docs/atlas-f-india-pm25.pdf)
- **Grow, Don't Restart**: compact station world models grown from 1M to 24M parameters · [PDF](https://www.paradoxailab.com/docs/atlas-5k-grow-dont-restart.pdf)
- **PWM-W**: a small station-graph world model for 0–24 h weather in North India · [PDF](https://www.paradoxailab.com/docs/pwm-w-india-v0.3-v0.9.pdf)

All papers: [paradoxailab.com/research](https://www.paradoxailab.com/research.html) · [Zenodo](https://zenodo.org/records/24370660)

## 🔬 How we work

- ✅ **Pre-registered:** every rule and prediction is committed before the run it governs
- ✅ **Copied, not typed:** every number comes from a result file
- ✅ **We publish the losses too:** sea-level pressure, traffic against specialists, transfer to Maharashtra and Karnataka are all written down next to the wins
- ✅ **Open:** weights, code and benchmarks under Apache-2.0

## 🏛️ Recognition

DPIIT-recognised startup under Startup India (DIPP269250) · StartinUP, Government of Uttar Pradesh · Incubated at Awadh Incubation Foundation, Lucknow · NVIDIA Inception member

## 💼 We're hiring

**Founding AI/ML Engineer** and **Marketing & Sales Head**, full-time, India, working directly with the founders → [paradoxailab.com/careers](https://www.paradoxailab.com/careers.html)

## 🤝 Join the community

| | |
|---|---|
| 💬 Discord | [ParadoxAI Lab community](https://discord.gg/t5wuqGX2me) |
| ✍️ Medium | [ParadoxAI Lab on Medium](https://paradoxailab.medium.com) |
| 🧩 Slack | [ParadoxAI Lab workspace](https://join.slack.com/t/paradoxai-lab/shared_invite/zt-4kth91hbk-PdMxwFvLgVUwtmYfKHtGzg) (collaborators & partners) |
| 🤗 Hugging Face | [PARADOXAIlabs](https://huggingface.co/PARADOXAIlabs) |
| 🐦 X | [@paradoxailab](https://x.com/paradoxailab) |
| 💼 LinkedIn | [ParadoxAI Lab](https://www.linkedin.com/company/paradoxai-lab/) |
| ▶️ YouTube | [@paradoxailab](https://www.youtube.com/@paradoxailab) |
| 📸 Instagram | [@paradoxailab](https://www.instagram.com/paradoxailab/) |
| 📰 Substack | [paradoxailab.substack.com](https://paradoxailab.substack.com) |
| 👽 Reddit | [u/paradoxailab](https://www.reddit.com/user/paradoxailab/) |
| 🌐 Website | [paradoxailab.com](https://paradoxailab.com) |
| ✉️ Email | [info@paradoxailab.com](mailto:info@paradoxailab.com) |

## 👥 Founders

**[Aditya Kumar](https://www.linkedin.com/in/aditya-kumar16/)** and **[Anupam Singh](https://www.linkedin.com/in/anupam16singh/)**, co-founders.

---

<p align="center"><i>Building a foundational world model from India → towards the world.</i><br><b>Lucknow, India</b></p>
