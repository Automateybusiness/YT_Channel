# Voice — Video #06 (English)
# ElevenLabs | Voice: Adam or Josh | Turbo v2.5 | Speed: 0.95x
# Paste each paragraph as a separate generation for best results

---

Stop. Watch this for five seconds.

A new client just submitted a form. And without me touching anything — their profile is already built in Notion, a welcome email just hit their inbox, their client portal is live, and I'm ready to start work.

That entire process — what used to take me 45 minutes per client — now takes Make and Notion about 11 seconds.

In this video, I'm going to show you exactly how I built this system. Four automations. Real setup. Real numbers. And by the end, you'll be able to copy it for your own client workflow — even if you've never used Make or Notion before.

Let's get into it.

---

Here's the dirty truth about running a freelance business or a small agency: the work itself is maybe 60% of your time. The other 40%? Admin.

Every time a new client signs, you have to create their folder, send a welcome email, set up their project board, add them to your CRM, schedule an onboarding call — and half the time, something gets forgotten or done inconsistently.

I was spending 8 to 12 hours every single month just on client admin. With only five clients. That's not scalable. That's not sustainable.

And if you charge $50 an hour — which is honestly on the low end for most freelancers — that's $400 to $600 a month of billable time you're burning on busywork.

So I decided to fix it. And I'm going to show you exactly what I built — and the exact numbers on the other side.

---

Here's the full picture before we zoom into each piece.

Automation one: a client fills out your intake form. Make catches that submission instantly and builds their entire profile in Notion. No copy-paste. No manual entry.

Automation two: the moment that Notion profile is created, Make fires off a personalized welcome email — with the client's name, their project details, and their next steps.

Automation three: Notion automatically generates a shared client portal — a dedicated page the client can view to track their project in real time.

Automation four: when the project closes, Make archives everything — the files, the notes, the communications — and generates a simple project report you can send or keep on file.

This runs on Make's free plan for the first 1,000 operations a month, and Notion's free tier handles everything on the database side. Your total stack cost when you're starting? Zero dollars.

When you scale with a paid Make plan and Notion Plus, you're looking at about $17 a month total. I'll break down the ROI at the end — because the numbers are kind of ridiculous.

---

Alright, let's build this. Open Make dot com and create a new scenario.

Your trigger is going to be whatever form tool you use. I'm using Typeform here, but this works identically with Google Forms, Jotform, or a Tally form. Same logic, different connection.

Connect your Typeform account, select your intake form, and set the trigger to watch for new responses. Make is now listening. Any new submission will fire this scenario instantly.

Now add a Notion module. Search for Notion and select "Create a Database Item."

Connect your Notion account and point it at your Clients database. Now here's the key part: mapping the fields.

You're mapping each form answer to the corresponding Notion property. Client name, email address, project type, budget, start date — every piece of information flows directly from the form into the right field. No copy-paste. Ever.

Then add one more Notion module to create a sub-page inside that database entry. This becomes the client's personal workspace — where all their project notes, deliverables, and communication will live.

Let's test it. I'm submitting test data — Sarah Johnson, brand identity project, $2,500 budget.

And there it is. Sarah Johnson is in Notion. Every field populated. Her workspace page is created. All in about three seconds.

---

Automation two builds directly on what we just set up. After Notion creates the client profile, Make immediately fires a personalized welcome email — automatically.

After your Notion modules, add an email module. I'm using Gmail here, but SendGrid, Mailgun, or any SMTP connection works the same way.

Map the "To" field to the client's email from the form submission. For the subject line, combine static text with a dynamic variable — "Welcome to the team, Sarah!" — so it's personalized for every single client, automatically.

The email body is a template with variables dropped in. Their name, their project type, their start date, and a link to their client portal — which we're building next. Make swaps in the real values for every new client.

The client's experience: they submit a form, and within 60 seconds they have a professional, personalized email in their inbox. That's the kind of first impression that builds trust before you've said a word.

No more "I'll send you the details shortly." No more copy-pasting your template. It just happens.

---

This one is my favorite piece of the system. When a new client entry is created in your Notion database, Notion automatically spins up a structured portal they can actually view and interact with.

Here's what the portal looks like from inside. Project Overview at the top, a Deliverables checklist, a Timeline table, a Communication Log, and a Files section. Everything the client needs to stay informed — without them having to ask you anything.

You set this up once as a Notion database template. Every time Make creates a new client entry, Notion automatically applies the template to that page. Every portal looks identical, consistent, and professional — regardless of which client it is.

To give the client access, you click Share and either invite them directly by email — they get a free Notion account — or turn on "Share to web" for a public read-only link they can bookmark.

And that portal link is exactly what goes into the welcome email from Automation Two. The client gets the email, clicks the link, and they're looking at their live project portal. In real time.

From form submission to live, shared client portal: under 90 seconds. That used to take me 40 minutes.

---

Quick pause here. If you want to skip the build-it-yourself part and just have this entire system ready to import — the Make scenario blueprint, the Notion database templates, the email sequences, and a step-by-step setup guide — I packaged it all together.

It's $67, link is in the description. Everything pre-built, ready to plug in your accounts and run. Okay — let's finish the fourth automation.

---

The final automation kicks in when a project ends. In Notion, you change the client's status to "Completed" — one click — and Make handles everything else.

Open Make and create a new scenario. The trigger is a Notion "Watch Database Items" module — it's watching your Clients database for any entry where Status flips to "Completed."

The first action archives the client's page — either by toggling a Notion property that removes them from your active dashboard, or by moving the entry to a separate Archive database. Either way, they vanish from your working view automatically.

Next, Make generates a project report. Using a Google Docs template — or a Notion page template — it fills in the client name, project type, dates, deliverables list, and any notes from the project. One clean document, every time.

Finally, Make sends that report to your own email as a project-closed notification. You have a record. The client is archived. The workspace is clean. And you didn't do any of it manually.

Here's what your Make dashboard looks like when all four are running. Four scenarios. Active. Quiet. Working in the background while you focus on actual client work.

---

Let's talk numbers. Because this is the part that actually matters.

Before this system, every new client cost me roughly 110 minutes of admin time. Five clients a month means 8 to 12 hours of pure busywork — gone.

After automation? The entire cycle takes maybe two minutes of my attention per client. And that two minutes is just me reviewing that everything looks right.

At $50 an hour, that's $400 to $600 back in billable capacity every single month. The Make paid plan costs $9 a month. Notion Plus is $8 a month. Total stack: $17.

That is a 23 to 35 times return on your monthly investment. Every month. From tools you're probably going to use anyway.

---

Both tools have solid free plans — you can build everything I showed you today without spending a dollar. The sign-up links for Make and Notion are in the description. Using my links supports this channel at no cost to you — and Notion gives you 50% off the first paid year through my link.

Start free. Build the system. Scale when you're ready.

---

And if you want the complete plug-and-play version — the Make scenario blueprints, the Notion database templates, the welcome email sequence, and a full setup guide — it's all in the combo pack for $67.

Everything I use with my own clients, pre-built and ready to import. Link is in the description.

---

If this video saved you even one hour of admin time this week, hit subscribe. Every week I drop a new video on automating the most time-consuming parts of running a freelance business or a SaaS operation. Real systems, real setups, real numbers.

---

Next week: Zapier versus Make. Head to head. I'm running the same five automations on both platforms — comparing price, complexity, and real performance — so you can make the right call for your stack without wasting money on the wrong tool. See you there.
