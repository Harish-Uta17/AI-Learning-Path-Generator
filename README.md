# AI Learning Path Generator 🚀

An AI-powered automation system that generates structured day-wise learning paths and automatically:

- Creates Google Docs with a complete curriculum
- Schedules Google Calendar study sessions
- Fetches learning resources using SerpAPI
- Uses AI Agents (Gemini/OpenAI) for intelligent planning

---

## 🧠 Features

- Beginner → Advanced structured curriculum generation
- AI-powered personalized learning roadmap
- Automatic Google Docs creation
- Automatic Google Calendar scheduling
- Learning resource research using SerpAPI
- Fully automated workflow using n8n
- Zero manual planning required
- End-to-end study plan automation

---

## 🏗️ Architecture

```text
User Input
     │
     ▼
AI Agent (Gemini/OpenAI)
     │
     ▼
SerpAPI Resource Research
     │
     ▼
Google Docs Generation
     │
     ▼
Google Calendar Event Creation
```

---

## ⚙️ Tech Stack

- n8n
- Google Gemini
- OpenAI
- SerpAPI
- Google Docs API
- Google Calendar API

---

## 📸 Screenshots

### 🔄 n8n Workflow

![Workflow](https://github.com/Harish-Uta17/AI-Learning-Path-Generator/blob/main/screenshots/Workflow.png?raw=true)

### 📄 Google Docs Output

![Google Docs Output](https://github.com/Harish-Uta17/AI-Learning-Path-Generator/blob/main/screenshots/Google%20Doc%20Output.png?raw=true)

### 📅 Google Calendar Event

![Google Calendar Event](https://github.com/Harish-Uta17/AI-Learning-Path-Generator/blob/main/screenshots/Calender%20Event.png?raw=true)

---

## 🚀 How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/Harish-Uta17/AI-Learning-Path-Generator.git
cd AI-Learning-Path-Generator
```

### 2. Import Workflow

Import the workflow file into n8n:

```text
src/workflow/AI Learning Path Generator.json
```

### 3. Configure Credentials

Add the required credentials in n8n:

- Google Docs API
- Google Calendar API
- Gemini API or OpenAI API
- SerpAPI

### 4. Trigger the Workflow

Provide a learning topic such as:

```text
Data Analytics
AWS Cloud Practitioner
Machine Learning
Web Development
```

### 5. Generate Learning Path

The workflow automatically:

- Creates a structured learning roadmap
- Finds high-quality learning resources
- Generates a Google Document
- Creates Google Calendar study sessions

---

## 📂 Project Structure

```text
AI-Learning-Path-Generator/
│
├── src/
│   └── workflow/
│       └── AI Learning Path Generator.json
│
├── screenshots/
│   ├── Workflow.png
│   ├── Google Doc Output.png
│   └── Calender Event.png
│
├── docs/
│
├── .env.example
├── README.md
│
└── package.json
```

---

## 🔄 Workflow Overview

1. User submits a learning topic.
2. AI Agent creates a day-wise curriculum.
3. SerpAPI searches for relevant learning resources.
4. Google Docs API generates a formatted study document.
5. Google Calendar API schedules study sessions automatically.
6. User receives a complete learning roadmap ready to follow.

---

## 🎯 Example Use Cases

- Data Analytics Roadmap
- AWS Certification Preparation
- Machine Learning Learning Path
- Web Development Curriculum
- Interview Preparation Schedule
- Custom Skill Development Plans

---

## 🔗 Project Resources

- Workflow JSON: `src/workflow/AI Learning Path Generator.json`
- Screenshots: `screenshots/`
- Documentation: `docs/`

---

## 🌟 Key Benefits

- Saves hours of manual planning
- Personalized AI-generated curriculum
- Automatically schedules study sessions
- Centralized learning resources
- Beginner-to-advanced progression
- Fully automated through n8n

---

## 👨‍💻 Author

**Harish Uta**

GitHub: https://github.com/Harish-Uta17

---

## ⭐ Support

If you found this project useful, please consider giving it a **Star ⭐** on GitHub to support the project and future updates.