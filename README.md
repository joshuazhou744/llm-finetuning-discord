## Purpose

Finetune an LLM to predict the next message in a conversation. Trained on discord chat messages.

## Setup
- Use [Discord Chat Exporter](https://github.com/Tyrrrz/DiscordChatExporter) to get a csv file of the chat you wish to fine tune.
- Put that csv file in `data/base_csvs/`

## Data Cleaning
- First run `clean.ipynb` to clean the data
- Then run `context.ipynb` to create a csv of **all** chat messages.
- Lastly run `personas.ipynb` to create a csv of messages from **each user**.

## Fine tuning
- First we train the model on a Gen-Z slang dataset from HuggingFace (`MLBtrio/genz-slang-dataset`)
- Then we train on the `context.csv` file to create a "base" QLoRA for general chat dynamics and mannerisms
- During this time the special tokens are also added to the tokenizer so the LLM knows to distinguish between people and messages
- Finally each `persona.csv` is trained on to create separate QLoRA for individual mannerisms, these are stacked on at runtime depending on who the LLM is inferencing as

## Inference
- Currently the `inference.ipynb` only infers using the context dataset, no persona tuning. WIP