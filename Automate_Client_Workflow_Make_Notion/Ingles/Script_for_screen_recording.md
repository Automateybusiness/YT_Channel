# Screen Recording Script — Video #06 (English)
# "How I Automated My Entire Client Workflow with Make + Notion (Real Numbers)"
# Fictional client: Sarah Johnson | sarahjohnson@example.com | Brand Identity | $2,500 | Start: June 15

---

## PRE-RECORDING SETUP CHECKLIST

- [ ] Make.com account logged in (free or Core plan)
- [ ] Notion account logged in with Clients database ready
- [ ] Typeform account with intake form created (or Google Forms)
- [ ] Gmail connected to Make
- [ ] Notion Clients database has these properties: Name (Title), Email (Email), Project Type (Select), Budget (Number), Start Date (Date), Status (Select: Active / Completed), Portal Link (URL)
- [ ] Notion database template created (client portal layout)
- [ ] All browser tabs pre-opened: Make, Notion, Typeform, Gmail
- [ ] Screen resolution: 1920×1080 | Zoom browser to 110% for readability
- [ ] Cursor highlighter ON

---

## SCENE 1 — HOOK (Record last, show after full system is built)

**What to show:**
- A completed Make scenario running live (all 4 modules connected)
- Hit "Run once" with Sarah Johnson test data pre-loaded in Typeform
- Watch the execution: modules turn green in sequence
- Cut immediately to Notion — Sarah Johnson's profile has appeared
- Highlight: Name, Email, Project Type, Budget, Start Date all populated
- Show the workspace sub-page created inside her entry

**Key visual moment:** The cascade of green checkmarks in Make, then the instant switch to Notion with the new profile visible.

---

## SCENE 2 — AUTOMATION 1: Form Submission → Notion Profile

### Step 1: Create the Make Scenario

**URL:** make.com → Dashboard
- [ ] Click "Create a new scenario" (blue button, top right)
- [ ] Click the center "+" circle to add the first module
- [ ] Search: "Typeform"
- [ ] Select: **Typeform → Watch Responses**

**Show on screen:**
- The empty scenario canvas
- The module search bar
- Typeform appearing in results

### Step 2: Configure Typeform Trigger

- [ ] Click "Add" to connect Typeform account
- [ ] Authenticate with Typeform (show OAuth flow briefly)
- [ ] Form ID: select your intake form from dropdown (e.g., "New Client Intake Form")
- [ ] Leave "Limit" field at default

**Show on screen:**
- The Typeform module settings panel
- The form dropdown with your intake form selected

### Step 3: Add Notion Module — Create Database Item

- [ ] Click the "+" icon to the right of the Typeform module
- [ ] Search: "Notion"
- [ ] Select: **Notion → Create a Database Item**
- [ ] Connect Notion account (OAuth)
- [ ] Database ID: select "Clients" from dropdown

**Field Mapping (show each one):**

| Make Variable | Notion Property | Type |
|---|---|---|
| `{{1.answers[0].text}}` (Q1: Full Name) | Name | Title |
| `{{1.answers[1].email}}` (Q2: Email) | Email | Email |
| `{{1.answers[2].choice.label}}` (Q3: Project Type) | Project Type | Select |
| `{{1.answers[3].number}}` (Q4: Budget) | Budget | Number |
| `{{1.answers[4].date}}` (Q5: Start Date) | Start Date | Date |
| "Active" (static text) | Status | Select |

**Show on screen:**
- The mapping interface with each field being configured
- Zoom in on the variable picker — show the Typeform answer variables

### Step 4: Add Notion Module — Create a Page (Client Workspace)

- [ ] Click "+" after the previous Notion module
- [ ] Select: **Notion → Create a Page**
- [ ] Parent type: Database item
- [ ] Parent ID: map `{{2.id}}` (the ID of the newly created database item)
- [ ] Title: map `{{1.answers[0].text}}` + " — Workspace"
- [ ] Icon: paste a relevant emoji (e.g., 📁)

**Show on screen:**
- The Create a Page module settings
- The parent ID being mapped from the previous module's output

### Step 5: Test with Sarah Johnson

- [ ] Click "Run once"
- [ ] Submit Typeform with: Name: Sarah Johnson | Email: sarah@example.com | Project Type: Brand Identity | Budget: 2500 | Start Date: 2024-06-15
- [ ] Watch execution in Make — all modules green
- [ ] Switch to Notion — show Sarah Johnson in the Clients database
- [ ] Click into her entry — show all properties populated
- [ ] Click into her Workspace page — show it exists and is empty (ready to use)

---

## SCENE 3 — AUTOMATION 2: Personalized Welcome Email

### Step 1: Add Gmail Module to Existing Scenario

- [ ] In the same scenario, click "+" after the last Notion module
- [ ] Search: "Gmail"
- [ ] Select: **Gmail → Send an Email**
- [ ] Connect Gmail account

### Step 2: Configure the Email

**Fields to configure (show each one clearly):**

| Field | Value |
|---|---|
| To | `{{1.answers[1].email}}` |
| Subject | `Welcome to [Your Business], {{1.answers[0].text}}!` |
| Content Type | HTML |
| Body | (see template below) |

**Email body template (paste into the Body field):**

```
Hi {{1.answers[0].text}},

Welcome — I'm excited to work with you on your {{1.answers[2].choice.label}} project!

Here's a quick summary of what we've confirmed:

Project: {{1.answers[2].choice.label}}
Budget: ${{1.answers[3].number}}
Start Date: {{1.answers[4].date}}

Your project portal is live and ready:
[PORTAL LINK — map {{3.url}} from the Notion Create Page module]

Your next step is to review the portal and confirm the project details look correct. I'll be in touch within 24 hours with a detailed kickoff plan.

Looking forward to it!

[Your Name]
[Your Business]
```

**Show on screen:**
- The Body field with variables highlighted
- Zoom in on the "To" field mapping
- The subject line with the dynamic name variable

### Step 3: Test

- [ ] Run scenario again with Sarah Johnson data
- [ ] Switch to Gmail (or test inbox) — show the received email
- [ ] Zoom in on: personalized subject line, project type, budget, start date, portal link

---

## SCENE 4 — AUTOMATION 3: Client Portal (Notion Template Setup)

### Step 1: Create the Portal Template in Notion

- [ ] Open Notion → Clients database
- [ ] Click the dropdown arrow next to "+ New" → "New template"
- [ ] Name the template: "Client Portal"
- [ ] Build the template structure:

**Sections to show being created:**

```
# [Client Name] — Project Portal

## Project Overview
[Brief description of the project — fill in at start]
Status: Active | Start Date: [date] | Target End: [date]

## Deliverables
☐ Deliverable 1
☐ Deliverable 2
☐ Deliverable 3

## Timeline
| Phase | Start | End | Status |
|-------|-------|-----|--------|
| Discovery | | | |
| Design | | | |
| Delivery | | | |

## Communication Log
[Date — note — action item]

## Files & Assets
[Drag files here or paste links]
```

- [ ] Save the template
- [ ] Show how to set it as the default template for new entries

**Show on screen:**
- The template editor in Notion
- Each section being typed out
- The "Set as default" toggle

### Step 2: Share the Portal

- [ ] Open Sarah Johnson's entry → click into her Workspace page
- [ ] Apply the portal template (or show it already applied if set as default)
- [ ] Click "Share" (top right)
- [ ] Toggle "Share to web" ON
- [ ] Click "Copy link"
- [ ] Paste that link into the Make email module's Body field (Portal Link placeholder)

**Show on screen:**
- The Share menu
- The "Share to web" toggle being turned ON
- The link being copied
- Going back to Make and pasting the link

---

## SCENE 5 — AUTOMATION 4: Project Close, Archive & Report

### Step 1: Create a New Make Scenario

- [ ] Make dashboard → "Create a new scenario"
- [ ] First module: **Notion → Watch Database Items**
- [ ] Database: Clients
- [ ] Filter: Status = "Completed" (use the filter option in the module)

**Show on screen:**
- The Notion trigger being configured
- The filter setup — Status property, equals, "Completed"

### Step 2: Archive the Client Entry

- [ ] "+" → **Notion → Update a Page**
- [ ] Page ID: map `{{1.id}}` from the Notion trigger
- [ ] Add property update: "Archived" → true (or update Status to "Archived" if you use that)

**Alternative (show either):**
- Update a property called "Archive Date" to today's date using `{{now}}`
- This removes them from the active dashboard view

**Show on screen:**
- The Update a Page module
- The property being updated
- How the active dashboard view now excludes Completed entries (show a filter on the Notion database)

### Step 3: Generate Project Report (Google Docs)

- [ ] "+" → **Google Docs → Create a Document from Template**
- [ ] Template: select your project report template from Google Drive
- [ ] Map the variables:

| Template Variable | Make Mapping |
|---|---|
| `{{client_name}}` | `{{1.properties.Name.title[0].plain_text}}` |
| `{{project_type}}` | `{{1.properties.Project Type.select.name}}` |
| `{{start_date}}` | `{{1.properties.Start Date.date.start}}` |
| `{{end_date}}` | `{{formatDate(now; "YYYY-MM-DD")}}` |
| `{{budget}}` | `{{1.properties.Budget.number}}` |

**Show on screen:**
- The Google Docs module
- The template variable mapping
- A preview of what the report template looks like in Google Drive

### Step 4: Send Notification Email

- [ ] "+" → **Gmail → Send an Email**
- [ ] To: your own business email
- [ ] Subject: `Project Closed: {{1.properties.Name.title[0].plain_text}}`
- [ ] Body: "The project for [Client Name] has been marked complete and archived. View the report: [link to generated Google Doc]"
- [ ] Map the Google Doc URL from the previous module

**Show on screen:**
- The final Gmail module
- The notification email being configured

### Step 5: Test Automation 4

- [ ] In Notion, change a test client's Status to "Completed"
- [ ] Back in Make, click "Run once"
- [ ] Watch the scenario execute
- [ ] Show: client entry updated in Notion, Google Doc generated, email received

---

## FINAL SCENE — Full Dashboard View

- [ ] Go to Make.com main dashboard → "Scenarios" tab
- [ ] Show all scenarios listed:
  - ✅ Client Intake → Notion Profile + Email
  - ✅ Project Close → Archive + Report
- [ ] Show each scenario with green "Active" indicator and last run timestamp

**What to say on camera (already in Voice.md):** Four scenarios. Active. Quiet. Working.

---

## SCREEN RECORDING TECHNICAL NOTES

- Resolution: 1920×1080
- Browser zoom: 110% (Make), 100% (Notion)
- Hide bookmarks bar for clean look
- Use cursor spotlight tool during module configuration
- Slow down mouse over dropdown menus — let viewers read the options
- When mapping variables, pause 2–3 seconds on each mapped field
- Record the email arriving in real time if possible (adds authenticity)
- For the hook scene: record after everything is built. Use real execution, not a re-run with cached data.
