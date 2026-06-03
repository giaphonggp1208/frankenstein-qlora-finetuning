# Frankenstein Fanfiction Generator with QLoRA

This project fine-tunes a generative language model on text snippets from Mary Shelley's *Frankenstein* using QLoRA. The goal is to adapt a base language model so it can generate Frankenstein-inspired text.

## Model

- Base model: Mistral 7B
- Fine-tuning method: QLoRA
- Quantization: 4-bit NF4
- LoRA rank: 32
- LoRA alpha: 64
- Optimizer: paged_adamw_8bit

## Dataset

The dataset contains text chunks from *Frankenstein*. The data was loaded with Pandas, explored through basic EDA, converted into Hugging Face Datasets, and tokenized before training.

## Evaluation

The model was evaluated using perplexity and informal text generation.

| Model | Perplexity |
|---|---:|
| Base model | 8.6877 |
| Fine-tuned model | 6.4901 |

The fine-tuned model reduced perplexity by approximately 25.3%, suggesting that QLoRA helped the model adapt better to the Frankenstein-style text.

## Project Files

- `FrankensteinQLoRAStarter.ipynb` - Notebook for setup, EDA, QLoRA training, generation, and evaluation.
- `frankenstein_chunks.csv` - Text chunks from Mary Shelley's *Frankenstein*.
- `requirements.txt` - Python dependencies used by the notebook.

## Notes

Although perplexity improved, some generated outputs still showed repetition or unnatural tokens. Future improvements could include better prompt design, cleaner data preprocessing, adjusted generation parameters, and further hyperparameter tuning.

Training checkpoints and model outputs are not included in this repository. They should be stored separately, such as in Google Drive during Colab runs or on Hugging Face Hub if the trained adapter needs to be shared.
