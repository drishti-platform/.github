<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/drishti-platform/drishti-platform/main/brand/drishti_logo-on-dark.svg"><img src="https://raw.githubusercontent.com/drishti-platform/drishti-platform/main/brand/drishti_logo-on-light.svg" alt="Drishti" width="160"></picture></p>

<h3 align="center">Any data. Any domain. One grammar.</h3>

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
- **With git:** `python clone_all.py --release i9d --parent <folder>` from [drishti-platform](https://github.com/drishti-platform/drishti-platform).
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
| [**drishti-platform**](https://github.com/drishti-platform/drishti-platform) | the index: compatibility table, clone and build scripts, source bundles |

### Applications

| Application | What it is |
|---|---|
| [**Drishti Banking**](https://github.com/drishti-platform/drishti-banking) | the banking application: market risk (VaR, expected shortfall, FRTB SA, SIMM), counterparty exposure and the trading-system source modules (Endur, Calypso, Murex, WSS, SwapOne, ICI) |
| [**Drishti Genomics**](https://github.com/drishti-platform/drishti-genomics) | variants, genes, samples and cohorts, the cohort showcase and the protein workbench, on the framework |
| [**Drishti GenUI**](https://github.com/drishti-platform/drishti-genui-sample) | the sample application for generative UI: ask a question, an agent writes a Sutra, and the page paints a live dashboard |

### Modules

Business modules that any application adds or removes at run time. Each is a `.dmod` package with its own version, a README,
GUIDE and DATA_GUIDE (the Delta tables it needs) and its list of commands. Modules use the framework; the framework never depends
on them.

| Repository | What it is |
|---|---|
| [**Drishti Modules**](https://github.com/drishti-platform/drishti-modules) | the module catalogue: geography, energy markets, IT operations, retail, climate, supply chain, workforce, public finance, healthcare (clinical trials, hospital and lab operations, public health), insurance, and finance and financial crime in progress |

### Current release

| Release | Tools | Rachana | Lake | Elements | Engine | Risk | Drishti |
|---|---|---|---|---|---|---|---|
| **i9d** | 1.1.0 | 1.5.0 | 0.9.3 | 3.6.0 | 0.1.3 | 0.2.3 | `v2.9.11.i_9d` |

Separately: **Drishti GenUI 1.1.0**, the [sample application](https://github.com/drishti-platform/drishti-genui-sample) for generative UI.

<sub>Proprietary software. © 2026 Ashutosh Sinha. All rights reserved.</sub>
