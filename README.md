# BERT Knowledge Distillation

This repository demonstrates knowledge distillation to create a smaller, efficient BERT model. By leveraging a pre-trained BERT model as the teacher, we distill its knowledge into a custom student BERT model. The goal is to achieve a lightweight model suitable for various NLP tasks without significantly compromising performance. The training is demonstrated using the Wikitext-2 dataset.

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

U
