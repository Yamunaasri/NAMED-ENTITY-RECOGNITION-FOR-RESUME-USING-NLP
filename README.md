# 📄 Named Entity Recognition on Resume PDFs

This project performs **Named Entity Recognition (NER)** on resumes using **SpaCy**, **NLTK**, and **pdfplumber** to extract structured information such as names and skills from uploaded PDF files.

## 👤 Author

**Name:** Yamunaasri T S  
**Reg No:** 212222240117

---

## 📚 Project Description

This notebook allows users to:

1. Upload a resume in PDF or TXT format.
2. Extract raw text using `pdfplumber`.
3. Apply NLP techniques to recognize:
   - Name
   - Skills
4. Save the parsed and structured data into a JSON file (`parsed_resume.json`).

---

## 🛠️ Requirements

Install the necessary Python packages:

```bash
pip install spacy pdfplumber nltk
python -m spacy download en_core_web_sm
```

Additionally, ensure that NLTK's tokenizer is downloaded:

```python
import nltk
nltk.download('punkt')
```

---

## 📂 File Upload Instructions

When running the notebook:

- You'll be prompted to upload a resume file (`.pdf` or `.txt`).
- The code will automatically determine the file type and extract the raw text.
- Named entity extraction will be performed using pre-trained SpaCy models.

---

## 🧠 Key Components

- **PDF Text Extraction**: Uses `pdfplumber` to extract text content.
- **NER Pipeline**: Built using `SpaCy` with optional `PhraseMatcher` for skills.
- **JSON Export**: Saves extracted fields (Name, Skills, etc.) in `parsed_resume.json`.

---

## 📁 Output

The final output will be a structured JSON file like:

```json
{
  "Name": "John Doe",
  "Skills": ["Python", "Machine Learning", "NLP"]
}
```

---

## 🚀 How to Run

1. Open the notebook in Google Colab.
2. Upload a resume when prompted.
3. Run all cells sequentially.
4. Download the `parsed_resume.json` file with the extracted entities.

---

## 🔚 Limitations & Next Steps

- The entity recognition is based on a general SpaCy model, which may miss domain-specific terms.
- Skills are matched with a predefined phrase list; this can be enhanced.
- Could be extended to extract experience, education, etc.
