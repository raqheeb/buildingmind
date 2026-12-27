# BuildingMind S2: Occupancy Prediction and Thermal Comfort

**Who will be in the room, and will they be comfortable?** S2 answers both questions for smart buildings, from 15 minutes to 1 day ahead, so that heating and cooling can save energy without ignoring people.

S2 is one of five modules of **BuildingMind**, an agentic AI system for autonomous energy optimisation in smart buildings. This repository is a fork of the team repository [junaidzakee/buildingmind](https://github.com/junaidzakee/buildingmind). It contains the whole project, and this page describes the S2 module.

| | |
| --- | --- |
| **Module owner** | Mohammed Raqheebuddin, B.Tech CSE (AI & ML), REVA University |
| **Code** | [`ml-services/occupancy-comfort`](/ml-services/occupancy-comfort) |
| **Version** | Service 0.5.0, API contract 1.4.0 |
| **Tests** | 399 automated tests |
| **Status** | Complete; next is the link with the digital twin (S4) and the agent (S5) |

**Contents:** [Results](#results-at-a-glance) · [Features](#what-s2-does) · [How it works](#how-it-works) · [Data](#data) · [Models](#models) · [Comfort](#thermal-comfort) · [Energy study](#energy-study-simulation) · [API](#api) · [Run it](#run-it) · [Tests](#tests) · [Limits](#limits) · [Documents](#documents)

## Results at a glance

Final test on data the selected models were not trained or chosen on. Lower error is better. "Same as now" is the simple rule that nothing changes.

| Forecast (average over 15 min, 30 min, 1 h and 1 day) | S2 model | Same as now | Difference (95% range) | Better? |
| --- | --- | --- | --- | --- |
| SolAce: is the room occupied? (Brier score) | **0.0733** | 0.1072 | −0.034 (−0.037 to −0.032) | Yes |
| ROBOD: is the room occupied? (Brier score) | **0.0499** | 0.0594 | −0.010 (−0.015 to −0.004) | Yes |
| ROBOD: how many people? (error in people) | 0.654 | **0.610** | +0.044 (−0.011 to +0.101) | No |
| SolAce: comfort (PMV error) | **0.1157** | 0.1240 | −0.008 (−0.014 to −0.002) | Yes |
| ROBOD: comfort (PMV error) | 0.0733 | 0.0734 | 0.000 (−0.004 to +0.005) | No |

- **Predicting whether a room is occupied works** in both buildings.
- **Predicting the number of people does not beat the simple rule**, and ROBOD's comfort forecast helps only up to one hour ahead.
- **Random forest predicted presence best.** LSTM and GRU did not beat it.
- **Knowing who is present now saved 47.5% electricity in simulation** (SolAce), but with less comfort. Adding the forecast saved no more.

The rules for the final test were published in pull request #51 before it was run. Earlier versions of the models had already been scored on the same periods, so these are not completely unseen.

## What S2 does

- Predicts the chance that a room is occupied, and the number of people where counts are measured
- Calculates thermal comfort with PMV and PPD (ISO 7730:2005 or ASHRAE 55-2023)
- Forecasts temperature, PMV and PPD for the same times ahead, and humidity where it is measured
- Gives comfort limits that depend on occupancy, and the range of comfortable temperatures
- Scores the comfort of a zone over a period
- Lists every value it had to assume, and marks occupancy that was filled in over a sensor gap

## How it works

```mermaid
flowchart TD
    A[ROBOD<br/>5 rooms, people count] --> D[(PostgreSQL<br/>15-minute readings)]
    B[NEST SolAce<br/>2 zones, presence] --> D
    C[ASHRAE Database II<br/>comfort survey] --> D
    D --> O[Occupancy prediction<br/>presence and people count]
    D --> T[Comfort forecast<br/>temperature, humidity, PMV, PPD]
    O -->|who is there| L[Comfort limits and zone score]
    T --> L
    O --> S[S2 web service<br/>FastAPI, port 8102]
    T --> S
    L --> S
    S --> X[Backend and dashboard]
    S --> Y[S5 agent and optimiser]
    S --> Z[S4 digital twin]
```

The links to S4 and S5 are prepared on the S2 side: access rights, a guide and a tested example. Those modules do not call S2 yet.

| Part | Files in `occupancy/` |
| --- | --- |
| Web service and jobs | `main.py`, `predict.py`, `worker.py` |
| Data and model inputs | `data.py`, `features.py` |
| Occupancy models | `algorithms.py`, `training.py`, `deep.py`, `nets.py` (LSTM, GRU) |
| Comfort | `comfort.py`, `comfort_forecast.py`, `comfort_range.py`, `comfort_model.py`, `constraints.py` |
| Fair evaluation | `backtest.py`, `uncertainty.py`, `scoring_guard.py`, `final_run.py`, `experiments.py`, `comfort_experiments.py` |
| Energy study (research only) | `room_model.py`, `control_study.py`, `energy_study.py`, `study_additions.py`, `second_model.py`, `study_figures.py` |

## Data

| Dataset | What it has | Training | Validation | Test |
| --- | --- | --- | --- | --- |
| [ROBOD](https://doi.org/10.6084/m9.figshare.19234530.v7) (Singapore) | 5 university rooms, people count and sensors | 7 to 24 Sep 2021 | 27 Sep to 19 Nov 2021 | 9 to 23 Dec 2021 |
| [NEST SolAce](https://doi.org/10.1038/s41597-024-03292-2) (Switzerland) | 2 zones, presence only | Jul 2019 to Jun 2021 | Jul 2021 to Jun 2022 | Jul 2022 to Jun 2023 |
| [ASHRAE Database II](https://doi.org/10.1016/j.buildenv.2018.06.022) | 106,171 usable comfort votes | 63,327 votes | 23,789 votes | 19,055 votes |

- ROBOD and NEST SolAce are published under CC BY 4.0. Our changes are the 15-minute time step and the filling of gaps. Filled values are never used as targets.
- Splits follow the date, so the future cannot leak into training. The survey is split by building.
- The data files are not in the repository.

## Models

**Presence, average Brier score on validation data, same inputs for every model:**

| Model | SolAce | ROBOD |
| --- | --- | --- |
| **Random forest (selected)** | **0.0488** | **0.0486** |
| XGBoost | 0.0491 | 0.0561 |
| GRU | 0.0492 | 0.0583 |
| LSTM | 0.0494 | 0.0575 |
| Linear | 0.0548 | 0.0531 |
| Same as now | 0.0871 | 0.0666 |

- **Inputs of the selected models:** recent occupancy, the same time on earlier days, time of day and weekday. Outdoor temperature, holidays and extra sensors were tried and gave no gain.
- **Selection rule:** the lowest average error on validation data wins. The rule was fixed before the results.
- **People count:** a two-stage linear model, for ROBOD only.
- **Comfort forecast:** random forest for ROBOD and XGBoost for SolAce, with the room's history and HVAC state as inputs. PMV is then calculated from the forecast.

## Thermal comfort

PMV runs from −3 (cold) to +3 (hot), and 0 is neutral. PPD is the percentage of people expected to be unhappy with the temperature.

| Occupancy | PMV limit | Preferred temperature | Hard limit |
| --- | --- | --- | --- |
| 20 or more people, or unknown | ±0.5 | 20 to 26 °C | 18 to 28 °C |
| 1 to 19 people | ±0.5 | 19 to 27 °C | 18 to 28 °C |
| Measured as empty | ±1.0 | 16 to 30 °C | 16 to 30 °C |

**A guess never relaxes the limits.** If a sensor has a gap and the filled value says "empty", the room gets the strict limits of "unknown".

**Assumed values matter a lot.** No building here measures air speed, clothing or activity. ROBOD looks too warm for 76% of the occupied time with an air speed of 0.1 m/s, but for only 32% with 0.3 m/s.

## Energy study (simulation)

*Can occupancy information save HVAC energy while people stay comfortable?* Real occupancy and weather were played through a room simulator, and different ways of control were compared on the same days.

| SolAce, 260 test days | Electricity | Occupied hours outside the comfort limit, of 2,419 |
| --- | --- | --- |
| Always on | 2,090 kWh | 1 |
| Timetable from past use | −16.3% | 140 |
| **Current occupancy** | **−47.5%** (43.3 to 51.7) | 782 |
| Current occupancy and forecast arrivals | −47.2% | 772 |
| Perfect forecast of arrivals (upper limit) | −42.6% | 614 |

- The saving comes from letting empty rooms drift, and it costs comfort when people arrive.
- A forecast can make arrivals more comfortable, but that gain was small on the test data.
- ROBOD had only 9 complete test days, too few for a statistical test.

**These savings are simulated. No real building was controlled.**

## API

Full contract: [`contracts/openapi/occupancy-comfort.v1.yaml`](/contracts/openapi/occupancy-comfort.v1.yaml)

| Request | Answer |
| --- | --- |
| `POST /v1/occupancy/predict` | Occupancy now and forecast |
| `POST /v1/comfort/forecast` | Occupancy and comfort forecast, limits and allowed temperature range |
| `POST /v1/comfort/evaluate` | PMV, PPD, class and score for given conditions |
| `GET /v1/comfort/constraints` | Comfort limits of a zone |
| `GET /v1/comfort/zones/{zone_id}/score` | Comfort score of a zone over a period |
| `GET /v1/models`, `POST /v1/models/train`, `POST /v1/models/{model_id}/activate`, `POST /v1/evaluate` | Model management |

Every request needs a Keycloak token. Users reach the occupancy forecast, comfort forecast and zone score through the backend, under `/api/v1`.

A real answer for a ROBOD classroom, shortened:

```json
// POST /v1/occupancy/predict
{ "building_id": "b-robod", "zone_ids": ["z-robod-room1"],
  "issue_time": "2021-09-29T04:00:00Z", "horizons_min": [60] }

// Answer
{ "data_through": "2021-09-29T04:15:00Z",
  "predictions": [{
    "zone_id": "z-robod-room1",
    "current":  { "count": 19.0, "presence": true, "source": "MEASURED_COUNT", "measured": true },
    "forecast": [{ "horizon_min": 60, "lead_time_min": 45, "target_time": "2021-09-29T05:00:00Z",
                   "presence_prob": 0.9665, "count": 14.87, "count_lower": 12.19, "count_upper": 17.43 }]
  }] }
```

For other modules: [integration guide](/docs/integration/S2_FOR_STUDENT_5.md) and [example client](/ml-services/occupancy-comfort/examples/student5_client.py).

## Run it

Needs Docker Desktop, Java 21, Maven 3.9 and Python 3.12. Run every command from the repository root.

**1. Start the database, login service and backend**

```bash
./infrastructure/scripts/init-env.sh
docker compose up -d postgres keycloak
./infrastructure/scripts/create-dev-users.sh
./infrastructure/scripts/create-service-clients.sh
docker compose --profile app up -d --build backend
./infrastructure/scripts/create-service-logins.sh
```

**2. Install the Python packages and load the data.** First put the datasets in `data/raw/` and `data/external/`, as described in [`data/external/README.md`](/data/external/README.md).

```bash
python3.12 -m venv ml-services/.venv
ml-services/.venv/bin/pip install -c ml-services/constraints.txt -e ml-services/common -e "ml-services/data-ingestion[test]" -e "ml-services/occupancy-comfort[test,study]"
ml-services/.venv/bin/python infrastructure/scripts/load_datasets.py
./infrastructure/scripts/run-ingestion-worker.sh --drain
```

**3. Train and compare occupancy models**

```bash
./infrastructure/scripts/run-ml.sh occupancy occupancy.experiments occupancy --building b-robod
```

**4. Start S2**

```bash
docker compose --profile ml up -d --build occupancy-comfort occupancy-comfort-worker
```

- **Trained models are not in the repository.** On a new computer, train a model and activate it first. Until then, forecasts answer `409 MODEL_NOT_READY`.
- The energy study and the final test refer to the models of the original installation, so they do not run on a new database without changes.
- To update an existing installation, follow the [deployment guide](/docs/integration/S2_DEPLOYMENT.md).

## Tests

The tests start their own PostgreSQL, so Docker must be running. They do not need the datasets.

```bash
cd ml-services/occupancy-comfort
../.venv/bin/python -m pytest
```

They cover the ISO 7730 reference values, leaks from the future into training, wrong requests, missing tokens, changed model files, sensor gaps, the room simulator and the example client. In the team repository, GitHub runs them on every pull request.

## Limits

- **Simulation only:** no strategy was tried in a real building.
- **ROBOD is small:** 13 training days, and its test weeks are in the semester break.
- **The simulator uses assumptions,** such as ROBOD's floor area and fan. A second, simpler simulator showed 4% saving on ROBOD's validation data instead of 22%.
- **SolAce has no people counter and no humidity sensor.** Humidity is assumed to be 50%.
- **PMV describes groups, not individuals.** It gave the right class for about 30% of real votes in the survey test data.

## Documents

- [Method and all results](/docs/research/S2_OCCUPANCY_COMFORT.md)
- [Paper draft](/docs/research/S2_PAPER_DRAFT.md)
- [Guide for Student 5](/docs/integration/S2_FOR_STUDENT_5.md)
- [Deployment guide](/docs/integration/S2_DEPLOYMENT.md)
- [Architecture of the whole project](/docs/architecture/ARCHITECTURE.md)
- [Project status](/PROJECT_STATUS.md)

## The BuildingMind project

| Module | What it does | Folder |
| --- | --- | --- |
| S1 | Energy consumption forecasting | [`ml-services/forecasting`](/ml-services/forecasting) |
| **S2** | **Occupancy and thermal comfort (this page)** | [`ml-services/occupancy-comfort`](/ml-services/occupancy-comfort) |
| S3 | Anomaly and waste detection | [`ml-services/anomaly-detection`](/ml-services/anomaly-detection) |
| S4 | Digital twin (in progress) | [`ml-services/digital-twin`](/ml-services/digital-twin) |
| S5 | Agentic AI and optimisation (not started) | [`agentic-ai`](/agentic-ai), [`ml-services/optimization`](/ml-services/optimization) |

**Built with:** Python 3.12, FastAPI, scikit-learn, XGBoost, PyTorch, pythermalcomfort, PostgreSQL 16, Keycloak, Docker, and a Spring Boot backend.

**Use of AI:** Claude and Claude Code were used heavily for the code, tests and documents of this project.

**Credits:** the BuildingMind team, and the authors of ROBOD (Tekler et al., 2022), the NEST dataset (Heer et al., 2024) and the ASHRAE Global Thermal Comfort Database II (Földváry Ličina et al., 2018).
