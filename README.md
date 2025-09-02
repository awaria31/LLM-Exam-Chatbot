# LLM-Exam-Chatbot
Built and compared two approaches for improving Large Language Models—fine-tuning with LoRA and Retrieval-Augmented Generation (RAG)—and deployed an interactive chatbot using HuggingFace, Elasticsearch, and Streamlit.

# Learning about LLMs: Fine-Tuning vs RAG

This project explores how Large Language Models (LLMs) can be used, improved, and deployed. I worked with HuggingFace models, fine-tuned one on lecture transcripts, and built a chatbot using Retrieval-Augmented Generation (RAG) to help students answer course related questions.

## What I Did
- Ran text generation with a pre-trained LLM (Llama-3.2-1B-Instruct).  
- Fine-tuned the model with **LoRA** to answer course-specific questions.  
- Built a **Streamlit chatbot** that uses **RAG** (Elasticsearch + Haystack) to pull relevant transcripts before generating answers.  
- Compared fine-tuning vs RAG for accuracy and reliability.  


## Key Takeaways
- Fine-tuning helps specialize a model.  
- RAG provides more accurate, up-to-date answers by retrieving context.  
- Both approaches have strengths, but RAG is often better for real-world Q&A.  


