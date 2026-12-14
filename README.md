# Hi 👋, I'm May Thinn Thinn Khaing

### Data Analyst | System Analyst | Application Support Analyst | .NET Developer

[![Profile Views](https://komarev.com/ghpvc/?username=MayThinnThinnKhaing&label=Profile%20Views&color=0e75b6&style=flat)](https://github.com/MayThinnThinnKhaing)

---

## 👩‍💻 About Me

I'm an **IT professional with 17+ years of experience** across on more Data Analyst, Application Support and Consulting on ERP systems (Microsoft Dynamics 365 Business Central, Dynamics 365 Finance & Operations, Navision), database administration, and .NET web development.

My career has centered on keeping critical business systems running and evolving — from performing data migration and data mapping, user training through a Navision-to-Dynamics 365 upgrade, APIs development and internal automation tools that replaced manual reporting work with repeatable processes.

I'm currently pursuing a **Master of Information Technology (Data Mining & Artificial Intelligence)** at Auckland Institute of Studies in Auckland (expected completion: August 2027), and looking to bring this combination of hands-on ERP, database, and web development expertise — together with current technical study — to an **AI Agent Engineer** role in New Zealand.

- 💼 AI Agent Engineer
- 💼 Application Support Analyst
- 💼 .NET / Web Developer
- 💼 ERP Systems Analyst / Data Analyst

---

## 🚀 Professional Highlights

- 💻 17+ years of enterprise application support and .NET development experience
- 🏦 Deep ERP expertise across Microsoft Dynamics 365 Business Central, Dynamics 365 F&O, and Navision
- 🔄 Led a full Navision 2009 → Dynamics 365 Business Central upgrade — data migration, user training, and cross-department knowledge transfer
- 🌍 Regional stakeholder leadership across Singapore, Malaysia, and Hong Kong as a Regional Business Analyst
- ⚡ Built internal tools and automated reporting that replaced manual, repetitive work
- 🔧 Introduced best-practice standards for monitoring, logging, and escalation to raise support quality
- 👥 Strong track record working across cross-functional teams and external vendors to resolve complex technical issues
- 📊 Full SDLC experience — analysis, design, development, testing, deployment, and maintenance

---

## 🌱 Currently Learning

- Data Mining & Machine Learning
- Artificial Intelligence / AI Agents
- Applied Python for data & automation

---

## 🛠 Languages & Technologies

### Programming Languages

![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=c-sharp&logoColor=white)
![VB.NET](https://img.shields.io/badge/VB.NET-5C2D91?style=flat-square&logo=dotnet&logoColor=white)
![MSSQL](https://img.shields.io/badge/T--SQL-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

### Frameworks & Technologies

![.NET Framework](https://img.shields.io/badge/.NET_Framework-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![ASP.NET](https://img.shields.io/badge/ASP.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Web API](https://img.shields.io/badge/Web_API-005571?style=flat-square)

### ERP & Business Systems

![Dynamics 365 BC](https://img.shields.io/badge/Dynamics_365_Business_Central-002050?style=flat-square&logo=microsoft&logoColor=white)
![Dynamics 365 F&O](https://img.shields.io/badge/Dynamics_365_F%26O-002050?style=flat-square&logo=microsoft&logoColor=white)
![Navision](https://img.shields.io/badge/Navision-002050?style=flat-square&logo=microsoft&logoColor=white)

### Data & Reporting

![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![Excel VBA](https://img.shields.io/badge/Excel_VBA-217346?style=flat-square&logo=microsoftexcel&logoColor=white)
![SSRS](https://img.shields.io/badge/SSRS-CC2927?style=flat-square)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)


### Tools & Platforms

![IIS](https://img.shields.io/badge/IIS-005580?style=flat-square)
![Liferay](https://img.shields.io/badge/Liferay-00C1D5?style=flat-square)
![Power Automate](https://img.shields.io/badge/Power_Automate-0066FF?style=flat-square&logo=microsoftpowerautomate&logoColor=white)

### Practices

- Full SDLC (Analysis, Design, Development, Testing, Deployment, Maintenance)
- ERP Migration & UAT Testing
- Production/Application Support (Reactive & Root-Cause Analysis)
- Cross-regional Stakeholder Management
- Process Improvement & Automation

---

## 📌 Featured Projects

# HR Web Portal AI Integration (design notes)

AI features I added to an HR web app during my IT internship at Brunton (NZ) Ltd.
This repo has design notes only. The company's source code and data are not included.

## Features
| Feature | What it does |
|---|---|
| HR chat assistant | Floating chat box that answers from a company knowledge file and says when it is unsure |
| Smart task | Turns one sentence into a pre-filled Create Task form |
| Offboarding helper | Drafts a checklist, exit-interview questions or an email |
| HR Insights | Rule-based alerts plus a short AI summary (prototype on sample data) |

## Design principles
1. **Draft only.** A person reviews and saves. Nothing is sent automatically.
2. **Code decides facts.** Dates, priorities and alerts come from Go code. The model only writes the wording.
3. **Data minimisation.** No names, salaries, bank or IRD details go to the model.
4. **Local model.** Ollama with llama3.2 runs in-house, so there is no third party and no API cost.
5. **Same authentication** as the rest of the API on every AI endpoint.
6. **Untrusted output.** AI text is shown as plain text in React, never as HTML.

## Stack
Go (Beego), React (Vite), Ollama (llama3.2), Thunder Client for API testing.

## Flow
Browser → authenticated POST /api/v1/ai/* → Go service builds the prompt →
Ollama (localhost) → Go validates and cleans the output → JSON response.

# Payroll Automation Tools (design notes)

I built during my IT internship to cut manual work in a payroll bureau's weekly pay run. 

## Problem
Timesheets scanned PDFs or paper copies. Someone has to read them, key the hours into the payroll system, check them against approvals, and tick each employee on the pay run. Each step is repetitive and error-prone.

## Tool 1: Timesheet-to-import tool (Python)
Turns a week of Excel or PDF timesheets into payroll import files.

**How it works**
1. The script reads each file. 
2. Each timesheet is mapped to a payroll category, for example ordinary hours, overtime (additional hours), sick leave, annual leave and public holiday worked.
3. Employees are read according to their payroll setting:
   - Casual staff: all time worked is read.
   - Salary staff: only exceptions (overtime, other hours, public holidays, sick leave).   
4. The tool reads employee and pay-category data from the payroll system through its API. 

**Output**
| File | Purpose |
|---|---|
| Main timesheet import CSV | Hours to import |
| Exceptions CSV | Everything a person must look at, checked first |

## Tool 2: Manual timesheet extraction and comparison

1. **Extract:** a batch file runs a local AI model that reads the PDFs and writes employee, date, start/lunch/finish times, leave and totals into Excel.
2. **Compare:** after refreshing the data, a comparison report checks the AI-extracted records against the approved timesheet records in the payroll system.

## Tech stack
Python · Excel / VBA · Power Automate (desktop flows) · local AI model for PDF extraction · payroll platform API · CSV import formats


## Enterprise projects I've led or contributed to throughout my career.

| Project | Description | Technologies |
|---|---|---|
| **Dynamics 365 Business Central Upgrade** | Led data migration, user training, and knowledge transfer for the upgrade from Navision 2009 to Dynamics 365 BC, plus custom API and system customization. | Dynamics 365 BC, ASP.NET, C#, SQL Server, T-SQL |
| **Navision ERP Support & Enhancement** | Ongoing application support, reporting, and enhancement work on the Navision ERP platform, including SSRS report development. | Navision, SQL Server, SSRS, ASP.NET |
| **Regional Dynamics 365 F&O Rollout** | Acted as Regional Business Analyst for a Dynamics 365 Finance & Operations rollout across Singapore, Malaysia, and Hong Kong — requirements gathering, UAT, and release impact tracking. | Dynamics 365 Finance & Operations |
| **Online Bidding System & Liferay Intranet** | Designed and developed an online bidding system web application and administered a Liferay-based intranet CMS platform. | VB.NET, Liferay, IIS |
| **Accounting ERP & POS System** | Led development of an Accounting ERP system and Point-of-Sale system, covering the full SDLC. | ASP.NET, C#, SQL Server |
| **Automated Daily Sales Extraction Report** | Built an automated daily reporting workflow that extracts and aggregates payment-type sales data across multiple venues, then emails a formatted summary to management on a schedule. | SQL Server, Automation/Scheduled Jobs, HTML Email Templating |
---

## 🎓 Education

🎓 **Master of Information Technology (Data Mining & Artificial Intelligence)**
Auckland Institute of Studies (AIS)
2026 – August 2027 (expected)

🎓 **Bachelor of Computer Science (Honours)**
University of Computer Studies, Yangon
2003 – 2007

---

## 🏆 Certifications

- Microsoft .NET Framework Application Development Foundation
- Microsoft .NET Framework 3.5 ASP.NET Application Development

---

## 🤝 Connect with Me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/may-thinn-60389b1a5)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:maythinthinkhaing@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/MayThinnThinnKhaing)

---

⭐ Thank you for visiting my profile! Feel free to connect or collaborate on exciting software engineering and AI projects.
