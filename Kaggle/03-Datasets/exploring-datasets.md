# Kaggle Datasets - Exploring and Using

## What are Kaggle Datasets?

Kaggle hosts **200,000+ public datasets** covering all domains of machine learning and data science. These datasets are free to download, use in competitions, and for personal projects.

## Finding Datasets

### Browse by Category

Visit https://www.kaggle.com/datasets and filter by:

**Popular Categories:**
- Computer Vision (images, videos)
- NLP (text, books, articles)
- Tabular Data (CSV, databases)
- Time Series (stock prices, weather)
- Audio & Music
- Games & Simulations
- Healthcare & Medicine
- Finance & Economics
- Sports & Entertainment

### Search and Filter

```
Filters available:
├── File Type (CSV, JSON, Image, etc.)
├── Size (Small < 100MB, Medium, Large > 1GB)
├── License (CC0, MIT, GPL, etc.)
├── Usability Score (Quality rating 1-10)
└── Tags (specific topics)
```

## Popular Datasets

### 1. Titanic Dataset
```
Task: Predict survival on Titanic
Size: < 1 MB
Format: CSV
Perfect for: Beginners, classification
```

### 2. MNIST / Fashion MNIST
```
Task: Digit/clothing classification
Size: ~50 MB
Format: Images (28x28 grayscale)
Perfect for: Computer vision intro
```

### 3. House Prices
```
Task: Predict house prices
Size: < 1 MB
Format: CSV
Perfect for: Regression, feature engineering
```

### 4. Dogs vs Cats
```
Task: Binary image classification
Size: ~800 MB
Format: Images (various sizes)
Perfect for: CNN practice
```

### 5. COVID-19 Open Research Dataset (CORD-19)
```
Task: NLP, research analysis
Size: Several GB
Format: JSON, text
Perfect for: NLP, text mining
```

## Downloading Datasets

### Via Website

1. Navigate to dataset page
2. Click **Download** button
3. Extract files locally

### Via Kaggle API

```bash
# Install API
pip install kaggle

# Download dataset
kaggle datasets download -d username/dataset-name

# Example: Download Titanic
kaggle datasets download -d heptapod/titanic

# Unzip
unzip titanic.zip
```

### In Kaggle Notebooks

```python
# Datasets automatically available at:
import os
print(os.listdir('/kaggle/input'))

# Example: Load Titanic data
import pandas as pd
df = pd.read_csv('/kaggle/input/titanic/train.csv')
```

## Using Datasets

### Basic Exploration

```python
import pandas as pd
import matplotlib.pyplot as plt

# Load data
df = pd.read_csv('dataset.csv')

# Basic info
print(df.head())
print(df.info())
print(df.describe())

# Check missing values
print(df.isnull().sum())

# Visualize
df['column'].hist()
plt.show()
```

### Image Datasets

```python
from PIL import Image
import os

# List image files
image_folder = '/kaggle/input/cats-and-dogs/train/cats'
images = os.listdir(image_folder)

# Load and view image
img = Image.open(os.path.join(image_folder, images[0]))
img.show()

# With PyTorch
from torchvision import datasets, transforms

transform = transforms.Compose([
    transforms.Resize((224, 224)),
    transforms.ToTensor()
])

dataset = datasets.ImageFolder('path/to/images', transform=transform)
```

### Text Datasets

```python
# Load text data
with open('dataset.txt', 'r') as f:
    text = f.read()

# Or with pandas
df = pd.read_csv('text_dataset.csv')

# Tokenization for NLP
from transformers import AutoTokenizer
tokenizer = AutoTokenizer.from_pretrained('bert-base-uncased')
tokens = tokenizer(df['text'].tolist(), padding=True, truncation=True)
```

## Dataset Quality

### Usability Score

Kaggle rates datasets (1-10) based on:
- **Completeness** - All files present
- **Documentation** - Clear description
- **Data Quality** - Clean, well-structured
- **Update Frequency** - Regularly maintained

**Look for:** Score ≥ 7.0 for quality datasets

### Check Before Using

✅ Read dataset description  
✅ Review file structure  
✅ Check license compatibility  
✅ Look at example notebooks  
✅ Read community discussions  

## Creating Your Own Dataset

### 1. Prepare Data

```python
# Organize files
my_dataset/
├── train.csv
├── test.csv
├── README.md (description)
└── images/ (if applicable)
```

### 2. Upload via Website

1. Go to https://www.kaggle.com/datasets
2. Click **New Dataset**
3. Upload files (drag & drop)
4. Add title and description
5. Choose license
6. Add tags
7. Publish

### 3. Upload via API

```bash
# Create metadata file
cat > dataset-metadata.json << EOF
{
  "title": "My Dataset",
  "id": "username/my-dataset",
  "licenses": [{"name": "CC0-1.0"}]
}
EOF

# Upload
kaggle datasets create -p /path/to/dataset
```

### 4. Update Existing Dataset

```bash
# Create new version
kaggle datasets version -p /path/to/dataset -m "Updated with new data"
```

## Dataset Licenses

### Common Licenses

**CC0 (Public Domain)**
- Use for anything
- No attribution required
- Most permissive

**CC BY (Attribution)**
- Use freely
- Must give credit

**CC BY-SA (Share-Alike)**
- Use freely
- Derivative works must use same license

**Database License (DbCL)**
- Open data license

**Commercial Use**
- Check if commercial use allowed
- Some datasets are non-commercial only

## Best Practices

### For Finding Datasets

1. **Start with high usability scores** (≥7.0)
2. **Check update recency** - Recent updates indicate active maintenance
3. **Read notebooks** - See how others used it
4. **Review discussions** - Known issues, tips

### For Using Datasets

1. **Understand the data**
   ```python
   # Always start with EDA
   df.head()
   df.info()
   df.describe()
   df.isnull().sum()
   ```

2. **Check for data leakage**
   - Test set should not have labels
   - Features shouldn't reveal target directly

3. **Respect licenses**
   - Commercial use restrictions
   - Attribution requirements

4. **Version control**
   - Note dataset version used
   - Results may vary across versions

### For Creating Datasets

1. **Clear documentation**
   - What is the data?
   - How was it collected?
   - What can it be used for?

2. **Clean data**
   - Handle missing values
   - Consistent formatting
   - Remove duplicates

3. **Appropriate license**
   - Choose based on intended use
   - CC0 for maximum openness

4. **Example notebooks**
   - Show how to use the data
   - Basic EDA and modeling

## Working with Large Datasets

### Streaming Data

```python
# Read in chunks
chunk_size = 10000
for chunk in pd.read_csv('large_file.csv', chunksize=chunk_size):
    process(chunk)
```

### Sample First

```python
# Work with subset during development
df_sample = pd.read_csv('large_file.csv', nrows=10000)

# Develop pipeline on sample
# Then apply to full dataset
```

### Use Kaggle Notebooks

- Free compute with large datasets
- No need to download locally
- GPU/TPU for processing

## API Reference

### List Datasets

```bash
# List all datasets
kaggle datasets list

# Search by keyword
kaggle datasets list -s "covid"

# Filter by user
kaggle datasets list --user username
```

### Download

```bash
# Download specific dataset
kaggle datasets download -d username/dataset-name

# Download to specific path
kaggle datasets download -d username/dataset-name -p /path/to/save

# Download specific file
kaggle datasets download -d username/dataset-name -f filename.csv
```

### Dataset Information

```bash
# Get metadata
kaggle datasets metadata username/dataset-name

# List files in dataset
kaggle datasets files username/dataset-name
```

## Integration with ML Workflows

### With PyTorch

```python
from torch.utils.data import Dataset, DataLoader
import pandas as pd

class KaggleDataset(Dataset):
    def __init__(self, csv_file):
        self.data = pd.read_csv(csv_file)
    
    def __len__(self):
        return len(self.data)
    
    def __getitem__(self, idx):
        return self.data.iloc[idx].values

dataset = KaggleDataset('/kaggle/input/dataset/train.csv')
loader = DataLoader(dataset, batch_size=32, shuffle=True)
```

### With TensorFlow

```python
import tensorflow as tf

# Load dataset
df = pd.read_csv('/kaggle/input/dataset/train.csv')

# Create tf.data.Dataset
dataset = tf.data.Dataset.from_tensor_slices(
    (df[features].values, df['target'].values)
)

dataset = dataset.shuffle(1000).batch(32).prefetch(tf.data.AUTOTUNE)
```

### With Hugging Face Datasets

```python
from datasets import load_dataset

# Load from CSV
dataset = load_dataset('csv', data_files='/kaggle/input/dataset/train.csv')

# Use with transformers
from transformers import AutoTokenizer
tokenizer = AutoTokenizer.from_pretrained('bert-base-uncased')

def tokenize(examples):
    return tokenizer(examples['text'], truncation=True, padding=True)

dataset = dataset.map(tokenize, batched=True)
```

## Next Steps

1. [Download your first dataset](https://www.kaggle.com/datasets)
2. [Explore popular datasets](./popular-datasets.md)
3. [Create custom datasets](./creating-datasets.md)
4. [Use in competitions](../02-Competitions/participation-guide.md)

---

## Quick Reference

**Find datasets:**
```
https://www.kaggle.com/datasets
```

**Download via API:**
```bash
kaggle datasets download -d username/dataset-name
```

**Load in notebook:**
```python
import pandas as pd
df = pd.read_csv('/kaggle/input/dataset-name/file.csv')
```

---

**Explore, analyze, and build with Kaggle datasets!** 📊
