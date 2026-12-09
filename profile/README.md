<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/drishti-platform/.github/main/profile/brand/lockup-on-dark.svg"><img src="https://raw.githubusercontent.com/drishti-platform/.github/main/profile/brand/lockup-on-light.svg" alt="Drishti: Any data. Any domain. One grammar." width="420"></picture></p>


**Live, explainable analytics on the data you already have.** Drishti connects to data where it lives, keeps it in one lake,
aggregates it on demand for any scope and explains every figure: where it came from, how it was calculated and why it moved. Screens
are described, not coded: Rachana's Sutras painted by Elements' grid, pivot, charts and maps give BI-style dashboards and safe GenUI
(an AI writes a Sutra through MCP tools; nothing generated runs). Rachana, Elements, Lake and Tools also work on their own in your
applications, for example Rachana and Elements in a Flask or FastAPI app. Everything specific to a field (banking risk, capital markets, economics, genomics) comes as
a module.

### Get it

- **New on Windows?** `START_HERE_WINDOWS.pdf` at the top of the source zip: seven plain steps.
- **Everything in one download:** [Releases of the index repository](https://github.com/drishti-platform/drishti-platform/releases) →
  `drishti-platform-<release>-source.zip` (every product at its release tag, `build_all.py`, checksums) and `pom.xml`.
- **With git:** `python clone_all.py --release i9f --parent <folder>` from [drishti-platform](https://github.com/drishti-platform/drishti-platform).
- **Build everything in order:** `mvn` in the parent folder (the platform `pom.xml`), or `python build_all.py`. JDK 21 and Python 3.10+.

### The products

| Product | What it is |
|---|---|
| [**Drishti**](https://github.com/drishti-platform/drishti) | the framework: server, console, modules, connectors and lakes, cluster, Sutras, pivot and BI, roles, masks, four eyes and audit |
| [**Drishti Rachana**](https://github.com/drishti-platform/drishti-rachana) | describe a screen in Sutra, supply the data, get a fast professional UI; the Sutra language, its compiler (Java, JavaScript and Python), fragment libraries, the Data Protocol and Studio |
| [**Drishti Elements**](https://github.com/drishti-platform/drishti-elements) | plain JavaScript libraries for data-heavy screens: grid with pivot, charts and maps, inputs, live updates, the Sutra painter |
| [**Drishti Lake**](https://github.com/drishti-platform/drishti-lake) | one storage API over Delta, Iceberg, files and memory, with a parity test kit |
| [**Drishti Tools**](https://github.com/drishti-platform/drishti-tools) | shared, domain-free Java utilities |
| [**Drishti Engine**](https://github.com/drishti-platform/drishti-engine) | the engine API and kit: engines by contract, proven with a JDK only, and the delivery a host shares |
| [**Drishti Engines**](https://github.com/drishti-platform/drishti-engines) | the platform engines: capacity, genomics workbench, indicators, query and Python |
| [**Drishti Risk**](https://github.com/drishti-platform/drishti-risk) | market and counterparty risk as engines, one JAR for any host, each figure explained |
| [**Drishti AI**](https://github.com/drishti-platform/drishti-ai) | *design; extraction planned in i10.* All AI and MCP in one optional product: model providers, guards, the MCP client and Drishti tool packs, the eval harness; used by Drishti, Rūpaka and GenUI |
| [**drishti-platform**](https://github.com/drishti-platform/drishti-platform) | the index: compatibility table, clone and build scripts, source bundles |

### Applications

| Application | What it is |
|---|---|
| [**Drishti Banking**](https://github.com/drishti-platform/drishti-banking) | the banking application: market risk (VaR, expected shortfall, FRTB SA, SIMM), counterparty exposure and the trading-system source modules (Endur, Calypso, Murex, WSS, SwapOne, ICI) |
| [**Drishti Genomics**](https://github.com/drishti-platform/drishti-genomics) | variants, genes, samples and cohorts, the cohort showcase and the protein workbench, on the framework |
| [**Drishti Rūpaka**](https://github.com/drishti-platform/drishti-rupaka) | *design; build planned in i10.* BI and GenBI on Sutra: describe a dashboard in words or design it on one canvas, computed on the server for very large data, with your own Python and Java functions; a module for any Drishti user and a standalone application |
| [**Drishti GenUI**](https://github.com/drishti-platform/drishti-genui-sample) | the sample application for generative UI: ask a question, an agent writes a Sutra, and the page paints a live dashboard |

### Modules

Business modules that any application installs alongside its own. Each is a `.dmod` package with its own version, a README,
GUIDE and DATA_GUIDE (the Delta tables it needs) and its list of commands. Modules use the framework; the framework never depends
on them.

| Repository | What it is |
|---|---|
| [**Drishti Modules**](https://github.com/drishti-platform/drishti-modules) | the module catalogue: geography, energy markets, IT operations, retail, climate, supply chain, workforce, public finance, healthcare (clinical trials, hospital and lab operations, public health), insurance, and finance and financial crime in progress |

### Current release

| Release | Tools | Rachana | Lake | Elements | Engine | Risk | Drishti |
|---|---|---|---|---|---|---|---|
| **i9f** | 1.1.0 | 1.6.1 | 0.9.4 | 3.8.0 | 0.1.3 | 0.2.4 | `v2.9.11.i_9f` |

Applications on i9f: **Drishti Banking 1.0.0** (with Drishti Risk 0.2.4) and **Drishti Genomics 0.1.1**. Separately: **Drishti GenUI 1.2.1**, the [sample application](https://github.com/drishti-platform/drishti-genui-sample) for generative UI.

<sub>Proprietary software. © 2026 Ashutosh Sinha. All rights reserved.</sub>
