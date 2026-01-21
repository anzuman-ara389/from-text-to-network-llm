Submitted by: Anzuman Ara
Student ID: 20241266
Module: Natural Language Processing and Network Analysis
Programme: MSc Business Data Science
# From Text to Network with LLMs — S&P 500 Earnings Call Transcripts

## Overview
This project demonstrates how unstructured text can be transformed into a network using a Large Language Model (LLM) and simple network analysis.

A subset of S&P 500 earnings call transcripts is used to extract the types of risks companies discuss. These extracted relationships are then represented as a network to analyze important risks and companies.

## Dataset
- S&P 500 earnings call transcripts (Hugging Face)
- A small, recent subset is selected for efficiency and clarity

## Method
1. Extract company-level risks from text using an LLM (JSON output)
2. Store results as structured tables and triples
3. Build a company–risk bipartite network
4. Analyze the network using weighted degree centrality

## Key Results
- Inflation, interest rates, and supply chain risks appear most frequently
- Some companies discuss a broader set of risks than others
- Companies are connected through shared risk discussions

## Limitations
- LLM outputs may contain noise
- Risk mentions do not imply actual financial exposure
- Results depend on the chosen subset

## How to Run
Install dependencies from `requirements.txt` and run:
`from_text_to_network_sp500_risks_llm.ipynb`
