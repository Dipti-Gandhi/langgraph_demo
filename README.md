# LangGraph demo

Simple LangGraph example for arithmetic tool calling.

## Setup

1. Create a virtual environment:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Add your API key to `.env`:
   ```bash
   ANTHROPIC_API_KEY=your_key_here
   ```
4. Run the demo:
   ```bash
   python agent.py
   ```
