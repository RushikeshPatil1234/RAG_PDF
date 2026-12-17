# PDF Question Answer Project

This project answers questions from a PDF file.
I made it to learn how RAG works.

## How it works

First the project reads the text and pictures from the PDF. Then it cuts the text into small parts called chunks. Each chunk is changed into numbers, which are called embeddings, and saved in a database. When I ask a question, the project finds the chunks which are most related to my question. Then it sends these chunks to Gemini, and Gemini writes the answer with the page number.

## Tools used

- Python
- Google Colab
- pdfplumber
- PyMuPDF
- Pillow
- Sentence Transformers
- BGE model (for text)
- CLIP model (for pictures)
- ChromaDB
- Gemini

## How to run

1. Open the notebook in Google Colab.
2. Install the libraries:
   `!pip install pdfplumber pymupdf chromadb sentence-transformers google-genai`
3. Upload your PDF file.
4. Write your PDF file name in `pdf_path`.
5. Add your Gemini key in Colab Secrets with the name `API_KEY`.
6. Click Runtime, then click Restart session and run all.
7. Ask your question like this: `ask("What is the minimum RAM required?")`

## Problems I solved

In the start, my project had some problems. The CLIP model was reading only a small part of each text chunk, so I used the BGE model for text. Old chunks were also staying in the database, so now I delete the old data before saving new data. The page numbers were not sent to Gemini, so I added the page number before each chunk. After this, I asked test questions on a project report and the answers were correct. I also added code to send pictures to Gemini, but I still need to test it.


## here are some question and answer i asked to rag system 


Q What is the minimum RAM required?
Based on the provided documents, the minimum RAM required for the Artificial Intelligence and Machine Learning (AI/ML) project is 4 GB (Page). This requirement is listed under the hardware specifications in Section 6.2 (Page).


Q Which libraries does the proposed system use?
Based on the provided documents, the proposed AI/ML system uses several specific libraries for its operations. According to page 16, the system utilizes NumPy, Pandas, Scikit-learn, Matplotlib, and Seaborn.


Q Who introduced Random Forests, and when?
Based on the provided document, L. Breiman introduced Random Forests in 2001, as mentioned on page 10. This introduction is discussed in the context of the algorithms used in the project to improve accuracy by combining an ensemble of decision trees.

Q In the bank example, what happens to flagged transactions?
Based on the provided documents, in the bank example involving suspicious transactions, a person still checks the flagged cases before any action is taken (page 9 of 24). This ensures human supervision is part of the process when reviewing the output.
"# RAG_PDF" 
