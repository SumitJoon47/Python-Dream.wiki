<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Dream Analysis System Wiki</h1>
<p>Welcome to the <strong>Dream Analysis System</strong> — a production-ready Python tool for analyzing, clustering, and interpreting dreams using machine learning and natural language processing.</p>
<hr>
<h2>🌙 Overview</h2>
<p>The Dream Analysis System is designed to process large collections of dreams from the <a href="https://www.dreambank.net/">DreamBank</a> dataset and extract meaningful insights through:</p>
<ul>
<li><strong>Clustering</strong>: Groups similar dreams together using K-Means</li>
<li><strong>Topic Modeling</strong>: Identifies recurring themes using Latent Dirichlet Allocation (LDA)</li>
<li><strong>Sentiment Analysis</strong>: Measures emotional tone and subjectivity</li>
<li><strong>Psychological Tagging</strong>: Detects common dream themes (anxiety, flying, water, etc.)</li>
<li><strong>Symbol Detection</strong>: Identifies recurring dream symbols (animals, family, nature, etc.)</li>
<li><strong>Visualizations</strong>: Generates 9 comprehensive charts and reports</li>
</ul>
<hr>
<h2>✨ Key Features</h2>

Feature | Description
-- | --
📊 9 Visualizations | Cluster plots, word clouds, sentiment analysis, heatmaps, and more
🎯 Smart Tagging | Automatically categorizes dreams by psychological themes
🔍 Symbol Recognition | Detects recurring dream symbols and objects
📈 Statistical Analysis | Comprehensive sentiment and text metrics
💾 Multiple Outputs | Visualizations, reports, and CSV exports
⚡ Scalable | Efficiently processes 200+ dreams


<hr>
<h2>⚙️ System Requirements</h2>
<ul>
<li><strong>Python</strong>: 3.8+</li>
<li><strong>RAM</strong>: 4GB minimum (8GB recommended for 500+ dreams)</li>
<li><strong>Storage</strong>: ~500MB for outputs</li>
<li><strong>Internet</strong>: Required for initial DreamBank data fetch</li>
</ul>
<hr>
<h2>📈 Performance Notes</h2>
<ul>
<li><strong>200 dreams</strong>: ~30-60 seconds</li>
<li><strong>500 dreams</strong>: ~2-3 minutes</li>
<li><strong>1,000+ dreams</strong>: 5-10 minutes</li>
</ul>
<p>Processing time depends on system resources and network speed.</p>
<hr>
<h2>🐛 Troubleshooting</h2>
<h3>"No dreams loaded"</h3>
<ul>
<li>Check internet connection</li>
<li>Verify DreamBank GitHub is accessible</li>
<li>Increase timeout in <code>load_dreambank_github()</code></li>
</ul>
<h3>"ImportError: No module named X"</h3>
<ul>
<li>Run <code>pip install -r requirements.txt</code></li>
<li>Ensure virtual environment is activated</li>
</ul>
<h3>"MemoryError with large datasets"</h3>
<ul>
<li>Reduce <code>num_dreams</code> in CONFIG</li>
<li>Reduce <code>max_tfidf_features</code></li>
<li>Increase system RAM or use swap</li>
</ul>
<h3>Output directories not created</h3>
<ul>
<li>Ensure write permissions in working directory</li>
<li>Manually create <code>outputs/</code> directory</li>
</ul>
<hr>
<h2>🔬 Methodology</h2>
<h3>Clustering</h3>
<p>K-Means clustering groups dreams by semantic similarity using TF-IDF vectors. Clusters represent distinct dream types (e.g., social anxiety dreams vs. adventure dreams).</p>
<h3>Topic Modeling</h3>
<p>Latent Dirichlet Allocation (LDA) identifies recurring themes across all dreams. Topics represent latent concepts that appear across multiple dreams.</p>
<h3>Sentiment Analysis</h3>
<p>TextBlob analyzes polarity (negative to positive) and subjectivity (objective to subjective) of dream narratives.</p>
<h3>Psychological Tagging</h3>
<p>Rule-based keyword matching identifies common dream themes from psychology literature (Jungian, Freudian perspectives).</p>
<hr>
<h2>📖 Further Reading</h2>
<ul>
<li><a href="https://www.dreambank.net/">DreamBank Research</a></li>
<li><a href="https://en.wikipedia.org/wiki/Latent_Dirichlet_allocation">LDA Topic Modeling</a></li>
<li><a href="https://textblob.readthedocs.io/">Sentiment Analysis with TextBlob</a></li>
<li><a href="https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html">K-Means Clustering</a></li>
</ul>
<hr>
<h2>📄 License</h2>
<p>This project uses the DreamBank dataset. Please refer to DreamBank's usage guidelines when publishing research.</p>
<hr>
<h2>🤝 Contributing</h2>
<p>Contributions are welcome! Please:</p>
<ol>
<li>Fork the repository</li>
<li>Create a feature branch</li>
<li>Submit a pull request with clear descriptions</li>
</ol>
<hr>
<h2>📞 Support</h2>
<p>For issues, questions, or suggestions:</p>
<ul>
<li>Open an GitHub issue</li>
<li>Check troubleshooting section above</li>
<li>Review code comments and documentation</li>
</ul>
<hr>
<h2>🎯 Version</h2>
<p><strong>Current Version</strong>: 1.0.0<br>
<strong>Last Updated</strong>: 2025<br>
<strong>Status</strong>: Production Ready</p>
<hr>
<p><strong>Happy dreaming! 🌙✨</strong></p></body></html><!--EndFragment-->
</body>
</html># Dream Analysis System Wiki

Welcome to the **Dream Analysis System** — a production-ready Python tool for analyzing, clustering, and interpreting dreams using machine learning and natural language processing.

---

## 🌙 Overview

The Dream Analysis System is designed to process large collections of dreams from the [[DreamBank](https://www.dreambank.net/)](https://www.dreambank.net/) dataset and extract meaningful insights through:

- **Clustering**: Groups similar dreams together using K-Means
- **Topic Modeling**: Identifies recurring themes using Latent Dirichlet Allocation (LDA)
- **Sentiment Analysis**: Measures emotional tone and subjectivity
- **Psychological Tagging**: Detects common dream themes (anxiety, flying, water, etc.)
- **Symbol Detection**: Identifies recurring dream symbols (animals, family, nature, etc.)
- **Visualizations**: Generates 9 comprehensive charts and reports

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| 📊 **9 Visualizations** | Cluster plots, word clouds, sentiment analysis, heatmaps, and more |
| 🎯 **Smart Tagging** | Automatically categorizes dreams by psychological themes |
| 🔍 **Symbol Recognition** | Detects recurring dream symbols and objects |
| 📈 **Statistical Analysis** | Comprehensive sentiment and text metrics |
| 💾 **Multiple Outputs** | Visualizations, reports, and CSV exports |
| ⚡ **Scalable** | Efficiently processes 200+ dreams |

---

## 🚀 Quick Start

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd dream-analysis-system

# Install dependencies
pip install pandas numpy scikit-learn matplotlib seaborn wordcloud textblob requests

# Download spaCy model
python -m spacy download en_core_web_sm
```

### Run Analysis

```bash
python dream_analysis.py
```

This will:
1. Download dreams from DreamBank GitHub repository
2. Preprocess and analyze the text
3. Generate 9 visualizations
4. Create a comprehensive report
5. Export results as CSV

**Output files:**
- `outputs/visualizations/` — 9 PNG charts
- `outputs/reports/dream_analysis_report.txt` — Full analysis report
- `outputs/results/dream_analysis_results.csv` — Raw results data

---

## 📋 System Architecture

```
Dream Analysis System
├── Data Loading
│   └── Fetch from DreamBank GitHub
├── Text Preprocessing
│   ├── Cleaning & normalization
│   └── Stopword removal
├── Feature Engineering
│   ├── Sentiment analysis (TextBlob)
│   ├── Psychological tagging
│   └── Symbol detection
├── Machine Learning
│   ├── TF-IDF vectorization
│   ├── K-Means clustering
│   └── LDA topic modeling
└── Output Generation
    ├── 9 visualizations
    ├── Statistical report
    └── CSV export
```

---

## 📊 Visualizations

The system generates **9 comprehensive visualizations**:

1. **Cluster Plot (PCA)** — 2D visualization of dream clusters
2. **Word Clouds** — Per-cluster vocabulary analysis
3. **Psychological Tags** — Theme frequency distribution
4. **Sentiment Analysis** — Polarity and subjectivity by cluster
5. **Length Distribution** — Dream word count histogram
6. **Similarity Heatmap** — Dream-to-dream content similarity
7. **Topic Distribution** — LDA topic prevalence
8. **Symbol Frequency** — Recurring dream symbol counts
9. **Cluster Distribution** — Dreams per cluster breakdown

---

## 🔧 Configuration

Edit the `CONFIG` dictionary to customize analysis:

```python
CONFIG = {
    'num_dreams': 200,           # Number of dreams to analyze
    'n_clusters': 5,             # K-Means cluster count
    'n_topics': 5,               # LDA topic count
    'random_state': 42,          # Reproducibility seed
    'min_dream_length': 50,      # Minimum words per dream
    'max_tfidf_features': 500,   # TF-IDF feature limit
}
```

---

## 📚 Psychological Themes Detected

The system recognizes these dream themes:

- **Anxiety** — exams, lateness, unpreparednes, worry
- **Fear/Chase** — monsters, danger, running, escape
- **Flying/Freedom** — soaring, floating, sky, clouds
- **Water** — oceans, swimming, drowning, waves
- **Death** — dying, funerals, graves
- **Social** — people, friends, family, crowds

---

## 🎭 Dream Symbols Detected

The system identifies these symbol categories:

- **Animals** — dogs, cats, birds, snakes, spiders, horses, fish
- **Family** — mother, father, siblings
- **Vehicles** — cars, buses, trains, planes, ships
- **Nature** — trees, mountains, forests, fields, gardens
- **Body** — hands, eyes, faces, hair, teeth, blood

---

## 📖 Usage Examples

### Basic Analysis
```python
from dream_analysis import main
main()
```

### Custom Configuration
```python
CONFIG['num_dreams'] = 500
CONFIG['n_clusters'] = 8
CONFIG['n_topics'] = 10
main()
```

### Load and Explore Results
```python
import pandas as pd

df = pd.read_csv('outputs/results/dream_analysis_results.csv')
print(df.head())
print(df['cluster'].value_counts())
print(df['polarity'].describe())
```

---

## 📊 Output Report Example

The generated report includes:

```
DATASET OVERVIEW:
- Total dreams analyzed: 200
- Total words processed: 45,000+
- Unique dreamers: 8

CLUSTERING RESULTS:
- Number of clusters: 5
- Cluster distribution: {0: 42, 1: 38, 2: 45, 3: 35, 4: 40}

SENTIMENT ANALYSIS:
- Average polarity: 0.125 (slightly positive)
- Average subjectivity: 0.680 (moderately subjective)

DREAM CHARACTERISTICS:
- Average length: 225 words
- Shortest dream: 50 words
- Longest dream: 1,200 words

TOP PSYCHOLOGICAL THEMES:
- Social: 85 occurrences
- Fear/Chase: 72 occurrences
- Water: 68 occurrences
...

TOP DREAM SYMBOLS:
- Nature: 92 occurrences
- Family: 78 occurrences
...

TOPIC MODELING (LDA):
Topic 0: dream, person, people, room, house, ...
Topic 1: car, drive, road, car, street, ...
...
```

---

## 🔄 Data Flow

```
DreamBank GitHub
       ↓
Load Dreams (requests)
       ↓
Preprocess Text (regex, stopwords)
       ↓
Feature Engineering
  ├─ Sentiment (TextBlob)
  ├─ Tags (keyword matching)
  └─ Symbols (pattern detection)
       ↓
Vectorization (TF-IDF)
       ↓
Machine Learning
  ├─ K-Means Clustering
  └─ LDA Topic Modeling
       ↓
Visualization (matplotlib, seaborn)
       ↓
Report Generation & Export
```

---

## 🛠️ Dependencies

| Package | Purpose |
|---------|---------|
| `pandas` | Data manipulation |
| `numpy` | Numerical computing |
| `scikit-learn` | ML algorithms (clustering, LDA, TF-IDF) |
| `matplotlib` | Static plotting |
| `seaborn` | Statistical visualization |
| `wordcloud` | Word cloud generation |
| `textblob` | Sentiment analysis |
| `requests` | HTTP requests for data loading |
| `spacy` | NLP (optional for advanced features) |

---

## ⚙️ System Requirements

- **Python**: 3.8+
- **RAM**: 4GB minimum (8GB recommended for 500+ dreams)
- **Storage**: ~500MB for outputs
- **Internet**: Required for initial DreamBank data fetch

---

## 📈 Performance Notes

- **200 dreams**: ~30-60 seconds
- **500 dreams**: ~2-3 minutes
- **1,000+ dreams**: 5-10 minutes

Processing time depends on system resources and network speed.

---

## 🐛 Troubleshooting

### "No dreams loaded"
- Check internet connection
- Verify DreamBank GitHub is accessible
- Increase timeout in `load_dreambank_github()`

### "ImportError: No module named X"
- Run `pip install -r requirements.txt`
- Ensure virtual environment is activated

### "MemoryError with large datasets"
- Reduce `num_dreams` in CONFIG
- Reduce `max_tfidf_features`
- Increase system RAM or use swap

### Output directories not created
- Ensure write permissions in working directory
- Manually create `outputs/` directory

---

## 🔬 Methodology

### Clustering
K-Means clustering groups dreams by semantic similarity using TF-IDF vectors. Clusters represent distinct dream types (e.g., social anxiety dreams vs. adventure dreams).

### Topic Modeling
Latent Dirichlet Allocation (LDA) identifies recurring themes across all dreams. Topics represent latent concepts that appear across multiple dreams.

### Sentiment Analysis
TextBlob analyzes polarity (negative to positive) and subjectivity (objective to subjective) of dream narratives.

### Psychological Tagging
Rule-based keyword matching identifies common dream themes from psychology literature (Jungian, Freudian perspectives).

---

## 📖 Further Reading

- [[DreamBank Research](https://www.dreambank.net/)](https://www.dreambank.net/)
- [[LDA Topic Modeling](https://en.wikipedia.org/wiki/Latent_Dirichlet_allocation)](https://en.wikipedia.org/wiki/Latent_Dirichlet_allocation)
- [[Sentiment Analysis with TextBlob](https://textblob.readthedocs.io/)](https://textblob.readthedocs.io/)
- [[K-Means Clustering](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html)](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html)

---

## 📄 License

This project uses the DreamBank dataset. Please refer to DreamBank's usage guidelines when publishing research.

---

## 🤝 Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Submit a pull request with clear descriptions

---

## 📞 Support

For issues, questions, or suggestions:

- Open an GitHub issue
- Check troubleshooting section above
- Review code comments and documentation

---

## 🎯 Version

**Current Version**: 1.0.0  
**Last Updated**: 2025  
**Status**: Production Ready

---

**Happy dreaming! 🌙✨**
