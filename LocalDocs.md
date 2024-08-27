To get started with LocalDocs, you should first have a look at the [documentation](https://docs.gpt4all.io/gpt4all_desktop/localdocs.html).

So you want to make sure each file type you need the LLM to read is listed here.  
![Screenshot 2024-07-28 075448](https://github.com/user-attachments/assets/78d56c36-e680-4bd9-ab07-ee808a47bb2c)  
The list is comma separated you should add each extension in that format. (no,comma,at,the,end)  
  
Make sure you use CUDA here if you can (default is CPU, slower 😦)   
![Screenshot 2024-07-28 075458](https://github.com/user-attachments/assets/05d484c1-d06b-4fc5-8dd5-6924dd17692c)  
  
Advanced: I like having many snippets. I set them individually lower in size. (Be careful here)  
 - With more characters per snippet you will give the LLM more relevant information with each snippet. (This line has 134 characters.)  
 - With more snippets you will be capable of retrieving more areas with relevant information. (This line is part of one snippet.)  
 - These three explanations contain 398 characters total and would be split into two snippets. (With the settings shown below.)
  
![Screenshot 2024-07-28 075505](https://github.com/user-attachments/assets/5eab9a7a-1385-4611-9c37-733b7bc12b75)  
  
The more snippets you use the longer a response will take.
 - 1 snippet took me 4 seconds.
 - 10 snippets took me 30 seconds.
 - 20 doubled that time to 60 seconds.
 - 40 more than doubled that time again to 129 seconds.  

Take care when deciding how much information you want it to retrieve.

This is what happens when your model is not configured to handle your LocalDocs settings.  
![Screenshot 2024-07-28 080442](https://github.com/user-attachments/assets/16528f80-076d-410c-ac97-ed64e27d0f4a)  

You filled all the context window the LLM had, so it lost stuff...(forced to drop old context)...and that's why its an "Advanced" setting.  
  
Using a stronger model with a high context is the best way to use LocalDocs to its full potential.  
- Llama 3.1 8b 128k supports up to 128k context. You can set it as high as your systems memory will hold.  
  - Setting the model context too high may crash. Set it lower and try again.
  
More Advanced: For you who are curious what is in your DB.  
[Portable sqlitebrowser](https://sqlitebrowser.org/dl/) is a good tool for any OS to help you see what is going on inside the db.  

![Screenshot 2024-07-28 075920](https://github.com/user-attachments/assets/76036584-5fbb-4093-b58b-98c8c52daad8)  
You can see all the good stuff you embedded.  
  
![Screenshot 2024-07-28 080035](https://github.com/user-attachments/assets/ae3d21a5-a464-4075-bdc3-e8222e74f380)  
As you can see above I am in "browse data" which shows the snippets.  