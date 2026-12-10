# SAP project notes

[Türkçe](README.md) · [Ali Emre Altuntaş’s portfolio](https://aliemrealtuntas.com/en/)

These notes describe problems I worked on with finance, warehouse, purchasing and HR teams. Each example explains what the user needed to do and which part I developed or configured in SAP.

## Applications I built with business teams

| Project | What the user can do | My contribution |
| --- | --- | --- |
| Financial information system · SAP FI | Finance staff review bank accounts, transactions and the combined balance on one screen. | I built the account and transaction view and worked on reconciliation between MT940 bank statement entries and FI records. |
| Online payment posting · SAP FI | Finance staff trace a payment from the payment platform to its accounting entry in SAP. | I integrated the payment platform with SAP and automated the posting of incoming payments. |
| Handheld bin-to-bin transfers · SAP WM | Warehouse staff select the source and destination storage bins on a handheld device and transfer stock. | I developed the Fiori/SAPUI5 screen for this warehouse task. |
| Purchasing approvals · SAP MM | Purchase requisitions and purchase orders follow the approval levels that apply to each document. | I configured release strategies for both document types. |
| Employee self-service portal · SAP HCM | Employees can request leave, record equipment handovers and returns, and look up inventory in one portal. | I developed the employee screens for these workflows using BSP and Fiori. |
| Project schedules · SAP PS and Microsoft Project Server | Project teams can use schedule data from their planning tool in SAP. | I developed the integration that transfers schedule data between the two systems and checks it for consistency. |

## Integration examples

- **Jira and Slack.** I built a flow that creates a trackable Jira issue from an SAP request. In the Slack approval flow, a decision on the message card updates the request in SAP. [Jira](https://aliemrealtuntas.com/projects/jira/) · [Slack](https://aliemrealtuntas.com/projects/slack/)
- **WhatsApp.** I built a flow that sends a PDF from SAP as a WhatsApp document and returns the recipient’s reply to SAP. [WhatsApp example](https://aliemrealtuntas.com/projects/whatsapp/)
- **Microsoft 365.** I used Microsoft Graph to build separate modules for sending email, creating Teams meetings and accessing SharePoint files from SAP. [Microsoft Graph example](https://aliemrealtuntas.com/projects/graph/)
- **Active Directory and LDAP.** I built a report that flags accounts disabled in the directory but still active in SAP, and a component that verifies portal sign-ins against the company directory. [Account comparison](https://aliemrealtuntas.com/projects/directory/) · [Portal sign-in](https://aliemrealtuntas.com/projects/ldap/)

## Projects with public source code and setup guides

### SAP HCM · SGK Vizite

[![Project cover showing how an SGK sick leave report relates to an SAP absence record.](https://raw.githubusercontent.com/Cheditte/abap-sgk-vizite/main/docs/img/vizite-cover.png)](https://github.com/Cheditte/abap-sgk-vizite/blob/main/WALKTHROUGH.md)

HR teams can review sick leave reports from Türkiye’s Social Security Institution (SGK), compare them with SAP absence records and prepare employer notifications. I checked connectivity from SAP to SGK with synthetic credentials. Retrieving reports, writing an absence and submitting a notification with a real employer account remain unverified.

[Illustrated walkthrough](https://github.com/Cheditte/abap-sgk-vizite/blob/main/WALKTHROUGH.md) · [Source code](https://github.com/Cheditte/abap-sgk-vizite)

### Other open-source tools

| Project | What it helps you do |
| --- | --- |
| [TCMB exchange rates](https://github.com/Cheditte/abap-tcmb-rates) | Compare rates published by Türkiye’s central bank with the values in SAP and save the selected rates. |
| [SAP inbound mail](https://github.com/Cheditte/abap-imap-inbound) | Process incoming messages and their attachments from an IMAP mailbox in SAP. |
| [Netgsm SMS](https://github.com/Cheditte/abap-sms-netgsm) | Prepare an SMS in SAP and preview the recipients, segment count and estimated credit use before sending. |
| [Duplicate business partners](https://github.com/Cheditte/abap-partner-duplicates) | Find possible duplicate customer and supplier records and review the fields that match. |
