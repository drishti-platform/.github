<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/drishti-platform/.github/main/profile/brand/lockup-on-dark.svg"><img src="https://raw.githubusercontent.com/drishti-platform/.github/main/profile/brand/lockup-on-light.svg" alt="Drishti: Any data. Any domain. One grammar." width="420"></picture></p>

**Drishti is a platform for live, explainable analytics on the data you already have, in any domain.** It connects to data where it
lives (Delta and Iceberg lakes, files, databases, streams), keeps it in one lake, aggregates it on demand for any scope and explains
every figure: where it came from, how it was calculated and why it moved. Drishti never invents a number: it shows what its sources
supply and says exactly what is missing.

- **Screens are described, not coded.** A screen is a Sutra, written in Rachana's language and painted by Elements (grid with pivot, charts, maps, live tables).
- **GenUI that is safe.** An AI assistant writes a Sutra through MCP tools; Rachana checks it and Elements draws it. Nothing generated runs.
- **A field is a module.** Everything specific to one field is a module or an application on the framework. Banking risk is the first application, not the definition of the platform; genomics runs on the same framework with no finance in it.
- **Compute stays on the server.** Every figure is computed on the server, by engines in Java or Python, next to the data; screens only display.
- **The parts stand alone.** Rachana, Elements, Lake, Math and Tools work in your own applications, for example Rachana and Elements in a Flask or FastAPI app.

### Current release: s14 (2026-12-30)

The [s14 release page](https://github.com/drishti-platform/drishti-platform/releases/tag/s14) has every product, document and
publication, and [`drishti-everything-s14-source.zip`](https://github.com/drishti-platform/drishti-platform/releases/download/s14/drishti-everything-s14-source.zip)
is one download with every repository at the release's pins and all documents. The versions are in the first row of the table below.

### Get started

You need JDK 25 and Python 3.13; every repository carries its own Maven wrapper. Download the release zip and follow the
`START_HERE` page for your operating system at its top, or clone and build with the index scripts:

```bash
git clone https://github.com/drishti-platform/drishti-platform.git
cd drishti-platform
python clone_all.py --release latest --parent <folder>                 # every product at the tags of the newest release
python build_all.py --release latest --parent <folder> --skip-tests    # builds them in order
```

`clone_all.py --application <id>` (for example `drishti.genomics`) fetches one application and the framework release it runs on.
The software is proprietary, all rights reserved: see the LICENSE in each repository.

### Repositories

| Repository | What it is |
|---|---|
| [**drishti-platform**](https://github.com/drishti-platform/drishti-platform) | the index: which versions go together (COMPATIBILITY.md), the clone, build, bundle and release scripts |
| [**drishti**](https://github.com/drishti-platform/drishti) | the framework: the domain-free server and console, the stock modules, the guides |
| [**drishti-rachana**](https://github.com/drishti-platform/drishti-rachana) | the Sutra language, its compiler (Java, JavaScript, Python), fragment libraries, the Data Protocol and Studio |
| [**drishti-elements**](https://github.com/drishti-platform/drishti-elements) | plain JavaScript libraries for data-heavy screens (grid and pivot, charts, maps, inputs, live tables) and the Sutra painter |
| [**drishti-lake**](https://github.com/drishti-platform/drishti-lake) | one storage API over Delta, Iceberg, PostgreSQL, Aerospike and memory, with the loader and a parity kit; Java and Python |
| [**drishti-tools**](https://github.com/drishti-platform/drishti-tools) | shared, domain-free Java utilities |
| [**drishti-math**](https://github.com/drishti-platform/drishti-math) | maths, statistics, optimisation, simulation and frames over memory the host owns (Java, Arrow, optional native BLAS) |
| [**drishti-api**](https://github.com/drishti-platform/drishti-api) | how to extend Drishti: the module API, Module SDK, engine API and kit, the Python SDK and the published HTTP surface |
| [**drishti-ai**](https://github.com/drishti-platform/drishti-ai) | model providers, guards and the MCP client; optional, off until configured |
| [**drishti-platform-engines**](https://github.com/drishti-platform/drishti-platform-engines) | the first-party engines the server loads (capacity, indicators, query, Python, analytics) |
| [**drishti-risk**](https://github.com/drishti-platform/drishti-risk) | market and counterparty risk engines and Drishti Quant, the finance formulas (pinned by Banking) |
| [**drishti-modules**](https://github.com/drishti-platform/drishti-modules) | the module catalogue for many domains, each added to a running server as a `.dmod`; Python modules included |
| [**drishti-publication**](https://github.com/drishti-platform/drishti-publication) | decks, articles and posts for the platform and every product |

Applications, each the framework plus the modules of one field:

| Application | What it is |
|---|---|
| [**Drishti Banking**](https://github.com/drishti-platform/drishti-banking) | trades and positions from the bank's own trading systems, VaR and expected shortfall for any scope, counterparty exposure and a pre-deal limit check; every figure opens to its contributors and scenarios |
| [**Drishti Rūpaka**](https://github.com/drishti-platform/drishti-rupaka) | BI and GenBI: reports and boards on Rachana and Elements, installed as a module |
| [**Drishti Genomics**](https://github.com/drishti-platform/drishti-genomics) | variants, samples, genes and cohorts, built with the Module SDK alone |
| [**Drishti GenUI sample**](https://github.com/drishti-platform/drishti-genui-sample) | a standalone FastAPI application: a question becomes a governed, working dashboard |

`drishti-engine` and `drishti-rachana-libraries` are archived; their contents live in `drishti-api` and `drishti-rachana`.

### Recent releases

| Release | Tools | Rachana | Lake | Elements | Math | API | AI | Platform engines | Risk | Drishti | Banking | Genomics | Rūpaka | GenUI sample |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **[s14](https://github.com/drishti-platform/drishti-platform/releases/tag/s14)** (2026-12-30) | 1.3.1 | 1.11.0 | 0.11.2 | 5.0.0 | 0.3.1 | 1.2.0 | 0.10.2 | 0.7.0 | 0.7.0 | `v2.9.11.i_14` | 1.7.0 | 0.2.2 | 0.14.0 | 1.6.0 |
| [s13](https://github.com/drishti-platform/drishti-platform/releases/tag/s13) (2026-12-29) | 1.3.0 | 1.10.1 | 0.11.1 | 4.2.1 | 0.3.0 | 1.1.0 | 0.10.1 | 0.6.0 | 0.6.0 | `v2.9.11.i_13` | 1.6.0 | 0.2.1 | 0.13.0 | 1.5.1 |
| [i12.1](https://github.com/drishti-platform/drishti-platform/releases/tag/i12.1) (2026-12-20) | 1.3.0 | 1.10.0 | 0.11.0 | 4.2.0 | 0.3.0 | 1.0.0 | 0.10.0 | 0.5.0 | 0.5.0 | `v2.9.11.i_12` | 1.5.1 | 0.2.0 | 0.12.0 | 1.5.0 |
| [i12](https://github.com/drishti-platform/drishti-platform/releases/tag/i12) (2026-12-20) | 1.3.0 | 1.10.0 | 0.11.0 | 4.2.0 | 0.3.0 | 1.0.0 | 0.10.0 | 0.5.0 | 0.5.0 | `v2.9.11.i_12` | 1.5.0 | 0.2.0 | 0.12.0 | 1.5.0 |
| [i11.3](https://github.com/drishti-platform/drishti-platform/releases/tag/i11.3) (2026-12-17) | 1.2.0 | 1.9.0 | 0.10.0 | 4.1.0 | 0.2.0 | 0.11.0 | 0.9.1 | 0.4.0 | 0.4.0 | `v2.9.11.i_11.3` | 1.4.0 | 0.1.4 | 0.11.0 | 1.4.0 |
| [i11.2](https://github.com/drishti-platform/drishti-platform/releases/tag/i11.2) (2026-12-16) | 1.2.0 | 1.9.0 | 0.10.0 | 4.1.0 | 0.2.0 | 0.11.0 | 0.9.1 | 0.4.0 | 0.3.0 | `v2.9.11.i_11.2` | 1.3.1 | 0.1.4 | 0.11.0 | 1.4.0 |
| [i11.1](https://github.com/drishti-platform/drishti-platform/releases/tag/i11.1) (2026-12-16) | 1.2.0 | 1.9.0 | 0.10.0 | 4.1.0 | 0.2.0 | 0.11.0 | 0.9.1 | 0.4.0 | 0.3.0 | `v2.9.11.i_11.1` | — | — | — | 1.4.0 |
| [i11](https://github.com/drishti-platform/drishti-platform/releases/tag/i11) (2026-12-16) | 1.2.0 | 1.9.0 | 0.10.0 | 4.1.0 | 0.2.0 | 0.11.0 | 0.9.1 | 0.4.0 | 0.3.0 | `v2.9.11.i_11` | — | — | — | 1.4.0 |

The applications run on the framework of their row; Banking also needs the Risk version of its row. A dash means the release row
pins no tag of that application; which application release runs on which framework release is in the applications table of the
index repository's [COMPATIBILITY.md](https://github.com/drishti-platform/drishti-platform/blob/main/COMPATIBILITY.md), which
also has every release, including the ones not shown here.

### What's next

Next: comparing and reconciling figures with tolerances and an explanation of each difference, and safe writes to S3. After that:
compute spread across nodes per measure behind one console, integration hooks for other platforms, and production and security
hardening.

<sub>Proprietary software. © 2026 Ashutosh Sinha. All rights reserved.</sub>
