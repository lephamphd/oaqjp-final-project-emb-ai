# Repository for final project
Final project

## Project description

AI web app that detects the predominant emotion in text with Watson NLP and Flask.

## Getting started

### Prerequisites

- Python 3.10 or later
pip and Docker (optional).

 ### Installation

 git clone https://github.com/lephamphd/oaqjp-final-project-emb-ai.git
 cd oaqjp-final-project-emb-ai
 pip install -r requirements.txt

 ### Usage

 python3 server.py

 Open http://localhost:5000, enter a statement, and submit it.

 ### Docker

 docker build -t emotion-detector .
 docker run -p 5000:5000 emotion-detector
      
