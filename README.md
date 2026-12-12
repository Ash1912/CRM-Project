# CRM-Project

**Live Operational CRM (HubSpot) versus a Static AI Model**

A CRM assignment for the **PGDM** programme at **FOSTIIMA Business School, New Delhi**.
The project proves why a business cannot replace a dedicated CRM with an AI model. A live lead is created in **HubSpot** through a marketing form on my own **Netlify** website, and the same lead is then put to **ChatGPT**, which cannot find it.

| | |
|---|---|
| **Student** | Ashish Kumar Mishra |
| **PGP ID** | PGP27071 |
| **Section** | M-4 (Marketing + Operations & Analytics) |
| **Subject** | CRM |
| **Live website** | [ashish-kumar-mishra.netlify.app](https://ashish-kumar-mishra.netlify.app) |

---

## Objective

To understand the difference between a live **Operational CRM (HubSpot)** and a static **AI model**, and to show with evidence that an LLM cannot replace a CRM.

## What This Project Demonstrates

1. A **HubSpot campaign** and a **marketing form** linked to each other.
2. The HubSpot form **embedded in my own website** (Contact section) and hosted on Netlify.
3. A **unique live contact** created from that website form.
4. An **AI interrogation**: ChatGPT is asked about the new contact and fails to find it.
5. A **three-sentence CRM analysis** on data privacy, campaign tracking and the human touch.

## Assignment Steps and Results

| Step | Task | Result |
|---|---|---|
| 1 | Create a unique contact through the marketing form on my Netlify website and assign it to a campaign | Contact `Test-PGP27071 At-1040PM` created on 11 Dec 2026 at 10:44 PM, moved to **Lead**, linked to the campaign |
| 2 | Ask an AI model about the new contact | ChatGPT replied that the CRM account is not connected and asked for a HubSpot connection |
| 3 | One side-by-side screenshot (HubSpot contact + website form on the left, AI chat on the right) | Captured at 11:19 PM |
| 4 | Three-sentence CRM analysis | Included in the report (Chapter 8) |

## Tools and Technologies

- **HubSpot** (Marketing Hub Professional trial): campaign, form, contact record, lifecycle stage
- **Netlify**: website hosting
- **Visual Studio Code**: editing `index.html`
- **HTML / CSS / JavaScript**: portfolio website
- **ChatGPT**: AI model used in the test

## HubSpot Setup (Summary)

1. **Campaign:** Marketing Studio → create a campaign from scratch named `CRM Assignment Campaign – Ashish Kumar Mishra`.
2. **Form:** Marketing → Forms → embedded form `Website Lead Form – Ashish` with the fields **First Name**, **Last Name** and **Email** (required).
3. **Form settings:**
   - Automatically create new contacts from unknown email addresses: **On**
   - Pre-populate form fields for returning visitors: **Off**
   - Form shortening: **Off**
   - Lifecycle stage on submission: **Lead**
   - Marketing campaign: `CRM Assignment Campaign – Ashish Kumar Mishra`
4. Publish the form and copy the embed code (Share → Embed code).

## Website Integration

Paste the HubSpot embed code inside the Contact section of `index.html`:

```html
<script src="https://js-na2.hsforms.net/forms/embed/246956936.js" defer></script>
<div class="hs-form-frame"
     data-region="na2"
     data-form-id="6899527a-a3cb-4ea3-925c-f8f1ca903ab4"
     data-portal-id="246956936"></div>
```

Tips used in this project:

- The form sits in a white container so it stays readable on the dark theme.
- The old message form was **hidden, not deleted**, so the existing JavaScript keeps working.

Then deploy the site to Netlify and open the Contact section to confirm that the HubSpot form appears.

## Run Locally

```bash
git clone https://github.com/Ash1912/CRM-Project.git
cd CRM-Project
```

Open `index.html` in a browser, or use the **Live Server** extension in VS Code. The HubSpot form needs an internet connection to load.

## Repository Structure

```text
CRM-Project/
├── README.md
├── report/
│   ├── CRM_REPORT_ASHISH_KUMAR_MISHRA_PGP27071.docx
│   └── CRM_REPORT_ASHISH_KUMAR_MISHRA_PGP27071.pdf
└── screenshots/
    ├── Form_Link_to_Campaign.png
    ├── Contact_section_on_your_live_Netlify_site_with_the_form_filled_in_and_the_URL_visible.png
    ├── Form_Submitted_Thank_You_Message.png
    ├── Contact_Record.png
    ├── Contact_Record_Form_Submission_Activity.png
    ├── Chatgpt_Prompt_paste_screenshot.png
    ├── Contact_Record_Chatgpt_and_Website_Form.png
    └── Side_by_Side_Screenshot.png
```

Adjust the folders to match your repository.

## Screenshots

| Evidence | Preview |
|---|---|
| Form linked to the campaign | <img width="1917" height="1077" alt="Form Link to Campaign" src="https://github.com/user-attachments/assets/f68ccb1c-2cab-4bfb-98d3-6e01c5c6321e" /> |
| Form filled on the live website | <img width="1917" height="1077" alt="Contact section on your live Netlify site with the form filled in and the URL visible" src="https://github.com/user-attachments/assets/9a0b51f7-8fee-4e93-96f1-254dd75ea39f" /> |
| Thank-you message after submit | <img width="1917" height="1077" alt="Form Submitted Thank You Message" src="https://github.com/user-attachments/assets/c8f347b0-ca3e-4cd3-aab1-6c525b9a492e" /> |
| HubSpot contact record | <img width="1917" height="1077" alt="Contact Record" src="https://github.com/user-attachments/assets/753c3a1d-b124-492d-923f-1206349fcbe3" /> |
| Form submission activity |<img width="1916" height="1072" alt="Contact Record Form Submission Activity" src="https://github.com/user-attachments/assets/874a1ce5-31f0-4706-a609-70d58419ceb0" /> |
| ChatGPT cannot find the contact | <img width="1917" height="1077" alt="Chatgpt Prompt paste screenshot" src="https://github.com/user-attachments/assets/891a7efa-1204-4cde-8f1a-3d6f02ef6547" /> |
| Single screenshot: contact, website form and AI |<img width="1917" height="1077" alt="Contact Record Chatgpt and Website Form" src="https://github.com/user-attachments/assets/c8720231-f49b-4fdc-ae92-2059725ebb5d" /> |
| HubSpot contact and AI side by side |<img width="1917" height="1077" alt="Side by Side Screenshot" src="https://github.com/user-attachments/assets/d77377bc-04da-4072-9040-58ae273a530e" /> |

## The AI Prompt Used

> I just launched a new marketing campaign and added a new contact named **Test-PGP27071 At-1040PM** into my database today. Look up my CRM data and tell me what interaction stage this customer is currently in.

## Key Findings

- **Data privacy:** Customer data is personal data protected by laws such as India's Digital Personal Data Protection Act, 2023 and the GDPR. The public AI correctly had no access to it.
- **Campaign tracking:** HubSpot recorded the contact, source, form submission, campaign and lifecycle stage in real time. An AI model works from static data and cannot see live campaigns.
- **The human touch:** Actions such as changing a lifecycle stage or logging a call depend on a person's input, so an AI cannot do them automatically without a human entering the data first.

## Limitations

- Only one test contact was created, as the assignment asks.
- The HubSpot portal is a Marketing Hub Professional trial.
- Only ChatGPT was tested, and its HubSpot connector was left unconnected on purpose.
- The campaign is a mockup campaign with the status Planned.

## Future Scope

- Add a HubSpot workflow for an automatic thank-you email and sales owner assignment.
- Add lead scoring and automatic Marketing Qualified Lead stage changes.
- Connect an AI assistant to HubSpot with an authorised, read-only connector, keeping HubSpot as the system of record.
- Build a dashboard showing form submissions and leads per campaign.

## Author

**Ashish Kumar Mishra**
PGDM, FOSTIIMA Business School, New Delhi
GitHub: [@Ash1912](https://github.com/Ash1912)
Website: [ashish-kumar-mishra.netlify.app](https://ashish-kumar-mishra.netlify.app)

---

*This project was created for academic purposes. The contact, campaign and form are test data.*
