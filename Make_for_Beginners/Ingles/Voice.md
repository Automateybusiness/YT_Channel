# VIDEO #03 — Voice Script (ElevenLabs Clean Text)
**Voice:** Adam or Josh | ElevenLabs Turbo v2.5 | Speed: 0.95x
**Phonetics:** Make.com → "Make dot com" | Zapier → "Zay-pier" | ClickUp → "Click-Up"

---

What if I told you that right now, every time someone sends you an email with an attachment, it automatically gets saved to the right folder in Google Drive — labeled, organized, ready — without you touching a thing?

And that's just one of the automations we're building today.

In the next 20 minutes, you're going to build two real automations in Make dot com — from scratch — even if you've never heard of it before today.

By the end of this video, you'll have a working system that saves you at least 5 hours every single week. Let's go.

---

Before we build anything, let me give you a 90-second explanation of what Make dot com actually is — and why I use it instead of Zay-pier.

Make dot com is a visual automation platform. You connect apps together so they can talk to each other automatically — without writing a single line of code.

Now, you've probably heard of Zay-pier. Zapier is the most popular automation tool out there. But here's the thing — Zapier charges you per task. Every time an automation runs, that's one task consumed. If you're running 10 automations daily, you hit the free tier ceiling fast.

Make dot com's free plan gives you 1,000 operations per month. That's ten times more runway to test and grow before you ever pay a cent.

But it's not just price. Make dot com is dramatically more powerful. In Zapier, your automations are linear — one trigger, one action, done. In Make, you can build branching logic, loops, error handlers, data transformers — all visually, on a canvas that actually makes sense.

For freelancers and small business owners who want serious automation without a serious price tag — Make dot com is the answer. And if you use my link in the description, you'll support the channel at no extra cost to you.

---

Alright, let's get hands-on. Head to Make dot com — link in the description — and click "Get started free."

Sign up with your Google account or email. It takes about 30 seconds.

Welcome to your Make dashboard. On the left, you have your main navigation. Scenarios is where all your automations live. Templates is a library of pre-built flows you can clone. Connections is where you authorize the apps you want to connect.

Let's take a quick tour. Click on "Scenarios" — this is going to be your home base.

Right now it's empty. By the end of this video, you'll have two scenarios sitting right here. Click the blue "Create a new scenario" button.

This is the scenario editor. This big empty canvas is where you build. You see that question mark circle in the middle — that's your starting point. It's waiting for a trigger.

Every automation in Make starts with a trigger — something that happens that kicks everything off. Then you add modules — these are the actions that follow. Let me show you the app library.

Click that circle and you get the full list of apps Make dot com can connect to. Over 1,500 apps. Search for anything — Gmail, Slack, Notion, Stripe, Click-Up, Google Sheets — if you use it, Make probably connects to it.

We'll use Gmail in just a moment. For now, press Escape and let's set up our first automation.

---

Automation number one: every time you receive an email with an attachment in Gmail, Make dot com will automatically save that attachment to a specific Google Drive folder. This is one of those automations that sounds simple but saves you an embarrassing amount of time.

Let's build it. Click that center circle on your canvas.

Search for Gmail.

Now you'll see a list of triggers and actions for Gmail. We want "Watch Emails" — that means Make will check your inbox on a schedule for new emails.

Make dot com will ask you to connect your Gmail account. Click "Add" and sign in with Google. You'll see a permissions screen — Make needs permission to read your emails. Approve it.

Once connected, you'll see the module settings. Here you configure what emails to watch. Under "Folder," select "INBOX." Under "Criteria," select "All mail." Set "Maximum number of results" to 1 — this processes one email at a time.

Now we need to filter for emails that actually have attachments. Find the "Has attachments" option and set it to yes. This prevents Make from triggering on every single email in your inbox.

Click OK to save the module. Now we need to add the next step — the Google Drive upload.

Hover over the Gmail module until you see a small plus icon appear on the right. Click it to add the next module.

Search for Google Drive.

From the action list, select "Upload a File." This module takes a file and sends it to your Drive.

Connect your Google Drive account the same way — authorize Make, click Allow.

For the "File Name" field, click inside it. A data mapping panel appears showing all the data fields that came from your Gmail module. Expand "Attachments" and select "Name." This keeps the file's original name.

For the "Data" field — this is the actual file content — select "Attachments" then "Data" from the same mapping panel.

For the destination folder, click the folder picker and navigate to where you want attachments saved. Select your "Email Attachments" folder, or create one on the spot.

Click OK. Your canvas now shows two connected modules. This is your first automation.

Before we turn it on, let's test it. Click the "Run once" button at the bottom left of the editor.

Make is scanning your Gmail inbox right now for the most recent email with an attachment. Watch the modules — they'll light up green as data flows through.

Both green — that's success. Click the Gmail module to inspect the data it found.

You can see the exact email it picked up, the attachment name, the sender, the date. Now click the Drive module.

The Drive module shows the file was uploaded successfully. Let's verify in Google Drive.

There it is. That file is now in Google Drive, automatically saved without any manual effort on your part.

Now activate it. Find the toggle at the bottom left of the screen — it shows OFF by default. Click it to turn the scenario ON.

From now on, every 15 minutes, Make dot com will check your Gmail, find any new emails with attachments, and save them to Drive. Automatically. Silently. While you focus on actual work.

---

Quick pause. If you want to skip the setup time and go straight to having 10 automations running in your business today, I built a pack of 10 Make dot com templates — pre-built, fully tested, ready to import in one click. Client onboarding, lead capture, content repurposing, invoice follow-up — all in one pack. It's $47 and the link is in the description. Now — automation number two.

---

Automation number two is a lead capture pipeline. When someone fills out your contact form, Make dot com will simultaneously create a task in Click-Up for you to follow up on, and send the lead a warm welcome email. No manual data entry. No dropped leads.

For this automation, we'll use Make dot com's built-in webhook trigger. A webhook is basically a web address that your form tool can send data to the moment someone submits.

Create a new scenario. Click the center circle to add a trigger.

Search for "Webhooks" and select the Webhooks app. Choose "Custom webhook" as the trigger type.

Click "Add" to create a new webhook. Name it "Contact Form" and click Save.

Make generates a unique URL. Copy this URL — you'll paste it into whatever form tool you use. This could be Typeform, Tally dot so, your website contact form, or even a Google Form.

For the test, I'm going to simulate a form submission. Send a test POST request with fields: name, email, and message. Make dot com is listening and will capture whatever data comes in.

Make received the test data and has mapped the three fields: name, email, and message. Now it knows the structure. Let's add the actions.

First action: Click-Up task. Search for Click-Up.

Select "Create a Task." Connect your Click-Up account — authorize Make, click Allow.

In the task settings, select your Click-Up workspace, your space, and then the list. I have a list called "New Leads" — select yours, or create this list in Click-Up right now.

For the task name, click the field and map data from the webhook. Type "Follow up: " and then select the "name" field from the webhook data. The task will be called something like "Follow up: Sarah Johnson."

In the description, map the email address and the message. This gives you all the context right inside the task.

For the due date, let's automatically set it to tomorrow. In the due date field, enter the formula: format date, add days, now, 1. This calculates tomorrow's date automatically every time the automation runs.

Click OK to save the Click-Up module. Now let's add the second action — the welcome email. This is where Make dot com really shines.

Critical step: click the plus icon on the Webhooks module — not the Click-Up module. This creates a parallel branch. Both actions will run at the same time from the same trigger.

Select Gmail and then "Send an Email."

In the "To" field, map the email address from the webhook — this sends the email directly to whoever filled out the form.

For Subject, type something warm: "Thanks for reaching out — I'll follow up soon!"

For the Body, write a short personalized message. Start with "Hi" and map the name field so you're addressing them by name.

Click OK. Now look at your canvas. One webhook trigger, two parallel actions. This is a real business automation.

Run the test. Click "Run once" and send another test form submission.

All three green. Let's verify. Open Click-Up.

The task is there — name, email, message, due date already set for tomorrow. No typing. No copy-pasting. Now check your Gmail Sent folder.

The welcome email went out automatically. The lead gets a response the second they submit the form, even if you're asleep. That is what automation does for your business.

Back in Make, turn this scenario on.

You now have two automations running 24 hours a day, 7 days a week, handling tasks that used to eat up your time.

---

Let's recap what you built today. Automation one: Gmail to Google Drive — every attachment in your inbox is automatically saved and organized. Automation two: contact form to Click-Up and Gmail — every new lead gets a task in your project manager and a welcome email, instantly, automatically.

And you did all of this on the free plan of Make dot com. If you want to go further, their paid plans start at $9 a month and unlock more operations, more scenarios, and faster check intervals. Use the link in the description to get started.

Now if you want to skip straight to having 10 professional automations in your business without building them from scratch — grab the template pack. It includes automations for client onboarding, lead management, content repurposing, invoice follow-up, and more. These are the exact workflows I use. $47, one-time, instant download, import into Make in one click. Link is in the description below.

If this video was useful, subscribe — we put out a new automation tutorial every single week. Hit the bell so you don't miss next week's video where we go head to head with the three biggest project management tools on the market — Notion versus Click-Up versus Monday dot com. Which one should you actually be using? We'll break it down completely.

Drop a comment telling me which automation you're building first — I read every single one. See you next week.
