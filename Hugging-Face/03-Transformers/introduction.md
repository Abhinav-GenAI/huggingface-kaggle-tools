# Transformers Library - Introduction

## What is Transformers?

**Transformers** is Hugging Face's flagship open-source library providing thousands of pre-trained models for Natural Language Processing (NLP), Computer Vision (CV), Audio, and Multimodal tasks. It offers a unified API to work with models from PyTorch, TensorFlow, and JAX.

## Key Features

✅ **50,000+ pre-trained models**  
✅ **130+ architectures** (BERT, GPT, T5, ViT, Whisper, etc.)  
✅ **Unified API** across all models  
✅ **3 frameworks** (PyTorch, TensorFlow, JAX)  
✅ **Production-ready** with optimization tools  
✅ **Easy fine-tuning** for custom tasks  

## Installation

```bash
# Basic installation
pip install transformers

# With PyTorch
pip install transformers torch

# With TensorFlow
pip install transformers tensorflow

# With all extras
pip install transformers[torch,tf,sentencepiece,vision,audio]
```

## The Pipeline API (Easiest Way)

The `pipeline` function abstracts away complexity:

### Text Classification

```python
from transformers import pipeline

# Sentiment analysis
classifier = pipeline("sentiment-analysis")
result = classifier("I love Hugging Face!")
# [{'label': 'POSITIVE', 'score': 0.9998}]

# Use specific model
classifier = pipeline(
    "sentiment-analysis",
    model="distilbert-base-uncased-finetuned-sst-2-english"
)
```

### Text Generation

```python
generator = pipeline("text-generation", model="gpt2")
result = generator("Once upon a time", max_length=50)
print(result[0]['generated_text'])
```

### Named Entity Recognition (NER)

```python
ner = pipeline("ner", grouped_entities=True)
result = ner("My name is Clara and I live in Berkeley.")
# [{'entity_group': 'PER', 'word': 'Clara'}, 
#  {'entity_group': 'LOC', 'word': 'Berkeley'}]
```

### Question Answering

```python
qa = pipeline("question-answering")
result = qa(
    question="What is Hugging Face?",
    context="Hugging Face is a machine learning platform and community."
)
# {'answer': 'a machine learning platform', 'score': 0.98}
```

### Translation

```python
translator = pipeline("translation_en_to_fr")
result = translator("Hello, how are you?")
# [{'translation_text': 'Bonjour, comment allez-vous?'}]
```

### Summarization

```python
summarizer = pipeline("summarization")
text = """Long article text here..."""
summary = summarizer(text, max_length=130, min_length=30)
```

### Image Classification

```python
classifier = pipeline("image-classification")
result = classifier("path/to/image.jpg")
# [{'label': 'cat', 'score': 0.95}]
```

### Object Detection

```python
detector = pipeline("object-detection")
result = detector("image.jpg")
# [{'label': 'person', 'score': 0.99, 'box': {...}}]
```

### Speech Recognition

```python
transcriber = pipeline("automatic-speech-recognition")
result = transcriber("audio.wav")
# {'text': 'Hello world'}
```

## Available Tasks

### NLP Tasks
- `text-classification` - Sentiment, topic classification
- `token-classification` - NER, POS tagging
- `question-answering` - Extractive QA
- `text-generation` - Autoregressive generation
- `summarization` - Text summarization
- `translation` - Language translation
- `fill-mask` - Masked language modeling
- `zero-shot-classification` - Classify without training

### Vision Tasks
- `image-classification`
- `object-detection`
- `image-segmentation`
- `depth-estimation`
- `zero-shot-image-classification`

### Audio Tasks
- `automatic-speech-recognition`
- `audio-classification`
- `text-to-speech`

### Multimodal Tasks
- `visual-question-answering`
- `document-question-answering`
- `image-to-text`

## Model Classes (Advanced Usage)

For more control, use model and tokenizer classes directly:

### Basic Pattern

```python
from transformers import AutoTokenizer, AutoModel

# Load tokenizer and model
model_name = "bert-base-uncased"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModel.from_pretrained(model_name)

# Tokenize input
text = "Hello, Hugging Face!"
inputs = tokenizer(text, return_tensors="pt")

# Get model output
outputs = model(**inputs)
embeddings = outputs.last_hidden_state
```

### For Specific Tasks

```python
from transformers import AutoModelForSequenceClassification

# Classification model
model = AutoModelForSequenceClassification.from_pretrained(
    "distilbert-base-uncased-finetuned-sst-2-english"
)

# Forward pass
inputs = tokenizer("I love this!", return_tensors="pt")
outputs = model(**inputs)
logits = outputs.logits

# Get prediction
import torch
predicted_class = torch.argmax(logits, dim=-1)
```

### Auto Classes

Automatically select correct architecture:

- `AutoTokenizer` - Load any tokenizer
- `AutoModel` - Base model (embeddings)
- `AutoModelForSequenceClassification` - Text classification
- `AutoModelForCausalLM` - Text generation (GPT-style)
- `AutoModelForSeq2SeqLM` - Seq2seq (T5, BART)
- `AutoModelForQuestionAnswering` - QA models
- `AutoModelForImageClassification` - Vision models

## Popular Model Architectures

### Language Models

**BERT** (Bidirectional Encoder)
```python
model = AutoModel.from_pretrained("bert-base-uncased")
# Best for: Classification, NER, embeddings
```

**GPT-2** (Autoregressive)
```python
model = AutoModelForCausalLM.from_pretrained("gpt2")
# Best for: Text generation
```

**T5** (Seq2Seq)
```python
model = AutoModelForSeq2SeqLM.from_pretrained("t5-base")
# Best for: Translation, summarization, question answering
```

**RoBERTa** (Optimized BERT)
```python
model = AutoModel.from_pretrained("roberta-base")
# Best for: Better than BERT on most tasks
```

**DistilBERT** (Smaller BERT)
```python
model = AutoModel.from_pretrained("distilbert-base-uncased")
# Best for: Fast inference, 60% faster than BERT
```

### Vision Models

**ViT** (Vision Transformer)
```python
model = AutoModelForImageClassification.from_pretrained("google/vit-base-patch16-224")
```

**CLIP** (Multimodal)
```python
from transformers import CLIPProcessor, CLIPModel
model = CLIPModel.from_pretrained("openai/clip-vit-base-patch32")
```

### Audio Models

**Whisper** (Speech Recognition)
```python
from transformers import WhisperProcessor, WhisperForConditionalGeneration
model = WhisperForConditionalGeneration.from_pretrained("openai/whisper-base")
```

## Fine-Tuning Models

### Basic Fine-Tuning

```python
from transformers import Trainer, TrainingArguments

# Define training arguments
training_args = TrainingArguments(
    output_dir="./results",
    num_train_epochs=3,
    per_device_train_batch_size=16,
    per_device_eval_batch_size=64,
    learning_rate=2e-5,
    weight_decay=0.01,
)

# Create trainer
trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=train_dataset,
    eval_dataset=eval_dataset,
)

# Train!
trainer.train()
```

### With Custom Dataset

```python
from datasets import load_dataset

# Load dataset
dataset = load_dataset("imdb")

# Tokenize
def tokenize_function(examples):
    return tokenizer(examples["text"], padding="max_length", truncation=True)

tokenized_datasets = dataset.map(tokenize_function, batched=True)

# Train
trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=tokenized_datasets["train"],
    eval_dataset=tokenized_datasets["test"],
)

trainer.train()
```

## Model Configuration

```python
from transformers import AutoConfig

# Load config
config = AutoConfig.from_pretrained("bert-base-uncased")

# Custom config
config = AutoConfig.from_pretrained("bert-base-uncased", num_labels=3)

# Create model with config
model = AutoModelForSequenceClassification.from_config(config)
```

## Saving and Loading Models

```python
# Save model and tokenizer
model.save_pretrained("./my-model")
tokenizer.save_pretrained("./my-model")

# Load back
model = AutoModelForSequenceClassification.from_pretrained("./my-model")
tokenizer = AutoTokenizer.from_pretrained("./my-model")
```

## Inference Optimization

### GPU Acceleration

```python
import torch

# Move to GPU
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
model.to(device)

# Inference
inputs = tokenizer("text", return_tensors="pt").to(device)
outputs = model(**inputs)
```

### Batch Processing

```python
# Process multiple texts efficiently
texts = ["Text 1", "Text 2", "Text 3"]
inputs = tokenizer(texts, padding=True, truncation=True, return_tensors="pt")
outputs = model(**inputs)
```

### Using Pipelines with GPU

```python
classifier = pipeline("sentiment-analysis", device=0)  # GPU 0
```

## Next Steps

1. [Learn about Pipelines in detail](./pipelines.md)
2. [Understand Model Classes](./model-classes.md)
3. [Master Fine-tuning](./fine-tuning.md)
4. [Explore Practical Examples](./examples.md)

---

## Quick Reference

**Installation:**
```bash
pip install transformers torch
```

**Basic Pipeline:**
```python
from transformers import pipeline
pipe = pipeline("task-name")
result = pipe("input")
```

**Custom Model:**
```python
from transformers import AutoTokenizer, AutoModel
tokenizer = AutoTokenizer.from_pretrained("model-name")
model = AutoModel.from_pretrained("model-name")
```

**Resources:**
- Docs: https://huggingface.co/docs/transformers
- Models: https://huggingface.co/models
- Examples: https://github.com/huggingface/transformers/tree/main/examples

---

**Start building with Transformers!** 🤖
