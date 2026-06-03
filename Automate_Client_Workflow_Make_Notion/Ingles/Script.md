# Script — Video #06
# "How I Automated My Entire Client Workflow with Make + Notion (Real Numbers)"
# Duration: 18–20 min | Voice: Adam or Josh | ElevenLabs Turbo v2.5 | Speed: 0.95x

---

## SEGMENT 1 — HOOK (0:00–1:30)

[VISUAL: Screen recording — Make.com scenario running live. Trigger fires, modules activate in sequence, green checkmarks cascade across the screen.]
[TEXTO EN PANTALLA: "WATCH THIS RUN IN REAL TIME"]

[VOZ]
Stop. Watch this for five seconds.

[PANTALLA: Pause on the running scenario — modules lighting up one by one]

[VOZ]
A new client just submitted a form. And without me touching anything — their profile is already built in Notion, a welcome email just hit their inbox, their client portal is live, and I'm ready to start work.

[TEXTO EN PANTALLA: "0 minutes of manual setup. 0 clicks from me."]

[VISUAL: Zoom into Notion workspace — a freshly created client profile page with all fields pre-populated]

[VOZ]
That entire process — what used to take me 45 minutes per client — now takes Make and Notion about 11 seconds.

[TEXTO EN PANTALLA: "45 min → 11 seconds"]

[VOZ]
In this video, I'm going to show you exactly how I built this system. Four automations. Real setup. Real numbers. And by the end, you'll be able to copy it for your own client workflow — even if you've never used Make or Notion before.

[BROLL: Quick cuts — Make dashboard, Notion client database, email inbox with welcome email, project completion screen]

[VOZ]
Let's get into it.

---

## SEGMENT 2 — THE PROBLEM (1:30–3:30)

[VISUAL: Split screen — calendar on the left packed with client meetings, task list on the right with manual admin tasks highlighted in red]

[VOZ]
Here's the dirty truth about running a freelance business or a small agency: the work itself is maybe 60% of your time. The other 40%? Admin.

[TEXTO EN PANTALLA: "The Admin Tax: ~40% of your time"]

[VOZ]
Every time a new client signs, you have to create their folder, send a welcome email, set up their project board, add them to your CRM, schedule an onboarding call — and half the time, something gets forgotten or done inconsistently.

[VISUAL: Messy Notion workspace with inconsistent client pages — some missing fields, different formats, incomplete entries]

[VOZ]
I was spending 8 to 12 hours every single month just on client admin. With only five clients. That's not scalable. That's not sustainable.

[TEXTO EN PANTALLA: "8–12 hrs/month on admin — with only 5 clients"]

[VOZ]
And if you charge $50 an hour — which is honestly on the low end for most freelancers — that's $400 to $600 a month of billable time you're burning on busywork.

[TEXTO EN PANTALLA: "$400–$600/month in lost billable hours"]

[VOZ]
So I decided to fix it. And I'm going to show you exactly what I built — and the exact numbers on the other side.

---

## SEGMENT 3 — SYSTEM OVERVIEW (3:30–5:30)

[VISUAL: Clean diagram slide — four connected boxes labeled Automation 1, 2, 3, 4 with arrows flowing between them]
[TEXTO EN PANTALLA: "THE 4-AUTOMATION CLIENT SYSTEM"]

[VOZ]
Here's the full picture before we zoom into each piece.

[PANTALLA: Diagram animates — box 1 highlights]

[VOZ]
Automation one: a client fills out your intake form. Make catches that submission instantly and builds their entire profile in Notion. No copy-paste. No manual entry.

[PANTALLA: Box 2 highlights]

[VOZ]
Automation two: the moment that Notion profile is created, Make fires off a personalized welcome email — with the client's name, their project details, and their next steps.

[PANTALLA: Box 3 highlights]

[VOZ]
Automation three: Notion automatically generates a shared client portal — a dedicated page the client can view to track their project in real time.

[PANTALLA: Box 4 highlights]

[VOZ]
Automation four: when the project closes, Make archives everything — the files, the notes, the communications — and generates a simple project report you can send or keep on file.

[VISUAL: Make scenario dashboard with four scenarios listed and active]

[VOZ]
This runs on Make's free plan for the first 1,000 operations a month, and Notion's free tier handles everything on the database side. Your total stack cost when you're starting? Zero dollars.

[TEXTO EN PANTALLA: "Stack cost: $0 to start | Scales to ~$17/mo with paid plans"]

[VOZ]
When you scale with a paid Make plan and Notion Plus, you're looking at about $17 a month total. I'll break down the ROI at the end — because the numbers are kind of ridiculous.

---

## SEGMENT 4 — AUTOMATION 1: Client Form → Notion Profile (5:30–8:30)

[VISUAL: Screen recording — Make.com, new scenario creation screen]
[TEXTO EN PANTALLA: "AUTOMATION 1: Form Submission → Notion Profile"]

[VOZ]
Alright, let's build this. Open Make.com and create a new scenario.

[PANTALLA: Click "Create a new scenario" → search bar → type "Typeform"]

[VOZ]
Your trigger is going to be whatever form tool you use. I'm using Typeform here, but this works identically with Google Forms, Jotform, or a Tally form. Same logic, different connection.

[PANTALLA: Select Typeform → choose "Watch Responses" trigger → connect account → select intake form]

[VOZ]
Connect your Typeform account, select your intake form, and set the trigger to watch for new responses. Make is now listening. Any new submission will fire this scenario instantly.

[PANTALLA: Click the "+" icon → add module → search "Notion" → select "Create a Database Item"]

[VOZ]
Now add a Notion module. Search for Notion and select "Create a Database Item."

[PANTALLA: Connect Notion account → choose the "Clients" database from the dropdown]

[VOZ]
Connect your Notion account and point it at your Clients database. Now here's the key part: mapping the fields.

[PANTALLA: Field mapping interface — left side shows Typeform answers, right side shows Notion properties. Map: Answer 1 → "Client Name" (Title), Answer 2 → "Email" (Email), Answer 3 → "Project Type" (Select), Answer 4 → "Budget" (Number), Answer 5 → "Start Date" (Date)]

[VOZ]
You're mapping each form answer to the corresponding Notion property. Client name, email address, project type, budget, start date — every piece of information flows directly from the form into the right field. No copy-paste. Ever.

[TEXTO EN PANTALLA: "Map every field. One time. Never again."]

[PANTALLA: Add a second Notion module → "Create a Page" → set Parent to the newly created database item → Title: map client name from Typeform]

[VOZ]
Then add one more Notion module to create a sub-page inside that database entry. This becomes the client's personal workspace — where all their project notes, deliverables, and communication will live.

[PANTALLA: Click "Run once" to test → use test data: Name: Sarah Johnson | Email: sarah@example.com | Project Type: Brand Identity | Budget: 2500 | Start Date: June 15]

[VOZ]
Let's test it. I'm submitting test data — Sarah Johnson, brand identity project, $2,500 budget.

[PANTALLA: Watch the scenario execute — modules turn green one by one → cut to Notion where Sarah Johnson's profile and workspace page appear]

[VOZ]
And there it is. Sarah Johnson is in Notion. Every field populated. Her workspace page is created. All in about three seconds.

[TEXTO EN PANTALLA: "3 seconds. Fully automated. Every new client."]

---

## SEGMENT 5 — AUTOMATION 2: Personalized Welcome Email (8:30–11:00)

[VISUAL: Continue in Make — same scenario, adding after the Notion modules]
[TEXTO EN PANTALLA: "AUTOMATION 2: Personalized Welcome Email"]

[VOZ]
Automation two builds directly on what we just set up. After Notion creates the client profile, Make immediately fires a personalized welcome email — automatically.

[PANTALLA: In the same Make scenario, click "+" after the last Notion module → search "Gmail" → select "Send an Email"]

[VOZ]
After your Notion modules, add an email module. I'm using Gmail here, but SendGrid, Mailgun, or any SMTP connection works the same way.

[PANTALLA: Configure the email module — "To" field: map the Email answer from Typeform. Subject: type "Welcome to [Your Business Name], " then click the variable picker → select "Client Name" from Typeform]

[VOZ]
Map the "To" field to the client's email from the form submission. For the subject line, combine static text with a dynamic variable — "Welcome to the team, Sarah!" — so it's personalized for every single client, automatically.

[PANTALLA: Email body field — show the template text with yellow-highlighted dynamic variables: {{1.answers.name}}, {{1.answers.project_type}}, {{1.answers.start_date}}, and a placeholder for the portal link]

[VOZ]
The email body is a template with variables dropped in. Their name, their project type, their start date, and a link to their client portal — which we're building next. Make swaps in the real values for every new client.

[PANTALLA: Preview panel showing the rendered email — "Hi Sarah, welcome to the team! Your Brand Identity project is confirmed starting June 15. Here's your project portal: [link]. Your next step is..."]

[BROLL: Close-up of a phone screen — email notification arrives, user taps it, sees the personalized welcome email]

[VOZ]
The client's experience: they submit a form, and within 60 seconds they have a professional, personalized email in their inbox. That's the kind of first impression that builds trust before you've said a word.

[TEXTO EN PANTALLA: "Form submission → welcome email in < 60 seconds"]

[VOZ]
No more "I'll send you the details shortly." No more copy-pasting your template. It just happens.

---

## SEGMENT 6 — AUTOMATION 3: Auto-Generated Client Portal (11:00–13:30)

[VISUAL: Notion workspace — a polished, structured client portal page]
[TEXTO EN PANTALLA: "AUTOMATION 3: Auto-Generated Client Portal"]

[VOZ]
This one is my favorite piece of the system. When a new client entry is created in your Notion database, Notion automatically spins up a structured portal they can actually view and interact with.

[PANTALLA: Open Notion → Clients database → click into Sarah Johnson's entry → show the portal page with sections: Project Overview, Deliverables (checklist), Timeline (table), Communication Log, Files]

[VOZ]
Here's what the portal looks like from inside. Project Overview at the top, a Deliverables checklist, a Timeline table, a Communication Log, and a Files section. Everything the client needs to stay informed — without them having to ask you anything.

[PANTALLA: Click the three-dot menu on the database → "Templates" → show the existing client portal template → explain it auto-applies to new entries]

[VOZ]
You set this up once as a Notion database template. Every time Make creates a new client entry, Notion automatically applies the template to that page. Every portal looks identical, consistent, and professional — regardless of which client it is.

[PANTALLA: Inside Sarah Johnson's portal page → click "Share" in the top right → toggle "Share to web" → copy the link]

[VOZ]
To give the client access, you click Share and either invite them directly by email — they get a free Notion account — or turn on "Share to web" for a public read-only link they can bookmark.

[PANTALLA: Go back to Make → click on the Welcome Email module → scroll to the portal link field → paste or map the Notion page URL that was created]

[VOZ]
And that portal link is exactly what goes into the welcome email from Automation Two. The client gets the email, clicks the link, and they're looking at their live project portal. In real time.

[TEXTO EN PANTALLA: "Form → Profile → Portal → Email: all in under 90 seconds"]

[VOZ]
From form submission to live, shared client portal: under 90 seconds. That used to take me 40 minutes.

[TEXTO EN PANTALLA: "40 minutes → 90 seconds"]

---

## SEGMENT 7 — MID-VIDEO CTA (13:30–14:00)

[VISUAL: Freeze frame on the Make scenario with all modules connected]
[TEXTO EN PANTALLA: "WANT THE FULL SYSTEM — PRE-BUILT?"]

[VOZ]
Quick pause here. If you want to skip the build-it-yourself part and just have this entire system ready to import — the Make scenario blueprint, the Notion database templates, the email sequences, and a step-by-step setup guide — I packaged it all together.

[TEXTO EN PANTALLA: "Make + Notion Client Workflow Pack — $67 | Link in description"]

[VOZ]
It's $67, link is in the description. Everything pre-built, ready to plug in your accounts and run. Okay — let's finish the fourth automation.

---

## SEGMENT 8 — AUTOMATION 4: Project Close & Archive (14:00–16:30)

[VISUAL: Screen recording — Notion Clients database, status dropdown on a client entry]
[TEXTO EN PANTALLA: "AUTOMATION 4: Auto-Archive + Project Report"]

[VOZ]
The final automation kicks in when a project ends. In Notion, you change the client's status to "Completed" — one click — and Make handles everything else.

[PANTALLA: In Notion, click the Status field on a client entry → change from "Active" to "Completed"]

[PANTALLA: In Make, create a new scenario → add Notion trigger → "Watch Database Items" → select Clients database → set filter: Status = "Completed"]

[VOZ]
Open Make and create a new scenario. The trigger is a Notion "Watch Database Items" module — it's watching your Clients database for any entry where Status flips to "Completed."

[PANTALLA: Add module → Notion → "Update a Page" → set "Archived" toggle to true, or add to an "Archive" view using a filter property]

[VOZ]
The first action archives the client's page — either by toggling a Notion property that removes them from your active dashboard, or by moving the entry to a separate Archive database. Either way, they vanish from your working view automatically.

[PANTALLA: Add module → Google Docs → "Create a Document from Template" → select project report template → map fields: Client Name, Project Type, Start Date, End Date (today), Deliverables, Notes]

[VOZ]
Next, Make generates a project report. Using a Google Docs template — or a Notion page template — it fills in the client name, project type, dates, deliverables list, and any notes from the project. One clean document, every time.

[PANTALLA: Add final module → Gmail → "Send an Email" → To: your own email → Subject: "Project Closed: [Client Name]" → attach or link the generated report]

[VOZ]
Finally, Make sends that report to your own email as a project-closed notification. You have a record. The client is archived. The workspace is clean. And you didn't do any of it manually.

[TEXTO EN PANTALLA: "Project closed → Archived → Report generated → You're notified. Automatically."]

[PANTALLA: Make dashboard showing all four scenarios: active, green indicators, last run timestamps]

[VOZ]
Here's what your Make dashboard looks like when all four are running. Four scenarios. Active. Quiet. Working in the background while you focus on actual client work.

---

## SEGMENT 9 — REAL NUMBERS (16:30–17:30)

[VISUAL: Clean data slide — two-column table, "Before Automation" vs. "After Automation"]
[TEXTO EN PANTALLA: "REAL NUMBERS — BEFORE VS. AFTER"]

[VOZ]
Let's talk numbers. Because this is the part that actually matters.

[PANTALLA: Animate table rows appearing one at a time]

[TEXTO EN PANTALLA:
"TASK                        | BEFORE    | AFTER
New client setup             | 45 min    | 90 sec
Welcome email                | 15 min    | Automatic
Client portal creation       | 30 min    | Automatic
Project close & archive      | 20 min    | Automatic
─────────────────────────────────────────────────
Total per client             | ~110 min  | ~2 min
Monthly admin (5 clients)    | 8–12 hrs  | < 30 min"]

[VOZ]
Before this system, every new client cost me roughly 110 minutes of admin time. Five clients a month means 8 to 12 hours of pure busywork — gone.

[VOZ]
After automation? The entire cycle takes maybe two minutes of my attention per client. And that two minutes is just me reviewing that everything looks right.

[TEXTO EN PANTALLA: "Time saved: 8–12 hours/month"]

[VOZ]
At $50 an hour, that's $400 to $600 back in billable capacity every single month. The Make paid plan costs $9 a month. Notion Plus is $8 a month. Total stack: $17.

[TEXTO EN PANTALLA: "Stack cost: $17/mo | Recovered value: $400–$600/mo | ROI: 23–35x"]

[VOZ]
That is a 23 to 35 times return on your monthly investment. Every month. From tools you're probably going to use anyway.

---

## SEGMENT 10 — AFFILIATE CTA (17:30–18:00)

[VISUAL: Split screen — Make.com homepage on the left, Notion homepage on the right]
[TEXTO EN PANTALLA: "START FREE — LINKS IN DESCRIPTION"]

[VOZ]
Both tools have solid free plans — you can build everything I showed you today without spending a dollar. The sign-up links for Make and Notion are in the description. Using my links supports this channel at no cost to you — and Notion gives you 50% off the first paid year through my link.

[TEXTO EN PANTALLA: "Make.com — [LINK_AFILIADO_MAKE] | Notion — [LINK_AFILIADO_NOTION]"]

[VOZ]
Start free. Build the system. Scale when you're ready.

---

## SEGMENT 11 — PRODUCT CTA (18:00–18:30)

[VISUAL: Clean product mockup — "Make + Notion Client Workflow Pack" with visual of included files]
[TEXTO EN PANTALLA: "MAKE + NOTION CLIENT WORKFLOW PACK — $67"]

[VOZ]
And if you want the complete plug-and-play version — the Make scenario blueprints, the Notion database templates, the welcome email sequence, and a full setup guide — it's all in the combo pack for $67.

[TEXTO EN PANTALLA: "Includes: 4 Make blueprints | 3 Notion templates | Email sequence | Setup guide"]

[VOZ]
Everything I use with my own clients, pre-built and ready to import. Link is in the description.

[TEXTO EN PANTALLA: "[LINK_PRODUCTO_COMBO]"]

---

## SEGMENT 12 — SUBSCRIBE CTA (18:30–19:00)

[VISUAL: Channel subscribe animation — bell icon, subscriber count ticking up]
[TEXTO EN PANTALLA: "NEW VIDEO EVERY WEEK"]

[VOZ]
If this video saved you even one hour of admin time this week, hit subscribe. Every week I drop a new video on automating the most time-consuming parts of running a freelance business or a SaaS operation. Real systems, real setups, real numbers.

---

## SEGMENT 13 — OUTRO: Video #07 Teaser (19:00–19:30)

[VISUAL: Teaser thumbnail or B-roll clip suggesting a Zapier vs. Make comparison — side-by-side logos, test dashboard]
[TEXTO EN PANTALLA: "NEXT WEEK → Zapier vs. Make: Which One Should You Actually Use?"]

[VOZ]
Next week: Zapier versus Make. Head to head. I'm running the same five automations on both platforms — comparing price, complexity, and real performance — so you can make the right call for your stack without wasting money on the wrong tool. See you there.

[VISUAL: End screen — subscribe button, Video #05 card on the left, Video #07 preview card on the right]

---

*END OF SCRIPT — Video #06*
*Estimated runtime: 18–20 minutes*
*Voice: Adam or Josh | ElevenLabs Turbo v2.5 | Speed: 0.95x*
