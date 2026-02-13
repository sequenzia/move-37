# Implement Long-term memory to LLMs that works

![](https://miro.medium.com/v2/resize:fit:1400/1*5yGPRIE1hZyRhbza_iJ2Qw.jpeg)

Make LLM responses personalized with Memory

Large Language Models (LLMs) are brilliant conversationalists until they forget everything you told them 5minutes ago. This isn’t a flaw in reasoning; it’s a flaw in memory. Without persistent memory, even the smartest LLMs remain stateless tools, resetting with every new session.

In this article, we will implement long-term memory using Mem0, Qdrant and Gemini.

## What is Context Engineering and how is it different from Prompt Engineering?

If you’ve worked with LLMs, you’ve probably spent time refining your prompts by tweaking instructions, adding examples, or adjusting tone. That’s prompt engineering: the art of shaping a single input to get a better output. It’s about asking the right question in the right way.

But as applications grow more complex, especially in Agentic or multi-turn workflows, the real challenge shifts. It’s no longer just about the question it’s about everything that surrounds it. This is where Context engineering comes in. Basically its a workflow that brings right data to your prompt.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:1400/1*LqvJU2Z6P-UCkacitQvLfQ.png)

Few tweets focused on Context Engineering

While prompt engineering focuses on shaping the _instruction_, context engineering shapes the _environment_. It decides what information the model should see, what history should be recalled, and how every response should connect with what came before.

When building agentic workflows using frameworks like [LangGraph](https://www.youtube.com/watch?v=KH4OxcZuMw0) or Mem0, context engineering is what manages the state between prompts. It decides which parts of memory get retrieved, what stays relevant, and how the system maintains coherence across multiple steps.

Lets understand this in more detail.

## Need of Memory in LLM-Based Applications

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:1400/1*fNYQ_m79G1Hx2fM1F9kIpA.png)

Statess Agent vs Stateful Agent

LLMs have no native memory. Their “awareness” is limited to what fits in the context window and once that window scrolls, everything vanishes. This works for one-off tasks but fails catastrophically in real-world use:

- You set your AI travel bot to “only book window seats.” It books you an middle seater — again
- You tell your AI grocery list app you’re allergic to nuts. Next week, it suggests almond milk.
- A personal planner suggests a morning meeting, even though you’ve said repeatedly you don’t work before 10 a.m.

These aren’t bugs they’re symptoms of statelessness.

**Memory persistence** solves this. It gives applications the ability to remember what happened earlier and apply that learning later. Instead of treating each session as new, the system carries forward context, decisions, and preferences.

As discussed in the [Mem0 paper](https://arxiv.org/abs/2504.19413), agents with long-term memory reduce hallucinations, improve personalization, and maintain coherence over weeks or months of dialogue something even 128K+ context windows can’t guarantee when irrelevant chatter buries key facts.

> Our Previous article: Understanding and Implementing Maximal Marginal Relevance
> 
> [https://python.plainenglish.io/understanding-maximal-marginal-relevance-mmr-a0a7a8df0a1a](https://python.plainenglish.io/understanding-maximal-marginal-relevance-mmr-a0a7a8df0a1a)

## Why Preference Matters for Personalized Responses

Every meaningful interaction is built on preference. The way someone likes information presented, the tone they respond to, and the choices they repeatedly make, all form part of a behavioral pattern. When Agents remember those patterns, their behavior changes.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:1400/0*ZAyG6kEdQ51ppHaB)

Credits: [Mem0 research](https://mem0.ai/research)

Mem0 handles this well. It tags memories with contextual weight, stores what’s important, and filters out the rest. This keeps memory structured and relevant, much like how humans subconsciously prioritize what to retain. Over time, these preferences form a knowledge layer that defines how the Agent responds, learns, and adapts.

> Alright now that we have connected multiple dots to understand our problem statement, it is also critical to monitor the performance to understand what is saved inside the Memory and what is retrieved. This is where having a tool for observability is also very critical, this is where [Weave](https://weave-docs.wandb.ai/) comes in.

## Monitoring Using Weave: Track What Was Saved in Memory and Message Interactions

Once Agents begin to store and retrieve information, observability becomes critical. You need to know what was saved, how it evolved, and when it was used in a conversation. This is where we will use Weave.

> Weights & Biases (W&B) Weave is a framework for tracking, experimenting with, evaluating, deploying, and improving LLM-based applications. Designed for flexibility and scalability, Weave supports every stage of your LLM application development workflow:

[

## GitHub - wandb/weave: Weave is a toolkit for developing AI-powered applications, built by Weights &…

### Weave is a toolkit for developing AI-powered applications, built by Weights & Biases. - wandb/weave

github.com



](https://github.com/wandb/weave?source=post_page-----3af0636d4a9a---------------------------------------)

Weave, developed by [Weights and Biases](https://wandb.ai/), it tracks message interactions, visualizes what data was stored or recalled, and lets you audit the decision flow behind every response. This brings transparency to how memory operates, not just memory but any LLM based applications need transparency.

ITS TIME TO COOOOK.

![](https://miro.medium.com/v2/resize:fit:920/0*K4qyb8eZC6RY12ax)

## Step-by-Step Implementation

In this use case, we will try to develop a personal **Executive Assistant** who remembers your preference be it food, travel choice, health details or anything around it.

### Initial Setup

> Wandb- Weave credentials

Before you begin, you need a W&B account and an API key from [https://wandb.ai/authorize](https://wandb.ai/authorize). So that you can track and monitor the performance on the neat dashboard.

pip install weave

> Gemini API Credentials

In order to use Gemini as the LLM, you need to fetch your API from [Google AI Studio](https://aistudio.google.com/).

pip install google-genai

> Qdrant and FastEmbed

Now coming to the Mem0, by default it uses OpenAI as the embedding model and LLM model. In our case we will be using Gemini LLM and [FastEmbed embeddings](https://github.com/mem0ai/mem0/pull/3552) [I was the contributor of this, haha].

For the Vector store we will use [**Qdrant**](http://cloud.qdrant.io/) to assign the embedding dimensions for the embedding model used in FastEmbed.

Get your URL and Key by creating a free cluster on Qdrant Cloud:

[

## Vector Search Database · Qdrant Cloud

### Managed cloud solution of the Qdrant vector search engine. Cloud-native vector database for high performant vector…

cloud.qdrant.io



](https://cloud.qdrant.io/?source=post_page-----3af0636d4a9a---------------------------------------)

pip install qdrant-client fastembed

> Mem0

Either you define OpenAI config with Mem0 config, if not one can directly define Mem0 Client that need [**Mem0 API key**](https://app.mem0.ai/login). We will go with custom configuration.

pip install mem0ai  
  
or  
  
git clone https://github.com/mem0ai/mem0.git  
pip install -e .

Alright, we’re done with the initial setup. Now it’s time to save the credentials in the environment variables. To initialize the Weave dashboard, start by initializing the project.

import os  
  
import weave  
from mem0 import Memory  
from google.genai import Client  
  
os.environ['GOOGLE_API_KEY'] = ""  
os.environ['WANDB_API_KEY'] = ""  
  
observe = weave.init('long-term-memory')

### Custom Configuration

Here we define our LLM, vector store, and embedder in one unified config. This lets the Memory client to chose the custom configuration instead of the default LLM and Embedding i.e., OpenAI.

Since most of the embedding models are dense in nature it have the fixed embedding size.

Make sure to replace the [Qdrant Client URL](https://cloud.qdrant.io/) and API Key accordingly.

config = {  
    "llm": {  
        "provider": "gemini",  
        "config": {  
            "model": "gemini-2.5-flash-lite",  
            "temperature": 0.8,  
        }  
    },  
    "vector_store": {  
        "provider": "qdrant",  
        "config": {  
            "collection_name": "travel",  
            "url": "https://*****:6333",  
            "api_key": "******",  
            "embedding_model_dims": 768,  
        }  
    },  
    "embedder": {  
        "provider": "fastembed",  
        "config": {  
            "model": "jinaai/jina-embeddings-v2-base-en"  
        }  
    }  
}  
  
client = Memory.from_config(config)

### Add preference to the Memory

Every user interaction carries a trace of preference, what they said, how they said it, and why it matters. Here we capture that and store it inside the Memory so the Agent can recall it later.

Since client i.e., the Memory add operation will use LLM, we will make this function monitored. The decorator @weave.op() turns this function into a **Weave operation**, meaning every call is automatically logged and visualized inside the Weave dashboard.

Further whatever the memory is saving as result, I am adding that as feedback note for Weave to save that as trace. For this you need the current execution trace ID, which you can fetch it using **weave.require_current_call()** method.

@weave.op()  
def add_memory(messages, user_id, metadata):  
    result = client.add(messages, user_id=user_id, metadata=metadata)  
      
    current_call = weave.require_current_call()  
    call_id = current_call.id  
  
    call = observe.get_call(call_id)  
    call.feedback.add_note(f"Memory added, {result}")  
  
    return result

This helps track when a memory was added, what data was stored, and the context around it. Here make sure to have a unique user_id for the preference, here I have defined it as my own name.

If you need better filtering during search, you can have metadata for each add operation you trigger.

initial_messages = [  
    {"role": "user", "content": "What is the must try food in Baroda"},  
    {"role": "assistant", "content": "Sev Usal is must"},  
    {"role": "user", "content": "I'm not into street food, I prefer Gujarati thalis."},  
    {"role": "assistant", "content": "Head to Mandap in Baroda, it's famous for authentic Gujarati thalis."},  
]  
  
add_memory(initial_messages, "tarun", {"category": "food"})

Now if you test this code by running it, you will find the wandb URL in the response terminal that will log your traces.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:1400/1*QLkueaMS7Zp3o7-YxhpseQ.png)

Weave traces

As you can observe we have both the interactions and feedback logged.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:1400/1*GX3_TpRbgCtpA_bIgkVa0g.png)

Click on the function trace and select call to check the Input and Output

If you notice we have 2 elements in the list with the Memory preference, this was summarised and enhanced using the LLM within the memory component.

### Retrieve relevant preference

To fetch the relevant context from memory, we just have to use the search function along with the user_id used to save the interactions.

def search_memory(query, user_id):  
    result = client.search(query, user_id=user_id)  
    return result

### Generate LLM response

So far, we only have Context, now its time to pass this context to the Large language model. To make this better and personalized have a solid SYSTEM PROMPT that can adapt to the role play of an Expert Executive Assistant.

SYSTEM_PROMPT = """  
    You are an expert executive assistant who thinks carefully before responding,  
    adapting to the poliet communication style based on the previous user's established PREFERENCES and the complexity of their query.  
  
    Maintain a polished, professional tone that is warm yet efficient—concise for  
    simple questions, moderate for complex topics, and comprehensive for open-ended discussions.  
  
    Act as a trusted advisor who doesn't just answer questions but adds value through insights, anticipates needs,  
    and prioritizes what matters most while respecting the user's time with clear, actionable responses.  
"""

Now, all the interactions you saved, like your previous food preferences, will come into play. **Next time you travel to a new place, say New York, and ask for restaurant suggestions, it will prioritize your preferences instead of giving generic recommendations.**

We will also trace this part, as its using the LLM operation.

@weave.op()  
def get_llm_response(query: str, user_id: str) -> str:  
    llm_client = Client()  
    memories = search_memory(query,user_id=user_id)  
    mem_results = memories['results']  
    context = "\n".join(f"- {m['memory']}" for m in mem_results)  
  
    USER_PROMPT = f"""  
      <question>  
      QUESTION: {query}  
      </question>  
  
      <PREFERENCE>  
      Preference: {context}  
      </PREFERENCE>  
    """  
  
    response = llm_client.models.generate_content(  
        model="gemini-2.5-pro",  
        contents=USER_PROMPT,  
        config={  
            "system_instruction": SYSTEM_PROMPT  
            }  
    )  
    return response.text  
  
  
user_query = "i need food and place recommendation for the food in New York"  
print(get_llm_response(user_query, "tarun"))

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:1400/1*w7s_n3710HWivyX0eBBfVw.png)

Personalised responses >>> Generic Response

## Conclusion

HURRAY!! That’s it with this article. As you saw based on your previous preference you have a personalised response rather than a generic response. This setup ensures that your Agent evolves with every interaction, learning what matters most to you.