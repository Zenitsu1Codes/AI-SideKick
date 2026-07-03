# 🤖 SideKick AI – Browser Automation Assistant

SideKick AI is an intelligent browser assistant built with **LangGraph**, **LangChain**, **Playwright**, and **Groq LLM**. It can browse websites, interact with web pages, maintain conversation memory, and answer user queries using live information from the internet.

The project demonstrates how modern AI agents can combine reasoning, browser automation, and tool calling to complete real-world tasks instead of relying solely on pretrained knowledge.

---

# ✨ Features

* 🌐 Browse the web using Playwright
* 🤖 AI-powered reasoning with Groq LLM
* 🧠 Built using LangGraph agent workflows
* 💬 Interactive Gradio chat interface
* 📝 Persistent conversation memory
* 🛠 Tool calling for browser actions
* ⚡ Fast inference with Groq
* 🔄 Multi-turn conversations with context retention

---

# 🛠 Tech Stack

* Python
* LangGraph
* LangChain
* Groq API
* Playwright
* Gradio
* Pydantic
* Python Dotenv
* Nest AsyncIO

---

# 📂 Project Structure

```text
SideKick/
│
├── SideKick.ipynb
├── requirements.txt
├── .env
└── README.md
```

---

# 🧠 Architecture

```text
                 User
                   │
                   ▼
          Gradio Chat Interface
                   │
                   ▼
            LangGraph Agent
                   │
        ┌──────────┴──────────┐
        ▼                     ▼
   Groq LLM            Browser Tools
                             │
                             ▼
                    Playwright Browser
                             │
                             ▼
                  Browse • Click • Read
                             │
                             ▼
                     AI Response
```

---

# 🚀 Features in Detail

### 🌍 Live Browser Interaction

Instead of relying only on model knowledge, SideKick opens a real browser using Playwright to gather up-to-date information.

### 🧠 Stateful Conversations

The assistant maintains conversation history using LangGraph memory, allowing natural follow-up questions.

### 🛠 Tool-Based AI

The agent automatically decides when to use browser tools to:

* Open webpages
* Navigate websites
* Read page content
* Extract information
* Continue reasoning

---

# ⚙️ Installation

Clone the repository.

```bash
git clone https://github.com/Zenitsu1Codes/AI-SideKick.git

cd SideKick
```

Install dependencies.

```bash
pip install -r requirements.txt
```

Install Playwright browsers.

```bash
playwright install
```

---

# 🔑 Environment Variables

Create a `.env` file in the project root.

```env
GROQ_API_KEY=your_groq_api_key
```

---

# ▶️ Usage

Launch the notebook and start chatting with the assistant.

Example prompts:

* Research the latest AI trends.
* Open the LangGraph documentation.
* Compare GPT-4 and Llama 3.
* Visit a company website and summarize it.
* Explain the content of this webpage.

---

# 📚 Learning Outcomes

This project demonstrates:

* Agentic AI
* LangGraph workflows
* Browser automation
* Tool Calling
* AI memory management
* Prompt engineering
* Interactive AI applications
* Playwright integration
* LLM orchestration

---

# 🔮 Future Improvements

* Multi-agent collaboration
* Web search integration
* PDF report generation
* Screenshot capture
* Voice assistant support
* Streamed responses
* FastAPI deployment
* Authentication and user sessions
* Citation and source tracking

---

# 👨‍💻 Author

**Harsh Asarsa**

AI • Python • Machine Learning • Agentic AI • Browser Automation

If you found this project helpful, consider giving it a ⭐ on GitHub.
