# AI Google Forms Auto-Responder (Make.com)

An automated customer and visitor response workflow built with **Make**, **Google Forms**, **Google Sheets**, **OpenAI**, and **Gmail**. Whenever a user submits a Google Form, the system captures their details, generates a polite, personalized confirmation email using AI, and sends it automatically.

## Tech Stack
- **Automation Platform:** Make (formerly Integromat)
- **Form & Data Capture:** Google Forms + Google Sheets
- **AI Model:** OpenAI
- **Email Delivery:** Gmail

## How the Workflow Works
1. **Form Submission (`Google Forms` → `Google Sheets`):** Captures the user's name, email, message, and submission timestamp into a connected Google Sheet (`message (Responses)`).
2. **Trigger (`Google Sheets - Watch New Rows`):** Detects each new form submission row in real time.
3. **AI Response Generation (`OpenAI - Create a Completion`):** Uses structured prompt engineering to draft a friendly, personalized confirmation email referencing the user's name, message, and submission time.
4. **Automated Delivery (`Gmail - Send an Email`):** Sends the AI-generated confirmation email directly to the submitter's email address.

## Workflow Architecture
![Make Workflow Screenshot](<Screenshot 2026-12-07 064711.png>)


## How to Use This Blueprint
1. Download the `.json` blueprint file from this repository.
2. Open Make and create a **New Scenario**.
3. Click **`...` (More)** on the bottom toolbar → **Import Blueprint** and upload the `.json` file.
4. Link your own Google Forms/Sheets, OpenAI, and Gmail connections and map your sheet columns.
