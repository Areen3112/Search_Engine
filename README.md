# 🧠 GenAI Research Assistant using LangChain

An AI-powered Research Assistant built using **LangChain**, **Streamlit**, and **LLMs** that retrieves information from **Wikipedia** and **arXiv** using intelligent **tools** and **agents**. The application provides users with concise and relevant answers by dynamically selecting the appropriate information source.

---

## 🚀 Features

- 🔍 Search and retrieve information from **Wikipedia**
- 📚 Fetch research papers and summaries from **arXiv**
- 🤖 Intelligent Agent that decides which tool to use
- 🧩 Built using LangChain Agents and Tools
- 💬 Interactive Streamlit web interface
- ⚡ Fast and user-friendly experience
- 🧠 Supports natural language queries

---

## 🛠️ Tech Stack

- Python
- LangChain
- Streamlit
- OpenAI / LLM
- Wikipedia API
- arXiv API

---

## 📂 Project Structure

```
GenAI-LangChain-Research-Assistant/
│
├── app.py                 # Streamlit application
├── tools_agents.ipynb     # Development notebook for tools and agents
├── requirements.txt       # Project dependencies
├── README.md
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/Areen3112/Search_Engine.git

cd GenAI-LangChain-Research-Assistant
```

### 2. Create a virtual environment (Recommended)

Windows

```bash
python -m venv venv
venv\Scripts\activate
```

Mac/Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 Environment Variables

Create a `.env` file in the root directory.

Example:

```env
OPENAI_API_KEY=your_api_key_here
```

*(Replace with the API key of the LLM provider you are using.)*

---

## ▶️ Running the Application

```bash
streamlit run app.py
```

The application will launch in your default browser.

---

## 🧠 How It Works

1. User enters a natural language query.
2. LangChain Agent analyzes the request.
3. The agent selects the appropriate tool:
   - **Wikipedia Tool** for general knowledge.
   - **arXiv Tool** for academic research papers.
4. The selected tool retrieves relevant information.
5. The LLM generates a clean and informative response.
6. The response is displayed through the Streamlit interface.

---

## 📌 Example Queries

- What is Reinforcement Learning?
- Explain Retrieval-Augmented Generation.
- Recent papers on Vision Transformers.
- What is Quantum Computing?
- Latest research on Large Language Models.

---

## 📦 Requirements

All dependencies are listed in:

```
requirements.txt
```

Install them using:

```bash
pip install -r requirements.txt
```

---

## 🎯 Future Improvements

- Add PDF document search
- Conversation memory
- Chat history
- Multiple LLM support
- Research paper summarization
- Citation generation
- Source references
- Export responses as PDF

---

## 📸 Demo

You can deploy the application using **Streamlit Community Cloud** or any cloud platform that supports Python applications.

Run locally:

```bash
streamlit run app.py
```

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push the branch.
5. Open a Pull Request.

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Areen Joshi**

AI Engineering Student | Generative AI | LangChain | Machine Learning | Full Stack Development

---

⭐ If you found this project useful, consider giving it a star!
