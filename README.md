# AI Sentiment Analysis

An AI-powered text sentiment analysis and classification workflow built with **n8n**, **Ollama**, and **Llama 3.2**.

## Project Overview

This project automatically analyzes text, identifies its sentiment, and stores the results in Google Sheets.

It demonstrates how AI models and workflow automation can work together to process unstructured text and produce structured business data.

## Key Features

- Automated text input and processing
- AI-powered sentiment analysis
- Sentiment classification: Positive, Negative, and Neutral
- Structured JSON output
- Automatic result storage in Google Sheets
- Analysis timestamp tracking

## Technologies Used

- n8n
- Ollama
- Llama 3.2
- JavaScript
- REST API
- HTTP Request
- JSON
- Google Sheets

## Workflow Architecture

1. Manual Trigger starts the workflow.
2. Edit Fields provides the input text.
3. HTTP Request sends the text to the local Ollama API.
4. Llama 3.2 analyzes the sentiment.
5. Code Node extracts structured JSON data.
6. IF Node routes the result based on sentiment.
7. Google Sheets stores the text, sentiment, reason
