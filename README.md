# 🤖 Project NOVA — Intelligent AI Personal Assistant

An **Artificial Intelligence-based Personal Desktop & Voice Assistant** implemented in Python, combining natural language processing, voice recognition, speech synthesis, and system-level automation to execute real-world tasks hands-free.

## 📌 Project Overview

Modern desktop workflows require constant context-switching across browsers, applications, system utilities, and information sources.

**Project NOVA** addresses this by providing an interactive voice- and text-driven AI assistant capable of understanding user intent, retrieving real-time information, automating repetitive desktop operations, and maintaining conversational responsiveness.

## 🎯 Objectives

* **Hands-Free Voice Interaction:** Enable seamless speech-to-text command recognition and natural text-to-speech responses.
* **Intelligent Intent Routing:** Parse user queries and map them accurately to system commands, web searches, or conversational AI responses.
* **Desktop & Workflow Automation:** Automate application launching, web navigation, media playback, file management, and utility tasks.
* **Real-Time Information Retrieval:** Fetch live weather updates, news summaries, Wikipedia knowledge, and time/date queries on demand.
* **Modular & Extensible Architecture:** Design clean, decoupled command modules so new skills and APIs can be integrated effortlessly.

## 🧠 System Architecture & Processing Pipeline

NOVA processes user commands through a structured four-stage pipeline:

```text
Audio / Text Input
        │
        ▼
Speech Recognition (ASR)
        │
        ▼
Intent & Entity Parsing
        │
        ▼
Action Execution & TTS Response
```
1. **Input Capture & Wake Detection:** Listens via microphone stream (or text console fallback) and filters ambient noise dynamically.
2. **Automatic Speech Recognition (ASR):** Converts spoken audio waveforms into normalized lowercase text transcripts.
3. **Intent Classification & Command Dispatch:** Matches parsed keywords, regular expressions, or LLM-backed intent handlers to dedicated skill modules.
4. **Execution & Voice Synthesis (TTS):** Executes the target OS/API action and vocalizes a concise confirmation using a low-latency speech engine.

## ⚙️ Key Features

* **Two-Way Voice Communication:** Real-time speech recognition paired with customizable neural/offline text-to-speech output.
* **Smart Web & Knowledge Search:** Instant queries across Google, YouTube, and Wikipedia with concise spoken summaries.
* **System & Application Control:** Open/close desktop applications, manage system volume/brightness, take screenshots, and check system diagnostics (CPU/RAM/Battery).
* **Productivity & Utilities:** Set reminders, check current time/date, fetch live weather forecasts, and read top news headlines.
* **Conversational AI Fallback:** Handles open-ended general knowledge and reasoning prompts naturally when no rigid system command is matched.
* **Error-Resilient Audio Handling:** Gracefully handles unrecognized speech, network timeouts, and microphone interruptions without crashing.

## 🛠️ Technologies Used

| Technology | Purpose |
| :--- | :--- |
| **Python** | Core assistant logic and modular skill orchestration |
| **SpeechRecognition / Whisper** | Acoustic speech-to-text transcription |
| **pyttsx3 / gTTS** | Offline and cloud text-to-speech synthesis |
| **OS / Subprocess / PyAutoGUI** | Desktop automation and system-level control |
| **Wikipedia / Requests / BeautifulSoup** | Live web data and knowledge retrieval |
| **LLM / NLP APIs** | Conversational reasoning and intent understanding |

## 📂 Project Structure

```text
Project_Nova/
│
├── main.py                  # Entry point & main assistant event loop
├── nova_engine/             # Core speech recognition, TTS & intent router
├── skills/                  # Modular plugins (web, system, weather, utilities)
├── config/                  # API keys, voice settings & wake-word config
├── requirements.txt         # Python dependencies
└── README.md                # Project documentation
```

*(Note: Adjust the folder and filenames above to match your exact repository structure.)*

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/salarraza28-sys/Project_Nova.git
```

### 2. Navigate to the Project Directory

```bash
cd Project_Nova
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Assistant

```bash
python main.py
```

## 💬 Example Voice / Text Commands

* *"Nova, what is the current time and weather?"*
* *"Search Wikipedia for Artificial Intelligence."*
* *"Open YouTube and play lo-fi music."*
* *"Launch Visual Studio Code."*
* *"Take a screenshot and check system battery status."*

## 📚 Concepts Demonstrated

* Artificial Intelligence & Human-Computer Interaction (HCI)
* Automatic Speech Recognition (ASR) & Text-to-Speech (TTS)
* Natural Language Intent Parsing & Command Dispatching
* Operating System & GUI Automation
* REST API Integration & Asynchronous Event Loops
* Modular Software Design

## 🔮 Future Improvements

* Add a sleek desktop GUI / floating HUD overlay with real-time audio waveform visualization.
* Integrate Retrieval-Augmented Generation (RAG) to query local PDFs and personal notes.
* Support custom wake-word detection using lightweight edge models (e.g., Porcupine / OpenWakeWord).
* Add multi-turn conversational memory and calendar/email integration.

## 👨‍💻 Author

**A.M. Salar Raza**

* **GitHub:** <https://github.com/salarraza28-sys>
* **LinkedIn:** <https://linkedin.com/in/salarraza>

⭐ If you find this project interesting, consider giving the repository a star!
