# 📊 Data Meme Generator

A **dataset-agnostic data processing and visualization pipeline** that converts any CSV into rich visual insights — automatically. No hardcoded column names, no domain-specific assumptions.

> Feed it data. Get charts. It's that simple.

## ✨ Features

- **Auto-preprocessing** — handles nulls, duplicates, type inference, date parsing
- **Trend & Pattern Analysis** — descriptive stats, correlations, KMeans clustering
- **5 Chart Types Auto-Generated** — distributions, heatmaps, scatter, bar, PCA cluster map
- **Fully Dataset-Agnostic** — works with any well-formed CSV across any domain

## 🗂️ Project Structure

```
data-meme-generator/
├── src/
│   ├── pipeline.py        # End-to-end orchestrator
│   ├── data_loader.py     # CSV loading & validation
│   ├── preprocessor.py    # Cleaning & type inference
│   ├── trend_analyzer.py  # Stats + KMeans clustering
│   └── visualizer.py      # Chart generation (matplotlib)
├── data/
│   └── sample/
│       └── employees.csv  # Example dataset
├── outputs/               # Generated charts saved here
├── tests/
│   └── test_pipeline.py
├── requirements.txt
└── README.md
```

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/Crocobeats/data-meme-generator.git
cd data-meme-generator
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run on sample data
```bash
python src/pipeline.py data/sample/employees.csv
```

### 4. Run on your own CSV
```bash
python src/pipeline.py path/to/your/data.csv --output my_charts/
```

## 📈 Generated Outputs

| File | Description |
|------|-------------|
| `01_distributions.png` | Histogram per numeric feature |
| `02_correlation_heatmap.png` | Pairwise correlation matrix |
| `03_scatter.png` | First two numeric features plotted |
| `04_categorical_bar.png` | Top categories in first string column |
| `05_clusters_pca.png` | KMeans clusters visualized via PCA |

## 🧠 How It Works

```
CSV Input
   ↓
DataLoader    → validates file type, loads into DataFrame
   ↓
Preprocessor  → drops nulls/dupes, strips whitespace, parses dates, fills medians
   ↓
TrendAnalyzer → descriptive stats, correlation matrix, KMeans (k=2–4)
   ↓
Visualizer    → auto-generates 5 charts, saves to outputs/
```

## 📦 Tech Stack

- `pandas` — data loading and manipulation
- `numpy` — numerical operations
- `scikit-learn` — KMeans clustering, PCA, StandardScaler
- `matplotlib` — chart generation

## 📄 License

MIT License
