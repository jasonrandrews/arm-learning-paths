---
title: Prepare Llama models for ExecuTorch
weight: 5

### FIXED, DO NOT MODIFY
layout: learningpathall
---

## Download and export the Llama 3.2 1B model

Sign in to Hugging Face and request access to [Meta's Llama 3.2 1B Instruct model](https://huggingface.co/meta-llama/Llama-3.2-1B-Instruct). Review the terms on the model page. Once you have access, create a [Hugging Face read token](https://huggingface.co/settings/tokens) using the same account.

From your active ExecuTorch Python environment, install the Hugging Face CLI and enter your token when prompted:

```bash
python -m pip install "huggingface_hub>=0.34"
hf auth login
```

Download the original checkpoint, model parameters, and tokenizer:

```bash
hf download meta-llama/Llama-3.2-1B-Instruct \
    original/consolidated.00.pth original/params.json original/tokenizer.model \
    --local-dir "$HOME/.llama/checkpoints/Llama3.2-1B-Instruct"
```

Confirm that the three files are in the `original` subdirectory:

```bash
ls "$HOME/.llama/checkpoints/Llama3.2-1B-Instruct/original"
```

```output
consolidated.00.pth  params.json  tokenizer.model
```

{{% notice Working Directory %}}
The rest of the instructions should be executed from the ExecuTorch base directory.
{{% /notice %}}

Export model and generate `.pte` file. Run the Python command to export the model to your current directory.

```bash
python3 -m examples.models.llama.export_llama \
--checkpoint "$HOME/.llama/checkpoints/Llama3.2-1B-Instruct/original/consolidated.00.pth" \
--params "$HOME/.llama/checkpoints/Llama3.2-1B-Instruct/original/params.json" \
-kv --use_sdpa_with_kv_cache -X --xnnpack-extended-ops -qmode 8da4w \
--group_size 64 -d fp32 \
--metadata '{"get_bos_id":128000, "get_eos_ids":[128009, 128001, 128006, 128007]}' \
--embedding-quantize 4,32 \
--output_name="llama3_1B_kv_sdpa_xnn_qe_4_64_1024_embedding_4bit.pte" \
--max_seq_length 1024 \
--max_context_length 1024
```

Due to the larger vocabulary size of Llama 3, you should quantize the embeddings with `--embedding-quantize 4,32` to further reduce the model size.

