> [!WARNING]
> Here is a good example of a bad model. (somethings wrong)  
> We will now walk through configuration of a Downloaded model, this is required for it to (possibly) work.  
> Models found on Huggingface or anywhere else are "unsupported" you should follow this guide before asking for help.  

The first step is finding the model. You here we used the "Search" feature of GPT4All.  
![Screenshot 2024-07-28 130430](https://github.com/user-attachments/assets/0f0444fc-2f14-41df-acb0-6790d42b6931)  
(Don't download it yet!) The next step is get the information from the model card. (Don't download it yet!)  
You need to use the information from the Model Card, "More info can be found HERE." (Note: should be changed in the future.)  

Clicking that should bring you here...  
![image](https://github.com/user-attachments/assets/492ddbf4-be7c-4190-9f3f-7082e4f3b10c)

So here you need to find the information you need to configure the model. (This model may be bad, it may be outdated, it may be dangerous, it may be GREAT!)  
  
- You need to know the Prompt Template.  
- You need to know the maximum context (128k, or is it a bad copy?)  
- You need to know if there is a problem. See the community tab and look.  
  
![image](https://github.com/user-attachments/assets/612edd95-8c54-4980-bc62-051bb41d695f)  
Maybe this won't effect you. Though it's a good place to find out.  
  
So next let's find that template... Hopefully they were kind and included it. (Sometimes they are lazy and won't.)  
![image](https://github.com/user-attachments/assets/3d67eac1-77df-48cb-a41d-2bc76e5330d2)  
This could be a good helpful template. Hopefully this works. (They don't always know what they are talking about.)  
 - Even if they show you a template it may be wrong.  
 - Each model has its own tokens and its own syntax. 
    - They are trained for these and must use them to work.
    - The model uploader may not understand this either and can fail to provide a good model or a mismatching template.
> [!IMPORTANT]  
> These templates must be followed on a per model basis.  
> You can imagine them to be like magic spells.  
> Your magic won't work if you say the wrong word. It won't work if you say it at the wrong place or time.  

Next we need to use that with our format. (The format they provide is only an example.)  
We use %1 when talking about user response content.  
We use %2 for the assistant response content.  
  
That example prompt will look like this for you...   
System Prompt:
```
<|system|>
You are a helpful AI assistant.<|end|>
```
Chat Prompt Template:
```
<|user|>
%1<|end|>
<|assistant|>
%2<|end|>
```

You can see how the template will inject the stuff you type where the %1 goes.
You can stuff something fun in there if you want to... (Now the chat knows my name!)
```
<|user|>
3Simplex:%1<|end|>
<|assistant|>
%2<|end|>
```   
  
The system prompt will define the behavior of the model when you chat. You can say "Talk like a pirate, and be sure to keep your bird quite!"  
The prompt template will tell the model what is happening and when.  
These are special tokens <|user|> will say the user is about to talk. <|end|> will tell the llm we are done with that now continue on.  
%1 is our (variable) we use this to put all your chat into the call when we ask the model to read your message.  
%2 is our (variable) we use this to send all the reply to you from the llm.   
![image](https://github.com/user-attachments/assets/777c0ff0-33a1-4c63-8319-b00b7479efd6)

Now you need to set your settings below.  
Context is the Maximum context that you will use with the model.  
You need to keep it within two safe margins.   
One, your system can only use so much memory. Using more than you have will cause crashes.  
Two, your model is only capable of what it was trained for. Using more than that will give trash answers and gibberish.  
![image](https://github.com/user-attachments/assets/fe9de537-e020-4646-9460-af108a0ab507)  
So 128k Will translate to (1024 x 128 =131072) we are talking about computer terminology here. 1k = 1024 not 1000.  

The Defaults:  
The default settings are a good safe place to start. The default and provides good output for most models. You can't blow up on only 2k context and you can always increase it. To whatever the model supports.   
I will use Max Length: 4192 which is 4k of a response. I like allowing for a great response but want to stop the model at that point. (Maybe you want it longer? Try 8k "8192")  
  
The rest of these are special settings that need more training and experience to learn. They don't need to be changed most of the time with one exception.  
**GPU Layers**. This is one that you need to think about if you have a small GPU or a big model.  
![image](https://github.com/user-attachments/assets/06100be3-2c62-471d-8e16-262cd919d03d)  
This will be set to load all layers on the GPU. You may need to use less to get the model to work for you.  

These settings are model independent. They are only for the GPT4All environment. You can play with them all you like.  
![image](https://github.com/user-attachments/assets/d376468a-0f0d-4962-a947-ed90d6eab594)  


**You should now have a fully configured model I hope it works for you!**

More Advanced Topics:
  - The model is now configured but still doesn't work.
  - Explain how the tokens work in the templates.