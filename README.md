# Smart Crossing — Pedestrian and Vehicle Trajectory Forecasting

Smart Crossing analyzes road-user movement in pedestrian crossing scenes. It forecasts short-term trajectories from video and estimates pedestrian direction from body pose in still images.

[Open in Google Colab](https://colab.research.google.com/github/Sakshinigam7/smart-crossing-trajectory-forecasting/blob/main/Smart_Crossing.ipynb)

## Features

- **Video mode** uses YOLO11n to detect pedestrians and vehicles, ByteTrack to follow them across frames, and linear regression to estimate their positions one second ahead. The output shows tracking IDs, movement trails, and forecast arrows.
- **Image mode** uses YOLO11n Pose to draw pedestrian skeletons and display a direction arrow when visible pose cues support an estimate.

## Run the project

1. Open the notebook using the Colab link above.
2. Run the cells in order, starting with dependency installation.
3. Upload one original image or video when prompted.
4. Run the prediction cell to view the annotated result, then use the export cell to download it.

## Evaluation

The movement dataset contains 100 synthetic samples, split into 80 training samples and 20 test samples. Both methods were evaluated on the same held-out test set.

| Method | Mean endpoint error |
| --- | ---: |
| Linear regression | 19.9 px |
| Constant-velocity baseline | 20.4 px |

## Limitations

The evaluation measures performance on synthetic trajectories. Accuracy on real footage has yet to be measured. Image arrows indicate pose-based direction cues. Automatic zebra-crossing detection is outside the current implementation.

## Repository files

- `Smart_Crossing.ipynb` — runnable notebook
- `movement_dataset.csv` — synthetic movement data with training and test split labels
