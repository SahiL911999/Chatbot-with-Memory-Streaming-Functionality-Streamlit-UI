# 🤖 Chatbot with Streaming Functionality using LangGraph

A modern, interactive chatbot application built with **LangGraph**, **LangChain**, and **Streamlit** that provides real-time streaming responses using the Groq LLM API.

## ✨ Features

- **Real-time Streaming**: Experience instant, character-by-character responses as the AI generates them
- **Interactive Chat Interface**: Clean, modern Streamlit-based chat interface
- **LangGraph Workflow**: Built with LangGraph for robust conversation management
- **Groq LLM Integration**: Powered by Groq's fast Llama 3.1 8B Instant model
- **Session Memory**: Maintains conversation history throughout your session
- **Responsive Design**: Modern UI with real-time chat bubbles

## 🏗️ Architecture

This project consists of two main components:

- **Backend (`backend_langraph.py`)**: LangGraph workflow that manages the conversation state and LLM interactions
- **Frontend (`frontend_streaming.py`)**: Streamlit web interface that provides the chat UI and handles streaming responses

## 🚀 Quick Start

### Prerequisites

- Python 3.8+
- Groq API key ([Get one here](https://console.groq.com/))

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/SahiL911999/Chatbot-with-Memory-Streaming-Functionality-Streamlit-UI.git
   cd Chatbot_Streaming_Functionality
   ```

2. **Create and activate virtual environment**
   ```bash
   python -m venv myenv
   
   # On Windows
   myenv\Scripts\activate
   
   # On macOS/Linux
   source myenv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables**
   
   Create a `.env` file in the project root:
   ```env
   GROQ_API_KEY=your_actual_groq_api_key_here
   ```
   
   **⚠️ Important**: Replace `your_actual_groq_api_key_here` with your real Groq API key.

5. **Run the application**
   ```bash
   streamlit run frontend_streaming.py
   ```

6. **Open your browser**
   
   Navigate to `http://localhost:8501` to start chatting!

## 🔧 Configuration

### Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `GROQ_API_KEY` | Your Groq API key for LLM access | ✅ Yes |

### Model Configuration

The chatbot is configured to use Groq's `llama-3.1-8b-instant` model by default. You can modify this in `backend_langraph.py`:

```python
llm = ChatGroq(
    model='llama-3.1-8b-instant',  # Change this to use different models
    groq_api_key=groq_api_key
)
```

## 📁 Project Structure

```
Chatbot_Streaming_Functionality/
├── backend_langraph.py      # LangGraph workflow and LLM integration
├── frontend_streaming.py    # Streamlit web interface
├── requirements.txt         # Python dependencies
├── README.md               # This file
├── .env                    # Environment variables (create this)
└── myenv/                 # Virtual environment directory
```

## 🎯 How It Works

1. **User Input**: User types a message in the Streamlit chat interface
2. **Message Processing**: The input is sent to the LangGraph backend
3. **LLM Generation**: Groq's LLM processes the message and generates a response
4. **Streaming Response**: The response is streamed back to the frontend in real-time
5. **Conversation History**: Messages are stored in session state for context

## 🛠️ Customization

### Adding New Nodes to the Graph

You can extend the LangGraph workflow by adding new nodes:

```python
def custom_node(state: ChatState):
    # Your custom logic here
    return {"messages": [new_message]}

# Add to the graph
graph.add_node("custom_node", custom_node)
graph.add_edge("chat_node", "custom_node")
graph.add_edge("custom_node", END)
```

### Modifying the Chat Interface

The Streamlit frontend can be customized by modifying `frontend_streaming.py`:

- Change the chat input placeholder
- Modify the message display format
- Add new UI elements like buttons or sliders

## 🐛 Troubleshooting

### Common Issues

1. **API Key Error**
   ```
   GROQ_API_KEY not found. Please set your Groq API key in environment variables
   ```
   **Solution**: Ensure your `.env` file contains the correct API key and is in the project root.

2. **Import Errors**
   ```
   ModuleNotFoundError: No module named 'langgraph'
   ```
   **Solution**: Activate your virtual environment and reinstall dependencies.

3. **Streamlit Connection Issues**
   ```
   Connection refused on port 8501
   ```
   **Solution**: Check if another process is using the port or try a different port with `streamlit run frontend_streaming.py --server.port 8502`

## 📚 Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| `streamlit` | Latest | Web interface framework |
| `langgraph` | Latest | Workflow orchestration |
| `langchain` | Latest | LLM framework |
| `langchain-core` | Latest | Core LangChain components |
| `langchain-groq` | Latest | Groq LLM integration |
| `python-dotenv` | Latest | Environment variable management |
| `groq` | Latest | Groq API client |

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [LangGraph](https://github.com/langchain-ai/langgraph) for workflow orchestration
- [LangChain](https://github.com/langchain-ai/langchain) for LLM framework
- [Streamlit](https://streamlit.io/) for the web interface
- [Groq](https://groq.com/) for fast LLM inference

## 📞 Support

If you encounter any issues or have questions:

1. Check the [troubleshooting section](#-troubleshooting)
2. Search existing [GitHub issues](https://github.com/your-username/your-repo/issues)
3. Create a new issue with detailed information about your problem

---

**Happy Chatting! 🎉**
