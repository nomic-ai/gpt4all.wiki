Sometimes things don't go as planned, and that's where we're here to help you troubleshoot any issues you may be experiencing with our chat interface. Below are some common problems users encounter and their solutions.

### GPT4All-Chat User Interface  
<details>
<summary>It is running but I can't find the chat window!</summary>  

- Windows: There are a few ways to find a "lost" application window.  
    - Shift + Right click the icon in the taskbar and choose Maximize.  
    - In the Task Manager find the running application and right click it, then choose one "Switch to, Bring to front, Maximize".  
</details>
<details>
<summary>It is crashing...</summary>
...when I load a model in the chat window!  

- Ensure you have not exceeded the available memory for your device.  
  - If you are using a GPU then lower the GPU Layers until the model works.   
  - If you have changed the context length it may be too large.  
- It's possible there's a bug or problem with your specific setup. Please check [issues](../issues), [discussions](../discussions) or talk to us on 

...when I'm embedding localdocs!
- Ensure you aren't overheating your PC. Keep an eye on that CPU temperature!
- Use CUDA if you have an Nvidia GPU this will run embeddings much faster and won't use the slow CPU.

[Discord](https://discord.gg/4M2QFmTt2k).
</details>
<details>
<summary>It is running but I get a network error.</summary>  
The screenshot below is from a fresh install while offline. The "Add Models" page uses an internet connection.  

![Screenshot 2024-08-20 163658](https://github.com/user-attachments/assets/355be299-a0cf-40e5-afb6-01ae770ca1e7)

- You are offline or there is a firewall blocking your internet connection.
  - Many third-party firewalls will block an "untrusted" program.
    - You will want a firewall rule set to "Allow" for this program to access the internet if you wish to use any network features.
  - Public firewalls may block access to this feature.
    - If you live in China you may find this affects you.

This software is installed on your computer and does not require internet to run, though you will need to retrieve the files somehow.  
[See this entry in the WIKI about "Sideloading" and configuring custom models.](https://github.com/nomic-ai/gpt4all/wiki/Configuring-Custom-Models)

</details>
<details>
<summary>Error Loading Models</summary>  

It is possible you are trying to load a model from HuggingFace whose weights are not compatible with the llama.cpp backend. 

Supported models as mentioned by llama.cpp:  
(Typically finetunes of the base models below are supported as well.)

-  LLaMA 🦙
-  LLaMA 2 🦙🦙
-  LLaMA 3 🦙🦙🦙
-  [Mistral 7B](https://huggingface.co/mistralai/Mistral-7B-v0.1)
-  [Mixtral MoE](https://huggingface.co/models?search=mistral-ai/Mixtral)
-  [DBRX](https://huggingface.co/databricks/dbrx-instruct)
-  [Falcon](https://huggingface.co/models?search=tiiuae/falcon)
-  [Chinese LLaMA / Alpaca](https://github.com/ymcui/Chinese-LLaMA-Alpaca) and [Chinese LLaMA-2 / Alpaca-2](https://github.com/ymcui/Chinese-LLaMA-Alpaca-2)
-  [Vigogne (French)](https://github.com/bofenghuang/vigogne)
-  [BERT](https://github.com/ggerganov/llama.cpp/pull/5423)
-  [Koala](https://bair.berkeley.edu/blog/2023/04/03/koala/)
-  [Baichuan 1 & 2](https://huggingface.co/models?search=baichuan-inc/Baichuan) + [derivations](https://huggingface.co/hiyouga/baichuan-7b-sft)
-  [Aquila 1 & 2](https://huggingface.co/models?search=BAAI/Aquila)
-  [Starcoder models](https://github.com/ggerganov/llama.cpp/pull/3187)
-  [Refact](https://huggingface.co/smallcloudai/Refact-1_6B-fim)
-  [MPT](https://github.com/ggerganov/llama.cpp/pull/3417)
-  [Bloom](https://github.com/ggerganov/llama.cpp/pull/3553)
-  [Yi models](https://huggingface.co/models?search=01-ai/Yi)
-  [StableLM models](https://huggingface.co/stabilityai)
-  [Deepseek models](https://huggingface.co/models?search=deepseek-ai/deepseek)
-  [Qwen models](https://huggingface.co/models?search=Qwen/Qwen)
-  [PLaMo-13B](https://github.com/ggerganov/llama.cpp/pull/3557)
-  [Phi models](https://huggingface.co/models?search=microsoft/phi)
-  [GPT-2](https://huggingface.co/gpt2)
-  [Orion 14B](https://github.com/ggerganov/llama.cpp/pull/5118)
-  [InternLM2](https://huggingface.co/models?search=internlm2)
-  [CodeShell](https://github.com/WisdomShell/codeshell)
-  [Gemma](https://ai.google.dev/gemma)
-  [Mamba](https://github.com/state-spaces/mamba)
-  [Grok-1](https://huggingface.co/keyfan/grok-1-hf)
-  [Xverse](https://huggingface.co/models?search=xverse)
-  [Command-R models](https://huggingface.co/models?search=CohereForAI/c4ai-command-r)
-  [SEA-LION](https://huggingface.co/models?search=sea-lion)
-  [GritLM-7B](https://huggingface.co/GritLM/GritLM-7B) + [GritLM-8x7B](https://huggingface.co/GritLM/GritLM-8x7B)
-  [OLMo](https://allenai.org/olmo)
-  [GPT-NeoX](https://github.com/EleutherAI/gpt-neox) + [Pythia](https://github.com/EleutherAI/pythia)
-  [ChatGLM3-6b](https://huggingface.co/THUDM/chatglm3-6b) + [ChatGLM4-9b](https://huggingface.co/THUDM/glm-4-9b)

If the problem persists, please share your experience on our [Discord](https://discord.com/channels/1076964370942267462/1090427154141020190).  
</details>

<details>
<summary>Bad Responses</summary>  

Use one of the [example chats](https://github.com/nomic-ai/gpt4all/tree/main/gpt4all-bindings/python/docs/gpt4all_desktop/chats.md) to double check that your system is implementing models correctly.  
</details>

<details>
<summary>Responses Incoherent</summary>  

If you are seeing something **not at all** resembling the [example chats](https://github.com/nomic-ai/gpt4all/tree/main/gpt4all-bindings/python/docs/gpt4all_desktop/chats.md) or if the responses you are seeing look nonsensical, ensure you have applied the prompt template supplied by the models creator.
</details>

<details>
<summary>Responses Incorrect</summary>  

LLMs can be unreliable. It's helpful to know what their training data was. They are less likely to be correct when asking about data they were not trained on unless you give the necessary information in the prompt as **context**.  

Giving LLMs additional context, like chatting using [LocalDocs](https://github.com/nomic-ai/gpt4all/tree/main/gpt4all-bindings/python/docs/gpt4all_desktop/localdocs.md), can help merge the language model's ability to understand text with the files that you trust to contain the information you need.  

Including information in a prompt is not a guarantee that it will be used correctly, but the more clear and concise your prompts, and the more relevant your prompts are to your files, the better.  
</details>

### LocalDocs Issues
<details>
<summary>The response is not quite what you asked for?</summary>  
Occasionally a model, particularly a smaller or overall weaker LLM, may not use the relevant text snippets from the files that were referenced via LocalDocs. If you are seeing this, it can help to use phrases like "in the docs" or "from the provided files" when prompting your model.  
