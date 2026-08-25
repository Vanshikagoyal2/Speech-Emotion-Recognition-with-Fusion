# Multimodal Emotion App

## Overview
This repository implements a **multimodal emotion recognition** system that analyses both facial expressions and speech cues from a video file.  The backend is built with **Flask** (Python) and loads two pretrained PyTorch models:
- A CNN for facial emotion classification (7 classes).
- A CNN‑LSTM for speech emotion classification (8 classes).

The video is processed frame‑by‑frame with OpenCV, audio is extracted using **ffmpeg**, and the results are fused into a single emotion label per segment.

## Features
- Real‑time (per‑segment) analysis of video files.
- Automatic audio extraction with `ffmpeg`.
- Face detection using Haar cascades.
- Fusion of facial and speech emotions.
- Simple web UI (HTML/JS/CSS) that posts the video to the Flask API and displays the JSON result.
- Dockerfile for containerised deployment.

## Repository Structure
```
Multimodal_Emotion_App/
├─ app.py               # Flask server + model loading + inference logic
├─ script.js            # Front‑end JS (bundled into HTML at runtime)
├─ index.html           # Minimal UI that loads script.js
├─ style.css            # Basic styling for the UI
├─ requirements.txt     # Python dependencies
├─ package.json         # Node dependencies (none required for runtime, kept for tooling)
├─ Dockerfile           # Container build definition
├─ models/              # Directory for the pretrained *.pth weights
├─ haarcascade_frontalface_default.xml  # Face detector model
├─ .vscode/            # VS Code config (optional)
└─ ...
``` 

## Prerequisites
- **Python 3.9+**
- **Node.js** (for installing dev tooling, optional)
- **ffmpeg** available on the system `PATH` (required for audio extraction)
- **Git** (to clone the repo)

## Installation
```bash
# Clone the repo
git clone https://github.com/yourusername/Multimodal_Emotion_App.git
cd Multimodal_Emotion_App

# Python environment
python -m venv venv
# On Windows
venv\Scripts\activate
# On Unix/macOS
# source venv/bin/activate
pip install -r requirements.txt

# Verify ffmpeg is installed
ffmpeg -version   # should print version information

# (Optional) Install Node packages – only needed if you modify the front‑end
npm install
```

## Running the Application
```bash
# Start the Flask server (listens on 0.0.0.0:7860)
python app.py
```
Open a browser and navigate to `http://localhost:7860` – the UI will load `index.html`, embed `script.js`, and allow you to upload a video file for analysis.

### API Endpoint
- **POST** `/predict_video`
  - **Form‑Data**: `video` – the video file to analyse.
  - **Returns**: JSON containing an array of segment results with timestamps, face emotion, speech emotion, fused emotion and confidence.

## Docker Deployment
```bash
# Build the image
docker build -t multimodal-emotion-app .

# Run the container (exposes port 7860)
docker run -p 7860:7860 multimodal-emotion-app
```
The app will be reachable at `http://localhost:7860` inside the container.

## Project Configuration
- **Model paths** are defined in `app.py` (variables `FACE_MODEL_PATH` and `SPEECH_MODEL_PATH`).
- Adjust `DEVICE` if you later add GPU support.
- The cascade XML file path is `haarcascade_frontalface_default.xml`.

## Contributing
1. Fork the repository.
2. Create a new feature branch.
3. Ensure code follows existing style (PEP8 for Python, standard JS linting).
4. Open a Pull Request with a clear description of changes.

## License
This project is licensed under the MIT License – see the `LICENSE` file for details.

---
*If you encounter any issues, please open an issue on the GitHub repository.*
