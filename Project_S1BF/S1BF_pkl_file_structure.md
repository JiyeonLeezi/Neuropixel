# S1BF Neuropixels Slider Analysis — Output File Structure

Pipeline: `AnalysisLite` notebook (SpikeGLX `.nidq.bin` / `.imec0.ap.bin` + Kilosort4 / Bombcell + slider CSV).

The pipeline writes four rat-level pickle files into the experiment folder (`folderPath`) and one move-PSTH file per recording in `move_data/`.

## Conventions

- **Outer key** of every rat-level file is the recording name (`rk`), e.g. `rat23_ap2560_ml4100_dv1250`.
- **Time** is in seconds relative to each trial's `nidq_start` (movement onset = 0), unless stated otherwise.
- **Key names**
  - `speed50`: commanded speed 50 mm/s
  - `angle0`, `angleneg45`: movement angle in degrees (`neg` = negative); 180° is added when `direction == 0`
  - `trial1`, `trial2`, ...: 1-indexed, chronological within each (speed, angle) condition
  - `neural94`: Kilosort cluster 94
- All signals are on the **nidq clock**. Spike times are converted from the imec clock with a linear sync fit.

## Trial labeling (CSV ↔ trigger)

Each row of the slider-control CSV (one movement command: `cmd_speed`, `stepper_ang`, `direction`, `start_time` on the PC clock) is paired with one motor-trigger onset detected on the nidq trigger channel:

- If more trigger onsets than CSV rows are detected (e.g. test moves at the start), the **last n triggers** are used for n CSV rows. Fewer triggers than rows is an error.
- Rows are paired with triggers **in order**.
- As a consistency check, a line (offset + clock drift) is fitted between CSV times and trigger times. Any row deviating by more than **1 s** from that line raises an error.

---

## 1. `<rat>_rawData.pkl` — raw traces and spikes (largest file, several GB)

```
raw[rk]
├── slider[speedX][angleY][trialK] = {t, v}      # slider voltage trace
├── optic [speedX][angleY][trialK] = {t, v}      # optic sensor voltage trace
├── neural<cid>[speedX][angleY][trialK] = array  # spike times of that unit
└── meta                                         # same as in _meta.pkl (below)
```

- Each trial window spans `[movement start − 1 s, estimated movement end + 1 s]` (`STORE_PAD_S`), clipped at the recording edges.

## 2. `<rat>_meta.pkl` — lightweight summary

```
metaAll[rk]
├── meta
│   ├── ratName, binName, csvName, calName
│   ├── nidq_fs, imec_fs, sync_slope, sync_offset    # imec -> nidq clock fit
│   ├── unit_source (Bombcell / KS label), goodClusterIDs
│   ├── spList, angList, pad_s, time_ref
│   └── trials  (DataFrame, one row per movement)
│         rec, csv_row, cmd_speed, stepper_ang, trial,
│         nidq_start (absolute nidq time, s), trig_end, trig_dur, move_end,
│         win_start, win_end, win_clipped
└── contact     # same as anaData.contact (below)
```

Used when only the trial table or contact windows are needed, without loading rawData.

## 3. `<rat>_anaData.pkl` — mean traces and contact analysis

```
ana[rk]
├── params          # analysis settings + binName
├── meanSlider  [speedX][angleY] = {t, v}    # trial-mean slider trace
├── meanOptic   [speedX][angleY] = {t, v}    # trial-mean optic trace
├── meanCalOptic[speedX][angleY] = {t, v}    # calibration recording, mean optic trace
├── subtOptic   [speedX][angleY] = {t, v}    # meanOptic − meanCalOptic
├── contact     [speedX][angleY] = {start, end, source="slider",
│                                   trial: {trialK: {start, end}}}   # final contact window
├── contactOptic[speedX][angleY] = {start, end}                      # optic-based contact window
├── contactV    [angleY] = {V_start, V_end, V_start_sd, V_end_sd}    # slider voltage at contact
├── windows     (DataFrame) all analysis windows per trial:
│                 movement, contact (condition median and per trial),
│                 background pre / post, stored window
└── compare     (DataFrame) optic vs. slider contact window per condition
```

The final contact window is determined from the slider voltage. The optic-based window is kept for comparison.

## 4. `<rat>_FR.pkl` — firing rates

```
fr[rk]
├── neural<cid>[speedX][angleY][trialK] = {contact, contact_norm, contact_trial,
│                                          move, bg, bg_pre, bg_post}   # rates [Hz]
├── trials   (DataFrame) unit × trial: spike counts (n_*), window lengths (dur_*), rates (*_FR), covered
├── summary  (DataFrame) unit × speed × angle:
│              *_FR_mean / *_FR_sem / *_n_valid,
│              contact_bg_ratio (+ SE), contact_minus_bg,
│              p_contact_vs_bg, p_move_vs_bg   (paired Wilcoxon signed-rank)
└── params
```

| Rate | Window |
|---|---|
| `contact` | Condition-median contact window |
| `contact_trial` | Each trial's own contact window |
| `contact_norm` | Median contact window scaled to each trial's duration |
| `move` | Trigger start → trigger end |
| `bg_pre` | 1 s before movement onset |
| `bg_post` | 1 s after estimated movement end |
| `bg` | `bg_pre` + `bg_post` combined |

## 5. `move_data/<rk>_moves_win10ms_step1ms.pkl` — moving-window PSTH (one file per recording)

```
{"data": {cid: {speed (float): {angle (float): {
             t, mean_rate, mean_spk, n_cov,              # PSTH time course
             n_trials, trial, nidq_start, trig_end, move_end,
             win_start, win_end, spk (list, one array per trial)}}}},
 "rec": rk,
 "binName": ...,
 "params": {WIN_MS, STEP_MS, MIN_COV, PRE_S, POST_S, CLIP_TO_NEIGHBORS, ...}}
```

- Rectangular, centered 10 ms window with 1 ms steps. Time 0 is the movement onset (`nidq_start`).
- Each trial's window is clipped so it never reaches into the previous or next movement. A time point is kept when at least 50% of trials cover it (`MIN_COV`).
- Unlike the other files, unit, speed and angle keys here are numbers (`94`, `50.0`, `-45.0`), not strings.

## 6. Auxiliary files (sanity-check cells)

| File | Location | Content |
|---|---|---|
| `slider_traj.pkl` | experiment folder | `[speedX][angleY]` → slider trajectory averaged over all recordings and trials (`t, v, sd, n, end`) |
| `avg_slider_32cond.pkl` | notebook folder | `meanSlider` from anaData averaged across sessions (`t, v`) |
| `slider.pkl` | notebook folder | `meanSlider` of a single session |
