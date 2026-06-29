# Simple Rule-Based Chatbot

This is a complete Project 1 submission for the Syntecxhub Artificial Intelligence internship task.

## Project Requirements Covered

- Pattern matching with regular expressions
- Intents for greeting, help, small talk, thanks, and goodbye
- Rule-based responses
- Small AI-focused knowledge base
- Interactive console chatbot
- Conversation history logging in `logs/conversation_history.csv`

## How To Run

Make sure Python is installed, then run:

```bash
python chatbot.py
```

Type messages like:

```text
hello
what is AI?
what is a rule-based chatbot?
explain NLP
how does the conversation log work?
help
exit
```

## How It Works

The chatbot follows this order:

1. It cleans the user message by converting it to lowercase and removing extra spaces.
2. It checks the message against predefined intent patterns.
3. If no intent matches, it searches the knowledge base for topic keywords.
4. If no rule matches, it returns a fallback response.
5. It saves each conversation turn to a CSV log file.

## Main Files

- `chatbot.py` - main chatbot application
- `logs/conversation_history.csv` - generated automatically after running the chatbot

## Customizing The Bot

To add a new intent, edit the `INTENTS` list in `chatbot.py` and add:

- an intent name
- regex patterns
- possible responses

To add a new domain answer, edit the `KNOWLEDGE_BASE` dictionary and add:

- a topic name
- keywords users might type
- the answer the bot should return
