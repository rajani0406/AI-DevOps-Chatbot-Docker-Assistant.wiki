Welcome to the AI-DevOps-Chatbot-Docker-Assistant wiki!
--------------------
🧠 Goal

* 1. Build an AI chatbot that can:

* 1. Tell you how many containers exist.

* 1. Classify them: running, stopped, exited.

* 1. Show uptime / since when they’re running.

## Respond to natural queries like:

“How many containers are running?”

“List stopped containers.”

“Restart stopped containers.”
-----------------------------------------

+--------------------------------------------------+
| Streamlit Chat UI (User Input: “Restart stopped”)|
+--------------------------+-----------------------+
                           |
                           v
+--------------------------------------------------+
| FastAPI Backend                                   |
| - Docker Python SDK: list containers              |
| - AI layer: interpret question & decide action    |
| - Execute docker commands (restart, stop, etc.)   |
+--------------------------+-----------------------+
                           |
                           v
+--------------------------------------------------+
| Local Docker Engine                              |
+--------------------------------------------------+

🧩 Implementation Plan

Dependencies:

pip install fastapi uvicorn streamlit docker openai

▶️ Run Locally

Terminal 1 – Start FastAPI

cd backend
uvicorn app:app --reload


Terminal 2 – Start Chat UI

cd ui
streamlit run chat_ui.py

-------------------------------------

<h3 data-start="5499" data-end="5527">🧪 <strong data-start="5506" data-end="5527">Try These Prompts</strong></h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Prompt | Expected Response
-- | --
“How many containers do I have?” | AI summarizes count & states
“Which containers are stopped?” | Lists names in stopped/exited state
“Restart stopped containers” | Restarts them & confirms
“Show me running containers since when” | Lists uptime info

</div></div>

<h3 data-start="5863" data-end="5890">🧩 <strong data-start="5870" data-end="5890">Optional Add-ons</strong></h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Feature | Idea
-- | --
🔍 Log Analysis | Add function to read last logs and summarize via GPT
🚦 Auto-Health Check | Periodically check running containers & alert on crash
🧠 Local Model | Replace OpenAI with ollama run llama3 for full offline mode
🐍 Command Executor | Allow chatbot to run any Docker command (safely)

</div></div>
 




