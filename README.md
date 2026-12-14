# Steel-Sheet Measurement and Quality Control

Measures steel sheets in a video stream and marks each one **ACCEPTED** or **REJECTED** against a 1200 mm ± 15 mm length spec.

A custom-trained YOLOv8 model detects the sheets, a tracker follows each one across frames, and one verdict per tracked sheet is written to a CSV file.

## How it works

```
video file -> FFmpeg -> MediaMTX (RTSP) -> frame reader thread
           -> YOLOv8 detection + tracking -> length estimate -> verdict -> CSV
```

1. **Stream.** `stream_to_mediamtx_high_quality.sh` loops a video file into an RTSP server, standing in for a line camera.
2. **Read.** A background thread decodes the stream with FFmpeg and keeps only the latest frame.
3. **Detect and track.** `best.pt` finds sheets, and Ultralytics tracking gives each one an ID.
4. **Measure.** The height of the bounding box in pixels is converted to millimetres with a fixed scale: the 530 px measurement span equals 1945 mm.
5. **Finalise.** The longest length seen for a sheet (at least 1000 mm) becomes final once it has stopped growing for 6 processed frames, or the current reading drops 35 mm below it. Growth of 8 mm or less is treated as jitter.
6. **Judge.** Within 15 mm of 1200 mm is accepted; anything else is rejected.

## Requirements

- Python 3.9 or newer
- FFmpeg and `ffprobe`
- [MediaMTX](https://github.com/bluenviron/mediamtx)
- `nc` (netcat), used by the run script

## Setup

```bash
python3 -m venv yolo_env
source yolo_env/bin/activate
python -m pip install -r requirements.txt
```

Put the MediaMTX executable in the project folder, install it on `PATH`, or set `MEDIAMTX_BIN`.

## Run

```bash
./run_qc_pipeline.sh                          # uses videos/steel_plates_cutting.mp4
./run_qc_pipeline.sh /full/path/to/video.mp4  # another video
MEDIAMTX_BIN=/full/path/to/mediamtx ./run_qc_pipeline.sh
```

Press `q` in the monitor window, or `Ctrl+C` in the terminal, to stop.

## Output

Each run creates `outputs/production_runs/qr_test_YYYYMMDD_HHMMSS.csv` with these columns:

`time, id, sheet_no, status, final_length_mm, delta_mm, target_length_mm, tolerance_mm`

## Settings

Defined at the top of `production.py`:

| Setting | Default |
| --- | --- |
| `TARGET_LENGTH_MM` | 1200.0 |
| `TOLERANCE_MM` | 15.0 |
| `VISIBLE_BELT_LENGTH_MM` | 1945.0 |
| `BELT_START_Y_PIXEL`, `BELT_END_Y_PIXEL` | 150, 680 |

The pixel values and the belt length are specific to the sample video. A different camera needs new values.

The stream address defaults to `rtsp://localhost:8554/belt_stream` and can be changed with the `RTSP_URL` environment variable.

## Model and data

- One class: steel plate
- 161 annotated frames taken from the sample video (113 train, 32 validation, 16 test)
- YOLOv8 nano, 50 epochs, 640 px input

```bash
python train_model.py
```

Copy the new `best.pt` from the training run folder to the project root to use it.

## Files

| File | Purpose |
| --- | --- |
| `production.py` | Live measurement and QC monitor |
| `run_qc_pipeline.sh` | Starts MediaMTX, the publisher and the monitor |
| `extract_frames.py` | Saves every third video frame for labelling |
| `train_model.py`, `test_model.py` | Train and preview the detector |
| `get_points.py`, `test_warp.py`, `calibrate.py` | Perspective-correction experiments, not used by `production.py` |

## Limitations

- The scale is linear and ignores camera perspective, so accuracy depends on position in the frame.
- Measurements have not been checked against physically measured sheets.
- The model was trained and validated on frames from a single video, so it may not generalise to other scenes.
- Sheets are assumed to travel vertically through the frame.
- If the stream drops after the first frame, the monitor keeps showing the last frame instead of reconnecting.
- The stable-frame check counts processing loops, so a repeated frame can count more than once.
