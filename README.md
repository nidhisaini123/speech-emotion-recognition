# Speech Emotion Recognition

This project aims to develop a system for recognizing emotions from speech signals. The goal is to classify audio samples into different emotional categories using machine learning and signal processing techniques.

## Problem Statement

Given a dataset of speech recordings, the task is to extract relevant features and build a model that can accurately identify the emotion expressed in each recording. The emotions to be classified may include happiness, sadness, anger, fear, surprise, and neutral.

## Approach

1. **Feature Extraction:**
   - Extract features such as MFCCs, pitch, energy, and spectral properties from audio files.
2. **Data Preprocessing:**
   - Normalize and clean the data, handle missing values, and split into training and testing sets.
3. **Model Building:**
   - Train machine learning models (e.g., SVM, Random Forest, Neural Networks) on the extracted features.
4. **Evaluation:**
   - Assess model performance using accuracy, precision, recall, and F1-score.

## Files
- `CodeC(compatitive).ipynb`: Notebook for competitive model development.
- `CodeNC(non_compatitive).ipynb`: Notebook for non-competitive model development.
- `FeaturesNC(results).csv`: Extracted features and results.
- `problem statement.pdf`: Detailed problem statement.
- `Report.pdf`: Project report and findings.

## Usage
1. Open the notebooks to review code and experiments.
2. Use the provided CSV for feature analysis and model input.
3. Refer to the report for methodology and results.

## Requirements
- Python 3.x
- Libraries: numpy, pandas, scikit-learn, librosa, matplotlib

## References
- See `problem statement.pdf` for full details.

---
*This README summarizes the Speech Emotion Recognition project as described in the provided problem statement.*
