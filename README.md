# 🦷 AI Receptionist for a Dental Clinic

An AI-powered virtual receptionist that automates patient interactions for a dental clinic using **ElevenLabs Conversational AI**, **n8n**, and **Cal.com**.

The assistant can answer patient queries, explain dental implant procedures, collect patient information, schedule consultations, and transfer calls to the clinic when required.

---

## 🚀 Features

- 🎙️ Natural voice conversations using ElevenLabs
- 👤 Identifies new and existing patients
- ❓ Answers frequently asked questions about dental treatments
- 🦷 Explains dental implant procedures
- 📋 Collects patient details
- 📅 Books consultations using Cal.com
- 🔄 Transfers calls to clinic staff when necessary
- ⚡ Automates backend workflows using n8n
- 📝 Stores patient interactions for future reference

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| ElevenLabs | Voice AI & Conversational Agent |
| n8n | Workflow Automation |
| Cal.com | Appointment Scheduling |
| Webhooks | Communication between services |

---

## 🏗️ System Architecture

```
Patient
    │
    ▼
ElevenLabs Voice Agent
    │
    ▼
Webhook
    │
    ▼
n8n Workflow
    │
    ├── Check Patient
    ├── Store/Retrieve Patient Data
    ├── Log Interaction
    └── Schedule Consultation
            │
            ▼
        Cal.com
            │
            ▼
Appointment Confirmation
```

---

## 🔄 Workflow Overview

### ElevenLabs

The conversational AI:

- Greets patients
- Identifies new/existing patients
- Answers FAQs
- Explains dental implants
- Collects patient information
- Initiates consultation booking
- Transfers calls when required

---

### n8n

The automation workflow:

- Receives patient data through a webhook
- Checks whether the patient already exists
- Stores or retrieves patient information
- Logs every interaction
- Connects with Cal.com for appointment scheduling

---

## 📷 Project Screenshots

### ElevenLabs Conversation Flow

> Add screenshot here

![ElevenLabs Workflow](assets/elevenlabs-workflow.png)

---

### n8n Automation Workflow

> Add screenshot here

![n8n Workflow](assets/n8n-workflow.png)

---

### Booking Confirmation

> Add screenshot here

![Booking](assets/booking.png)

---

## 🎥 Demo

Add your demo video here.

Example:

https://github.com/your-demo-link

or

YouTube Demo

---

## 📁 Repository Structure

```
AI-Receptionist/
│
├── README.md
├── assets/
│   ├── elevenlabs-workflow.png
│   ├── n8n-workflow.png
│   ├── booking.png
│   └── architecture.png
│
├── workflows/
│   └── ai-receptionist.json
│
└── prompts/
    ├── system-prompt.md
    └── clinic-knowledge.md
```

---

## 📌 Future Improvements

- Google Calendar Integration
- Email Confirmation
- SMS Notifications
- Multi-language Support
- CRM Integration
- Analytics Dashboard

---

## 👩‍💻 Author

**Sanika Kale**

Artificial Intelligence & Data Science  
IIT Jodhpur
