# 🤖 AI Financial Agent — Multi-Agent System with Groq + Phidata

A powerful **multi-agent AI system** that provides real-time financial insights, analyst recommendations, and the latest market news — all through a sleek web playground interface.

---

## 🚀 Demo Screenshots

| Compare Stocks                 | Analyst Table                | Latest News                |
| ------------------------------ | ---------------------------- | -------------------------- |
| ![Compare](screenshots/f1.png) | ![Table](screenshots/f2.png) | ![News](screenshots/f.png) |

---

## ✨ Features

- 📈 **Real-time stock prices** via YFinance
- 🧠 **Analyst recommendations** with Strong Buy/Buy/Hold/Sell breakdown
- 📰 **Latest company news** fetched live
- 🔍 **Web search** powered by DuckDuckGo
- ⚡ **Ultra-fast inference** using Groq's LLaMA 3.1
- 🖥️ **Interactive Playground UI** via Phidata

---

## 🏗️ Architecture

```
User Query
    │
    ▼
Multi AI Agent (Coordinator)
    ├── 🔍 Web Search Agent  ──► DuckDuckGo
    └── 💹 Finance AI Agent  ──► YFinance Tools
                                    ├── Stock Price
                                    ├── Analyst Recommendations
                                    ├── Stock Fundamentals
                                    └── Company News
```

---

## 🛠️ Tech Stack

| Technology                                     | Purpose                   |
| ---------------------------------------------- | ------------------------- |
| [Phidata](https://phidata.app)                 | Multi-agent framework     |
| [Groq](https://groq.com)                       | LLM inference (LLaMA 3.1) |
| [YFinance](https://pypi.org/project/yfinance/) | Financial data            |
| [DuckDuckGo](https://pypi.org/project/ddgs/)   | Web search                |
| [FastAPI](https://fastapi.tiangolo.com/)       | Playground backend        |

---

## ⚙️ Setup & Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/ai-financial-agent.git
cd ai-financial-agent
```

### 2. Install dependencies

```bash
pip install phidata groq yfinance duckduckgo-search ddgs python-dotenv python-multipart
```

### 3. Get your FREE Groq API Key

- Go to [console.groq.com](https://console.groq.com)
- Sign in → API Keys → Create API Key

### 4. Set up environment variables

Create a `.env` file in the root directory:

```
GROQ_API_KEY=your_groq_api_key_here
PHI_API_KEY=your_phi_api_key_here
```

### 5. Run the Financial Agent (Terminal)

```bash
python financial_agent.py
```

### 6. Run the Playground (Browser UI)

```bash
python playground.py
```

---

## 🖥️ How to Use the Playground

> ⚠️ Make sure `python playground.py` is **running in the terminal** before opening the UI

1. Run `python playground.py` in your terminal
2. Go to [phidata.app/playground](https://phidata.app/playground)
3. On the **right side**, set the **Endpoint** to `localhost:7777`
4. Click the **refresh icon** next to the endpoint
5. A browser popup will appear saying **"www.phidata.app wants to access other apps"** — click **Allow**
6. Under **Agent**, select either:
   - 💹 `Finance AI Agent` — for stock prices, recommendations, fundamentals
   - 🔍 `Web Search Agent` — for latest news and web search
7. Type your query in the chat box and hit **Enter**!

---

## 💬 Example Queries

```
"What is the current stock price of TSLA?"
"Summarize analyst recommendations for NVDA"
"Compare Tesla and Nvidia and provide analyst recommendations"
"What are the latest news for AAPL?"
"Show stock fundamentals for MSFT"
```

---

## 📁 Project Structure

```
ai-financial-agent/
│
├── financial_agent.py      # Multi-agent terminal version
├── playground.py           # Interactive web UI version
├── .env                    # API keys (not committed to GitHub)
├── .gitignore
├── requirements.txt
├── screenshots/
│   ├── f1.png
│   ├── f2.png
│   └── f.png
└── README.md
```

---

## 📦 Requirements

```
phidata
groq
yfinance
duckduckgo-search
ddgs
python-dotenv
python-multipart
```

> Save this as `requirements.txt` and install with `pip install -r requirements.txt`

## 🙋‍♀️ Author

**Anushka Nawale**

- GitHub: [Anushka-Nawale](https://github.com/Anushka-Nawale)
