# psse_model_util — vision, plans and backup plans

**Status:** DRAFT for Chris, 2026-09-13. Not committed.
**Owner:** Chris.
**Related:** `C:\Users\Chris\PycharmProjects\psse_model_util\PROJECT_PLAN.md` (the phase plan this builds
on) and the goals on [cadvena/personal-boss#1](https://github.com/cadvena/personal-boss/issues/1).

> **Before committing:** this is a draft. Read it through and decide whether it belongs in this
> repo as written.

---

## 1. Vision

**psse_model_util is the Python workbench for PSS/E models.** It reads any PSS/E model version into
pandas DataFrames, compares models, draws one-line diagrams, solves power flow, and writes changes
back as IDEV / INCH files. None of that requires a PSS/E licence, and it stays open-source and as
unrestricted as possible, so anyone can use it in commercial or non-commercial work alike.

Today it does the first two: reading and comparing. This document plans the next three, and gives
each a backup in case the first choice doesn't hold up.

### Who it's for

- **Transmission planners and operations engineers** who live in PSS/E cases: seasonal model
  comparisons, contingency set-up, and flowgate work.
- **Analysts without a PSS/E seat** who still need to read, compare and roughly solve the models.
- **Tool builders** who want PSS/E data in pandas without writing a parser.

### What makes it different — keep these

1. **Its own parser, with DataFrames as the core data model.** Every network section is a pandas
   DataFrame, easy to filter, join and export. The other open-source tools keep their models as
   objects (VeraGrid) or behind a Java engine (pypowsybl).
2. **Version changes are a table edit.** RAW v33/34/35 map to RAWX through
   `dataformat/rawx_raw_map.csv`. VeraGrid, for comparison, uses about 220 hand-written Python files,
   one folder per PSS/E version. When PSS/E v36 arrives, this parser updates first.
3. **Topology-aware comparison** (`ModelComparison`): sectionalizations, bypasses and path changes,
   not just row differences.

## 2. Design principles

1. **The parser and the DataFrames stay the source of truth.** Every external engine sits behind a
   converter that reads psse_model_util DataFrames. No engine's model replaces ours.
2. **Engines are swappable backends, installed as optional extras** — for example
   `pip install psse-model-util[pypowsybl]`. The base package stays MIT and lightweight.
3. **Stay open-source, and keep the fewest possible restrictions on whoever uses it.** The
   package is MIT and stays that way. Dependencies in the shipped product are limited to licences
   that pass that freedom on: MIT, BSD, Apache, MPL-2.0 or EPL-2.0. (MPL and EPL ask only that
   changes made *to their own files* be published; they place no condition on the code that uses
   them.) **No GPL**, because a GPL dependency imposes its terms on everyone downstream and would
   narrow who can use this tool and how. This is not legal advice.
4. **Validate against PSS/E's own answers.** A RAW file saved from a solved PSS/E case stores each
   bus voltage and angle. Any solver we add is scored against those stored values, so no PSS/E
   licence is needed to test it.
5. **PSS/E is an optional backend, never a dependency.** When a user has their own licence, psspy
   can solve cases and run IDEVs. The product never ships PSS/E.
6. **Synthetic or anonymized data only** in tests, fixtures and docs. The anonymizer (plan item
   2.4) makes real cases shareable.

## 3. Where it stands today

- **Done:**
  - Load RAW v33/34/35 and RAWX into a `Model` of DataFrames plus a NetworkX graph.
  - Filter by area, voltage or query.
  - `ModelComparison`, with DataFrame deltas and topology diffs.
  - CSV and pickle export.
  - Flowgate key-element analysis.
  - Tie-lines and neighbourhood.
  - CI.
  - Published on PyPI as `psse-model-util` 2026.7.0 (MIT).
- **Open:**
  - [ppsyOps/psse_model_util#6](https://github.com/ppsyOps/psse_model_util/issues/6): CI flake.
  - [ppsyOps/psse_model_util#8](https://github.com/ppsyOps/psse_model_util/issues/8): native-areas
    config.
  - RAWX export bug (plan item 2.2).
- **Started:** `src/psse_model_util/inch.py` is a work-in-progress INCH/IDEV exporter for PowerGEM
  TARA, built on `ModelComparison`.
- **Queued in PROJECT_PLAN:**
  - 3.1 one-line diagram, as a React web UI.
  - 3.2 IDEV/INCH export.
  - 3.3 validation.
  - 3.4 editing.
  - 4.1 open-source integration assessment.

## 4. Goals, in order

| # | Goal (outcome) | Status |
|---|---|---|
| G1 | **Comparison results you can trust on every run** — fix the #6 flake, then #8 | approved by Chris, 2026-09-13 |
| G2 | **One-line diagrams** of a substation or area, in the browser | draft |
| G3 | **Power flow without PSS/E** — AC via a partner engine, DC via our own code | draft |
| G4 | **Write changes back** as IDEV / INCH files, generated from comparisons | draft |

G1 comes first because everything else builds on the comparison engine.

---

## 5. Plans and backup plans

### G2 — One-line diagram

A power-system single-line diagram: bus bars, lines, transformers, generators, loads and shunts,
drawn per substation or voltage level. It is not a network graph.

| | Plan | Why | Watch out for |
|---|---|---|---|
| **A** | **pypowsybl single-line diagrams** (powsybl-diagram, MPL-2.0), rendered as SVG, shown in the browser with **@powsybl/network-viewer** (MPL-2.0, React/TypeScript) | Mature, actively maintained, standard symbols; fits the "React web UI" decision already recorded as item 3.1 | It draws per substation / voltage level, so bus-branch RAW data needs buses grouped into substations. Our NetworkX graph can do that grouping (buses joined by transformers or zero-impedance ties). There's no breaker detail unless the case has v35 node-breaker data |
| **B** | **pypowsybl network-area diagram**: an overview across many substations, not one substation's single-line | Same library. Good for the "what changed across the area" view that pairs with G1 | An overview, not a single-line diagram |
| **C** | **Our own SVG renderer**: a layout library (elkjs, EPL-2.0, or dagre, MIT) plus our own IEC/ANSI symbol set, fed straight from our DataFrames | Full control, no Java, and change highlighting drawn straight from `ModelComparison` | The most work. Laying out single-line diagrams automatically is a hard problem |
| ✗ | VeraGrid's diagrams | — | They live in its Qt desktop GUI, which conflicts with the browser-only decision |

**First step:** run plan A on a synthetic RAW case, using pypowsybl's own PSS/E import (RAW v33/35,
RAWX v35), and judge the diagram. Only then build the converter from our DataFrames.

### G3 — Power flow

| | Plan | Why | Watch out for |
|---|---|---|---|
| **A** | **pypowsybl + OpenLoadFlow** (MPL-2.0) for AC and DC, fed by a converter from our DataFrames into pypowsybl's `create_*` DataFrame calls | It accepts and returns DataFrames, so the converter is close to a table-to-table mapping. The same dependency also gives G2 | A large package with a Java engine inside (a GraalVM native image), so wheels are per platform. It needs substations and voltage levels built from bus-branch data. Coverage of PSS/E-specific equipment (switched shunt modes, impedance correction tables, multi-section lines, FACTS, DC lines) must be measured, not assumed |
| **B** | **VeraGrid** (MPL-2.0), fed by a converter that builds its `MultiCircuit` through its Python API (`Bus`, `add_bus`, …). Its results come back as DataFrames (`get_bus_df`, `get_branch_df`) | Pure Python, broad studies (power flow, contingency, OPF, NTC), actively maintained. It also reads RAW/RAWX v29–35 directly, which makes a handy second benchmark | Its model is objects, not DataFrames, so the converter is more code than plan A's. Install the engine package, `veragridengine`, not the GUI |
| **C** | **pandapower** (BSD-3-Clause, the most permissive). Its network is itself a set of pandas DataFrames | Least licence obligation; a natural fit with DataFrames; mature Newton-Raphson solver | No PSS/E import of its own. It can convert *from pypowsybl*, but the direct converter from our frames is cleaner. It started as a distribution tool, so check its coverage of transmission equipment |
| **D** — always | **Our own DC power flow plus distribution factors** (PTDF, LODF, OTDF) in numpy/scipy | A few hundred lines, fully ours, no licence question. Directly useful for flowgate work, and fast | DC only: no voltages or reactive power |
| **E** — optional | **PSS/E via psspy** when the user has a licence | Exact answers where it matters | Never bundled; only runs where PSS/E is installed |
| ✗ | CURENT ANDES / AMS | Excellent for dynamics research | **GPL**, which would pass its terms to everyone downstream and restrict how they may use psse_model_util. Fine for internal studies only. (AMS reads RAW v32/33 only.) |

**Decision gate — a trial.**
- **How:** solve 3–5 solved RAW cases (synthetic, or anonymized real ones) with A and B, using
  their direct PSS/E import.
- **Score each engine on:**
  - voltage and angle error against the values stored in the RAW;
  - how many cases converge;
  - run time;
  - share of equipment represented.
- **Then:** pick one engine and write its converter. D is built regardless.

### G4 — Writing changes back (IDEV / INCH)

| | Plan | Why | Watch out for |
|---|---|---|---|
| **A** | **Generate from `ModelComparison`**: each added, removed or changed element becomes a PSS/E API command in an IDEV. Build it on the `inch.py` stub, which already targets TARA INCH records | Gives "model A plus this file makes model B" straight from comparisons we already compute | The API command names and arguments change between PSS/E versions. Keep them in a **per-version mapping table**, the same approach as the parser |
| **B** | **Generate psspy Python scripts** from the same intermediate change list | Easier to read and debug, and they also run inside PSS/E | Needs PSS/E to execute, like IDEVs |
| **C** | **Write the target RAW file whole** (RAW/RAWX export) | Simplest when a full case is fine and incremental changes aren't needed | Fix the RAWX export bug (item 2.2) first |

**Built-in test:** apply the IDEV to model A, compare the result to model B with `ModelComparison`,
and expect zero differences.
- **Without PSS/E:** a small "dry-run applier" plays the change list onto our in-memory model
  (plan item 3.4, editing), so the test runs in CI.
- **With PSS/E:** run the real IDEV as well.

---

## 6. Suggested sequence

1. **G1:** fix #6 and #8, and the RAWX export bug if G4 plan C is kept.
2. **Trial week:** pypowsybl direct import on synthetic cases — a one-line diagram (G2 A) and the
   power-flow benchmark (G3 A vs B). Decision gate.
3. **G3 D:** our own DC flow and distribution factors (independent of the trial).
4. **Converter** from our DataFrames to the engine that wins the trial, as an optional extra.
5. **G2 in the browser:** SVG plus network-viewer in the React UI.
6. **G4:** change list → IDEV / psspy, plus the dry-run applier and the zero-diff test.

## 7. Risks

- **Fidelity:** no open engine reproduces every PSS/E control exactly. Publish the benchmark
  numbers; don't claim parity.
- **Dependency weight:** pypowsybl is large and ships per-platform wheels. Keeping it an optional
  extra contains that.
- **Validation needs real-looking cases:** the anonymizer (2.4) matters more once solvers arrive.
- **Naming:** "PSS/E" is Siemens' trademark. The project's name and description should state
  compatibility ("works with PSS/E models"), never imply endorsement.

---

## Appendix A — Tools, their users, and how they could integrate

Licences were read from each project's own licence file or PyPI metadata on 2026-09-13.

| Tool | What it is | Typical users | Licence | Reads PSS/E? | DataFrames? | Integration potential for psse_model_util |
|---|---|---|---|---|---|---|
| **PSS/E** (Siemens) | Industry-standard commercial power-flow and dynamics program | Utilities, ISOs/RTOs, consultants — the planning standard in much of North America | Commercial | Native | No (psspy API) | Optional backend via psspy; target format for IDEVs. Never bundled |
| **pypowsybl / PowSyBl** (LF Energy) | Python API over a Java grid-modelling suite: import/export, power flow (OpenLoadFlow), security analysis, sensitivity, diagrams | European TSOs and research; LF Energy projects | MPL-2.0 | RAW v33/35, RAWX v35 | **Yes** (get and create) | **High:** G2 plan A and G3 plan A; a DataFrame-to-DataFrame converter |
| **VeraGrid** (formerly GridCal) | Python power-systems suite with a desktop GUI: power flow, contingency, OPF, NTC and more | Academia and industry, especially in Europe | MPL-2.0 (changed from LGPL) | RAW/RAWX v29–35 | Results only | **Medium:** G3 plan B and a second benchmark; converter through its object API |
| **pandapower** (Univ. Kassel, Fraunhofer IEE) | Python power flow, OPF and state estimation, with a DataFrame-based network model | Research, distribution and some transmission studies | BSD-3-Clause | No (converts from pypowsybl, MATPOWER, PowerFactory, UCTE, CIM and others) | **Yes** (native) | **Medium-high:** G3 plan C; cleanest licence |
| **CURENT ANDES / AMS** (Univ. of Tennessee) | Python dynamics (ANDES) and scheduling (AMS) engines of the CURENT Large-scale Testbed | Academic research | **GPL** | RAW v32/33 (+ DYR) | Partial | **Internal research only**, never a dependency: its terms would pass to every user |
| **PyPSA** | Python energy-system and network optimization | Energy-system and capacity-expansion modellers | MIT | No | **Yes** | Low for PSS/E cases; possible export target for planning studies |
| **MATPOWER** | MATLAB/Octave power flow and OPF | Academia; a common interchange format | BSD-3 (code; bundled case files excluded) | No | No | Export a `.m` case to reach pandapower, VeraGrid and PowerModels. A cheap interoperability win |
| **PowerModels.jl** (LANL) | Julia optimization formulations for power networks | Optimization research | BSD-style (LANL) | Via MATPOWER/PTI | No | Low; reachable through a MATPOWER export |
| **PowerWorld Simulator** | Commercial power-flow and visualization program | Utilities, education | Commercial | Yes | No | Possible optional backend if users have it. Not a priority |
| **PowerGEM TARA** | Commercial transmission-adequacy and reliability analysis | ISOs/RTOs and market participants | Commercial | Uses PSS/E cases | No | Already adjacent: psse_utils reads its logs, and `inch.py` targets its INCH format (G4) |
| **Cytoscape.js / dagre / elkjs** | Graph display and layout libraries for the browser | Web developers | MIT / MIT / EPL-2.0 | — | — | Building blocks for G2 plan C (our own renderer) |

### How the tools connect

```
PSS/E .raw/.rawx ──► psse_model_util (DataFrames, source of truth)
                        │
                        ├─► converter ─► pypowsybl ─► AC/DC power flow, single-line diagrams (SVG)
                        ├─► converter ─► VeraGrid  ─► power flow, contingency, OPF
                        ├─► converter ─► pandapower ─► power flow (BSD)
                        ├─► own code  ─► DC power flow, PTDF/LODF
                        ├─► MATPOWER .m export ─► PowerModels, and others
                        └─► change list ─► IDEV / psspy / INCH ─► PSS/E, TARA
```

## Appendix B — Sources checked 2026-09-13

- VeraGrid: [README](https://github.com/SanPen/VeraGrid/blob/master/README.md) (formats, PSS/E v29–35,
  MultiCircuit API), [licence change LGPL → MPLv2](https://github.com/SanPen/GridCal/issues/300),
  and the repo layout (`src/VeraGridEngine/IO/raw/versioned/`, results `get_bus_df`).
- pypowsybl: [network model](https://powsybl.readthedocs.io/projects/pypowsybl/en/latest/user_guide/network.html),
  [visualization](https://powsybl.readthedocs.io/projects/pypowsybl/en/stable/user_guide/network_visualization.html),
  [PSS/E import](https://powsybl.readthedocs.io/projects/powsybl-core/en/stable/grid_exchange_formats/psse/import.html),
  [network-viewer](https://github.com/powsybl/powsybl-diagram-viewer).
- CURENT: [ANDES](https://github.com/CURENT/andes) (GPL licence file),
  [AMS PSS/E support](https://ltb.readthedocs.io/projects/ams/en/master/getting_started/formats/psse.html).
- pandapower: licence file (BSD-3-Clause) and `pandapower/converter/` (includes `pypowsybl`).
- MATPOWER, PowerModels.jl, elkjs, dagre, Cytoscape.js: each project's licence file.
