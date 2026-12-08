# The AI Universe – A Complete Beginner's Guide

> **One file to understand the whole AI world:** what it is, how big it is, which names mean what, how to pronounce them, which companies, models, tools, libraries, frameworks, databases and platforms exist, what jobs exist, and where the community lives.
>
> Built from the three research notes in this folder and reorganized into groups, so you can read it top to bottom or jump to any section.

---

## How to use this guide

- **New to AI?** Read Parts 1 → 3 first. They give you the "map" so nothing later feels confusing.
- **Want names and words?** Part 2 (pronunciation) and Part 3 (dictionary) are your reference pages.
- **Want tools and tech?** Parts 4 → 12 go group by group: companies, models, libraries, frameworks, databases, deployment.
- **Want a career?** Part 15 lists AI jobs. Part 18 gives a learning roadmap.

> **Note:** AI changes every few months. Model *versions* (GPT‑5, Claude 4, Gemini 3, etc.) change quickly, so this guide talks about model **families** rather than exact versions. The categories and ideas stay the same for years.

---

## Table of Contents

**Part A – Understand the World**
1. [The Big Picture: What is AI?](#1-the-big-picture-what-is-ai)
2. [Pronunciation Guide: How to Say AI Names](#2-pronunciation-guide-how-to-say-ai-names)
3. [AI Dictionary: Abbreviations and Key Terms](#3-ai-dictionary-abbreviations-and-key-terms)

**Part B – The Players**

4. [AI Companies and Their Models](#4-ai-companies-and-their-models)
5. [Types of AI Models](#5-types-of-ai-models)
6. [AI Apps and Tools for Everyday Use](#6-ai-apps-and-tools-for-everyday-use)

**Part C – The Developer Tech Stack**

7. [Libraries (by category)](#7-libraries-by-category)
8. [Frameworks for LLM Apps and AI Agents](#8-frameworks-for-llm-apps-and-ai-agents)
9. [Databases in AI](#9-databases-in-ai)
10. [RAG: Retrieval-Augmented Generation](#10-rag-retrieval-augmented-generation)
11. [AI Agents and MCP](#11-ai-agents-and-mcp)
12. [Fine-tuning and Model Training](#12-fine-tuning-and-model-training)
13. [Deployment, Hosting and Infrastructure](#13-deployment-hosting-and-infrastructure)
14. [Evaluation, Monitoring and AI Security](#14-evaluation-monitoring-and-ai-security)

**Part D – People, Careers and Learning**

15. [AI Jobs and Career Roles](#15-ai-jobs-and-career-roles)
16. [Communities, Websites and People to Follow](#16-communities-websites-and-people-to-follow)
17. [How Everything Connects: A Real Architecture](#17-how-everything-connects-a-real-architecture)
18. [Learning Roadmap and Projects](#18-learning-roadmap-and-projects)
19. [One-Page Cheat Sheet](#19-one-page-cheat-sheet)

---

# PART A – UNDERSTAND THE WORLD

## 1. The Big Picture: What is AI?

### 1.1 The nesting dolls of AI

AI is not one thing. It's a family of fields, each one living inside a bigger one:

```
┌──────────────────────────────────────────────────────────────┐
│  ARTIFICIAL INTELLIGENCE (AI)                                │
│  Making machines do things that need human intelligence      │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  MACHINE LEARNING (ML)                                 │  │
│  │  Machines learn patterns from data                     │  │
│  │  ┌──────────────────────────────────────────────────┐  │  │
│  │  │  DEEP LEARNING (DL)                              │  │  │
│  │  │  Learning with many-layered neural networks      │  │  │
│  │  │  ┌────────────────────────────────────────────┐  │  │  │
│  │  │  │  GENERATIVE AI (GenAI)                     │  │  │  │
│  │  │  │  Creates new text, images, audio, video    │  │  │  │
│  │  │  │  ┌──────────────────────────────────────┐  │  │  │  │
│  │  │  │  │  LLMs (Large Language Models)        │  │  │  │  │
│  │  │  │  │  GPT, Claude, Gemini, Llama, Qwen    │  │  │  │  │
│  │  │  │  └──────────────────────────────────────┘  │  │  │  │
│  │  │  └────────────────────────────────────────────┘  │  │  │
│  │  └──────────────────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

| Term | Simple meaning | Everyday example |
|---|---|---|
| **AI** | Machines doing "smart" tasks | Chess computer, ChatGPT |
| **ML** | Learning from data instead of fixed rules | Spam filter, fraud detection |
| **DL** | ML using deep neural networks | Face unlock, voice recognition |
| **NLP** | Understanding human language | Translation, sentiment analysis |
| **Computer Vision** | Understanding images and video | Self-driving car cameras |
| **Generative AI** | Creating new content | AI images, AI music |
| **LLM** | AI that reads and writes language | ChatGPT, Claude, Gemini |
| **RAG** | LLM answers using *your* documents | Company policy chatbot |
| **AI Agent** | AI that takes actions with tools | AI that books a meeting for you |

### 1.2 A short history (how we got here)

| Era | Roughly when | What happened |
|---|---|---|
| Symbolic / Rule-based AI | 1950s–1980s | Humans wrote "if-then" rules. Expert systems. |
| Machine Learning | 1990s–2000s | Computers learned patterns from data. |
| Deep Learning | 2012 onward | Neural networks + GPUs became powerful (image recognition boom). |
| **Transformer era** | **2017** | The paper *"Attention Is All You Need"* introduced the Transformer, the architecture behind every modern LLM. |
| Generative AI boom | 2022 onward | ChatGPT launched (Nov 2022); AI went mainstream. |
| RAG era | 2023 onward | LLMs connected to private company data. |
| Agentic AI | 2024 onward | AI that plans, uses tools and completes multi-step tasks. |
| Multimodal AI | Ongoing | One model handles text + image + audio + video together. |

### 1.3 The 15 domains of the AI universe

AI is huge. Here is a practical map of its major domains. They overlap a lot; this is a learning map, not an official classification.

| # | Domain | What it covers | Famous names inside it |
|---|---|---|---|
| 1 | **Foundations / Classical AI** | Logic, search, planning, knowledge graphs, expert systems | A* search, Bayesian networks, fuzzy logic |
| 2 | **Machine Learning** | Learning from data: prediction, classification, clustering | Scikit-learn, XGBoost |
| 3 | **Deep Learning** | Neural networks: CNN, RNN, Transformers | PyTorch, TensorFlow |
| 4 | **NLP** | Language understanding | spaCy, NLTK, BERT |
| 5 | **Computer Vision** | Images and video | OpenCV, YOLO, SAM |
| 6 | **Speech & Audio** | Voice, transcription, speech synthesis | Whisper, ElevenLabs, Deepgram |
| 7 | **Generative AI** | Creating text, images, video, music, code, 3D | Stable Diffusion, Midjourney, Sora |
| 8 | **Foundation Models & LLMs** | Huge pretrained models | GPT, Claude, Gemini, Llama |
| 9 | **RAG, Search & Knowledge** | Finding the right information for AI | Vector DBs, Elasticsearch, Neo4j |
| 10 | **AI Agents** | AI that plans and acts using tools | LangGraph, CrewAI, MCP |
| 11 | **Robotics & Embodied AI** | AI in the physical world | ROS 2, NVIDIA Isaac, Tesla FSD |
| 12 | **Infrastructure & MLOps** | GPUs, training, serving, deployment | CUDA, vLLM, Kubernetes |
| 13 | **Evaluation, Security & Governance** | Testing, safety, fairness, rules | Ragas, guardrails, red teaming |
| 14 | **Automation & Integration** | AI inside business workflows | n8n, Zapier, UiPath |
| 15 | **Research & Future** | AGI, alignment, interpretability, world models | arXiv papers, AI labs |

### 1.4 The single most useful idea: the 7 "types of names"

When you hear AI words like *GPT, RAG, LangChain, Hugging Face, MCP, CUDA, LoRA*, they sound like the same kind of thing. **They are not.** Every AI name belongs to one of these 7 types:

| Type | What it is | Analogy | Examples |
|---|---|---|---|
| **1. Model** | The trained "brain" that does the AI task | The engine | GPT, Claude, Gemini, Llama, Qwen, Whisper |
| **2. Library** | Reusable code you import | A toolbox | NumPy, PyTorch, Transformers, spaCy |
| **3. Framework** | A structure for building whole apps | A house frame | LangChain, LangGraph, LlamaIndex |
| **4. Platform** | A service/website to access, host or manage AI | A shopping mall | Hugging Face, Vertex AI, Azure AI, Bedrock |
| **5. Protocol** | A standard for systems to talk to each other | A language/plug shape | MCP, A2A, HTTP |
| **6. Infrastructure** | Hardware and software that run models | Power plant and roads | CUDA, GPUs, vLLM, Kubernetes, RunPod |
| **7. Technique / Pattern** | A method or idea | A recipe | RAG, LoRA, RLHF, attention, quantization |

Also good to know:

| Term | Meaning | Example |
|---|---|---|
| **SDK** | Kit to talk to one company's service | OpenAI SDK, Anthropic SDK |
| **API** | A door your code knocks on to use a service | OpenAI API, Gemini API |
| **Database** | Stores and retrieves data | PostgreSQL, Qdrant |

**Practice:** *"GPT is a model. LangChain is a framework. Hugging Face is a platform. MCP is a protocol. PyTorch is a library/framework. CUDA is infrastructure. RAG is a pattern. LoRA is a technique."*

Once you can sort any new name into one of these 7 boxes, the AI world stops being confusing.

---

## 2. Pronunciation Guide: How to Say AI Names

Many AI names are hard to read. Here is how people usually say them. **CAPITALS = stressed syllable.**

### 2.1 Companies

| Name | Say it like | Notes |
|---|---|---|
| Anthropic | an-THROP-ik | Makes Claude |
| OpenAI | open-A-I | Makes GPT / ChatGPT |
| NVIDIA | en-VID-ee-uh | Makes AI GPUs |
| Mistral AI | mis-TRAHL | French company |
| xAI | ex-A-I | Elon Musk's company; makes Grok |
| DeepSeek | deep-seek | Chinese lab |
| Hugging Face | hugging face | Named after the 🤗 emoji |
| Cohere | co-HEER | Enterprise LLMs, embeddings |
| Cerebras | SAIR-uh-bruhs | AI chip company |
| Groq | grock | Fast inference chips. **Not the same as Grok!** |
| Databricks | data-bricks | Data + AI platform |
| Replicate | REP-lih-kate | Run models via API |
| Zapier | ZAP-ee-er | Rhymes with "happier" |
| Perplexity | per-PLEX-ih-tee | AI search engine |

### 2.2 Models

| Name | Say it like | Notes |
|---|---|---|
| GPT | G-P-T | "Generative Pre-trained Transformer" |
| Claude | klawd | Like "clawed" |
| Gemini | JEM-ih-nye | Google's models |
| Gemma | JEM-uh | Google's open models |
| Llama | LAH-muh | Meta's open models |
| Qwen | chwen (often "kwen") | Alibaba; short for "Tongyi Qianwen" |
| Grok | grock | xAI's model |
| Phi | fye | Microsoft's small models |
| Mixtral | mix-TRAHL | Mistral's mixture-of-experts model |
| BERT | burt | Older Google language model |
| CLIP | clip | Connects images and text |
| Whisper | whisper | OpenAI speech-to-text |
| Sora | SOR-uh | OpenAI video model |
| Veo | VAY-oh | Google video model |
| Suno | SOO-noh | AI music |
| YOLO | YOH-loh | "You Only Look Once" (object detection) |
| SAM | sam | "Segment Anything Model" |

### 2.3 Libraries, frameworks and tools

| Name | Say it like | Notes |
|---|---|---|
| Python | PIE-thon | The main AI language |
| NumPy | NUM-pie | Not "num-pee" |
| SciPy | SIGH-pie | |
| Pandas | PAN-duhz | |
| Polars | POH-lerz | |
| PyTorch | PIE-torch | |
| TensorFlow | TEN-ser-flow | |
| Keras | KEH-rahs | Greek word for "horn" |
| JAX | jacks | |
| Scikit-learn | SY-kit learn | Often just "sklearn" |
| XGBoost | X-G-boost | |
| LightGBM | light G-B-M | |
| spaCy | SPAY-see | |
| NLTK | N-L-T-K | |
| Gensim | GEN-sim | |
| OpenCV | open C-V | |
| librosa | lih-BROH-suh | |
| pyannote | pie-ah-NOTE | |
| Pydantic | pie-DAN-tik | |
| FastAPI | fast A-P-I | |
| Jupyter | JOO-pih-ter | Like the planet Jupiter |
| Gradio | GRAY-dee-oh | |
| Streamlit | STREAM-lit | |
| LangChain | LANG-chain | |
| LangGraph | LANG-graf | |
| LangSmith | LANG-smith | |
| LlamaIndex | LAH-muh index | |
| DSPy | D-S-pie | |
| CrewAI | crew A-I | |
| smolagents | smol agents | "smol" is internet slang for "small" |
| LiteLLM | lite L-L-M | |
| Mastra | MAS-truh | |
| Ollama | oh-LAH-muh | |
| vLLM | V-L-L-M | |
| SGLang | S-G-lang | |
| ComfyUI | comfy U-I | |
| Diffusers | dih-FYOO-zerz | |
| timm | tim | |
| ONNX | ON-iks | |
| CUDA | KOO-duh | NVIDIA GPU programming |
| TensorRT | tensor R-T | |
| MLflow | M-L flow | |
| Kubeflow | KOOB-flow | |
| Kubernetes | koo-ber-NET-eez | Often written **K8s** and said "kates" |
| Langfuse | LANG-fyooz | |
| Arize | uh-RYZE | Like "arise" |
| Ragas | RAH-gus | |
| Helicone | HEL-ih-cone | |
| promptfoo | prompt-foo | |
| n8n | n-eight-n | Short for "nodemation" |
| Flowise | FLOW-wise | |
| MuJoCo | MOO-joh-koh | Robotics simulator |
| ROS | ross | Robot Operating System |
| Gazebo | guh-ZEE-boh | Robotics simulator |
| Gymnasium | jim-NAY-zee-um | Reinforcement learning environments |

### 2.4 Databases

| Name | Say it like | Notes |
|---|---|---|
| PostgreSQL | POST-gres-Q-L | Often just "Postgres" |
| pgvector | P-G vector | |
| Qdrant | QUAD-rant | |
| Chroma | KROH-muh | |
| Weaviate | WEE-vee-ate | |
| Milvus | MIL-vus | |
| FAISS | face | Facebook AI Similarity Search |
| Pinecone | pine-cone | |
| Neo4j | NEE-oh-for-jay | Graph database |
| Redis | RED-iss | |
| Elasticsearch | eh-LAS-tik search | |

### 2.5 Concepts and websites

| Name | Say it like | Notes |
|---|---|---|
| RAG | rag | Like a cloth rag |
| LoRA | LOR-uh | Like the name "Laura" |
| QLoRA | Q-LOR-uh | |
| PEFT | peft | |
| MCP | M-C-P | |
| A2A | A-to-A | |
| RLHF | R-L-H-F | |
| MoE | M-O-E | Mixture of Experts |
| arXiv | "archive" | The X is the Greek letter chi |
| Kaggle | KAG-ul | |
| AGI | A-G-I | |

---

## 3. AI Dictionary: Abbreviations and Key Terms

### 3.1 Abbreviations you will see everywhere

| Short | Full form | Simple meaning |
|---|---|---|
| AI | Artificial Intelligence | Machine intelligence |
| ML | Machine Learning | Learning from data |
| DL | Deep Learning | Learning with neural networks |
| NLP | Natural Language Processing | Understanding language |
| CV | Computer Vision | Understanding images |
| GenAI | Generative AI | AI that creates content |
| LLM | Large Language Model | Big text AI (GPT, Claude) |
| SLM | Small Language Model | Smaller, cheaper LLM that can run on a laptop/phone |
| FM | Foundation Model | General-purpose pretrained model |
| VLM | Vision Language Model | Understands images + text |
| VLA | Vision-Language-Action | Model that sees, understands and controls a robot |
| GPT | Generative Pre-trained Transformer | OpenAI's model family |
| RAG | Retrieval-Augmented Generation | LLM answers using retrieved documents |
| VDB | Vector Database | Stores embeddings for similarity search |
| MCP | Model Context Protocol | Standard to plug tools/data into AI apps |
| A2A | Agent-to-Agent | Protocol for agents to talk to each other |
| RL | Reinforcement Learning | Learning by reward and penalty |
| RLHF | RL from Human Feedback | Training AI using human ratings |
| SFT | Supervised Fine-Tuning | Training on example Q&A pairs |
| DPO | Direct Preference Optimization | Simpler alternative to RLHF |
| LoRA | Low-Rank Adaptation | Cheap, efficient fine-tuning |
| QLoRA | Quantized LoRA | Even cheaper LoRA (less memory) |
| PEFT | Parameter-Efficient Fine-Tuning | Family of cheap fine-tuning methods |
| MoE | Mixture of Experts | Model made of many specialist sub-networks |
| TTS | Text-to-Speech | Text → voice |
| STT | Speech-to-Text | Voice → text |
| ASR | Automatic Speech Recognition | Same idea as STT |
| OCR | Optical Character Recognition | Reading text from images |
| NER | Named Entity Recognition | Finding names, places, dates in text |
| CNN | Convolutional Neural Network | Neural network for images |
| RNN | Recurrent Neural Network | Older network for sequences |
| LSTM | Long Short-Term Memory | Improved RNN |
| GAN | Generative Adversarial Network | Two networks competing to generate images |
| VAE | Variational Autoencoder | Generative model that compresses data |
| GNN | Graph Neural Network | Neural network for graph data |
| KV cache | Key-Value cache | Memory trick that speeds up LLM generation |
| HITL | Human-in-the-Loop | A human approves AI decisions |
| XAI | Explainable AI | Explaining why AI decided something |
| AGI | Artificial General Intelligence | Human-level AI across all tasks (not yet achieved) |
| ASI | Artificial Superintelligence | Beyond human level (hypothetical) |
| MLOps | ML Operations | DevOps for ML models |
| LLMOps | LLM Operations | DevOps for LLM apps |
| GPU | Graphics Processing Unit | Main chip for AI |
| TPU | Tensor Processing Unit | Google's AI chip |
| API | Application Programming Interface | How software talks to software |
| SDK | Software Development Kit | Toolkit for a platform |
| RPA | Robotic Process Automation | Software bots that click/type for you |
| SOTA | State of the Art | The current best result |

### 3.2 Core LLM concepts (you must know these)

| Concept | Simple explanation |
|---|---|
| **Token** | A small piece of text (~¾ of a word). Models read and write tokens, and you pay per token. |
| **Tokenization** | Splitting text into tokens. |
| **Embedding** | Turning text (or images) into a list of numbers (a vector) that captures *meaning*. Similar meanings get similar numbers. |
| **Vector** | A list of numbers, e.g. `[0.12, -0.53, 0.88, ...]`. |
| **Transformer** | The neural-network design behind all modern LLMs. |
| **Attention** | The mechanism that lets a model focus on the relevant words. |
| **Parameters** | The internal "knobs" a model learned. "70B model" = 70 billion parameters. |
| **Context window** | How much text the model can "see" at once (its short-term memory). |
| **Prompt** | What you send to the model. |
| **System prompt** | Hidden instructions that set the model's role and rules. |
| **Inference** | Running a trained model to get an answer. |
| **Training / Pretraining** | Teaching a model from massive data (very expensive). |
| **Fine-tuning** | Extra training on your own examples to specialize a model. |
| **Temperature** | Randomness setting. Low = focused and consistent. High = creative and varied. |
| **Hallucination** | When the AI confidently makes things up. |
| **Function / Tool calling** | The model asks your code to run a function (e.g. "get_weather"). |
| **Structured output** | The model returns clean JSON in a format you define. |
| **Quantization** | Shrinking a model (e.g. 16-bit → 4-bit) so it runs on smaller hardware. |
| **Open-weight model** | You can download the model and run it yourself (Llama, Qwen, Mistral, DeepSeek). |
| **Closed / proprietary model** | Only available through the company's API (GPT, Claude, Gemini). |
| **Prompt engineering** | Writing good instructions for AI. |
| **Context engineering** | Choosing *what information* to give the AI (documents, tools, memory). |
| **Reasoning / thinking model** | A model that "thinks step by step" before answering, so it does better on hard problems. |
| **Multimodal** | Handles more than one kind of input (text + image + audio). |
| **Benchmark** | A standard test used to compare models. |

### 3.3 Machine learning basics

| Concept | Simple explanation |
|---|---|
| Supervised learning | Learn from labelled examples (email → spam / not spam) |
| Unsupervised learning | Find hidden groups without labels (customer segments) |
| Self-supervised learning | Model creates its own labels from data (how LLMs pretrain) |
| Reinforcement learning | Learn by trial, reward and penalty (games, robots) |
| Classification | Predict a category |
| Regression | Predict a number |
| Clustering | Group similar items |
| Overfitting | Memorized the training data but fails on new data |
| Underfitting | Too simple to learn the pattern |
| Gradient descent | The math method models use to improve step by step |
| Feature | An input column the model learns from |
| Dataset | The collection of training data |

---

# PART B – THE PLAYERS

## 4. AI Companies and Their Models

### 4.1 Frontier labs (the companies building the biggest models)

| Company | Country | Model families | Open or closed? | Website |
|---|---|---|---|---|
| **OpenAI** | USA | GPT, o-series (reasoning), DALL·E / GPT Image, Sora, Whisper | Mostly closed (plus some open-weight GPT-OSS models) | [openai.com](https://openai.com) |
| **Anthropic** | USA | Claude (Opus, Sonnet, Haiku) | Closed | [anthropic.com](https://www.anthropic.com) |
| **Google / Google DeepMind** | USA / UK | Gemini, Gemma (open), Veo, Imagen | Gemini closed, Gemma open | [ai.google.dev](https://ai.google.dev) |
| **Meta** | USA | Llama | Open-weight | [ai.meta.com](https://ai.meta.com) |
| **xAI** | USA | Grok | Mostly closed | [x.ai](https://x.ai) |
| **Microsoft** | USA | Phi (small models), Copilot products | Phi is open | [microsoft.com/ai](https://www.microsoft.com/ai) |
| **Mistral AI** | France | Mistral, Mixtral, Codestral | Both | [mistral.ai](https://mistral.ai) |
| **DeepSeek** | China | DeepSeek V-series, R-series (reasoning) | Open-weight | [deepseek.com](https://www.deepseek.com) |
| **Alibaba** | China | Qwen | Mostly open-weight | [qwen.ai](https://qwen.ai) |
| **Moonshot AI** | China | Kimi | Open-weight | [moonshot.ai](https://www.moonshot.ai) |
| **Zhipu AI (Z.ai)** | China | GLM | Open-weight | [z.ai](https://z.ai) |
| **Cohere** | Canada | Command, Embed, Rerank | Enterprise | [cohere.com](https://cohere.com) |
| **Amazon** | USA | Nova | Closed (via Bedrock) | [aws.amazon.com/ai](https://aws.amazon.com/ai/) |

### 4.2 Specialist AI companies (images, video, voice)

| Company | Specialty | Product |
|---|---|---|
| Stability AI | Images | Stable Diffusion |
| Black Forest Labs | Images | FLUX |
| Midjourney | Images | Midjourney |
| Runway | Video | Gen-series video models |
| ElevenLabs | Voice | Text-to-speech, voice cloning |
| Suno | Music | AI songs |
| Deepgram / AssemblyAI | Speech | Speech-to-text APIs |

### 4.3 Infrastructure and chip companies

| Company | Why it matters |
|---|---|
| **NVIDIA** | Makes the GPUs (H100, B200, etc.) almost all AI runs on, plus CUDA software |
| AMD | Competing GPUs (Instinct series, ROCm software) |
| Google | TPUs (its own AI chips) |
| Groq, Cerebras | Special chips for very fast inference |
| TSMC | Manufactures most advanced AI chips |

### 4.4 Open vs closed: what's the difference?

| | Closed models (GPT, Claude, Gemini) | Open-weight models (Llama, Qwen, Mistral, DeepSeek) |
|---|---|---|
| Access | Only through the company's API/app | Download and run yourself |
| Cost | Pay per token | Free model; you pay for hardware |
| Privacy | Data goes to the provider | Can stay 100% on your own servers |
| Quality | Usually the very top | Very close, and improving fast |
| Customization | Limited | Full control, can fine-tune |

---

## 5. Types of AI Models

| Model type | What it does | Examples |
|---|---|---|
| **Base model** | Raw pretrained model; continues text | Llama base |
| **Instruct / Chat model** | Trained to follow instructions and chat | ChatGPT, Claude |
| **Reasoning model** | Thinks step by step for hard problems | OpenAI o-series, DeepSeek-R1, Claude extended thinking |
| **Embedding model** | Converts text into vectors (for search) | OpenAI text-embedding, BGE, Cohere Embed |
| **Reranking model** | Reorders search results by relevance | Cohere Rerank, BGE Reranker |
| **Vision Language Model (VLM)** | Understands images + text | GPT-4o, Gemini, Qwen-VL |
| **Image generation** | Text → image | Midjourney, Stable Diffusion, FLUX, DALL·E |
| **Video generation** | Text/image → video | Sora, Veo, Runway, Kling |
| **Speech-to-text** | Audio → text | Whisper, Deepgram |
| **Text-to-speech** | Text → voice | ElevenLabs, OpenAI TTS |
| **Music generation** | Text → song | Suno, Udio |
| **Code model** | Writes/understands code | Codestral, Qwen-Coder |
| **Small Language Model (SLM)** | Tiny models for phones/laptops | Phi, Gemma, Llama small |
| **Object detection** | Find objects in images | YOLO, DETR |
| **Segmentation** | Outline exact objects | SAM |
| **VLA / Robot model** | See + understand + move a robot | Google RT-2, Physical Intelligence π0 |
| **World model** | Simulates how an environment behaves | Google Genie |

### How generative models create things

| Model family | Main use |
|---|---|
| Autoregressive (Transformer) | Text: predicts the next token, one at a time |
| Diffusion models | Images/video: start from noise and clean it up step by step |
| GANs | Older image generation: two networks compete |
| VAEs | Compress and regenerate data |
| Flow matching | Newer, faster alternative to diffusion |

---

## 6. AI Apps and Tools for Everyday Use

These are the *products* people use (as opposed to developer tools).

### 6.1 Chat assistants

| Tool | Company |
|---|---|
| ChatGPT | OpenAI |
| Claude | Anthropic |
| Gemini | Google |
| Microsoft Copilot | Microsoft |
| Meta AI | Meta |
| Grok | xAI |
| DeepSeek Chat | DeepSeek |
| Le Chat | Mistral |
| Perplexity | Perplexity (AI search with sources) |

### 6.2 Creative tools

| Category | Tools |
|---|---|
| Images | Midjourney, ChatGPT images, Stable Diffusion, FLUX, Ideogram, Leonardo, Adobe Firefly, Canva AI |
| Video | Sora, Veo, Runway, Kling, Pika, Luma, HeyGen, Synthesia (AI avatars) |
| Voice / audio | ElevenLabs, Suno, Udio, Descript |
| Presentations / docs | Gamma, Notion AI, NotebookLM |

### 6.3 AI coding tools

| Tool | Type |
|---|---|
| GitHub Copilot | Code assistant inside your editor |
| Cursor | AI-first code editor |
| Windsurf | AI code editor |
| Claude Code | Coding agent in terminal/IDE |
| OpenAI Codex | Coding agent |
| Gemini CLI | Google's terminal coding agent |
| Replit, Bolt, Lovable, v0 | Build entire apps from a prompt ("vibe coding") |

### 6.4 Run AI on your own computer (local AI)

| Tool | What it does |
|---|---|
| **Ollama** | Download and run open models with one command |
| **LM Studio** | Desktop app with a nice UI for local models |
| llama.cpp | The engine behind many local AI tools |
| Jan, GPT4All | Other local chat apps |
| ComfyUI | Run image/video models locally with a visual node editor |

---

# PART C – THE DEVELOPER TECH STACK

## 7. Libraries (by category)

A **library** is reusable code you import instead of writing everything yourself. Most AI libraries are in **Python**.

### 7.1 The AI library map at a glance

```
Data & Math ──► Machine Learning ──► Deep Learning ──► Pre-trained Models
 NumPy           Scikit-learn         PyTorch            HF Transformers
 Pandas          XGBoost              TensorFlow         Sentence Transformers
 Polars          LightGBM             Keras / JAX        Diffusers
                                                              │
                                                              ▼
Deployment  ◄── RAG & Vector ◄── Agents & Workflows ◄── LLM App Building
 FastAPI         Chroma           LangGraph               OpenAI / Anthropic SDK
 vLLM            Qdrant           CrewAI                  LangChain
 Docker          FAISS            AutoGen                 LlamaIndex
 MLflow          pgvector         Pydantic AI             LiteLLM
```

### 7.2 Data and mathematics

| Library | What it does |
|---|---|
| **NumPy** | Fast arrays and math. The foundation of everything. |
| **Pandas** | Tables (DataFrames): clean, filter, group, join data |
| **Polars** | Faster modern alternative to Pandas |
| SciPy | Scientific math, statistics, optimization |
| Matplotlib / Seaborn / Plotly | Charts and visualization |
| Jupyter | Interactive notebooks for experiments |

### 7.3 Classical machine learning

| Library | What it does |
|---|---|
| **Scikit-learn** | Classification, regression, clustering. Best first ML library. |
| **XGBoost** | High-accuracy prediction on tables |
| LightGBM | Fast gradient boosting |
| CatBoost | Boosting that handles categories well |
| Statsmodels | Statistical models |
| Prophet | Time-series forecasting |

### 7.4 Deep learning

| Library | What it does |
|---|---|
| **PyTorch** | The most popular deep learning library (research + industry) |
| TensorFlow | Google's deep learning ecosystem |
| Keras | Simple high-level API (works on top of TF / PyTorch / JAX) |
| JAX | High-performance math, used by Google research |
| PyTorch Lightning | Organizes PyTorch training code |
| fastai | Beginner-friendly deep learning |
| DeepSpeed | Train huge models across many GPUs |
| ONNX | Format to move models between tools |

### 7.5 Pre-trained models (mostly from Hugging Face)

| Library | What it does |
|---|---|
| **Transformers** | Load and use thousands of pretrained models in a few lines |
| **Sentence Transformers** | Create embeddings for semantic search |
| Diffusers | Run image/video diffusion models |
| timm | Huge collection of image models |
| Tokenizers | Fast text tokenization |

> **Don't confuse:** *Hugging Face* = the platform. *Transformers* = a library. *Transformer* = the neural-network architecture. *GPT / Llama / BERT* = models.

### 7.6 LLM application SDKs

| SDK / Library | What it does |
|---|---|
| **OpenAI SDK** | Call GPT models |
| **Anthropic SDK** | Call Claude models |
| **Google Gen AI SDK** | Call Gemini models |
| **LiteLLM** | One interface for 100+ model providers |
| OpenRouter | One API key to access many providers' models |
| Instructor / Outlines | Force models to return valid structured output |

### 7.7 Specialized AI libraries

| Area | Libraries |
|---|---|
| **NLP** | spaCy (production), NLTK (learning), Gensim (topics), Stanza, Flair |
| **Computer Vision** | OpenCV, Ultralytics YOLO, Detectron2, MediaPipe, Segment Anything (SAM), Pillow |
| **Speech & Audio** | Whisper, faster-whisper, SpeechBrain, pyannote.audio (who spoke when), Coqui TTS, librosa |
| **Image/Video generation** | Diffusers, ComfyUI, MoviePy |
| **Reinforcement Learning** | Gymnasium, Stable-Baselines3, RLlib, CleanRL |
| **Robotics** | ROS 2, NVIDIA Isaac, Gazebo, MuJoCo, PyBullet |
| **Document parsing** | Docling, Unstructured, LlamaParse, Marker, PyPDF, Apache Tika, PaddleOCR |
| **Demo UIs** | Gradio, Streamlit |

### 7.8 Libraries for other languages (AI isn't only Python)

**JavaScript / TypeScript**

| Library | Purpose |
|---|---|
| Vercel AI SDK | AI features + streaming in web apps (React / Next.js) |
| LangChain.js | LangChain for JS |
| LlamaIndex.TS | RAG in TypeScript |
| Mastra | Agents and workflows in TypeScript |
| Transformers.js | Run models directly in the browser |
| OpenAI / Anthropic / Google SDKs | Official JS clients |

**Java / JVM**

| Library | Purpose |
|---|---|
| Spring AI | AI inside Spring Boot apps |
| LangChain4j | LLM, RAG and agents in Java |
| DJL (Deep Java Library) | Deep learning in Java |
| Tribuo, Smile | Classical machine learning in Java |

**.NET / C#:** Semantic Kernel, Microsoft.Extensions.AI, ML.NET

> **Tip:** Python is best for training and experimenting. But you can *call* AI models from any language. A common setup is a Python AI service plus a Java/Node backend that talk over REST APIs.

---

## 8. Frameworks for LLM Apps and AI Agents

### 8.1 LLM application frameworks

| Framework | Best for |
|---|---|
| **LangChain** | Connecting LLMs, prompts, tools, documents and vector DBs |
| **LlamaIndex** | Connecting LLMs to your own data (RAG-focused) |
| Haystack | Search and RAG pipelines |
| DSPy | "Programming, not prompting": automatically optimizes prompts |
| Semantic Kernel | Microsoft's AI SDK for C#, Python and Java |
| Vercel AI SDK | AI in React / Next.js web apps |

### 8.2 The LangChain family (often confused)

| Tool | Job | Analogy |
|---|---|---|
| **LangChain** | Build LLM apps (connect pieces) | Lego bricks |
| **LangGraph** | Orchestrate multi-step, stateful agents (nodes, edges, loops, human approval) | Flowchart / workflow engine |
| **LangSmith** | Trace, test, evaluate and monitor | Dashboard and debugger |

### 8.3 Agent frameworks

| Framework | Made by | Focus |
|---|---|---|
| **LangGraph** | LangChain | Stateful graph-based agent workflows |
| **CrewAI** | CrewAI | Teams of role-based agents ("researcher", "writer"...) |
| AutoGen / Microsoft Agent Framework | Microsoft | Multi-agent conversations, enterprise agents |
| OpenAI Agents SDK | OpenAI | Agents with tools and handoffs |
| Claude Agent SDK | Anthropic | Agents built on Claude Code's engine |
| Google ADK | Google | Agent Development Kit |
| Pydantic AI | Pydantic | Type-safe Python agents |
| smolagents | Hugging Face | Minimal, lightweight agents |
| Mastra | Mastra | TypeScript agents |

### 8.4 No-code / low-code AI builders

Build AI workflows by dragging boxes instead of coding.

| Platform | What it does |
|---|---|
| **n8n** | Workflow automation with AI nodes (can self-host) |
| Zapier | Connect 1000s of apps + AI |
| Make | Visual workflow automation |
| **Dify** | Visual builder for LLM apps, RAG and agents |
| Flowise | Visual builder for LangChain-style flows |
| Langflow | Visual builder for AI flows |
| Voiceflow | Voice and chat assistants |
| UiPath, Power Automate | Enterprise RPA + AI |

---

## 9. Databases in AI

AI apps usually use **several** kinds of databases together.

| Database type | What it stores | Examples |
|---|---|---|
| **Vector database** | Embeddings (for meaning-based search) | Pinecone, Qdrant, Chroma, Weaviate, Milvus |
| **Vector extension** | Adds vectors to a normal database | **pgvector** (PostgreSQL), MongoDB Atlas Vector Search |
| **Vector search library** | In-memory similarity search | FAISS |
| **Relational (SQL)** | Normal app data: users, orders | PostgreSQL, MySQL, SQL Server |
| **Graph database** | Relationships between things | Neo4j |
| **Search engine** | Keyword + vector search | Elasticsearch, OpenSearch, Vespa |
| **Cache** | Fast temporary data, chat memory | Redis |
| **Data lake / warehouse** | Huge analytics data | Databricks, Snowflake, BigQuery |

### Vector databases compared

| Name | Type | Best for |
|---|---|---|
| **Chroma** | Open-source, simple | Learning and prototypes |
| **Qdrant** | Open-source / cloud | Fast, production-ready, hybrid search |
| **Pinecone** | Fully managed cloud | "Just works" with no servers to manage |
| **Weaviate** | Open-source / cloud | Semantic + hybrid search |
| **Milvus** | Open-source | Very large scale (billions of vectors) |
| **pgvector** | Postgres extension | Already using PostgreSQL? Start here |
| **FAISS** | Library (Meta) | Fast in-memory search |

---

## 10. RAG: Retrieval-Augmented Generation

### 10.1 The problem RAG solves

An LLM doesn't know your company's private documents. **RAG** finds the relevant parts of your documents and hands them to the LLM, so it answers from *your* data. That cuts down on hallucinations.

### 10.2 How RAG works

```
 INDEXING (done once)
 ┌──────────┐   ┌─────────┐   ┌─────────┐   ┌───────────┐   ┌────────────┐
 │Documents │──►│ Extract │──►│  Split  │──►│ Embedding │──►│ Vector DB  │
 │PDF, docs │   │  text   │   │ chunks  │   │  model    │   │  (store)   │
 └──────────┘   └─────────┘   └─────────┘   └───────────┘   └─────┬──────┘
                                                                  │
 ASKING (every question)                                          │
 ┌──────────┐   ┌───────────┐   ┌──────────────┐   ┌─────────┐    │
 │ Question │──►│ Embedding │──►│ Find similar │◄───────────────────┘
 └──────────┘   └───────────┘   │   chunks     │
                                └──────┬───────┘
                                       ▼
                        ┌──────────────────────────────┐   ┌──────────────┐
                        │ LLM: question + chunks       │──►│ Answer with  │
                        └──────────────────────────────┘   │  sources     │
                                                           └──────────────┘
```

### 10.3 RAG tech stack

| Layer | Technologies |
|---|---|
| Document loading | PyPDF, Docling, Unstructured, LlamaParse |
| Chunking / orchestration | LangChain, LlamaIndex, Haystack |
| Embeddings | OpenAI, Cohere, Voyage, BGE, Sentence Transformers |
| Vector database | pgvector, Qdrant, Pinecone, Chroma, Weaviate |
| Retrieval | Semantic search, keyword search (BM25), hybrid search |
| Reranking | Cohere Rerank, BGE Reranker |
| LLM | GPT, Claude, Gemini, Llama, Qwen |
| Evaluation | Ragas, DeepEval |

### 10.4 Advanced RAG words

| Term | Meaning |
|---|---|
| Hybrid search | Combine keyword + meaning search |
| Chunking strategy | How you split documents (size, overlap) |
| Metadata filtering | Filter by date, department, etc. |
| Reranking | A second model re-sorts results for accuracy |
| Query rewriting / expansion | Improve the user's question before searching |
| Parent-child retrieval | Search small chunks, return the bigger section |
| Contextual retrieval | Add context to each chunk before embedding |
| Graph RAG | Use a knowledge graph to find related facts |
| Agentic RAG | An agent decides when and where to search |
| Multimodal RAG | Search images, tables and charts too |

### 10.5 RAG vs fine-tuning

| | RAG | Fine-tuning |
|---|---|---|
| Purpose | Give the model **knowledge** | Change the model's **behavior/style** |
| Update data | Just update documents | Retrain |
| Cost | Low | Higher |
| Best for | Company docs, FAQs, policies | Specific tone, format, specialized tasks |

> **Rule of thumb:** Start with good prompting, then RAG. Fine-tune only when those aren't enough.

---

## 11. AI Agents and MCP

### 11.1 Chatbot vs agent

| Chatbot | Agent |
|---|---|
| Answers questions | Takes actions |
| One step | Many steps, plans ahead |
| Only text | Uses tools: APIs, databases, browser, code |
| *"Here's how to check order status."* | *Looks up the order, checks shipping, replies with the real status.* |

### 11.2 Agent building blocks

| Concept | Meaning |
|---|---|
| Tool / function calling | Agent asks code to run a function |
| Planning | Breaking a goal into steps |
| Memory | Remembering past steps or conversations |
| State | The current data of the workflow |
| Reflection | Checking and correcting its own work |
| Routing | Deciding which path or agent handles the task |
| Multi-agent system | Several specialized agents working together |
| Human-in-the-loop | A human approves risky actions |
| Guardrails | Rules that block unsafe outputs/actions |
| Computer use / browser agents | AI controls a screen or browser like a human |

### 11.3 MCP: Model Context Protocol

**MCP is like a USB-C port for AI.** It's an open standard (introduced by Anthropic in late 2024, now widely adopted) that lets any AI app connect to any tool or data source in the same way.

| Part | Meaning |
|---|---|
| **Host** | The AI app (Claude Desktop, VS Code, Cursor, ChatGPT...) |
| **Client** | The connector inside the host |
| **Server** | Exposes a tool or data source (GitHub, Postgres, Slack, Google Drive...) |
| **Tools** | Actions the AI can take |
| **Resources** | Data the AI can read |
| **Prompts** | Reusable templates |

Example: you write an MCP server exposing `get_order_status`. Now *any* MCP-compatible AI can use it.

> MCP is a **protocol**, not a model and not a framework.

**A2A (Agent-to-Agent)** is a related protocol (started by Google) for agents from different systems to talk to *each other*. MCP = agent ↔ tools. A2A = agent ↔ agent.

Docs: [modelcontextprotocol.io](https://modelcontextprotocol.io)

---

## 12. Fine-tuning and Model Training

You **do not** need to train models from scratch to be an AI developer. Most real apps use existing models + RAG + tools.

| Term | Meaning |
|---|---|
| Pretraining | Training from zero on trillions of tokens (costs millions of dollars) |
| Post-training | Everything after pretraining that makes a model helpful and safe |
| SFT | Train on example input → output pairs |
| Instruction tuning | Teach the model to follow instructions |
| RLHF | Humans rate answers; the model learns preferences |
| DPO | Simpler preference training without a separate reward model |
| LoRA / QLoRA | Train small add-on weights instead of the whole model (cheap!) |
| PEFT | General family of cheap fine-tuning methods |
| Distillation | A big "teacher" model trains a small "student" model |
| Quantization | Reduce precision to make a model smaller and faster |
| Alignment | Making AI behave according to human values and intentions |

**Tools for fine-tuning:** Hugging Face TRL, PEFT, Unsloth (fast and memory-efficient), Axolotl, Weights & Biases (track experiments), plus GPU clouds like RunPod and Modal. OpenAI, Google and others also offer fine-tuning through their APIs.

---

## 13. Deployment, Hosting and Infrastructure

### 13.1 Ways to use a model in production

| Option | How | Good for |
|---|---|---|
| **Provider API** | Call OpenAI / Anthropic / Google API | Fastest start, best models |
| **Cloud AI platform** | Bedrock, Vertex AI, Azure AI Foundry | Enterprises already on that cloud |
| **Inference provider** | Groq, Together, Fireworks run open models for you | Open models without managing GPUs |
| **Self-host** | Run vLLM / Ollama on your own GPUs | Full privacy and control |
| **On-device / edge** | Run small models on phone/laptop | Offline, private, cheap |

### 13.2 Cloud AI platforms

| Platform | Company |
|---|---|
| **Amazon Bedrock** + SageMaker | AWS |
| **Google Vertex AI** | Google Cloud |
| **Azure AI Foundry** | Microsoft |
| Databricks | Data + AI platform |
| IBM watsonx | Enterprise AI |
| NVIDIA AI Enterprise / NIM | NVIDIA |

### 13.3 Inference and GPU providers

| Platform | What it does |
|---|---|
| Groq | Extremely fast inference on custom chips |
| Cerebras | Fast inference on wafer-scale chips |
| Together AI | Open-model inference and training |
| Fireworks AI | Production inference |
| Replicate | Run any model through a simple API |
| DeepInfra | Cheap hosted inference |
| Hugging Face Inference Providers | One HF account, many inference backends |
| OpenRouter | One API for hundreds of models |
| RunPod, Lambda, CoreWeave | Rent GPUs |
| Modal, Baseten | Serverless GPU deployment |

### 13.4 Serving and MLOps tools

| Tool | What it does |
|---|---|
| **vLLM** | High-speed open-source LLM serving engine |
| SGLang | Fast LLM serving |
| TGI | Hugging Face's Text Generation Inference |
| NVIDIA Triton / TensorRT-LLM | NVIDIA's optimized serving |
| llama.cpp / Ollama | Run models on CPUs and laptops |
| ONNX Runtime, Core ML | Edge / device deployment |
| **FastAPI** | Wrap your AI as a Python web API |
| **Docker** | Package the app into a container |
| **Kubernetes** | Run and scale many containers |
| Ray | Distributed computing for AI |
| BentoML | Package and deploy models |
| MLflow | Track experiments, register models |
| Kubeflow | ML pipelines on Kubernetes |
| GitHub Actions | CI/CD automation |

### 13.5 Hardware words

| Term | Meaning |
|---|---|
| GPU | Graphics card; does AI math in parallel (NVIDIA H100, B200, RTX 4090...) |
| VRAM | GPU memory. Decides how big a model you can run. |
| TPU | Google's AI chip |
| CUDA | NVIDIA's software for programming GPUs |
| ROCm | AMD's alternative to CUDA |
| NPU | AI chip inside phones and laptops |
| Distributed training | Training on many GPUs at once |

---

## 14. Evaluation, Monitoring and AI Security

AI can be wrong, slow, expensive or unsafe. Production apps need testing and monitoring.

### 14.1 Evaluation and observability tools

| Tool | Purpose |
|---|---|
| **LangSmith** | Tracing, evaluation (LangChain ecosystem) |
| **Langfuse** | Open-source LLM observability |
| Arize Phoenix | Tracing and evaluation |
| Weights & Biases (Weave) | Experiment tracking, LLM tracing |
| MLflow | ML lifecycle + LLM tracking |
| Ragas | RAG evaluation |
| DeepEval | Unit tests for LLM outputs |
| promptfoo | Prompt testing and red teaming |
| Helicone | LLM usage, cost and latency analytics |
| Evidently AI | Monitor ML models for drift |

**Things you measure:** accuracy, hallucination rate, latency (speed), cost per request, token usage, retrieval quality, user satisfaction.

**LLM-as-a-judge:** using one AI model to grade another model's answers.

### 14.2 AI security risks

| Risk | What it means |
|---|---|
| **Prompt injection** | Hidden instructions in a document or website trick the AI |
| Jailbreaking | Users trick the AI into breaking its rules |
| Data leakage | AI reveals private data |
| Model / data poisoning | Bad data inserted into training |
| Excessive agency | Agent has more permissions than it should |
| Insecure tool use | AI runs dangerous queries or commands |

**Defences:** guardrails, least-privilege permissions, parameterized SQL, sandboxing, output validation, audit logs, human approval for sensitive actions. **Never give an agent unrestricted database access.**

Reference: [OWASP Top 10 for LLM Applications](https://genai.owasp.org)

### 14.3 Responsible AI and governance

Responsible AI · Explainable AI (XAI) · Fairness and bias detection · Privacy · Compliance (e.g. the EU AI Act) · Human oversight · AI risk management (e.g. NIST AI RMF)

---

# PART D – PEOPLE, CAREERS AND LEARNING

## 15. AI Jobs and Career Roles

| Role | What they do | Key skills / tools | Coding level |
|---|---|---|---|
| **AI Engineer / GenAI Engineer** | Build apps with LLMs: chatbots, RAG, agents | Python/TS, LLM APIs, LangChain/LangGraph, vector DBs, MCP | High |
| **ML Engineer** | Train, optimize and deploy ML models | Python, PyTorch, Scikit-learn, MLOps | High |
| **Data Scientist** | Analyze data, build predictive models | Python, Pandas, statistics, SQL, ML | Medium–High |
| **Data Engineer** | Build data pipelines that feed AI | SQL, Spark, Kafka, Airflow, dbt | High |
| **MLOps / LLMOps Engineer** | Deploy, scale and monitor models | Docker, Kubernetes, MLflow, vLLM, cloud | High |
| **Research Scientist** | Invent new models and algorithms | Math, PyTorch/JAX, papers (often PhD) | Very high |
| **Applied Scientist** | Turn research into products | ML + engineering | High |
| **NLP Engineer** | Language-focused AI systems | Transformers, spaCy, LLMs | High |
| **Computer Vision Engineer** | Image/video AI | OpenCV, YOLO, PyTorch | High |
| **Speech / Voice AI Engineer** | Voice assistants, transcription | Whisper, TTS, real-time audio | High |
| **Robotics Engineer** | AI for robots and autonomous machines | ROS 2, C++, RL, simulation | High |
| **AI Infrastructure / GPU Engineer** | Make training and inference fast and cheap | CUDA, distributed systems | Very high |
| **AI Solutions Architect** | Design AI systems for companies | Cloud AI platforms, architecture | Medium |
| **Forward Deployed Engineer** | Build AI solutions on-site with customers | Engineering + communication | High |
| **Prompt / Context Engineer** | Design prompts, evals and AI behavior | Writing, testing, evaluation | Low–Medium |
| **AI Product Manager** | Decide what AI products to build | Product sense, AI literacy | Low |
| **AI Safety / Alignment Researcher** | Make AI safe and controllable | Research, ML, interpretability | High |
| **AI Red Teamer / AI Security Engineer** | Attack AI systems to find weaknesses | Security, prompt injection, testing | Medium–High |
| **AI Ethics / Governance Specialist** | Policy, compliance, fairness | Law, policy, risk | Low |
| **AI Trainer / Data Annotator** | Label data, write and rate AI responses | Domain expertise, writing | Low |
| **Developer Advocate (AI)** | Teach developers to use AI tools | Coding, content, speaking | Medium |
| **AI Automation Specialist** | Build business workflows with AI | n8n, Zapier, Make, APIs | Low–Medium |

### Three levels of AI knowledge

| Level | You understand | Typical roles |
|---|---|---|
| **1. AI Literacy** | What AI, ML, LLM, RAG and agents mean | PM, business, automation, everyone |
| **2. AI Engineering** | How to connect models, data, tools and infra into apps | AI Engineer, MLOps, Data Engineer |
| **3. AI Research** | Math, architectures, training, new algorithms | Research Scientist, ML Researcher |

You don't need Level 3 to have a great AI career. **Most demand today is at Level 2 (AI Engineering).**

---

## 16. Communities, Websites and People to Follow

### 16.1 Main platforms

| Platform | Why go there |
|---|---|
| [**Hugging Face**](https://huggingface.co) | The "GitHub of AI": models, datasets, Spaces (demos), free courses |
| [**GitHub**](https://github.com/topics/artificial-intelligence) | Source code of every open-source AI project |
| [**Kaggle**](https://www.kaggle.com) | Datasets, notebooks, ML competitions, free courses |
| [**arXiv**](https://arxiv.org/list/cs.AI/recent) | Where AI research papers are published first |
| [Hugging Face Papers](https://huggingface.co/papers) | Daily trending AI papers. (*Papers with Code* shut down in 2025; its trending papers moved here.) |
| [PyPI](https://pypi.org) | Python package directory |

### 16.2 Model leaderboards (compare models)

| Leaderboard | Compares |
|---|---|
| [LMArena](https://lmarena.ai) | Humans vote between two anonymous models |
| [Artificial Analysis](https://artificialanalysis.ai) | Quality, speed and price of models and APIs |
| [MTEB Leaderboard](https://huggingface.co/spaces/mteb/leaderboard) | Embedding models |
| [SWE-bench](https://www.swebench.com) | Coding agents on real GitHub issues |

### 16.3 Online communities

| Community | Focus |
|---|---|
| r/LocalLLaMA (Reddit) | Running open models locally: very active |
| r/MachineLearning | Research discussion |
| r/singularity, r/artificial | General AI news |
| Discord servers | Hugging Face, LangChain, Ollama, and most tools have one |
| X (Twitter) | Where researchers and labs announce things first |
| LinkedIn | Industry and jobs |
| Hacker News | Tech discussion, new AI tools |

### 16.4 Learning websites and courses

| Resource | Best for |
|---|---|
| [DeepLearning.AI](https://www.deeplearning.ai) | Andrew Ng's courses; many free short courses on LLMs, RAG, agents |
| [Hugging Face Learn](https://huggingface.co/learn) | Free courses: LLMs, agents, MCP, diffusion |
| [fast.ai](https://course.fast.ai) | Practical deep learning, free |
| [roadmap.sh/ai-engineer](https://roadmap.sh/ai-engineer) | Visual AI engineer roadmap |
| [Kaggle Learn](https://www.kaggle.com/learn) | Short, free hands-on ML lessons |
| [Google ML Crash Course](https://developers.google.com/machine-learning/crash-course) | ML basics |
| Stanford CS229 / CS231n / CS224n | University ML, vision and NLP courses (free on YouTube) |
| [Stanford AI Index](https://hai.stanford.edu/ai-index) | Yearly report on the state of AI |

### 16.5 YouTube, newsletters and podcasts

| Name | Type | Why |
|---|---|---|
| **Andrej Karpathy** | YouTube | Builds GPT from scratch; the best deep explanations |
| **3Blue1Brown** | YouTube | Beautiful visual math of neural networks |
| StatQuest | YouTube | ML and statistics explained simply |
| Two Minute Papers | YouTube | Quick research highlights |
| Yannic Kilcher | YouTube | Paper walkthroughs |
| The Batch (DeepLearning.AI) | Newsletter | Weekly AI news |
| Latent Space | Newsletter + podcast | AI engineering |
| Ahead of AI (Sebastian Raschka) | Newsletter | LLM research explained |
| Import AI (Jack Clark) | Newsletter | AI research and policy |
| Dwarkesh Podcast, Lex Fridman | Podcast | Long interviews with AI leaders |

### 16.6 Big research conferences

**NeurIPS**, **ICML**, **ICLR** (general ML) · **CVPR** (vision) · **ACL / EMNLP** (language) · **AAAI**

---

## 17. How Everything Connects: A Real Architecture

Example: **an AI customer-support assistant for a company.**

```
 ┌─────────────────────────────┐
 │ FRONTEND   React / Next.js  │  User types a question
 └──────────────┬──────────────┘
                ▼
 ┌─────────────────────────────┐
 │ BACKEND  Spring Boot / Node │  Login (JWT/OAuth), business rules, APIs
 │          / FastAPI          │
 └──────────────┬──────────────┘
                ▼
 ┌─────────────────────────────┐
 │ AI ORCHESTRATION LangGraph  │  Decides: search docs? call a tool? ask a human?
 └──────┬───────────────┬──────┘
        ▼               ▼
 ┌─────────────┐  ┌──────────────────┐
 │ RAG         │  │ TOOLS (via MCP)  │
 │ Embeddings  │  │ SQL database     │
 │ pgvector /  │  │ CRM API          │
 │ Qdrant      │  │ Email / Slack    │
 └──────┬──────┘  └────────┬─────────┘
        └────────┬─────────┘
                 ▼
 ┌─────────────────────────────┐
 │ LLM   GPT / Claude / Gemini │  Generates the answer
 │       / Llama               │
 └──────────────┬──────────────┘
                ▼
 ┌─────────────────────────────┐
 │ GUARDRAILS + VALIDATION     │  Checks safety, format, permissions
 └──────────────┬──────────────┘
                ▼
          Answer to user

 Around everything: Langfuse/LangSmith (monitoring) · Docker + Kubernetes
 (deployment) · AWS/Azure/GCP (cloud) · GitHub Actions (CI/CD) · Redis (cache)
```

### Full stack table

| Layer | Common choices |
|---|---|
| Frontend | React, Next.js, Angular |
| Backend | Python FastAPI, Java Spring Boot, Node.js |
| Auth | JWT, OAuth2, Keycloak |
| LLM API | OpenAI, Anthropic, Google, Bedrock |
| Open models | Llama, Qwen, Mistral, DeepSeek (via Ollama / vLLM) |
| AI framework | LangChain, LlamaIndex, Spring AI, Vercel AI SDK |
| Agents | LangGraph, CrewAI, OpenAI Agents SDK |
| Tool connectivity | MCP |
| Embeddings | OpenAI, Cohere, BGE, Sentence Transformers |
| Vector DB | pgvector, Qdrant, Pinecone, Chroma |
| Main DB | PostgreSQL, SQL Server, MySQL |
| Cache | Redis |
| Docs processing | Docling, Unstructured |
| Speech | Whisper, Deepgram, ElevenLabs |
| Evaluation | Ragas, DeepEval, promptfoo |
| Observability | LangSmith, Langfuse |
| Deployment | Docker, Kubernetes |
| Cloud | AWS, Azure, Google Cloud |
| CI/CD | GitHub Actions |

> You do **not** need all of these in every project. A simple chatbot might be just: Next.js + an LLM API.

---

## 18. Learning Roadmap and Projects

### 18.1 A 12-week roadmap (foundation + building)

| Phase | Weeks | Learn |
|---|---|---|
| **1. Foundations** | 1–2 | AI vs ML vs DL · Python basics · NumPy, Pandas · how neural networks and Transformers work (concepts) |
| **2. LLMs & GenAI** | 3–4 | Tokens, embeddings, context window · prompt engineering · call OpenAI/Claude/Gemini APIs · function calling · JSON output |
| **3. RAG** | 5–6 | Document loading · chunking · embeddings · vector DBs (Chroma → Qdrant/pgvector) · hybrid search · reranking |
| **4. Frameworks** | 7–8 | LangChain · LlamaIndex · LangGraph · Hugging Face Transformers · Ollama (local models) |
| **5. Agents & MCP** | 9–10 | Tool calling · agent architecture · multi-agent · build an MCP server · human-in-the-loop |
| **6. Production** | 11–12 | FastAPI · Docker · evaluation (Ragas) · monitoring (Langfuse) · guardrails · cost optimization · fine-tuning basics |

This is a starting plan for building AI applications, not mastery. ML research needs extra math (linear algebra, calculus, probability) and deeper study.

### 18.2 Projects to build (portfolio)

| Level | Project | Tech you'll learn |
|---|---|---|
| Beginner | Simple chatbot | LLM API, Python |
| Beginner | Text / meeting summarizer | LLM API, prompts |
| Beginner | Local AI chat on your laptop | Ollama, open models |
| Intermediate | "Chat with your PDF" | LangChain, embeddings, Chroma |
| Intermediate | Company knowledge assistant | RAG, Qdrant/pgvector, reranking |
| Intermediate | Natural-language SQL assistant | Tool calling, SQL, guardrails |
| Intermediate | Call-recording summarizer | Whisper, diarization, LLM |
| Advanced | Multi-agent research assistant | LangGraph / CrewAI, web search |
| Advanced | MCP server for your own app | MCP, APIs |
| Advanced | Production AI assistant with monitoring | FastAPI/Spring Boot, LangGraph, RAG, Docker, Langfuse |

### 18.3 The core stack to focus on (don't learn 50 tools)

1. Python
2. LLM fundamentals (tokens, embeddings, context)
3. One or two LLM APIs (OpenAI / Anthropic / Gemini)
4. Hugging Face + Ollama (open models)
5. Embeddings + one vector DB
6. RAG
7. LangChain or LlamaIndex
8. LangGraph (agents)
9. MCP
10. Evaluation + monitoring (Ragas, Langfuse/LangSmith)
11. FastAPI + Docker
12. *(If you know Java)* Spring AI / LangChain4j

### 18.4 Bookmark these 10 sites

| Site | Why |
|---|---|
| [huggingface.co](https://huggingface.co) | Models and open-source AI |
| [platform.openai.com/docs](https://platform.openai.com/docs) | OpenAI API docs |
| [docs.anthropic.com](https://docs.anthropic.com) | Claude API docs |
| [ai.google.dev](https://ai.google.dev) | Gemini API docs |
| [docs.langchain.com](https://docs.langchain.com) | LangChain + LangGraph docs |
| [modelcontextprotocol.io](https://modelcontextprotocol.io) | MCP |
| [ollama.com](https://ollama.com) | Local models |
| [qdrant.tech](https://qdrant.tech) | Vector database |
| [roadmap.sh/ai-engineer](https://roadmap.sh/ai-engineer) | Learning path |
| [deeplearning.ai](https://www.deeplearning.ai) | Courses |

---

## 19. One-Page Cheat Sheet

**When you meet a new AI name, ask 3 questions:**
1. **What type is it?** Model / Library / Framework / Platform / Protocol / Infrastructure / Technique
2. **What problem does it solve?**
3. **Where does it fit in the stack?** Data → Model → Framework → Database → Deployment → Monitoring

**Super-short summary of the AI world:**

| You want to... | Use... |
|---|---|
| Chat with AI | ChatGPT, Claude, Gemini |
| Call AI from code | OpenAI / Anthropic / Google SDK |
| Run AI on your laptop | Ollama, LM Studio |
| Find and download open models | Hugging Face |
| Use AI with your own documents | RAG (LangChain/LlamaIndex + vector DB) |
| Store embeddings | pgvector, Qdrant, Chroma, Pinecone |
| Build an agent that acts | LangGraph, CrewAI, OpenAI Agents SDK |
| Connect AI to tools/data | MCP |
| Train classical ML | Scikit-learn, XGBoost |
| Train neural networks | PyTorch |
| Customize a model | Fine-tuning with LoRA (Hugging Face TRL, Unsloth) |
| Serve a model at scale | vLLM, cloud platforms |
| Monitor AI apps | LangSmith, Langfuse |
| Automate without code | n8n, Zapier, Dify |
| Understand images | OpenCV, YOLO, VLMs |
| Work with speech | Whisper (STT), ElevenLabs (TTS) |
| Write code faster | Cursor, Copilot, Claude Code |
| Stay updated | Hugging Face Papers, r/LocalLLaMA, newsletters |

---

> **Final advice:** The AI world is endless and new names appear every week. You don't need to know them all. Learn the **categories** (Part 1.4), the **core concepts** (Part 3), and one **core stack** (Part 18.3). After that, any new tool is just "another X that does Y."
