# 📄 AI Resume Screening System (Dynamic ATS)

##  Overview

This project is an AI-powered Resume Screening System that evaluates resumes based on a given Job Description (JD). It uses NLP techniques like TF-IDF and cosine similarity along with dynamic skill matching (user input) to score, rank, and filter candidates.



##  Features

 Upload multiple resumes (PDF/DOCX)
 Enter Job Description dynamically
 Enter required skills dynamically
Resume text extraction (PDF & DOCX)
Text preprocessing using NLP
 TF-IDF + Cosine Similarity scoring
 Skill-based matching
 Candidate ranking and filtering
 Interactive Streamlit dashboard



##  Technologies Used

 Python
 Streamlit
 NLTK
 Scikit-learn
 pdfplumber
 python-docx
 Pandas



##  How It Works (Step-by-Step)

1. User enters Job Description
2. User enters required skills (comma separated)
3. User uploads resumes
4. System extracts text from resumes
5. Text is preprocessed (lowercase, stopwords removed)
6. TF-IDF converts text into vectors
7. Cosine similarity compares resume & JD
8. Skills are matched dynamically
9. Final score is calculated:
   Final Score = (0.6 × Similarity) + (0.4 × Skill Score)
10. Candidates are filtered using threshold
11. Results are displayed with ranking and status



##  How to Run

### 1. Install dependencies

pip install streamlit pdfplumber python-docx scikit-learn nltk pandas

### 2. Run the app

python -m streamlit run app1.py



##  Project Structure

resume-ats/
│
├── app1.py
├── README.md



##  Output

 Candidate ranking table
 Selected / Rejected status
 Skill match details
 Dashboard metrics


##  Limitations

 Relies on keyword matching
 May miss semantic meaning
 Works best with ATS-friendly resumes



##  Future Enhancements

Auto-extract skills from JD
Use BERT for semantic understanding
Add experience & education scoring
Export results as PDF/CSV



##  Use Case

 Helps HR quickly filter candidates
 Reduces manual resume screening effort
 Works for multiple job roles



##  Author

Developed as part of an internship project using NLP and Streamlit.
