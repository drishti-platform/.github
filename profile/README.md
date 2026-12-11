<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/drishti-platform/.github/main/profile/brand/lockup-on-dark.svg"><img src="https://raw.githubusercontent.com/drishti-platform/.github/main/profile/brand/lockup-on-light.svg" alt="Drishti: Any data. Any domain. One grammar." width="420"></picture></p>

**Drishti is a platform for live, explainable analytics on the data you already have, in any domain.** It connects to data where it
lives, keeps it in one lake, aggregates on demand for any scope and explains every figure: where it came from, how it was calculated
and why it moved. What makes it different:

- **Screens are described, not coded.** A screen is a Sutra, written in Rachana's language and painted by Elements (grid with pivot, charts, maps, live tables).
- **GenUI that is safe.** An AI assistant writes a Sutra through MCP tools; Rachana checks it and Elements draws it. Nothing generated runs.
- **Everything specific to a field is a module or an application.** Banking risk is the first application, not the definition of the platform; genomics runs on the same framework with no finance in it.
- **The parts stand alone.** Rachana, Elements, Lake and Tools work in your own applications, for example Rachana and Elements in a Flask or FastAPI app.

### Get started

The current release is **i10a**, the structure release. Clone every product at its release tag and build:

```bash
git clone https://github.com/drishti-platform/drishti-platform.git
cd drishti-platform
python clone_all.py --release i10a --parent <folder>    # every product at its i10a tag
python build_all.py --release i10a --parent <folder>    # builds them in order
```

Requirements: JDK 21 and Python 3.10 or newer; no Maven install is needed (each repository carries its wrapper). `clone_all.py` also takes
`--application <name>` for one application and its framework release, and `make_bundle.py` builds a source bundle. Versions of every
release are in the index repository's `COMPATIBILITY.md`. The repositories are proprietary: cloning needs access to them.

### Products

| Product | What it is |
|---|---|
| [**Drishti**](https://github.com/drishti-platform/drishti) | the framework: server, console, modules, connectors and lakes, cluster, pivot and BI, roles, masks, four eyes and audit |
| [**Drishti Rachana**](https://github.com/drishti-platform/drishti-rachana) | the Sutra language, its compiler (Java, JavaScript and Python), fragment libraries, the Data Protocol and Studio |
| [**Drishti Elements**](https://github.com/drishti-platform/drishti-elements) | plain JavaScript libraries for data-heavy screens: grid with pivot, charts, maps, inputs, live updates, the Sutra painter |
| [**Drishti Lake**](https://github.com/drishti-platform/drishti-lake) | one storage API over Delta, Iceberg, files and memory, with a parity test kit |
| [**Drishti Tools**](https://github.com/drishti-platform/drishti-tools) | shared, domain-free Java utilities |
| [**Drishti Engine**](https://github.com/drishti-platform/drishti-engine) | the engine API and kit up to i9f; from i10 it lives in Drishti API (this repository is kept for i9f and earlier) |
| [**Drishti API**](https://github.com/drishti-platform/drishti-api) | how to extend Drishti in one place: the module API, the engine API and kit, the HTTP surface and the Python client (0.9.0; API 1.0 follows) |
| [**Drishti Platform Engines**](https://github.com/drishti-platform/drishti-platform-engines) | the first-party platform engines: capacity, genomics workbench, indicators, query and Python |
| [**Drishti Risk**](https://github.com/drishti-platform/drishti-risk) | market and counterparty credit risk as engines (VaR, expected shortfall, exposure, FRTB-SA, SIMM), one JAR for any host |
| [**Drishti AI**](https://github.com/drishti-platform/drishti-ai) | model providers, guards, the MCP client and tool packs in one optional add-on, outside the kernel since i10a |
| [**drishti-platform**](https://github.com/drishti-platform/drishti-platform) | the index: compatibility table, clone and build scripts, source bundles |

### Applications

| Application | What it is |
|---|---|
| [**Drishti Banking**](https://github.com/drishti-platform/drishti-banking) | market and counterparty risk and the trading-system source modules, on the framework with Drishti Risk |
| [**Drishti Genomics**](https://github.com/drishti-platform/drishti-genomics) | variants, genes, samples and cohorts, built on the framework's Module SDK alone |
| [**Drishti GenUI sample**](https://github.com/drishti-platform/drishti-genui-sample) | a standalone FastAPI application: ask a question, an agent writes a Sutra, the page paints a live dashboard |
| [**Drishti Rūpaka**](https://github.com/drishti-platform/drishti-rupaka) | BI and GenBI on Sutra, installed as a module; the Analytics engine computes on the server |

### Modules

[**Drishti Modules**](https://github.com/drishti-platform/drishti-modules) holds the first-party `.dmod` modules that applications install
alongside their own, for domains such as geography and energy markets. Some modules are built and others are documents only; each
module's README says which. Modules use the framework; the framework never depends on them.

### Current release

| Release | Tools | Rachana | Lake | Elements | API | AI | Platform engines | Drishti |
|---|---|---|---|---|---|---|---|---|
| **i10a** (2026-12-11) | 1.2.0 | 1.7.0 | 0.9.5 | 3.8.1 | 0.9.0 | 0.9.0 | 0.2.0 | `v2.9.11.i_10a` |

Applications on i10a: **Drishti Banking 1.1.0** (requires Drishti Risk 0.2.5), **Drishti Rūpaka 0.9.0**, **Drishti Genomics 0.1.2**.
GenUI sample: **1.2.2**. The [i10a release](https://github.com/drishti-platform/drishti-platform/releases/tag/i10a) carries source bundles
and a Windows wheel pack. Group ids and packages are now `com.ash.drishtiplatform.<product>`.

### What's next

i10b brings the analytics function work: report folding into Sutra, linked and live pages, large-data charts, models over outside
data, and the Simple and Simple Dark themes. API 1.0 follows.

<sub>Proprietary software. © 2026 Ashutosh Sinha. All rights reserved.</sub>
