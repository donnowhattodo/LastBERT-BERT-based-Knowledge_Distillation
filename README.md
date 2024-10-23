# BERT Knowledge Distillation

This repository demonstrates knowledge distillation to create a smaller, efficient BERT model. By leveraging a pre-trained BERT model as the teacher, we distill its knowledge into a custom student BERT model. The goal is to achieve a lightweight model suitable for various NLP tasks without significantly compromising performance. The training is demonstrated using the Wikitext-2 & wikitext-4 dataset.
# LastBERT Model Configuration

| **Parameter**                    | **Value**      |
|-----------------------------------|----------------|
| **Model Architecture**            | BertForMaskedLM |
| **Attention Dropout Probability** | 0.1            |
| **Classifier Dropout**            | null           |
| **Gradient Checkpointing**        | false          |
| **Hidden Activation Function**    | gelu           |
| **Hidden Dropout Probability**    | 0.1            |
| **Hidden Layer Size**             | 384            |
| **Initializer Range**             | 0.02           |
| **Intermediate Layer Size**       | 3072           |
| **Layer Norm Epsilon (eps)**      | 1e-12          |
| **Max Position Embeddings**       | 512            |
| **Model Type**                    | bert           |
| **Attention Heads**               | 6              |
| **Number of Hidden Layers**       | 6              |
| **Pad Token ID**                  | 0              |
| **Position Embedding Type**       | absolute       |
| **Transformers Library Version**  | 4.42.4         |
| **Type Vocab Size**               | 2              |
| **Use Cache**                     | true           |
| **Vocabulary Size**               | 30,522         |
| **Total Parameters**              | **29 Million** |

# Key Results

## Performance on GLUE Benchmark Datasets

| Dataset | Epoch | Accuracy | Precision | Recall | F1 Score | Other Metric |
|---------|-------|----------|-----------|--------|----------|--------------|
| MRPC    | 2     | 0.7108   | 0.7307    | 0.9140 | 0.8121   | -            |
| SST-2   | 2     | 0.8211   | 0.8103    | 0.8468 | 0.8282   | -            |
| CoLA    | 10    | 0.6913   | 0.726463  | 0.9307 | 0.8175   | 0.133207 (Matthews Corr.) |
| QQP     | 3     | 0.8226   | 0.7315    | 0.8187 | 0.7727   | -            |
| MNLI    | 3     | 0.7059   | 0.7067    | 0.7059 | 0.7062   | -            |
| STS-B   | 6     | -        | -         | -      | -        | 0.3374 (Pearson), 0.3429 (Spearman) |



## Repository Structure

- **student_model_state1.pth**: Pre-trained student model weights stored in Google Drive, to be loaded and fine-tuned.
- **Training and Evaluation Script**: The main script for loading the dataset, tokenizing, defining the custom student BERT model, and performing training and evaluation.
- **Utilities**: Functions for tokenization, model creation, and metric computation.

## Features

1. **Custom Student BERT Model**: A smaller version of the BERT model with reduced hidden size, fewer attention heads, and fewer layers.
2. **Dataset Handling**: Utilizes the Wikitext-2 dataset, which is designed for language modeling tasks.
3. **Tokenization**: Employs `BertTokenizerFast` for efficient tokenization of the dataset.
4. **Training and Evaluation**: Uses the `Trainer` API from the Hugging Face Transformers library to handle training and evaluation.
5. **Visualization**: Plots training and evaluation loss curves to visualize the performance over epochs.

