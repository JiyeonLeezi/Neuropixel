# Pickle files saved by AnalysisCode_1123 / AnalysisSimple_1123

There are **four kinds** of pickle files across the two notebooks. Three are written by `AnalysisCode` cells 69–70; the fourth (`loop_data/*.pkl`) is written by both notebooks.

| File | Written by | Granularity | Size (rat20, rec13) |
|---|---|---|---|
| `<folderPath>/<rat>_rawData.pkl` | Code cell 70 (`merge_save`) | one per rat, holds several rec# | 843 MB |
| `<folderPath>/<rat>_anaData.pkl` | Code cell 70 | one per rat | 114 MB |
| `<folderPath>/<rat>_FR.pkl` | Code cell 70 | one per rat | 9.5 MB |
| `<folderPath>/loop_data/<rat>_rec#_bin10ms_smooth0.pkl` | Code cell 92, Simple cell 33 | one per recording | – |

All times are in seconds relative to **nidq_start (movement onset) = 0**. The only exception is loop_data, which is relative to **forward-move onset = 0**. Key naming: `speed50`, `angleneg45` (−45°), `trial1`. Trial numbers count from 1 in chronological order within each condition.

## 1. `<rat>_rawData.pkl` — per-trial raw data

```
rec13
 |- neural94                       one key per good unit (all units, not just the selected one)
 |   |- speed50 / angle0 / trial1 -> spike times [s]
 |                                  only spikes inside [move start - 1 s, est. move end + 1 s]
 |- slider / speed# / angle# / trial# -> Struct(t, v)   nidq ch0 trace, same window
 |- optic  / speed# / angle# / trial# -> Struct(t, v)   nidq ch1 trace, same window
 |- meta
     |- ratName, binName, csvName, nidq_fs, imec_fs
     |- sync_slope, sync_offset          imec -> nidq clock fit
     |- pad_s (= STORE_PAD_S), time_ref ("nidq_start")
     |- spList, angList, goodClusterIDs
     |- trials   DataFrame, one row per move:
                 cmd_speed, stepper_ang, nidq_start, trig_end, trig_dur, csv_row, trial,
                 move_start_abs, move_end_abs, win_start, win_end, win_clipped, rec
```

Most of the size comes from the slider/optic traces. Only spikes inside each trial window are stored, so **spikes between trials are not in this file**. That is why cell 92 re-reads spikes from the kilosort folder.

## 2. `<rat>_anaData.pkl` — contact windows and rate windows

```
rec13
 |- params         parameters actually used (thr_up, BG_SEC, DEPTH_FRAC, REF_SPEED, MOVE_EDGE_FRAC, ...)
 |- meanOptic    / speed# / angle# -> Struct(t, v)   trial-mean optic
 |- meanSlider   / speed# / angle# -> Struct(t, v)
 |- meanCalOptic / speed# / angle# -> Struct(t, v)   calibration recording
 |- subtOptic    / speed# / angle# -> Struct(t, v)   main - calibration
 |- contact      / speed# / angle# -> {start, end, source="slider",
 |                                     trial: {trial#: {start, end}}}   FINAL contact window
 |- contactOptic / speed# / angle# -> {start, end}   optic-based (cell 66)
 |- contactV     / angle#          -> {V_start, V_end, V_start_sd, V_end_sd}   slider voltage at 50 mm/s
 |- compare        DataFrame: optic vs slider window per condition (compareDf)
 |- windows        DataFrame, one row per trial:
                   speed, angle, trial, nidq_start, trig_dur, true_dur,
                   trig_start/end, move_start/end, contact_start/end (condition median),
                   contact_start_trial/end_trial (this trial), bg_pre_start/end,
                   bg_post_start/end, store_start/end
```

The `windows` table is the input to the FR calculation. Changing the contact-window or BG definitions changes this table.

## 3. `<rat>_FR.pkl` — firing rates (smallest and most used)

```
rec13
 |- neural94 / speed# / angle# / trial# -> {contact, contact_norm, contact_trial,
 |                                          move, bg, bg_pre, bg_post}   [Hz]
 |- trials    DataFrame, unit x trial: n_<kind>, dur_<kind>, <kind>_FR, covered, ...
 |- summary   DataFrame, unit x speed x angle:
 |            n_trials, <kind>_FR_mean / _sem / _n_valid,
 |            contact_bg_ratio (+ _se), contact_minus_bg, p_contact_vs_bg, p_move_vs_bg
 |- params    kinds, pad_s, time_ref, contact_source + all anaData params
```

The tuning plots (cells 80–84) and the vector field (cell 86) use only `summary`.

## 4. `loop_data/<rat>_rec#_bin10ms_smooth0.pkl` — round-trip loop PSTH

```
data
 |- <cid:int>
     |- <speed:float>
         |- "0to180" / "45to225" / "90to270" / "-45to135"   (fwd = first move's angle)
             |- t, mean_rate [Hz], mean_spk [spikes/bin], n_trials
             |- win_start, win_end, fwd_start, fwd_end, ret_start, ret_end   (per trial)
rec, binName, params
(Simple version only: csvName, csv_rule, sync_slope, sync_offset)
```

The file name contains `BIN_MS` and `SMOOTH_SIGMA_BINS`, so changing those settings creates a **new file** and leaves the old one in place.


```
rat20_rec1_bin10ms_smooth0.pkl
├─ "data"                       <- main results
│   └─ 2                        <- cluster ID (int)
│       └─ 50.0                 <- speed [mm/s] (float)
│           └─ "-45to135"       <- angle pair "<forward>to<return>"
│               ├─ "t"          time axis [s] (forward start = 0)
│               ├─ "mean_spk"   mean over trials (spike count / bin)
│               ├─ "mean_rate"  mean over trials (Hz)
│               ├─ "n_trials"   number of trials used (usually 10)
│               ├─ "win_start", "win_end"   trial window start / end [s] (one value per trial)
│               └─ "fwd_start", "fwd_end", "ret_start", "ret_end"   move start / end [s] (one value per trial)
├─ "rec"           "rec1"
├─ "binName"       recording name (e.g. rat20_ap3000_ml4600_dv800_g0_t0)
├─ "csvName"       CSV file that was used
├─ "csv_rule"      how the CSV was found (CSV_MAP / folder / name / rows+time)
├─ "sync_slope", "sync_offset"   imec -> nidq clock fit
└─ "params"        BIN_MS, SMOOTH_SIGMA_BINS, PRE_S, POST_S, MAX_GAP_S,
                   MOVE_EDGE_FRAC, EXTRA_MARGIN_S, thr_up, thr_down, time_ref

```

## How to load

Files 1–3 were written by `save_pkl`, which converts the attribute-access objects (`Struct`) into plain dicts. Read them with `load_pkl` to get `.` access back. File 4 is a plain dict written directly with `pickle.dump`.

```python
# Files 1-3: load_pkl restores attribute access (d.a.b)
FR = load_pkl(os.path.join(folderPath, ratName) + "_FR.pkl")
FR.rec13.summary.head()                            # unit x speed x angle table
FR.rec13.neural94.speed50.angle0.trial1.contact    # one trial's contact FR [Hz]

ana = load_pkl(os.path.join(folderPath, ratName) + "_anaData.pkl")
ana.rec13.contact.speed400.angle45                 # final (slider-based) contact window

# File 4: plain dict -> use pickle directly and ["key"] access
with open(os.path.join(folderPath, "loop_data", f"{ratName}_rec13_bin10ms_smooth0.pkl"), "rb") as f:
    loop = pickle.load(f)
loop["data"][94][400.0]["0to180"]["mean_rate"]
```

`rawData.pkl` is about 0.8 GB per recording, so if you do not need spikes or traces, loading only `FR.pkl` and `anaData.pkl` is much faster. Applying fix (g) from the code guide adds one more file, `<rat>_meta.pkl`, which holds only the meta.
