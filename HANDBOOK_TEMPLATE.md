# Engineering Team Handbook Template

This document describes the structure of an engineering team handbook: what sections it has, what pages go in each section, and what each page should cover. It's company-neutral and stack-neutral, meant to be used as a blueprint when starting a handbook for a new team.

A ready-to-fill repo that follows this structure lives at `engineering-handbook-template`.

---

## Conventions

**Folders and files**

- Each top-level section is a numbered folder (`01.Goals`, `02.Principles`, ...). The number sets the reading order; keep it two digits.
- Pages inside a section are also numbered (`01.Role_Descriptions.md`) when order matters. Use `Title_Case_With_Underscores.md`.
- A file named `00.<Something>.md` is the section's index or overview page.
- A file named `_TEMPLATE_<Thing>.md` is a page meant to be copied, not edited directly (e.g. one page per tool, per initiative, per study). Copy it, rename it, and link the new page from the section index.
- Images, videos, and other media go in `/assets` at the repo root. Prefix filenames with the page or topic they belong to (`incident-response-roles.png`).

**Placeholders**

- `{{Double Curly Braces}}` mark a value you need to fill in (`{{Company Name}}`, `{{Engineering Manager}}`, `{{Ticket Tracker}}`). Search the repo for `{{` to find what's left.
- `<!-- TEMPLATE: ... -->` HTML comments contain writing guidance. They don't render on GitHub; delete them once a page is written.

**Links**

- Use paths relative to the current file (`../04.Careers/06.Compensation.md`), not repo-root paths. Relative links work on GitHub, in editors, and in static-site generators.

**Ownership**

- `CODEOWNERS` assigns a reviewer for handbook changes. Every change goes through a pull request.

---

## Directory Structure

```
README.md
CODEOWNERS
assets/
01.Goals/
    01.Company_Goals.md
02.Principles/
    01.Our_Principles.md
03.Team/
    01.Team.md
04.Careers/
    01.Role_Descriptions.md
    02.Developer_Tiers.md
    03.Career_Advancement_Process.md
    04.Promotion_Request_Process.md
    05.Fundamentals_Fast_Track.md
    06.Compensation.md
    07.Assessments.md
05.Tools/
    00.Tools_&_Integrations.md
    _TEMPLATE_Tool.md
    01.CommunicationTools/00.Overview.md
    02.DevelopmentTools/00.Overview.md
    03.DeploymentTools/00.Overview.md
    04.ProjectManagementTools/00.Overview.md
    05.ApplicationMonitoringTools/00.Overview.md
    06.KnowledgeStorageTools/00.Overview.md
06.LocalDevelopment/
    01.Laptop_Setup.md
    02.Virtual_Machine_Setup.md
    03.Public_Tunnels.md
    04.Scanning_for_Viruses.md
    05.Upgrading_OS.md
07.Standards/
    01.Code_Style_Guides.md
    02.Testing_&_QA.md
    03.DevOps_&_Deployment.md
    04.Application_Monitoring.md
    05.PTO_Planning.md
    06.Documentation.md
    07.Git.md
    08.Pull_Requests.md
    09.Debugging.md
    10.Upgrades.md
    11.Databases.md
    12.Security.md
    13.Technical_Communication.md
    14.Language_&_Syntax.md
08.BestPractices/
    01.Communication_&_Collaboration.md
    02.Community_Building.md
    03.Emotional_Intelligence.md
    04.Prioritizing_Your_Time.md
    05.Taking_Ownership.md
    06.Working_with_Your_Manager.md
09.InternalPrograms/
    01.QuarterlyStudies/
        01.Intro_to_Quarterly_Studies.md
        _TEMPLATE_Study.md
    02.Pair_Programming.md
    03.Mentorship.md
    04.Internships.md
    05.Professional_Development.md
10.Meetings/
    01.One_on_Ones.md
    02.Engineering_Team_Meeting.md
    03.Lunch_and_Learn.md
11.Hiring/
    01.Recruitment.md
    02.Onboarding.md
    03.Contractors.md
12.IncidentResponse/
    01.Incident_Response_Process.md
    02.Documenting_an_Incident.md
13.TeamResources/
    00.Resources_Index.md
    _TEMPLATE_Resource.md
    01.Knowledge_Transfer_Templates.md
    02.Software_Development_Lifecycle.md
    03.Adding_Value_to_an_App.md
14.TeamInitiatives/
    00.Initiatives_Index.md
    _TEMPLATE_Initiative.md
15.SharedLibraries/
    01.Book_List.md
    02.Code_Snippets.md
```

---

## README.md

The handbook's front door.

- **Welcome**: who the handbook is for and what it's for, in a paragraph.
- **Table of Contents**: every section and page, linked.
- **About this Handbook**: who maintains it, how often it's reviewed, where the changelog and roadmap live.
- **Searching this Handbook**: GitHub search, `grep`, or whatever search the hosting platform offers.
- **Contributing to this Handbook**: branch, edit, open a PR, get a review from the code owner. Link to the Documentation standard.

---

## 01. Goals

**Purpose:** Connect the engineering team's work to company strategy.

### Company_Goals.md
- Intro: what the page covers and how engineering supports the goals.
- **Company Goals**
  - **Long-term strategy** (e.g. 3-year): target date, fiscal goals (revenue, profit, revenue mix), organizational goals table (`Goal | Reasoning`), measurables table (`Measurable | Reasoning | Related Goal`).
  - **Short-term strategy** (e.g. 1-year): same shape as above.
- **Team Initiatives**: table of active engineering initiatives (`Initiative | Reasoning | Progress`), each linked to its page in `14.TeamInitiatives`.

---

## 02. Principles

**Purpose:** The values and decision rules the team uses when there isn't a written process.

### Our_Principles.md
- **Company Core Values**: each value with a one-line definition and a "how this shows up on the engineering team" note.
- **Engineering Team Decision Principles**
  - Explanation of the `this over that` format, with a clearly marked non-example.
  - Brainstormed candidate list (optional; useful while the team is still deciding).
  - Agreed-upon principles table: `Decision Principle | Example Scenario | Approval Date | Last Reviewed On`.

---

## 03. Team

**Purpose:** Who's on the team and how to reach them.

### Team.md
- **Contact Information** table: `Name | Title | Role Type (FTE/Contractor) | Email | Chat Handle | Code Host Username`. Group by employees, contractors, and management/leadership.
- **Project Leads** table: `Project | Lead`.

---

## 04. Careers

**Purpose:** Make roles, growth paths, and pay transparent.

### 01. Role_Descriptions.md
- Intro: what roles exist and how the descriptions are used (evaluation, advancement plans, recruiting).
- One `##` section per role family (e.g. Backend, Full-Stack, Front-End). Inside, one collapsible `<details>` block per level (I, II, III), each with:
  - **Role Summary**
  - **Required Experience**
  - **Role Responsibilities**
  - **Salary** (or a link to Compensation)

### 02. Developer_Tiers.md
- Intro: tiers as a growth roadmap.
- One skills matrix per role family: rows are skill areas (Industry Experience, Primary Language, Primary Framework, Databases, Front-End, Git, ...), columns are tiers (I, II, III). Each cell describes what that tier looks like for that skill.
- Optional: a diagram of the tiers in `/assets`.

### 03. Career_Advancement_Process.md
- Intro: why scheduled advancement exists.
- **Scheduled Advancement Plan**
  1. Evaluation of Current Skill Level: self-evaluation (form link), peer evaluation (form link), skill evaluation (link to Assessments), manager evaluation.
  2. Comparison with Role Requirements
  3. Identification of Growth Opportunities
  4. Resource Gathering: list of approved learning resources.
- **Schedule Timeline for Growth Plan**: timeline expectations; milestones and evaluation guidelines.
- **Compensation Considerations**: moving up within a band (link to Compensation).

### 04. Promotion_Request_Process.md
- Intro: the two ways a promotion request starts.
- **Manager Initiated**: numbered steps (tracking board, request form, approver review, decision).
- **Team Member Initiated**: numbered steps (request form, manager review, request document contents, optional team feedback, 1:1 discussion with approved/denied outcomes, agreement).

### 05. Fundamentals_Fast_Track.md
- **Overview**: what the fast-track program is and who it's for; differences from scheduled advancement.
- **Evaluation of Current Skill Level**
- **Schedule Timeline**: one subsection per topic with estimated hours and linked resources (e.g. Command Line, Git, HTML & CSS, JavaScript, primary language, primary framework).
- **Milestones and Evaluation Guidelines**
- **Compensation Considerations**

### 06. Compensation.md
- Intro: why bands are published.
- One table per role family: `Title | Min | Max`.

### 07. Assessments.md
- **Introduction**: what assessments are for and which tool runs them.
- One section per assessed role/stack: Multiple-Choice, Short-Answer, Coding Challenge formats.
- **Outcome and Follow-Up**

---

## 05. Tools

**Purpose:** What tools the team uses, why, and how.

### 00. Tools_&_Integrations.md
- Index of every tool, grouped by category, as a table: `Tool | What we use it for | Owner/Admin | Page`.

### Category folders
Each category folder has a `00.Overview.md` listing its tools. Tool pages are copied from `_TEMPLATE_Tool.md` into the right folder.

| Folder | Covers |
| --- | --- |
| `01.CommunicationTools` | Email, chat, video calls |
| `02.DevelopmentTools` | Code hosting, databases, pairing tools, AI tools, developer-experience surveys, tech-debt tracking |
| `03.DeploymentTools` | Cloud providers, PaaS, CI/CD, SSH, SSL |
| `04.ProjectManagementTools` | Ticket tracking, time tracking, resourcing/scheduling |
| `05.ApplicationMonitoringTools` | Error tracking, APM, uptime monitoring, performance audits |
| `06.KnowledgeStorageTools` | Wikis, docs, static sites |

### _TEMPLATE_Tool.md
- Short link-out to the vendor's official docs.
- **What is {{Tool}}?**
- **Why we use it** (what problem it solves for us)
- **How we use it** (conventions, step-by-step with screenshots)
- **Access and permissions** (who's the admin, how to get added/removed)
- **Integrations** (e.g. chat notifications)
- **Projects that use it** (if not every project)
- **Known issues / FAQ**

---

## 06. Local Development

**Purpose:** Get a developer's machine ready and keep it healthy.

| Page | Covers |
| --- | --- |
| `01.Laptop_Setup.md` | Package manager, shell, editor, language version managers, databases, required accounts |
| `02.Virtual_Machine_Setup.md` | When to use a VM, which tool to pick, setup walkthrough per tool |
| `03.Public_Tunnels.md` | Exposing a local server for webhooks/demos, approved tools, security cautions |
| `04.Scanning_for_Viruses.md` | Required scanning, approved tools, schedule, what to do if something's found |
| `05.Upgrading_OS.md` | When it's safe to upgrade, pre-upgrade checklist, known breakages |

---

## 07. Standards

**Purpose:** The "how we do it here" rules. Each page opens with a short **Standard** statement (the rule in a sentence or two) before the detail.

| Page | Covers |
| --- | --- |
| `01.Code_Style_Guides.md` | Style guides per language/framework, linters and how they're enforced, shared configs |
| `02.Testing_&_QA.md` | Testing standard, test frameworks, coverage tools, code vs. test coverage, how we keep coverage up |
| `03.DevOps_&_Deployment.md` | DevOps lifecycle, tooling, server access, database management, rollback plans |
| `04.Application_Monitoring.md` | What every app must monitor, alert routing, who responds |
| `05.PTO_Planning.md` | Requesting time off, preparing the team, cancelling, knowledge transfer |
| `06.Documentation.md` | README required sections (overview, diagrams, dependencies, setup, local dev, tests, hosting, deployment, contributing, troubleshooting, workflows), where other docs live |
| `07.Git.md` | Default branch name, commit messages, branch naming, workflow, merging, rebasing, rollbacks, stashing, pruning |
| `08.Pull_Requests.md` | PR description requirements, review assignments, code review vs. PR review, approval rules, merge rules |
| `09.Debugging.md` | Industry practices, team-preferred debuggers, local vs. infrastructure debugging |
| `10.Upgrades.md` | Preparatory steps, upgrade process, post-upgrade steps for language/framework/dependency upgrades |
| `11.Databases.md` | Migrations, backups, data access rules, production data handling |
| `12.Security.md` | App security, device security, password manager, 2FA, sharing secrets, dependency updates, reporting |
| `13.Technical_Communication.md` | Writing tickets, bug reports, status updates, technical explanations for non-technical readers |
| `14.Language_&_Syntax.md` | Shared vocabulary, naming, inclusive language |

---

## 08. Best Practices

**Purpose:** Softer skills and habits that aren't hard rules.

Each page has the same shape: **Why it matters**, **What it looks like here** (concrete examples), **Further reading**.

- `01.Communication_&_Collaboration.md`
- `02.Community_Building.md`
- `03.Emotional_Intelligence.md`
- `04.Prioritizing_Your_Time.md`
- `05.Taking_Ownership.md`
- `06.Working_with_Your_Manager.md`

---

## 09. Internal Programs

**Purpose:** Programs the team runs for learning and growth.

### 01. QuarterlyStudies/
- `01.Intro_to_Quarterly_Studies.md`: what studies are, how a quarter runs (theme, pitch, build, present), list of past studies.
- `_TEMPLATE_Study.md`: intro/motivation, **Study Details** (name, domain, requirements, nice-to-haves, outcome, timeline), **Outcomes** (demos, repos).

### 02. Pair_Programming.md
- How pairing works here, pairing tools, types of sessions, pairing rules per role type (employee vs. contractor), team pairing schedule, pairing with leadership.

### 03. Mentorship.md
- Introduction, benefits (mentor and mentee), expectations, mentorship types, ceremonies, tools, how to start a mentorship (numbered steps).

### 04. Internships.md
- Preparing for the internship, general schedule, scheduled meetings, key contacts, example welcome communication.

### 05. Professional_Development.md
- Objective, annual allocation (time and money), eligible uses, how to spend, time tracking, expenses and reimbursement, post-development activities (sharing back), FAQs.

---

## 10. Meetings

**Purpose:** Recurring meetings: why they exist, how they run.

- `01.One_on_Ones.md`: characteristics of good 1:1s, what we talk about, agenda tool, what we avoid, duration, starting and ending, tips.
- `02.Engineering_Team_Meeting.md`: purpose, allowed topic categories, frequency, where past notes live.
- `03.Lunch_and_Learn.md`: purpose, preparing a presentation, past presentations, formats.

---

## 11. Hiring

**Purpose:** How people join the team.

- `01.Recruitment.md`: who the guide is for, hiring request, preparation, recruitment, interviewing, evaluation and offer, closing the process, FAQs.
- `02.Onboarding.md`: preparation (who does what before day one), daily onboarding, end-of-day check-ins, 30/60/90-day reviews.
- `03.Contractors.md`: when to use contractors, differences from employees, recruitment differences, hiring and onboarding, working with contractors, maintaining the contractor list.

---

## 12. Incident Response

**Purpose:** What to do when production is on fire.

- `01.Incident_Response_Process.md`
  - Intro and reference material.
  - Our approach (staying calm, leaning on process).
  - What is a major incident? **Severity levels** table: `Severity | Examples | Actions | Roles Required`.
  - **Incident response roles** table: `Role | Responsibilities` (Incident Commander, Scribe, Communicator, Resolver).
  - Triage phases: Identification, Containment, Resolve (and a post-incident review).
- `02.Documenting_an_Incident.md`: where incident docs live, naming convention, required fields, who it's shared with and when.

---

## 13. Team Resources

**Purpose:** How-to guides and explainers that don't belong in Tools or Standards.

- `00.Resources_Index.md`: linked list of every resource, grouped by topic.
- `_TEMPLATE_Resource.md`: Introduction, Prerequisites, Steps, Common Pitfalls, Further Reading.
- `01.Knowledge_Transfer_Templates.md`: why we use them, how to use them, who's responsible, an example agenda.
- `02.Software_Development_Lifecycle.md`: the team's SDLC phases (requirements, planning, design, development, testing, deployment, maintenance), each with a summary, common phrases, and tools.
- `03.Adding_Value_to_an_App.md`: proactive improvements to suggest to app owners (performance, upgrades, accessibility, UX, automation, reporting).

Common resource topics worth writing: DNS, SSH, CORS, SSL certificate renewal, server migration checklists, database backup scripts, exporting data, fixing disk-space issues, installing older language versions, CI notification setup, useful Git resources.

---

## 14. Team Initiatives

**Purpose:** Multi-week engineering efforts tied to the goals in `01.Goals`.

- `00.Initiatives_Index.md`: active and completed initiatives with status.
- `_TEMPLATE_Initiative.md`: **Background** (why it matters, alignment with goals, developer-experience impact, audits and decisions), **Tools We'll Use**, **Ideal Outcomes** (numbered), **Progress**.

---

## 15. Shared Libraries

**Purpose:** Shared learning material.

- `01.Book_List.md`: links to the shared book collection, grouped by topic, and how to add to it.
- `02.Code_Snippets.md`: reusable snippets grouped by language, each with a one-line description.
