# Assignment 4 — Gotto Job: Backlog Refinement & Sprint 1 in Jira

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

In this 90-minute, time-boxed exercise, you will act as a Scrum team — or run in Solo Mode, playing every role yourself — to turn the Gotto Job template into a value-ordered backlog, estimate the work in story points, plan Sprint 1, open the burndown chart, and ship one small UI-only increment (text, color, spacing, a label, or a CTA — no backend changes).

---

# Task 1 — Roles & Mode Setup (Team vs Solo)

## Goal

Choose Team Mode or Solo Mode, and document how each Scrum role (Product Owner, Scrum Master, Dev Lead, DevOps Lead) was handled.

### Evidence

#### Screenshot 1 — Jira "Create project" screen, or the project sidebar after creation

<img width="1088" height="661" alt="Screenshot 2026-12-07 at 14 35 17" src="https://github.com/user-attachments/assets/c838161b-53fb-4198-87cf-8c1188ee5a8e" />


---

### Notes

Write one line for each role: PO (what you prioritized), SM (how you ensured process), Dev Lead (what you built), DevOps Lead (how you shipped).

Mode Selected: Team Mode

We selected Team Mode and divided the Scrum responsibilities among team members to manage the project effectively.

Product Owner (PO): Prioritized project features based on user needs and decided the important tasks to complete first.

Scrum Master (SM): Ensured proper task distribution, tracked progress, and coordinated with team members.

Dev Lead: Led the development of the application, including frontend, backend, and API integration.

DevOps Lead: Managed GitHub repositories, code integration, testing, and deployment to ensure the application was successfully shipped.

---

# Task 2 — Create the Jira Project (Team-managed → Scrum)

## Goal

Create a Team-managed Scrum project named `Gotto Job – Team <#>` (Team Mode) or `Gotto Job – <YourName>` (Solo Mode).

### Evidence

#### Screenshot 2 — Project created page showing the project name and key

<img width="934" height="603" alt="Screenshot 2026-12-07 at 14 38 32" src="https://github.com/user-attachments/assets/06f3fd5a-e56d-488a-b888-34ed5e005d93" />


---

# Task 3 — Create the Epic

## Goal

Create the Epic `Improve Gotto Job UI discoverability & trust` to group the UI improvement initiative.

### Evidence

#### Screenshot 3 — Backlog showing the Epic panel with the Epic visible


<img width="1085" height="671" alt="Screenshot 2026-12-07 at 14 39 33" src="https://github.com/user-attachments/assets/ebc5a8fb-d89f-4a67-b4f6-1170d793cf4f" />


---

# Task 4 — Seed the Product Backlog (6–8 Stories + Fibonacci Points + Ranking)

## Goal

Create at least six Stories under the Epic, estimate each with 1, 2, or 3 story points, and rank them by value.

### Evidence

#### Screenshot 4 — Backlog showing the Epic and at least six Stories under it

<img width="718" height="234" alt="Screenshot 2026-12-07 at 14 42 01" src="https://github.com/user-attachments/assets/f83fa586-5797-4d9d-8142-b612bdcc5877" />


---

#### Screenshot 5 — One Story opened showing its Story Points and acceptance criteria filled in

<img width="725" height="229" alt="Screenshot 2026-12-07 at 14 42 13" src="https://github.com/user-attachments/assets/5b3ebb38-20c4-4d86-a052-aca965739b31" />


---

# Task 5 — Planning Poker (Estimate + Debate Notes)

## Goal

Confirm the Story Points (1, 2, or 3) for each Story and record brief reasoning for each estimate.

### Evidence

#### Screenshot 6 — Backlog showing Story Points visible, or two or three Stories opened showing their points

<img width="856" height="482" alt="Screenshot 2026-12-07 at 14 44 15" src="https://github.com/user-attachments/assets/6773fb71-b89a-488f-a145-097d724a669f" />


---

### Notes

For each story, explain in one or two lines why it is a 1, 2, or 3 (mention any debate, even in Solo Mode).

### Story Point Estimation and Discussion

1. **Customer Chat Interface – 3 Points:** We assigned 3 points because it requires frontend development, user input handling, and backend API integration.

2. **Upload FAQ Documents – 3 Points:** Document uploading and parsing require multiple steps, so we estimated 3 points.

3. **Answers from Verified Documents – 3 Points:** This requires searching documents and generating accurate answers, making it a complex task.

4. **Show Answer Sources – 2 Points:** Displaying source references is moderately complex and improves user trust.

5. **Forward Unanswered Questions – 3 Points:** This requires fallback handling and integration with the human support workflow.

6. **View Unanswered Questions – 2 Points:** Creating an admin page to display unanswered questions requires moderate development effort.

7. **Manage Uploaded FAQs – 2 Points:** Adding, editing, and deleting FAQs involves basic database operations.

8. **Track Question Status – 1 Point:** Tracking statuses such as Open, In Review, and Resolved is a simple feature.

### Team Discussion

We discussed the complexity of each story before assigning points. Some stories, like document processing and human escalation, required more effort, so we assigned 3 points. Simple tasks received 1 point, while moderately complex tasks received 2 points.

In Solo Mode, the same estimates were reviewed individually based on implementation effort and complexity.

---

# Task 6 — Sprint Planning: Create Sprint 1 + Sprint Goal + Scope

## Goal

Create Sprint 1, move three or four Stories into it (approximately 3–6 points), set the Sprint Goal, and break each selected Story into Build, Verify, Deploy, and Screenshot Sub-tasks.

### Evidence

#### Screenshot 7 — Sprint 1 with the selected Stories inside it

<img width="719" height="216" alt="Screenshot 2026-12-07 at 14 45 37" src="https://github.com/user-attachments/assets/68768815-6118-4a4e-be4d-c2b13ceb0a5c" />

---

#### Screenshot 8 — One Story showing the Sub-tasks created

<img width="725" height="249" alt="Screenshot 2026-12-07 at 14 45 49" src="https://github.com/user-attachments/assets/7511fd37-8b01-48ae-acb2-2bfdadbfa12c" />

---

# Task 7 — Reports: Open Burndown Chart

## Goal

Open the Burndown Chart and confirm it exists for Sprint 1. It is acceptable if the chart is not yet populated.

### Evidence

#### Screenshot 9 — Burndown Chart page opened, even if empty

<img width="850" height="447" alt="Screenshot 2026-12-07 at 14 47 50" src="https://github.com/user-attachments/assets/d4986244-3344-43b4-8864-4efa36a13c2e" />


---

# Task 8 — Ship One Small Increment (Build + Deploy + Proof)

## Goal

Implement one small UI-only Story from Sprint 1, commit it, deploy it live, and move the Story and its Sub-tasks to Done in Jira.

### Evidence

#### Screenshot 10 — Jira board showing the Story moved to Done

<img width="1084" height="750" alt="Screenshot 2026-12-07 at 14 49 45" src="https://github.com/user-attachments/assets/11c04163-7453-4e65-9c2b-a9f0fd463398" />

---

#### Screenshot 11 — Git commit output

<img width="560" height="250" alt="Screenshot 2026-12-07 at 14 59 38" src="https://github.com/user-attachments/assets/6d925d80-1f75-4465-92ce-7fc89d74c6b7" />


---

#### Screenshot 12 — Live URL in the browser showing the UI change, with the URL visible

<img width="671" height="382" alt="Screenshot 2026-12-07 at 15 00 26" src="https://github.com/user-attachments/assets/17767ca8-85bf-4c02-bcbe-6ca0b9c6900d" />


---

# Task 9 — Retro Notes (Scrum Pillar + Value)

## Goal

Add a retro comment covering what went well, what to improve, one Scrum pillar observed (Transparency, Inspection, or Adaptation), and one Scrum value (Openness, Focus, Commitment, Courage, or Respect).

### Evidence

#### Screenshot 13 — Jira retro comment visible

![Uploading Screenshot 2026-12-07 at 15.01.35.png…]()

---

# Task 10 — LinkedIn Post (Mandatory)

## Goal

Publish a LinkedIn post about what you delivered, including your live URL, three to five lines on what you did and learned, and one screenshot (Burndown Chart, Sprint board, or the live UI change).

## Evidence

#### LinkedIn Post URL

Paste your LinkedIn post URL here:

https://lnkd.in/p/dFnJsU3B

---

#### Screenshot 14 — Published LinkedIn post

![Uploading Screenshot 2026-12-07 at 15.04.25.png…]()


---

# Submission Instructions

- Add all 14 required screenshots
- Full name must be visible in required screenshots
- Do not expose sensitive information (keys, passwords, account IDs)

---

# Completion Checklist

- [✅] Task 1: Team Mode or Solo Mode selected and all four roles documented (Screenshot 1 & Notes)
- [✅] Task 2: Team-managed Scrum project created with the required name (Screenshot 2)
- [✅] Task 3: UI improvement Epic created (Screenshot 3)
- [✅] Task 4: 6–8 Stories added under the Epic and ranked by value (Screenshots 4 & 5)
- [✅] Task 5: Story Points set (1, 2, or 3) with reasoning recorded (Screenshot 6 & Notes)
- [✅] Task 6: Sprint 1 created with Sprint Goal, 3–4 Stories, and Sub-tasks (Screenshots 7 & 8)
- [✅] Task 7: Burndown Chart opened (Screenshot 9)
- [✅] Task 8: One UI-only increment implemented, committed, deployed, and verified (Screenshots 10–12)
- [✅] Task 9: Retro comment with one Scrum pillar and one Scrum value (Screenshot 13)
- [✅] Task 10: Mandatory LinkedIn post published with the live URL, backlog refinement, Sprint planning, one shipped increment, proof, and Screenshot 14
- [✅] Full Name visible in required screenshots
- [✅] No sensitive data exposed

---

## 📌 About DMI & CloudAdvisory

DevOps Micro Internship (DMI) is a project-based DevOps program run by Pravin Mishra (The CloudAdvisory) focused on real-world execution, systems thinking, and career readiness.

It helps learners build strong DevOps foundations with hands-on experience.

---

## 📌 Resources

- 🌐 DMI Official Website: https://dmi.pravinmishra.com?utm_source=github&utm_medium=readme  
- 🎓 University: https://university.pravinmishra.com?utm_source=github&utm_medium=readme  
- 💬 Discord Community: https://discord.pravinmishra.com?utm_source=github&utm_medium=readme  
- 📝 Blog: https://dmi.pravinmishra.com/blog?utm_source=github&utm_medium=readme  
- ▶️ YouTube Playlist: https://www.youtube.com/playlist?list=PLFeSNDtI4Cho  
- 🔗 Pravin Mishra (LinkedIn): https://www.linkedin.com/in/pravin-mishra-aws-trainer/  
- 🏢 CloudAdvisory (LinkedIn): https://www.linkedin.com/company/thecloudadvisory/

---

*This submission is part of DevOps Micro Internship (DMI) Cohort 3 — Agentic AI Track.*
