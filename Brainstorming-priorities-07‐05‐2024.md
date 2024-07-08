* Get rid of GPT-J and resolve this todo ```// TODO(cebtenzzre): replace this with llama_kv_cache_seq_shift for llamamodel (GPT-J needs this as-is)``` to ensure we have a better experience for handling context length of models
* Update to newest llama.cpp and ensure Gemma 2/3 are fully supported
* Allow for editing of prompt/responses (I think this depends upon resolving the context length code)
* Parsing of gguf files in GPT4All so we can give proper settings to downloaded models
* Get translations setup so users can contribute new translations
* Get regression tests setup so we can finally start to test our new work
* Add GPT4All to the huggingface hub menu for starting a new model in a single instance of desktop GPT4All
* Add support for Occam's Vulkan backend supporting all quants to GPT4All
