<h1>ChatBot Application</h1>

<p>A chatbot application built using <strong>Streamlit</strong> for the frontend and <strong>LangGraph</strong> for the backend.</p>

<h2>Project Structure</h2>

<pre>
ChatBot/
│
├── myenv/
├── 9_frontend.py          # Streamlit frontend
├── langgraph_backend.py   # LangGraph backend
└── README.md
</pre>

<h2>Features</h2>

<ul>
  <li><strong>Google Gemini Integration:</strong> Powered by Google's Gemini 3.5 Flash Lite model for generating intelligent responses.</li>
  <li><strong>Conversational Memory:</strong> Maintains conversation history using LangGraph's MemorySaver checkpointer.</li>
  <li><strong>Thread-based Conversations:</strong> Uses unique thread IDs to manage and isolate multiple conversation sessions.</li>
  <li><strong>Context-aware Responses:</strong> Retains previous messages within a conversation to generate contextually relevant responses.</li>
  <li><strong>State Management:</strong> Uses LangGraph's StateGraph to manage chatbot state and conversation flow.</li>
  <li><strong>Secure API Configuration:</strong> Loads API credentials from environment variables using python-dotenv.</li>
  <li><strong>Modular Architecture:</strong> Separates the Streamlit frontend from the LangGraph backend for better code organization and maintainability.</li>
</ul>
<h2>Architecture</h2>

<ul>
  <li><strong>Frontend:</strong> <code>9_frontend.py</code> – Handles the chatbot UI and user interactions using Streamlit.</li>
  <li><strong>Backend:</strong> <code>langgraph_backend.py</code> – Manages chatbot logic and conversation flow using LangGraph.</li>
</ul>

<h2>Run the Application</h2>

<p>Execute the following command from the project root directory:</p>

<pre><code>streamlit run myenv/9_frontend.py</code></pre>

<p>The chatbot will be available locally at <a href="http://localhost:8501">http://localhost:8501</a>.</p>
<img width="2788" height="1588" alt="image" src="https://github.com/user-attachments/assets/f4a2f137-dd49-4dd9-9c9b-11b18e352601" />
