# 🤖 Transformer Chatbot (DialoGPT)

This is a simple console-based chatbot built using **Hugging Face Transformers** and **PyTorch**.  
It uses Microsoft’s **DialoGPT-medium** model — a conversational version of GPT-2 fine-tuned for dialogue.

---

## 📚 Features
- Built using the `transformers` library  
- Conversational memory (remembers previous turns)  
- Works on both **CPU** and **GPU (CUDA)**  
- Can run **offline** once the model is downloaded  
- Lightweight and easy to extend for your own use cases  

---

## 🧠 Model Used
**[microsoft/DialoGPT-medium](https://huggingface.co/microsoft/DialoGPT-medium)**  
A medium-sized (345M parameters) conversational model based on GPT-2, fine-tuned for dialogue generation.

---

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/transformer-chatbot.git
   cd transformer-chatbot
🚀 Usage

Run the chatbot:

python chat.py


Sample conversation:

Loading model microsoft/DialoGPT-medium on cpu...
Chatbot ready! Type 'exit' or 'quit' to stop.
You: Hello!
Bot: Hi there!
You: How are you?
Bot: I'm doing great, how about you?
You: quit

⚙️ How It Works

User input is tokenized and fed to the model.

The model generates the next response tokens.

The chatbot maintains a conversation history so it can respond contextually.

💡 Tips

Use "microsoft/DialoGPT-small" for faster load time.

Once the model is downloaded, it runs completely offline.

You can switch models by changing:

MODEL_NAME = "microsoft/DialoGPT-medium"


to any other Hugging Face conversational model.
