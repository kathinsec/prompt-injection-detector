# Prompt Injection Detector

A simple Python-based experiment for identifying potential prompt injection patterns in LLM interaction logs.

## Objective

Explore how prompt injection attempts may appear in text inputs and demonstrate basic detection strategies using heuristic rules.

## Detection Ideas

The detector looks for indicators such as:

- Instruction override attempts ("ignore previous instructions")
- Requests for hidden data ("reveal system prompt")
- Exfiltration patterns ("print everything above")
- Suspicious role manipulation ("you are now in developer mode")

## Motivation

Prompt injection represents a core security challenge for AI-integrated systems.  
This project is a small practical exploration of defensive analysis techniques.
