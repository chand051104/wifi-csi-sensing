# Seeing People Through Wi-Fi

CSC 8000 final project, Villanova University. Saichandra Reddy Kesari.

The notebook `wifi_csi_proj.ipynb` uses Wi-Fi channel state information (CSI) to detect presence, count 0–7 people and
recognise seven activities of one person. It also tests how well these hold up in an unseen session or room. Two public
datasets are analysed separately with a random forest (supervised) and k-means (unsupervised).

## Contents

| File | What it is |
| --- | --- |
| `wifi_csi_proj.ipynb` | The full analysis: data reading, cleaning, windows and features, data analysis, machine learning |
| `requirements.txt` | Library versions used for the final run |
| `README.md` | This file |

The derived data (the two training tables the notebook writes) is shipped separately as `derived_data.zip`.

## 1. Get the data

The raw data is not included. Download both datasets and place them next to the notebook:

| Dataset | Source | Folder expected by the notebook |
| --- | --- | --- |
| Movement (Wi-Fi CSI HAR) | Zhuravchak and Kapshii, figshare, https://doi.org/10.6084/m9.figshare.14386892 (CC BY 4.0) | `wifi_csi_har_dataset/` |
| Counting / presence | RadioPoints, Device-free RF Human Sensing Datasets, https://github.com/RadioPoints/Device-free_RF_Human_Sensing_Datasets | `crowd_counting_dataset/WiFi-CrowdCounting/` |

After unzipping, the folder should look like this:

```
wifi_csi_proj.ipynb
wifi_csi_har_dataset/
    room_1/1/data.csv      (one folder per session, each with data.csv and label.csv)
    room_1/1/label.csv
    ...
    room_3/5/
crowd_counting_dataset/
    WiFi-CrowdCounting/
        RoomA/0p ... RoomA/8p   (binary Intel 5300 CSI Tool logs, one per people count)
        RoomB/...
        RoomC/...
```

The movement data is read directly from CSV. The counting data is decoded from the binary logs inside the notebook.
The undocumented `8p` files are skipped.

## 2. Set up Python

Tested with Python 3.14 on macOS.

```
python3 -m venv .venv
source .venv/bin/activate          (Windows: .venv\Scripts\activate)
pip install -r requirements.txt
```

## 3. Run

Open `wifi_csi_proj.ipynb` in VS Code (or Jupyter), select the `.venv` kernel and run all cells from the top.
To use Jupyter instead of VS Code, also run `pip install jupyterlab` and start it with `jupyter lab`.

The notebook creates `derived_data/` and writes two files there. It writes no other files.

## Notebook sections

| Section | Content |
| --- | --- |
| 0 Setup | Libraries, paths and settings (window length, overlap, label purity, bands, seed) |
| 1 Data collection | Heading only; the sources are listed above |
| 2 Data description | 2a movement CSVs, 2b counting binary logs decoded into a table, 2c recording overview |
| 3 Data cleaning, windows and features | Cleaning, 50% overlapping windows (10 s counting, 100 packets movement), 406 / 308 features per window, the two training tables |
| 4 Data analysis | 4a statistics by class and room, 4b distributions, 4c the Wi-Fi waves, 4d subcarrier heatmaps |
| 5 Machine learning | 5a random forest under leak-free splits (unseen block, unseen session, unseen room), confusion matrices, accuracy per fold, learning curves; 5b k-means with elbow, PCA views and adjusted Rand index |
| 6 Findings and limitations | Heading only; the findings are in the report |

## Derived data (`derived_data.zip`)

One row per window. These are the tables both models are trained on.

| File | Rows × columns | Contents |
| --- | --- | --- |
| `movement_training_data.csv` | 1,104 × 318 | `room`, `session`, `label` (activity), `pos` and `wfrac` (window position and length as a share of its recording, used for the leak-free splits), 308 features, 5 summary columns `w_*` used in the plots |
| `counting_training_data.csv` | 809 × 417 | `room`, `session`, `label` (people, 0–7), `pos`, `wfrac`, 406 features, 5 summary columns `w_*`, `presence` (1 if anyone is in the room) |

Feature names: `<statistic>_p<antenna pair>b<band>` for the per-band statistics, `corr_mean_p<pair>`, `corr_std_p<pair>` and
`pc1_share_p<pair>` for subcarrier correlation, and `pp_<amp|phase>_<d<lag>|dop>_<statistic>_<pmean|pstd>` for the change
and Doppler features averaged over antenna pairs.

## Main results (random forest, accuracy)

| Task | Unseen block | Unseen session | Unseen room |
| --- | --- | --- | --- |
| Presence | 1.00 | 1.00 | >0.99 |
| Counting (0–7) | 0.79 | 0.79 | 0.33 |
| Movement (7 activities) | 0.65 | 0.67 | 0.60 |

k-means clusters agree with the room (ARI 0.51 counting, 0.24 movement) more than with the class (0.16 and 0.12).
