<h1 align="center">Ishan Raj Singh</h1>

<p align="center">
  I fix correctness bugs in scientific computing libraries and compilers.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/ishan-raj-singh"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:srajishan21@gmail.com"><img src="https://img.shields.io/badge/Email-333333?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://leetcode.com/u/GHogbw8bJn"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=black" alt="LeetCode"></a>
</p>

---

### About

Most of my open-source work is in one area: numerical and semantic correctness in
libraries that other people's results depend on. Floating-point edge cases, overflow
in gradient rules, parity reasoning in symbolic algebra, format rounding in a Fortran
compiler, path resolution in a compiler driver.

The work is usually small in diff and specific in reasoning. A typical patch of mine
is a few lines plus a regression test that fails before and passes after, in a project
where I had to read enough of the internals first to be sure the fix is the right one.

I am working toward **Google Summer of Code 2027**, aiming at the scientific Python and
compiler organisations below.

---

### Merged upstream contributions

| Project | Contribution |
|---|---|
| **SymPy** | [#31668](https://github.com/sympy/sympy/pull/31668) — use the loop variable in `get_subset_from_bits` |
| **Matplotlib** | [#32738](https://github.com/matplotlib/matplotlib/pull/32738) — fix `ScalarMappable.get_clim` on a plain `ScalarMappable` |
| **JAX** | [#43293](https://github.com/jax-ml/jax/pull/43293) — keep the `rsqrt` tangent from leaving the float16 range |
| **JAX** | [#43260](https://github.com/jax-ml/jax/pull/43260) — keep the `xlogy` and `xlog1py` pullbacks from overflowing |
| **Microsoft Agent Framework** | [#1890](https://github.com/microsoft/agent-framework/pull/1890) — prevent duplicate MCP tools and prompts |
| **Google Magika** | [#1167](https://github.com/google/magika/pull/1167) — fix the rustdoc nightly build |

### Currently in review

Open pull requests across upstream projects:

- **LFortran** — F-editing rounding from the exact scaled product ([#20011](https://github.com/lfortran/lfortran/pull/20011), [#20012](https://github.com/lfortran/lfortran/pull/20012)), inline comments on OpenMP directive lines ([#20354](https://github.com/lfortran/lfortran/pull/20354)), logical-kind masks in reduction intrinsics ([#20387](https://github.com/lfortran/lfortran/pull/20387)), default integer from `trailz`/`leadz` ([#20388](https://github.com/lfortran/lfortran/pull/20388)), `transfer` of an empty character source ([#20209](https://github.com/lfortran/lfortran/pull/20209))
- **SymPy** — Pauli powers of unknown parity ([#31666](https://github.com/sympy/sympy/pull/31666)), `Pow` postprocessors returning `None` ([#31667](https://github.com/sympy/sympy/pull/31667)), `Prefix.__truediv__` ([#31638](https://github.com/sympy/sympy/pull/31638))
- **P4 Compiler** — relative paths to backend binaries ([#6068](https://github.com/p4lang/p4c/pull/6068)), execute-bit check in the driver's `PATH` lookup ([#6070](https://github.com/p4lang/p4c/pull/6070))
- **SciPy** — upper-tail summation in the noncentral hypergeometric distribution ([#27081](https://github.com/scipy/scipy/pull/27081))
- **JAX** — complex operands in `dot_general` ([#43263](https://github.com/jax-ml/jax/pull/43263)), `hypot` in the `atan` JVP rule ([#43294](https://github.com/jax-ml/jax/pull/43294))
- **Matplotlib** — `pcolormesh` with RGB(A) data and a 2D alpha array ([#32736](https://github.com/matplotlib/matplotlib/pull/32736))
- **PyMC** — batched precision `MvNormal` logp ([#8705](https://github.com/pymc-devs/pymc/pull/8705))
- **scikit-bio** — Newick label quoting ([#2727](https://github.com/scikit-bio/scikit-bio/pull/2727))
- Also: [markitdown](https://github.com/microsoft/markitdown/pull/2999), [fortls](https://github.com/fortran-lang/fortls/pull/579), [gemini-cli](https://github.com/google-gemini/gemini-cli/pull/30686), [python-aiplatform](https://github.com/googleapis/python-aiplatform/pull/7349), [qlib](https://github.com/microsoft/qlib/pull/2024), [Meridian](https://github.com/google/meridian/pull/1056)

I also had **200 pull requests merged** during OpenCode IIITA, across roughly twenty
project repositories.

---

### Projects

| Project | What it is |
|---|---|
| [**kintsugi**](https://github.com/ishanrajsingh/kintsugi) | An expected-value agent for recovering failed payments |
| [**AI Code Debugger**](https://github.com/ishanrajsingh/AI-Code-Debugger-Extension) | A Chrome extension that explains and debugs code in the browser |
| [**data-sentry**](https://github.com/ishanrajsingh/data-sentry-company-demo) | Prototype AI security gateway for inspecting model traffic |
| [**Campus Feud**](https://github.com/ishanrajsingh/Campus-Feud) | Real-time multi-device game show, built in TypeScript |

---

### Tools I work in

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Fortran](https://img.shields.io/badge/Fortran-734F96?style=flat-square&logo=fortran&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

<p align="center">
  <img height="150" src="https://github-readme-stats.vercel.app/api?username=ishanrajsingh&show_icons=true&theme=github_dark&include_all_commits=true&hide_border=true&hide=issues" alt="GitHub stats">
  <img height="150" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ishanrajsingh&layout=compact&theme=github_dark&hide_border=true&langs_count=6" alt="Top languages">
</p>
