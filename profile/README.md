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
| [**Drishti API**](https://github.com/drishti-platform/drishti-api) | how to extend Drishti in one place: the module API, the engine API and kit, the HTTP surface and the Python client (0.11.0; API 1.0 follows) |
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

| Release | Tools | Rachana | Lake | Elements | Math | API | AI | Platform engines | Drishti |
|---|---|---|---|---|---|---|---|---|---|
| **[i12.1](https://github.com/drishti-platform/drishti-platform/releases/tag/i12.1)** (2026-12-20) | 1.3.0 | 1.10.0 | 0.11.0 | 4.2.0 | 0.3.0 | 1.0.0 | 0.10.0 | 0.5.0 | `v2.9.11.i_12` |
| [i12](https://github.com/drishti-platform/drishti-platform/releases/tag/i12) (2026-12-20) | 1.3.0 | 1.10.0 | 0.11.0 | 4.2.0 | 0.3.0 | 1.0.0 | 0.10.0 | 0.5.0 | `v2.9.11.i_12` |
| [i11.3](https://github.com/drishti-platform/drishti-platform/releases/tag/i11.3) (2026-12-17) | 1.2.0 | 1.9.0 | 0.10.0 | 4.1.0 | 0.2.0 | 0.11.0 | 0.9.1 | 0.4.0 | `v2.9.11.i_11.3` |
| [i11.2](https://github.com/drishti-platform/drishti-platform/releases/tag/i11.2) (2026-12-16) | 1.2.0 | 1.9.0 | 0.10.0 | 4.1.0 | 0.2.0 | 0.11.0 | 0.9.1 | 0.4.0 | `v2.9.11.i_11.2` |
| [i11.1](https://github.com/drishti-platform/drishti-platform/releases/tag/i11.1) (2026-12-16) | 1.2.0 | 1.9.0 | 0.10.0 | 4.1.0 | 0.2.0 | 0.11.0 | 0.9.1 | 0.4.0 | `v2.9.11.i_11.1` |
| [i11](https://github.com/drishti-platform/drishti-platform/releases/tag/i11) (2026-12-16) | 1.2.0 | 1.9.0 | 0.10.0 | 4.1.0 | 0.2.0 | 0.11.0 | 0.9.1 | 0.4.0 | `v2.9.11.i_11` |
| [i10b.2](https://github.com/drishti-platform/drishti-platform/releases/tag/i10b.2) (2026-12-13) | 1.2.0 | 1.8.0 | 0.9.6 | 4.0.1 | — | 0.10.0 | 0.9.0 | 0.3.0 | `v2.9.11.i_10b` + docs |
| [i10a](https://github.com/drishti-platform/drishti-platform/releases/tag/i10a) (2026-12-11) | 1.2.0 | 1.7.0 | 0.9.5 | 3.8.1 | — | 0.9.0 | 0.9.0 | 0.2.0 | `v2.9.11.i_10a` |

Math joined the release train in i11. Before i10a the extension API was Drishti Engine, and AI and the platform engines were part of the
framework. Every release, including the ones not shown here, is in the index repository's `COMPATIBILITY.md`.

Applications on i12.1: **Drishti Banking 1.5.1** (requires Drishti Risk 0.5.0), **Drishti Rūpaka 0.12.0**, **Drishti Genomics 0.2.0**.
GenUI sample: **1.5.0**.

- **i12.1:** Banking 1.5.1: the VaR and ES cards carry only their own Explain; What if, Playground, Scenario matrix and the workbook
  sit once in the VaR toolbar. The two-week sprint plan from s13 is in the index repository's [ROADMAP.md](https://github.com/drishti-platform/drishti-platform/blob/main/ROADMAP.md).
- **i12:** Java 25 only; hot memory for the VaR and exposure books in use; Parquet into and out of the lake; the Drishti API 1.0 with its
  Python SDK; Drishti Math 0.3.0. Known limitations are listed on the [i12 release page](https://github.com/drishti-platform/drishti-platform/releases/tag/i12).
- **i11.3:** ISDA SIMM removed from the platform; Banking 1.4.0.
- **i11.2:** the VaR and ES cards carry one row of actions (What if, Explain, Playground, Scenario matrix, Download XLSX; Banking 1.3.1),
  Explain panel links are underlined, and "How this view was built" opens a read-only view of the Sutra.
- **i11.1:** the command line on the phone top bar.
- **i11:** Python functions that screens and engines call as the person asking, frames larger than memory (Polars or Java), one build
  queue for engine images with streamed builds, the PostgreSQL and Aerospike lake stores, and Drishti Math 0.2.0.

### What's next

i13 works on access to large VaR books (a background job that prepares the dates every day), one live connection per
person, and the fixes listed under the i12 known limitations. Its versions appear in the index repository's `COMPATIBILITY.md` when it is released.

<sub>Proprietary software. © 2026 Ashutosh Sinha. All rights reserved.</sub>
