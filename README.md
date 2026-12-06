# dna-gene-family-classifier

# DNA Gene Family Classifier

Predicting a gene's family (e.g. kinase, ion channel, transcription factor) from its raw DNA sequence using k-mers and machine learning.

## The problem
Biologists usually identify what a gene does with experiments or alignment tools like BLAST, which match a sequence against a database of known ones. This project asks: **can a model learn the sequence patterns that define each gene family and classify new sequences directly?**

## Biology in one minute
- Genes in the same family descend from a common ancestral gene (gene duplication).
- Parts of the sequence important for function are **conserved** (changes there are removed by natural selection), so family members share recurring short patterns.
- The model's job is to detect those patterns.

## Dataset
- Kaggle "DNA Sequence Dataset" (Nagesh Singh Chauhan): coding sequences from human, chimpanzee and dog.
- Each row = one DNA sequence + a label for one of 7 families:
  GPCR, tyrosine kinase, tyrosine phosphatase, synthetase, synthase, ion channel, transcription factor.
- Human: 4,380 sequences. Chimp and dog are used for the cross-species test.
- Data is not stored in this repo; it is downloaded with `kagglehub` in the notebook.

## Method
1. **Explore** class balance, sequence lengths (5 to 18,921 bases), duplicates.
2. **Clean** by removing 751 exact duplicates and fragments under 50 bases (4,380 to 3,606 sequences).
3. **k-mers:** split each sequence into overlapping 6-letter "words" (e.g. ATGCCC), like words in a sentence.
4. **Vectorize:** count k-mers per sequence (CountVectorizer), giving a 3,606 x ~4,100 feature matrix. This also fixes the variable-length problem.
5. **Train and evaluate** on a stratified 80/20 split, compared against a majority-class baseline.

## Results (human data, test set)

| Model | Accuracy | Macro F1 |
|---|---|---|
| Baseline (always predict biggest family) | 0.305 | - |
| Naive Bayes | 0.578 | 0.576 |
| Random Forest | 0.821 | 0.832 |
| **Logistic Regression** | **0.870** | **0.865** |

- Logistic Regression learns a weight per k-mer and beats simple counting (Naive Bayes) by about 29 points.
- With Naive Bayes, the biggest confusion was **tyrosine kinase vs tyrosine phosphatase** (~25% each way). Both act on the same amino acid (tyrosine) and are signalling proteins, so the confusion is biologically plausible.

### Effect of k
TODO: add accuracy vs k plot and one-line conclusion (Day 9).

### Cross-species test (train on human, test on chimp and dog)
TODO: add results table and interpretation (Day 10). Expectation: chimp (closer to human) scores higher than dog.

### What the model learned
TODO: top k-mers per family (Day 11).

## Why the accuracy is honest
Many tutorials on this dataset report ~98% because exact duplicates end up in both train and test sets (data leakage). I removed duplicates before splitting.
TODO: add a cleaned vs uncleaned comparison (Day 12).

## Limitations
- Single train/test split; differences of 1-2 points are not reliable (no cross-validation yet).
- Only exact duplicates were removed. Near-identical sequences (e.g. gene variants) may still leak between train and test.
- Classes are imbalanced (transcription factor about 5x larger than ion channel).
- Longer sequences have larger k-mer counts, so the model may partly use length.
- Dataset has 7 coarse families; this is not a general-purpose function predictor.

## Future work
- Normalize counts (TF-IDF) and use cross-validation.
- Similarity-based train/test split to avoid near-duplicate leakage.
- Protein language model embeddings (e.g. ESM-2).
- Streamlit app: paste a sequence, get a predicted family.

## Tech
Python, pandas, scikit-learn, matplotlib, kagglehub, Google Colab.

## Repo structure
- `01_exploration.ipynb`: full analysis
- `figures/`: charts
- `NOTES.md`: daily learning log

## How to run
Open the notebook in Colab, then Runtime > Run all. Data downloads automatically.
