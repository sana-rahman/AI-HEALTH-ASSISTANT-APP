# Agentic AI Health Assistant App - Demo Document

## Project Title

Agentic AI Health Assistant App

## Project Overview

This project is an AI-powered health assistant application designed to collect user symptoms, understand the health concern using a Large Language Model (LLM), ask follow-up questions, analyze the risk level, and provide safe next-step recommendations.

The project can be described as an agentic AI project because the assistant does more than return a single response. It follows a goal-based workflow: understand the user problem, collect missing information, use rules or tools for triage, and generate a care recommendation.

## What Is Agentic AI in This Project?

Agentic AI means the system can act like an intelligent assistant that follows steps to complete a goal. In this project, the goal is to help the user understand possible health risk and guide them toward safe next steps.

The AI agent can:

- Understand user symptoms
- Ask follow-up questions
- Analyze risk level
- Use predefined health rules or tools
- Generate a care recommendation
- Warn the user about emergency symptoms

## What Is the LLM in This Project?

LLM stands for Large Language Model.

In this project, the LLM is the AI model that understands the user's natural language input and generates helpful responses. For example, if the user enters symptoms such as fever, headache, or body pain, the LLM reads the message, identifies important details, and creates a conversational response.

Examples of LLMs include:

- OpenAI GPT models
- Azure OpenAI models
- Claude
- Gemini
- Llama

If the project is not yet connected to an actual LLM, it can be described as an AI health assistant prototype designed to integrate with an LLM.

## Project Goal

The goal of the project is to build an AI health assistant that:

- Accepts user symptoms
- Understands the user's health concern
- Asks follow-up questions when required
- Performs basic health triage
- Classifies the risk level
- Provides safe care recommendations
- Displays emergency warnings when needed

## Step-by-Step Demo Flow

### Step 1: User Enters Health Concern

The user opens the app and enters a health-related query.

Example:

```text
I have fever, headache, and body pain for 2 days.
```

The frontend collects the user input and sends it to the AI assistant.

### Step 2: Send Input to AI Agent

The application sends the user's message to the AI agent.

The AI agent uses the LLM to understand:

- Symptoms
- Duration
- Severity
- Possible warning signs
- Basic user context, if provided

### Step 3: Agent Asks Follow-Up Questions

Instead of giving an immediate final answer, the agent can ask follow-up questions to collect missing information.

Example:

```text
Do you also have cough, chest pain, breathing difficulty, vomiting, or high fever?
```

This makes the project more agentic because the AI follows a multi-step workflow.

### Step 4: Agent Performs Health Triage

After collecting enough details, the agent classifies the health concern into a risk level.

Example risk levels:

- Low Risk
- Medium Risk
- High Risk
- Emergency

Example logic:

- Mild fever for 1 day: Low Risk
- Fever for more than 3 days: Medium Risk
- Severe chest pain or breathing difficulty: Emergency

### Step 5: Agent Uses Rules or Tools

To make the project more agentic, the assistant can use simple tools or predefined logic.

Example tools:

- Symptom checker function
- Risk scoring function
- Emergency warning detector
- Medicine reminder function
- Doctor appointment suggestion
- Health history lookup

Example rule:

```text
If breathing difficulty is detected, classify the case as Emergency.
```

### Step 6: Agent Generates Recommendation

The assistant generates a safe and helpful response based on the user's symptoms and risk level.

Example:

```text
Based on your symptoms, this appears to be a medium-risk condition. You should rest, drink fluids, monitor your temperature, and consult a doctor if symptoms continue for more than 3 days.
```

The assistant should also include a safety message:

```text
This assistant does not replace a doctor. Please consult a medical professional for diagnosis or treatment.
```

### Step 7: Display Final Care Plan

The app displays a simple care plan for the user.

The care plan can include:

- Summary of symptoms
- Risk level
- Recommended next steps
- When to contact a doctor
- Emergency warning signs

### Step 8: Store or Display History

For demo purposes, the app can show previous health interactions or stored health check history.

Example:

```json
{
  "symptoms": ["fever", "headache", "body pain"],
  "riskLevel": "Medium",
  "recommendation": "Consult a doctor if symptoms continue"
}
```

## Simple Architecture

```text
Frontend UI
   |
   v
User Symptom Input
   |
   v
AI Agent
   |
   v
LLM + Health Rules/Tools
   |
   v
Risk Analysis
   |
   v
Care Recommendation
   |
   v
Display Result in UI
```

## Demo Script

You can explain the project during your demo like this:

```text
This is an Agentic AI Health Assistant app. The user enters symptoms into the application. The AI agent understands the symptoms using an LLM, asks follow-up questions, checks the risk level using health rules or tools, and generates a safe care recommendation. The app also displays emergency warning signs and reminds the user to consult a medical professional.
```

## Resume or Project Description

You can describe the project like this:

```text
Built an agentic AI healthcare assistant that collects user symptoms, performs multi-step reasoning using an LLM, applies basic health triage rules, and generates personalized care recommendations with safety warnings.
```

## Important Safety Note

This project is for educational and demo purposes only. It should not be used as a replacement for professional medical advice, diagnosis, or treatment. Users should always consult a qualified medical professional for health concerns.

