# Tokenizer Comparison: WordPiece vs BPE

## Overview

A hands-on comparison of **WordPiece (BERT)** and **Byte-Pair Encoding (BPE, GPT-2)** tokenizers.  
This project demonstrates how different tokenizers handle **rare words, emojis, and non-English text**, and compares **token count, `[UNK]` occurrences, and estimated cost**.

---

## Features

- Processes **100 diverse prompts**.  
- Tokenizes with WordPiece and BPE.  
- Collects:
  - Total tokens  
  - `[UNK]` counts  
  - Estimated cost (`$0.02 / 100 tokens`)  
- Generates a **summary table** and **cumulative cost graph**.  
- **BPE is more efficient in the long run** because it produces fewer tokens for rare or unseen words and avoids `[UNK]`.

---

## Summary Table Example

| Tokenizer          | Tokens | [UNK] | Estimated Cost ($) |
|-------------------|--------|-------|------------------|
| WordPiece (BERT)  | 350    | 8     | 0.01             |
| BPE (GPT-2)       | 320    | 0     | 0.01             |

---

## Visualization

- **Cumulative cost vs number of prompts**  
- Shows efficiency of BPE over WordPiece at scale.

---

## How to Run

1. Open `tokenizer_comparison.ipynb` in Colab.  
2. Install dependencies:

```bash
!pip install transformers pandas matplotlib
