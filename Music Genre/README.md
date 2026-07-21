## Music Genre Modelling

### Developer Instructions

0. Download Music Genre Dataset from [GTZAN Dataset](https://web-wp.archive.org/web/20220120112420/http://marsyas.info/downloads/datasets.html).

1. Create and activate environment

```bash
conda create -n music_genre python=3.10 -y

conda activate music_genre
```

2. Install dependencies

```bash
conda install numpy pandas matplotlib seaborn librosa scikit-learn tqdm ipykernel ipywidgets py-xgboost
```

### Development Cycle

1. Feature Extraction
2. Training
3. Tuning & Feature Engineering
