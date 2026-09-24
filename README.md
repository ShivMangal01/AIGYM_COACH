
🏋️ AI Gym Coach

AI Gym Coach is an AI-powered fitness application that uses a webcam to monitor exercise movements in real time. It uses MediaPipe Pose to detect body landmarks, analyzes exercise form, counts repetitions, and provides AI-generated voice coaching.

🚀 Features

- 🎥 Real-time webcam exercise monitoring
- 🧍 Human pose and body landmark detection
- 🔢 Automatic repetition counting
- ✅ Exercise form analysis
- 🗣️ AI-generated voice feedback
- 📊 Workout history tracking
- 💻 Web-based interface

🏃 Supported Exercises

- Squats
- Push-ups
- Biceps Curls
- Shoulder Press
- Lunges

🛠️ Tech Stack

Technology| Purpose
Python| Main programming language
Streamlit| Web application interface
Streamlit-WebRTC| Real-time webcam video streaming
OpenCV| Video and image processing
MediaPipe Pose| Body landmark and pose detection
Groq LLM| Generates natural-language coaching feedback
gTTS| Converts text feedback into speech
SQLite| Stores workout and user history

🤖 Models & AI

MediaPipe Pose

Used for real-time human pose estimation and detection of 33 body landmarks.

Groq LLM

Used to generate natural-language coaching feedback based on the user's exercise performance.

⚙️ How It Works

Webcam
   ↓
Video Frames
   ↓
OpenCV / WebRTC
   ↓
MediaPipe Pose
   ↓
Body Landmarks
   ↓
Joint Angle Calculation
   ↓
Exercise & Form Analysis
   ↓
Groq LLM
   ↓
AI Feedback
   ↓
gTTS Voice Feedback

📂 Project Structure

AI-GYM-COACH/
│
├── LandingPage/
├── Main App/
│   ├── main.py
│   └── services/
│       ├── vision/
│       └── coaching/
│
├── requirements.txt
├── runtime.txt
└── README.md

🔧 Installation

1. Clone the repository

git clone https://github.com/ShivMangal01/AIGYM_COACH.git
cd AIGYM_COACH

2. Create a virtual environment

python -m venv venv

3. Activate the environment

Windows:

venv\Scripts\activate

4. Install dependencies

pip install -r requirements.txt

5. Add API configuration

Create a ".env" file and add the required Groq API key:

GROQ_API_KEY=your_api_key_here

Do not upload your ".env" file or API key to GitHub.

6. Run the application

streamlit run "Main App/main.py"

🎯 Project Objective

The main objective of AI Gym Coach is to provide an accessible virtual fitness assistant that can observe, analyze, count, and coach exercise movements using a normal webcam.

🔮 Future Scope

- Support for more exercises
- Improved exercise-form detection
- Personalized workout plans
- Progress visualization and analytics
- More advanced AI-based fitness recommendations
- Mobile application support

👨‍💻 Author

Shiv Mangal Yadav

B.Tech CSE (Data Science)

GitHub: ShivMangal01

📄 License

This project is developed for academic and educational purposes.