# Praktikum Wirtschaftsinformatik – Exercise Sheet 4
**Course:** Praktikum Wirtschaftsinformatik  
**Supervisor:** Prof. Dr. Mirjam Minor, M.Sc. Tolga Tel  

## Overview
This exercise sheet covers two approaches to extracting and annotating 
information from BPMN process models using Generative AI and Haystack pipelines.

## Notebooks

### E4_1.ipynb – Structured Outputs (Exercise 1)
Extracts task names from BPMN descriptions using structured JSON output.
- **Data Structure:** Pydantic model (`TaskNames`) defining a list of task names
- **Custom Component:** `OutputValidator` – validates LLM output against the 
  Pydantic schema and loops back on invalid JSON
- **Generator:** Ollama (LLaMA 3.2, temperature=0 for determinism)
- **Tested on:** 3 descriptive texts with manual Precision & Recall evaluation

### E4_2.ipynb – Annotation (Exercise 2)
Annotates existing textual BPMN descriptions with BPMN-style XML tags.
- **Pipeline:** Plain LLM (no retrieval/document store)
- **Prompt:** Role prompting instructing the LLM to wrap process elements 
  with tags like `<bpmn:task>`, `<bpmn:startEvent>`, etc.
- **Generator:** Ollama (LLaMA 3.1:8b, temperature=0)
- **Tested on:** 3 BPMN-text pairs with manual Precision & Recall evaluation

## Requirements
- Python 3.11+
- Haystack
- haystack-integrations (Ollama)
- Pydantic
- Colorama
- Ollama running locally on port 11434

## How to Run
1. Start Ollama: `ollama run llama3.2` (E4_1) / `ollama run llama3.1:8b` (E4_2)
2. Run notebooks cell by cell