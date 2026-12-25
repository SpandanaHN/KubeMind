# KubeMind - Agentic RAG for Kubernetes Documentation
 An AI-powered Agentic RAG system for Kubernetes documentation, featuring intelligent retrieval, semantic reranking, contextual question answering, and LLM-powered reasoning.


 Data Ingestion Pipeline --> PDF pyPDFLoader parser and Check out https://www.chunkviz.com/ website to how chunking(chunk size and overlap) happens on any text 


## 1. Ingestion Pipeline:
```mermaid
graph LR
    Raw[Raw Data] --> Parser{Smart Parser}
    Parser -->|PDF| Local[pypdf / pdfplumber]
    Parser -->|HTML| BS4[BeautifulSoup]
    Parser -->|TXT| Simple[Text Loader]
    Parser -->|DOCX/PPTX| Office[python-docx / python-pptx]
    Local --> Chunker[Semantic Chunker]
    BS4 --> Chunker
    Simple --> Chunker
    Office --> Chunker
    Chunker --> Embedder[Gemini gemini-embedding-2-preview]
    Embedder --> VectorDB[(Qdrant Cloud)]
```

##  The Pipeline Flow
```mermaid
graph LR
    Raw[Raw Data] --> Parser{Smart Parser}
    Parser -->|PDF| Local[pypdf / pdfplumber]
    Parser -->|HTML| BS4[BeautifulSoup]
    Parser -->|TXT| Simple[Text Loader]
    Parser -->|DOCX/PPTX| Office[python-docx / python-pptx]
    Local --> Chunker[Semantic Chunker]
    BS4 --> Chunker
    Simple --> Chunker
    Office --> Chunker
    Chunker --> Embedder[Gemini gemini-embedding-2-preview]
    Embedder --> VectorDB[(Qdrant Cloud)]
```
