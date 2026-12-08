# AnalysisCode_1123.ipynb 코드 해설 & 수정 가이드

- 대상 파일: `AnalysisCode_1123.ipynb` (96 cells)
- 작성: 2026-12-08
- 함께 볼 문서: `AnalysisSimple_1123_code_guide.md` (셀 0–30 함수 정의 해설)
- 구성: 0) 전체 구조 → 1) main 한 줄 해설 → 2) 함수 역할 & 수정 포인트 → 3) main 흐름 도식 & 보충 → 4) 문제 목록

---

## 0. 전체 구조와 AnalysisSimple과의 관계

**같은 부분**: 셀 0–30(Setup, Function 1–9, Helper)은 `AnalysisSimple_1123`과 한 글자도 다르지 않다. 함수별 한 줄 해설은 `AnalysisSimple_1123_code_guide.md`의 1-A ~ 1-M을 그대로 본다.

**다른 부분**: main이 완전히 다르다.

| | AnalysisSimple | AnalysisCode (이 문서) |
|---|---|---|
| main 성격 | 전 recording 자동 batch | recording 1개를 대화형으로 끝까지 |
| `input()` | 없음 | 6번 (rec, cal, CSV ×2, cluster ×2) + y/n 질문 4번 |
| CSV↔trigger | 시간 기반 매칭 | 순서대로 1:1 대응 (매칭 없음) |
| 접촉 구간·FR·raster·tuning | 없음 | 전부 있음 (Simple에서 ❌였던 함수 대부분이 여기서는 실제로 쓰임) |
| 결과물 | `loop_data/*.pkl` | `<rat>_rawData/anaData/FR.pkl` + 그림 + `loop_data/*.pkl` |

**main 셀 구성 (rat20, rec13 기준 저장된 출력)**

| 셀 | 섹션 | 하는 일 |
|---|---|---|
| 31 | 1) Data Loading | 파일 목록 (18 nidq / 15 imec / 60 csv) |
| 33 | setting | input → recording 선택, meta |
| 35 | 1-1 | nidq 4채널 전체 읽기 → `nidq_V` |
| 37 | 1-2 | Kilosort/Bombcell good unit (89개) |
| 39–40 | 1-2b | imec↔nidq clock 맞추기 + 확인 그림 |
| 42–43 | 1-3 | input → calibration nidq 파일 |
| 45–46 | 1-4 | trigger 검출 + input CSV ×2 (본 실험, calibration) |
| 48–50 | Figures | trace 그림 (49, 50은 문자열로 꺼둠) |
| 52 | 2) Cluster Selection | input → cluster 1개 |
| 54 | 3) Condition Grouping | trial별 spike/slider/optic 잘라 `csvGroup` |
| 56 | Figure | trial별 spike raster |
| 59–61 | 4-1 | mean optic / slider / calibration / 차이 |
| 64 | 4-2 i | 접촉 구간: threshold 방식 |
| 66 | 4-2 ii | 접촉 구간: depth 방식 (64 결과를 덮어씀) |
| 67 | (4-2 iii) | 접촉 구간: slider 전압 방식 (최종값) |
| 69–71 | 5) Save data | rawData / anaData / FR 만들고 저장 |
| 74–77 | 6-1 Raster | input cluster 다시 선택, raster 저장 |
| 80–86 | 6-2 FR graph | 2D / polar / 3D tuning, vector field |
| 88–90 | 7) Histogram | loop trial PSTH (90은 꺼둠) |
| 92 | 8) Save loop data | rawData.pkl의 모든 rec → `loop_data` |
| 94–95 | Sanity Check | 왕복 짝짓기, slider 속도 확인 |

**저장된 출력에 관한 메모**: 실행 번호가 뒤섞여 있다(셀 33 = 15, 31 = 17, 88 = 114, 76 = 174 등). 여러 커널 세션에서 일부 셀만 다시 실행한 결과이므로, 위에서 아래로 한 번에 돌렸을 때 똑같이 나온다는 보장은 없다.

---

## 1. main 한 줄 해설

### 1-A. 데이터 로딩 ~ trial 정리 (셀 31–56)

#### Cell 31 — Data Loading
Simple 버전과 같고 경로만 `expt_20260819_rat20`. 같은 문제가 그대로 있다: 끝 5글자로 `ratName`, `binNidqFiles:` 라벨 아래에서 imec 출력, glob 미정렬로 rec 번호가 환경에 따라 바뀔 수 있음. nidq가 3개 더 많은 이유는 calibration 녹화(`cal_moving_t1`, `cal_pre_t1`, `cal_post`)에 imec이 없기 때문이다.

#### Cell 33 — recording 선택
- `j = int(input(...)) - 1` → 1-based 번호를 0-based로 (출력: 13).
- `binPath` = imec 폴더, `binName` = `..._g0_t0`.
- `imecMeta = ReadMeta(binName + ".imec0.ap.bin", binPath)`.
- `nidqParentPath = os.path.dirname(binPath)` → nidq는 한 단계 위 run 폴더.
- `rec_time = fileTimeSecs` → 999.9 s. 이후 모든 읽기 길이의 기준.

#### Cell 35 — nidq 읽기
- `nidq_fs = niSampRate`.
- `nidq_Chan = 4`, `nidqLabels`, `nidq_Wstart/Wend` → 정의만 하고 쓰지 않음 (셀 48에서 Wstart/Wend 재정의).
- `ReadBin(0, rec_time·fs, ...)` → 녹화 전체를 `[4 × N]` float32로 (1000 s면 약 0.5 GB).
- `GainCorrectNI(nidq_raw, range(1, 5), ...)` → 4채널 모두 Volt. in-place라 `nidq_raw`와 `nidq_V`는 같은 배열.
- `nidq_t` → 샘플 시간축.
- 채널 맵: 0 = slider, 1 = optic, 2 = sync, 3 = trigger.

#### Cell 37 — neural (good unit)
- `imec_fs`, `(imec_AP, imec_LF, imec_SY) = ChannelCountsIM`.
- `ksDir = <imec 폴더>/kilosort4`.
- `spike_times`(샘플 번호), `spike_clusters` → `spike_sec = spike_times / imec_fs` (아직 imec clock).
- `templates`, `channel_positions` → 읽기만 하고 main에서 미사용 (`cluster_probe_positions`가 따로 읽음). `templates.npy`는 클 수 있으므로 지워도 된다.
- Bombcell `cluster_bc_unitType.tsv`가 있으면 `GOOD`, 없으면 Kilosort `good` (출력: Bombcell, 89 unit).
- `idxGoodSpike = np.isin(spike_clusters, goodClusters)` → 셀 69(`build_rec`), 75, 77에서 다시 쓰인다.
- `spike_sec`, `spike_clusters`를 good spike만 남게 자름. `goodClusterIDs` = 정렬된 ID.

#### Cell 39 — clock sync
- `ReadSyncBin(0, rec_time·imec_fs, ...)` → imec sync 채널.
  - 주석은 "1채널만이라 가볍다"지만, 이 함수는 전 채널을 메모리에 읽은 뒤 한 채널만 꺼낸다. 385채널 × 30 kHz × 1000 s면 약 23 GB를 RAM에 올린다.
- `nidq_sync_ch = nidq_V[2]`, 양쪽 `rising_edges`.
- `if len(nidq) == len(imec): polyfit(...)` → edge 개수가 다르면 fit을 건너뛴다. 처음 실행이면 NameError, 이전 recording을 처리한 커널이면 그 slope/offset을 조용히 재사용.
- 출력: `slope = 1.0000333805`, `offset ≈ 0`, 1000 pulse.
- `spike_sec = imec2nidq(spike_sec)` → 셀을 두 번 실행하면 변환이 두 번 적용된다 (멱등 아님).

#### Cell 40 — sync 확인 그림
- `imec_t`, `imec_t_converted`, 두 sync를 0–1 정규화.
- 녹화 시작/끝 부근 0.1 s를 그림. 끝 부근에서 raw imec(주황)은 어긋나고 변환 후(초록)는 겹쳐야 정상.
- `max difference` = fit 후 최대 잔차 0.045 ms. `nidq-imec difference` = 보정 전 최대 차이 33.4 ms (1000 s 동안 누적 drift).
- ylabel의 "offset for clarity"는 실제로 offset이 없으므로 틀린 라벨.

#### Cell 42–43 — calibration
- 42: `binNidqFiles` 목록 출력.
- 43: input → calibration nidq (출력: 18 = `rat20_cal_post`).
  - `ReadBin(nidq_firstSamp, nidq_nSamp, ...)` → 본 녹화 길이만큼 읽음 (짧으면 `ReadBin`이 자름).
  - `cal_t = arange / nidq_fs` → 본 녹화 샘플링 레이트와 같다고 가정.

#### Cell 45 — 본 실험 trigger + CSV
- `trigger = nidq_V[3]`, `thr_down = 0.1`, `thr_up = 2.2`.
- `rising_indices` = 2.2 V를 넘는 첫 샘플, `falling_indices` = 0.1 V 아래로 떨어지기 직전 −1 샘플.
- `motor_start = nidq_t[rising]`, `motor_end = nidq_t[falling]`.
- `sliderLog.getCsv(csvFiles)` → 목록 + input. `bombcell_batch_summary.csv` 같은 로그가 아닌 CSV도 섞여 있어 잘못 고르기 쉽다.
- `classifyCsv(oneCsv, motor_start, motor_end)` → `spList`, `angList`, `updateCsv`.
- CSV 행과 trigger를 순서대로 1:1 대응. 개수가 다르면 ValueError, 개수는 같은데 앞에 test trigger가 끼면 전부 한 칸씩 밀린 채 에러 없이 진행 (Simple의 시간 기반 매칭이 이것을 해결하려고 만든 것; rat23 rec12는 trigger 322 vs CSV 320).

#### Cell 46 — calibration trigger + CSV
- 같은 방식으로 `cal_motor_start/end`, input → calibration CSV.
- `spList, angList, updateCalCsv = classifyCsv(...)` → 본 실험의 `spList`, `angList`를 calibration CSV 값으로 덮어쓴다.

#### Cell 48 — nidq trace 그림
`t0_sec = 209.5`부터 3 s, 4채널을 겹쳐 그림. `figureOffset = 0`이라 겹쳐 보인다. 띄우려면 `trace + i * figureOffset`.

#### Cell 49, 50 — 꺼둔 셀
`'''...'''`로 감싸 미실행. 49 = calibration trace, 50 = 전체 녹화 spike raster.

#### Cell 52 — cluster 선택
- 위쪽 `'''...'''` = 재계산 코드를 꺼둔 것.
- good cluster 목록 출력 → input → `selected_cluster`.
- `spike_sec = spike_sec[mask]` → 이후 `spike_sec`는 선택 cluster 하나뿐. 다른 cluster를 보려면 셀 37부터 다시 (셀 75가 개선판).

#### Cell 54 — trial 잘라내기 + 조건별 묶기
- 본 실험 trial `k`마다:
  - `spike_timing[k]` = trigger 구간 `[tStart, tEnd]` 안 spike(절대시각), `spike_rates[k]` = 개수 / trig_dur.
  - trace 구간 = `[tStart − tDur/2, tEnd + tDur/2]` → 길이 ≈ 2·tDur. 움직임 시작이 trace의 25%, trigger 끝이 75% 지점. 셀 59 이후의 `onset = 0.25·t.max`, `offset = 0.75·t.max`가 여기서 나온다.
  - `slider[k] = nidq_V[0, ...]`, `optic[k] = nidq_V[1, ...]`.
- calibration trial도 같은 규칙으로 `optic_cal`.
- `updateCsv`에 `spike_timing`, `spike_rates`, `optic`, `slider` 열, `updateCalCsv`에 `optic` 열 추가.
- 주석 처리된 `np.savez`, `to_csv` → 예전 저장 방식.
- `groupingCsv` → `csvGroup`, `csvCalGroup`, `repeatTime`(= 10).

#### Cell 56 — trial raster
녹화 순서대로 trial마다 trigger 구간 spike를 `|`로. x = nidq_start 기준.

### 1-B. 접촉(contact) 구간 찾기 (셀 59–67)

배경: 접촉 구간 = 자극이 실제로 닿아 있던 시간, 이후 `contact_FR`의 window. 3가지 방법을 차례로 시도하고 마지막(셀 67)을 최종값으로 쓴다.

#### Cell 59 — mean optic / mean slider
- speed × angle마다:
  - `traces = [T["optic"].iloc[k] for k in range(int(repeatTime))]` → 모든 조건의 trial 수가 같다고 가정. `repeatTime`은 전체 평균이라 다르면 누락 또는 IndexError. `range(len(T))`가 안전.
  - `for trace in traces: t = ...` 두 루프 → 그리는 줄이 주석이라 아무 일도 안 함.
  - `min_len`으로 잘라 평균 → `meanOptic`, `meanSlider`에 `{"t", "trace"}`.
  - `moving_avg_resample(..., 0.0001)` → 그림용 0.1 ms 리샘플링 (저장값에는 영향 없음).
  - `onset`, `offset` 점선.
- 32개 그림을 닫지 않아 `More than 20 figures` 경고. 루프 끝에 `plt.show(); plt.close(fig)`.

#### Cell 60 — mean calibration optic
같은 방식으로 `meanCalOptic` (그림은 `'''`로 꺼둠).

#### Cell 61 — 본 실험 − calibration
- `subtOptic = main − cal` (짧은 쪽 길이).
- 루프 안의 `cal_t = meanCalOptic[...]["t"]`가 셀 43의 `cal_t`(calibration 시간축)를 덮어쓴다. 이후 셀 46을 다시 실행하면 오류. `calMean_t`로 이름 변경 권장.
- `subtOptic`은 셀 64/66에서 쓰이지 않고 (주석) 저장(셀 69)에만 들어간다.

#### Cell 64 — 접촉 구간 i) threshold 방식
- Settings: `window_ms=10`, `resample_dt_ms=0.1`, `n_std=3`, `min_duration_ms=5`, `exclude_frac=0`, `snap_search_ms=50`(정의만, 미사용).
- 조건마다:
  1. `fs = round(1/mean(diff(t)))`, `BPF_high` = 10 Hz(≤ 50 mm/s) 또는 50 Hz → `bpfft(trace, fs, 0, BPF_high)` = low-pass.
  2. baseline = onset 이전, 탐색 = onset~offset (lambda 기본 인자로 값을 묶음 — closure 버그를 피하는 올바른 방식).
  3. `find_beam_break_window` → threshold 아래 가장 긴 구간.
  4. `find_peaks` → `nearest_preceding_peak`(시작을 직전 peak로), `nearest_following_peak`(끝을 직후 peak로). 범위는 탐색 구간 전체라 `snap_search_ms`와 무관.
  5. `beam_break[sp][ang] = {event_start − onset, event_end − onset}` → nidq_start 기준.
  6. 2단 그림.
- 구간을 못 찾으면 `event_start = None` → `print`의 `{:.4f}`에서 TypeError.
- 셀 66이 `beam_break = {}`로 지우므로 최종 결과에 남지 않는다.

#### Cell 66 — 접촉 구간 ii) depth 방식
- Settings: `DEPTH_FRAC = 0.04`(핵심: dip 깊이의 4%), `n_std=3`, `EXTEND_TO_NOISE`, `SNAP_TO_PEAK=False`, `PLOT_SPEEDS`.
- 조건마다: 같은 low-pass → `find_contact_window_depth` → (선택) `snap_within` → 비교용 옛 threshold 방식.
- `beam_break[sp][ang] = {start, end (nidq_start 기준), "source": "optic"}`.
- 출력 예: 50 mm/s, 0°: depth 0.871–1.804 s, 옛 방식 0.850–1.817 s.

#### Cell 67 — 접촉 구간 iii) slider 전압 방식 (최종)
아이디어: 느린 속도(50 mm/s)의 optic 결과는 믿을 만하다 → 그때 slider 전압(= 위치)을 기록 → 모든 속도에서 slider가 같은 위치를 지나는 시각을 접촉 시각으로 본다. 빠른 속도에서는 optic이 low-pass에 뭉개지기 때문.
- import 재실행 (무해한 중복).
- Settings: `REF_SPEED=50`, `SLIDER_SMOOTH_MS=2.0`, `MOVE_EDGE_FRAC=0.05` ← `window_geometry`가 쓰는 전역이 여기서 처음 정의된다. 셀 67을 건너뛰면 셀 69 이후 NameError.
- `_first.get("source") != "slider"`이면 `beam_break_optic = deepcopy(beam_break)` → 재실행해도 optic 결과 보존.
- (1) 기준 전압: 50 mm/s 각 angle, trial마다 `trial_slider` → optic 접촉 시작/끝 시각의 slider 전압을 `np.interp` → median이 `contact_V[ang]`. 표준편차 1–14 mV로 재현성 좋음.
- (2) 모든 speed: trial마다 `find_crossing_time` → `trial_start/trial_end`, median이 `event_start/event_end`. `compareDf` = optic 대 slider 비교표. 50 mm/s는 거의 같고, 400 mm/s 225°는 optic 0.027 s 대 slider 0.070 s.
- (3) 확인 그림: 왼쪽 축 slider(파랑) + 오른쪽 축 optic(주황), 노랑 = slider 방식, 보라 = optic 방식, 금색 점 = trial별 통과점.
- `beam_break = beam_break_slider` → 최종 접촉 구간. raster(77)와 `build_analysis`(69)가 이 값을 쓴다.

### 1-C. 저장, 그림, batch, 확인 (셀 69–95)

#### Cell 69 — rawData / anaData / FR 만들기
- Settings: `STORE_PAD_S=1.0`(저장 여유), `BG_SEC=1.0`(BG 길이, 양쪽 각각), `EXTRA_MARGIN_S=0.0`, `SAVE_CSV`.
- `OVERWRITE`, `KEEP_BACKUP`은 정의만 하고 아무 함수도 읽지 않는다. 주석과 달리 항상 다시 만들고 덮어쓴다.
- `assert STORE_PAD_S >= BG_SEC`.
- `rawData = to_struct(rawData) if "rawData" in globals() else Struct()` → 커널에 있으면 이어서 씀.
- `recNum = binImecFiles.index(imecFilePath) + 1` → 정렬 안 된 glob 순서. 주석의 "cell 54"는 예전 셀 번호.
- `build_rec` → `build_analysis` → `compute_FR`. 필요한 전역이 여기서는 모두 존재: `updateCsv`(45/54), `nidq_V`(35), `spike_times`·`idxGoodSpike`·`ksDir`·`goodClusterIDs`(37), `sync_*`(39), `meanOptic` 등(59–61), `beam_break`·`beam_break_optic`·`contact_V`·`compareDf`(67), `csvGroup`(54), `BG_SEC`(69).
- `build_rec`은 `spike_times`(원본)와 `idxGoodSpike`로 good unit 전체를 다시 계산 → 셀 52에서 하나를 골랐어도 89 unit이 모두 저장된다.
- 출력: `rec13: 89 units, 320 trials, 4 speeds x 8 angles`.

#### Cell 70 — 파일에 합쳐 저장
- `merge_save` ×3 → `rat20_rawData.pkl`(842.7 MB), `_anaData.pkl`(114 MB), `_FR.pkl`(9.5 MB). 다른 rec은 유지, 이 rec만 덮어씀.
- `merge_save`는 기존 파일 전체를 읽은 뒤 다시 쓴다. 15 rec이면 약 12 GB를 매번 읽고 씀.
- `SAVE_CSV=True`이면 모든 rec의 `trials`, `summary`를 CSV로.

#### Cell 71 — 사용 예시
`'''...'''` 안은 미실행 (`compute_rates`는 존재하지 않는 이름, 실제는 `compute_FR`). 마지막 줄 `anaData.rec13.windows`만 실행.

#### Cell 74 — raster 설정
- `RASTER_MODES`: `scale` = window ×2, BG 1 s (`bg_s`가 `bg_frac`보다 우선) / `fixed` = 움직임 ±`STORE_PAD_S`, BG 1 s.
- `RASTER_SAVE_MODES`, `RASTER_SHOW_MODE`, `RASTER_OVERWRITE`.
- `cmap_ang`, `cmap_sp`, `legend_handles_*` → raster/tuning 함수가 읽는 전역.
- `count_window_overlaps` 출력: scale 76/319, fixed 304/319. move 간격 약 1.88 s라 fixed ±1 s window가 거의 다 겹친다.
- 주석의 "cell 63/65/72"는 예전 번호.

#### Cell 75 — cluster 다시 선택 (셀 52의 개선판)
- `spike_sec`를 `spike_times`에서 처음부터 재계산(good → nidq clock) → 셀 52, 39 상태와 무관하게 안전.
- input → `selected_cluster` → 빠른 raster (`compute_spike_windows`, `RASTER_SHOW_MODE`).

#### Cell 76
`binName` 출력.

#### Cell 77 — raster 저장
- `save_rasters(spike_sec, selected_cluster, ...)` → `raster_plots/spikeFigures_<cid>/AllSpeeds_2x2_<tag>.png`, `AllAngles_4x2_norm_<tag>.png`.
- input y/n → `y`이면 모든 good cluster 반복.

#### Cell 80 — 2D tuning
`plot_tuning(FR[rk].summary, selected_cluster, "contact", ratio=True)`. input y/n → 전체 `Tuning_contact_BG_ratio.png`.

#### Cell 81 — polar tuning
`plot_tuning_polar` → 그림 + `vec` 표 (unit 94: 800 mm/s PD 314°, selectivity 0.28). input y/n → 전체 저장 + `<rat>_<rk>_tuning_vector.csv`.

#### Cell 83 — 3D tuning
- `%matplotlib widget` → 이후 노트북 전체의 그림 백엔드가 바뀐다. `ipympl`이 없으면 에러. 다음 셀에서 `%matplotlib inline`으로 되돌리기 권장.
- `plot_tuning_3d(..., speed_axis="index", elev=25, azim=-60)`.

#### Cell 84
input y/n → 모든 unit의 3D 그림 저장 (기존 파일 skip).

#### Cell 86 — vector field
- `REC_COORDS = {"rec13": dict(ksDir=ksDir, AP=-2.56, ML=4.6, DV=0.8, ...)}` → 손 입력 좌표.
  - 파일명은 `dv850`인데 `DV=0.8`.
  - 출력 `DV -0.06–0.61 mm` → 일부 unit이 뇌 표면 위(음수). `probe_to_brain`의 DV는 tip 삽입 깊이인데, 채널 범위 + `TIP_OFFSET_UM`(175 µm)이 DV보다 길면 이렇게 된다. DV 정의 확인 필요.
  - AP 부호(−2.56 = bregma 뒤쪽) 해석도 확인 필요.
- Settings: `VF_KIND`, `VF_RATIO`, `TIP_OFFSET_UM`, `VF_VIEW`, `VF_MIN_SEL`, `VF_MIN_RATIO`, `VF_SPEEDS`, `VF_DIR`.
- `load_pkl(<rat>_FR.pkl)` → 모든 rec summary 합침(`SUM`). `REC_COORDS`의 rec이 없으면 assert.
- rec마다 `cluster_probe_positions` → `probe_to_brain` → `unit_tuning_vectors` → merge → `VF` (CSV 저장).
- speed별 패널 그림 + 모든 speed 한 패널 그림 → PNG.

#### Cell 88 — loop trial PSTH (선택 cluster)
- Settings: `PAIR_BASES`, `BIN_MS`, `SMOOTH_SIGMA_BINS`, `PRE_S`, `POST_S`, `MAX_GAP_S` + `OFFSET_HZ`, `SHOW_SPIKES`, `SHOW_MEAN`, `X_WINDOW`(speed별 dict 가능), `SAVE_LOOP_FIG`.
- `loopData[(base, sp)] = loop_trials(updateCsv, sp, base)` → 전역 `spike_sec`(셀 75 선택 cluster).
- `offset` = trial별 최대 `spkNum`의 90번째 백분위 × 1.1.
- (각도 쌍 × speed)마다 그림 1장 (16장). 파랑 = forward, 빨강 = return, 회색 점선 = 시작/끝, 검은 틱 = spike, 맨 위 검정 = 평균.
- 이름과 내용 불일치: `OFFSET_HZ`, "spike rate"라고 되어 있지만 실제로는 `spkNum`(bin당 개수)을 그림.
- 끝의 `'''...'''` = 16개를 한 그림에 넣던 예전 코드.

#### Cell 89 — 각도 쌍별 평균 (선택 cluster)
Simple 셀 34와 같은 그림을 메모리의 `loopData`로.

#### Cell 90 — "Mitra's idea" (꺼둠)
미실행이지만 출력 그림은 예전 실행의 잔재. 살릴 경우: `win = 5001` @ 30 kHz는 "~10 ms"가 아니라 약 167 ms. `tr["spk"]`에 음수가 있어 `np.add.at`에서 배열 끝으로 감겨 잘못 센다.

#### Cell 92 — 모든 rec의 loop data 저장
- `rawAll = load_pkl(<rat>_rawData.pkl)` → meta만 필요한데 파일 전체(rec당 약 0.8 GB)를 읽음.
- rec마다: `meta.binName`으로 imec → `kilosort4` → 저장된 `sync_slope/offset`으로 nidq clock → `trialsB = meta.trials`, `units = meta.goodClusterIDs`.
- 이후는 Simple과 동일 (`loop_trials` → `mean_rate` → pickle). pkl에 `csvName`, `sync_*` 키 없음.
- 전역 `spike_sec`, `spList`를 덮어씀 → 이후 88, 89, 94는 마지막 rec의 마지막 unit. 셀 75부터 다시.
- 출력: rec13만 저장.

#### Cell 94 — 확인: 왕복 짝짓기
- `CHK_SPEED = spList[3]`(= 1200), `CHK_BASE = 0`.
- move 표 + `gap_from_prev_end` (약 1.88 s로 일정 → forward/return 정확히 번갈아).
- 위: slider + trigger, 아래: spike-rate histogram. 파랑 = forward, 빨강 = return.
- 전역 `spike_sec` 사용 → 셀 92 이후 실행하면 다른 unit.

#### Cell 95 — 확인: slider 등속 여부
- `ANG_CHECK=-45`, trial의 slider를 0(nidq_start)~1(추정 끝)로 정규화.
- 왼쪽: 위치 대 시간/trig_dur (점선 = 등속). 오른쪽: 등속 대비 지연 [ms] → 가감속과 `MOVE_EDGE_FRAC = 0.05` 가정 확인.

---

## 2. 함수 역할 & 수정 포인트 (이 노트북 기준)

### 2-1. 함수가 실제로 불리는 셀

함수 내부 동작과 수정 줄은 `AnalysisSimple_1123_code_guide.md` 2-1 ~ 2-3과 같다.

| 함수 | 호출 셀 | 필요한 전역을 만드는 셀 |
|---|---|---|
| `ReadMeta`, `ReadBin`, `GainCorrectNI` | 33, 35, 43 | – |
| `ReadSyncBin`, `rising_edges`, `imec2nidq` | 39 (+40, 75, 77) | `sync_slope/offset` ← 39 |
| `ChannelCountsIM`, `read_npy`, `read_cluster_kslabel_tsv` | 37 | – |
| `getCsv`, `classifyCsv` | 45, 46 | – |
| `groupingCsv` | 54 | – |
| `moving_avg_resample` | 59 (그림용) | – |
| `bpfft`, `find_beam_break_window`, `nearest_*_peak` | 64, 66 | – |
| `find_contact_window_depth`, `snap_within` | 66 | – |
| `trial_slider`, `trial_onset_sec`, `find_crossing_time` (`smooth_slider` 간접) | 67, 95 | `nidq_fs` ← 35, `SLIDER_SMOOTH_MS`·`MOVE_EDGE_FRAC` ← 67 |
| `build_rec`, `build_analysis`, `compute_FR`, `rec_key`, `to_struct` | 69 | 35, 37, 39, 45, 54, 59–61, 67, 69 |
| `merge_save` | 70 | – |
| `raster_*`, `compute_spike_windows`, `count_window_overlaps`, `save_rasters` (`plot_*_grid` 간접) | 74, 75, 77 | `RASTER_MODES`·`cmap_*`·`legend_handles_*` ← 74, `beam_break` ← 67, `binPath` ← 33 |
| `plot_tuning`, `plot_tuning_polar`, `plot_tuning_3d` | 80–84 | `FR`, `rk` ← 69 |
| `cluster_probe_positions`, `probe_to_brain`, `unit_tuning_vectors`, `plot_vector_field*`, `load_pkl` | 86 | `REC_COORDS` ← 86 |
| `loop_trials`, `mean_rate` (`window_geometry`, `move_end_est` 간접) | 88, 89, 92 | `spike_sec` ← 75 또는 92, 설정 ← 88/92 |
| `move_end_est` | 94 | – |
| 여전히 미사용 | – | `SampRate`, `Int2Volts`(직접), `OriginalChans`, `ChanGainsIM`, `GainCorrectIM/OBX`, `ExtractDigital`, `parseFileName`, `build_ridge_datasets`, `plot_cluster`(`draw_ridgeplot` 미정의), `downsample_for_plot`, `to_plain`, `save_pkl`(직접) |

### 2-2. 셀 사이에서 바뀌는 전역변수 (가장 중요)

| 변수 | 처음 정의 | 바뀌는 곳 | 결과 |
|---|---|---|---|
| `spike_sec` | 37 (good 전체, imec clock) | 39 → nidq clock / 52 → cluster 1개 / 75 → 재계산 / 92 → 마지막 rec의 마지막 unit | 39 두 번 실행 시 이중 변환. 92 다음의 88·89·94는 엉뚱한 unit |
| `spList`, `angList` | 45 (본 실험 CSV) | 46 (calibration CSV), 92 (`spList`) | 두 CSV 조건이 다르면 이후 전부 calibration 기준 |
| `sync_slope/offset` | 39 (edge 개수가 같을 때만) | – | 개수가 다르면 NameError 또는 이전 rec 값 재사용 |
| `cal_t` | 43 (calibration 시간축) | 61 (조건 평균 시간축) | 61 이후 46 재실행 시 오류 |
| `beam_break` | 64 | 66 (초기화), 67 (slider로 교체) | FR·raster는 67 결과 사용 |
| `MOVE_EDGE_FRAC` | 67 | 92 | 67을 건너뛰면 69 이후 NameError |
| `EXTRA_MARGIN_S` | 69 | 92 | – |
| `PAIR_BASES`, `BIN_MS`, … | 88 | 92 | – |
| matplotlib 백엔드 | inline | 83 → widget | 이후 모든 그림이 widget |

### 2-3. 수정 코드

**(a) 셀 37 + 39 — sync를 안전하고 메모리 적게, 재실행해도 같은 결과**

셀 37 끝에 추가:

```python
spike_sec_imec = spike_sec.copy()   # keep the imec-clock copy so cell 39 can be re-run safely
```

셀 39 전체 교체:

```python
# Read only the imec sync column through a memmap (avoids loading the whole AP file into RAM)
nChI = int(imecMeta["nSavedChans"])
imecMM = np.memmap(os.path.join(binPath, imecBinName), dtype="<i2", mode="r")
imecMM = imecMM[: imecMM.size // nChI * nChI].reshape(-1, nChI)
imec_SY_sgnl = np.asarray(imecMM[:, nChI + imec_SY - 2]).astype(np.float32)  # same channel as ReadSyncBin
del imecMM

nidq_sync_ch = nidq_V[2, :]  # channel 3 -> index 2, 'Sync'
nidq_sync_edges = rising_edges(nidq_sync_ch, nidq_fs)
imec_sync_edges = rising_edges(imec_SY_sgnl, imec_fs)

# Always fit (never reuse a stale fit from a previous recording)
n_edges = min(len(nidq_sync_edges), len(imec_sync_edges))
if len(nidq_sync_edges) != len(imec_sync_edges):
    print(f"Warning: sync edges nidq {len(nidq_sync_edges)} vs imec {len(imec_sync_edges)} "
          f"-> fit on the first {n_edges}")
sync_slope, sync_offset = np.polyfit(imec_sync_edges[:n_edges], nidq_sync_edges[:n_edges], 1)

# A mis-paired edge list gives a large residual -> stop instead of silently mis-aligning
resid_ms = np.abs(imec2nidq(imec_sync_edges[:n_edges]) - nidq_sync_edges[:n_edges]).max() * 1000
print(f"Sync fit: nidq_time = {sync_slope:.10f} * imec_time + {sync_offset:.4f} "
      f"(n = {n_edges}, max residual = {resid_ms:.3f} ms)")
assert resid_ms < 1.0, "Sync residual > 1 ms -> edges are probably shifted by one pulse"

# Convert from the imec-clock copy -> safe to re-run this cell
spike_sec = imec2nidq(spike_sec_imec)
```

**(b) 셀 45 — CSV와 trigger가 한 칸 밀렸는지 검사** (`classifyCsv` 호출 바로 앞)

```python
MATCH_TOL_S = 0.3   # max allowed difference between CSV and trigger inter-trial intervals [s]

if not (len(oneCsv) == len(motor_start) == len(motor_end)):
    raise ValueError(f"CSV rows {len(oneCsv)} vs trigger starts {len(motor_start)} / "
                     f"ends {len(motor_end)} -> use the time-based matching of AnalysisSimple")

# Interval check is insensitive to the PC/nidq clock offset; a one-row shift breaks it
csvT = pd.to_datetime(oneCsv["start_time"], format="mixed")
dCsv = np.diff((csvT - csvT.iloc[0]).dt.total_seconds().to_numpy())
dTrig = np.diff(motor_start)
bad = np.where(np.abs(dCsv - dTrig) > MATCH_TOL_S)[0]
print(f"interval mismatch > {MATCH_TOL_S} s at rows {bad.tolist()} "
      f"(max {np.abs(dCsv - dTrig).max() * 1000:.0f} ms)")
if bad.size > 5:
    raise ValueError("CSV rows and triggers look shifted -> check for extra test triggers")
```

**(c) 셀 46 — 본 실험의 조건 목록을 덮어쓰지 않기**

```python
spListCal, angListCal, updateCalCsv = sliderLog.classifyCsv(oneCalCsv, cal_motor_start, cal_motor_end)
missing = [(sp, a) for sp in spList for a in angList
           if not ((updateCalCsv["cmd_speed"] == sp) & (updateCalCsv["stepper_ang"] == a)).any()]
assert not missing, f"calibration CSV has no trials for (speed, angle) = {missing}"
```

**(d) 셀 59, 60** — `range(int(repeatTime))` → `range(len(T))` (60은 `repeatTimeCal` → `len(T)`). 셀 59 루프 끝에 `plt.show(); plt.close(fig)`.

**(e) 셀 61** — 루프 안 `cal_t`를 `calMean_t`로 (두 군데).

**(f) 셀 69 — `OVERWRITE`가 실제로 동작하게** (`rk`를 정한 직후, `build_rec` 앞)

```python
outBase = os.path.join(saveDir, ratName)
frPath = outBase + "_FR.pkl"   # the small file is enough to know what is already saved
if not OVERWRITE and os.path.exists(frPath) and rk in load_pkl(frPath):
    raise RuntimeError(f"{rk} is already saved in {os.path.basename(frPath)} "
                       f"-> set OVERWRITE = True to rebuild it")
```

`KEEP_BACKUP`은 구현이 없으므로 지우는 편이 혼란이 적다.

**(g) 셀 70 + 92 — batch가 rawData를 통째로 읽지 않게**

셀 70 끝에 추가:

```python
# Small side file with only the per-recording meta (used by the loop-data batch cell)
metaOnly = Struct({k: Struct(meta=rawData[k].meta) for k in rawData})
save_pkl(metaOnly, outBase + "_meta.pkl")
```

셀 92:

```python
rawAll = load_pkl(os.path.join(folderPath, ratName) + "_meta.pkl")   # was: _rawData.pkl
```

**(h) 셀 84 끝 (또는 86 맨 앞)** — `%matplotlib inline` 추가.

### 2-4. 자주 바꿀 설정 → 위치

| 바꾸고 싶은 것 | 위치 |
|---|---|
| 접촉 검출 민감도 | 셀 66 `DEPTH_FRAC`, `n_std`, `min_duration_ms` / `BPF_high` 줄 |
| slider 방식 기준 속도 | 셀 67 `REF_SPEED` (그 속도의 optic이 정확해야 함) |
| FR에 쓸 접촉 구간 종류 | 셀 67 마지막 줄 `beam_break = beam_break_slider`. optic으로 바꾸면 `trial_start/trial_end`가 없어 `contact_trial` FR은 NaN |
| BG 길이, 저장 여유 | 셀 69 `BG_SEC`, `STORE_PAD_S` (`STORE_PAD_S >= BG_SEC` 필수) |
| raster window | 셀 74 `RASTER_MODES` |
| tuning의 FR 종류 | 셀 80–84 `kind="contact"` → `"contact_trial"`, `"contact_norm"`, `"move"` / `ratio=False`이면 Hz |
| vector field 좌표 | 셀 86 `REC_COORDS` (rec마다 한 줄), `TIP_OFFSET_UM` |
| loop PSTH y축을 Hz로 | 셀 88 `tr["spkNum"]` → `tr["rate"]`, `mSpk` → `m` |

---

## 3. main 흐름 도식 & 보충

### 3-0. 셀 단위 흐름

```
[input] = needs input()

Part 1: preprocess -> save
Cell 31,33  pick recording [input] ........ ReadMeta (imec + nidq)
Cell 35     read nidq (4 ch -> nidq_V) ..... ReadBin, GainCorrectNI   (whole recording in RAM)
Cell 37     good units (idxGoodSpike) ...... read_npy, kslabel tsv, ChannelCountsIM
Cell 39,40  clock sync -> nidq clock ....... ReadSyncBin, rising_edges, polyfit, imec2nidq
Cell 42,43  calibration file [input] ....... ReadMeta, ReadBin, GainCorrectNI
Cell 45,46  triggers + CSV [input x2] ...... getCsv, classifyCsv   (rows <-> triggers by order)
Cell 52     pick cluster [input] -> spike_sec (1 unit)
Cell 54     cut trial windows .............. groupingCsv -> csvGroup[sp][ang]
Cell 59-61  mean optic/slider/cal/subt ..... moving_avg_resample (plot only)
Cell 64,66  optic contact (66 overwrites) .. find_contact_window_depth, bpfft, find_beam_break_window
Cell 67     slider contact = final ......... trial_slider, find_crossing_time
Cell 69,70  build and save (all units) ..... build_rec, build_analysis, compute_FR, merge_save
                 |
                 v
   rat20_rawData.pkl (843 MB) / _anaData.pkl (114 MB) / _FR.pkl (9.5 MB)

Part 2: after cell 70 (globals in memory + 3 pkl files)
Cell 74-77  raster plots [input + y/n] ..... save_rasters, compute_spike_windows
Cell 80-84  tuning 2D/polar/3D [y/n] ....... plot_tuning(_polar, _3d)  <- FR[rk].summary in memory
Cell 86     vector field ................... probe_to_brain, cluster_probe_positions  <- <rat>_FR.pkl
Cell 88,89  loop PSTH (selected cluster) ... loop_trials -> mean_rate (global spike_sec)
Cell 92     loop data, all recs ............ loop_trials -> mean_rate  <- <rat>_rawData.pkl  -> loop_data/*.pkl
Cell 94,95  sanity checks .................. move_end_est, trial_slider
```

### 3-1. 다른 recording을 처리하는 순서

1. 셀 33 → 70을 순서대로 (64는 건너뛰어도 되지만 66 → 67은 필수). 셀 69는 메모리의 `rawData`/`anaData`/`FR`에 새 rec을 추가하고, 셀 70이 파일에 합친다.
2. 그림이 필요하면 셀 74–89.
3. 모든 recording 저장 후 셀 92를 한 번만.

2-3 (a) 수정 전이라면 recording마다 커널 재시작이 안전하다 (sync 값 잔존 문제).

### 3-2. AnalysisSimple과의 관계

| | `AnalysisSimple` 셀 33 | `AnalysisCode` 셀 92 |
|---|---|---|
| trial 표 | CSV 시간 기반 매칭으로 새로 만듦 | 셀 45 순서 대응으로 `rawData.meta.trials`에 저장된 것 |
| sync | 재계산 (memmap) | 저장된 `sync_slope/offset` |
| 전제 조건 | 원본 파일만 | recording마다 셀 33–70 선행 |
| 결과 pkl | `csvName`, `sync_*` 포함 | 이 키 없음 (Simple 셀 34로 그대로 그릴 수 있음) |

같은 rat에 두 경로를 섞으면 trial 표가 다르게 만들어질 수 있다 (드롭된 행 유무). 하나로 통일 권장.

### 3-3. 분석 해석 메모 (코드 버그 아님)

move 간격 약 1.88 s, `BG_SEC = 1`이라 한 trial의 `bg_pre`는 직전 move가 끝나고 약 0.9–1.9 s 뒤 구간이다. 직전 움직임의 offset 반응이 남아 있으면 BG가 부풀려지고 contact/BG 비율은 작게 나온다. `FR[rk].trials`의 `bg_pre_FR`과 `bg_post_FR`이 비슷한지 먼저 확인할 것. 셀 74 fixed 모드 window 304/319 겹침도 같은 원인.

---

## 4. 문제 목록 (우선순위순)

1. 셀 45: CSV 행과 trigger를 순서로만 대응. 앞에 test trigger가 끼면 모든 trial이 한 칸씩 밀린 채 에러 없이 저장. → 2-3 (b)
2. 셀 39: sync fit 조건부 실행(이전 rec 값 재사용), 재실행 시 이중 변환, ap.bin 전체 RAM 적재. → 2-3 (a)
3. 셀 31, 69: rec 번호가 정렬 안 된 glob 순서. `merge_save`가 `rec#` 키로 덮어쓰므로 순서가 바뀌면 다른 recording의 저장 데이터를 덮어쓸 수 있다. → `sorted(glob.glob(...))`
4. 셀 69: `OVERWRITE=False`가 동작하지 않음. → 2-3 (f)
5. 셀 86: 좌표 확인 필요 (`dv850` vs `DV=0.8`, 음수 DV unit).
6. 셀 46: `spList`/`angList`를 calibration 값으로 덮어씀. → 2-3 (c)
7. 셀 92: 전역 `spike_sec`/`spList` 덮어쓰기, rawData 전체 적재. → 2-3 (g)
8. 셀 70: `merge_save`가 파일이 커질수록 느려짐.
9. 셀 83: `%matplotlib widget`이 이후 모든 그림 방식을 바꿈. → 2-3 (h)
10. 사소한 것: 셀 61 `cal_t` 덮어쓰기, 셀 59/60 `repeatTime` 가정, 셀 64 None일 때 print 오류, 셀 88 라벨(Hz 대 개수), 셀 90 창 길이 주석과 음수 index, 미사용 변수(`nidq_Chan`, `nidqLabels`, `templates`, `snap_search_ms`, `KEEP_BACKUP`), 예전 셀 번호를 가리키는 주석.
