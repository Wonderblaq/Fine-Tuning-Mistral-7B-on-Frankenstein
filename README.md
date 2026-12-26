```markdown
# 📖 Fine-Tuning Mistral-7B on Frankenstein

Hey there! Welcome to this repository. This project is a hands-on experiment where we take Mary Shelley’s classic novel, **Frankenstein**, and use it to fine-tune a powerful LLM (**Mistral-7B-v0.1**). 

By leveraging Parameter-Efficient Fine-Tuning (**PEFT**) with **LoRA** (Low-Rank Adaptation) and **QLoRA** (4-bit quantization), we teach the model to capture the distinct, gothic, and dramatic tone of the original 1818 text—without needing a massive supercomputer to do it.

---

## 🛠️ The Pipeline: How It Works

Here is a quick walkthrough of what is happening under the hood in this notebook:

1. **Data Prep & Extraction**: We extract a pre-processed dataset containing logical text chunks of the novel (`frankenstein_chunks.csv`) from a zip archive.
2. **Exploratory Data Analysis (EDA)**: We inspect the data structure, look at chunk lengths (averaging around 162 words per chunk), and visualize the most common words in the text to understand its stylistic footprint.
3. **Tokenization**: We prepare the text chunks for the model using the Hugging Face `AutoTokenizer` mapped specifically to Mistral's requirements, keeping sequences padded and truncated efficiently.
4. **Quantization (QLoRA)**: Since loading a 7-billion parameter model is incredibly resource-heavy, we squeeze it down into **4-bit precision** using `BitsAndBytesConfig`. This keeps the memory footprint tiny while retaining the model's language capabilities.
5. **LoRA Fine-Tuning**: Instead of updating all billions of parameters (which would take forever and crash our runtime), we inject small, trainable parameter matrices (adapters) into the attention layers (`q_proj` and `v_proj`).
6. **Evaluation & Generation**: We evaluate our model on a held-out test split, calculate perplexity, and prompt our newly adapted model to generate some hauntingly beautiful prose!

---

## 🚀 How to Run This

### 1. Requirements & GPU Setup
To successfully run this notebook without pulling your hair out, make sure you are connected to a GPU runtime in Colab (T4, V100, or A100):
* Go to **Runtime** > **Change runtime type** > Select **T4 GPU** (or any available GPU).

### 2. Hugging Face Access
Mistral-7B-v0.1 is hosted on Hugging Face. While it is an open-weights model, you will need a free Hugging Face account and an Access Token to download it. 
* Grab a token from your [Hugging Face Settings](https://huggingface.co/settings/tokens).
* Add it securely to your Colab Secrets (the key icon on the left panel) with the name `HF_TOKEN`.

### 3. Step-by-Step Execution
Simply run the cells sequentially! The script will automatically handle extracting the dataset, quantizing the model, adapting it, and printing out your custom-generated Frankenstein stories.
```
