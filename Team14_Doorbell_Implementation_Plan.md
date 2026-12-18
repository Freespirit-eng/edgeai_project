# Team 14 · Complete Smart Doorbell

**Submission: 19 December 2026.** Deliver one offline ESP32-S3 demonstration, an individual viva, an approximately eight-page PDF report and a GitHub link. This is a work plan. All measured values must come from the team’s runs.

## Current progress · 18 December 2026

| Mission | Status | Next action or evidence |
|---|---|---|
| M1 · Board and USB stream | **Complete** | Both the 5-second check and the 60-second Team 14 Day 1 demo passed using the original sketch and paced USB playback. |
| M2 · Team models | **Complete** | Both QAT8 archives and the executed Day 1 notebook are in the root. See [M2 handoff](M2_HANDOFF.md) for hashes, scores and export checks. |
| M3 · Deploy and benchmark | Ready for handoff | Srijan exports both headers, uploads the combined sketch, then benchmarks both models on the board. |
| M4 · Battery server and hub | Ready to start in parallel | Srijan can test the local A1 prediction now. The remote teammate can test the replies separately. A live hub run with a real battery prediction is still pending. |
| M5–M6 · Improve and evaluate | Pending | Capture a five-minute baseline with Team 14 models. Tune on Day 1, freeze, then compare baseline and final on both days. |
| M7–M8 · Report and demo | Pending | Use final-system measurements for the report and rehearse the unseen-day command. |

**M1 evidence.** [Five-second check](run_14_paced_5s.json) and [60-second demo](run_14_paced_60s.json). The minute-long run reached the end with 960,000 audio samples, 3,000 motion samples and 6,001 accepted frames. CRC errors, invalid lengths and missing frames were all zero. The ESP32 ran the demo int8 models from flash using the C kernel.

| Observation from the 60-second demo | Result |
|---|---|
| Stream duration and laptop timing | 60 s of input took 71.07 s of wall time. Maximum lag was 11.07 s. |
| Link traffic and processing | 2,034,013 bytes in, 1,794 bytes out as reported by the board. Board busy time was 14.86 s, or 24.76% of stream duration. |
| Demo recognition | Gestures 3/3 correct. Words 1/4 matched, with 58 false detections. Actions 3/6 matched, with three false cancellations. |
| Example for the viva | A knock woke the doorbell at 49.00 s. A false stop detection cancelled the interaction at 49.79 s. |

**Working setup.** The laptop player spaces USB writes with `--paced-usb` and waits for the final summary through quiet intervals. Keep this flag on board playback commands and record wall-time lag for each final run. The earlier invalid JSONs document debugging. Only valid runs count toward evaluation.

**Kit edit limits.** Manual edits are permitted in `project_models.ipynb`, `doorbell_system/door_logic.h`, `hub/reply.py`, `play_scene.py` and `doorbell_twin.py` as specified in the brief. Use the supplied exporter to generate model headers. The M1 fix is confined to `play_scene.py`; the original board sketch and serial helper were restored before the successful runs.

### Day 1 decision and Day 2 freeze

Both 300-second hardware runs used scene hash `a38e41bbd881`, Team 14 QAT8 models, SRAM and SIMD. Use `run_14_baseline.json` (gest_need=2) and `run_14_gest_need3_retry.json` (gest_need=3). Each action received a battery-backed hub reply. Action recall rose from 35/38 to 37/38 and false wakes fell from two to zero. Mean action delay rose from 0.529 s to 0.678 s. Freeze gest_need=3 as final and gest_need=2 as baseline before generating Day 2. Retain all other Day 1 settings for both comparisons. M3 deployment and the Day 1 hardware comparison are verified.

## Who does what in parallel

| When | Srijan · with the board | Remote teammate · laptop only | Handoff that unlocks the next stage |
|---|---|---|---|
| Start | M1. Verify USB, starter firmware and demo stream. Then start the A1 server locally. | M2. Port the quantiser, train the word and gesture models, record held-out scores. | Remote → Srijan: both NPZs, notebook, model settings and hashes. |
| After the models arrive | M3. Export, flash, benchmark memory/kernel choices and run a five-minute baseline. | M4. Test the hub with local A1 and improve replies. M5. Inspect Day 1 errors on the laptop twin. | Remote → Srijan: tested reply file, hub startup steps and one candidate setting. Srijan → remote: benchmark and baseline run JSON. |
| After Day 1 integration | M5–M6. Confirm the improvement on hardware, freeze both configurations and collect paired runs. | Score the returned runs, check experiment settings and draft the evaluation as results arrive. | Srijan → remote: each valid run, final sketch, settings, timings and any failure notes. |
| Before submission | Reboot and rehearse the offline demo. Complete hardware and energy analysis. | Assemble the report and repository evidence. Rehearse the model, hub and evaluation explanations. | Both review the final evidence and practise explaining the other person’s part. |

Both people work from the same kit revision. Srijan owns the sketch, generated headers, board settings and hardware logs. The remote teammate owns the model notebook, exported NPZs, twin experiments and hub reply code. Exchange files privately or through an agreed repository branch. The hub and A1 server must ultimately run on **Srijan’s laptop** so the demo works offline. The two-person split covers implementation. Credit each actual contributor and prepare all four roster members for the individual viva.

## M1 · Bring up the board and stream — Srijan

1. Use Python 3.11–3.13 and install the project requirements in a local environment on each laptop. A copied assignment virtual environment may point to an old install path. Record any package-version substitutions.
2. In Arduino IDE select **ESP32S3 Dev Module**, enable **USB CDC On Boot**, select **OPI PSRAM**, and use the course-tested Espressif core 3.3.3 if available. Upload the supplied `doorbell_system/doorbell_system.ino` with its original demo headers. Close Serial Monitor before Python opens the port.
3. From the project root in PowerShell, identify the actual port and play one minute. Use the full five-minute scene as input and limit playback for this check.

```powershell
python board_link.py ports
$port = Read-Host "ESP32-S3 COM port"
python board_link.py --port $port info
python door_scene.py --team 14 --day 1
python play_scene.py --paced-usb --team 14 --port $port --seconds 60 --tag paced_60s
```

**Done when:** INFO identifies both demo models and reports memory/kernel support, and streaming completes. Keep the run as a domain-shift example. If there is no board response, check the selected port, data cable, CPU board selection, CDC setting and competing serial programs.

## M2 · Produce both team models — remote teammate

**Completed on 18 December 2026.** The executed notebook, both QAT8 archives, held-out scores, checksums and Day 1 findings are recorded in [M2_HANDOFF.md](M2_HANDOFF.md). The steps below describe the M2 procedure. M3 board deployment and benchmarking are still pending.

1. Set `TEAM = 14` in `project_models.ipynb`. Transfer `quantise_tensor`, `calibrate`, `quantise`, `int_forward` and `fake_quant` from `Team14_Assignment3-4/doorbell_gesture.ipynb`. Run the five checks before training.
2. Train the word model on Team 14 audio features (49 × 13 MFCCs = 637 inputs) and the gesture model on motion windows (600 inputs). Use the provided data splits. Use the earlier PTQ/QAT results to choose a quantised configuration for each. Record method, bit width, class order and held-out accuracy separately for each model.
3. Execute the notebook **through Day 1 only**. Its last cell generates and evaluates Day 2. Leave that cell until the configurations are frozen in M5.
4. Send `model_word.npz`, `model_gesture.npz`, the notebook with outputs so far and the model choices. Run `Get-FileHash model_word.npz,model_gesture.npz` on both laptops to confirm they match. Srijan generates headers from these exact files.

**Done when:** quantiser checks pass, both archives export successfully and both teammates can identify the exact models being evaluated.

## M3 · Deploy and select memory and kernels — Srijan

```powershell
python export_model.py model_word.npz --as word
python export_model.py model_gesture.npz --as gesture
# Upload the updated sketch from Arduino IDE, then close Serial Monitor.
python board_link.py --port $port info
python board_check.py --port $port --team 14
```

Compare flash, SRAM and PSRAM and the available C, ANSI and SIMD implementations per model. Record warm and cold latency, available memory and which configurations actually fit with **both** models loaded. Weigh speed against SRAM headroom. A two-bit configuration in this kit still stores each weight in one byte. Explain how packing four weights per byte would affect storage and unpacking cost if discussing that alternative.

Apply each selected placement/kernel with `board_link.py --port $port send`. For example, the commands sent to the sketch can be `PLACE word sram` and `KERNEL gesture simd`; choose all four values from your measurements. Check INFO and GET after a reboot or upload and verify the configuration captured by the scene player. Save `board_check.json` before running another benchmark. Run a full Day 1 baseline; if the hub is still being prepared, use this as a hardware check and capture the comparable hub-enabled baseline in M6.

## M4 · Connect the real battery model and owner replies — remote first, then Srijan

Use the existing `Team14_Assignment1/model/model.pt`, `config.json` and FastAPI app. Run the following in **two separate terminals** on the same laptop, each starting from the course-project root. Use an environment with the respective requirements installed.

```powershell
# Terminal 1
Set-Location Team14_Assignment1
python -m uvicorn app.main:app --host 127.0.0.1 --port 8001
```

```powershell
# Terminal 2
$env:A1_URL = "http://127.0.0.1:8001"
$env:HUB_LM = "none"
python -m uvicorn hub.app:app --host 127.0.0.1 --port 8000
```

Without the board, use the local FastAPI docs at `http://127.0.0.1:8000/docs`. POST `/start` with the following example, check `battery_ok`, then POST individual decisions to `/event`, e.g. `{"t":2.0,"action":"visitor","cause":"wave"}`. Inspect `/log` at the end.

```json
{"team":14,"seconds":300,"status":{"battery_v":3.7,"temp_c":28.0,"wifi_rssi_dbm":-60,"age_months":8}}
```

| Send in order | Expected behavior |
|---|---|
| visitor, ring | Visitor count increments once. The hub passes that count as rings per day and returns an owner reply with real battery days. |
| dnd, ring, message | Both actions appear in the log as held, with notification suppressed. |
| urgent, dnd, ring | Urgent gets through, the second tilt switches DND off, and normal rings notify again. |
| Start another day | Visitor count, held count and DND state reset. |

Improve `hub/reply.py`. For example, distinguish a held message from a held ring and describe a detected shake without inventing an emergency. Test the text, battery source and notification flag. Send the edited file and working setup to Srijan. **Acceptance on the board laptop:** each live decision receives a reply using the real A1 estimator. If serving fails, the kit supports `A1_DIR` pointing to the actual A1 directory. A debug mock cannot supply submission evidence.

## M5 · Improve continuous detection on Day 1 — both

The remote teammate runs the twin using the same NPZs as the board. Inspect missed and extra events. A missed wave or knock can lose the following command too. Check the six-second awake window, one accepted command per wake, ignored chatter and sleeping commands. Go rings, on or circle leaves a message, stop or off cancels, shake requests urgent help while awake, and tilt toggles DND.

```powershell
python door_scene.py --team 14 --day 1
python doorbell_twin.py --team 14 --day 1 --word model_word.npz --gesture model_gesture.npz
```

Choose **one** change supported by a Day 1 error. For example, if gestures fire on isolated noise, compare the default `gest_need=2` with `gest_need=3`. Use the twin’s `--set` option and inspect action recall, false wakes and delay. Requiring more agreement can also miss short gestures. Srijan confirms the candidate on Day 1 and updates the selected default in `doorbell_system/door_logic.h`. For a change to detector logic itself, mirror it in the twin and retain the original firmware revision for baseline runs.

**Freeze before Day 2:** record the baseline and final settings, model hashes, selected kernels/placements and sketch revision. Both people use these exact configurations from now on. If the change hurts Day 2 performance, report the result as observed.

## M6 · Collect four comparable valid runs — Srijan runs, teammate scores

Use the same hub version and battery model for every run. Use full five-minute scenes at real-time speed. For a one-setting comparison, explicitly supply the baseline or final value **on every run**, even when it matches the compiled default. The following example assumes the chosen change was `gest_need`; substitute your measured choice. Keep the six-second door rule fixed.

```powershell
$hub = "http://127.0.0.1:8000"
python play_scene.py --paced-usb --team 14 --day 1 --port $port --hub $hub --tag baseline --set gest_need=2
python play_scene.py --paced-usb --team 14 --day 1 --port $port --hub $hub --tag final --set gest_need=3
# After freeze only
python door_scene.py --team 14 --day 2
python play_scene.py --paced-usb --team 14 --day 2 --port $port --hub $hub --tag baseline --set gest_need=2
python play_scene.py --paced-usb --team 14 --day 2 --port $port --hub $hub --tag final --set gest_need=3
```

The remote teammate also runs both frozen configurations on Day 2 in the twin and saves the completed notebook outputs. For each scored board run verify `valid=true`, a full scene, real A1 replies, correct models/settings and matching scene hashes within each day’s pair. Share the four JSONs and the console timing summaries. An interrupted or corrupt run needs a hardware retry. For repeated failures, start with a five-second paced USB check, then repeat full-day paced runs. The supplied board_check stress command does not pass the pacing flag. Reserve **at least 20 minutes of streaming alone** for the four scored runs, plus time for uploads, setup and retries.

## M7 · Turn the evidence into the report — both

| Owner | Evidence and analysis |
|---|---|
| Srijan | Build a stage-by-stage table for MFCC, word inference, gesture inference, detection/rules, result transmission, framing/CRC/buffers, total board busy time, USB link, A1 prediction and reply generation. Include location, runtime bytes including windows and activations, time per call, calls per second and processor share where applicable. Distinguish measured values from calculated or unavailable figures. |
| Srijan | Report USB bytes in/out and compare outgoing events with raw audio. Estimate energy using datasheet idle and active power at the stated operating condition (240 MHz, radios off). Sum idle power × day duration plus each stage’s busy time × (active power − idle power), counting busy intervals once. Explain how actual compute costs and visitor count affect battery life and which inputs the A1 predictor sees. |
| Remote | Give held-out word/gesture accuracy plus a four-row board results table (Day 1/2 × baseline/final). Report word, gesture and action precision/recall, false wakes per streamed hour, event-to-decision delay and decision-to-reply latency. Explain the chosen precision/recall tradeoff, the before/after differences and three timestamped mistakes or near-misses. |
| Remote | Answer the four responsible-AI questions using observed behavior: missed visitors versus false urgent alerts, what event-only transmission protects and costs, what replies can safely claim, and who synthetic voices/motions may poorly represent. |
| Both | Assemble about eight pages covering system design, models, measurements, improvement, evaluation and limitations. Include the LLM-use log and actual individual contributions. Cross-check every results table against its run or notebook output. |

## M8 · Submit and rehearse — 19 December

- [ ] Repository contains the executed notebook, both final NPZs, exact uploaded sketch and model headers, working hub, four valid run JSONs and `board_check.json`. Provide reproducible local A1 startup instructions and make the required A1 files available to the evaluator.
- [ ] PDF opens, GitHub link opens for the evaluator, and model choices and final settings agree across firmware, report and notebook.
- [ ] Reboot the board, start A1 and the hub on Srijan’s laptop, confirm the selected kernels and placements, and rehearse with an already evaluated day. Keep the final settings explicit if they are not compiled defaults.
- [ ] On demo day enter the instructor’s day number, generate the scene and stream it live. Explain the path from gesture to wake, word to decision, hub to owner, then show the run validity and score. The brief permits up to two retries for an invalid run.

```powershell
$day = Read-Host "Instructor's day number"
python door_scene.py --team 14 --day $day
# Assumes final detection settings are compiled and the measured placement/kernel choices are active.
python play_scene.py --paced-usb --team 14 --day $day --port $port --hub http://127.0.0.1:8000 --tag demo
```

**Viva practice:** each member should explain one complete visitor interaction, why each model uses its selected precision and memory, one measured bottleneck, a mistake that affected the owner, and why clip accuracy can differ from live action recall.
