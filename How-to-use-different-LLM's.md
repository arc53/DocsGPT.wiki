Fortunately there are many providers for LLM's and some of them can even be ran locally

There are two models used in the app:
1. Embeddings
2. Text generation

By default we use OpenAI's models but if you want to change it or even run it locally, its very simple!

### Go to .env file or set environment variables:

`LLM_NAME=<your Text generation>`

`API_KEY=<api_key for Text generation>`

`EMBEDDINGS_NAME=<llm for embeddings>`

`EMBEDDINGS_KEY=<api_key for embeddings>`

`VITE_API_STREAMING=<true or false (true if using openai, false for all others)>`

You dont need to provide keys if you are happy with users providing theirs, so make sure you set LLM_NAME and EMBEDDINGS_NAME

Options:  
LLM_NAME (openai, manifest, huggingface, cohere)  
EMBEDDINGS_NAME (openai_text-embedding-ada-002, huggingface_sentence-transformers/all-mpnet-base-v2, huggingface_hkunlp/instructor-large, cohere_medium)

Thats it!

### Hosting everything locally
If you are working with important data and dont want anything to leave your premises.

Use [Manifest](https://github.com/HazyResearch/manifest) to host API locally:
Just run in a seperate shell.
You will need 80gb of extra space on your disk
```
python3 -m manifest.api.app \
    --model_type huggingface \
    --model_name_or_path bigscience/T0pp \
    --use_hf_parallelize
```

But I would recommend bloom model as it works much better, but be warned you will need a server with 240GB of GPU memory
```
python3 -m manifest.api.app \
    --model_type huggingface \
    --model_name_or_path bigscience/bloom \
    --use_bitsandbytes \
    --percent_max_gpu_mem_reduction 0.85
```
