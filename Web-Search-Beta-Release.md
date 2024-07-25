# Web Search BETA

<img src="https://github.com/user-attachments/assets/1cf8bab5-d4e5-4b8a-9cc2-dbad8cf19923" width="600" />

## Steps to setup

1) Install via the beta release located here: TBD
2) Sign up for a free Brave search AI API Key: https://brave.com/search/api/

<img src="https://github.com/user-attachments/assets/a450c2d9-0f82-48d0-90f8-b17ea97e2e8c" width="300" />

3) Once you have your account login and click on API Keys:

<img src="https://github.com/user-attachments/assets/9eb445d2-9bde-4920-9f0f-ce97156be2b9" width="300" />

4) Click on the `Add API key` button

<img src="https://github.com/user-attachments/assets/de245ca5-59ab-41ea-babe-b4071b9673f2" width="400" />

5) Make sure to create a 'Free AI' key

<img src="https://github.com/user-attachments/assets/1d981805-8bc9-481d-9d08-5681a909d3bf" width="300" />

6) Copy the newly created key

<img src="https://github.com/user-attachments/assets/1f283795-67e9-48f0-8e3b-23d0bb5c2999" width="300" />

7) Paste this key in the Tools Settings in GPT4All

<img src="https://github.com/user-attachments/assets/b378c0e8-c68e-4db6-9179-39abe7349f04" width="300" />

8) Download the Llama 3.1 8B Instruct model and edit the system prompt

<img src="https://github.com/user-attachments/assets/28b7a899-6487-4334-afdc-086bb9d9e3ef" width="300" />

```
<|start_header_id|>system<|end_header_id|>
Environment: ipython
Tools: brave_search

Cutting Knowledge Date: December 2023
Today Date: 25 Jul 2024

You are a helpful assistant.<|eot_id|>
