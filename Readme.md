\# Assignment Submission – Shalvi

\#\# Overview  
This submission contains all required tasks for the QA \+ Automation assignment.

The assignment includes:  
1\. Manual QA Testing Report  
2\. n8n Automation Workflow  
3\. Bonus Uptime Monitoring Workflow

\# Task 1 – QA Testing Report

Performed manual functional and UI testing on the RealWorld demo application.

\#\# Areas Tested  
\- User Registration  
\- Login Functionality  
\- Article Creation  
\- Form Validation  
\- Profile Settings  
\- UI/UX Behavior  
\- API Request Behavior

\#\# Bugs Identified  
\- Weak password validation  
\- Multiple login API requests on repeated clicks  
\- Missing loading states  
\- Draft data loss after refresh  
\- Long tag input breaking UI  
\- Missing success feedback on profile update

\#\# Deliverable  
\- Task1\_QA\_Report.pdf

\---

\# Task 2 – n8n Automation Workflow

Built an automated workflow using n8n that fetches trending GitHub repositories and sends notifications to Discord.

\#\# Workflow Features  
\- Scheduled execution  
\- GitHub API integration  
\- Data transformation  
\- Conditional filtering  
\- Discord notifications  
\- Basic error handling

\#\# Workflow Steps  
1\. Schedule Trigger runs automatically  
2\. Fetch trending repositories from GitHub API  
3\. Transform repository data  
4\. Filter repositories based on star count  
5\. Fetch repository details  
6\. Send notifications to Discord channel

\#\# APIs Used  
\- GitHub Search API  
\- GitHub Repository API  
\- Discord Webhook API

\#\# Deliverables  
\- Task2\_Workflow\_Shalvi.json  
\- workflow\_screenshot.png  
\- execution\_screenshot.png

\---

\# Bonus Task – Uptime Monitor

Built a second n8n workflow that monitors application uptime every 5 minutes.

\#\# Features  
\- Periodic website health check  
\- HTTP status monitoring  
\- Downtime detection  
\- Discord alert notifications  
\- Basic monitoring workflow

\#\# Workflow Steps  
1\. Schedule Trigger executes every 5 minutes  
2\. Website/API endpoint is checked  
3\. HTTP status code is validated  
4\. Alert is sent if status is not 200

\#\# Deliverables  
\- Bonus\_UptimeMonitor\_Shalvi.json  
\- bonus\_workflow\_screenshot.png

\---

\# Technologies Used  
\- n8n  
\- GitHub API  
\- Discord Webhooks  
\- Manual QA Testing  
\- REST APIs

\---

\# Submission Files

\- Task1\_QA\_Report.pdf  
\- Task2\_Workflow\_Shalvi.json  
\- Bonus\_UptimeMonitor\_Shalvi.json  
\- workflow\_screenshot.png  
\- execution\_screenshot.png  
\- bonus\_workflow\_screenshot.png  
\- README.md

\---

\# Done by:-  
Shalvi  
