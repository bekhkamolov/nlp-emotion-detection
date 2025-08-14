# Multi-Label Emotion Detection

A comprehensive NLP project for detecting multiple emotions from text using both traditional machine learning and transformer-based approaches. This project was developed for **SemEval 2025 Shared Task 11: Multi-label Emotion Detection (Track A)**.

## 📊 Overview

This project tackles the challenging task of identifying multiple emotions that can co-occur in text. Unlike traditional single-label classification, our approach can detect combinations of five emotions: **anger**, **fear**, **joy**, **sadness**, and **surprise**.

### Key Features
- Multi-label emotion classification for 5 emotion categories
- Comparison between traditional ML and transformer-based approaches
- Comprehensive preprocessing pipeline
- Threshold tuning for improved performance
- Detailed error analysis and performance metrics

## 🎯 Project Motivation

Emotion detection in text is crucial for:
- **Mental health monitoring systems**
- **Sentiment-aware virtual assistants**
- **Emotionally intelligent chatbots**
- **Social media analytics platforms**
- **Human-computer interaction**

The multi-label nature reflects how emotions are naturally expressed and perceived in human language - often complex and overlapping.

## 📈 Dataset

**Official SemEval 2025 Training Dataset:**
- **2,768** English-language text samples
- **Average text length:** 15.5 tokens (median: 13 tokens)
- **Binary labels** for each of the 5 emotions

### Emotion Distribution
| Emotion | Count | Percentage |
|---------|-------|------------|
| Fear | 1,611 | 58.20% |
| Sadness | 878 | 31.70% |
| Surprise | 839 | 30.30% |
| Joy | 674 | 24.35% |
| Anger | 333 | 12.03% |

### Multi-Label Statistics
- **55.2%** of samples have 1 emotion label
- **38.5%** of samples have 2 emotion labels  
- **6.3%** of samples have 3+ emotion labels

## 🔧 Technical Approach

### Pipeline Overview
1. **Data Analysis & Preprocessing**
2. **Traditional ML Implementation** (Baseline)
3. **Transformer-based Models**
4. **Threshold Tuning**
5. **Evaluation & Error Analysis**

### Text Preprocessing
- Lowercasing and punctuation removal
- Tokenization using NLTK
- Stopword filtering
- Stemming via PorterStemmer

## 🤖 Models Implemented

### Traditional Machine Learning (Baseline)
- **Multinomial Naive Bayes (MNB)**
- **Logistic Regression** with OneVsRestClassifier

**Vectorization Methods:**
- CountVectorizer (bag-of-words)
- TF-IDF Vectorizer with sublinear scaling

### Transformer-Based Models
- **BERT**
- **RoBERTa** (Best performing)
- **DistilBERT** 
- **Twitter-RoBERTa**

**Training Configuration:**
- Batch size: 16
- Epochs: 4-6
- Learning rate: 2e-5
- Loss: BCEWithLogitsLoss with optional class weighting

## 📊 Results

### Best Model Performance: RoBERTa-base
| Metric | Score |
|--------|-------|
| F1 (micro) | 0.74 |
| F1 (macro) | 0.70 |
| Exact Match | 0.45 |
| Hamming Loss | 0.16 |

### Model Comparison
- **Transformers vs Traditional ML:** ~0.15 improvement in micro-F1
- **Traditional ML plateau:** F1 macro ≈ 0.52, Exact Match ≈ 0.23

## 🔍 Error Analysis

### Key Challenges Identified:
1. **Class Imbalance:** Fear (58%) vs Anger (12%) distribution
2. **Sarcasm Detection:** Model predicts joy instead of anger/sadness
3. **Multi-emotion Collapse:** Complex emotions often reduced to single labels
4. **Out-of-Vocabulary:** Slang and informal text tokenized poorly

### Lowest Performing Class:
- **Anger:** Precision 0.49, Recall 0.58




## 🎯 Future Improvements

Based on our analysis, promising directions include:
- **Targeted data augmentation** for rare classes
- **Per-label threshold tuning** optimization
- **Multi-task learning** heads
- **Better handling of sarcasm and irony**
- **Improved tokenization** for slang/informal text

## 👥 Contributors

- **Behzod Kamolov**
- **Hikmat Samadov** 
- **Yelizaveta Utenko**
- **Muhammad Nasir Sabir**

## 📚 References

- **HuggingFace Transformers:** Wolf, T., et al. (2020)
- **RoBERTa:** Liu, Y., et al. (2019) 
- **Twitter-RoBERTa:** Barbieri, F., et al. (2020)


---

**Note:** This project was developed as part of SemEval 2025 Shared Task 11. The complete technical report and detailed analysis are available in the repository.