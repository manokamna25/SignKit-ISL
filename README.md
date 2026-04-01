# 🤟 Sign Kit - AI-powered Indian Sign Language (ISL) Toolkit

![Sign Kit Banner](https://img.shields.io/badge/Sign_Language-AI_Powered-blue?style=for-the-badge&logo=ai)
![Framework](https://img.shields.io/badge/React-Three.js-20232A?style=for-the-badge&logo=react)
![Backend](https://img.shields.io/badge/FastAPI-Python-009688?style=for-the-badge&logo=fastapi)

An advanced, AI-driven platform that translates text, audio, and social media **Reels/Shorts** into real-time **3D Avatar animations** for Indian Sign Language (ISL). 🚀

---

## ✨ Key Features

- **🔤 Text to Sign**: Instantly convert English or Hindi text into fluid ISL animations.
- **🎙️ Audio to Sign**: Upload any audio file; **Whisper AI** transcribes it, and **Gemini** translates it to ISL gloss.
- **🎬 Reel to Sign**: The ultimate tool for accessibility! Upload an Instagram Reel/Short, and our system reads the on-screen text and audio to generate signs.
- **🏃 Real-time 3D**: High-quality 3D Avatars with smooth transitions and accurate hand-tracking interpolation.
- **📁 Easy Motion Library**: Add new signs just by recording a video and letting our extractor do the work.

---

## 🛠️ Tech Stack

| Component | Technology | Role |
| :--- | :--- | :--- |
| **Frontend** | React, Three.js, R3F | 3D Rendering & UI |
| **Animation** | Kalidokit | Inverse Kinematics (IK) Body Solving |
| **Backend** | FastAPI (Python) | High-performance API |
| **Speech** | OpenAI Whisper | Audio to Text Transcription |
| **Brain** | Google Gemini 2.5 Flash | Text Analysis & Vision OCR |
| **Vision** | MediaPipe, OpenCV | Pose & Hand Detection |

---

## 🚀 Quick Setup Guide

Get the project running in less than 5 minutes! ⏱️ You'll need two terminals open.

### 1️⃣ Backend Setup (Python)

```bash
# 📂 Navigate to the server folder
cd server

# 🐍 Create a virtual environment
python -m venv venv

# 🔓 Activate the environment
# On Mac/Linux:
source venv/bin/activate
# On Windows:
source venv/Scripts/activate

# 📦 Install dependencies
pip install -r requirements.txt
pip install "mediapipe==0.10.14" opencv-python

# 🔑 Add your Gemini API Key in a .env file!
echo "GEMINI_API_KEY=your_key_here" > .env

# 🔥 Start the server
uvicorn main:app --port 8000 --reload
```

---

### 2️⃣ Frontend Setup (React)

```bash
# 📂 Navigate to the client folder
cd client

# 📦 Install dependencies
npm install --legacy-peer-deps

# ✨ Start the development server
npm run dev
```

🎯 **Open:** `http://localhost:5173` in your browser.

---

## 📂 Project Structure

```text
reel/
├── client/          # 🎨 React + Three.js Frontend
├── server/          # ⚙️ FastAPI + AI Models Backend
├── README.md        # 📖 Documentation
└── .gitignore       # 🚫 Files to ignore
```

---

## 🤝 How to Add New Signs

Want the Avatar to learn a new word? It's simple:

1. Record a video of the sign.
2. Run the extractor:
   ```bash
   cd server
   python mediapipe_extractor.py "my_video.mp4" --out WORD_motion.json
   ```
3. The new animation is automatically saved and ready to use! 🎉

---

## 🌟 Support & Feedback

If you find this project useful, don't forget to **Star ⭐** the repo! 

Together, let's make the digital world more accessible for everyone. 🌏💙
