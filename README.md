socialshield-ai
 Personal AI assistant to protect users from algorithmic manipulation on digital platforms.
SocialShield AI is a personal assistant that analyzes your online behavior, detects when social media algorithms attempt to manipulate your preferences, and gives you back the power to decide.

Features
- Track YouTube watch behavior.
- Detect manipulation attempts via recommendation drift.
- Reverse-engineer ad targeting patterns.
- Generate weekly "Digital Freedom" Reports.

Stack
- Python (FastAPI)
- scikit-learn (Clustering & Drift Detection)
- ReactJS or Streamlit (Dashboard)
- Supabase / MongoDB (Database)
- Vercel or AWS (Hosting)

Project Status
Early Development Stage.  
Roadmap available in [Project Board](link here later).

## Getting Started

### Prerequisites

- Python 3.7+
- An internet browser

### Setup and Installation

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd socialshield-ai
    ```

2.  **Set up the backend:**
    - Navigate to the `backend` directory:
      ```bash
      cd backend
      ```
    - Create a virtual environment:
      ```bash
      python -m venv venv
      source venv/bin/activate  # On Windows use `venv\Scripts\activate`
      ```
    - Install the dependencies:
      ```bash
      pip install -r requirements.txt
      ```

### Running the Application

1.  **Start the backend server:**
    - While in the `backend` directory with the virtual environment activated, run:
      ```bash
      uvicorn main:app --reload
      ```
    - The backend will be running at `http://127.0.0.1:8000`.

2.  **Run the frontend:**
    - Open the `frontend/index.html` file in your web browser.
    - You should see the message from the backend loaded on the page.


Why SocialShield?
Big tech platforms silently manipulate billions daily. SocialShield helps you break free, stay aware, and own your digital choices.


