# W6-D1: Download a Model in Google Colab

Loads the small instruction-tuned model `HuggingFaceTB/SmolLM2-135M-Instruct` with the Hugging Face `transformers` pipeline and asks it to greet a new student, showing what a base model can do before any fine-tuning. A second cell loads the model and tokenizer directly with `AutoModelForCausalLM` / `AutoTokenizer` and counts its parameters (about 135 million).

## Run it

Open `download_model.ipynb` in [Google Colab](https://colab.research.google.com/) and run the cells. The model downloads on first run (about a minute).
