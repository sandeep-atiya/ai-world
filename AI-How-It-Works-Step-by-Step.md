# How AI Works – Step by Step

> **Companion to [AI-Universe-Complete-Guide.md](AI-Universe-Complete-Guide.md).**
> The first guide tells you *what exists*. This one shows you *how it works*: the tokenizer, how a model produces an answer, why AI behaves strangely sometimes, and the basics of APIs.

Read it in order. Each step builds on the one before.

| Part | Steps |
|---|---|
| **A. Inside the model** | 1. The journey of one message · 2. Tokenizer · 3. Embeddings · 4. Attention · 5. Choosing the next word · 6. Training |
| **B. How AI behaves** | 7. Memory and context · 8. Common behaviors · 9. How to ask well |
| **C. API basics** | 10. What is an API · 11. First API call · 12. Chat, streaming and errors · 13. Tools, JSON output, RAG |
| **D. Practice** | 14. Exercises · 15. Self-test |

---

# PART A – INSIDE THE MODEL

## Step 1. The journey of one message

You type: **"What is the capital of France?"**

```
Your text
   │
   ▼
[1] TOKENIZER      cuts the text into small pieces (tokens)
   │
   ▼
[2] TOKEN IDs      each piece becomes a number
   │
   ▼
[3] EMBEDDINGS     each number becomes a list of numbers that carries meaning
   │
   ▼
[4] TRANSFORMER    uses "attention" to work out how the words relate
   │
   ▼
[5] PROBABILITIES  scores every possible next token
   │
   ▼
[6] SAMPLING       picks one token ("The")
   │
   └──► adds it to the text and repeats: "The" → "capital" → "is" → "Paris" → "." → STOP
```

**The key idea:** a language model writes **one token at a time**. It predicts the next piece, adds it, and predicts again.

---

## Step 2. Tokenizer

### What it is

Computers work with numbers, not words. A **tokenizer** cuts text into pieces called **tokens** and gives each piece a number.

### Example

*(The splits and numbers below are only illustrations. Every model family has its own tokenizer.)*

```
Text:    "I love programming!"
Tokens:  ["I", " love", " program", "ming", "!"]
IDs:     [ 40,   3021,     2068,     2229,   0 ]
```

Notice:
- A common word is usually **one** token.
- A long or rare word is **split** into parts.
- Spaces and punctuation count too.

### Rules of thumb (English)

| Amount | Roughly |
|---|---|
| 1 token | about 4 characters, or ¾ of a word |
| 100 tokens | about 75 words |
| 1 page | about 500–700 tokens |

Hindi, Urdu and many other languages often use **more tokens** for the same meaning, so they can cost more.

### Why you should care

1. **You pay per token** when you use an API.
2. **Limits are in tokens**, not words.
3. **It explains odd mistakes.** Ask "how many r's are in *strawberry*?" and a model may get it wrong, because it sees chunks like `str` + `awberry`, not single letters.

### Tokenizer vs token vs Transformer

| Word | Meaning |
|---|---|
| **Tokenizer** | The tool that cuts text |
| **Token** | One piece |
| **Transformer** | The neural network that processes the pieces |

### Try it yourself (free, runs on your computer)

```python
# pip install transformers
from transformers import AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained("gpt2")   # a small, old, free tokenizer
text = "I love programming!"

print(tokenizer.tokenize(text))   # the pieces
print(tokenizer.encode(text))     # the numbers
```

---

## Step 3. Embeddings

A token ID is just a label. To capture **meaning**, each token becomes a long list of numbers called an **embedding** (or **vector**).

Imagine only 3 numbers (real ones have hundreds or thousands):

| Word | Vector |
|---|---|
| cat | `[0.90, 0.80, 0.10]` |
| dog | `[0.85, 0.82, 0.12]` |
| car | `[0.10, 0.05, 0.95]` |

`cat` and `dog` have similar numbers, so they are close in meaning. `car` is far away.

This is the base of **semantic search**: a search for *"how do I get my money back?"* can find a document titled *"Refund policy"*, even with no shared words.

---

## Step 4. Transformer and attention

Words change meaning with context:

- "I sat on the river **bank**."
- "I deposited money in the **bank**."

**Attention** lets each token look at the other tokens and decide which ones matter. For "bank", the words *river* or *money* settle the meaning.

A **Transformer** is many layers of attention stacked on top of each other. Each layer refines the understanding a little more.

| Word | Meaning |
|---|---|
| **Parameters / weights** | The billions of numbers inside the model, learned during training |
| **Layers** | Stacked processing steps |
| **"70B model"** | 70 billion parameters |

---

## Step 5. Choosing the next token

For *"The sky is ___"* the model might score:

| Next token | Probability |
|---|---|
| blue | 70% |
| clear | 12% |
| dark | 8% |
| falling | 1% |
| ...everything else | 9% |

Then it **picks one**. Because there is some chance involved, **the same question can give different answers**.

### Settings that control the choice

| Setting | What it does |
|---|---|
| **Temperature** | Low (near 0) = safe and repetitive. High = varied and creative. |
| **Top-p** | Only pick from the most likely tokens that add up to p (for example 90%) |
| **Top-k** | Only pick from the k most likely tokens |
| **Max tokens** | The longest answer allowed |
| **Stop sequence** | Text that makes the model stop |

> **Note:** these ideas are worth knowing, but many newer models (including current Claude models) no longer let you change temperature, top-p or top-k. Their APIs return an error if you send other values. You steer them with clear instructions, and sometimes an **effort** setting (how hard the model works).

---

## Step 6. How a model learns

| Stage | What happens | Result |
|---|---|---|
| **1. Collect data** | Books, websites, code | Raw text |
| **2. Pretraining** | The model guesses the next token billions of times and corrects itself | A **base model** that continues text |
| **3. Fine-tuning** | It learns from examples of good answers | An **instruct model** that follows requests |
| **4. Human / preference feedback** | People or AI rate answers (RLHF, DPO) | More helpful and safer |
| **5. Testing** | Benchmarks and red teaming | Ready to release |

**Training** happens once and is very expensive. **Inference** is using the finished model, which is what happens when you chat.

**The model does not learn from your chat while you talk.** Its weights stay the same. (A company may use conversations for future training, depending on its settings and policy.)

---

# PART B – HOW AI BEHAVES

## Step 7. Memory and context

### Context window

The **context window** is everything the model can see right now:

```
┌─────────────────── CONTEXT WINDOW ───────────────────┐
│ System prompt (rules and role)                       │
│ Earlier messages in this chat                        │
│ Files and documents you attached                     │
│ Tool results                                         │
│ Your new question                                    │
│ The answer being written                             │
└──────────────────────────────────────────────────────┘
```

### The model itself has no memory

Over an API, every request starts from zero. The app **sends the whole conversation again** each time. That is why long chats get slower and cost more.

When ChatGPT or Claude "remembers" you across chats, the **app** saved some notes and put them back into the context. The model did not change.

| Type of memory | Where it lives |
|---|---|
| Model knowledge | In the weights (fixed at training time) |
| Short-term memory | In the context window |
| Long-term memory | In a file or database that the app reads back |

---

## Step 8. Common AI behaviors

| Behavior | What you see | Why it happens | What to do |
|---|---|---|---|
| **Hallucination** | Confident but false facts, fake links, invented functions | It predicts likely text; it does not look facts up | Ask for sources and check them; give it the document |
| **Knowledge cutoff** | Doesn't know recent events | Training data ends on a date | Use web search or paste the information |
| **Different answers** | Same question, new wording | Sampling has randomness | Say the exact format you want |
| **Letter counting errors** | Miscounts letters | It sees tokens, not letters | Ask it to run code |
| **Math slips** | Wrong big calculations | It predicts digits unless it has a calculator | Give it a code or calculator tool |
| **Agreeing too much** (sycophancy) | Says "you're right" when you are wrong | Training can reward pleasing answers | Ask neutrally: "What is wrong with this plan?" |
| **Prompt sensitivity** | Small wording changes shift the result | The prompt is all it has to go on | Be specific, give an example |
| **Losing details** | Misses things in very long chats | Too much in the context | Start a new chat with a short summary |
| **Refusal** | Declines a request | Safety rules | Explain the legitimate purpose |
| **Bias** | Unfair or one-sided answers | Learned from human data | Review important decisions yourself |
| **Prompt injection** | Obeys hidden text in a web page or file | It can confuse data with instructions | Limit permissions; require human approval |
| **Uneven skill** | Solves a hard problem, fails an easy one | Its abilities don't match human ones | Test it on your own tasks |

### Golden rule

**AI is a very capable assistant, not a source of truth.** The more it matters, the more you check.

### Reasoning (thinking) models

Some models work through a problem before answering. They are better at maths, code and planning, but **slower**, and the thinking tokens are **billed** too.

---

## Step 9. How to ask well (prompting)

A good prompt answers five questions:

| Part | Question | Example |
|---|---|---|
| **Context** | What is the situation? | "I'm new to programming and building my first website." |
| **Task** | What do you want? | "Explain what an API is." |
| **Audience** | Who is it for? | "For someone with no technical background." |
| **Format** | What shape? | "Five short bullet points and one example." |
| **Limits** | What to avoid? | "No jargon." |

**Weak:** `Tell me about APIs.`

**Strong:** `I'm new to programming. Explain what an API is using a restaurant comparison, then show one real example. Keep it under 150 words.`

Other useful habits:
- Show an **example** of the output you want.
- Explain **why** you want something.
- Ask the model to **ask you questions** if anything is unclear.
- Improve in rounds. The first answer is a draft.

---

# PART C – API BASICS

## Step 10. What is an API?

An **API** (Application Programming Interface) lets one program ask another program to do something.

### The restaurant comparison

| Restaurant | API |
|---|---|
| You | Your program (the **client**) |
| Menu | API documentation |
| Waiter | The API |
| Kitchen | The **server** (where the AI model runs) |
| Your order | **Request** |
| Your food | **Response** |
| Membership card | **API key** |
| Bill | Price per token |

### Chat app vs API

| Chat app (claude.ai, ChatGPT) | API |
|---|---|
| For people | For programs |
| You type in a window | Your code sends requests |
| Often free or monthly fee | Usually pay per token |
| A chat subscription | does **not** normally include API credit |

### Words you need

| Term | Meaning |
|---|---|
| **Endpoint** | The web address you call, such as `/v1/messages` |
| **HTTP method** | `GET` = fetch, `POST` = send, `PUT`/`PATCH` = update, `DELETE` = remove |
| **Headers** | Extra information, such as your key |
| **Body** | The data you send |
| **JSON** | The common data format |
| **SDK** | A library that makes API calls easier |

### JSON in 30 seconds

```json
{
  "name": "Sam",
  "age": 25,
  "skills": ["Python", "SQL"],
  "active": true
}
```

`{ }` is an object of `"key": value` pairs. `[ ]` is a list.

### API key safety

An API key is like a password that **spends your money**.

- Never write it inside your code.
- Never upload it to GitHub.
- Never share it in a chat or screenshot.
- Store it in an **environment variable**.
- If it leaks, delete it and make a new one.

### Status codes

| Code | Meaning | What to do |
|---|---|---|
| **200** | Success | Read the response |
| **400** | Your request is wrong | Check the fields |
| **401** | Bad or missing key | Check your sign-in or key |
| **403** | Not allowed | Check permissions |
| **404** | Not found | Check the address or model name |
| **429** | Too many requests (**rate limit**) | Wait and retry |
| **500+** | Server problem | Retry later |

---

## Step 11. Your first API call

These examples use the **Claude API**. Other providers (OpenAI, Google) follow the same pattern with different names. The Claude API is **paid**. To practise for free, try **Ollama** (runs models on your computer) or the free tier in **Google AI Studio**.

### Setup (Windows PowerShell)

1. Install **Python** from [python.org](https://www.python.org/downloads/). Tick **"Add python.exe to PATH"**.
2. Install the library:
   ```powershell
   pip install anthropic
   ```
3. Sign in. You need a **Claude Console** account (separate from claude.ai), with billing set up.
   - **Option 1:** run `ant auth login` (Anthropic's command-line tool) and sign in through the browser.
   - **Option 2:** create an API key in the Console and set it:
     ```powershell
     $env:ANTHROPIC_API_KEY = "paste-your-key-here"
     ```

> If you use **Claude Code** and it warns that its own `/login` is expiring or has ended, run `/login` first. Otherwise Claude Code can switch to the Console sign-in without asking, which sends your conversation to that Console organization and bills it.

### Python – save as `hello.py`

```python
import anthropic

client = anthropic.Anthropic()   # finds your sign-in or key automatically

response = client.beta.messages.create(
    model="claude-opus-5-5",          # which model
    max_tokens=16000,                 # longest answer allowed
    system="You are a friendly teacher. Use simple English.",
    messages=[
        {"role": "user", "content": "What is a tokenizer? Answer in 3 lines."}
    ],
    # Safety net: if the model declines, another model can answer instead
    betas=["server-side-fallback-2026-07-01"],
    fallbacks="default",
)

if response.stop_reason == "refusal":
    print("The model declined this request.")

for block in response.content:        # the answer comes as a list of blocks
    if block.type == "text":
        print(block.text)

print("Input tokens: ", response.usage.input_tokens)
print("Output tokens:", response.usage.output_tokens)
```

Run it:

```powershell
python hello.py
```

### The same call without Python (cURL, in Git Bash)

```bash
curl https://api.anthropic.com/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: server-side-fallback-2026-07-01" \
  -d '{
    "model": "claude-opus-5-5",
    "max_tokens": 16000,
    "fallbacks": "default",
    "messages": [{"role": "user", "content": "What is a tokenizer?"}]
  }'
```

### What comes back (shortened)

```json
{
  "role": "assistant",
  "content": [
    { "type": "text", "text": "A tokenizer cuts text into small pieces..." }
  ],
  "stop_reason": "end_turn",
  "usage": { "input_tokens": 30, "output_tokens": 55 }
}
```

### The three roles

| Role | Who is speaking |
|---|---|
| **system** | Your rules for the AI |
| **user** | The person asking |
| **assistant** | The AI's replies |

### Why did it stop? (`stop_reason`)

| Value | Meaning |
|---|---|
| `end_turn` | Finished normally |
| `max_tokens` | Cut off; raise the limit |
| `tool_use` | It wants you to run a tool |
| `refusal` | It declined |

### What does it cost?

Prices per **1 million tokens** (checked December 2026; they change):

| Model | Input | Output |
|---|---|---|
| Claude Opus 5.5 | $4.00 | $20.00 |
| Claude Sonnet 5.5 | $2.00 | $10.00 |
| Claude Haiku 5.5 (prompts up to 100K tokens) | $0.10 | $0.50 |

Example: 1,000 input + 500 output tokens on Opus 5.5 = $0.004 + $0.010 = **$0.014**.

While practising, you can change the model to `claude-haiku-5-5` to spend much less.

### Count tokens before sending

```python
count = client.messages.count_tokens(
    model="claude-opus-5-5",
    messages=[{"role": "user", "content": "I love programming!"}],
)
print(count.input_tokens)
```

---

## Step 12. Chat, streaming and errors

### A chat that "remembers"

You keep the list of messages and send all of it every time.

```python
import anthropic

client = anthropic.Anthropic()
history = []

while True:
    question = input("You: ")
    if question == "exit":
        break

    history.append({"role": "user", "content": question})

    response = client.beta.messages.create(
        model="claude-opus-5-5",
        max_tokens=16000,
        messages=history,                       # the whole conversation
        betas=["server-side-fallback-2026-07-01"],
        fallbacks="default",
    )

    if response.stop_reason == "refusal":
        print("The model declined this request.")
        history.pop()
        continue

    for block in response.content:
        if block.type == "text":
            print("AI:", block.text)

    history.append({"role": "assistant", "content": response.content})
```

### Streaming

Without streaming you wait for the whole answer. With streaming it appears piece by piece, like in a chat app.

```python
with client.beta.messages.stream(
    model="claude-opus-5-5",
    max_tokens=64000,
    messages=[{"role": "user", "content": "Tell me a short story."}],
    betas=["server-side-fallback-2026-07-01"],
    fallbacks="default",
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)

    if stream.get_final_message().stop_reason == "refusal":
        print("\nThe model declined this request.")
```

### Handling errors

```python
try:
    response = client.messages.create(
        model="claude-opus-5-5",
        max_tokens=16000,
        messages=[{"role": "user", "content": "Hello"}],
    )
except anthropic.AuthenticationError:
    print("Check your sign-in or API key.")
except anthropic.RateLimitError:
    print("Too many requests. Wait a little.")
except anthropic.APIStatusError as e:
    print("API error:", e.status_code, e.message)
except anthropic.APIConnectionError:
    print("Check your internet connection.")
```

The library already retries temporary failures a couple of times.

---

## Step 13. Tools, JSON output and RAG

### Tool calling (how AI "does things")

The model **cannot run your code**. It only **asks**. Your program runs the function and sends back the result.

```
1. You send:  question + list of available tools
2. AI says:   "Please run get_weather(city='Delhi')"
3. Your code: runs the function
4. You send:  the result
5. AI says:   "It is 22°C and sunny in Delhi."
```

```python
import anthropic

client = anthropic.Anthropic()

def get_weather(city):
    return f"22°C and sunny in {city}"       # pretend data

tools = [{
    "name": "get_weather",
    "description": "Get the current weather for a city.",
    "input_schema": {
        "type": "object",
        "properties": {"city": {"type": "string"}},
        "required": ["city"],
    },
}]

messages = [{"role": "user", "content": "What is the weather in Delhi?"}]

while True:
    response = client.beta.messages.create(
        model="claude-opus-5-5",
        max_tokens=16000,
        tools=tools,
        messages=messages,
        betas=["server-side-fallback-2026-07-01"],
        fallbacks="default",
    )
    if response.stop_reason != "tool_use":
        break

    messages.append({"role": "assistant", "content": response.content})

    results = []
    for block in response.content:
        if block.type == "tool_use" and block.name == "get_weather":
            results.append({
                "type": "tool_result",
                "tool_use_id": block.id,
                "content": get_weather(**block.input),
            })
    messages.append({"role": "user", "content": results})

for block in response.content:
    if block.type == "text":
        print(block.text)
```

An **AI agent** is basically this loop with more tools and more steps. **MCP** is a standard way to plug tools in.

### Structured (JSON) output

Programs need predictable data, not free text.

```python
import json
import anthropic

client = anthropic.Anthropic()

response = client.beta.messages.create(
    model="claude-opus-5-5",
    max_tokens=16000,
    messages=[{"role": "user", "content": "Extract: 'Ravi, 29, lives in Pune.'"}],
    output_config={"format": {
        "type": "json_schema",
        "schema": {
            "type": "object",
            "properties": {
                "name": {"type": "string"},
                "age": {"type": "integer"},
                "city": {"type": "string"},
            },
            "required": ["name", "age", "city"],
            "additionalProperties": False,
        },
    }},
    betas=["server-side-fallback-2026-07-01"],
    fallbacks="default",
)

if response.stop_reason == "end_turn":
    text = next(b.text for b in response.content if b.type == "text")
    print(json.loads(text))     # {'name': 'Ravi', 'age': 29, 'city': 'Pune'}
```

### Mini RAG: search by meaning (free, runs locally)

```python
# pip install sentence-transformers
from sentence_transformers import SentenceTransformer, util

model = SentenceTransformer("all-MiniLM-L6-v2")

documents = [
    "Refunds are given within 7 days of purchase.",
    "Our office is open Monday to Friday.",
    "Employees get 20 days of paid leave.",
]

question = "How do I get my money back?"

scores = util.cos_sim(model.encode(question), model.encode(documents))[0]
best = documents[int(scores.argmax())]
print(best)    # the refund sentence
```

That is the **retrieval** part of RAG. To finish it, send `best` plus the question to a language model and ask it to answer from that text.

---

# PART D – PRACTICE

## Step 14. Exercises (do them in order)

| # | Exercise | You learn |
|---|---|---|
| 1 | Ask any chatbot the same question 3 times and compare | Randomness |
| 2 | Ask about something that happened this week, with search off | Knowledge cutoff |
| 3 | Send a weak prompt, then a strong one (Step 9) | Prompting |
| 4 | Run the tokenizer code on English and Hindi text | Tokens |
| 5 | Run the mini RAG with your own sentences | Embeddings |
| 6 | Run `hello.py` | API basics |
| 7 | Change the system prompt and see the difference | Roles |
| 8 | Run the chat program | Memory |
| 9 | Add a second tool, such as `get_time` | Tool calling |

## Step 15. Self-test

Answer first, then check below.

1. What does a tokenizer do?
2. Why can AI miscount letters in a word?
3. What is an embedding?
4. Does the model learn from your chat while you talk?
5. How does a chatbot remember your earlier message?
6. What is a hallucination?
7. What does status code 429 mean?
8. Who runs the function in tool calling?
9. Where should you keep an API key?

<details>
<summary><b>Show answers</b></summary>

1. Cuts text into tokens and turns them into numbers.
2. It sees chunks (tokens), not single letters.
3. A list of numbers that represents meaning.
4. No. Its weights do not change during a chat.
5. The app sends the earlier messages again with each request.
6. A confident answer that is false or made up.
7. Too many requests (rate limit).
8. Your program. The model only asks.
9. In an environment variable or secret store, never in code.

</details>

---

## What to learn next

1. Do the exercises above.
2. Build one small project: **"Chat with your notes"** (mini RAG + one API call).
3. Then follow the roadmap in [Part 18 of the main guide](AI-Universe-Complete-Guide.md#18-learning-roadmap-and-projects).

**Free courses:** [Hugging Face Learn](https://huggingface.co/learn) · [DeepLearning.AI short courses](https://www.deeplearning.ai) · Andrej Karpathy and 3Blue1Brown on YouTube
**Claude API docs:** [docs.anthropic.com](https://docs.anthropic.com)
