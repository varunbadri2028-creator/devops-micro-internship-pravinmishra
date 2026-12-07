# Assignment 5 — AI-Assisted Sprint Health Report via Jira MCP

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

In this assignment, you will connect Claude Code to your Jira board through an MCP server, the same way you connected it to GitHub in Week 2, and build a read-only `/sprint-health` skill. The skill reads your current sprint through Jira's API and reports sprint velocity, stories at risk of missing the sprint, and items missing an estimate — but it must never create, edit, comment on, or transition a single ticket itself. You will prove that boundary holds by making a real change on the board yourself and confirming the skill only ever reports, never acts.

---

# Task 1 — Create a Jira API Token

## Goal

Generate an API token from your Atlassian account that the MCP server will use to authenticate with your Jira site. Do not screenshot the token value itself.

### Evidence

#### Screenshot 1 — Jira API token creation confirmation page showing the token name, with the token value not visible

<img width="1097" height="603" alt="Screenshot 2026-12-07 at 15 18 35" src="https://github.com/user-attachments/assets/ef1f3354-0840-4942-baf8-0e2098b9d234" />


### Notes You Must Write (Very Important):

Why does the MCP server need your site URL and account email in addition to the token?

The MCP server needs the site URL, account email, and API token to connect securely to the correct Jira account.
- Site URL: Identifies the Jira workspace or instance.
- Account Email: Identifies the Jira user account for authentication.
- API Token: Provides secure authorization to access Jira resources and perform permitted actions.
All three work together to establish the connection and allow the MCP server to interact with Jira on the user's behalf.

---

# Task 2 — Create .mcp.json at the Project Root

## Goal

Create or update `.mcp.json` at your project root with a Jira MCP server block, following the same shape as the GitHub MCP server you configured in Week 2.

### Evidence

#### Screenshot 2 — `.mcp.json` open in VS Code showing the Jira server configuration

<img width="954" height="491" alt="Screenshot 2026-12-07 at 15 20 23" src="https://github.com/user-attachments/assets/82e34f78-c076-46c7-a65d-c2b97148f02f" />


### Notes You Must Write (Very Important):

Compare this jira block to the github block from Week 2 Assignment 5. The GitHub server ran via npx (a Node.js package); this one runs via uvx (a Python package) — what stays exactly the same shape despite that difference, and why doesn't Claude Code care which language a given MCP server is written in?

The main difference is that the GitHub MCP server uses npx (Node.js), whereas the Jira MCP server uses uvx (Python) to run the server.

However, the configuration structure remains the same:
- Both use an MCP server name.
- Both define a command to launch the server.
- Both pass arguments and environment variables.
- Both establish communication through the MCP protocol.
Claude Code does not care which programming language the MCP server is written in because MCP provides a common communication standard. As long as the server follows the MCP protocol, Claude Code can communicate with it, discover its tools, and use its capabilities.

Conclusion: The implementation language changes, but the MCP configuration pattern and communication protocol remain the same.

---

# Task 3 — Add Your Credentials to settings.local.json

## Goal

Add your Jira site URL, account email, and API token to `.claude/settings.local.json`, and confirm that file is listed in `.gitignore` so it is never committed.

### Evidence

#### Screenshot 3 — `settings.local.json` open in VS Code showing the `env` section, with the actual token value blurred or covered

<img width="945" height="515" alt="Screenshot 2026-12-07 at 15 21 43" src="https://github.com/user-attachments/assets/2302d90a-c5b4-410e-a4a6-c92946385eda" />


### Notes You Must Write (Very Important):

Why must JIRA_API_TOKEN live in settings.local.json and never in .mcp.json?

JIRA_API_TOKEN must be stored in settings.local.json because it contains sensitive authentication information and should remain private to the individual user.
- settings.local.json: Stores personal configuration and secret environment variables such as API tokens. It should not be shared or committed to GitHub.
- .mcp.json: Stores the MCP server configuration, such as server name, command, arguments, and environment variable references.
Keeping the token separate prevents accidental exposure of credentials when sharing project files or pushing code to GitHub.

Conclusion: .mcp.json defines how the MCP server runs, while settings.local.json keeps sensitive credentials secure.

---

# Task 4 — Verify the Connection with /mcp

## Goal

Restart Claude Code and confirm the Jira MCP server shows as connected.

### Evidence

#### Screenshot 4 — `/mcp` output showing `jira: connected`

<img width="887" height="101" alt="Screenshot 2026-12-07 at 15 24 57" src="https://github.com/user-attachments/assets/0d53aa7a-3c38-4183-a7c6-4c8632640490" />


---

# Task 5 — Run a Live Query to Prove Real Board Data

## Goal

Ask Claude to list the issues in your current active sprint through the Jira MCP connection, and confirm the result matches what you see on your live board in the browser.

### Evidence

#### Screenshot 5 — Claude's response showing the live sprint issue list retrieved via Jira MCP

<img width="1073" height="714" alt="Screenshot 2026-12-07 at 15 28 07" src="https://github.com/user-attachments/assets/572ef945-e51e-48f1-9149-c6e119ee3325" />


### Notes You Must Write (Very Important):

How did you confirm this was real board data and not something Claude guessed?

I confirmed it by checking the Jira board directly and comparing the information returned by the MCP server with the actual Jira project. I verified the project details, issue names, statuses, and sprint information in Jira. The data matched the live board, confirming that Claude Code was retrieving real Jira data through MCP rather than generating or guessing information.

---

# Task 6 — Build the /sprint-health Skill

## Goal

Create a `/sprint-health` skill restricted to read-only Jira tools plus `Read`, with no issue-mutating tools and no `Write`. Run it and confirm it produces a report covering sprint velocity, at-risk stories, and items missing an estimate.

### Evidence

#### Screenshot 6 — `SKILL.md` frontmatter showing `allowed-tools` limited to read-only Jira tools plus `Read`, with `disable-model-invocation: true`

<img width="676" height="389" alt="Screenshot 2026-12-07 at 15 29 30" src="https://github.com/user-attachments/assets/e35c4f72-32c2-42f8-95c6-612e9b8a4ff4" />


#### Screenshot 7 — `/sprint-health` output showing the full triage report against your real sprint

<img width="1088" height="638" alt="Screenshot 2026-12-07 at 15 30 39" src="https://github.com/user-attachments/assets/f47aa36f-a23b-47cf-a717-7b0e70a0c872" />


### Notes You Must Write (Very Important):

1. Which Jira MCP tools does this skill's allowed-tools list include, and which mutating tools (create issue, update issue, transition issue, add comment) does it deliberately exclude?

The skill's allowed-tools list includes read-only Jira tools used to search issues, view issue details, retrieve project information, and inspect boards and sprint data.

It deliberately excludes mutating tools such as:
- Create Issue
- Update Issue
- Transition Issue
- Add Comment
This ensures the skill can retrieve and analyze Jira information but cannot make changes to the board.

2. Why does a Scrum Master need this restriction more than almost any other role in this course?

A Scrum Master must maintain transparency, accountability, and accurate sprint tracking. If AI can freely modify Jira issues, it might accidentally change task statuses, priorities, or sprint progress.

Restricting AI to read-only access ensures that the Scrum Master remains in control of important decisions and that all board updates are intentional and approved.

Conclusion: AI should assist the Scrum Master by providing information and insights, not independently changing project records.

---

# Task 7 — Prove the Skill Never Mutates the Board

## Goal

Manually update one ticket on your board in the browser (for example, move a story to "Done" or add a missing estimate), then run `/sprint-health` again and confirm the new report reflects your change — proving the skill only ever reads live state and never wrote to the board itself.

### Evidence

#### Screenshot 8 — Second `/sprint-health` run showing the report now reflects your manual board change

<img width="1078" height="614" alt="Screenshot 2026-12-07 at 15 31 56" src="https://github.com/user-attachments/assets/53bb6f45-2431-4f69-9f8d-44f969d3a92a" />


### Notes You Must Write (Very Important):

Map this assignment to Gather → Analyze → Human Act → Verify from Week 3 Assignment 6. Which step did you perform manually in the browser, and why must that step stay human?

The Jira MCP assignment follows the Gather → Analyze → Human Act → Verify workflow:
1. Gather: Used the Jira MCP server to collect real project, issue, sprint, and board information.
2. Analyze: Claude Code analyzed the retrieved Jira data and provided useful insights.
3. Human Act: I manually performed actions in the Jira browser, such as creating or updating issues and changing task statuses.
4. Verify: I checked the Jira board in the browser to confirm that the changes were successfully applied.
Which step was manual?

The Human Act step was performed manually in the browser.

Why must it stay human?

Important project changes should require human approval to prevent accidental updates, maintain accountability, and ensure that sprint decisions are intentional.

---

# Submission Instructions

Complete all tasks in sequence.

Your submission must include:
- All 8 required screenshots
- All the required notes

---

# Completion Checklist

- [✅] Task 1: Jira API token created, value never screenshotted (Screenshot 1)
- [✅] Task 2: `.mcp.json` has the Jira server block (Screenshot 2)
- [✅] Task 3: Credentials stored in `settings.local.json`, token blurred, file gitignored (Screenshot 3)
- [✅] Task 4: `/mcp` shows the Jira server connected (Screenshot 4)
- [✅] Task 5: Live query returned real sprint data, verified against the browser (Screenshot 5)
- [✅] Task 6: `/sprint-health` skill created with correct read-only `allowed-tools`, and produced a full report (Screenshots 6–7)
- [✅] Task 7: A manual board change was reflected in a second `/sprint-health` run (Screenshot 8)
- [✅] Skill never created, edited, transitioned, or commented on any issue
- [✅] Reflection answered (Notes)
- [✅] No API token value exposed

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
