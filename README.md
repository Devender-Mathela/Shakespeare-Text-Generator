🎭 Shakespeare Text Generator using Transformers

A Deep Learning and NLP project that generates Shakespeare-style text using a Transformer-based neural network architecture. The model learns language patterns, sentence structure, and contextual relationships from Shakespeare’s writings to generate human-like text.

📌 Project Overview

This project implements a Transformer-based Language Model trained on Shakespeare text data for autoregressive text generation. The model predicts the next character/word in a sequence and generates coherent Shakespeare-like text using self-attention mechanisms.

The project demonstrates:

Natural Language Processing (NLP)
Transformer Architecture
Self-Attention Mechanism
Sequence Modeling
Deep Learning for Text Generation
🚀 Features
Transformer-based text generation
Self-attention implementation
Token embedding and positional encoding
Shakespeare-style sentence generation
Training and inference pipeline
Configurable hyperparameters
PyTorch implementation
🛠️ Tech Stack
Python
PyTorch
NumPy
Matplotlib
Jupyter Notebook / Google Colab
VS Code
📂 Dataset

The model is trained on the Tiny Shakespeare Dataset containing Shakespeare’s plays and dialogues.

Dataset includes:

Plays
Conversations
Poems
Character dialogues

Commonly used for NLP and language modeling tasks.

⚙️ Deep Learning Concepts Used
Transformers
Multi-Head Self Attention
Positional Encoding
Feed Forward Neural Networks
Layer Normalization
Residual Connections
Tokenization
Next Token Prediction
📁 Project Structure
Shakespeare-Text-Generator/
│
├── data/
│   └── input.txt
│
├── models/
│   └── transformer_model.py
│
├── outputs/
│   └── generated_text.txt
│
├── README.md
└── assets/
🔧 Installation

Clone the repository:

git clone https://github.com/your-username/Shakespeare-Text-Generator.git

Move into the project directory:

cd Shakespeare-Text-Generator

Install dependencies:

pip install -r requirements.txt
▶️ Train the Model

Run the training script:

python train.py

The model will begin training on Shakespeare text data.

✨ Generate Text

Run the generation script:

python generate.py

Example generated output:

ROMEO:
What light beyond the stars appears tonight,
And speaks the words of love through silent air.
💡 How It Works
Load Shakespeare dataset
Preprocess and tokenize text
Convert text into sequences
Train Transformer model
Learn contextual relationships using attention
Generate text autoregressively
🧠 Transformer Architecture

The model includes:

Token Embeddings
Positional Encoding
Multi-Head Attention
Feed Forward Layers
Layer Normalization
Residual Connections

The Transformer predicts the next token in a sequence and generates text one token at a time.

📊 Model Workflow
Input Text
     ↓
Tokenization
     ↓
Embeddings + Positional Encoding
     ↓
Transformer Blocks
     ↓
Next Token Prediction
     ↓
Generated Shakespeare Text
📈 Results
Successfully generated Shakespeare-style text
Learned sentence structure and language patterns
Produced coherent sequential text generation
Improved understanding of Transformer architecture and NLP workflows
📸 Screenshots

Add your project screenshots here.

Training Process
![Training](assets/training.png)
Generated Text Output
![Output](assets/output.png)

📚 Learning Outcomes

Through this project, I learned:

Transformer architecture fundamentals
Attention mechanisms
NLP preprocessing
Deep learning model training
Sequence generation techniques
PyTorch implementation of language models
🔮 Future Improvements
Implement GPT-style decoder architecture
Train on larger datasets
Add beam search decoding
Deploy using Streamlit or Gradio
Improve text coherence using larger models
👨‍💻 Author

Deepu Mathela

GitHub: https://github.com/Devender-Mathela
📄 License

This project is licensed under the MIT License.