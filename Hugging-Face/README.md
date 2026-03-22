# 🤗 Hugging Face Documentation

## Overview

Hugging Face is the leading platform for machine learning, providing tools, models, and infrastructure for building, training, and deploying ML applications. Often called the "GitHub of Machine Learning," it hosts the largest collection of open-source AI models and datasets.

## 📚 Documentation Structure

### 1. **Getting Started**
- [Introduction to Hugging Face](./01-Getting-Started/introduction.md)
- [Platform Overview](./01-Getting-Started/platform-overview.md)
- [Account Setup and Configuration](./01-Getting-Started/account-setup.md)

### 2. **Hugging Face Hub**
- [Hub Overview](./02-Hub/hub-overview.md)
- [Models Repository](./02-Hub/models-repository.md)
- [Datasets Repository](./02-Hub/datasets-repository.md)
- [Spaces (App Hosting)](./02-Hub/spaces.md)

### 3. **Transformers Library**
- [Introduction to Transformers](./03-Transformers/introduction.md)
- [Pipeline API](./03-Transformers/pipelines.md)
- [Model Classes](./03-Transformers/model-classes.md)
- [Fine-tuning Models](./03-Transformers/fine-tuning.md)
- [Practical Examples](./03-Transformers/examples.md)

### 4. **Datasets Library**
- [Working with Datasets](./04-Datasets/working-with-datasets.md)
- [Loading and Processing Data](./04-Datasets/loading-processing.md)
- [Creating Custom Datasets](./04-Datasets/custom-datasets.md)

### 5. **BharatAI & Indic Language Models**
- [BharatAI Overview](./05-BharatAI-Indic/bharatai-overview.md)
- [Indic Language Models](./05-BharatAI-Indic/indic-models.md)
- [Multilingual Support](./05-BharatAI-Indic/multilingual-support.md)
- [Use Cases for Indian Languages](./05-BharatAI-Indic/use-cases.md)

### 6. **Small Language Models (SLMs)**
- [Introduction to SLMs](./06-Small-Language-Models/introduction.md)
- [Popular SLMs](./06-Small-Language-Models/popular-slms.md)
- [Use Cases and Applications](./06-Small-Language-Models/use-cases.md)
- [Deployment Strategies](./06-Small-Language-Models/deployment.md)

### 7. **Inference & Deployment**
- [Inference API](./07-Inference-Deployment/inference-api.md)
- [Optimum Library (Optimization)](./07-Inference-Deployment/optimum.md)
- [Local Deployment](./07-Inference-Deployment/local-deployment.md)
- [Production Deployment](./07-Inference-Deployment/production.md)

### 8. **Advanced Topics**
- [AutoTrain (No-code Training)](./08-Advanced/autotrain.md)
- [Accelerate Library](./08-Advanced/accelerate.md)
- [PEFT (Parameter-Efficient Fine-Tuning)](./08-Advanced/peft.md)
- [Gradio Integration](./08-Advanced/gradio.md)

### 9. **Practical Guides**
- [Building a Chatbot](./09-Practical-Guides/chatbot.md)
- [Text Classification](./09-Practical-Guides/text-classification.md)
- [Image Generation](./09-Practical-Guides/image-generation.md)
- [Speech Recognition](./09-Practical-Guides/speech-recognition.md)

## Quick Start

```python
# Install Transformers
pip install transformers

# Basic usage example
from transformers import pipeline

# Create a sentiment analysis pipeline
classifier = pipeline("sentiment-analysis")
result = classifier("Hugging Face is amazing!")
print(result)
```

## Key Resources

- **Official Website:** https://huggingface.co
- **Documentation:** https://huggingface.co/docs
- **Hub:** https://huggingface.co/models
- **Community Forum:** https://discuss.huggingface.co
- **GitHub:** https://github.com/huggingface

## Popular Models

- **LLMs:** Llama, Mistral, Gemma, Phi, GPT-2, BLOOM
- **Vision:** CLIP, ViT, DINO, SAM
- **Speech:** Whisper, Wav2Vec2
- **Multimodal:** CLIP, LLaVA, BLIP

---
Last Updated: February 2026
