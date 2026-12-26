# Robotics Data Cleaning and Task Prediction (LIBERO)

## What this project does
This project cleans a messy robot dataset (LIBERO-Object) and trains a model to predict the robot task from its body state.

The dataset has 454 episodes (tests). 203 episodes were made dirty on purpose:
- wrong instructions (90)
- swapped camera views (70)
- flipped gripper open/close (43)

## Tools
- Python (pandas, numpy)
- scikit-learn (Random Forest)
- Jupyter Notebook
- pyarrow

## Workflow
1. Downloaded dataset from Hugging Face (kierisi/libero_object_corrupted).
2. Read answer key (corruption_manifest.csv).
3. Merged answer key with robot action file (file-000.parquet) on episode_index.
4. Removed dirty episodes (30,182 rows). Kept clean episodes (36,802 rows).
5. Saved clean data as libero_cleaned.parquet.
6. Flattened robot state lists (8 numbers) into separate columns.
7. Trained Random Forest (100 trees) to predict task_index.

## Results
- Clean data accuracy: 96.1%
- Dirty data accuracy: 94.1%
- Cleaning improved accuracy by ~2% and removed 45% bad data.

## Files
- 02_robotics_cleaning.ipynb - notebook with code
- libero_cleaned.parquet - cleaned dataset
- libero_clean_rf_model.pkl - saved model