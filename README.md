<h1 align="center">Ishan Raj Singh</h1>

<p align="center">
  Software engineer working on LLM agents and open-source machine learning libraries
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/ishan-raj-singh"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:srajishan21@gmail.com"><img src="https://img.shields.io/badge/Email-333333?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://leetcode.com/u/GHogbw8bJn"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=black" alt="LeetCode"></a>
</p>

## About

I build AI applications and contribute to the open-source tools behind them. My work ranges from numerical code in machine learning libraries to LLM agents, AI security, compilers and developer tools.

## Highlights

- **[19 merged pull requests](https://github.com/search?q=author%3Aishanrajsingh+-org%3Aopencodeiiita+-user%3Aishanrajsingh+is%3Apr+is%3Amerged&type=pullrequests) in established open-source projects**, including projects from Google and Microsoft
- **Rank 1 in OpenCode '25**, the month-long open-source event by GeekHaven, IIIT Allahabad, with [about 200 merged pull requests](https://github.com/search?q=author%3Aishanrajsingh+org%3Aopencodeiiita+is%3Apr+is%3Amerged&type=pullrequests) across more than 25 repositories

## AI and machine learning

- **ML libraries:** fixed gradients in JAX that overflowed or lost precision in float16, the kind of low-precision arithmetic used to train and run models
- **LLM agents:** fixed how Microsoft Agent Framework loads tools from MCP servers
- **Decision models:** built Kintsugi, an agent that decides when to retry a failed payment. In simulation, it recovered 15% more net value than a rule-based policy
- **Learning from few labels:** built Five Shelves, which finds empty shop shelves from sales data. It learns from later sales as well as staff answers, so it can start before anyone has labelled anything
- **AI security:** built Data Sentry, a gateway that checks prompts for sensitive data and injection attempts, controls access to retrieved documents and scans model responses
- **Computer vision:** built a [CNN in PyTorch](https://github.com/opencodeiiita/Celestial_Vision/pull/139), [class balancing with data augmentation](https://github.com/opencodeiiita/Celestial_Vision/pull/151) and [ensembles on ResNet50 embeddings](https://github.com/opencodeiiita/Celestial_Vision/pull/166) to classify astronomical images

## Merged open-source contributions

| Project | Contributions |
|---|---|
| **JAX (Google)** | Prevent overflow in the gradients of `xlogy` and `xlog1py` ([#43260](https://github.com/jax-ml/jax/pull/43260)), keep the `rsqrt` gradient correct in float16 ([#43293](https://github.com/jax-ml/jax/pull/43293)) |
| **Magika (Google)** | Fix the Rust documentation build ([#1167](https://github.com/google/magika/pull/1167)) |
| **Agent Framework (Microsoft)** | Prevent duplicate MCP tools and prompts, which caused API errors ([#1890](https://github.com/microsoft/agent-framework/pull/1890)) |
| **Matplotlib** | Fix `get_clim` on a plain `ScalarMappable` ([#32738](https://github.com/matplotlib/matplotlib/pull/32738)) |
| **SymPy** | Fix `get_subset_from_bitstring` ([#31668](https://github.com/sympy/sympy/pull/31668)) |
| **QuTiP** | Tolerance for `isdiag` ([#3159](https://github.com/qutip/qutip/pull/3159)), relative target tolerance ([#3160](https://github.com/qutip/qutip/pull/3160)), product of two diagonal-format matrices ([#3162](https://github.com/qutip/qutip/pull/3162)) |
| **pvlib** | Fix a division by zero in `masking_angle_passias` ([#3009](https://github.com/pvlib/pvlib-python/pull/3009)) |
| **P4 compiler** | Accept relative paths to back-end binaries ([#6068](https://github.com/p4lang/p4c/pull/6068)), check the execute bit when looking up binaries ([#6070](https://github.com/p4lang/p4c/pull/6070)) |
| **P4 software switch** | Fix a `table_modify` crash ([#1528](https://github.com/p4lang/behavioral-model/pull/1528)), reject out-of-range values ([#1538](https://github.com/p4lang/behavioral-model/pull/1538)) |
| **P4 packet test framework** | ICMPv6 checksum ([#303](https://github.com/p4lang/ptf/pull/303)), packet masks ([#304](https://github.com/p4lang/ptf/pull/304)), TCP flags ([#307](https://github.com/p4lang/ptf/pull/307)), UDP ports ([#312](https://github.com/p4lang/ptf/pull/312)) |
| **OneBusAway** | Correct interpolated bus stop times in `go-gtfs` ([#248](https://github.com/OneBusAway/go-gtfs/pull/248)) |

## Projects

| Project | Description | Built with |
|---|---|---|
| [**Five Shelves**](https://github.com/ishanrajsingh/five-shelves) | Tells each shop which five shelves to check for missing stock, and learns from the answers and from evening sales. Tested on real grocery sales, 57 in 100 checks found an empty shelf, against 44 for the usual rule. [Live demo](https://fiveshelves-demo.wonderfulmoss-7886499c.centralindia.azurecontainerapps.io/) | Python, scikit-learn, PostgreSQL, FastAPI, Docker, Azure |
| [**Slow Query Guard**](https://github.com/ishanrajsingh/slow-query-guard) | Forecasts the date a database query will become too slow, and suggests an index. In tests on synthetic data, it caught 36 of 40 slow queries ahead of time. [Live demo](https://slowguard-demo.mangosky-ab7211eb.centralindia.azurecontainerapps.io/) | Python, PostgreSQL, FastAPI, Docker, Azure |
| [**Kintsugi**](https://github.com/ishanrajsingh/kintsugi) | Agent that recovers failed payments by choosing the action with the highest expected value. Made for the Razorpay AI Buildathon 2026. | Python, scikit-learn, LLMs |
| [**Data Sentry**](https://github.com/ishanrajsingh/data-sentry-company-demo) | Prototype of an AI security gateway for LLM applications. [Live demo](https://frontend-xi-lac-99.vercel.app) | Python, FastAPI, React, MongoDB |
| [**AI Onboarding Engine**](https://github.com/ishanrajsingh/AI-Onboarding-Engine) | Compares a resume with a job description and builds a learning path for the missing skills. | Python, FastAPI, Llama 3.3 |

## GitHub activity

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=ishanrajsingh&theme=github_dark" alt="Contributions in the last year"><br>
  <img height="200" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=ishanrajsingh&theme=github_dark" alt="Commits, pull requests, issues and stars">
  <img height="200" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=ishanrajsingh&theme=github_dark" alt="Top languages by commit">
</p>

## Tools

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![JAX](https://img.shields.io/badge/JAX-5E97F6?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![P4](https://img.shields.io/badge/P4-5C2D91?style=flat-square)
![eBPF](https://img.shields.io/badge/eBPF-F2A900?style=flat-square&logo=ebpf&logoColor=black)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
