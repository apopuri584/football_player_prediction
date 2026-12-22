# Football Player Tracking and Speed Estimation

A computer vision pipeline that detects and tracks players in American football footage, estimates their speed and distance, and produces an annotated video.

Developed while working under Professor Patrick Flynn at the University of Notre Dame.

## How it works

1. **Detection:** A pretrained YOLOv8 model runs on the full frame and on overlapping tiles to find small, distant players.
2. **Field filtering:** A field mask removes spectators and other off-field detections.
3. **Camera motion compensation:** ORB feature matching and RANSAC account for camera movement.
4. **Tracking:** A Kalman filter with Hungarian matching uses motion, box overlap, and jersey color to keep player IDs.
5. **Occlusion handling:** Two-stage matching, motion prediction, and track stitching help follow players through pile-ups.
6. **Analysis:** The pipeline estimates speed and distance for each player and draws the results on the video.

## Getting started

```bash
pip install ultralytics opencv-python numpy pandas matplotlib scipy jupyter
jupyter notebook
```

Open the notebook, set `VIDEO_PATH` to your clip (the default is `output_000.mp4`), and run all cells. The YOLOv8 weights download automatically on the first run.

## Outputs

Results are saved to the `output/` folder.

| File | Contents |
|---|---|
| `player_annotations.mp4` | Video with tracked players |
| `tracks.csv` | Frame-by-frame tracking and velocity data |
| `summary.csv` | Summary statistics for each player |
| `player_*.png` | Speed profile and movement path for each player |
| `all_players_speed_vs_position.png` | Speed versus position for all players |
| `avg_speed_per_player.png` | Average speed comparison |

## Key settings

| Setting | Default | Purpose |
|---|---|---|
| `MODEL` | `yolov8m.pt` | Trade speed for accuracy |
| `USE_TILING` | `True` | Find more small players, at the cost of run time |
| `CONF` | `0.20` | Detection confidence threshold |
| `PLAYER_HEIGHT_YD` | `2.0` | Assumed player height, used to convert pixels to yards |
| `EXCLUDE_IDS` | `[]` | Remove referees or coaches from the statistics |

## Limitations

- Speed and distance are estimates based on an assumed player height, not a calibrated field measurement.
- Player IDs can be lost or switched during heavy pile-ups.
- Field detection relies on a green playing surface.

## Built with

Python, YOLOv8 (Ultralytics), OpenCV, NumPy, pandas, SciPy, Matplotlib
