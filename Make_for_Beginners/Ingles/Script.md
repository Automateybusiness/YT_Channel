# VIDEO #03 — Make.com for Beginners: Build Your First Automation in 20 Minutes
**Channel:** Automate Your Business (@AutomateYB)
**Duration:** 20–22 min
**Primary Keyword:** make.com tutorial for beginners
**Voice:** Adam or Josh | ElevenLabs Turbo v2.5 | 0.95x speed

---

## SECTION 1 — HOOK (0:00–1:00)

[VISUAL: Screen recording — Make.com scenario editor open, a scenario actively running. Show the green spinning circles, data flowing through modules in real time.]

[VOZ]
What if I told you that right now, every time someone sends you an email with an attachment, it automatically gets saved to the right folder in Google Drive — labeled, organized, ready — without you touching a thing?

[PANTALLA: Show a Gmail inbox receiving an email with a PDF attachment]

[VOZ]
And that's just one of the automations we're building today.

[VISUAL: Cut to a second scenario running — a contact form submission triggering a ClickUp task and a welcome email being sent simultaneously]

[VOZ]
In the next 20 minutes, you're going to build two real automations in Make dot com — from scratch — even if you've never heard of it before today.

[TEXTO EN PANTALLA: "2 Automations Built from Scratch" + "No Code Required" + "Saves 5+ Hours Per Week"]

[VOZ]
By the end of this video, you'll have a working system that saves you at least 5 hours every single week. Let's go.

[VISUAL: Animated title card — "Make.com for Beginners: Build Your First Automation in 20 Minutes" — AutomateYB branding]

---

## SECTION 2 — WHAT IS MAKE.COM & WHY NOT ZAPIER (1:00–3:00)

[VISUAL: Split screen — Make.com homepage on the left, Zapier homepage on the right]

[VOZ]
Before we build anything, let me give you a 90-second explanation of what Make dot com actually is — and why I use it instead of Zapier.

[PANTALLA: Navigate to make.com/pricing]

[VOZ]
Make dot com is a visual automation platform. You connect apps together so they can talk to each other automatically — without writing a single line of code.

[BROLL: Abstract animation of app icons connecting with lines — Gmail, Google Drive, ClickUp, Slack, Notion, Stripe]

[VOZ]
Now, you've probably heard of Zay-pier. Zapier is the most popular automation tool out there. But here's the thing — Zapier charges you per task. Every time an automation runs, that's one task consumed. If you're running 10 automations daily, you hit the free tier ceiling fast.

[PANTALLA: Show Zapier pricing page — highlight the free tier: 100 tasks/month]

[TEXTO EN PANTALLA: "Zapier Free: 100 tasks/month"]

[VOZ]
Make dot com's free plan gives you 1,000 operations per month. That's ten times more runway to test and grow before you ever pay a cent.

[PANTALLA: Show Make.com pricing page — highlight free tier: 1,000 ops/month]

[TEXTO EN PANTALLA: "Make.com Free: 1,000 ops/month — 10x more"]

[VOZ]
But it's not just price. Make dot com is dramatically more powerful. In Zapier, your automations are linear — one trigger, one action, done. In Make, you can build branching logic, loops, error handlers, data transformers — all visually, on a canvas that actually makes sense.

[VISUAL: Show a complex Make scenario with multiple branches and routers — contrast with a simple Zapier zap]

[VOZ]
For freelancers and small business owners who want serious automation without a serious price tag — Make dot com is the answer. And if you use my link in the description, you'll support the channel at no extra cost to you.

[TEXTO EN PANTALLA: "Make.com — Free to Start — Link in Description"]

---

## SECTION 3 — CREATE ACCOUNT & EXPLORE THE INTERFACE (3:00–6:00)

[PANTALLA: Navigate to make.com — show the homepage]

[VOZ]
Alright, let's get hands-on. Head to Make dot com — link in the description — and click "Get started free."

[PANTALLA: Click "Get started free" — show the sign-up form]

[VOZ]
Sign up with your Google account or email. It takes about 30 seconds.

[PANTALLA: Show the Make.com dashboard after login — highlight the left sidebar]

[VOZ]
Welcome to your Make dashboard. On the left, you have your main navigation. Scenarios is where all your automations live. Templates is a library of pre-built flows you can clone. Connections is where you authorize the apps you want to connect.

[VISUAL: Slowly pan cursor over the left sidebar, highlighting each section]

[VOZ]
Let's take a quick tour. Click on "Scenarios" — this is going to be your home base.

[PANTALLA: Click Scenarios — show the empty scenarios list]

[VOZ]
Right now it's empty. By the end of this video, you'll have two scenarios sitting right here. Click the blue "Create a new scenario" button.

[PANTALLA: Click "Create a new scenario" — show the scenario editor opening with an empty canvas]

[VOZ]
This is the scenario editor. This big empty canvas is where you build. You see that question mark circle in the middle — that's your starting point. It's waiting for a trigger.

[VISUAL: Highlight the center circle with a cursor hover and annotation arrow]

[VOZ]
Every automation in Make starts with a trigger — something that happens that kicks everything off. Then you add modules — these are the actions that follow. Let me show you the app library.

[PANTALLA: Click the center circle — show the app search panel sliding in on the right side]

[VOZ]
Click that circle and you get the full list of apps Make dot com can connect to. Over 1,500 apps. Search for anything — Gmail, Slack, Notion, Stripe, Click-Up, Google Sheets — if you use it, Make probably connects to it.

[PANTALLA: Type "Gmail" in the search box — show Gmail appearing in results]

[VOZ]
We'll use Gmail in just a moment. For now, press Escape and let's set up our first automation.

[PANTALLA: Press Escape to close the app panel — return to empty canvas]

---

## SECTION 4 — AUTOMATION 1: GMAIL → GOOGLE DRIVE (6:00–13:00)

[TEXTO EN PANTALLA: "Automation #1: Save Gmail Attachments to Google Drive — Automatically"]

[VOZ]
Automation number one: every time you receive an email with an attachment in Gmail, Make dot com will automatically save that attachment to a specific Google Drive folder. This is one of those automations that sounds simple but saves you an embarrassing amount of time.

[VISUAL: Clean diagram — Gmail icon → arrow → Google Drive folder icon, with label "runs every 15 minutes, 24/7"]

[VOZ]
Let's build it. Click that center circle on your canvas.

[PANTALLA: Click the center circle — app panel opens]

[VOZ]
Search for Gmail.

[PANTALLA: Type "Gmail" — click on the Gmail app icon]

[VOZ]
Now you'll see a list of triggers and actions for Gmail. We want "Watch Emails" — that means Make will check your inbox on a schedule for new emails.

[PANTALLA: Scroll through Gmail module list — click "Watch Emails"]

[VOZ]
Make dot com will ask you to connect your Gmail account. Click "Add" and sign in with Google. You'll see a permissions screen — Make needs permission to read your emails. Approve it.

[PANTALLA: Show the connection modal — click "Add" — show Google OAuth screen — click Allow — return to module settings]

[VOZ]
Once connected, you'll see the module settings. Here you configure what emails to watch. Under "Folder," select "INBOX." Under "Criteria," select "All mail." Set "Maximum number of results" to 1 — this processes one email at a time.

[PANTALLA: Show the Watch Emails settings panel — configure:
  - Folder: INBOX
  - Criteria: All mail
  - Maximum number of results: 1]

[TEXTO EN PANTALLA: Folder: INBOX | Criteria: All mail | Max results: 1]

[VOZ]
Now we need to filter for emails that actually have attachments. Click "Add a filter" — or look for the "Has attachments" toggle — and set it to yes. This prevents Make from triggering on every single email in your inbox.

[PANTALLA: Find and set the "Has attachments" option to true/yes]

[TEXTO EN PANTALLA: Has Attachments: Yes]

[VOZ]
Click OK to save the module. You'll see the Gmail module appear on the canvas. Now we need to add the next step — the Google Drive upload.

[PANTALLA: Show the Gmail module on canvas — hover over it to reveal the small "+" button on its right edge]

[VOZ]
Hover over the Gmail module until you see a small plus icon appear on the right. Click it to add the next module.

[PANTALLA: Click the "+" icon — app panel opens]

[VOZ]
Search for Google Drive.

[PANTALLA: Type "Google Drive" — click the Google Drive app icon]

[VOZ]
From the action list, select "Upload a File." This module takes a file and sends it to your Drive.

[PANTALLA: Scroll and click "Upload a File"]

[VOZ]
Connect your Google Drive account the same way — authorize Make, click Allow. Then you'll see the upload settings.

[PANTALLA: Show Google OAuth flow — click Allow — return to Upload a File settings panel]

[VOZ]
For the "File Name" field, click inside it. A data mapping panel appears on the left, showing all the data fields that came from your Gmail module — sender, subject, date, attachments. Expand "Attachments" and select "Name." This keeps the file's original name.

[PANTALLA: Click the File Name field — show the left-side mapping panel — expand Attachments — click Name]

[TEXTO EN PANTALLA: File Name → Attachments[ ].Name (from Gmail)]

[VOZ]
For the "Data" field — this is the actual file content — select "Attachments > Data" from the same mapping panel.

[PANTALLA: Click the Data field — select Attachments > Data from the panel]

[TEXTO EN PANTALLA: Data → Attachments[ ].Data (from Gmail)]

[VOZ]
For the destination folder, click the folder picker and navigate to where you want attachments saved. If you have a folder called "Email Attachments" in Drive, select it. If not, you can create one — Make's folder picker lets you create folders on the fly.

[PANTALLA: Click the folder picker — navigate Drive structure — select the "Email Attachments" folder]

[TEXTO EN PANTALLA: Destination Folder: /Email Attachments]

[VOZ]
Click OK. Your canvas now shows two connected modules. This is your first automation.

[PANTALLA: Show both modules on canvas connected by a line: "Gmail: Watch Emails" → "Google Drive: Upload a File"]

[VOZ]
Before we turn it on, let's test it. Click the "Run once" button at the bottom left of the editor.

[PANTALLA: Click "Run once" at the bottom left — show the progress indicator]

[VOZ]
Make is scanning your Gmail inbox right now for the most recent email with an attachment. Watch the modules — they'll light up green as data flows through.

[PANTALLA: Show both modules lighting up green sequentially — Gmail shows "1 bundle" processed — Drive shows "1 bundle" processed]

[VOZ]
Both green — that's success. Click the Gmail module to inspect the data it found.

[PANTALLA: Click the Gmail module bubble — show the detail panel with email metadata and attachment info]

[VOZ]
You can see the exact email it picked up, the attachment name, the sender, the date. Now click the Drive module.

[PANTALLA: Click the Google Drive module bubble — show output: file name, file ID, Drive link]

[VOZ]
The Drive module shows the file was uploaded successfully, complete with its Google Drive file ID. Let's verify in Drive itself.

[PANTALLA: Open new browser tab — navigate to drive.google.com — go to "Email Attachments" folder — show the newly uploaded file]

[VOZ]
There it is. That file is now in Google Drive, automatically saved without any manual effort on your part. Back to Make.

[PANTALLA: Return to the Make scenario editor]

[VOZ]
Now activate it. Find the toggle at the bottom left of the screen — it shows OFF by default. Click it to turn the scenario ON.

[PANTALLA: Find the ON/OFF toggle — click it — it turns blue/green and shows "ON"]

[TEXTO EN PANTALLA: Scenario Status: ACTIVE — Runs every 15 minutes]

[VOZ]
From now on, every 15 minutes, Make dot com will check your Gmail, find any new emails with attachments, and save them to Drive. Automatically. Silently. While you focus on actual work.

[VISUAL: Subtle animation — a clock icon showing "every 15 min" with an automation loop icon]

---

## SECTION 5 — MID-VIDEO CTA (13:00–13:30)

[VOZ]
Quick pause. If you want to skip the setup time and go straight to having 10 automations running in your business today, I built a pack of 10 Make dot com templates — pre-built, fully tested, ready to import in one click. Client onboarding, lead capture, content repurposing, invoice follow-up — all in one pack. It's $47 and the link is in the description. Now — automation number two.

[TEXTO EN PANTALLA: "10 Make.com Templates — $47 — Link in Description Below"]

---

## SECTION 6 — AUTOMATION 2: CONTACT FORM → CLICKUP + WELCOME EMAIL (13:30–20:30)

[TEXTO EN PANTALLA: "Automation #2: Contact Form → ClickUp Task + Client Welcome Email"]

[VOZ]
Automation number two is a lead capture pipeline. When someone fills out your contact form, Make dot com will simultaneously create a task in Click-Up for you to follow up on, and send the lead a warm welcome email. No manual data entry. No dropped leads.

[VISUAL: Diagram — Form icon → Make.com → two arrows: one to ClickUp task icon, one to Gmail envelope icon. Label: "Both happen at the same time."]

[VOZ]
For this automation, we'll use Make dot com's built-in webhook trigger. A webhook is basically a web address that your form tool can send data to the moment someone submits.

[PANTALLA: From the Make dashboard, click "Create a new scenario" — scenario editor opens with blank canvas]

[VOZ]
Create a new scenario. Click the center circle to add a trigger.

[PANTALLA: Click the center circle — app panel opens]

[VOZ]
Search for "Webhooks" and select the Webhooks app. Choose "Custom webhook" as the trigger type.

[PANTALLA: Type "Webhooks" — click Webhooks app — click "Custom webhook"]

[VOZ]
Click "Add" to create a new webhook. Name it "Contact Form" so you remember what it's for, and click Save.

[PANTALLA: Show the webhook creation dialog — type name "Contact Form" — click Save]

[VOZ]
Make generates a unique URL. Copy this URL — you'll paste it into whatever form tool you use. This could be Typeform, Tally dot so, your website contact form, or even a Google Form with a script.

[PANTALLA: Show the generated webhook URL — click the Copy button — URL is highlighted]

[TEXTO EN PANTALLA: "Copy this webhook URL — paste it into your form tool"]

[VOZ]
For the test, I'm going to simulate a form submission. Open a new browser tab and use a tool like Hoppscotch or Insomnia to send a test POST request — or you can set up your actual form first and submit it once.

[PANTALLA: Open a new tab — use a REST client or the form itself to send a test submission with fields: name, email, message]

[TEXTO EN PANTALLA: Test payload: { "name": "Sarah Johnson", "email": "sarah@example.com", "message": "Hi, I'm interested in your services." }]

[VOZ]
Send the test. Make dot com is listening on that webhook URL and will capture whatever data comes in.

[PANTALLA: Return to Make — the Webhooks module now shows a green checkmark and "1 bundle successfully determined"]

[VOZ]
Make received the test data and has mapped the three fields: name, email, and message. Now it knows the structure. Let's add the actions.

[PANTALLA: Hover over the Webhooks module — click the "+" button]

[VOZ]
First action: Click-Up task. Search for ClickUp.

[PANTALLA: App panel opens — type "ClickUp" — click the ClickUp app icon]

[VOZ]
Select "Create a Task." Connect your Click-Up account — click Add, authorize Make, click Allow.

[PANTALLA: Click "Create a Task" — show ClickUp OAuth flow — click Allow — return to task settings panel]

[VOZ]
In the task settings, first select your Click-Up workspace. Then your space. Then the list. I have a list called "New Leads" — select yours, or create this list in Click-Up right now. It takes 10 seconds.

[PANTALLA: Configure ClickUp task module:
  - Workspace: [your workspace]
  - Space: [your space]
  - List: New Leads]

[TEXTO EN PANTALLA: ClickUp → Workspace → Space → List: "New Leads"]

[VOZ]
For the task Name, click the field and map data from the webhook. Type "Follow up: " and then select the "name" field from the webhook data. The task will be called something like "Follow up: Sarah Johnson."

[PANTALLA: Click the Name field — type "Follow up: " — then select from the mapping panel: webhook > name]

[TEXTO EN PANTALLA: Task Name: "Follow up: " + [webhook: name]]

[VOZ]
In the Description, map the email address and the message. This gives you all the context right inside the task.

[PANTALLA: Click the Description field — map: "Email: " + webhook: email + newline + "Message: " + webhook: message]

[TEXTO EN PANTALLA: Description: Email + Message from form]

[VOZ]
For the due date, let's automatically set it to tomorrow. Click-Up accepts timestamps. In Make, you can use a formula. Click the due date field and enter: formatDate(addDays(now; 1); "YYYY-MM-DD"). This calculates tomorrow's date automatically every time the automation runs.

[PANTALLA: Click the Due Date field — enter the date formula]

[TEXTO EN PANTALLA: Due Date formula: formatDate(addDays(now; 1); "YYYY-MM-DD")]

[VOZ]
Click OK to save the Click-Up module. Now let's add the second action — the welcome email. This is where Make dot com really shines.

[PANTALLA: Return to canvas — hover over the WEBHOOKS MODULE (not ClickUp) — click its "+" button to branch in parallel]

[VOZ]
Critical step: click the plus icon on the Webhooks module — not the ClickUp module. This creates a parallel branch. Both actions will run at the same time from the same trigger.

[VISUAL: Show the canvas with the branching structure — two paths leaving the webhook module: one going to ClickUp, one open for Gmail]

[PANTALLA: App panel opens — type "Gmail" — click Gmail app]

[VOZ]
Select "Send an Email."

[PANTALLA: Click "Send an Email" — show the email compose settings panel]

[VOZ]
In the "To" field, map the email address from the webhook — this sends the email directly to whoever filled out the form.

[PANTALLA: Click To field — map: webhook > email]

[TEXTO EN PANTALLA: To: [webhook: email]]

[VOZ]
For Subject, type something warm: "Thanks for reaching out — I'll follow up soon!"

[PANTALLA: Click Subject field — type the subject line]

[VOZ]
For the Body, write a short personalized message. Use the name field to address them by name. Something like: "Hi [name], thanks so much for getting in touch. I've received your message and I'll be back to you within 24 hours. Looking forward to connecting!"

[PANTALLA: Click the Body field — compose the welcome email with the name field mapped at the start]

[TEXTO EN PANTALLA: Body opens with: "Hi [webhook: name]," — then welcome message]

[VOZ]
You can format this as a proper HTML email with your branding, or keep it simple plain text. Either works.

[PANTALLA: Show the completed email body]

[VOZ]
Click OK. Now look at your canvas. One webhook trigger, two parallel actions. This is a real business automation.

[PANTALLA: Show the full scenario: Webhooks: Custom Webhook → (top branch) ClickUp: Create a Task + (bottom branch) Gmail: Send an Email]

[VOZ]
Run the test. Click "Run once" and send another test form submission.

[PANTALLA: Click "Run once" — send test submission — watch all three modules light up green]

[VOZ]
All three green. Let's verify. Open Click-Up.

[PANTALLA: New tab — open ClickUp — navigate to New Leads list — show the new task "Follow up: Sarah Johnson" with description and due date]

[VOZ]
The task is there — name, email, message, due date already set for tomorrow. No typing. No copy-pasting. Now check your Gmail Sent folder.

[PANTALLA: New tab — open Gmail — go to Sent — show the sent welcome email to the test address]

[VOZ]
The welcome email went out automatically. The lead gets a response the second they submit the form, even if you're asleep. That is what automation does for your business.

[VISUAL: Text animation: "Lead submits form → Task created in ClickUp → Welcome email sent → All in under 3 seconds"]

[VOZ]
Back in Make, turn this scenario on.

[PANTALLA: Return to Make — toggle scenario to ON]

[TEXTO EN PANTALLA: Both Scenarios: ACTIVE]

[VOZ]
You now have two automations running 24 hours a day, 7 days a week, handling tasks that used to eat up your time.

---

## SECTION 7 — CTA, PRODUCT PITCH, OUTRO (20:30–22:00)

[VISUAL: Screen showing the Make.com dashboard with both scenarios listed as active]

[VOZ]
Let's recap what you built today. Automation one: Gmail to Google Drive — every attachment in your inbox is automatically saved and organized. Automation two: contact form to Click-Up and Gmail — every new lead gets a task in your project manager and a welcome email, instantly, automatically.

[TEXTO EN PANTALLA: "Automation 1: Gmail Attachments → Google Drive (auto-saves every 15 min)"
"Automation 2: Contact Form → ClickUp Task + Welcome Email (instant)"]

[VOZ]
And you did all of this on the free plan of Make dot com. If you want to go further, their paid plans start at $9 a month and unlock more operations, more scenarios, and faster check intervals. Use the link in the description to get started.

[TEXTO EN PANTALLA: "Make.com Free Plan → Paid Plans from $9/mo — Link in Description"]

[VOZ]
Now if you want to skip straight to having 10 professional automations in your business without building them from scratch — grab the template pack. It includes automations for client onboarding, lead management, content repurposing, invoice follow-up, and more. These are the exact workflows I use. $47, one-time, instant download, import into Make in one click. Link is in the description below.

[TEXTO EN PANTALLA: "10 Make.com Templates Pack — $47 — [LINK_PRODUCTO_TEMPLATES]"]

[VOZ]
If this video was useful, subscribe — we put out a new automation tutorial every single week. Hit the bell so you don't miss next week's video where we go head to head with the three biggest project management tools on the market — Notion versus Click-Up versus Monday dot com. Which one should you actually be using? We'll break it down completely.

[VISUAL: Thumbnail card for Video #04 — "Notion vs ClickUp vs Monday.com: Which Is Best for Freelancers?"]

[TEXTO EN PANTALLA: "Next Week: Notion vs ClickUp vs Monday.com"]

[VOZ]
Drop a comment telling me which automation you're building first — I read every single one. See you next week.

[VISUAL: Outro screen — AutomateYB logo, subscribe button, video cards]

---
*End of Script — Video #03*
*Estimated runtime: ~21 minutes*
*Affiliate mentions: Make.com ×2, ClickUp ×1*
*Product mentions: $47 template pack ×2*
*CTA mentions: Subscribe ×2, Comment ×1*
