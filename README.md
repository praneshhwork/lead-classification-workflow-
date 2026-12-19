# 🚀 AI Lead Classification Workflow – Hot, Warm & Cold | n8n

An automated lead capture and qualification system built using **n8n, Webhooks, Google Sheets, and Email Notifications**.

This workflow automatically captures incoming business leads, validates customer information, classifies leads into Hot, Warm, and Cold categories, stores the results in Google Sheets, and sends notifications to the sales team.

## 📌 Project Overview

Managing business leads manually can be time-consuming and inefficient.

This project automates the lead qualification process using n8n. When a customer submits their information through a form, the webhook receives the data and evaluates the lead based on budget, email domain, and data completeness.

Based on the qualification rules, each lead is categorized as:

- 🔥 **Hot Lead** – High-priority prospects with strong business potential.
- 🌤️ **Warm Lead** – Potential customers who may need further engagement.
- ❄️ **Cold Lead** – Low-priority prospects or submissions with incomplete information.

The classified leads are automatically stored in Google Sheets for easy tracking and management.

## ✨ Features

- 🔗 **Webhook Integration** – Captures incoming leads from forms or applications.
- 🧹 **Data Validation** – Checks required fields and email formats.
- 🤖 **Lead Classification** – Automatically categorizes leads into Hot, Warm, and Cold.
- 📊 **Google Sheets Integration** – Stores all qualified leads.
- 📧 **Email Notifications** – Sends immediate notifications for Hot leads.
- 💬 **Slack Notifications** – Alerts the sales team about high-priority leads.
- 📁 **Lead Management** – Separates Warm and Cold leads for better follow-up.
- ⏰ **Timestamp Tracking** – Records when each lead is received.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Webhook | Lead data collection |
| IF / Switch | Lead classification |
| JavaScript | Data validation and processing |
| Google Sheets | Lead storage and management |
| Gmail | Email notifications |
| Slack | Sales team notifications |
| JSON | Data exchange format |

## 🔄 Workflow Architecture

The automation follows this process:

1. **Webhook Trigger** – Receives customer lead information.
2. **Data Validation** – Checks required fields and email format.
3. **Lead Qualification** – Evaluates budget, email domain, and data completeness.
4. **Lead Classification** – Categorizes the lead as Hot, Warm, or Cold.
5. **Switch / IF Node** – Routes leads into the appropriate category.
6. **Google Sheets** – Stores lead information and qualification status.
7. **Notifications** – Sends alerts for Hot leads and manages follow-up records for Warm and Cold leads.

## 📋 Lead Classification Rules

The workflow uses the following qualification logic:

| Lead Category | Classification Criteria |
|---|---|
| 🔥 Hot | High budget AND corporate email domain |
| 🌤️ Warm | Medium budget OR personal email with good data completeness |
| ❄️ Cold | Low budget OR missing required fields OR free email domain |

**Note:** The workflow should validate required fields first and apply a defined rule priority so that incomplete submissions are not accidentally classified as Hot.

## 📥 Example Input Data

The webhook receives customer information in JSON format.

```json
{
  "name": "John Smith",
  "email": "john@company.com",
  "phone": "+919876543210",
  "company": "ABC Real Estate",
  "budget": 75000,
  "source": "Website"
}
```

## 📊 Lead Classification Examples

| Name | Budget | Email Type | Category |
|---|---:|---|---|
| John Smith | 75,000 | Corporate | 🔥 Hot |
| Sarah | 30,000 | Personal | 🌤️ Warm |
| David | 5,000 | Free | ❄️ Cold |

## 📁 Google Sheets Structure

The workflow stores all incoming leads with the following columns:

| Column | Description |
|---|---|
| Name | Customer name |
| Email | Customer email |
| Phone | Contact number |
| Company | Business name |
| Budget | Customer budget |
| Source | Lead source |
| Status | Hot / Warm / Cold |
| Timestamp | Submission date and time |

The workflow can use separate spreadsheet tabs:

- **All Leads** – Stores every incoming lead.
- **Warm Leads** – Stores leads requiring follow-up.
- **Cold Leads** – Stores low-priority or incomplete leads.

## 🔔 Notification System

### 🔥 Hot Leads
- Immediate email notification to the sales team.
- Slack notification with customer and budget details.
- Priority follow-up.

### 🌤️ Warm Leads
- Stored in the Warm Leads spreadsheet tab.
- Available for future follow-up.

### ❄️ Cold Leads
- Stored in the Cold Leads spreadsheet tab.
- Archived for future reference.

## ⚙️ Requirements

Before running this project, make sure you have:

- n8n (self-hosted or cloud).
- Google account.
- Google Sheets spreadsheet.
- Gmail credentials configured in n8n.
- Slack credentials (if using Slack notifications).
- Basic knowledge of JSON and webhook requests.

## 🚀 Installation & Setup

### Step 1: Create the Webhook

1. Open your n8n instance.
2. Create a new workflow.
3. Add a Webhook Trigger node.
4. Set HTTP Method to `POST`.
5. Configure the webhook path:

```text
lead-submission
```

### Step 2: Configure Data Validation

Add an IF or Code node to:

- Check that required fields are not empty.
- Validate email format.
- Check that the budget is a valid number.
- Handle invalid submissions.

### Step 3: Configure Lead Classification

Use IF or Switch nodes to evaluate:

- Customer budget.
- Corporate or personal email domain.
- Data completeness.

Route each lead into the appropriate category.

### Step 4: Connect Google Sheets

1. Create a Google Spreadsheet.
2. Add the required column headers.
3. Connect Google Sheets credentials in n8n.
4. Configure the Append Row operation.
5. Map incoming customer information and classification status.

### Step 5: Configure Notifications

- Connect Gmail for Hot lead email alerts.
- Connect Slack for sales team notifications.
- Configure Warm and Cold lead storage.

### Step 6: Test and Activate

1. Send sample lead data to the webhook test URL.
2. Verify the lead classification.
3. Check Google Sheets for the stored information.
4. Verify that Hot lead notifications are delivered.
5. Activate the workflow and use the production webhook URL.

## 📂 Project Structure

```text
AI-Lead-Classification/
│
├── README.md
├── lead-classification-workflow.json
│
└── screenshots/
    ├── workflow.png
    ├── hot-lead.png
    ├── warm-lead.png
    └── cold-lead.png
```

## 🎯 Use Cases

- Real estate lead management.
- Sales lead qualification.
- Customer inquiry management.
- Business contact forms.
- Marketing campaign lead collection.
- Automated sales pipelines.

## 📈 Future Improvements

- Integrate AI-powered lead scoring.
- Add automatic follow-up emails.
- Create a sales performance dashboard.
- Integrate CRM platforms.
- Add duplicate lead detection.
- Generate lead qualification reports.
- Automate follow-up reminders for Warm leads.

## 👨‍💻 Author

Created as a hands-on **n8n AI & Business Process Automation Project**.

## ⭐ Support

If you find this project useful, consider giving this repository a ⭐ on GitHub!

---

**Built with ❤️ using n8n Automation.**
