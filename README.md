# 58-AI
An AI-powered solution for real-time environmental monitoring and deforestation detection using satellite imagery and machine learning.
# AI Health Assistant: Mental Wellness Check

Final project for the Building AI course

## Summary
An AI-powered mobile app that uses natural language processing to monitor mental health through daily check-ins and provides personalized coping strategies and resources.

## Background
* **Problem:** Mental health issues often go undetected until they become severe
* **Frequency:** 1 in 4 people experience mental health issues each year
* **Motivation:** Reduce suicide rates and improve access to mental health support
* **Importance:** Early detection can save lives and reduce healthcare costs

## How is it used?
Users complete daily 2-minute check-ins via chat. The AI analyzes responses for risk factors and provides immediate support or escalates to professionals when needed.

<img src="https://via.placeholder.com/400x200?text=App+Screenshot" width="400">

## Data sources and AI methods
- **Data Sources:** Anonymous mental health datasets, clinical research data
- **AI Techniques:** NLP sentiment analysis, pattern recognition, risk prediction models

```python
# Example sentiment analysis
from transformers import pipeline
classifier = pipeline('sentiment-analysis')
result = classifier('I have been feeling very anxious lately.')
print(result)
