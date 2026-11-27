# LearnHub
1. `python -m venv venv && source venv/bin/activate` (Windows: `venv\Scripts\activate`)
2. `pip install -r requirements.txt`
3. `cp .env.example .env` and add your `GROQ_API_KEY`
4. `uvicorn main:app --reload` then open http://localhost:8000

**Upgrading from Phase 2:** delete `learnhub.db` (a new column was added; migrations come later), then `pip install -r requirements.txt`.

To test Phase 6 without waiting a week: rewards, achievements and certificates all appear under the Rewards tab.
