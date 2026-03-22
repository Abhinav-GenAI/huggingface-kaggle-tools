# Working with Datasets

## What is the Datasets Library?

The **Datasets** library by Hugging Face provides efficient tools for loading, processing, and sharing datasets for machine learning. It's designed to handle datasets of any size efficiently using Apache Arrow.

## Key Features

✅ **100,000+ datasets** on Hugging Face Hub  
✅ **Memory-efficient** - Handle datasets larger than RAM  
✅ **Fast processing** - Apache Arrow backend  
✅ **Streaming** - Work with huge datasets without downloading  
✅ **Built-in caching** - Automatic result caching  
✅ **Easy sharing** - Push/pull from Hub  

## Installation

```bash
pip install datasets
```

## Loading Datasets

### From Hugging Face Hub

```python
from datasets import load_dataset

# Load full dataset
dataset = load_dataset("imdb")

# Load specific split
train_dataset = load_dataset("imdb", split="train")
test_dataset = load_dataset("imdb", split="test")

# Load specific configuration
dataset = load_dataset("glue", "mrpc")
```

### From Local Files

```python
# CSV files
dataset = load_dataset("csv", data_files="my_file.csv")

# JSON files
dataset = load_dataset("json", data_files="my_file.json")

# Text files
dataset = load_dataset("text", data_files="my_file.txt")

# Multiple files
dataset = load_dataset(
    "csv",
    data_files={"train": "train.csv", "test": "test.csv"}
)
```

### Streaming Large Datasets

```python
# Don't download, stream on-the-fly
dataset = load_dataset("wikipedia", "20220301.en", streaming=True)

# Iterate without loading into memory
for example in dataset["train"]:
    print(example)
    break  # Process one at a time
```

## Dataset Structure

### DatasetDict

```python
dataset = load_dataset("imdb")
print(dataset)

# Output:
# DatasetDict({
#     train: Dataset({
#         features: ['text', 'label'],
#         num_rows: 25000
#     })
#     test: Dataset({
#         features: ['text', 'label'],
#         num_rows: 25000
#     })
# })

# Access splits
train = dataset["train"]
test = dataset["test"]
```

### Dataset Object

```python
# View single example
print(train[0])
# {'text': 'A wonderful film...', 'label': 1}

# View multiple examples
print(train[:3])

# Column names
print(train.column_names)
# ['text', 'label']

# Features
print(train.features)
```

## Processing Data

### Map Function (Most Important!)

```python
# Apply function to all examples
def add_length(example):
    example["length"] = len(example["text"])
    return example

dataset = dataset.map(add_length)
```

### Batched Processing (Faster)

```python
# Process in batches for speed
def tokenize_batch(examples):
    return tokenizer(examples["text"], truncation=True, padding=True)

tokenized = dataset.map(tokenize_batch, batched=True)
```

### With Transformers Tokenizer

```python
from transformers import AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained("bert-base-uncased")

def tokenize_function(examples):
    return tokenizer(
        examples["text"],
        padding="max_length",
        truncation=True,
        max_length=512
    )

tokenized_datasets = dataset.map(tokenize_function, batched=True)
```

### Remove Columns

```python
# Remove unnecessary columns
dataset = dataset.remove_columns(["text"])

# Keep only specific columns
dataset = dataset.select_columns(["input_ids", "attention_mask", "label"])
```

### Rename Columns

```python
dataset = dataset.rename_column("label", "labels")
```

## Filtering Data

```python
# Filter examples
def is_long(example):
    return len(example["text"]) > 500

long_texts = dataset.filter(is_long)

# Filter with lambda
dataset = dataset.filter(lambda x: x["label"] == 1)
```

## Splitting Datasets

```python
# Split into train/test
dataset = dataset["train"].train_test_split(test_size=0.2)

# Creates DatasetDict with 'train' and 'test'
print(dataset)

# Split into train/val/test
train_testvalid = dataset["train"].train_test_split(test_size=0.2)
test_valid = train_testvalid["test"].train_test_split(test_size=0.5)

dataset = {
    "train": train_testvalid["train"],
    "validation": test_valid["train"],
    "test": test_valid["test"]
}
```

## Shuffling and Selecting

```python
# Shuffle
shuffled = dataset.shuffle(seed=42)

# Select subset
small_dataset = dataset.select(range(1000))

# Random sample
sample = dataset.shuffle(seed=42).select(range(100))
```

## Sorting

```python
# Sort by column
sorted_dataset = dataset.sort("length")
```

## Creating Custom Datasets

### From Dictionary

```python
from datasets import Dataset

data = {
    "text": ["Hello", "World", "!"],
    "label": [0, 1, 0]
}

dataset = Dataset.from_dict(data)
```

### From Pandas

```python
import pandas as pd

df = pd.DataFrame({
    "text": ["Hello", "World"],
    "label": [0, 1]
})

dataset = Dataset.from_pandas(df)
```

### From Generator

```python
def my_generator():
    for i in range(100):
        yield {"text": f"Example {i}", "label": i % 2}

dataset = Dataset.from_generator(my_generator)
```

## Saving and Loading

### Save to Disk

```python
# Save processed dataset
dataset.save_to_disk("path/to/dataset")

# Load back
from datasets import load_from_disk
dataset = load_from_disk("path/to/dataset")
```

### Export Formats

```python
# To CSV
dataset.to_csv("output.csv")

# To JSON
dataset.to_json("output.json")

# To Pandas
df = dataset.to_pandas()

# To Parquet
dataset.to_parquet("output.parquet")
```

### Share on Hub

```python
# Login first
from huggingface_hub import login
login()

# Push to Hub
dataset.push_to_hub("username/dataset-name")

# Load from Hub
dataset = load_dataset("username/dataset-name")
```

## Popular Datasets Examples

### IMDB (Sentiment Analysis)

```python
dataset = load_dataset("imdb")
# 50K movie reviews, binary sentiment
```

### GLUE (NLP Benchmark)

```python
dataset = load_dataset("glue", "mrpc")
# Microsoft Research Paraphrase Corpus
```

### SQuAD (Question Answering)

```python
dataset = load_dataset("squad")
# Stanford Question Answering Dataset
```

### ImageNet (Vision)

```python
dataset = load_dataset("imagenet-1k")
# Requires authentication
```

### Common Voice (Speech)

```python
dataset = load_dataset("mozilla-foundation/common_voice_11_0", "en")
```

## Working with Different Data Types

### Text Data

```python
dataset = load_dataset("ag_news")

# Tokenize for training
from transformers import AutoTokenizer
tokenizer = AutoTokenizer.from_pretrained("bert-base-uncased")

tokenized = dataset.map(
    lambda x: tokenizer(x["text"], truncation=True),
    batched=True
)
```

### Image Data

```python
from datasets import load_dataset

dataset = load_dataset("cifar10")

# Images are PIL images
image = dataset["train"][0]["img"]

# Process for model
from transformers import AutoImageProcessor
processor = AutoImageProcessor.from_pretrained("google/vit-base-patch16-224")

def transform(examples):
    examples["pixel_values"] = [
        processor(image, return_tensors="pt").pixel_values[0]
        for image in examples["img"]
    ]
    return examples

dataset = dataset.map(transform, batched=True)
```

### Audio Data

```python
dataset = load_dataset("superb", "ks")

# Resample audio
from datasets import Audio
dataset = dataset.cast_column("audio", Audio(sampling_rate=16000))
```

## Advanced Features

### Concatenate Datasets

```python
from datasets import concatenate_datasets

combined = concatenate_datasets([dataset1, dataset2])
```

### Interleave Datasets

```python
from datasets import interleave_datasets

# Mix datasets evenly
mixed = interleave_datasets([dataset1, dataset2])
```

### Class Balancing

```python
# Undersample majority class
from collections import Counter

labels = dataset["train"]["label"]
min_count = min(Counter(labels).values())

balanced = dataset["train"].shuffle(seed=42).filter(
    lambda x, idx: labels[:idx].count(x["label"]) < min_count,
    with_indices=True
)
```

## Performance Tips

### Use Batched Processing

```python
# Much faster than individual processing
dataset.map(function, batched=True, batch_size=1000)
```

### Use Multiprocessing

```python
# Parallel processing
dataset.map(function, batched=True, num_proc=4)
```

### Cache Results

```python
# Automatic caching (enabled by default)
# Rerunning same operations uses cache

# Disable caching
dataset.map(function, load_from_cache_file=False)
```

### Set Format for Framework

```python
#Set output format to PyTorch
dataset.set_format(type="torch", columns=["input_ids", "attention_mask", "label"])

# Set to TensorFlow
dataset.set_format(type="tensorflow", columns=["input_ids", "label"])

# Reset format
dataset.reset_format()
```

## Next Steps

1. [Load and process datasets](./loading-processing.md) in detail
2. [Create custom datasets](./custom-datasets.md)
3. [Explore dataset catalog](https://huggingface.co/datasets)
4. [Use with Transformers](../03-Transformers/fine-tuning.md)

---

## Quick Reference

**Load dataset:**
```python
from datasets import load_dataset
dataset = load_dataset("dataset_name")
```

**Process data:**
```python
dataset = dataset.map(function, batched=True)
```

**Save/Load:**
```python
dataset.save_to_disk("path")
dataset = load_from_disk("path")
```

---

**Master datasets for efficient ML workflows!** 📊
