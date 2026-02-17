# Getting Started with Dream Analysis System

A complete guide to installing and running the Dream Analysis System.

---

## 📋 Prerequisites

Before you begin, ensure you have:

- **Python 3.8+** installed ([[Download Python](https://www.python.org/downloads/)](https://www.python.org/downloads/))
- **pip** (comes with Python)
- **git** (for cloning the repository)
- **4GB+ RAM** (8GB recommended)
- **Internet connection** (to download dreams from DreamBank)

---

## 💾 Installation Steps

### Step 1: Clone the Repository

```bash
git clone <your-repository-url>
cd dream-analysis-system
```

### Step 2: Create a Virtual Environment (Recommended)

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install pandas numpy scikit-learn matplotlib seaborn wordcloud textblob requests
```

### Step 4: Download spaCy Language Model

```bash
python -m spacy download en_core_web_sm
```

### Step 5: Verify Installation

```bash
python -c "import pandas, sklearn, seaborn, wordcloud, textblob; print('✓ All dependencies installed!')"
```

---

## 🚀 Running Your First Analysis

### Basic Run

```bash
python dream_analysis.py
```

**Expected output:**
```
================================================================================
DREAM ANALYSIS SYSTEM - STARTING
================================================================================

================================================================================
LOADING DREAM DATA FROM DREAMBANK
================================================================================
Fetching dreams from barb_sanders... ✓ Loaded 25 dreams
Fetching dreams from emma... ✓ Loaded 25 dreams
...
✓ Total dreams loaded: 200

================================================================================
PREPROCESSING
================================================================================
✓ Text preprocessing complete
✓ Extracting features...
✓ Creating TF-IDF vectors...
✓ Performing K-Means clustering...
✓ Running LDA topic modeling...

================================================================================
GENERATING VISUALIZATIONS
================================================================================
1/9 Creating cluster plot... ✓
2/9 Creating word clouds... ✓
3/9 Creating tag frequency chart... ✓
4/9 Creating sentiment analysis... ✓
5/9 Creating length distribution... ✓
6/9 Creating similarity heatmap... ✓
7/9 Creating topic distribution... ✓
8/9 Creating symbol frequency chart... ✓
9/9 Creating cluster distribution... ✓

================================================================================
GENERATING ANALYSIS REPORT
================================================================================
[Full report printed to console]

================================================================================
✓ ANALYSIS COMPLETE!
================================================================================

Generated files:
  📊 9 visualizations in: outputs/visualizations/
  📄 Report in: outputs/reports/dream_analysis_report.txt
  💾 Results CSV in: outputs/results/dream_analysis_results.csv
```

---

## ⚙️ Configuration Guide

### Adjusting Analysis Parameters

Open `dream_analysis.py` and modify the `CONFIG` dictionary:

```python
CONFIG = {
    'num_dreams': 200,           # Increase for larger analysis (50-1000)
    'n_clusters': 5,             # Number of dream clusters (3-10)
    'n_topics': 5,               # Number of topics (3-10)
    'random_state': 42,          # Keep for reproducibility
    'min_dream_length': 50,      # Minimum words (adjust quality threshold)
    'max_tfidf_features': 500,   # Feature count (higher = more detailed, slower)
}
```

### Common Configuration Scenarios

#### Quick Test Run
```python
CONFIG = {
    'num_dreams': 50,
    'n_clusters': 3,
    'n_topics': 3,
    'random_state': 42,
    'min_dream_length': 30,
    'max_tfidf_features': 200,
}
```

#### Detailed Analysis
```python
CONFIG = {
    'num_dreams': 500,
    'n_clusters': 8,
    'n_topics': 8,
    'random_state': 42,
    'min_dream_length': 50,
    'max_tfidf_features': 1000,
}
```

#### Production Run
```python
CONFIG = {
    'num_dreams': 1000,
    'n_clusters': 10,
    'n_topics': 10,
    'random_state': 42,
    'min_dream_length': 50,
    'max_tfidf_features': 1500,
}
```

---

## 📂 Output Structure

After running the analysis, you'll find:

```
dream-analysis-system/
├── outputs/
│   ├── visualizations/
│   │   ├── 01_cluster_plot.png
│   │   ├── 02_word_clouds.png
│   │   ├── 03_psychological_tags.png
│   │   ├── 04_sentiment_analysis.png
│   │   ├── 05_length_distribution.png
│   │   ├── 06_similarity_heatmap.png
│   │   ├── 07_topic_distribution.png
│   │   ├── 08_symbol_frequency.png
│   │   └── 09_cluster_distribution.png
│   ├── reports/
│   │   └── dream_analysis_report.txt
│   └── results/
│       └── dream_analysis_results.csv
├── dream_analysis.py
└── README.md
```

---

## 📊 Understanding the Output

### 01_cluster_plot.png
**What it shows:** 2D projection of dream clusters using PCA
**What to look for:** How separated the clusters are; cluster overlap indicates similarity

### 02_word_clouds.png
**What it shows:** Most frequent words in each cluster
**What to look for:** Distinctive vocabulary per cluster; common themes

### 03_psychological_tags.png
**What it shows:** Frequency of psychological themes (anxiety, fear, flying, etc.)
**What to look for:** Most common dream themes in your dataset

### 04_sentiment_analysis.png
**What it shows:** Emotional tone (polarity) and objectivity (subjectivity) by cluster
**What to look for:** Which clusters contain more positive/negative or emotional dreams

### 05_length_distribution.png
**What it shows:** Histogram of dream lengths
**What to look for:** Average dream length; whether dreams are short or detailed

### 06_similarity_heatmap.png
**What it shows:** How similar dreams are to each other
**What to look for:** Patterns of similarity; which dreams are most alike

### 07_topic_distribution.png
**What it shows:** How many dreams fall into each LDA topic
**What to look for:** Whether topics are evenly distributed or dominated by one

### 08_symbol_frequency.png
**What it shows:** Recurring symbols (animals, family, vehicles, nature, body parts)
**What to look for:** Most common dream symbols

### 09_cluster_distribution.png
**What it shows:** Number of dreams in each cluster
**What to look for:** Cluster balance; whether clustering is well-distributed

---

## 💻 Using the Results CSV

### Load and Explore

```python
import pandas as pd

# Load results
df = pd.read_csv('outputs/results/dream_analysis_results.csv')

# Basic info
print(df.head())
print(df.info())
print(df.describe())
```

### Analyze by Cluster

```python
# Dreams in cluster 0
cluster_0 = df[df['cluster'] == 0]
print(f"Cluster 0 has {len(cluster_0)} dreams")
print(f"Average polarity: {cluster_0['polarity'].mean():.3f}")

# Most positive cluster
positive_cluster = df.groupby('cluster')['polarity'].mean().idxmax()
print(f"Most positive cluster: {positive_cluster}")
```

### Filter by Characteristics

```python
# Long, emotional dreams
long_emotional = df[(df['dream_length'] > 400) & (df['polarity'] > 0.5)]
print(f"Found {len(long_emotional)} long, positive dreams")

# Dreams with anxiety theme
anxiety_dreams = df[df['tags'].str.contains('Anxiety', na=False)]
print(f"Found {len(anxiety_dreams)} anxiety-related dreams")
```

### Export Subset

```python
# Export cluster 2 dreams
cluster_2 = df[df['cluster'] == 2]
cluster_2.to_csv('cluster_2_analysis.csv', index=False)

# Export with specific columns
export_cols = ['raw_dream', 'cluster', 'polarity', 'tags', 'symbols']
df[export_cols].to_csv('dreams_export.csv', index=False)
```

---

## 🔍 Python API Usage

### Load Specific Functions

```python
from dream_analysis import preprocess_text, analyze_sentiment, tag_dream

# Process a single dream
dream = "I was flying over a beautiful city..."
cleaned = preprocess_text(dream)
sentiment = analyze_sentiment(dream)
tags = tag_dream(cleaned)

print(f"Sentiment: {sentiment}")
print(f"Tags: {tags}")
```

### Custom Analysis

```python
import pandas as pd
from dream_analysis import load_dreambank_github, preprocess_text

# Load dreams
dreams = load_dreambank_github(num_dreams=100)
df = pd.DataFrame(dreams)

# Custom feature
df['word_count'] = df['raw_dream'].apply(lambda x: len(str(x).split()))
df['has_people'] = df['raw_dream'].apply(lambda x: 'people' in str(x).lower())

# Analysis
print(f"Average words: {df['word_count'].mean():.0f}")
print(f"Dreams with people: {df['has_people'].sum()}")
```

---

## 🆘 Troubleshooting

### Issue: "ModuleNotFoundError: No module named 'pandas'"

**Solution:**
```bash
pip install --upgrade pip
pip install pandas numpy scikit-learn matplotlib seaborn wordcloud textblob requests
```

### Issue: "Failed to fetch dreams (HTTP 404)"

**Cause:** DreamBank repository structure changed  
**Solution:** Check the GitHub URL in `load_dreambank_github()`

### Issue: "MemoryError"

**Solutions:**
- Reduce `num_dreams` in CONFIG
- Close other applications
- Reduce `max_tfidf_features` to 200-300

### Issue: "spacy model not found"

**Solution:**
```bash
python -m spacy download en_core_web_sm
```

### Issue: Output directories not created

**Solution:**
```bash
mkdir -p outputs/visualizations
mkdir -p outputs/reports
mkdir -p outputs/results
```

### Issue: "Permission denied" when saving files

**Solution:**
```bash
# On macOS/Linux
chmod 755 .
python dream_analysis.py
```

---

## 🔄 Running Multiple Analyses

### Keep Results Organized

```python
import os
import shutil
from datetime import datetime

# Create timestamped output directory
timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
output_dir = f"analysis_{timestamp}"
os.makedirs(output_dir, exist_ok=True)

# Run analysis (modify code to save here)
# Then archive results
shutil.copytree('outputs', f"{output_dir}/outputs")
```

### Batch Analysis

```bash
#!/bin/bash
# Run multiple analyses with different configs

for clusters in 3 5 7; do
  for topics in 3 5 7; do
    echo "Running analysis: $clusters clusters, $topics topics"
    python dream_analysis.py
    mv outputs "analysis_c${clusters}_t${topics}"
  done
done
```

---

## 📚 Advanced Usage

### Using with Jupyter Notebook

```python
import pandas as pd
import matplotlib.pyplot as plt
from dream_analysis import main

# Run analysis
main()

# Load and visualize results
df = pd.read_csv('outputs/results/dream_analysis_results.csv')
df['polarity'].hist(bins=20)
plt.title('Sentiment Distribution')
plt.show()
```

### Integration with Other Tools

```python
# Export to JSON for web app
import json

df = pd.read_csv('outputs/results/dream_analysis_results.csv')
df_json = df.to_json(orient='records')

with open('dreams.json', 'w') as f:
    f.write(df_json)
```

---

## 📝 Next Steps

1. **Run your first analysis** with default settings
2. **Explore the visualizations** in `outputs/visualizations/`
3. **Read the report** in `outputs/reports/dream_analysis_report.txt`
4. **Adjust CONFIG** for your needs
5. **Analyze the CSV** with pandas for custom insights

---

## 📖 Learn More

- [[DreamBank Dataset](https://www.dreambank.net/)](https://www.dreambank.net/)
- [[scikit-learn Documentation](https://scikit-learn.org/)](https://scikit-learn.org/)
- [[Matplotlib Tutorial](https://matplotlib.org/stable/tutorials/index.html)](https://matplotlib.org/stable/tutorials/index.html)
- [[pandas Getting Started](https://pandas.pydata.org/docs/getting_started/index.html)](https://pandas.pydata.org/docs/getting_started/index.html)

---

**Ready to analyze dreams? Run `python dream_analysis.py` now! 🚀**