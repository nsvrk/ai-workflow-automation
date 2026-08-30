# 🤖 AI Automation Workflows with n8n

A collection of AI-powered automation workflows built with **n8n**, integrating Generative AI, APIs, messaging platforms, and automation tools to solve practical problems.

## 📌 Workflows

### 1. AI Resume Analyzer Agent

An AI-powered resume analysis workflow that evaluates a candidate's resume against a given Job Description and generates an ATS-style evaluation report.

**Workflow:**

`Telegram → Input Validation → Google Docs → Gemini AI → Report Generation → Gmail → Telegram Confirmation`

#### ✨ Features

* Accepts resume and Job Description through Telegram
* Extracts and validates a Google Docs resume link
* Retrieves resume content automatically from Google Docs
* Analyzes the resume against the provided Job Description
* Uses Google Gemini for AI-powered evaluation
* Generates an ATS compatibility score out of 100
* Evaluates:

  * Relevant technical experience
  * Content/experience relevance
  * Project building
  * Team leadership
  * Strengths
  * Skill gaps
  * Missing keywords
  * Improvement suggestions
  * Learning roadmap
* Extracts the candidate's name and email from the resume
* Generates a formatted HTML evaluation report
* Sends the complete report through Gmail
* Sends the final score and recommendation back through Telegram
* Includes error handling for invalid inputs, empty resumes, AI failures, and email failures

#### 🛠️ Technologies

* n8n
* Google Gemini
* Telegram Bot
* Google Docs API
* Gmail
* JavaScript
* AI Agents
* REST/API Integrations
* Prompt Engineering
* Workflow Automation

#### 📥 Input Format

The Telegram message expects the following format:

Resume Link:
`Your Google Docs Resume URL`

Job Description:
`Paste the job description here`

#### 📤 Output

The workflow generates an AI-powered resume evaluation containing:

* ATS Score
* Recommendation
* Technical evaluation
* Project evaluation
* Strengths
* Gaps
* Missing keywords
* Improvement suggestions
* Learning roadmap

The complete report is automatically delivered to the candidate's email.

---

### 2. Auto Email AI Agent

An AI-powered email assistant that uses an AI agent to understand a user's request and send emails through Gmail.

**Workflow:**

`Chat Trigger → AI Agent → Gmail`

#### ✨ Features

* Accepts natural-language email requests through the n8n chat interface
* Uses an AI Agent to understand the user's intent
* Automatically generates an appropriate email subject
* Generates the complete email body
* Adjusts tone based on the recipient/context:

  * Casual for friends
  * Professional for HR and work-related communication
  * Simple for normal communication
* Automatically uses the recipient's name in the greeting when provided
* Generates HTML-formatted email content
* Sends the email through Gmail
* Supports multiple AI models for experimentation

#### 🛠️ Technologies

* n8n
* AI Agents
* Ollama
* Qwen3
* Google Gemini
* Gmail
* Prompt Engineering
* HTML
* Workflow Automation

## 🧠 What I Learned

Through these workflows, I gained practical experience in:

* Designing AI-powered automation workflows
* Building and configuring AI agents
* Integrating Generative AI models into automation pipelines
* Working with REST APIs and external services
* Prompt engineering
* Processing and validating user input
* Connecting Telegram, Google Docs, Gmail, and AI services
* Creating structured AI outputs
* Handling workflow errors and fallback scenarios
* Building practical automation solutions using low-code tools and JavaScript

## 📂 Repository Structure

```text
n8n-ai-automation/
│
├── AI-Resume-Analyzer-Agent.json
├── Auto-Email.json
└── README.md
```

## ⚠️ Important

The workflow JSON files may contain references to external credentials used during development.

**Credentials and API keys should never be committed to GitHub.**

Before importing these workflows into another n8n instance, configure your own:

* Telegram credentials
* Google Docs credentials
* Gmail credentials
* Google Gemini API credentials
* Ollama credentials

The workflows may require modifications depending on the n8n version and configured integrations.

## 🚀 How to Use

1. Install or access an n8n instance.
2. Download the required `.json` workflow.
3. Import the workflow into n8n.
4. Configure your own credentials for the required services.
5. Review the AI model and API configurations.
6. Activate the workflow.
7. Test it with sample input.

## 👨‍💻 Author

**Nagam Sai Venkata Ravi Karthikeyan**

Computer Science & Artificial Intelligence Graduate

**Skills:** Python · Java · AI Agents · Generative AI · Prompt Engineering · MCP · n8n · REST APIs · Make.com · Pipedream · Flask · Automation

---

⭐ If you find these workflows useful, feel free to explore the repository and experiment with them.
