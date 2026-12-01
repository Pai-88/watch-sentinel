# Sentinel

Personalised illness early warning from Apple Watch data, using a per-user physiological baseline.

![Synthetic timeline with two detected illness episodes](pipeline/sentinel_timeline.png)

## At a glance

- **Status: validated on synthetic data only.** No real-world validation yet.
- Python pipeline: working, 16 tests passing.
- iOS app (SwiftUI + HealthKit): builds; not yet run on a device.
- Four signals: resting heart rate, HRV (SDNN), respiratory rate, wrist temperature.
- Synthetic result: two of two simulated illnesses detected two days before onset, no false alarms on healthy days.

## How it works

- The iOS app exports daily HealthKit metrics as JSON; the pipeline scores each day.
- Each metric is compared with the user's own trailing 28-day median, not a population norm.
- The baseline window is shifted by one day, so day *t* is scored only against earlier days.
- Median and MAD replace mean and standard deviation, so past illnesses do not become the new normal.
- A day is scored only when at least three of four metrics deviate in the illness direction; a lone outlier scores zero.

```
Apple Watch ──▶ HealthKit ──▶ Sentinel.app ──▶ JSON export
                                                   │
                                                   ▼
             alerts ◀── risk score ◀── robust z ◀── daily metrics
```

<details>
<summary>Signals and expected direction</summary>

| Metric | Moves | Why |
|---|---|---|
| Resting heart rate | up | sympathetic drive, raised metabolic demand |
| HRV (SDNN) | down | parasympathetic withdrawal under immune stress |
| Respiratory rate | up | measured during sleep, so movement does not confound it |
| Wrist temperature | up | Apple's sleeping wrist temperature deviation |

The agreement gate scales to the metrics present in an export: three of four, two of three, or both of two. Wrist temperature and respiratory rate need sleep tracking, and wrist temperature needs Series 8 or later.

</details>

<details>
<summary>Synthetic results and what they show</summary>

120 simulated days with two illness episodes:

```
illness at day 45: DETECTED, lead time +2 days
illness at day 95: DETECTED, lead time +2 days
false alarms on healthy days: 0
```

The simulator injects drift two days before onset, so a two-day lead confirms the pipeline is wired correctly and cannot see ahead. It is not a performance claim. Published wearable studies report roughly one to three days of lead with more false alarms. Two tests fail if the one-day baseline shift is removed, and `test_baseline_survives_a_previous_illness` guards the robust baseline.

</details>

## Repository layout

```
pipeline/   detector, tuner, plotting, synthetic data generator
tests/      16 tests, including two that check the detector cannot see ahead
ios/        SwiftUI + HealthKit exporter and its Xcode project
```

## Getting started

Requires `numpy`, `pandas`, `matplotlib` and `pytest`.

```bash
python3 pipeline/make_synthetic.py   # generate the dataset
python3 pipeline/sentinel.py         # detect and evaluate
python3 pipeline/tune.py             # sweep the gate and threshold
python3 pipeline/plot.py             # write the timeline figure
python3 -m pytest tests -q           # run the tests
```

To use your own data, build the app ([ios/README.md](ios/README.md)), export from your iPhone, place the JSON in `pipeline/data/` and point `load()` at it. Re-run `tune.py` first: the shipped constants were fitted to two synthetic events.

## Limitations

- Not yet tested on a person; every number comes from simulated data.
- Thresholds tuned on two events.
- Single subject by design (n = 1, self-reported onset dates, no control).
- Detects deviation, not diagnosis: infection, overtraining, a hangover or a hot bedroom look similar.
- Needs about four weeks of history before scoring.
- Not a medical device.

## Licence

No licence file is included yet.
