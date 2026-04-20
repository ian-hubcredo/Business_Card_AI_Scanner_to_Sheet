# Extracting Details from Business Cards and Images

## Overview

This automation lets you **capture contact information at events by either uploading a business card photo or manually entering details through a form**. If you upload a business card image, AI (GPT-4o-mini) reads the card and extracts the name, email, company, job title, and phone number automatically. If you type the details manually, they go straight to the sheet. Either way, everything ends up organized in a Google Sheet with timestamps and notes.

## How It Works

```
Form (Image or Manual Entry) -> Check if Image Uploaded -> AI Extract (if image) or Direct Save (if manual) -> Google Sheets
```

### Workflow Diagram

```mermaid
flowchart TD
    A["Form\nUpload card or enter details"] --> B["Convert to Base64"]
    B --> C{"Image Uploaded?"}
    C -- "No image" --> D["Google Sheets\nSave manual entry"]
    C -- "Image uploaded" --> E["Convert to File"]
    E --> F["GPT-4o-mini\nAnalyze business card"]
    F --> G["Extract JSON\nParse contact data"]
    G --> H["Google Sheets\nSave extracted data"]

    style A fill:#1B3A4B,color:#fff
    style C fill:#3D5A80,color:#fff
    style D fill:#274C36,color:#fff
    style F fill:#2C5F7C,color:#fff
    style H fill:#274C36,color:#fff
```

### Workflow Steps

1. **Form Trigger** - User uploads a business card image (or badge scan) and/or enters contact details manually, plus any notes.
2. **Convert to Base64** - Converts the uploaded image to base64 for AI processing.
3. **Check Image** - Routes to AI extraction if an image was uploaded, or directly to the sheet if only manual data was provided.
4. **AI Analysis (GPT-4o-mini)** - Reads the business card image and extracts full name, email, company name, job title, and phone number as structured JSON.
5. **Parse JSON** - Cleans the AI output and extracts the structured contact data.
6. **Google Sheets** - Saves the contact information (date, name, email, company, phone, notes) to the Badge Scans sheet.

## Integrations

- **OpenAI (GPT-4o-mini)** - Business card image analysis
- **Google Sheets** - Contact data storage

## Setup

1. Import `Extracting_details_from_business_cards_and_image.json` into your n8n instance.
2. Update credentials for OpenAI and Google Sheets.
3. Update the Google Sheet document ID to point to your contact tracking sheet.
4. Activate the workflow and use the form to capture contacts at events.
