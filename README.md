# 📧 Cold Email Generator

An AI-powered Cold Email Generator that automatically creates personalized cold emails for potential clients based on job postings from their websites.

This project uses **Llama LLM**, **LangChain**, **ChromaDB**, and **Streamlit** to extract job requirements, match them with relevant portfolio projects, and generate customized cold emails.

---

## 🚀 Features

- Extracts job information directly from a job posting URL
- Uses LLMs to identify:
  - Role
  - Experience
  - Skills
  - Job Description
- Stores portfolio information in ChromaDB
- Performs semantic search to find the most relevant portfolio projects
- Generates personalized cold emails automatically
- Interactive Streamlit web interface

### ✨ Custom Enhancements

#### 1. Dynamic Email Customization
Users can choose:

- Email Tone
  - Professional
  - Friendly
  - Formal
  - Enthusiastic

- Call To Action
  - Schedule a Meeting
  - Book a Demo
  - Request a Discussion
  - Connect on LinkedIn

The selected options dynamically modify the LLM prompt and generated email.

#### 2. Industry-Specific Portfolio Matching
In addition to technology-based portfolio matching, the application:

- Identifies the client's industry
  - Retail
  - Healthcare
  - Finance
  - Technology
  - Others

- Retrieves industry-specific portfolio projects

This allows generated emails to showcase:
- Relevant technical expertise
- Relevant industry experience

---

## 🛠️ Tech Stack

- **Llama 3**
- **Groq API**
- **LangChain**
- **ChromaDB**
- **Streamlit**
- **Python**
- **Pandas**

---

## 📂 Project Structure

```text
app/
│
├── main.py
├── .gitignore
│
├── resource/
│   ├── chains.py
│   ├── portfolio.py
│   ├── utils.py
│   ├── my_portfolio.csv
│   └── .env
│
└── vectorstore/
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/cold_email_generator.git
cd cold_email_generator
```

### Create Virtual Environment

```bash
python -m venv venv
```

Activate:

#### Windows

```bash
venv\Scripts\activate
```

#### Linux / Mac

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 Environment Variables

Create a `.env` file:

```env
GROQ_API_KEY=your_groq_api_key
```

Never upload the `.env` file to GitHub.

---

## ▶️ Run the Application

```bash
streamlit run main.py
```

Open:

```text
http://localhost:8501
```

---

## 📊 Workflow

1. User enters a job posting URL.
2. LangChain WebBaseLoader scrapes the webpage.
3. Llama extracts:
   - Role
   - Experience
   - Skills
   - Description
4. Skills are used to query ChromaDB.
5. Relevant portfolio projects are retrieved.
6. Industry is identified.
7. Industry-specific portfolio projects are retrieved.
8. Llama generates a personalized cold email.
9. Email is displayed in Streamlit.

---

## 📸 Example Use Case

### Input

Job Posting URL:

```text
https://careers.company.com/job/software-engineer
```

### Output

- Extracted job requirements
- Matching portfolio projects
- Personalized cold email ready to send

---

## 🔮 Future Improvements

- PDF export for generated emails
- Multi-language support
- Email quality scoring
- CRM integration
- Automated email sending
- Multiple LLM provider support

---

## 👨‍💻 Author

**Pawan Madushanka**

Computer Science Undergraduate  
University of Jaffna, Sri Lanka

---

## 📜 License

This project is developed for educational and learning purposes.