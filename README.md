Emotion Detector AI Application
A Python-based web application that leverages IBM Watson's Natural Language Processing (NLP) to analyze text and detect underlying emotions. This project was developed as part of a software engineering capstone focused on AI integration, web deployment, and professional coding standards.

🚀 Project Overview
This application takes user-provided text and identifies the scores for five key emotions: Anger, Disgust, Fear, Joy, and Sadness. It also identifies the Dominant Emotion based on these scores.

Key Features
Watson NLP Integration: Communicates with IBM's cloud-based AI models.

Flask Web Framework: Provides a responsive user interface for real-time analysis.

Robust Error Handling: Specifically handles blank inputs and server errors (HTTP 400).

Unit Tested: Includes a suite of automated tests to ensure detection accuracy.

PEP 8 Compliant: Verified through static code analysis (Pylint).

🛠️ Project Structure
Plaintext
.
├── EmotionDetection/           # Logic Package
│   ├── __init__.py             # Package initialization
│   └── emotion_detection.py    # Watson API interaction logic
├── static/                     # CSS and JS files for the UI
├── templates/                  # HTML templates (index.html)
├── server.py                   # Flask Application Entry Point
├── test_emotion_detection.py   # Unit testing script
└── README.md                   # Project documentation
💻 Installation & Setup
Clone the repository:

Bash
git clone https://github.com/YOUR_USERNAME/emotion-detector.git
Navigate to the directory:

Bash
cd emotion-detector
Run the application:

Bash
python3 server.py
Access the UI:
Open your browser at http://localhost:5000

🧪 Testing and Quality Assurance
To run Unit Tests: python3 test_emotion_detection.py

To run Static Code Analysis: pylint server.py

Author
[Thien Vuong] – Software Engineering Student
