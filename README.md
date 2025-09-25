# PDFChatbot-using-RAG

Summary of Flow

Upload PDF → PyPDFLoader → raw pages.

Split into chunks → TextSplitter.

Convert chunks to embeddings → HuggingFaceEmbeddings.

Store embeddings → FAISS vector store.

Load LLM → Flan-T5 local.

Combine retrieval + LLM → RetrievalQA.

Ask questions → invoke(), format with textwrap.



💡 Why this is powerful:

You can now query any PDF like ChatGPT, but it’s custom for your documents.

You learned about vector search, embeddings, LLM integration, chunking, and formatting output.
