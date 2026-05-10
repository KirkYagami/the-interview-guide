### Foundational Concepts
---

#### **1. How does generative AI differ from traditional AI?**

Generative AI differs from **traditional AI** by its fundamental purpose. While traditional AI focuses on **discriminative tasks** like classification, prediction, and anomaly detection using predefined rules and labeled datasets, generative AI is designed for **creative and generative tasks**. It learns the underlying patterns and structures of training data to create novel, original content like text, images, audio, and code. Examples of traditional AI include a system that flags fraudulent transactions, while a generative AI example would be a model that writes a summary of a news article.

#### **2. What is a large language model (LLM) and how is it used in generative AI?**

A **Large Language Model (LLM)** is a type of AI model, typically based on the **transformer architecture**, that's trained on vast amounts of text data. It learns to understand and generate human-like text by predicting the next word in a sequence. In generative AI, LLMs are used for a wide range of tasks, including **text generation, summarization, translation, conversational agents, and creative writing**. They serve as the core engine for many generative AI applications.

#### **3. What are model parameters and how do they affect the performance of generative AI models?**

**Model parameters** are the internal variables that a generative AI model learns and adjusts during the training process to minimize the difference between its outputs and the correct outputs. These parameters, essentially the model's knowledge, are crucial because they dictate how the model understands and processes data. The number of parameters—often in the billions—directly influences a model's complexity and its ability to learn intricate patterns and generate high-quality, nuanced content. The optimization of these parameters is what allows a model to learn from data and improve its performance.

#### **4. What is prompt engineering and why is it important in generative AI?**

**Prompt engineering** is the art and science of crafting inputs (or "prompts") to guide a generative AI model to produce a desired output. It's a critical skill because the quality and relevance of a model's response are highly dependent on the prompt it receives. Effective prompt engineering helps to **improve accuracy, enhance relevance, and increase the efficiency** of the AI's responses, essentially acting as the interface for controlling and directing the model's creative abilities.

---

### Core Architectures and Techniques

---

#### **5. What are transformers?**

A **transformer** is a deep learning architecture introduced in the 2017 paper "Attention Is All You Need." It revolutionized natural language processing by relying entirely on a **self-attention mechanism** to weigh the importance of different words in an input sequence. Unlike earlier models like RNNs and LSTMs, transformers can process all words in a sequence simultaneously (**parallel processing**), making them significantly faster and more efficient for long-range dependencies. Its key components are the **encoder-decoder structure**, **attention mechanisms**, and **positional encodings** that give the model information about the word order.

#### **6. What is PEFT (Parameter-Efficient Fine-Tuning) in fine-tuning?**

**Parameter-Efficient Fine-Tuning (PEFT)** is a family of techniques that allows you to adapt large, pre-trained models to a specific task by updating only a small subset of their parameters, or adding a few new, smaller layers. This approach is much more efficient than fine-tuning the entire model, which requires massive computational resources and storage. Key PEFT techniques include **adapter layers** (inserting small, trainable layers between the original layers), **prompt tuning** (learning a soft prompt to condition the model), and **LoRA (Low-Rank Adaptation)**, which injects trainable rank-decomposition matrices into the transformer layers.

#### **7. Explain a typical RAG (Retrieval-Augmented Generation) framework.**

A **Retrieval-Augmented Generation (RAG)** framework enhances a generative AI model's output by providing it with external, relevant information. The process typically has two main components:

1. **The Retriever**: This component searches a knowledge base (like a vector database of documents) to find the most relevant information chunks based on the user's query.
    
2. The Generator: This is a large language model that takes the original query plus the retrieved information and synthesizes a final, contextually grounded response.
    
    RAG solves the problem of hallucination and ensures the model's answers are based on specific, factual data, making it especially useful for applications like chatbots built on a company's internal documents.
    

---

### Models and Applications

---

#### **8. Explain a diffusion model and its functioning.**

**Diffusion models** are a class of generative models that create data by reversing a gradual noising process. The process works in two stages:

1. **Forward Diffusion**: A small amount of Gaussian noise is gradually added to a data sample (e.g., an image) over many steps until it becomes pure noise.
    
2. Reverse Diffusion: The model is trained to reverse this process, learning to gradually denoise the pure noise and transform it back into a coherent, high-quality data sample.
    
    Diffusion models are known for their high-quality image generation and are the foundation for models like DALL-E 3 and Midjourney.
    

#### **9. What are GANs (Generative Adversarial Networks) and how do they function?**

**Generative Adversarial Networks (GANs)** consist of two neural networks locked in a competitive, "adversarial" game: a **generator** and a **discriminator**.

- The **Generator** creates new data samples (e.g., images) from random noise.
    
- The Discriminator is a classifier that tries to determine if the data it receives is a real sample from the training data or a fake sample created by the generator.
    
    This constant competition forces the generator to improve its ability to create increasingly realistic content that can fool the discriminator, while the discriminator gets better at spotting fakes. This adversarial process drives the generation of high-quality, realistic synthetic data.
    

#### **10. When should you use general-purpose LLMs versus fine-tuned LLMs?**

- **General-purpose LLMs** (e.g., GPT-4, Llama 3) are best for broad, open-domain tasks that don't require specific, proprietary knowledge. They are versatile and can handle a wide variety of requests out-of-the-box, from creative writing to answering general questions.
    
- **Fine-tuned LLMs** are pre-trained models that have been further trained on a smaller, specific dataset to adapt their behavior to a particular task or domain. You should use a fine-tuned LLM when you need the model to have deep expertise in a niche area (e.g., a medical chatbot using a hospital's patient data) or to generate a specific style of text that isn't reflected in the general training data. Fine-tuning improves performance and reduces hallucinations for a specific use case.
    

---

### Practical and Ethical Questions

---

#### **11. What is the process behind building an agent system?**

Building an agent system involves creating an autonomous system that can understand a goal, plan a series of steps, use tools to execute those steps, and self-correct based on feedback. A typical process includes:

1. **Planning and Goal Setting**: Define the agent's objective and break it down into smaller, actionable steps.
    
2. **Tool Integration**: Select and integrate the external tools (e.g., web search, code interpreter, APIs) the agent will use to complete its tasks.
    
3. **Performance Evaluation**: Test the agent's ability to achieve its goals, often with human oversight to ensure accuracy and safety.
    
4. **Feedback and Iteration**: Use feedback from its outputs to refine the agent's logic, improve its tool usage, and enhance its ability to reason and self-correct.
    

#### **12. How do you evaluate a generative AI model's performance?**

Evaluating a generative AI model's performance is complex because there isn't a single metric. For content generation, **human intervention and domain expertise are crucial**. Evaluation often involves:

- **Qualitative Analysis**: Having domain experts and users review the output for accuracy, relevance, and fluency. This is essential for applications like chatbots on specific data, where outputs must be factually correct.
    
- **Quantitative Metrics**: For specific tasks, metrics like **BLEU** or **ROUGE** scores are used to compare generated text to a reference text, though they don't capture quality perfectly.
    
- **User Feedback**: Systems can also be evaluated by gathering user feedback (e.g., thumbs-up/down buttons) to measure satisfaction and utility.
    

#### **13. What are some ethical concerns around using generative AI?**

Ethical concerns around generative AI are a significant and ongoing topic of discussion. Key issues include:

- **Bias and Fairness**: Models can perpetuate or amplify biases present in their training data, leading to unfair or discriminatory outputs.
    
- **Misinformation and Deepfakes**: The ability to generate realistic-looking images, videos, and text can be used to create and spread misinformation.
    
- **Data Privacy and Security**: Training on vast datasets can lead to the model "memorizing" and potentially exposing sensitive or private information from the training data.
    
- **Copyright and Intellectual Property**: There are ongoing legal and ethical debates about whether models should be trained on copyrighted material and who owns the copyright to the generated content.
    
- **Job displacement**: Automation of creative and knowledge-based tasks raises concerns about future employment in various industries.
    

---

### Advanced and Technical Concepts

---

#### **14. Have you used a vector database? How is it different from a vector index?**

A **vector database** is a specialized database designed to efficiently store, manage, and search **vector embeddings**, which are numerical representations of data (e.g., text, images) in a multi-dimensional space. It's a persistent, scalable solution for large-scale production applications. A **vector index** is a data structure used for efficient similarity search within a vector database. It's often an in-memory or a local, temporary structure used for a single application run or a proof-of-concept. A vector database is a more permanent, scalable, and fully-featured solution akin to a traditional database, whereas an index is a component used for fast search.

#### **15. What is the role of data in training generative AI models?**

Data is the lifeblood of generative AI models. Its **quality, quantity, and diversity** directly determine the model's capabilities and performance.

- **Quality**: Clean, well-structured, and accurate data ensures the model learns correct patterns and doesn't generate "garbage."
    
- **Quantity**: Large-scale datasets are essential for training large models to understand the vast and complex nuances of a domain.
    
- **Diversity**: A diverse dataset helps prevent bias and enables the model to generalize and handle a wide range of inputs and scenarios. In short, the model's performance is only as good as the data it's trained on.