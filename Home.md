# 🚀✨ Workshop: Introduction to Large Language Models (LLMs) ✨🚀  

## 🎯 Goal  
By the end of this workshop, you will:  
✅ Understand what Large Language Models (LLMs) are and how they work.  
✅ Learn how to interact with an LLM using Python in Google Colab.  
✅ Generate text and answer questions using OpenAI’s GPT API.  
✅ Gain hands-on experience in AI-powered applications.  

---

## 🤖 1. What is a Large Language Model (LLM)?  
A Large Language Model (LLM) is a type of machine learning model designed to understand and generate human-like text. It is trained on massive amounts of text data and can assist with answering questions, writing essays, summarizing information, and more!  

🔍 **Example:**  
LLMs can help you generate sentences, stories, or even entire articles based on a topic you give them!  

📌 **Real-World Example:**  
Chatbots like ChatGPT, Google Assistant, and Siri use LLMs to respond to user queries.  

---

## 🔧 2. Hands-on: Using a Pre-Trained LLM  

### 🚀 Step 1: Open Google Colab  
1️⃣ Open your browser and go to **[Google Colab](https://colab.research.google.com/)**  
2️⃣ Click **+ New notebook** to create a new Python notebook.  

---

### 💾 Step 2: Install the OpenAI Library  
```python
!pip install openai  
```  
▶ Click **Run (▶)** to install the OpenAI library.  

---

### 📚 Step 3: Import Required Libraries  
```python
import openai  
import os  
```  
▶ Click **Run (▶)** to import the required libraries.  

---

### 🧠 Step 4: Set Up API Key  
```python
openai.api_key = "your-api-key-here"  # Replace with your OpenAI API key  
```  
▶ Click **Run (▶)** to set up your API key. (API key will be provided during the workshop.)  

---

### 📝 Step 5: Generate Text Using GPT  
```python
def generate_text(prompt):
    response = openai.ChatCompletion.create(
        model="gpt-4",
        messages=[{"role": "user", "content": prompt}]
    )
    return response["choices"][0]["message"]["content"]

# Example Usage
prompt = "Write a short poem about space exploration."
print(generate_text(prompt))
```  
▶ Click **Run (▶)** to see the model generate a creative response.  

📌 **Expected Output:**  
The model will generate a poem, such as:  
*"Beyond the stars, so vast and bright,*  
*A cosmic dance of endless light.*  
*Through galaxies unknown, we soar,*  
*In search of worlds and something more..."*  

---

## 🤖 3. Using LLMs for Question Answering  

### 🧠 Step 6: Ask Questions Using GPT  
```python
def ask_question(question, context):
    response = openai.ChatCompletion.create(
        model="gpt-4",
        messages=[
            {"role": "system", "content": "You are a helpful AI assistant."},
            {"role": "user", "content": f"Context: {context}\nQuestion: {question}"}
        ]
    )
    return response["choices"][0]["message"]["content"]

# Example Usage
context = "The Sun is a star at the center of the Solar System. It provides energy for life on Earth."
question = "What is the Sun?"
print(ask_question(question, context))
```  
▶ Click **Run (▶)** to see how the model answers the question based on the given context.  

📌 **Expected Output:**  
*"The Sun is a star at the center of the Solar System, providing heat and light to Earth."*  

---

## 🎯 4. Wrap-Up & Next Steps  

🎉 **Congratulations!** You learned how to:  
✅ Use a Large Language Model (LLM) for text generation and question answering.  
✅ Get started with OpenAI’s GPT API.  
✅ Create AI-powered applications in Google Colab.  

🚀 **Next Workshop: Building AI-Powered Chatbots!** 🤖  

🎉 Keep exploring AI, and see you in the next session! 🚀  
```