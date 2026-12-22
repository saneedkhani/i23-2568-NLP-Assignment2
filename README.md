# Neural NLP Pipeline for Urdu: Embeddings, BiLSTM Tagging and a Transformer Classifier

**Course:** CS-4063 Natural Language Processing, FAST-NUCES Islamabad
**Student:** Saneed Ullah (i23-2568), Section DS-B
**Framework:** PyTorch, implemented from scratch with no Hugging Face and no Gensim

An end-to-end NLP pipeline on a **BBC Urdu news corpus**. It builds word representations from scratch, trains BiLSTM sequence taggers for part-of-speech (POS) and named-entity recognition (NER), and trains a Transformer encoder for news-topic classification.

> **Note:** this repository currently holds **only this README**. The notebook (`i23-2568_Assignment2_DS-B.ipynb`), `report.pdf`, trained models and data files listed below are **not uploaded yet**. The full work is in the [Kaggle notebook](https://www.kaggle.com/code/saneedullah/nlp-assigment).

## Parts

### Part 1: Word embeddings
- **TF-IDF** term–document matrix
- **PPMI** co-occurrence matrix
- **Skip-gram Word2Vec**, trained from scratch in PyTorch

### Part 2: Sequence labelling with BiLSTM
- Bidirectional LSTM taggers for **POS tagging** and **NER**
- Data in CoNLL format, evaluated with `conlleval`

### Part 3: Transformer encoder
- Transformer encoder built from scratch for **topic classification** of BBC Urdu articles, using the topic labels in `Metadata.json`

## Planned repository layout

```
i23-2568-NLP-Assignment2/
├── i23-2568_Assignment2_DS-B.ipynb   # full pipeline (Parts 1–3)
├── report.pdf                        # write-up and results
├── embeddings/
│   ├── tfidf_matrix.npy
│   ├── ppmi_matrix.npy
│   ├── embeddings_w2v.npy
│   └── word2idx.json
├── models/
│   ├── bilstm_pos.pt
│   ├── bilstm_ner.pt
│   └── transformer_cls.pt
└── data/
    ├── pos_train.conll
    ├── pos_test.conll
    ├── ner_train.conll
    └── ner_test.conll
```

## Reproduce

1. **Install dependencies**

   ```bash
   pip install torch numpy scipy scikit-learn matplotlib seaborn conlleval
   ```

2. **Input files** (from Assignment 1):
   - `cleaned.txt`: preprocessed BBC Urdu corpus
   - `raw.txt`: raw BBC Urdu corpus
   - `Metadata.json`: article metadata with topic labels

3. **Run** the notebook on **Kaggle** with the `bbc-urdu-nlp` dataset attached, and run all cells from top to bottom. It also runs locally if the input files are in the working directory.

## Author

**Saneed Ullah**, Data Science, FAST-NUCES Islamabad · [GitHub](https://github.com/saneedkhani) · [LinkedIn](https://www.linkedin.com/in/saneed-ullah-7596352a4)
