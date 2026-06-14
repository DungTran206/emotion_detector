# Emotion Detector

## Project Overview
The **Emotion Detector** is an AI-based web application that analyzes text input and detects the dominant emotion (anger, disgust, fear, joy, sadness) using IBM Watson NLP library.

## Features
- Accepts user input text via a Flask web interface
- Returns emotion scores for anger, disgust, fear, joy, sadness
- Identifies the dominant emotion
- Handles invalid or blank input gracefully
- Includes unit tests and static code analysis (pylint score 10/10)

## Technologies Used
- Python 3
- Flask
- IBM Watson NLP Library
- Requests
- unittest
- pylint

## Project Structure
Emotion-Detector/
├── EmotionDetection/
│ ├── init.py
│ └── emotion_detection.py
├── templates/
│ └── index.html
├── static/
│ └── mywebscript.js
├── test_emotion_detection.py
├── server.py
└── README.md

text

## How to Run
1. Clone the repository.
2. Install dependencies: `pip install flask requests`
3. Start the server: `python server.py`
4. Open browser at `http://127.0.0.1:5000`
5. Enter text and click the button to detect emotion.

## Example Output
For input `"I love this new technology"`:
For the given statement, the system response is 'anger': 0.0259, 'disgust': 0.0223, 'fear': 0.1784, 'joy': 0.6199, 'sadness': 0.2024. The dominant emotion is joy.

text

## Author
DungTran

## License
This project is for educational purposes as part of the final assignment.
