# Team 14 M2 model handoff

The two trained archives and the executed `project_models.ipynb` are ready for M3. Day 2 remains ungenerated and unevaluated. The board headers in this branch are still the original demo headers.

## Model results

| Model | Method | Layers | Float held-out accuracy | QAT held-out accuracy |
|---|---|---|---:|---:|
| Word | QAT, 8-bit weights | 637 → 64 → 32 → 6 | 65/72 (90.3%) | 66/72 (91.7%) |
| Gesture | QAT, 8-bit weights | 600 → 64 → 32 → 6 | 112/120 (93.3%) | 113/120 (94.2%) |

Activations use 8-bit quantisation. Word output order is `on, off, stop, go, _unknown, _silence`. Gesture output order is `idle, wave, circle, shake, knock, tilt`.

The five quantiser functions were transferred from Assignment 3–4's `doorbell_gesture.ipynb` at commit `be772c32f539944e4077ce82603838dbfaced612`. The supplied checks passed with 98% 8-bit agreement on the small test model.

## Archive checksums

```text
d47dc5ac5c6fd4df29db09af79a2d342d5da238d454801cc83e82130f95966c1  model_word.npz
cd1ec7cae8cf1fbb3c5aaf236ddf21663345646815921790b771028a38aeeb82  model_gesture.npz
```

Both archives loaded successfully, contained finite parameters and positive normalization scales, and exported successfully with the supplied exporter in a temporary directory. The generated headers were not installed in the sketch.

## Day 1 exploration

The default twin scored action recall 35/38 and precision 0.897, with 24 false wakes per streamed hour. A separate Day 1 check changing only `gest_need=3` scored 37/38 recall, 0.974 precision and zero false wakes per hour. Average action delay increased from 0.529 s to 0.678 s. This is a candidate for M5 to confirm on the board.

The notebook's small search also found `word_thr=0.8 gest_thr=0.9 gest_need=3` with 37/38 recall and 1.00 precision. This changes two gesture settings. Use the single-setting candidate for a one-change comparison, or document both changes if testing the combined candidate. Keep Day 2 untouched until configurations are frozen.

## Next steps for M3

From the project root, with Python 3.12 or newer for the supplied exporter:

```bash
python export_model.py model_word.npz --as word
python export_model.py model_gesture.npz --as gesture
```

Upload the resulting sketch and benchmark both models on the ESP32-S3. Hardware placement, kernel selection, live hub integration and full-day evaluations remain pending. Freeze the chosen configurations before executing the notebook's Day 2 cell.

## Training environment

The notebook cells through Day 1 were executed using Python 3.11.15, NumPy 2.4.6, PyTorch 2.16.0+cpu and Matplotlib 3.11.2. These differ from some course requirement pins. Training used the supplied team-specific training splits and calibration data. Held-out clips and windows were used for evaluation.
