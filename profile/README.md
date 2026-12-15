<div align="center">

<a href="https://www.quspect.com/en/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/quspect-wordmark-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="./assets/quspect-wordmark-light.png">
    <img alt="QuSpect" src="./assets/quspect-wordmark-light.png" width="360">
  </picture>
</a>

<br>

<h3>AI × Quantum — Agents, Tools &amp; SDKs for Scientific Discovery</h3>

<p>
  <strong>Explore. Build. Verify.</strong>
  <br>
  <sub>量观知元 · 始于量子，面向物理世界的科研智能基础设施</sub>
</p>

<p>
  <a href="https://www.quspect.com/en/"><img src="https://img.shields.io/badge/Website-quspect.com-337FFE?style=flat-square&labelColor=0D1117" alt="Website"></a>
  <a href="https://qupai.quspect.com"><img src="https://img.shields.io/badge/Platform-QuPai-337FFE?style=flat-square&labelColor=0D1117" alt="QuPai Platform"></a>
  <a href="https://quspect.readthedocs.io/en/latest/"><img src="https://img.shields.io/badge/Docs-QuSpect%20SDK-337FFE?style=flat-square&labelColor=0D1117" alt="SDK Docs"></a>
  <a href="https://pypi.org/project/quspect/"><img src="https://img.shields.io/badge/PyPI-quspect-1F2937?style=flat-square&labelColor=0D1117" alt="PyPI"></a>
  <a href="https://www.npmjs.com/package/@quspect/qupilot"><img src="https://img.shields.io/badge/npm-%40quspect%2Fqupilot-1F2937?style=flat-square&labelColor=0D1117" alt="npm"></a>
</p>

</div>

---

**QuSpect (量观知元)** builds AI infrastructure for quantum research and physical experimentation—bringing theoretical modeling, simulation, and real-hardware execution into a unified, verifiable workflow.

## Platform Architecture

<div align="center">
  <img src="./assets/qupai-architecture-en.png" alt="QuPai 5-Layer Platform Architecture" width="640">
</div>

<br>

| Layer | Modules | Overview |
| :--- | :--- | :--- |
| **L5 · Apps** | **AutoLab** · **AutoSolver** | Autonomous experimental workflows and hybrid classical–quantum problem solving |
| **L4 · Core** | **Gateway** · **Harness** · **Console** · **InstruCore** | Unified agent runtime, multi-vendor instrument control, and safety-gated execution |
| **L3 · Data** | **Knowledge** · **Memory** · **Database** | Traceable links between experimental conditions, measurements, and laboratory context |
| **L2 · Compute** | **LLM** · **SDK** · **Twin** | Foundation model reasoning, quantum SDK execution, and digital-twin rehearsal |
| **L1 · Infra** | **GPU** · **QPU** · **CPU** | Heterogeneous classical and quantum hardware orchestration |
| **RSI** | **Closed-Loop Learning** | Converts validated workflows and experimental outcomes into reusable skills |

## Open Source & Research

### Developer Tools & Plugins

| Repository | Description | Links |
| :--- | :--- | :--- |
| **[quspect](https://github.com/QuSpect/quspect)** | Python &amp; C++ quantum computing SDK for circuit design, visualization, simulation, compilation, and exact adjoint gradients | [Docs](https://quspect.readthedocs.io/en/latest/) · [PyPI](https://pypi.org/project/quspect/) |
| **[qupai-plugins](https://github.com/QuSpect/qupai-plugins)** | **QuPilot** — local quantum circuit design, simulation, and optimization plugin for Claude Code, Codex, and DeepSeek Harness Web | [npm](https://www.npmjs.com/package/@quspect/qupilot) |
| **[qupai-lab-plugin](https://github.com/QuSpect/qupai-lab-plugin)** | **QuPai Lab** plugin &amp; Python SDK for connecting coding agents to laboratory instruments with safety checks | [Guide](https://github.com/QuSpect/qupai-lab-plugin#readme) |
| **[qupai-desktop](https://github.com/QuSpect/qupai-desktop)** | QuPai desktop beta downloads for macOS and Windows | [Downloads](https://github.com/QuSpect/qupai-desktop) |

### Benchmarks, Datasets &amp; Publications

| Repository | Description |
| :--- | :--- |
| **[quspect-compiler-benchmark](https://github.com/QuSpect/quspect-compiler-benchmark)** | Reproducible benchmark circuits, compiled outputs, and evaluation scripts for the QuSpect circuit compiler |
| **[arxiv-circuits](https://github.com/QuSpect/arxiv-circuits)** | 55 OpenQASM 2.0 quantum circuits extracted gate by gate from 41 arXiv `quant-ph` papers |
| **[Agent-Guided-Quantum-MLLM](https://github.com/QuSpect/Agent-Guided-Quantum-MLLM)** | Agent-guided discovery and reproducible evaluation of quantum replacements for multimodal LLMs |

## Quick Start

```bash
# Install the QuSpect quantum SDK
pip install quspect

# Install QuPilot for Claude Code, Codex, or DeepSeek Harness Web
npx @quspect/qupilot@latest install claude
```

## Connect

[Website (中文)](https://www.quspect.com) · [Website (EN)](https://www.quspect.com/en/) · [QuPai Platform](https://qupai.quspect.com) · [Case Studies](https://www.quspect.com/en/cases) · [Documentation](https://www.quspect.com/en/docs) · [Lab Partnerships](https://www.quspect.com/en/partners) · [Careers](https://www.quspect.com/en/careers)
