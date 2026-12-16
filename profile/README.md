<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/drishti-platform/.github/main/profile/brand/lockup-on-dark.svg"><img src="https://raw.githubusercontent.com/drishti-platform/.github/main/profile/brand/lockup-on-light.svg" alt="Drishti: Any data. Any domain. One grammar." width="420"></picture></p>

**Drishti is a platform for live, explainable analytics on the data you already have, in any domain.** It connects to data where it
lives, keeps it in one lake, aggregates on demand for any scope and explains every figure: where it came from, how it was calculated
and why it moved. What makes it different:

- **Screens are described, not coded.** A screen is a Sutra, written in Rachana's language and painted by Elements (grid with pivot, charts, maps, live tables).
- **GenUI that is safe.** An AI assistant writes a Sutra through MCP tools; Rachana checks it and Elements draws it. Nothing generated runs.
- **Everything specific to a field is a module or an application.** Banking risk is the first application, not the definition of the platform; genomics runs on the same framework with no finance in it.
- **Compute stays on the server.** Every figure is computed in Java next to the data, with Python functions, frames larger than memory and a maths library behind it; screens only display.
- **The parts stand alone.** Rachana, Elements, Lake, Math and Tools work in your own applications, for example Rachana and Elements in a Flask or FastAPI app.

### Get started

Clone every product at the tags of a release and build (the newest release is in the index repository's `COMPATIBILITY.md`):

```bash
git clone https://github.com/drishti-platform/drishti-platform.git
cd drishti-platform
python clone_all.py --release latest --parent <folder>    # every product at the tag of the newest release
python build_all.py --release latest --parent <folder>    # builds them in order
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
| [**Drishti Lake**](https://github.com/drishti-platform/drishti-lake) | one storage API over Delta, Iceberg, files, PostgreSQL, Aerospike and memory, with a parity test kit |
| [**Drishti Tools**](https://github.com/drishti-platform/drishti-tools) | shared, domain-free Java utilities |
| [**Drishti Math**](https://github.com/drishti-platform/drishti-math) | maths, statistics, optimisation, simulation and frames for large data, on views over memory the host owns; Java, Arrow and optional native BLAS |
| [**Drishti Engine**](https://github.com/drishti-platform/drishti-engine) | the engine API and kit up to i9f; from i10 it lives in Drishti API (this repository is kept for i9f and earlier) |
| [**Drishti API**](https://github.com/drishti-platform/drishti-api) | how to extend Drishti in one place: the module API, the engine API and kit, the HTTP surface and the Python client (0.10.0; API 1.0 follows) |
| [**Drishti Platform Engines**](https://github.com/drishti-platform/drishti-platform-engines) | the first-party platform engines: capacity, genomics workbench, indicators, query and Python |
| [**Drishti Risk**](https://github.com/drishti-platform/drishti-risk) | market and counterparty credit risk as engines (VaR, expected shortfall, exposure, FRTB-SA, SIMM) and Drishti Quant, the finance formulas; one JAR for any host |
| [**Drishti AI**](https://github.com/drishti-platform/drishti-ai) | model providers, guards, the MCP client and tool packs in one optional add-on, outside the kernel since i10a |
| [**drishti-platform**](https://github.com/drishti-platform/drishti-platform) | the index: compatibility table, clone and build scripts, source bundles |
| [**Drishti Publications**](https://github.com/drishti-platform/drishti-publication) | decks (PowerPoint and PDF) for the platform and every product, the Medium article and the LinkedIn post, each built from a script with every figure checked |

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

### Recent releases

| Release | Tools | Rachana | Lake | Elements | API | AI | Platform engines | Drishti |
|---|---|---|---|---|---|---|---|---|
| **[i10b.2](https://github.com/drishti-platform/drishti-platform/releases/tag/i10b.2)** (2026-12-13) | 1.2.0 | 1.8.0 | 0.9.6 | 4.0.1 | 0.10.0 | 0.9.0 | 0.3.0 | `v2.9.11.i_10b` + docs |
| [i10b.1](https://github.com/drishti-platform/drishti-platform/releases/tag/i10b.1) (2026-12-13) | 1.2.0 | 1.8.0 | 0.9.6 | 4.0.1 | 0.10.0 | 0.9.0 | 0.3.0 | `v2.9.11.i_10b` + docs |
| [i10b](https://github.com/drishti-platform/drishti-platform/releases/tag/i10b) (2026-12-13) | 1.2.0 | 1.8.0 | 0.9.6 | 4.0.1 | 0.10.0 | 0.9.0 | 0.3.0 | `v2.9.11.i_10b` |
| [i10a](https://github.com/drishti-platform/drishti-platform/releases/tag/i10a) (2026-12-11) | 1.2.0 | 1.7.0 | 0.9.5 | 3.8.1 | 0.9.0 | 0.9.0 | 0.2.0 | `v2.9.11.i_10a` |
| [i9f](https://github.com/drishti-platform/drishti-platform/releases/tag/i9f) (2026-12-09) | 1.1.0 | 1.6.1 | 0.9.4 | 3.8.0 | Engine 0.1.3 | — | — | `v2.9.11.i_9f` |

Before i10a the extension API was Drishti Engine, and AI and the platform engines were part of the framework. Every release is in the
index repository's `COMPATIBILITY.md`.

Applications on i10b: **Drishti Banking 1.2.1** (requires Drishti Risk 0.2.6), **Drishti Rūpaka 0.10.0**, **Drishti Genomics 0.1.3**.
GenUI sample: **1.3.0**. The [i10b.2 release](https://github.com/drishti-platform/drishti-platform/releases/tag/i10b.2) carries source bundles: the i10b code with the documentation corrections of 2026-12-13, Banking 1.2.1 and the publications.
[**Drishti Math**](https://github.com/drishti-platform/drishti-math) joined the release train after i10b; the framework's compute uses it.

i10b brought the analytics function work: Rūpaka reports and the Studio on Sutra, linked and live pages, Elements 4.0 with the old
library names removed, and one launch order for every setting (command line, then environment, then settings file, then default).

### What's next

The i11 release is the breaking release and the largest since i10: Python functions that people, engines and other functions call as
the person asking; frames (Polars or Java) that run a table's steps over tables and files larger than memory; engine builds that
stream to disk and queue for a slot; one lake API over five stores that behave the same; Rūpaka as the single BI product, with the
Sutra painter as its only report painter; a Sutra with chart looks, a map that drills and live charts; the maths library and Drishti
Quant; and the API declared 1.0. Its versions appear in the index repository's `COMPATIBILITY.md` when it is released.

<sub>Proprietary software. © 2026 Ashutosh Sinha. All rights reserved.</sub>
