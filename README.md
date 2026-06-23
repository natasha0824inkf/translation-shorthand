# translation-shorthand


polyglot/
├── phrases/de.json       ← 5 starter phrases, add more over time
├── src/translate.py      ← library lookup → Claude API fallback
├── src/voice.py          ← Whisper mic → transcribe → translate
├── requirements.txt      ← anthropic + openai-whisper
├── .env.example          ← just needs ANTHROPIC_API_KEY
├── .gitignore
└── README.md             ← full description + roadmap

