# Mini Project: IoT Intrusion Detection - Data Preprocessing

## Project Structure

```

{root}
├── data/               # Preprocessed outputs (train/test/val CSVs, meta.json)
├── notebooks/
│   └── data_preprocessing.ipynb   # Notebook for preprocessing and feature engineering
└── raw_datasets/       # Raw data downloaded from Kaggle

```

---

## Raw Datasets (Kaggle)

### UNSW-NB15
- [NUSW-NB15_features.csv](https://www.kaggle.com/datasets/mrwellsdavid/unsw-nb15?select=NUSW-NB15_features.csv)  
- [UNSW-NB15_1.csv](https://www.kaggle.com/datasets/mrwellsdavid/unsw-nb15?select=UNSW-NB15_1.csv)  
- [UNSW-NB15_2.csv](https://www.kaggle.com/datasets/mrwellsdavid/unsw-nb15?select=UNSW-NB15_2.csv)  
- [UNSW-NB15_3.csv](https://www.kaggle.com/datasets/mrwellsdavid/unsw-nb15?select=UNSW-NB15_3.csv)  
- [UNSW-NB15_4.csv](https://www.kaggle.com/datasets/mrwellsdavid/unsw-nb15?select=UNSW-NB15_4.csv)  

### BoT-IoT
- [BoT-IoT Dataset](https://www.kaggle.com/datasets/vigneshvenkateswaran/bot-iot)  

---

## Notes

- The `data/` folder contains the outputs of preprocessing:  
  - Train / Validation / Test CSV files  
  - `meta.json` describing features, labels, and class distributions  
- The `raw_datasets/` folder contains the original CSV files downloaded from Kaggle.  
- The preprocessing notebook (`notebooks/data_preprocessing.ipynb`) covers cleaning, feature engineering, normalization, and train/val/test splits.  
