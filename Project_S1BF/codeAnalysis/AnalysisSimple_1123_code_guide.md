# AnalysisSimple_1123.ipynb 코드 해설 & 수정 가이드

- 대상 파일: `AnalysisSimple_1123 (1).ipynb` (37 cells)
- 작성: 2026-12-07
- 구성: 0) 전체 구조 → 1) 한 줄 해설 → 2) 함수별 역할 & 수정 포인트 → 3) main 흐름 도식 & 셀 35 수정 코드 → 4) 알려진 문제 목록

---

## 0. 전체 구조 한눈에 보기

| 셀 | 섹션 | 내용 | main에서 실제 호출? |
|---|---|---|---|
| 0–3 | Setup | import, 커널 확인 | – |
| 6 | Function 1 | `SGLX_readMeta` (SpikeGLX meta/bin 리더) | 일부 사용 |
| 8 | Function 2 | `bpfft` (FFT band-pass) | 미사용 |
| 10 | Function 3 | `sliderLog` (CSV 파싱) | `classifyCsv`만 사용 |
| 12 | Function 4 | 접촉(beam-break) 구간 검출 | 미사용 |
| 14 | Function 5 | ridge histogram | 미사용 (깨져 있음) |
| 16 | Function 6 | clock 정렬 | `rising_edges`만 사용 |
| 18 | Function 7 | raster plot | 미사용 |
| 20 | Function 7-1 | loop histogram | 핵심 사용 |
| 22, 24 | Function 8 | firing rate 계산 / tuning plot | 미사용 |
| 26 | Function 9 | 저장 컨테이너 | 미사용 (`rec_key`만 사용) |
| 28 | Helper | npy/tsv 리더, `make_valid_name` | 일부 사용 |
| 31 | Main 1 | 파일 목록 수집 | 실행됨 |
| 33 | Main 8 | 전 recording 일괄 처리 → pkl 저장 | 실행됨 (핵심) |
| 34 | Main | pkl → mean-trace 그림 | 실행됨 |
| 35 | Main | Neural RDM | NameError로 실패 (저장된 출력에서 확인) |

이 "Simple" 노트북은 원본 노트북의 함수 셀은 거의 다 가져왔지만 main은 셀 31, 33, 34, 35만 남긴 버전이다. 그래서 정의는 되어 있지만 필요한 전역변수(`updateCsv`, `beam_break`, `RASTER_MODES`, `nidq_V` 등)가 이 노트북 어디에서도 만들어지지 않는 함수가 많다. 수정할 때 가장 먼저 알아둘 점이다.

---

## 1. 한 줄 해설

### 1-A. Setup

#### Cell 2
- `import sys; print(sys.executable)` → 현재 커널의 파이썬 경로 출력 (저장된 출력: `/miniconda/envs/ml-data-science-kernel-py311/bin/python`). conda env 확인용.
- `# pip install ipympl`, `# %pip install pyvista` → 주석. `ipympl`을 설치하면 `%matplotlib widget`(인터랙티브 그림)을 쓸 수 있다.

#### Cell 3 (import)
- `%matplotlib inline` → 그림을 정적 PNG로 셀 아래에 그린다.
- `os, re, glob, Path` → 경로 조작, 정규식(파일명 파싱), 재귀 파일 검색.
- `numpy as np, pandas as pd` → 배열, 표(CSV, trial table).
- `Rectangle` → raster plot의 contact 구간 주황색 음영. `Line2D` → 범례 handle용이지만 현재 미사용.
- `blended_transform_factory` → 셀 34 scale bar (x = axes 좌표, y = data 좌표).
- `Axes3D` → 3D projection 등록. 최신 matplotlib에서는 불필요하지만 무해.
- `seaborn as sns` → `plot_cluster`의 palette에만 사용.
- `pickle` → 결과 저장.
- `scipy.io as sio` → `.mat` 저장용, 현재 미사용.
- `uniform_filter1d` → boxcar 이동평균. `find_peaks` → 미사용. `wilcoxon` → `_paired_p`. `gaussian_filter1d` → histogram smoothing.
- `import analyFunc as aF` → 외부 `.py` 모듈. 노트북 전체에서 `aF.`가 한 번도 쓰이지 않는다. 파일이 없으면 ImportError만 나므로 지워도 된다.
- `%load_ext autoreload` / `%autoreload 2` → 외부 `.py`를 고치면 자동 reload.

### 1-B. Function 1 — `SGLX_readMeta` (Cell 6, 전부 `@staticmethod`)

배경: SpikeGLX `.bin`은 int16이 시간별로 interleave된 구조 `[t0ch0, t0ch1, …, t0chN-1, t1ch0, …]`이고, `.meta`는 `key=value` 텍스트이다.

**`ReadMeta(binName, path)`**
- `name = os.path.splitext(os.path.basename(binName))[0]` → 마지막 확장자 하나만 제거 (`x.nidq.bin` → `x.nidq`).
- `metaName = name + ".meta"`, `metaPath = Path(path) / metaName` → `x.nidq.meta`.
- `for line in f.read().splitlines()` → 한 줄씩, `=` 없는 줄은 건너뜀.
- `tag, _, val = line.partition("=")` → 첫 번째 `=`에서만 자르므로 값에 `=`가 있어도 안전.
- `if tag.startswith("~")` → `~imroTbl` 같은 태그에서 `~` 제거.
- 반환값은 모든 값이 문자열인 dict. 쓰는 쪽에서 `float()`/`int()` 변환 필요.

**`ReadBin(samp0, nSamp, meta, binName, path)`**
- `nChan = int(meta["nSavedChans"])` → 저장 채널 수.
- `nFileSamp = fileSizeBytes / (2*nChan)` → 파일 전체 샘플 수 (int16 = 2 byte).
- `samp0`/`nSamp` clamp → 파일 범위를 넘지 않게.
- `f.seek(samp0 * 2 * nChan)` → byte offset.
- `np.fromfile(f, dtype="<i2", count=nSamp*nChan)` → little-endian int16.
- `.reshape((nRead, nChan)).T.astype(np.float32)` → `[nChan × nSamp]`. docstring은 float64라고 하지만 실제로는 float32.

**`ReadSyncBin(...)`**
- `sync_idx = nChan + imec_SY - 1` → 1-based sync 채널 위치 (SY=1이면 마지막 채널).
- `byteOffset` = 첫 샘플 위치 + sync 채널까지의 offset.
- `reshape((nGot, nChan))[:, 0]` → 각 row의 첫 원소가 sync 값.
- 주석은 "strided read"지만 실제로는 전 채널을 읽고 슬라이싱 → 메모리 절약 효과 없음. 반환 shape `(1, n)`.

**`SampRate(meta)`** → `typeThis`(`imec`/`nidq`/`obx`)에 따라 `imSampRate`/`niSampRate`/`obSampRate`.

**`Int2Volts(meta)`** → int16 → V 계수 = `AiRangeMax / MaxInt`. imec에 `imMaxInt`가 없으면 512(NP1.0).

**`OriginalChans(meta)`** → `snsSaveChanSubset`이 `all`이면 `1..N`, 아니면 `"0:33,36:37"`을 펼쳐 +1(1-based).

**`ChannelCountsIM/NI/OBX`**
- IM: `snsApLfSy` → (AP, LF, SY). ap.bin이면 예: `384,0,1`.
- NI: `snsMnMaXaDw` → (MN, MA, XA, DW). MN = multiplexed neural, MA = multiplexed aux, XA = 일반 analog, DW = digital word.

**`ChanGainNI(ichan, savedMN, savedMA, meta)`** → `ichan`은 1-based. MN 범위면 `niMNGain`, MA 범위면 `niMAGain`, 그 외(XA)는 1.

**`ChanGainsIM(meta)`**
- `np1_imro` 목록의 probe type이면 `imroTbl`에서 채널별 AP/LF gain 파싱(`_parse_imro_gains`).
- 아니면 `imChan0apGain`, 또는 probe type별 고정값 (NP2.0 21/24 → 80, 2013 → 100, 모르면 1).
- `APChan0_to_uV = 1e6 * fI2V / APgain[0]`.

**`GainCorrectNI/OBX/IM(dataArray, chanList, meta)`**
- 채널마다 `conv = fI2V / gain`을 곱한다. `chanList`는 1-based.
- `out = dataArray` → 원본 배열을 in-place로 수정. 원본 보존이 필요하면 호출 전에 `.copy()`.
- IM 버전: `k = chans[j-1]`(acquisition index) → `k <= nAP`이면 AP gain, `k <= 2*nAP`이면 LF gain, sync는 `continue`.

**`ExtractDigital(dataArray, meta, dwReq, dLineList)`** → stream별 digital word 채널(`digCh`)을 계산하고 `(word >> line) & 1`로 각 line의 bit를 `[nLines × nSamp]` uint8로 반환.

**`parseFileName(fileName)`** → `run_g0_t0.imec0.ap.bin` → `('run', 'g0', 't0', 'imec0', 'ap')`.

**`_matlab_str2num_list(s)`** → `"0:33,36,40"` → `[0..33, 36, 40]` (`a:b`는 b 포함).

**`_parse_imro_gains(imroTbl)`** → 괄호 그룹을 뽑고 첫 그룹(header)은 버림. 각 그룹의 `toks[3]`, `toks[4]` = AP/LF gain.

### 1-C. Function 2 — `bpfft(v, rate, fo, f1)` (Cell 8)
- `v` → 1D float.
- `ffo = round(fo*n/rate)`, `ff1 = round(f1*n/rate)` → Hz를 FFT bin 번호로.
- `fb = np.fft.fft(v)`.
- `if fo == 0: ffo = -1` → 저역 차단 없음(DC 유지).
- 0으로 만드는 세 구간: (1) `[0 … ffo]` DC 포함 저주파, (2) `[ff1 … n−ff1]` 고주파 전체(양/음), (3) `[n−ffo … n−1]` 음의 저주파.
- `np.real(np.fft.ifft(fb))`.
- brick-wall이라 ringing이 생긴다. main 미사용.

### 1-D. Function 3 — `sliderLog` (Cell 10)

**`getCsv(csvFiles)`** → 목록을 출력하고 `input()`으로 번호를 받는다. 대화형이라 batch(셀 33)에서는 미사용.

**`classifyCsv(data, motor_start, motor_end)`** (main에서 사용)
- `data.copy()` → 원본 보호.
- `direction == 0` → `stepper_ang += 180`. 같은 축의 반대 방향을 다른 각도로 구분 (45° + direction 0 → 225°).
- `spList`, `angList` → 정렬된 고유값.
- `data["nidq_start"] = motor_start` → CSV 행 수와 trigger 수가 같아야 함 (다르면 ValueError).
- `start_time`, `end_time`의 `pd.to_datetime` → 계산만 하고 미사용. 셀 33 출력의 `UserWarning: Could not infer format` 경고가 이 두 줄에서 나온다. 지우거나 `format="mixed"`를 넣으면 사라진다.
- `trig_dur = end − start`, `trig_end = motor_end`.
- `drop(columns=[direction, result, notes, end_time])`.
- 반환: `(spList, angList, data)`.

**`groupingCsv(data, spList, angList)`** → `csvGroup["sp_50"]["ang_45"] = DataFrame`. `repeatTime` = 조건당 평균 반복 횟수.

### 1-E. Function 4 — 접촉(beam-break) 구간 검출 (Cell 12)

**`moving_avg_resample(t, x, target_dt)`** → 이름과 달리 이동평균이 아니라 선형 보간 리샘플링만 한다.

**`find_beam_break_window(t, x, ...)`** (threshold 방식)
- 0.1 ms grid로 리샘플링 → 10 ms boxcar 평활(`uniform_filter1d`, `mode="nearest"`).
- `baseline_mask_fn(t_rs)`로 baseline 구간 → mean/std.
- `threshold = mean − n_std·std`, `below = x_smooth < threshold`.
- `search_mask_fn`이 있으면 `below &= search_mask`.
- `np.diff(below)` → `+1` = run 시작, `−1` = run 끝. 처음/끝이 이미 below면 `np.r_`로 보정.
- `min_len` 미만 run 제거 → 가장 긴 run 선택. `event_end = t_rs[e-1]`.

**`nearest_preceding_peak` / `nearest_following_peak`** → `find_peaks` 결과 중 target 이전의 마지막/이후의 첫 peak. `lo`/`hi` 범위 제한. 없으면 target 그대로 반환.

**`find_contact_window_depth(t, x, onset, offset, ...)`** (깊이 비율 방식)
- `b_pre = median(onset 이전)`, `b_post = median(offset 이후)` → 직선 baseline으로 drift 보정.
- `noise = std(pre − b_pre)`.
- `drop = baseline − x_smooth` (빔이 가려지면 양수).
- `iMin = argmax(drop)` (onset~offset), `depth = drop[iMin]`.
- `thr = max(depth_frac·depth, n_std·noise)`. `depth <= noiseFloor`이면 None.
- `iMin`에서 좌우로 `drop > thr`가 끊기는 곳까지 확장 → `i0`, `i1`.
- `extend_to_noise=True` → 시작점을 noise floor 이탈 지점까지 당김.
- `min_duration_ms` 미만이면 None.
- 주의: onset 이전/offset 이후 구간이 비면 NaN, `idxS`가 비면 에러.

**`snap_within`** → `max_ms` 안에 있는 peak로만 snap.

**`trial_onset_sec(tStart, tDur)`** → trace가 `tStart − tDur/2`에서 시작한다고 보고 trace 안의 nidq_start 시각을 계산. 전역 `nidq_fs` 필요.

**`smooth_slider(x)`** → `SLIDER_SMOOTH_MS` centered 이동평균. 전역 `SLIDER_SMOOTH_MS`, `nidq_fs`가 이 노트북에 정의되어 있지 않다.

**`trial_slider(T, k)`** → k번째 trial의 slider trace, nidq_start 기준 시간축, 움직임 범위 `(0, tDur + 0.05·trueDur)`.

**`find_crossing_time(t, x, level, t_lo, t_hi)`**
- `direction = sign(x[끝] − x[시작])`.
- `y = direction·(x − level)` → level을 지나면 0 이상.
- 시작부터 이미 지나 있거나 끝까지 못 지나면 NaN.
- 두 샘플 사이 선형 보간.

### 1-F. Function 5 — ridge histogram (Cell 14)
- `build_ridge_datasets(cluster, csvGroup, angList, spList)` → angle마다 모든 speed의 spike 상대시각(−0.5~2.0 s)을 long-format DataFrame으로. `csvGroup`에 `spike_timing` 컬럼 필요. 인자 `cluster`는 미사용.
- `plot_cluster` → 3×3 grid 가운데를 비우고 8개 angle을 나침반 위치에 배치 (`angle_order=[135,90,45,180,0,225,270,-45]`). 각 칸 speed 4행(`n = 4` 하드코딩).
- `draw_ridgeplot`이 어디에도 정의되어 있지 않아 호출 시 NameError.

### 1-G. Function 6 — clock 정렬 (Cell 16)
- `imec2nidq(t_imec)` → `sync_slope·t + sync_offset` (전역 사용). 셀 33은 이 함수 대신 지역변수 `slopeB`/`offsetB` 사용.
- `rising_edges(sig, fs, thr_frac=0.5)` (main 사용): `thr = min + 0.5·(max−min)` → `above` → `np.diff == 1` → `+1`(첫 high 샘플) → `/fs`. 1 Hz sync pulse의 edge 시각.

### 1-H. Function 7 — raster plot (Cell 18)
- `safe_mean` → NaN 무시 평균, 비면 NaN.
- `window_geometry(dur, pad_s)` (여러 곳에서 쓰는 핵심 규칙)
  - `trueDur = dur / (1 − MOVE_EDGE_FRAC)` → trigger가 실제 움직임의 95%만 덮는다고 가정.
  - `marginStart = 0`, `marginEnd = MOVE_EDGE_FRAC·trueDur + EXTRA_MARGIN_S`.
  - 추정 실제 움직임 끝 = `trig_end + marginEnd`.
- `raster_geometry(dur, mode)` → `RASTER_MODES[mode]`로 pad와 BG 길이 결정 (`scale`: `pad = (win_scale−1)/2·trueDur`, `fixed`: `pad = pad_s`). `RASTER_MODES`가 이 노트북에 없다.
- `raster_tag` / `raster_label` → 파일명 suffix, 제목 문자열.
- `compute_spike_windows(spike_sec, csv, mode)` → trial마다 `spike_timing`(확장 window 내 절대시각), `spike_rates`(trigger 구간), `BG_FR`(움직임 바깥 앞뒤 `bgLen`), `flank_FR`(pad 구간).
- `count_window_overlaps` → 인접 trial 확장 window 겹침 수.
- `plot_speed_grid` → speed별 subplot, 색 = angle. 회색 점선 0과 `t1`, 검정 파선 `t1 + mE`, 주황 박스 = `beam_break` contact.
- `plot_angle_grid_norm` → angle별 subplot, 색 = speed, x = `spRel / t1`.
- `raster_out_dir` → `<binPath 상위>/raster_plots/spikeFigures_<cid>`.
- `save_rasters` → mode마다 `compute_spike_windows(updateCsv)` → `groupingCsv` → 그림 두 장 저장. 기존 파일은 skip.
- 필요 전역 `beam_break`, `cmap_ang`, `cmap_sp`, `legend_handles_*`, `updateCsv`, `binPath`, `angList`가 이 노트북에 없다.

### 1-I. Function 7-1 — loop histogram (Cell 20, main의 엔진)

**`move_end_est(row)`** → `trig_end + marginEnd`.

**`loop_trials(csv, sp, base)`** — 한 speed, 한 각도 쌍의 왕복 trial 만들기
- `pair = {base % 360, (base + 180) % 360}` (`-45` → {315, 135}).
- `M` = 해당 speed + 쌍에 속하는 move, `nidq_start` 순 정렬.
- `fwdAng = M["stepper_ang"].iloc[0]` → 첫 move 방향을 forward로 정의. `retAng` = 나머지.
- `while` 루프: (fwd, 다른 각도)이면 한 쌍으로 묶고 `i += 2`, 아니면 경고 후 `i += 1`.
- 쌍마다:
  - `fS, fE` = forward 시작/추정 끝, `rS, rE` = return 시작/추정 끝.
  - `lo`: 직전 쌍 return 끝이 `MAX_GAP_S` 안이면 그 시점, 아니면 `fS − PRE_S`.
  - `hi`: 다음 쌍 forward 시작이 `MAX_GAP_S` 안이면 그 시점, 아니면 `rE + POST_S`.
  - → 이웃 trial과 window가 겹치지 않게 하는 규칙.
  - `edges = np.arange(lo − fS, hi − fS + binW, binW)`, `counts`, `rate = counts/binW`, `spkNum`, 필요시 gaussian.
  - `trials.append({t, rate, spkNum, spk, lo, hi, fwd_end, ret_start, ret_end})` (모두 fS 기준).
- trial별 `rate`/`spkNum`은 `mean_rate`가 쓰지 않고 pkl에도 저장되지 않는다(사실상 버려짐).
- 전역 의존: `spike_sec`, `BIN_MS`, `SMOOTH_SIGMA_BINS`, `PRE_S`, `POST_S`, `MAX_GAP_S`, `MOVE_EDGE_FRAC`, `EXTRA_MARGIN_S`. 특히 `spike_sec`는 인자가 아니라 전역.

**`mean_rate(trs)`**
- `edges` = 모든 trial `lo` 최솟값 ~ `hi` 최댓값.
- `cnt` = spike histogram 합, `cov` = 그 bin을 완전히 포함하는 trial 수.
- `cov >= max(1, 0.5·nTrial)`인 bin만 값, 나머지 NaN. `m = cnt/(cov·binW)` [Hz], `mSpk = cnt/cov` [spikes/bin].
- 평활은 finite 값끼리 이어붙여 적용.
- bin 경계가 0이 아니라 `min(lo)`에서 시작 → t = 0이 bin 중간에 걸릴 수 있다 (수정본은 2-2 참고).

### 1-J. Function 8 — firing rate 계산 (Cell 22)
- `FR_KINDS` → rate 종류 목록. `summarize`가 이 순서로 열을 만든다.
- `_count(spk, a, b, left_open, right_open)` → `[a,b]` spike 수, 경계 열림 선택, 잘못된 구간은 NaN.
- `_sem(x)` → NaN 제외 `std(ddof=1)/√n`.
- `'''def _paired_p ...'''` → 문자열로 감싼 옛 버전(사실상 주석).
- `_paired_p(a, b)` → 짝지은 Wilcoxon. 0이 아닌 차이 < 5면 NaN. tie/0 차이가 있으면 `approx`, 없으면 `exact`. 옛 SciPy는 `mode`로 fallback.
- `compute_FR(raw, ana)`
  - `W = ana.windows.copy()`.
  - `contact_norm_*` = 조건 contact window를 그 trial 길이 비율로 스케일.
  - `raw.meta.trials`와 merge해서 저장 window(`win_start`~`win_end`) 부착, `assert`로 중복 검사.
  - `usedLo`/`usedHi` → `covered` 플래그, 밖이면 경고.
  - `spec` dict: kind → (시작 컬럼, 끝 컬럼, 왼쪽 열림, 오른쪽 열림). rate 정의 수정의 핵심 지점.
  - unit × trial 이중 루프로 count, duration, rate. `bg` = pre + post 합산.
  - `summarize` → (unit, speed, angle)별 mean/sem/n_valid, `contact_bg_ratio`와 SE, `contact_minus_bg`, `p_contact_vs_bg`, `p_move_vs_bg`.
  - pandas < 2.2면 `include_groups` TypeError → fallback.
  - 반환 `fr`: `neural#.speed#.angle#.trial#` 트리 + `trials`, `summary`, `params`.
  - `move` = `[0, trig_dur]` → 추정 전체 움직임이 아니라 trigger 구간.

### 1-K. Function 8-1 — tuning plot / 위치 (Cell 24)
- `plot_tuning` → x = angle, 선 = speed. ratio 오차를 `y·√((e/m)² + (be/b)²)`로 계산 → m = 0이면 NaN. `tuning_grid`는 m = 0에서도 되는 1차 공식이라 서로 다르다.
- `tuning_grid` → `(speeds, angles, Z[angle × speed], E)`.
- `tuning_vector(angles, r)` → `vec = Σ max(r,0)·e^{iθ}`. PD = 각도, `vector_len = |vec|/n`, `selectivity = |vec|/Σr`. ratio(BG = 1)를 넣으면 selectivity가 낮게 나오므로 방향 선택성은 `r − 1` 또는 `FR − BG`를 넣는 편이 맞다.
- `plot_tuning_polar` → mod 360 정렬, 닫힌 고리, ±SE 띠, PD 화살표(길이 = sel·rMax), ratio면 r = 1 원. `tuning_grid`가 항상 4개만 반환하므로 ratio=False의 BG 점선 고리는 절대 그려지지 않는다. 반환 `(fig, PD DataFrame)`.
- `cluster_probe_positions(ksDir)` → `spike_positions.npy` median, 없으면 dominant template 상위 8채널 무게중심.
- `probe_to_brain(px, py, coord)` → shank 방향 `d`(ML/AP 기울기), 폭 방향 `w`(yaw, d에 직교화), `alongShank = DV − (py + tip_offset)`, `xyz = entry + alongShank·d + px·w`. 반환 `(ML, AP, DV, alongShank)` [mm].
- `unit_tuning_vectors` → 모든 unit × speed의 PD, selectivity, max_ratio.
- `VF_VIEWS` → view → (x 컬럼, y 컬럼, 라벨, y 반전).
- `plot_vector_field` → 한 speed, unit당 화살표, `angles="uv"`.
- `plot_vector_field_all_speeds` → 모든 speed 한 패널, 마커 = recording, median selectivity 큰 speed부터 그림, `pivot="tail"`.
- `plot_tuning_3d` → x = speed, y = angle, z = FR, surface + 곡선 + SE + z = 1 평면.

### 1-L. Function 9 — 저장 컨테이너 (Cell 26)
- `if "Struct" not in globals():` → 셀 재실행 시 클래스 재정의를 막아 pickle 호환 유지.
- `Struct(dict)` → `d.a.b == d["a"]["b"]`. `__getattr__`의 AttributeError는 pickle/copy 호환용, `__dir__`은 Tab 자동완성용.
- `to_struct` / `to_builtin` / `to_plain` → dict ↔ Struct 재귀 변환, `to_plain`은 DataFrame까지 풀어 `savemat` 가능.
- `num_tag` → `-45` → `neg45`, `22.5` → `22p5`. key 함수 → `rec3`, `neural12`, `speed50`, `angleneg45`, `trial1`.
- `empty_condition_tree` → `speed# → angle# → {}` 뼈대.
- `old_keys` → `sp_50`, `ang_45`. `_f` → None이면 NaN.
- `save_pkl` → `.tmp` 쓰기 → `os.replace`(원자적) → 재로드 검증. `load_pkl` → Struct 복원.
- `build_rec(recNum, pad_s)` → (1) trial 표 정렬, 조건 내 번호, `window_geometry`로 움직임 범위, ±pad_s, 녹화 범위 clip; (2) `nidq_V[0]` slider, `nidq_V[1]` optic 잘라 저장; (3) good unit spike를 nidq clock으로, `searchsorted`로 window 내 spike만 저장; (4) meta. 필요 전역(`updateCsv`, `nidq_V`, `nidq_fs`, `imec_fs`, `spike_times`, `idxGoodSpike`, `ksDir`, `goodClusterIDs`, `sync_*`, `binName`, `csvName`, `spList`, `angList`)이 이 노트북에 없다.
- `PARAM_NAMES` → anaData에 기록할 파라미터.
- `build_analysis(recNum, trials)` → mean trace 4종(onset = trace 길이의 25%), contact window(조건/trial), trial별 rate window 표(`windows`), `contactV`, `compare`, BG coverage 경고. 필요 전역(`meanOptic`, `meanSlider`, `beam_break`, `csvGroup`, `BG_SEC`)이 없다.
- `merge_save(container, rk, path)` → 기존 파일에서 `rec#`이 아닌 key 삭제, 이 recording만 덮어쓰고 번호순 정렬 저장.

### 1-M. Helper (Cell 28)
- `read_npy` → `np.load` 래퍼.
- `read_cluster_kslabel_tsv` → `(cluster_id, KSLabel)`.
- `make_valid_name` → 영숫자와 `_` 외 문자는 `_`, 첫 글자가 문자가 아니면 `x` 추가.
- `downsample_for_plot` → 그림용 stride 다운샘플.

### 1-N. Main — Cell 31 (Data Loading)
- `folderPath = r"rawData/expt_20260930_rat23"` → 상대경로.
- `ratName = folderPath[-5:]` → `rat23`. 길이가 다르면 틀어짐. `re.search(r"rat\d+", folderPath).group()`이 안전.
- `assert os.path.isdir(...)`.
- `glob(..., "**", "*", recursive=True)` → 하위 전체.
- 확장자 필터: `.nidq.bin` / `.imec0.ap.bin` / `.csv` (출력: 14 / 12 / 61).
- `print("\nbinNidqFiles:")` 아래 루프가 실제로는 `binImecFiles`를 출력 (라벨 오류).
- `glob` 결과를 정렬하지 않는다 → 셀 33의 `rec#` 번호가 이 순서로 붙어 환경에 따라 바뀔 수 있다 (실제로 rec1 = `dv1250_t2`, rec9 = `dv1250`). `sorted(glob.glob(...))` 권장.

### 1-O. Main — Cell 33 (전 recording 일괄 처리, 핵심)

**Settings 블록** (함수들이 전역으로 읽음)
- `PAIR_BASES=[0,45,90,-45]` → 쌍 {0,180}, {45,225}, {90,270}, {315,135}.
- `BIN_MS=10`, `SMOOTH_SIGMA_BINS=0` → bin 폭/평활, pkl 파일명에도 반영.
- `PRE_S`, `POST_S`, `MAX_GAP_S` → `loop_trials` window 규칙.
- `MATCH_TOL_S=0.3`, `MAX_DROP_ROWS=5` → CSV↔trigger 매칭.
- `MOVE_EDGE_FRAC`, `EXTRA_MARGIN_S` → `window_geometry`.
- `thr_up, thr_down = 2.2, 0.1` → trigger 이중 threshold.
- `CSV_MAP` → 수동 지정 `{rec번호: csv경로}`.
- `BATCH_OVERWRITE` → False면 기존 pkl skip.
- `BATCH_DIR` → `<folderPath>/loop_data`.

**`recTags`** → imec 경로에서 `dirname` 두 번 → run 폴더명 → `_g\d+` 제거 → 예: `rat23_ap2560_ml4100_dv1250_t2`. CSV 이름 매칭(규칙 3)에 사용.

**루프 (recording 1개씩)**
- `recNum = recIdx + 1`, `rk = "rec#"`, `pklPath`. 파일 있으면 skip.
- `try:` → 실패해도 다음 recording으로 (`except`에서 FAILED 기록).

**① meta** → `binPathB` = imec 폴더, `binNameB` = `..._g0_t0`, `runDir` = run 폴더(nidq 위치). `ReadMeta` ×2, 샘플링 레이트, `fileTimeSecs`.

**② nidq trigger/sync (memmap)**
- `np.memmap(..., "<i2", mode="r")` → `reshape(-1, nChN)`.
- `syncN = nidqMM[:, 2] × fI2V / ChanGainNI(3, …)` → 0-based 2번 채널 = 1 Hz sync (gain 함수엔 1-based 3).
- `trigN = nidqMM[:, 3] × …` → 3번 채널 = motor trigger.
- nidq 채널 맵: 0 = slider, 1 = optic, 2 = sync, 3 = trigger.
- `rising` = `trigN > 2.2`로 바뀌는 첫 high 샘플, `falling` = `trigN < 0.1`로 바뀌는 지점 −1 (1샘플 정도 앞, 무시 가능).
- `/ nidqFsB` → `motorStartB`, `motorEndB` [s].

**③ imec sync → clock fit**
- `syncI = imecMM[:, nChI + imSY − 2]` → 마지막 채널(SY = 1), `ReadSyncBin`과 같은 채널.
- 한 열만 꺼내도 row 간격(385 ch × 2 byte = 770 byte) < page(4 KB)라서 ap.bin 전체를 디스크에서 읽게 된다 → 셀 33에서 가장 느린 부분. edge를 `.npy`로 캐시하면 재실행이 빨라진다.
- `eN`, `eI` = `rising_edges` 결과. `nE = min(len)` → 다르면 경고 후 앞에서부터 nE개. 한쪽 맨 앞에 edge가 하나 더 있으면 짝이 밀린 채로 fit된다.
- `slopeB, offsetB = np.polyfit(eI, eN, 1)` → `t_nidq = slope·t_imec + offset`.

**④ CSV 찾기** (후보가 정확히 1개가 되는 첫 규칙 채택)
1. `CSV_MAP`.
2. `"folder"`: `runDir` 안의 CSV.
3. `"name"`: 파일명에 든 recTag 중 가장 긴 것이 이 rec의 tag와 같은 파일 (`dv1200` vs `dv1200_t2` 구분). 실제 출력은 전부 이 규칙.
4. `"rows+time"`: 행 수 == trigger 수 + CSV 시작시각이 녹화 시간 안.
- 1개가 아니면 RuntimeError → FAILED.

**④-b CSV 행 ↔ trigger 시간 매칭**
- `rel` = CSV `start_time`을 첫 행 기준 초로 (PC clock).
- 거친 탐색: 앞 5개 행 `r` × 앞쪽 trigger `i`에 대해 `off0 = motorStart[i] − rel[r]` 가정 → 최근접 trigger(`searchsorted`) → 허용오차 내 개수가 최대인 offset.
- 정밀화 2회: 예측 → 최근접 → `err` → `ok` → `polyfit(rel[ok], trigger, 1)`로 PC↔nidq clock drift까지 선형 보정 (두 번째 fit은 최종 매칭엔 미사용).
- `np.unique(..., return_index=True)` → trigger 하나에 행 하나.
- 버린 행 > `MAX_DROP_ROWS`면 실패, 아니면 드롭 목록 출력.
- 저장된 출력: 12개 recording 모두 CSV 행 40, 120, 200, 280이 빠져 320 → 316 trial. trigger는 있으니 타이밍 매칭 실패이며, 위치가 매번 같아 체계적 원인으로 보인다.
- `sliderLog.classifyCsv(...)` → `trialsB`.

**⑤ good unit과 spike**
- `cluster_bc_unitType.tsv`(Bombcell)가 있으면 `GOOD`, 없으면 Kilosort `good`.
- `spike_times.npy` / `imecFsB` → 초 → `slopeB·t + offsetB` → nidq clock. `spike_clusters.npy`로 cluster 구분.

**⑥ 계산**
- `spList = spListB` → 주석과 달리 `loop_trials`는 spList를 읽지 않는다(이후 셀용 부수효과).
- `for cid in units:` → `spike_sec = np.sort(...)` ← `loop_trials`가 이 전역을 읽는다.
- `for sp`, `for base` → `loop_trials` → `mean_rate` → `recOut[cid][sp]["0to180"] = {...}`.

**⑦ 저장** → `pickle.dump({"data", "rec", "binName", "csvName", "csv_rule", "sync_slope", "sync_offset", "params"})`, `batchLog` 기록, 끝나면 `display(batchLog)`.

### 1-P. Main — Cell 34 (pkl → mean-trace 그림)
- Settings: `LOAD_DIR`, `FILE_PATTERN`, `MEAN_OFFSET`(None = speed마다 자동), `SCALE_BAR`, `SHARE_X`, `X_LIM`, `CLUSTERS`, `SAVE_FIG`/`SHOW_FIG`/`FIG_OVERWRITE`.
- `pklFiles = sorted(glob(...))` → 문자열 정렬이라 rec1, rec10, rec11, rec12, rec2… 순서.
- 파일마다 `figures/<stem>/` 생성, `cids` 선택.
- cluster마다: 기존 그림 skip, `speeds`, `pairNames`(저장 순서 유지), `tab10` 색, `subplots(len(speeds), 1)`.
- speed마다: `off = 1.1·max(mean_spk)` → 각도 쌍 k를 `y0 = k·off`로 쌓음. baseline `hlines` + `mean_spk + y0` 곡선. 이벤트 점선 0, mean `fwd_end`, `ret_start`, `ret_end`. y tick `"0° → 180°"`.
- scale bar: `blended_transform_factory(ax.transAxes, ax.transData)` → x = 1.02, y는 data 단위.
- y 단위는 spikes/bin(평균 개수). Hz로 바꾸려면 `c["mean_rate"]` 사용.
- `savefig(dpi=150)` → `plt.close(fig)`.

### 1-Q. Main — Cell 35 (Neural RDM, 현재 실행 불가)
- `edges = arange(0, 0.1 + binW/2, binW)` → 20 bin.
- `RDM_POPULATION` → False면 `selected_cluster` 하나, True면 모든 good unit concat.
- `tEvent` = `nidq_start` 또는 `move_end_est`.
- 조건(speed × angle)마다 PSTH 합 / (trial 수 × binW) → Hz, unit별 벡터 concat → `N[조건 × (20·nUnit)]`.
- `D_N = 1 − np.corrcoef(N)`, spike 0개 조건은 NaN.
- `imshow`(vmin 0, vmax 2), speed 블록 사이 흰 선.
- 저장된 출력: `NameError: name 'selected_cluster' is not defined`. 그 외 `updateCsv`, `angList`, `spike_times`, `idxGoodSpike`, `ksDir`, `imec_fs`, `goodClusterIDs`, `sync_slope/offset`도 없다. `spike_sec`/`spList`에는 셀 33 마지막 rec의 마지막 cluster 값이 남아 있다. 해결 코드는 3-3.

---

## 2. 함수별 역할 & 수정 포인트

범례: ✅ main에서 호출됨 · ⚪ 정의만 있음(쓸 수 있음) · ❌ 이 노트북만으로는 실행 불가(전역/함수 누락)

### 2-1. I/O & 신호 전처리

| 함수 | 상태 | 역할 (입력 → 출력) | 바꾸려면 건드릴 곳 |
|---|---|---|---|
| `SGLX_readMeta.ReadMeta` | ✅ | `.bin` 이름 → meta dict(str) | `.meta` 이름 규칙: `name = os.path.splitext(...)` |
| `ReadBin` / `ReadSyncBin` | ⚪ | 샘플 구간 → `[ch × t]` float32 | dtype: `.astype(np.float32)` / 큰 파일은 memmap으로 |
| `Int2Volts`, `ChanGainNI` | ✅ | int16 → V 계수, NI gain | 1-based 번호 규칙 (`ichan <= savedMN`) |
| `ChannelCountsNI/IM` | ✅ | 채널 구성 tuple | meta 키 (`snsMnMaXaDw`, `snsApLfSy`) |
| `ChanGainsIM`, `GainCorrect*` | ⚪ | µV 변환 | probe type 분기, in-place 수정(`out = dataArray`) |
| `ExtractDigital` | ⚪ | digital word → bit 배열 | `(word >> line) & 1` |
| `bpfft` | ⚪ | 1D band-pass | 0으로 만드는 3개 구간 index |
| `sliderLog.classifyCsv` | ✅ | CSV + trigger → trial 표 | 각도 규칙 `direction==0 → +180` / `drop(columns=...)` / 경고 제거: `start_time`, `end_time` 두 줄 삭제 |
| `sliderLog.groupingCsv` | ⚪ | 표 → `csvGroup[sp][ang]` | `make_valid_name(f"sp_{sp:g}")` |
| `rising_edges` | ✅ | 펄스 → edge 시각 | `thr_frac` |
| `imec2nidq` | ❌ | imec 초 → nidq 초 | 전역 `sync_slope`/`sync_offset` 필요 |

### 2-2. Trial window & PSTH (main의 엔진)

| 함수 | 상태 | 역할 | 바꾸려면 건드릴 곳 |
|---|---|---|---|
| `window_geometry` | ✅ (간접) | trigger 길이 → 실제 움직임 끝 추정 | 전체 분석의 시간 기준. `trueDur = ...`, `marginEnd = ...` 두 줄. 시작도 보정하려면 `marginStart = 0.0` |
| `move_end_est` | ✅ | row → 추정 움직임 끝 | `window_geometry` 결과 사용 |
| `loop_trials` | ✅ | (speed, 각도 쌍) → 왕복 trial 목록 | 아래 레시피 |
| `mean_rate` | ✅ | trial 목록 → 공통 grid 평균 PSTH | NaN 기준 `cov >= max(1, 0.5*len(trs))` / bin 기준점 `edges = np.arange(min lo, ...)` |

**`loop_trials` 수정 레시피**
- 쌍 규칙(첫 move = forward): `fwdAng = M["stepper_ang"].iloc[0]`와 `while` 블록의 `if a0 == fwdAng % 360 and a1 != a0`.
- window 경계: `lo = ...`, `hi = ...`. 항상 고정 ±2 s로 하려면 `lo = fS - PRE_S`, `hi = rE + POST_S`.
- 기준시점(0 = forward 시작): `fS`를 빼는 모든 줄. return 시작 기준이면 `ref = rS`로 두고 `fS`를 `ref`로 치환.
- trial별 spike도 pkl에 저장하려면 셀 33 ⑥ dict에 `"trial_spk": [tr["spk"] for tr in trs]` 추가.
- 권장: `def loop_trials(csv, sp, base, spike_sec):`로 바꿔 전역 의존 제거, 셀 33에서는 `loop_trials(trialsB, sp, base, spike_sec)`.

**`mean_rate`에서 t = 0을 bin 경계에 맞추는 수정** (권장)

```python
def mean_rate(trs):
    """Mean rate over trials on a common grid anchored at t = 0."""
    binW = BIN_MS / 1000.0
    loMin = min(tr["lo"] for tr in trs)
    hiMax = max(tr["hi"] for tr in trs)
    # snap the grid so that 0 is always a bin edge
    e0 = np.floor(loMin / binW) * binW
    e1 = np.ceil(hiMax / binW) * binW
    edges = np.round(np.arange(e0, e1 + binW / 2, binW), 9)
    cnt = np.zeros(edges.size - 1)
    cov = np.zeros(edges.size - 1)
    for tr in trs:
        cnt += np.histogram(tr["spk"], bins=edges)[0]
        cov += (edges[:-1] >= tr["lo"] - 1e-9) & (edges[1:] <= tr["hi"] + 1e-9)
    with np.errstate(invalid="ignore", divide="ignore"):
        valid = cov >= max(1, 0.5 * len(trs))
        m = np.where(valid, cnt / (cov * binW), np.nan)
        mSpk = np.where(valid, cnt / cov, np.nan)
    if SMOOTH_SIGMA_BINS > 0:
        ok = np.isfinite(m)
        m[ok] = gaussian_filter1d(m[ok], SMOOTH_SIGMA_BINS, mode="nearest")
        mSpk[ok] = gaussian_filter1d(mSpk[ok], SMOOTH_SIGMA_BINS, mode="nearest")
    return 0.5 * (edges[:-1] + edges[1:]), m, mSpk
```

각 trial의 `lo`/`hi`가 bin 경계와 어긋나 양 끝 bin이 cov에서 빠질 수 있어 `1e-9` 여유를 두었다. 양 끝 1 bin 정도는 NaN이 될 수 있다.

### 2-3. 접촉 구간 / raster / FR / tuning (현재 main 미사용)

| 묶음 | 상태 | 역할 | 핵심 수정 지점 |
|---|---|---|---|
| `find_beam_break_window` | ⚪ | threshold 방식 dip 검출 | `threshold = mean − n_std·std`, 가장 긴 run 선택 |
| `find_contact_window_depth` | ⚪ | 깊이 비율 방식 dip 검출 | `thr = max(depth_frac·depth, noiseFloor)` / `b_pre`, `b_post` |
| `snap_within`, `nearest_*_peak` | ⚪ | peak snap | `max_ms` |
| `smooth_slider`, `trial_slider`, `trial_onset_sec` | ❌ | slider trace | 전역 `nidq_fs`, `SLIDER_SMOOTH_MS` |
| `find_crossing_time` | ⚪ | slider 전압 통과 시각 | 방향 판정 `np.sign(...)` |
| `build_ridge_datasets` / `plot_cluster` | ❌ | ridge plot | `draw_ridgeplot` 정의 필요 / `n = 4` 하드코딩 |
| `raster_geometry`, `compute_spike_windows`, `plot_*_grid`, `save_rasters` | ❌ | raster | 전역 `RASTER_MODES`(아래), `beam_break`, 색/범례 전역 |
| `compute_FR` | ⚪ (입력 필요) | rawData + anaData → rate 표 | `spec` dict + `FR_KINDS` |
| `plot_tuning*`, `tuning_grid`, `tuning_vector` | ⚪ | tuning, PD/selectivity | selectivity 입력값 `r`, 색 `plt.cm.tab10` |
| `cluster_probe_positions`, `probe_to_brain` | ⚪ | 뇌 좌표 | `tip_offset_um`, `coord` dict |
| `plot_vector_field*` | ⚪ | 위치별 PD 화살표 | `VF_VIEWS`, `min_sel`/`min_ratio` |
| `build_rec`, `build_analysis` | ❌ | rawData / anaData | 원본 노트북의 전역 필요 |
| `save_pkl`, `load_pkl`, `merge_save`, key 함수 | ⚪ | 안전 저장, 이름 규칙 | `num_tag` |

`RASTER_MODES` 예시 (코드에서 역으로 추정한 형식):

```python
RASTER_MODES = {
    "scale": {"win_scale": 2.0, "bg_frac": 0.5},   # pad = (win_scale-1)/2 * trueDur
    "fixed": {"pad_s": 1.0, "bg_s": 1.0},           # movement +- 1 s, BG 1 s each side
}
```

**rate 종류 추가 순서** (예: `early` = 0–50 ms)
1. `build_analysis`의 `rows.append({...})`에 `"early_start": 0.0, "early_end": 0.05`.
2. `compute_FR`의 `spec`에 `"early": ("early_start", "early_end", False, False)`.
3. `FR_KINDS`에 `"early"` → `summarize`가 mean/sem 열 자동 생성.
4. 저장 범위 밖으로 나갈 수 있으면 `usedLo`/`usedHi` 컬럼 목록에도 추가.

### 2-4. 자주 바꿀 설정 → 위치

| 바꾸고 싶은 것 | 위치 |
|---|---|
| nidq 채널 배치 (slider/optic/sync/trigger) | 셀 33 ② `nidqMM[:, 2]`, `nidqMM[:, 3]`, `ChanGainNI(3/4, …)` (+ `build_rec`의 `nidq_V[0]`, `[1]`) |
| trigger 검출 | `thr_up`, `thr_down` / `rising`·`falling` 두 줄 |
| bin 폭, 평활 | `BIN_MS`, `SMOOTH_SIGMA_BINS` (파일명 tag에도 반영) |
| trial window 앞뒤 길이 | `PRE_S`, `POST_S`, `MAX_GAP_S` |
| 움직임 끝 추정 | `MOVE_EDGE_FRAC`, `EXTRA_MARGIN_S` |
| 분석할 각도 쌍 | `PAIR_BASES` |
| unit 선택 (예: MUA 포함) | 셀 33 ⑤ `lab["bc_unitType"] == "GOOD"` → `.isin(["GOOD", "MUA"])` |
| CSV 매칭 | `MATCH_TOL_S`, `MAX_DROP_ROWS`, `CSV_MAP` |
| pkl 저장 내용 | 셀 33 ⑥ `recOut[...][...] = {...}`, ⑦ `params` |
| 그림 모양 | 셀 34 Settings / `off = 1.1 * peak` / Hz: `mSpk = c["mean_rate"]` |
| RDM 거리 정의 | 셀 35 `D_N = 1.0 - np.corrcoef(N)` |

---

## 3. Main 흐름 도식

### 3-0. 셀 단위 흐름

```
Cell 31  data loading -> binImecFiles, csvFiles, ratName
   |
   v
Cell 33  for each imec file (try / except)
   (1) Read meta files ................ SGLX_readMeta.ReadMeta (imec, nidq)
   (2) nidq trigger + sync (ch3, ch2) . ChannelCountsNI, Int2Volts, ChanGainNI, np.memmap
   (3) imec sync, clock fit ........... ChannelCountsIM, rising_edges x2, np.polyfit
   (4) Find CSV, match triggers ....... rules 1-4, drift fit -> sliderLog.classifyCsv
   (5) Good units, spike times ........ Bombcell tsv / read_cluster_kslabel_tsv
   (6) Cluster x speed x angle pair ... loop_trials -> mean_rate (window_geometry, spike_sec)
   (7) Save one pkl per rec ........... pickle.dump, rec_key, batchLog
   |
   v
loop_data/<rat>_rec#_bin10ms_smooth0.pkl
   |
   v
Cell 34  mean-trace figures ---------> loop_data/figures/<stem>/MeanTrace_cluster#.png

Cell 35  neural RDM (FAILS as-is: NameError selected_cluster;
         needs updateCsv, angList, imec2nidq globals ...)  -> fix in 3-3
```

### 3-1. ⑥단계 내부 호출 구조 (전역 의존 포함)

```
Cell 33 settings (globals)            Cell 33 loop body
  BIN_MS, SMOOTH_SIGMA_BINS             for cid in units:
  PRE_S, POST_S, MAX_GAP_S                spike_sec = ...        <- GLOBAL, read inside loop_trials
  MOVE_EDGE_FRAC, EXTRA_MARGIN_S          for sp in spListB:
        |                                   for base in PAIR_BASES:
        v                                     loop_trials(trialsB, sp, base)
  window_geometry(dur)  <-- move_end_est(row) <--+   |- pairs fwd/ret moves in time order
                                                     |- window [lo, hi] per trial
                                                     |- histogram re. forward start
                                                     v
                                              mean_rate(trs) -> (t, mean_rate, mean_spk)
                                                     v
                                              recOut[cid][sp]["<fwd>to<ret>"] = {...}
```

### 3-2. 저장되는 pkl 구조 (셀 33 → 셀 34)

```
<rat>_rec#_bin10ms_smooth0.pkl
 |- "data"
 |   |- <cid:int>
 |       |- <speed:float>
 |           |- "0to180" / "45to225" / "90to270" / "-45to135" ...  (fwd = first move's angle)
 |               |- t          bin centers [s] re. forward start
 |               |- mean_rate  [Hz]           (NaN where < 50% of trials cover the bin)
 |               |- mean_spk   [spikes/bin]   <- what cell 34 plots
 |               |- n_trials
 |               |- win_start, win_end, fwd_start, fwd_end, ret_start, ret_end  (per trial)
 |- "rec", "binName", "csvName", "csv_rule", "sync_slope", "sync_offset"
 |- "params"  {BIN_MS, SMOOTH_SIGMA_BINS, PRE_S, POST_S, MAX_GAP_S, MOVE_EDGE_FRAC, ...}
```

### 3-3. 셀 35를 실행 가능하게 고치기

원인: 셀 33의 ①~⑤가 함수가 아니라 루프 안에 풀려 있어, 다른 셀이 한 recording의 데이터를 다시 얻을 방법이 없다. ①~⑤를 로직 변경 없이 함수로 떼어내면 셀 33과 셀 35가 같이 쓸 수 있다. (문법 검사만 통과, 실제 데이터로는 미실행)

**(a) Function 영역에 새 셀 추가**

```python
def load_recording(recIdx):
    """Steps 1-5 of the batch cell (unchanged logic) for ONE recording.

    Needs the cell-33 settings (thr_up, thr_down, CSV_MAP, MATCH_TOL_S, MAX_DROP_ROWS)
    and the Data Loading cell (binImecFiles, csvFiles). Writes no globals.
    """
    imecPath = binImecFiles[recIdx]
    recNum = recIdx + 1
    recTags = [re.sub(r"_g\d+$", "", os.path.basename(os.path.dirname(os.path.dirname(f))))
               for f in binImecFiles]

    # --- 1) meta files ---
    binPathB = os.path.dirname(imecPath)
    binNameB = os.path.basename(imecPath)[: -len(".imec0.ap.bin")]
    runDir = os.path.dirname(binPathB)
    imecMetaB = SGLX_readMeta.ReadMeta(binNameB + ".imec0.ap.bin", binPathB)
    nidqMetaB = SGLX_readMeta.ReadMeta(binNameB + ".nidq.bin", runDir)
    imecFsB = float(imecMetaB["imSampRate"])
    nidqFsB = float(nidqMetaB["niSampRate"])
    recTimeB = float(imecMetaB["fileTimeSecs"])

    # --- 2) nidq sync + trigger (memmap), gain-corrected to volts ---
    nChN = int(nidqMetaB["nSavedChans"])
    nidqMM = np.memmap(os.path.join(runDir, binNameB + ".nidq.bin"), dtype="<i2", mode="r")
    nidqMM = nidqMM[: nidqMM.size // nChN * nChN].reshape(-1, nChN)
    MN, MA, _, _ = SGLX_readMeta.ChannelCountsNI(nidqMetaB)
    fI2V = SGLX_readMeta.Int2Volts(nidqMetaB)
    syncN = nidqMM[:, 2].astype(np.float32) * (fI2V / SGLX_readMeta.ChanGainNI(3, MN, MA, nidqMetaB))
    trigN = nidqMM[:, 3].astype(np.float32) * (fI2V / SGLX_readMeta.ChanGainNI(4, MN, MA, nidqMetaB))
    del nidqMM
    rising = np.where(np.diff((trigN > thr_up).astype(int)) == 1)[0] + 1
    falling = np.where(np.diff((trigN < thr_down).astype(int)) == 1)[0] - 1
    motorStartB, motorEndB = rising / nidqFsB, falling / nidqFsB
    del trigN

    # --- 3) imec sync channel -> linear fit imec clock -> nidq clock ---
    nChI = int(imecMetaB["nSavedChans"])
    _, _, imSY = SGLX_readMeta.ChannelCountsIM(imecMetaB)
    imecMM = np.memmap(imecPath, dtype="<i2", mode="r")
    imecMM = imecMM[: imecMM.size // nChI * nChI].reshape(-1, nChI)
    syncI = np.asarray(imecMM[:, nChI + imSY - 2])
    del imecMM
    eN, eI = rising_edges(syncN, nidqFsB), rising_edges(syncI, imecFsB)
    nE = min(len(eN), len(eI))
    slopeB, offsetB = np.polyfit(eI[:nE], eN[:nE], 1)

    # --- 4) CSV of this recording (rules 1-4) ---
    rule, cands = "", []
    if recNum in CSV_MAP:
        rule, cands = "CSV_MAP", [CSV_MAP[recNum]]
    if len(cands) != 1:
        rule = "folder"
        cands = [f for f in csvFiles
                 if os.path.abspath(f).startswith(os.path.abspath(runDir) + os.sep)]
    if len(cands) != 1:
        rule, cands = "name", []
        for f in csvFiles:
            hits = [t for t in recTags if t in os.path.basename(f)]
            if hits and max(hits, key=len) == recTags[recIdx]:
                cands.append(f)
    if len(cands) != 1:
        rule, cands = "rows+time", []
        tRec0 = pd.to_datetime(nidqMetaB.get("fileCreateTime"), errors="coerce")
        for f in csvFiles:
            df = pd.read_csv(f)
            if len(df) != len(motorStartB) or len(df) != len(motorEndB):
                continue
            if pd.notna(tRec0) and "start_time" in df:
                dt = (pd.to_datetime(df["start_time"].iloc[0], errors="coerce") - tRec0).total_seconds()
                if not (0 <= dt <= recTimeB):
                    continue
            cands.append(f)
    if len(cands) != 1:
        raise RuntimeError(f"CSV not found uniquely ({len(cands)} candidates) -> add to CSV_MAP")
    oneCsvB = pd.read_csv(cands[0])

    # --- 4b) match CSV rows <-> triggers by time ---
    csvT = pd.to_datetime(oneCsvB["start_time"], format="mixed")
    rel = (csvT - csvT.iloc[0]).dt.total_seconds().to_numpy()
    nT = len(motorStartB)
    best = None
    for r in range(min(5, len(rel))):
        for i in range(min(5 + abs(len(rel) - nT), nT)):
            off0 = motorStartB[i] - rel[r]
            idx = np.clip(np.searchsorted(motorStartB, rel + off0), 1, nT - 1)
            idx = np.where(np.abs(motorStartB[idx - 1] - (rel + off0))
                           < np.abs(motorStartB[idx] - (rel + off0)), idx - 1, idx)
            nOk = (np.abs(motorStartB[idx] - (rel + off0)) < MATCH_TOL_S).sum()
            if best is None or nOk > best[0]:
                best = (nOk, off0)
    off0 = best[1]
    for _ in range(2):
        pred = rel + off0 if np.isscalar(off0) else np.polyval(off0, rel)
        idx = np.clip(np.searchsorted(motorStartB, pred), 1, nT - 1)
        idx = np.where(np.abs(motorStartB[idx - 1] - pred) < np.abs(motorStartB[idx] - pred),
                       idx - 1, idx)
        ok = np.abs(motorStartB[idx] - pred) < MATCH_TOL_S
        off0 = np.polyfit(rel[ok], motorStartB[idx[ok]], 1)
    _, first = np.unique(np.where(ok, idx, -1), return_index=True)
    keep = np.zeros(len(rel), bool)
    keep[first] = True
    keep &= ok
    if len(rel) - keep.sum() > MAX_DROP_ROWS:
        raise RuntimeError(f"only {keep.sum()} of {len(rel)} CSV rows matched to {nT} triggers")
    oneCsvB = oneCsvB[keep].reset_index(drop=True)
    spListB, angListB, trialsB = sliderLog.classifyCsv(
        oneCsvB, motorStartB[idx[keep]], motorEndB[idx[keep]])

    # --- 5) good units, spike times on the nidq clock ---
    ksDirB = os.path.join(binPathB, "kilosort4")
    bcFileB = os.path.join(ksDirB, "cluster_bc_unitType.tsv")
    if os.path.exists(bcFileB):
        lab = pd.read_csv(bcFileB, sep="\t")
        units = lab.loc[lab["bc_unitType"] == "GOOD", "cluster_id"].to_numpy()
    else:
        lab = read_cluster_kslabel_tsv(os.path.join(ksDirB, "cluster_KSLabel.tsv"))
        units = lab.loc[lab["KSLabel"] == "good", "cluster_id"].to_numpy()
    stAll = np.ravel(np.load(os.path.join(ksDirB, "spike_times.npy"))).astype(float) / imecFsB
    stAll = slopeB * stAll + offsetB
    clAll = np.ravel(np.load(os.path.join(ksDirB, "spike_clusters.npy")))

    return {"rk": rec_key(recNum), "binName": binNameB, "csvName": os.path.basename(cands[0]),
            "csv_rule": rule, "trials": trialsB, "spList": spListB, "angList": angListB,
            "units": np.sort(units).astype(int), "stAll": stAll, "clAll": clAll,
            "sync_slope": float(slopeB), "sync_offset": float(offsetB), "n_sync": nE}
```

**(b) 셀 35의 Settings 바로 아래를 다음으로 교체** (기존 `# --- spike trains ---` 블록 삭제)

```python
# ===== Recording / unit for the RDM (run the cell-33 settings block first) =====
REC_IDX = 0                     # 0-based index into binImecFiles (rec1 = 0)
SELECTED_CLUSTER = None         # None = first good unit of that recording
# ====================

R = load_recording(REC_IDX)
updateCsv = R["trials"]
spList, angList = R["spList"], R["angList"]
selected_cluster = int(R["units"][0]) if SELECTED_CLUSTER is None else int(SELECTED_CLUSTER)
spike_sec = np.sort(R["stAll"][R["clAll"] == selected_cluster])
print(f"RDM on {R['rk']} ({R['binName']}), cluster {selected_cluster}, {spike_sec.size} spikes")

# --- spike trains: one unit or all good units (nidq clock) ---
if RDM_POPULATION:
    unitSpk = {int(c): np.sort(R["stAll"][R["clAll"] == c]) for c in R["units"]}
else:
    unitSpk = {selected_cluster: spike_sec}
```

**(c) (선택) 셀 33도 같은 함수 사용** — 루프 안 ①~⑤를 `R = load_recording(recIdx)`로 바꾸고, ⑥에서 `trialsB → R["trials"]`, `spListB → R["spList"]`, `stAll/clAll → R["stAll"]/R["clAll"]`, `units → R["units"]`로 교체. 진단 출력(드롭 행 목록, sync edge 개수 경고)은 함수에서 뺐으므로 필요하면 다시 넣는다.

---

## 4. 알려진 문제 목록 (우선순위순)

1. 셀 35는 그대로는 실행되지 않는다 (3-3으로 해결).
2. 12개 recording 모두 CSV 행 40/120/200/280이 매칭에서 빠진다 (320 → 316 trial). 위치가 매번 같아 체계적 원인으로 보임 → `err[[40,120,200,280]]` 확인 권장.
3. `rec#` 번호가 정렬되지 않은 `glob` 순서로 정해진다 → 셀 31에서 `sorted()`.
4. `loop_trials`가 `spike_sec`를 전역으로 읽는다 → 인자로 변경 권장.
5. `mean_rate`의 bin 경계가 t = 0에 맞춰져 있지 않다 → 2-2 수정본.
6. imec sync 추출이 ap.bin 전체를 읽어 셀 33이 느리다 → sync edge `.npy` 캐시.
7. 사소한 것: 셀 31 출력 라벨 오류(`binNidqFiles`), `classifyCsv`의 미사용 `to_datetime` 두 줄(경고 원인), 미사용 `import analyFunc`, `plot_tuning_polar`의 BG 고리 미표시, `plot_cluster`의 `draw_ridgeplot` 미정의.
