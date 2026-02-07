LinkedIn AI Post Generator 🚀

An AI-powered Streamlit app that generates LinkedIn posts using Groq + LangChain + Few-shot prompting.

Features

Generate posts by topic, length, and language

Supports English & Hinglish

Uses Groq LLM (Llama 3.1) for fast generation

Few-shot examples for better writing style

Simple Streamlit UI

Tech Stack

Python

Streamlit

LangChain

Groq API

Pandas

Setup
1. Clone repo
git clone <your-repo-link>
cd linkedin-post-generator

2. Install dependencies
pip install -r requirements.txt

3. Add Groq API key

Create file:

.streamlit/secrets.toml


Add:

GROQ_API_KEY="your_api_key_here"

4. Run app
streamlit run main.py

Project Structure
main.py              # Streamlit UI
post_generator.py    # Post generation logic
llm_helper.py        # Groq LLM setup
few_shot.py          # Few-shot examples
preprocess.py        # Data processing
requirements.txt

Output

AI-generated LinkedIn posts ready to copy & publish.
