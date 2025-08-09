This project retrieves answers from a collection of Harry Potter text files stored in AWS S3 using LangChain, ChromaDB, and HuggingFace Transformers.
Steps:

Download .txt and .pdf files from an S3 bucket.

Load documents, split into chunks, and create embeddings (sentence-transformers/all-MiniLM-L6-v2).

Store embeddings in a Chroma vector database.

Perform a similarity search to find relevant files for a query.

Combine file contents and pass them to a QA pipeline (distilbert-base-uncased-distilled-squad) for answer extraction.

Example query:
Has anyone's pet cat been Petrified? → Argus Filch's cat is found Petrified

