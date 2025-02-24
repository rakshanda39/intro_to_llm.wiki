<html>
<body>
<!--StartFragment--><html><head></head><body><h2>🚀✨ Workshop: Introduction to Large Language Models (LLMs) ✨🚀</h2>
<h3>📌 <strong>Overview</strong></h3>
<p>Welcome to this hands-on workshop on <strong>Large Language Models (LLMs)!</strong> In this session, you will:</p>
<ul>
<li>Learn what LLMs are and how they work</li>
<li>Explore how to use LLMs to generate text and answer questions</li>
<li>Work with <strong>Google Colab</strong> and <strong>Hugging Face API</strong> to run your own LLMs</li>
</ul>
<hr>
<h3>🎯 <strong>Goals</strong></h3>
<p>By the end of this workshop, you will:</p>
<ul>
<li>Understand the basics of Large Language Models</li>
<li>Learn how to set up and use LLMs in Google Colab</li>
<li>Experiment with different LLMs for text generation and question answering</li>
<li>Discuss the ethical implications of AI-generated content</li>
</ul>
<hr>
<h3>🛠 <strong>Setup: Google Colab &amp; Hugging Face API Key</strong></h3>
<p>Before we begin, follow these steps to set up your environment:</p>
<ol>
<li><strong>Open Google Colab</strong>: <a href="https://colab.research.google.com/">Click here</a></li>
<li><strong>Install the Required Libraries</strong>: Run the following code in a new Colab cell:</li>
</ol>
<pre><code class="language-python">!pip install transformers
!pip install torch
!pip install datasets
</code></pre>
<ol start="3">
<li>
<p><strong>Get Your <a href="https://huggingface.co/">Hugging Face</a> API Key</strong>:</p>
<ul>
<li>Go to <a href="https://huggingface.co/">Hugging Face</a></li>
<li>Sign up or log in</li>
<li>Click on your profile &gt; Settings &gt; Access Tokens</li>
<li>Create a new token (Select Read access)</li>
</ul>
</li>
<li>
<p><strong>Login to Hugging Face in Colab</strong>:</p>
</li>
</ol>
<pre><code class="language-python">from huggingface_hub import login
login("your_huggingface_api_key_here")
</code></pre>
<hr>
<h3>🔍 <strong>Steps to Use a Pretrained LLM</strong></h3>
<h4><strong>1. Generate Text Using LLMs</strong></h4>
<ol>
<li><strong>Load a text generation model</strong>:</li>
</ol>
<pre><code class="language-python">from transformers import pipeline

# Load a text generation pipeline
generator = pipeline("text-generation", model="gpt2")
</code></pre>
<ol start="2">
<li><strong>Provide a prompt and generate text</strong>:</li>
</ol>
<pre><code class="language-python"># Provide a prompt
prompt = "Once upon a time, in a world powered by AI,"

# Generate text
output = generator(prompt, max_length=50, num_return_sequences=1)
print(output[0]['generated_text'])
</code></pre>
<ol start="3">
<li>
<p><strong>Experiment with Different Models</strong>:
Try using different models from Hugging Face, such as:</p>
<ul>
<li><code inline="">facebook/opt-1.3b</code></li>
<li><code inline="">EleutherAI/gpt-neo-2.7B</code></li>
<li><code inline="">bigscience/bloom-560m</code></li>
</ul>
<p>Change the <code inline="">model=</code> parameter in the code and see how outputs differ!</p>
</li>
</ol>
<h4><strong>2. Use LLMs for Question Answering</strong></h4>
<ol>
<li><strong>Load a question-answering model</strong>:</li>
</ol>
<pre><code class="language-python"># Load a question-answering pipeline
qa_pipeline = pipeline("question-answering", model="distilbert-base-cased-distilled-squad")
</code></pre>
<ol start="2">
<li><strong>Ask a question based on context</strong>:</li>
</ol>
<pre><code class="language-python"># Define the context
context = "Hugging Face is a company based in New York that develops machine learning models."

# Define the question
question = "Where is Hugging Face based?"

# Get the answer from the model
result = qa_pipeline(question=question, context=context)
print(result['answer'])
</code></pre>
<h4><strong>Expected Output</strong>:</h4>
<p>When the code is run, it will output the following answer:</p>
<pre><code class="language-text">New York
</code></pre>
<ol start="3">
<li><strong>Try Different Contexts &amp; Questions</strong>:
<ul>
<li>Change the context and question values to test different queries.</li>
<li>Experiment with different models like <code inline="">bert-large-uncased-whole-word-masking-finetuned-squad</code>.</li>
</ul>
</li>
</ol>
<hr>
<h3>🚀 <strong>Interactive Question-Answering</strong></h3>
<p>You can also interact with the model by entering your own questions. Here's how to do that:</p>
<pre><code class="language-python"># Define the context
context = "Hugging Face is a company based in New York that develops machine learning models."

# Ask the user for their question
question = input("Please enter your question: ")

# Get the answer from the model
result = qa_pipeline(question=question, context=context)

# Output the answer
print(f"Answer: {result['answer']}")
</code></pre>
<h4><strong>Expected Output</strong>:</h4>
<p>When you run this, the system will prompt you to enter your own question. For example:</p>
<pre><code class="language-text">Please enter your question: Where is Hugging Face based?
Answer: New York
</code></pre>
<p>If you change the question, you might see something like:</p>
<pre><code class="language-text">Please enter your question: Who is the CEO of Hugging Face?
Answer: The model might not be able to answer this question accurately because the context doesn't provide this information.
</code></pre>
<hr>
<h3>📢 <strong>Discussion &amp; Next Steps</strong></h3>
<ul>
<li>How do LLMs generate text and answer questions?</li>
<li>What are some ethical concerns of AI-generated content?</li>
<li>How can we use LLMs responsibly?</li>
</ul>
<p>Let's explore these ideas together! 🚀</p>
<hr>
<h3><strong>Changes Made and Descriptions</strong></h3>

Change | Description
-- | --
Table of Contents Removed | The original table of contents was removed and replaced with a more concise structure specific to Hugging Face and the core content of the workshop.
OpenAI API changed to Hugging Face | The focus shifted from using OpenAI's models to Hugging Face's models. The setup, code examples, and references are now based on Hugging Face.
Code Setup for Hugging Face API Key | The setup instructions were updated to use Hugging Face’s API instead of OpenAI’s. Steps include installing the necessary libraries and logging in to Hugging Face through Google Colab.
Pretrained Model Examples Updated | The code examples now use Hugging Face’s gpt2 and other models like facebook/opt-1.3b, EleutherAI/gpt-neo-2.7B, and bigscience/bloom-560m instead of OpenAI models.
Question Answering Pipeline with Hugging Face | The original question-answering section was updated to use Hugging Face’s distilbert-base-cased-distilled-squad model, with the relevant code and context provided.
Interactive Q&A Updated | The interactive Q&A example was updated to use Hugging Face’s question-answering pipeline, where users can input their own questions and receive answers based on context.
Ethical Discussions Focused on AI Content | Emphasized discussions on ethical concerns regarding AI-generated content, without direct references to OpenAI’s models, but rather in the context of using Hugging Face models.
Clarified Experimentation with Models | Encouraged participants to try different models on Hugging Face’s platform (e.g., gpt-neo-2.7B, opt-1.3b) for generating text, showcasing the variety of models available.

</body></html><!--EndFragment-->
</body>
</html>## 🚀✨ Workshop: Introduction to Large Language Models (LLMs) ✨🚀

### 📌 **Overview**
Welcome to this hands-on workshop on **Large Language Models (LLMs)!** In this session, you will:
- Learn what LLMs are and how they work
- Explore how to use LLMs to generate text and answer questions
- Work with **Google Colab** and **Hugging Face API** to run your own LLMs

---

### 🎯 **Goals**
By the end of this workshop, you will:
- Understand the basics of Large Language Models
- Learn how to set up and use LLMs in Google Colab
- Experiment with different LLMs for text generation and question answering
- Discuss the ethical implications of AI-generated content

---

### 🛠 **Setup: Google Colab & Hugging Face API Key**

Before we begin, follow these steps to set up your environment:

1. **Open Google Colab**: [[Click here](https://colab.research.google.com/)](https://colab.research.google.com/)
2. **Install the Required Libraries**: Run the following code in a new Colab cell:

```python
!pip install transformers
!pip install torch
!pip install datasets
```

3. **Get Your [[Hugging Face](https://huggingface.co/)](https://huggingface.co/) API Key**:
   - Go to [[Hugging Face](https://huggingface.co/)](https://huggingface.co/)
   - Sign up or log in
   - Click on your profile > Settings > Access Tokens
   - Create a new token (Select Read access)

4. **Login to Hugging Face in Colab**:

```python
from huggingface_hub import login
login("your_huggingface_api_key_here")
```

---

### 🔍 **Steps to Use a Pretrained LLM**

#### **1. Generate Text Using LLMs**

1. **Load a text generation model**:

```python
from transformers import pipeline

# Load a text generation pipeline
generator = pipeline("text-generation", model="gpt2")
```

2. **Provide a prompt and generate text**:

```python
# Provide a prompt
prompt = "Once upon a time, in a world powered by AI,"

# Generate text
output = generator(prompt, max_length=50, num_return_sequences=1)
print(output[0]['generated_text'])
```

3. **Experiment with Different Models**:
   Try using different models from Hugging Face, such as:
   - `facebook/opt-1.3b`
   - `EleutherAI/gpt-neo-2.7B`
   - `bigscience/bloom-560m`

   Change the `model=` parameter in the code and see how outputs differ!

#### **2. Use LLMs for Question Answering**

1. **Load a question-answering model**:

```python
# Load a question-answering pipeline
qa_pipeline = pipeline("question-answering", model="distilbert-base-cased-distilled-squad")
```

2. **Ask a question based on context**:

```python
# Define the context
context = "Hugging Face is a company based in New York that develops machine learning models."

# Define the question
question = "Where is Hugging Face based?"

# Get the answer from the model
result = qa_pipeline(question=question, context=context)
print(result['answer'])
```

#### **Expected Output**:
When the code is run, it will output the following answer:

```text
New York
```

3. **Try Different Contexts & Questions**:
   - Change the context and question values to test different queries.
   - Experiment with different models like `bert-large-uncased-whole-word-masking-finetuned-squad`.

---

### 🚀 **Interactive Question-Answering**

You can also interact with the model by entering your own questions. Here's how to do that:

```python
# Define the context
context = "Hugging Face is a company based in New York that develops machine learning models."

# Ask the user for their question
question = input("Please enter your question: ")

# Get the answer from the model
result = qa_pipeline(question=question, context=context)

# Output the answer
print(f"Answer: {result['answer']}")
```

#### **Expected Output**:
When you run this, the system will prompt you to enter your own question. For example:

```text
Please enter your question: Where is Hugging Face based?
Answer: New York
```

If you change the question, you might see something like:

```text
Please enter your question: Who is the CEO of Hugging Face?
Answer: The model might not be able to answer this question accurately because the context doesn't provide this information.
```

---

### 📢 **Discussion & Next Steps**
- How do LLMs generate text and answer questions?
- What are some ethical concerns of AI-generated content?
- How can we use LLMs responsibly?

Let's explore these ideas together! 🚀

---

### **Changes Made and Descriptions**

| **Change** | **Description** |
|------------|-----------------|
| **Table of Contents Removed** | The original table of contents was removed and replaced with a more concise structure specific to Hugging Face and the core content of the workshop. |
| **OpenAI API changed to Hugging Face** | The focus shifted from using OpenAI's models to Hugging Face's models. The setup, code examples, and references are now based on Hugging Face. |
| **Code Setup for Hugging Face API Key** | The setup instructions were updated to use Hugging Face’s API instead of OpenAI’s. Steps include installing the necessary libraries and logging in to Hugging Face through Google Colab. |
| **Pretrained Model Examples Updated** | The code examples now use Hugging Face’s gpt2 and other models like facebook/opt-1.3b, EleutherAI/gpt-neo-2.7B, and bigscience/bloom-560m instead of OpenAI models. |
| **Question Answering Pipeline with Hugging Face** | The original question-answering section was updated to use Hugging Face’s distilbert-base-cased-distilled-squad model, with the relevant code and context provided. |
| **Interactive Q&A Updated** | The interactive Q&A example was updated to use Hugging Face’s question-answering pipeline, where users can input their own questions and receive answers based on context. |
| **Ethical Discussions Focused on AI Content** | Emphasized discussions on ethical concerns regarding AI-generated content, without direct references to OpenAI’s models, but rather in the context of using Hugging Face models. |
| **Clarified Experimentation with Models** | Encouraged participants to try different models on Hugging Face’s platform (e.g., gpt-neo-2.7B, opt-1.3b) for generating text, showcasing the variety of models available. |






































































































































