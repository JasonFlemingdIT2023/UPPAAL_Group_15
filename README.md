# Modelling and Verification of MAVLink-Based Multi-Drone Coordination

Group 15 — Formal Methods for Software Engineering

## Project overview

This project uses timed automata and UPPAAL to investigate multi-drone coordination over a shared communication network.

One ground control station (GCS) coordinates mission upload, ARM and START exchanges with multiple drones. The model distinguishes between an operation taking effect on a drone and the GCS receiving confirmation of that operation.

We investigate how fleet size, network delay, message loss, retry limits and recurring heartbeat traffic affect coordination outcomes and verification effort. An experimental ACK-priority extension examines whether prioritising command acknowledgements improves coordination under contention.

The model abstracts flight dynamics and physical trajectories. `Done` means that the GCS has received every START acceptance. It does not mean that the drones have completed a flight.

## Start here

| Resource | Purpose |
| --- | --- |
| [Reference model](models/08_final_version.xml) | Main mission-and-command model with a shared packet network; heartbeat processes are inactive |
| [ACK-priority extension](models/09_ack_priority.xml) | Scheduling extension evaluated in E06 |
| [Reference model explanation](docs/model_descriptions/08_final_mission_command.md) | Workflow, components, parameters and assumptions |
| [Architecture decisions](docs/architecture_and_modeling_decisions.md) | Real-life grounding, abstractions and design trade-offs |
| [Experiment package](expriment_final/README.md) | Main entry point for experiment reports, replay commands and results |
| [Formal requirements](formal-requirements/formal_requirements.md) | Supporting requirements and their scope |
| [Requirements property catalogue](formal-requirements/property_catalog.md) | Supporting formulas and results  |
| [Model development index](docs/MODEL_VERSION.md) | Historical versions and their status |
| [AI usage log](docs/AI_usage_log.md) | Recorded AI assistance |

## Repository structure

```text
.
├── docs/                   Architecture, model descriptions, development notes,
│                           experiment analysis and AI usage log
├── models/                 Reference, experimental and historical UPPAAL models
├── formal-requirements/    Supporting requirements, queries and saved logs
├── expriment_final/        Packaged E01–E06 studies and reproduction tools
├── experiments/            Original configurations and evidence indexes
├── scripts/                Original experiment runners and analysis scripts
├── results/
│   ├── coordination/       Original per-query experiment records and raw outputs
│   ├── network_runs/       Standalone-network experiment records
│   └── Pictures/           Model screenshots and development images
├── queries/                Standalone-network query suite
├── report/                 Report working material
└── presentation/           Presentation directory
```

`expriment_final/` is the existing directory name. It contains the reader-facing experiment packages. `experiments/`, `scripts/` and `results/coordination/` retain the original execution workspace and evidence.

Historical model files document development steps and may retain known errors. Use version 08 as the reference model, rather than treating every earlier version as a runnable baseline.

The independent network model is [models/network_model.xml](models/network_model.xml). Its finite test harness is separate from the integrated coordination experiments.

## Experiments

| Study | Investigation | Package |
| --- | --- | --- |
| E01 | Fleet size, reachable outcomes and verification complexity | [Fleet scaling](expriment_final/E01_fleet_scaling/README.md) |
| E02 | Combinations of network service delay and acknowledgement timeout | [Delay and timeout](expriment_final/E02_delay_timeout/README.md) |
| E03 | Differences between command-request loss and acknowledgement loss | [Loss location](expriment_final/E03_loss_location/README.md) |
| E04 | Retry allowances under an explicit global packet-loss budget | [Bounded loss](expriment_final/E04_bounded_loss/README.md) |
| E05 | Heartbeat activation, period and initial release offsets | [Heartbeat traffic](expriment_final/E05_heartbeat/README.md) |
| E06 | Original admission policy compared with ACK priority | [ACK priority](expriment_final/E06_ack_priority/README.md) |

The reliable reference verification is included in the E02 package.

Each experiment package contains:

- A README describing its question, configuration and reproduction commands.
- A report explaining the results.
- `code/models/` and `code/queries/` containing verification inputs.
- `code/cases.csv` selecting inputs, verifier options and resource limits.
- `code/replay.py` for rerunning recorded cases.
- `results/records.csv` containing recorded outcomes and measurements.
- Analysis data, figures and selected diagnostic traces.
- Additional proof material where required.

The experiments use selected subsets of the shared P-property catalogue. Fleet-dependent formulas are instantiated for the configured number of drones. Consult the query file selected by `cases.csv` for the exact formula used.

The R- and D-labelled checks in `formal-requirements/` are a separate supporting suite. They should not be confused with the E01–E06 experiment identifiers.

## Reproducing the experiments

### 1. Prepare the environment

The main experiment records were produced on Windows using:

| Component | Recorded version |
| --- | --- |
| UPPAAL | 5.1.0-beta6 |
| Python | 3.13.9 |
| psutil | 7.0.0 |
| matplotlib | 3.10.6 |

A working UPPAAL licence and access to the `verifyta` executable are required. The Python scripts require Python 3.10 or newer. Use the recorded versions when closely matching the original environment.

The following examples use PowerShell. Run the setup commands from the repository root:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1

python -m pip install -r expriment_final/requirements.txt

$env:UPPAAL_VERIFYTA = 'C:\path\to\UPPAAL-5.1.0-beta6\bin\verifyta.exe'
```

Replace the executable path with your installation location.

To match the recorded direct dependency versions:

```powershell
python -m pip install psutil==7.0.0 matplotlib==3.10.6
```

On Windows, the scripts stage verifier inputs in a temporary directory. Its path must contain only ASCII characters and be writable.

### 2. List and run a small example

From the repository root, enter the E01 package:

```powershell
cd expriment_final/E01_fleet_scaling
python code/replay.py --list
```

Run one recorded success-reachability check:

```powershell
python code/replay.py --run 20261125T131340771891Z_E01 --configuration n1_dmax3_timeout14 --property P01
```

This selects one case from `code/cases.csv` and invokes UPPAAL with its recorded verifier options.

Fresh replay outputs are written to a timestamped directory under:

```text
results/reproduced/
```

This path is relative to the selected experiment package. Replay does not overwrite the original result records.

### 3. Replay an experiment

From the relevant experiment directory:

```powershell
python code/replay.py --all
```

Use the same command in the other E01–E06 package directories.

`--all` executes cases marked for batch replay, including recorded resource-limited cases. Deliberately interrupted cases excluded from the batch remain documented in the evidence.

Full replays can require substantial time and memory. Each case retains its configured limits unless explicitly overridden.

For targeted runs, use `--run`, `--property` or `--configuration`. The experiment READMEs provide examples.

### 4. Regenerate figures

From an experiment directory:

```powershell
python code/plot_results.py
```

This regenerates the published figures from the included analysis data. It does not perform formal verification or automatically analyse newly produced replay results.

### 5. Inspect the E06 proof material

Some progress conclusions combine machine-checked premises with a documented argument. They are not presented as successful direct checks where the original query remained inconclusive.

See:

- [Prepared-to-Done completion proof](expriment_final/E06_ack_priority/results/proof/Prepared_to_Done.md)
- [Heartbeat progress under original scheduling](expriment_final/E06_ack_priority/results/proof/Original_heartbeat_progress.md)

These documents identify the models, queries, verifier outputs, assumptions and connecting arguments.

## Inspecting models in UPPAAL

Open the reference or extension XML file in UPPAAL to inspect its templates and simulate executions.

For reproducing an experiment in the GUI, open the model and query file specified by that experiment’s `code/cases.csv`. The embedded queries in a model are not necessarily the complete experimental suite.

The reference configuration uses:

- Three drones and three symbolic mission items per drone.
- One shared packet slot.
- Packet service time of 1–3 model time units.
- A command acknowledgement timeout of 14 units.
- Up to two retransmissions after the initial attempt.
- Reliable delivery and inactive heartbeat processes.

Each experiment documents its departures from these settings.

## Interpreting results

- A satisfied reachability query establishes that an execution is possible, not that every execution behaves that way.
- A resource-limit outcome is inconclusive, not a false property.
- Over-approximation results must be interpreted according to the recorded verification method.
- Command confirmation failure does not establish that the drone did not execute the command.
- Model time units and verifier runtime in seconds are different measurements.
- Runtime and resource-limit outcomes depend on hardware, software versions and execution conditions.

The raw execution archive under `results/coordination/` retains models, queries, logs, result records and runner snapshots. Preserve these recorded inputs when comparing or extending the experiments.

## Development and disclosure

- [Model descriptions](docs/model_descriptions/README.md)
- [Architecture and modelling decisions](docs/architecture_and_modeling_decisions.md)
- [Experiment planning document](docs/experiment_plan_and_results.md)
- [Bugs, fixes and observations](docs/events_and_bugs.md)
- [Main AI usage log](docs/AI_usage_log.md)
- [Experiment-specific AI usage log](expriment_final/AI_usage_log.md)