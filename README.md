# peace-data-extraction-pipeline
Ein End-to-End-System, das Web-News oder PDFs nach spezifischen Ereignissen (z. B. Waffenexporten oder Friedensverhandlungen) filtert.


├── data/                   # (Ignoriert via .gitignore)
│   ├── raw/                # Unverarbeitete API-Antworten (JSON/CSV)
│   └── processed/          # Bereinigte Texte für das LLM
├── notebooks/              # Jupyter Notebooks für EDA & Prototyping
│   └── 01_gdelt_exploration.ipynb
├── src/                    # Der eigentliche Quellcode
│   ├── __init__.py
│   ├── ingestion.py        # Skripte für GDELT/ReliefWeb API-Abfragen
│   ├── preprocessing.py    # Textreinigung (Regex, spaCy)
│   ├── extraction.py       # LLM-Logik zur Datenextraktion
│   └── validation.py       # Benchmarking & Halluzinations-Check
├── tests/                  # Unit-Tests für deine Funktionen
├── .gitignore              # Schließt Daten und API-Keys aus
├── requirements.txt        # Notwendige Bibliotheken (pandas, requests, openai, etc.)
└── README.md               # Dokumentation (auf Englisch, da Projektsprache)
