# BharatAI & Indic Language Models - Overview

## What is BharatAI?

**BharatAI** represents the ecosystem of AI models and initiatives designed for **Indian languages and contexts**. It addresses the unique linguistic needs of India's 1.4 billion people across 22 official languages.

## Key Organizations

### 1. AI4Bharat (IIT Madras)
- **IndicBERT**: Multilingual BERT for 12 Indic languages
- **IndicTrans**: Translation for Indian languages
- **Bhashini**: National Language Translation Mission
- Website: https://ai4bharat.org

### 2. Sarvam AI
- Indic LLMs with code-mixing support
- Speech recognition for regional languages

## Major Models on Hugging Face

### Large Language Models

**Airavata (AI4Bharat)**
```python
from transformers import AutoModelForCausalLM, AutoTokenizer

model = AutoModelForCausalLM.from_pretrained("ai4bharat/Airavata")
tokenizer = AutoTokenizer.from_pretrained("ai4bharat/Airavata")

text = "भारत की राजधानी क्या है?"
inputs = tokenizer(text, return_tensors="pt")
outputs = model.generate(**inputs)
```
- 7B parameters, 11 Indian languages

**OpenHathi (Sarvam AI)**
- Hindi-focused 7B parameter model

### BERT Models

**IndicBERT**
```python
model = AutoModel.from_pretrained("ai4bharat/indic-bert")
```
Supports: Hindi, Bengali, Telugu, Marathi, Tamil, Gujarati, Kannada, Malayalam, Punjabi, Oriya, Assamese, Urdu

**MuRIL (Google)**
- 17 Indian languages
- Code-mixed text support

### Translation Models

**IndicTrans2**
```python
from transformers import AutoModelForSeq2SeqLM

model = AutoModelForSeq2SeqLM.from_pretrained(
    "ai4bharat/indictrans2-en-indic-1B"
)
```
- English ↔ 22 Indian languages

### Speech Models

**IndicWav2Vec**
- ASR for 9 Indian languages

## Use Cases

1. **Government Services**: Document translation
2. **Customer Support**: Multilingual chatbots
3. **Education**: Content translation for students
4. **Healthcare**: Medical records in local languages
5. **Content Creation**: News, social media in regional languages

## Resources

- AI4Bharat: https://huggingface.co/ai4bharat
- Bhashini Portal: https://bhashini.gov.in
- Documentation: https://ai4bharat.org

---
Next: [Indic Models Details](./indic-models.md) | [Multilingual Support](./multilingual-support.md)
