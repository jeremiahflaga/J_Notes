---
v-1.0.0: 2026-12-05 | 
---

# CHAPTER 6: Augmenting a Prompt with Knowledge


## Augmenting with Knowledge


## Avoiding Context Window Limitations

But how do we determine the number of
tokens in our prompt?

- One way to do this for OpenAI models is to hop over to OpenAI’s Tokenizer
web page
- we can also count tokens programmatically - OpenAI has a Python library called tiktoken,5 whose primary use is to convert text into tokens for OpenAI models.


## Preparing the Data

data preparation - ensuring that our proprietary
data is in a format the chatbot can effectively use


## Implementing the Knowledge Chatbot

issue of **rate limiting**


## Running into PACKing Problems

I’m going to call this type of prompt a “PACK,”
which stands for **“prompt with all corpus knowledge”**

PACKing may lead to reduced accuracy in some LLM responses


