DOCUMIND — AI DOCUMENT QUESTION ANSWERING WEBSITE

Open AI_Document_QA_Website.html in Chrome, Edge or Firefox.
Click Load sample to try it, or upload a TXT, PDF or DOCX document.
Ask questions and inspect the retrieved evidence. Run evaluation to test sample queries.

Design follows the assignment brief:
- Passage-level knowledge base with source text, IDs and terms.
- Inverted index maps terms to passage IDs.
- Deterministic keyword-overlap scoring retrieves relevant passages.
- Answer generation returns the best-matching source passage(s).
- No NLP, machine learning, embeddings, RAG or generative model.

TXT works directly in the browser. PDF and DOCX extraction use PDF.js and Mammoth.js from a CDN and require internet access. Scanned PDFs are not supported because OCR is not included.
This is an academic prototype; keyword matching is transparent but is not semantic understanding.
