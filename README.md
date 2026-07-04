# Welcome to GitHub Desktop!

This is your README. READMEs are where you can communicate what your project is and how to use it.


🤖 AI-Powered Personalized Tutor


A real-time adaptive tutoring platform built with Python and Groq API — developed at ARTIFICIX 2K26 National Hackathon, April 2026.




📌 What It Does

Students often get stuck while studying alone with no one to ask. This platform acts as a personal AI tutor that:


Answers student questions in real time across multiple subjects
Adapts responses based on the subject — Maths, Science, Programming, etc.
Supports multiple learners simultaneously through a modular backend
Delivers fast, accurate answers using the Groq API (ultra-low latency AI)



🛠️ Tech Stack

LayerTechnologyLanguagePythonAI EngineGroq API (LLaMA model)ArchitectureModular BackendPrompt DesignSubject-specific prompt templates


🚀 How to Run Locally

1. Clone the repository

bashgit clone https://github.com/saurabhvairagade15-oss/ai-tutor-groq.git
cd ai-tutor-groq

2. Install dependencies

bashpip install -r requirements.txt

3. Add your Groq API key

Create a .env file in the root folder:

GROQ_API_KEY=your_api_key_here

Get your free API key at: https://console.groq.com

4. Run the app

bashpython main.py


🧠 How It Works

Student asks a question
        ↓
System detects subject (Maths / Science / Coding)
        ↓
Loads subject-specific prompt template
        ↓
Sends to Groq API → gets AI response in < 1 second
        ↓
Returns personalised answer to student


✨ Key Features


Modular design — adding a new subject takes under 30 minutes
Real-time responses — Groq API delivers answers in under 1 second
Multi-subject support — handles 3+ subjects simultaneously
Prompt engineering — each subject has a tailored prompt for better accuracy



🏆 Built At

ARTIFICIX 2K26 — National Level AI Technical Fest

GH Raisoni College of Engineering & Management, Nagpur

Organised by Department of AI, IEEE Bombay Section | April 7–8, 2026


👨‍💻 Author

Saniya sondarkar

BCA (Cybersecurity) — GH Raisoni Skill Tech University, Nagpur

📧 saniyasondarkar@gmail.com

🔗 GitHub
