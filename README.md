# Voice AI Agent for Telephonic Screening

An AI-powered voice screening platform designed to simulate automated candidate interviews and streamline the initial recruitment process. The application enables candidates to interact with an AI screening agent through voice or text, while providing real-time transcription, response analysis, and structured candidate feedback.

## 🚀 Key Features

- **Interactive AI Screening:** Simulates an automated telephonic interview experience for job candidates.
- **Voice & Text Interaction:** Allows candidates to submit responses through voice input or text.
- **Real-Time Transcription:** Displays candidate responses as live interview transcripts.
- **Sentiment Analysis:** Provides mock sentiment analysis to evaluate the tone and nature of candidate responses.
- **Keyword Extraction:** Identifies relevant keywords and skills from candidate answers.
- **Candidate Feedback:** Generates structured feedback cards based on interview responses.
- **Modern User Interface:** Features a responsive, animated interface with smooth transitions and interactive components.

## 🛠️ Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React.js |
| Styling | Tailwind CSS |
| Animations | Framer Motion |
| Backend | FastAPI |
| Programming Language | Python |

## 📂 Project Structure

```text
Voice-AI-Agent/
├── backend/
│   ├── main.py
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
└── README.md
```

## ⚙️ Installation & Setup

### Prerequisites

Ensure the following tools are installed:

- Python 3.9 or later
- Node.js and npm
- Git

### 1. Clone the Repository

```bash
git clone <repository-url>
cd Voice-AI-Agent
```

### 2. Backend Setup

Navigate to the project directory and create a Python virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment:

**Windows:**
```bash
venv\Scripts\activate
```

**macOS / Linux:**
```bash
source venv/bin/activate
```

Install the required Python dependencies:

```bash
pip install -r backend/requirements.txt
```

Start the FastAPI development server:

```bash
uvicorn backend.main:app --reload
```

The backend API will be available at:

`http://localhost:8000`

### 3. Frontend Setup

Open a new terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install the required dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Access the application through your browser:

`http://localhost:5173`

## 🔄 Application Workflow

1. **Candidate Interaction:** The candidate starts the screening session and responds to interview questions using voice or text.
2. **Response Capture:** Candidate responses are captured and displayed in the transcript panel.
3. **Response Analysis:** The system performs mock sentiment analysis and keyword identification.
4. **Feedback Generation:** Analyzes the collected responses and presents structured candidate feedback.
5. **Screening Overview:** Recruiters can review the candidate's responses and associated feedback.

## 📊 Core Functional Modules

- **Interview Interface:** Provides an interactive environment for conducting simulated screening sessions.
- **Speech & Text Input:** Supports multiple methods of candidate response submission.
- **Transcript Management:** Maintains a real-time record of interview conversations.
- **Response Analytics:** Displays sentiment indicators and extracted keywords.
- **Feedback Dashboard:** Presents candidate-specific evaluation insights in an organized format.

## 🔮 Future Enhancements

- Integration with advanced Large Language Models (LLMs) for intelligent interview conversations.
- Real-time speech-to-text and text-to-speech capabilities.
- AI-driven candidate scoring and skill assessment.
- Automated interview question generation based on job descriptions.
- Interview history and candidate performance tracking.
- Recruiter dashboard with comparative candidate analytics.
- Integration with Applicant Tracking Systems (ATS).

## 🤝 Contributing

Contributions and suggestions are welcome.

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/your-feature
   ```

3. Commit your changes:

   ```bash
   git commit -m "Add your feature"
   ```

4. Push your branch:

   ```bash
   git push origin feature/your-feature
   ```

5. Submit a Pull Request.

## 📄 License

This project is intended for educational and development purposes. Add an appropriate open-source license before distributing it.

---

**Built with React, FastAPI, and Python to explore AI-driven recruitment automation and intelligent candidate screening.**
