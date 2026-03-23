# CRM Automation — Make.com

A Make.com automation scenario that watches Typeform responses, 
creates HubSpot CRM contacts, generates AI replies using Groq/OpenAI, 
and sends personalized emails via Gmail.

## Integrations Used
- Typeform — watches for new form submissions
- HubSpot CRM — creates/updates contact records
- Groq / OpenAI — generates a personalized email reply
- Gmail — sends the AI-generated email to the lead

## How to Import
1. Download `CRM_Automation.json`
2. Open Make.com → Scenarios → Import Blueprint
3. Upload the JSON file
4. Reconnect your own accounts:
   - Typeform connection
   - HubSpot connection
   - Groq API key (get from console.groq.com)
   - Gmail connection
5. Set your Typeform Form ID
6. Activate the scenario

## ⚠️ Note
All API keys and connection IDs have been removed.
You must reconnect your own accounts after importing.
