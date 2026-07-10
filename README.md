# 🧮 AI with Calculator Tool (Function Calling)

This project is part of my **AI Engineering learning journey**, where I'm building hands-on AI applications to strengthen my understanding of **LLMs, AI Agents, RAG, LangChain, LangGraph, and Agentic AI**.

## 🤔 Why I Built This

Large Language Models (LLMs) are excellent at understanding and generating natural language, but they are **not deterministic calculators**. They predict the next most likely token, which means they can produce incorrect answers for arithmetic.

To solve this, I built an AI application that uses **Function Calling (Tool Calling)**. Instead of attempting mathematical calculations itself, the LLM intelligently decides when to invoke a Python calculator function, receives the exact result, and then generates a natural-language response.

This project helped me understand one of the fundamental concepts behind modern AI agents—**allowing LLMs to interact with external tools instead of relying solely on their internal knowledge.**

---

## 🧠 How It Works

The application follows a simple Function Calling workflow:

1. The user asks a question.
2. The application sends the question along with the available tool definitions to the Groq LLM.
3. The LLM decides whether it can answer directly or needs to call a tool.
4. If a calculator is required, my Python code executes the function.
5. The calculation result is sent back to the LLM.
6. Finally, the LLM generates a complete, user-friendly response using the real result.

---

## ⚙️ Features

* 🧮 Uses a real Python calculator function for mathematical computations.
* 🧠 Answers general knowledge questions without calling unnecessary tools.
* 🔀 Handles mixed queries such as:

  * *"What is 847 × 392, and what is the capital of France?"*
* 🛡️ Implements input validation to allow only mathematical expressions, preventing arbitrary code execution.

---

## 🛠️ Tech Stack

* **Python**
* **Groq API (Llama 3.3 70B Versatile)**
* **Function Calling / Tool Calling**
* **Streamlit**
* **python-dotenv**

---

## 🚀 Getting Started

```bash
git clone https://github.com/<your-github>/AI-with-Calculator-Tool.git

cd AI-with-Calculator-Tool

python -m venv .venv

# Windows
.venv\Scripts\activate

# Linux / macOS
source .venv/bin/activate

pip install -r requirements.txt

# Add your GROQ_API_KEY inside a .env file

streamlit run app.py
```

---

## 💡 Key Learnings

Through this project, I learned:

* LLMs are designed for reasoning and language generation, not precise arithmetic.
* Function Calling enables an LLM to interact with external Python functions whenever specialized capabilities are needed.
* The LLM determines **when** a tool should be invoked based solely on the tool's description and schema.
* Tool Calling follows a structured workflow:

  * User Request → LLM → Tool Execution → LLM → Final Response
* Secure tool design is important. Although Python's `eval()` can execute expressions, restricting inputs to only valid mathematical characters significantly reduces security risks. In production systems, safer alternatives such as `ast` parsing are recommended.

---

## 📂 Project Structure

```text
AI-with-Calculator-Tool/
│
├── app.py              # Main application
├── calculator.py       # Calculator tool
├── requirements.txt
├── .env
└── README.md
```

---

## 🎯 Future Improvements

* Support multiple tools within the same application.
* Add a Web Search Tool for live information retrieval.
* Integrate weather, currency conversion, and date/time tools.
* Extend the project into a multi-tool AI Agent using LangGraph.

---


🏗️ Architecture

                               +----------------------+
                               |        User          |
                               +----------+-----------+
                                          |
                                          v
                              +------------------------+
                              |     Streamlit UI       |
                              +-----------+------------+
                                          |
                                          v
                              +------------------------+
                              |    app.py (ask_ai)     |
                              +-----------+------------+
                                          |
                                          v
                              +------------------------+
                              |   Groq LLM (Llama 3.3) |
                              |  Function Calling API  |
                              +-----+-------------+----+
                                    |             |
                           No Tool  |             | Tool Required
                                    |             |
                                    v             v
                           +---------------+   +----------------------+
                           | Direct Answer |   | calculator.py        |
                           |               |   | calculate() Function |
                           +-------+-------+   +----------+-----------+
                                   |                      |
                                   |                      v
                                   |            +----------------------+
                                   |            | Mathematical Result  |
                                   |            +----------+-----------+
                                   |                      |
                                   +----------------------+
                                          |
                                          v
                              +------------------------+
                              |  Final LLM Response    |
                              +-----------+------------+
                                          |
                                          v
                                    +-----------+
                                    |   User    |
                                    +-----------+

📌 Function Calling Workflow
User Question
      │
      ▼
Send Prompt + Tool Definition
      │
      ▼
Groq LLM
      │
      ├───────────────► No Tool Needed
      │                     │
      │                     ▼
      │              Direct Response
      │
      ▼
Tool Required
      │
      ▼
calculator.py
      │
      ▼
Execute calculate()
      │
      ▼
Return Result
      │
      ▼
Send Result Back to LLM
      │
      ▼
Generate Natural Language Response
      │
      ▼
User

📂 sequence diagram

User          Streamlit        Groq LLM        Calculator
 |                |                |                |
 |--Question----->|                |                |
 |                |----Prompt----->|                |
 |                |                |                |
 |                |<--Tool Call----|                |
 |                |                |                |
 |                |--------------->| calculate()    |
 |                |                |--------------->|
 |                |                |<---------------|
 |                |----Result----->|                |
 |                |<---Answer------|                |
 |<-----Answer----|                |                |


## 👨‍💻 About Me

I'm **Asif Ahmad**, a Software Engineer with 8+ years of experience in Python, FastAPI, Microservices, Data Engineering, and Generative AI. I'm actively building real-world AI projects to deepen my expertise in LLMs, RAG, AI Agents, LangChain, LangGraph, and Agentic AI systems while sharing my learning journey through hands-on implementations.


