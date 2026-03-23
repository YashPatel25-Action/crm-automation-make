# 🤖 CRM Automation — Make.com

![Make.com](https://img.shields.io/badge/Make.com-WORKFLOW-6366f1?style=for-the-badge&logo=make&logoColor=white)
![Typeform](https://img.shields.io/badge/Typeform-TRIGGER-262627?style=for-the-badge&logo=typeform&logoColor=white)
![HubSpot](https://img.shields.io/badge/HubSpot-CRM-ff7a59?style=for-the-badge&logo=hubspot&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-ChatGPT-412991?style=for-the-badge&logo=openai&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-LLM-f55036?style=for-the-badge&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-EMAIL-EA4335?style=for-the-badge&logo=gmail&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

> A fully automated CRM pipeline built with Make.com. It watches Typeform responses, creates HubSpot CRM contacts, generates personalized AI-powered email replies using Groq/OpenAI, and sends them via Gmail — all with zero human intervention.

---

## 📚 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Workflow Architecture](#workflow-architecture)
- [How It Works](#how-it-works)
- [Setup & Installation](#setup--installation)
- [Connections Required](#connections-required)
- [Note](#note)
- [License](#license)

---

## 📖 Overview

This Make.com scenario automates the complete lead-to-response CRM pipeline. When a new lead fills out a Typeform form, the automation instantly:

1. Captures the response
2. Creates a contact in HubSpot CRM
3. Uses AI (Groq / OpenAI) to write a personalized reply
4. Sends the email via Gmail automatically

No manual work required. The entire flow runs 24/7.

---

## ✨ Features

- ✅ **Auto Lead Capture** — Watches Typeform for new submissions in real time
- ✅ **CRM Integration** — Automatically creates or updates contacts in HubSpot
- ✅ **AI Email Generation** — Uses Groq/OpenAI to write personalized responses
- ✅ **Auto Email Sending** — Sends AI-generated emails via Gmail instantly
- ✅ **Zero Human Intervention** — Fully automated end-to-end pipeline
- ✅ **Scalable** — Handles multiple leads simultaneously

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| **Make.com** | Workflow automation platform |
| **Typeform** | Lead capture form trigger |
| **HubSpot CRM** | Contact management & CRM |
| **Groq / OpenAI** | AI-powered email reply generation |
| **Gmail** | Sending automated emails |

---

## 🏗️ Workflow Architecture

```
Typeform (New Response)
        ↓
HubSpot CRM (Create Contact)
        ↓
Groq / OpenAI (Generate Personalized Email)
        ↓
Gmail (Send Email to Lead)
```

---

## ⚙️ How It Works

### Step 1 — Typeform Trigger
Make.com watches your Typeform for new completed responses. As soon as someone submits the form, the automation triggers instantly.

### Step 2 — HubSpot CRM
The lead's details (name, email, phone, etc.) from the Typeform response are automatically mapped and a new contact is created in HubSpot CRM.

### Step 3 — AI Email Generation
The lead's form answers are sent to Groq/OpenAI. The AI reads the context and generates a personalized, professional email reply tailored to that specific lead.

### Step 4 — Gmail Send
The AI-generated email is automatically sent to the lead's email address via Gmail with the subject line **"Thank you for reaching out!"**

---

## 🚀 Setup & Installation

### 1. Download the Blueprint
Download `CRM_Automation.json` from this repository.

### 2. Import into Make.com
1. Log in to [Make.com](https://make.com)
2. Go to **Scenarios** → click **"..."** → **Import Blueprint**
3. Upload `CRM_Automation.json`
4. Click **Save**

### 3. Reconnect All Accounts
After importing, reconnect each module with your own credentials (see below).

### 4. Set Your Typeform Form ID
In the Typeform module, select your own form from the dropdown.

### 5. Activate the Scenario
Toggle the scenario to **ON** and run a test submission.

---

## 🔗 Connections Required

| Service | What You Need |
|---------|--------------|
| **Typeform** | Typeform account + OAuth connection |
| **HubSpot** | HubSpot CRM account + OAuth connection |
| **Groq** | Groq API Key from [console.groq.com](https://console.groq.com) |
| **Gmail** | Google account + OAuth connection |

---

## ⚠️ Note

All API keys and connection IDs have been removed from the JSON file for security.
You must reconnect your own accounts after importing the blueprint into Make.com.

---

## 📄 License

This project is licensed under the MIT License — feel free to use, modify, and share.

---

## 👤 Author

**Yash Patel**
- GitHub: [@YashPatel25-Action](https://github.com/YashPatel25-Action)
- LinkedIn: [Yash Patel](https://www.linkedin.com/in/yash-patel-bab511198)
All API keys and connection IDs have been removed.
You must reconnect your own accounts after importing.
