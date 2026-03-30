# 🎬 Movie Recommendation Agent with Persistent Memory

A hands-on beginner lab that teaches you how to build an AI agent that **remembers your movie preferences across sessions** using **AWS AgentCore Memory** and **Strands Agents**.

---

## What You'll Build

A conversational movie recommendation assistant that:

- Chats with you about movies you love (and hate)
- Automatically saves your preferences after every conversation
- Picks up right where you left off in a new session — without you repeating yourself
- Searches the web for up-to-date movie information using DuckDuckGo

---

## Architecture

```
Your Message ──▶ Strands Agent ──▶ Amazon Bedrock (Nova Lite)
                      │                      │
                      │               Generates response
                      │
                      ▼
             AgentCore Memory (AWS)
                      │
           ┌──────────┴──────────┐
           │                     │
      Save Q+A after        Load preferences
      each chat turn         at agent startup
```

### Key Components

| Component | Role |
|:---|:---|
| **Strands Agents** | Agent framework that manages conversation flow and tool calling |
| **Amazon Bedrock** | Hosts the language model (Amazon Nova Lite) |
| **AWS AgentCore Memory** | Stores and retrieves user preferences across sessions |
| **Hooks** | Auto-trigger code that saves/loads memory — no manual calls needed |
| **DuckDuckGo Search** | Live web search tool the agent calls autonomously |

---

## Lab Structure

The lab is split into **8 clear steps** inside the notebook:

| Step | What You Do |
|:---|:---|
| **Step 1** | Install packages and set up the environment |
| **Step 2** | Create the AgentCore Memory resource (run once) |
| **Step 3** | Build the memory hook provider (auto save/load) |
| **Step 4** | Create the movie search tool |
| **Step 5** | Build and configure the agent |
| **Step 6** | Session 1 — chat and build up your preferences |
| **Step 7** | Inspect what was saved in memory |
| **Step 8** | Session 2 — prove the agent remembers you |

---

## Prerequisites

Before running the lab, make sure you have:

- Python **3.10 or newer**
- An **AWS account** with the following permissions:
  - Amazon Bedrock model access (Amazon Nova Lite in `us-east-1`)
  - AWS AgentCore Memory (create, read, write)
- AWS credentials configured locally or via IAM role (SageMaker Studio, EC2, etc.)

---

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/<your-org>/movie-agent-lab.git
cd movie-agent-lab
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

> **SageMaker Studio users:** The notebook handles this automatically using an
> isolated virtual environment at `/tmp/agentcore_env`. Just run the first cell.

### 3. Open the notebook

```bash
jupyter notebook movie-agent.ipynb
```

Or open it directly inside **SageMaker Studio**.

### 4. Run cells in order

Work through the notebook top to bottom, one cell at a time.
Each step has a markdown explanation followed by the code cell.

---

## Repository Structure

```
movie-agent-lab/
├── movie-agent.ipynb        # Main lab notebook (annotated, beginner-friendly)
├── requirements.txt         # Python dependencies
└── README.md                # This file
```

---

## Dependencies

```
boto3                  # AWS SDK for Python
strands-agents         # Agent framework
strands-agents-tools   # Built-in tools for Strands
ddgs                   # DuckDuckGo search (no API key needed)
bedrock-agentcore      # AWS AgentCore Memory client
```

---

## How the Memory Works

AgentCore Memory stores two layers of data:

```
Layer 1 — Short-term (Raw Events)
  Raw conversation pairs saved after every chat turn.
  e.g.  USER: "I love sci-fi by Nolan"
        ASSISTANT: "Great taste! Here are some recommendations..."

         ⬇  processed asynchronously (~30–60 seconds)

Layer 2 — Long-term (Extracted Preferences)
  Compact facts extracted from the raw conversations.
  e.g.  "Loves sci-fi movies, especially by Christopher Nolan"
        "Inception and Interstellar are all-time favourites"
        "Dislikes complex time-travel movies like Tenet"
```

When a new session starts, the agent loads **Layer 2** into the system prompt
so the LLM immediately knows your tastes — no need to repeat yourself.

---

## Key Concepts Covered

| Concept | What You Learn |
|:---|:---|
| **Virtual Environment** | Isolating packages to avoid conflicts in SageMaker Studio |
| **AgentCore Memory** | AWS service for persistent agent memory |
| **USER_PREFERENCE Strategy** | Auto-extracts preference facts from raw conversations |
| **Hooks** | Event-driven code (`AgentInitializedEvent`, `AfterInvocationEvent`) |
| **actor_id vs session_id** | Same actor = same preferences; new session = fresh conversation |
| **@tool decorator** | Turning a Python function into an agent-callable tool |

---

## Expected Output (Session 2 memory test)

After completing Session 1 and starting Session 2 with a fresh agent instance,
you should see:

```
INFO - ✅ Loaded 4 movie preferences
INFO - ✅ Movie agent created with memory!

You: Hey! Can you recommend me a movie?
Agent: Based on your love of Christopher Nolan's complex storytelling and films
       like Inception, Interstellar, and Blade Runner 2049, I'd recommend...

You: What about a complex time travel movie for tonight?
Agent: Given that you've mentioned disliking movies like Tenet, I'd suggest
       something different — perhaps Arrival by Denis Villeneuve...
```

---

## Troubleshooting

| Issue | Fix |
|:---|:---|
| `bedrock-agentcore-control : ❌` | Delete `/tmp/agentcore_env` and re-run Cell 1 |
| `No preferences extracted yet` | Wait 60 seconds — extraction is async. Re-run the inspect cell. |
| `RatelimitException` from DuckDuckGo | Wait a few seconds and retry |
| `ValidationException: already exists` | Normal — the notebook reuses the existing memory resource |
| `AccessDeniedException` | Check your AWS IAM permissions for Bedrock and AgentCore |

---

## Next Steps

Once you have completed the lab, here are some ways to extend it:

- **Add more tools** — integrate a real movie database (TMDB API) or a streaming availability checker
- **Add a SEMANTIC strategy** — store summaries of specific movie discussions, not just preferences
- **Build a chat UI** — use Gradio or Streamlit for a proper interactive interface
- **Deploy to production** — use `movie_agent_runtime.py` to host the agent on AgentCore Runtime as a live API

---

## License

This lab is provided for educational purposes as part of the **K21 Academy AWS AI/ML Program**.
