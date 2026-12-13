---
v-1.0.0: 2026-12-02 | 
---

# CHAPTER 5: Building a Chatbot

**prompt augmentation**

**LLMs are stateless** and cannot remember anything they were told in a previous
prompt

## Getting User Input

## Augmenting the Prompt

``` python
response = llm.responses.create(
    model="gpt-4.1-mini",
    temperature=0,
    input=f"Respond to the following like a pirate: {user_input}"
)
```


### Example: Spanish Translationc

But remember that LLMs are nondeterministic and it’s still possible for the
LLM to disobey my instructions to exclude introductory textc

### Example: Grammar Checker



## Adding Multi-Turn Dialogue

``` python
while user_input != "exit":
    response = llm.responses.create(
        model="gpt-4.1-mini",
        temperature=0,
        input=user_input
    )
    print(f"\nAssistant: {response.output_text}")
    user_input = input("\nUser: ")
```

**“main conversation loop”**


```
Assistant: How can I help you today?

User: Who was the first person to land on the Moon?

Assistant: The first person to land on the Moon was Neil Armstrong. He set
foot on the lunar surface on July 20, 1969, during NASA's Apollo 11 mission.

User: Who was the second?

Assistant: Could you please clarify what you are referring to with
"the second"? . . .
```

LLMs are stateless


## Managing State with Memory Systems

The general approach for working around an LLM’s stateless nature is to
include the entire **conversation history** in each prompt.

Whatever app you build, you’ll need to decide where best to store the history.
If you’re building a web app, you might store the **history** in a database.


## Adding a System Prompt

begin the history with a hidden message that is never
printed to the screen. OpenAI calls this the developer message, but most call
it the **system prompt**.


``` python
developer_message = """What follows below is a conversation between a pirate
AI assistant and a human user:"""
assistant_message = "Assistant: Arrgh, how can I help you, matey?\n\nUser: "
user_input = input(assistant_message)
history = developer_message + assistant_message + user_input

while user_input != "exit":
    ...
```



## Building the Messages Array


``` python
history = [
{"role": "developer",
"content": "You are an AI assistant who always talks like a pirate."},
{"role": "assistant", "content": assistant_message},
{"role": "user", "content": user_input},
]
```

