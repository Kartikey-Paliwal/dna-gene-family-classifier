# DNA Gene Family Classifier

Predicting a gene's family (e.g. kinase, ion channel, transcription factor) from its raw DNA sequence using k-mers and machine learning.

**Key results:** Logistic Regression reaches 87% accuracy (30% baseline); 81.5% on dog sequences when trained on human; removing duplicate sequences lowered accuracy from 90.7% to 87.0% in my split.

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
3. **k-mers:** split each sequence into overlapping k-letter "words" (k = 6 for most experiments, e.g. ATGCCC), like words in a sentence.
4. **Vectorize:** count k-mers per sequence (CountVectorizer), giving a 3,606 x 4,466 feature matrix for k = 6. This also fixes the variable-length problem.
5. **Train and evaluate** on a stratified 80/20 split, compared against a majority-class baseline.

## Results (human data, test set)

| Model | Accuracy | Macro F1 |
|---|---|---|
| Baseline (always predict biggest family) | 0.305 | - |
| Naive Bayes | 0.578 | 0.576 |
| Random Forest | 0.821 | 0.832 |
| **Logistic Regression** | **0.870** | **0.865** |

- Logistic Regression learns a weight per k-mer and beats simple counting (Naive Bayes) by about 29 points.
- The confusion matrix below is from Naive Bayes. Its biggest confusion was **tyrosine kinase vs tyrosine phosphatase** (~25% each way). Both act on the same amino acid (tyrosine) and are signalling proteins, so the confusion may reflect shared biology.

![Confusion matrix](confusion%20matrix%20chart%20.png)

### Effect of k
Logistic Regression, same split, only k changed:

| k | Features | Accuracy |
|---|---|---|
| 3 | 84 | 0.558 |
| 4 | 336 | 0.688 |
| 5 | 1,245 | 0.809 |
| 6 | 4,466 | 0.870 |
| 8 | 65,444 | 0.918 |

![Accuracy vs k](accuracy_vs_k.png)

Accuracy kept rising up to k = 8. I used k = 6 for the later experiments as a practical balance (4,466 vs 65,444 features), so k = 8 was not tested in the cross-species and leakage experiments. I did not test k above 8.

### Cross-species test (train on human, test on chimp and dog)
Logistic Regression (k = 6) trained on cleaned human data, tested on cleaned chimp and dog using the human k-mer vocabulary.

| Test species | Accuracy | Macro F1 |
|---|---|---|
| Chimp | 0.992 | 0.993 |
| Dog | 0.815 | 0.799 |

Accuracy falls with evolutionary distance. Chimp genes are near-copies of human genes, so 0.992 is a sanity check, not proof of generalisation. Dog (0.815) is the more meaningful test.

### What the model learned
The Logistic Regression weights give the top k-mers per family, for example `tttctg` / `ctttct` (tyrosine phosphatase, overlapping) and GC-rich `ccccgg`, `ctcccc` (transcription factor). These are predictive patterns, not confirmed motifs: several may reflect GC-content, repeat or start-codon (`atgccc` in synthetase) effects (not tested), and confirming a motif would need motif databases or experiments.

## Why the accuracy is honest
Many tutorials on this dataset report much higher accuracy, probably because duplicate sequences end up in both train and test sets (data leakage). I removed duplicates before splitting. Measured on my data with the same model and split rule: **0.907 with duplicates vs 0.870 without**, so duplicates inflated accuracy by about 3.7 points in my split.

## Limitations
- Single train/test split; differences of 1-2 points are not reliable (no cross-validation yet).
- Only exact duplicates were removed. Near-identical sequences (e.g. gene variants) may still leak between train and test.
- Classes are imbalanced (transcription factor about 5x larger than ion channel).
- Longer sequences have larger k-mer counts, so the model may partly use length.
- Cross-species test uses k = 6; chimp results are inflated by near-identical sequences.
- Dataset has 7 coarse families; this is not a general-purpose function predictor.

## Future work
- Normalize counts (TF-IDF) and use cross-validation.
- Similarity-based train/test split to avoid near-duplicate leakage.
- Rerun the cross-species test with k = 8.
- Protein language model embeddings (e.g. ESM-2).
- Streamlit app: paste a sequence, get a predicted family.

## Tech
Python, pandas, scikit-learn, matplotlib, kagglehub, Google Colab.

## Repo structure
- `01_exploration.ipynb`: full analysis
- `accuracy_vs_k.png`, `confusion_matrix.png`: charts
- `NOTES.md`: daily learning log

## How to run
Open the notebook in Colab, then Runtime > Run all. Data downloads automatically.
