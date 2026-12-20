# Oil Spill Detection and Drift Modelling

Notebook for detecting oil spills in SAR satellite imagery and simulating
how a detected spill drifts. This is my part of **Aesteria**, a Smart India
Hackathon 2026 project built by Team Dev Zeppelin.

> Full team project (AIS vessel attribution, Java backend, dashboard):
> https://github.com/z3nic3/Aesteria

## My contribution
- Worked on training and evaluating the segmentation models for oil-spill detection
- Built the drift simulation with OpenDrift, which estimates a spill's origin
  (backward) and forecasts its spread (forward)
- Produced `drift_summary.csv`, the drift output the team's backend uses

Teammates built the AIS vessel-attribution backend, the dashboard and the deployment.

## Pipeline
SAR image -> segmentation mask -> detected spill events -> OpenDrift
simulation -> origin and forecast of the spill

The prototype uses **synthetic coordinates** for detected spills, so the drift
results demonstrate the pipeline and are not real-world forecasts.

## Results
The notebook trains models on a 5-class SAR segmentation dataset and
evaluates them on the test split:

| Run | Precision | Recall | F1 |
|---|---|---|---|
| Model run 1 | 0.915 | 0.933 | 0.912 |
| Model run 2 | 0.932 | 0.940 | 0.928 |

Numbers are taken directly from the notebook's evaluation output.

![Image, true mask and predicted mask](images/prediction_example.png)
![Confusion matrix](images/confusion_matrix.png)
![Training curves](images/training_curves.png)
![DeepLabV3+ output for a detected event](images/deeplabv3plus_event_output.png)
![OpenDrift simulation](images/drift_simulation.png)

## Limitations
- The dataset is heavily imbalanced: the background class dominates, which
  inflates the overall precision, recall and F1.
- Class 3 is very rare (about 23 thousand pixels against 16.8 million for
  class 0) and is almost never detected.
- Validation accuracy was unstable early in one training run.
- Spill locations are synthetic, and the drift forcing is simplified.

## Running it
1. Download the dataset: https://www.kaggle.com/models/nabilsherif/water-segmentation-3-deeplabv3-model
2. Extract it so the folders are `data/oil-spill/train/images`,
   `train/labels`, `test/images` and `test/labels`.
3. Install the packages imported in the first cells of the notebook
   (including OpenDrift), then run `notebook.ipynb` top to bottom.

## Tech stack
Python, Jupyter, deep-learning segmentation (U-Net, DeepLabV3+), OpenDrift,
NumPy, pandas, Matplotlib

## Credits
Team Dev Zeppelin, Smart India Hackathon 2026.