# Video #08 — Script (English)
# "n8n vs Make vs Zapier: The Honest Comparison Nobody Else Will Give You"
# Duration target: 18–20 min
# Voice: Adam or Josh | ElevenLabs Turbo v2.5 | Speed 0.95x

---

## SECTION 1 — HOOK (0:00–1:30)

[VOZ]
I've spent two years — and way too much money — testing n8n, Make, and Zapier across real client projects.
And I'm tired of the comparison videos that just regurgitate marketing copy.

So today I'm giving you the honest version.
The one where I tell you which platform I actually use for which type of work.
The one where I say out loud that Zapier is overpriced for what it gives you —
but also that there are real situations where it's the only right answer.

By the end of this video, you'll know exactly which tool fits YOUR situation.
Not some generic answer. Your answer.

[VISUAL]
AI presenter on clean minimal desk background. Direct, confident delivery.

[TEXTO EN PANTALLA]
"2 Years. 3 Platforms. The Honest Truth."

[BROLL]
Quick 3-cut montage: n8n canvas → Make scenario builder → Zapier Zap editor. 2 seconds each.

---

## SECTION 2 — WHY THIS COMPARISON IS DIFFERENT (1:30–3:00)

[VOZ]
Before we get into the tools, let me explain why most comparison videos get this wrong.

They compare features as if every user has the same needs. They don't.
A solo freelancer building client automations has completely different priorities
than a startup with a five-person ops team.
And a developer who can self-host has nothing in common with a non-technical founder
who just wants stuff to work without touching a terminal.

So here's how we're doing this.
I'll evaluate each platform on four criteria: price, ease of use, raw power, and who it's actually built for.
Then I'll demo the exact same automation on all three — so you see the real difference in workflow experience.
And finally, I'll give you a clear recommendation based on your profile.

[VISUAL]
Lower third slide: four criteria listed with icons — Price | Ease of Use | Power | Best For

[TEXTO EN PANTALLA]
"4 Criteria. Same Demo. Clear Recommendation."

---

## SECTION 3 — CRITERIA OVERVIEW (3:00–4:30)

[VOZ]
Let me lay out the framework.

On price:
n8n is free if you self-host — you pay zero. Their cloud version starts at around nine dollars a month.
Make starts at nine dollars a month and gives you ten thousand operations.
Zapier starts at twenty dollars and gets expensive fast once you scale.

On ease of use:
Zapier wins for pure simplicity — it's built for people who have never touched automation before.
Make has a bit more of a learning curve, but it's still very visual and intuitive.
n8n has the steepest learning curve of the three — but if you're comfortable with APIs and logic, it pays off massively.

On raw power:
n8n is the most powerful. It's open source, you can run custom JavaScript inside your workflows,
connect to literally any API, and build complex branching logic.
Make is genuinely powerful for most real business use cases.
Zapier is the most limited in what you can actually build.

Best for:
n8n — developers and technical power users.
Make — freelancers and small agencies running client automations.
Zapier — non-technical teams that need reliability above everything else.

[PANTALLA]
Display the comparison table as a full-screen graphic:

| Criteria     | n8n              | Make        | Zapier              |
|--------------|------------------|-------------|---------------------|
| Price        | Free (self-host) | $9/mo       | $20/mo              |
| Ease of Use  | Medium           | High        | Very High           |
| Power        | Very High        | High        | Medium              |
| Best For     | Developers       | Freelancers | Non-technical teams |

[TEXTO EN PANTALLA]
"Which one wins? It depends entirely on YOU."

---

## SECTION 4 — THE DEMO AUTOMATION SETUP (4:30–5:30)

[VOZ]
Here's the automation I'm going to build on all three platforms.
It's a real workflow I use with clients — simple enough to follow along,
but complex enough to show you meaningful differences.

Step one: a new lead fills out a form.
Step two: that lead gets added to a Google Sheet.
Step three: a Slack message goes out to notify the team.
Step four: a personalized welcome email is sent via Gmail.

Four steps. Same logic. Three platforms. Let's go.

[PANTALLA]
Show a clean workflow diagram on screen:
[Form Trigger] → [Google Sheets: Add Row] → [Slack: Send Message] → [Gmail: Send Email]

[TEXTO EN PANTALLA]
"Same workflow. 3 platforms. You decide."

---

## SECTION 5 — N8N IN DEPTH (5:30–9:00)

[VOZ]
Let's start with N-eight-N.

n8n is open source. You can download it, run it on your own server, and pay nothing.
Or use their cloud version for around nine dollars a month.
For serious power users, self-hosting on a five-dollar Hetzner VPS is a real option —
you get unlimited workflows, unlimited runs, zero per-task costs.

[PANTALLA]
Show n8n dashboard. Click into the workflow canvas.

[VOZ]
This is the n8n canvas. Node-based editor — each block is a node, connected by arrows.
Let me build the lead workflow.

First I'll add a Webhook trigger. This will receive data from the form.

[PANTALLA]
Add Webhook node. Configure it. Show the generated webhook URL.

[VOZ]
Now a Google Sheets node to write the lead into our spreadsheet.
Notice I'm mapping the fields manually — name, email, company.
This is more work than the other two platforms.
But you have total control over exactly what goes where.

[PANTALLA]
Add Google Sheets node. Show the field mapping interface with manual input.

[VOZ]
Next, Slack. Here's where n8n shows its power.
I'm using expressions — double curly braces — to build a dynamic message.
I can write: "New lead from" — and then pull the name field directly from the webhook data.
This expression engine is incredibly flexible once you learn it.

[PANTALLA]
Add Slack node. Open the expression editor. Show live variable reference using {{ $json.name }}.

[VOZ]
And now Gmail for the personalized welcome email.
Same approach — I'm referencing the lead's name and email from the earlier node.

[PANTALLA]
Add Gmail node. Compose email with dynamic fields from the webhook data.

[VOZ]
Let's test it.

[PANTALLA]
Execute the workflow. Show all four nodes turning green with success outputs.

[VOZ]
All green. Everything worked.

Now — that took me about twelve minutes, and I know n8n well.
For a beginner, expect thirty to forty-five minutes, mostly figuring out expressions and OAuth connections.
The documentation is solid, but the tool does assume some technical comfort.

The payoff?
This workflow costs me nothing to run. Zero per-task fees.
If I want to add a fifth step, a tenth step, a hundredth run per day —
the cost stays exactly the same. That's the n8n advantage.

[TEXTO EN PANTALLA]
"n8n: Maximum power. Minimum cost. Requires technical comfort."

[BROLL]
Show n8n community forum. Show n8n docs page. Signals active support ecosystem.

---

## SECTION 6 — MAKE IN DEPTH (9:00–12:30)

[VOZ]
Now let's build the same workflow in Make — Make dot com, formerly known as Integromat.

Make's free plan gives you a thousand operations per month — enough to test and learn.
Their first paid tier is nine dollars a month: ten thousand operations, more frequent scenario runs.
For most freelancers doing client work, that's more than enough.

[PANTALLA]
Show Make dashboard. Click "Create a new scenario."

[VOZ]
The Make canvas has a different feel from n8n. It's more polished out of the box.
The modules are circular, the connections are smooth,
and the whole interface just feels designed to be used by humans.

Let me add the first module — Webhooks — to receive the form data.

[PANTALLA]
Search for and add the Webhooks module in Make. Configure it. Copy the webhook URL.

[VOZ]
Now Google Sheets. Watch how Make handles field mapping.
Instead of writing expressions, I just click the field from the previous step.
Name — click. Email — click. Company — click.
No curly braces. No syntax to remember. Just select.

[PANTALLA]
Add Google Sheets module. Show the point-and-click data mapping from the Webhooks step.

[VOZ]
This is where Make really shines for non-developers.
The data is visual. I can see exactly what's flowing through each connection.
There's nothing opaque about it.

Now Slack.

[PANTALLA]
Add Slack module. Compose the notification message using Make's data mapping. Point and click fields.

[VOZ]
And Gmail.

[PANTALLA]
Add Gmail module. Compose the welcome email with the lead's name and email pulled from Webhooks.

[VOZ]
Let's run it.

[PANTALLA]
Click "Run once" in Make. Watch all modules light up green in sequence.

[VOZ]
Done. All green. That took me about eight minutes.
A beginner who's never automated before could probably do this in fifteen to twenty minutes.
The interface genuinely guides you.

Here's my honest take on Make:
It's the sweet spot for freelancers.
It's not as cheap as self-hosted n8n — but it's nowhere near Zapier's pricing.
And it handles ninety percent of real business automation scenarios without hitting a wall.

I use Make for most of my client work. If you want to try it,
my affiliate link is in the description — costs you nothing extra and helps support the channel.

[TEXTO EN PANTALLA]
"Make: The freelancer sweet spot. Try it → [LINK_AFILIADO_MAKE]"

[BROLL]
Show Make's template gallery. Show the scenario library with pre-built flows.

---

## SECTION 7 — MID-VIDEO CTA (12:30–13:00)

[VOZ]
Real quick — if this video is helping you think through your automation stack,
hit like and subscribe.
I publish automation and AI tools content every week — no sponsored fluff, just real testing.

And stay until the end — I'm going to show you something I built specifically for Make users
that'll save you hours of setup time.

[VISUAL]
Subscribe animation overlay. Brief pause.

[TEXTO EN PANTALLA]
"Like + Subscribe → Automation content every week"

---

## SECTION 8 — ZAPIER IN DEPTH (13:00–16:00)

[VOZ]
Alright. Zapier. The one everyone's heard of.

Zapier launched in 2011. It has over six thousand app integrations —
more than any other automation platform on the market.
And it is genuinely the easiest automation tool to use. Period. No contest.

But it's also the most expensive once you start doing real work.
Their free plan: five Zaps, one hundred tasks per month.
First paid plan: twenty dollars a month — and that only gives you 750 tasks.
Compare that to Make's ten thousand operations for nine dollars.
The math doesn't work out for power users.

[PANTALLA]
Show Zapier dashboard. Click "Create Zap."

[VOZ]
Let me build the workflow. Watch how Zapier walks you through every step.

[PANTALLA]
Add Webhooks by Zapier as trigger. Show the step-by-step setup wizard. Copy the webhook URL.

[VOZ]
Zapier's setup process is the most hand-held of the three.
At every step it validates your connection, shows you test data,
and tells you if something's wrong before you publish.
This is genuinely excellent if you've never built an automation before.

[PANTALLA]
Add Google Sheets action. Show Zapier's guided field mapping with live dropdown of trigger fields.

[VOZ]
See how the field mapping works — you select your data from a dropdown,
and Zapier shows you the actual values from your test record.
A beginner immediately understands what's happening. There's no ambiguity.

[PANTALLA]
Add Slack action. Add Gmail action. Show wizard interface for each.

[VOZ]
Let's test.

[PANTALLA]
Run the Zap test. Show all steps passing with green checkmarks.

[VOZ]
Works perfectly. That took me about six minutes.
Zapier is the fastest to set up for simple workflows.

So why don't I recommend it for freelancers and power users?

Because the pricing breaks down fast.
A single automation running fifty times a day hits Zapier's basic plan limit in two weeks.
With Make, the same usage runs comfortably for months.

And if you want to add conditional logic, multiple branches, or complex data transformations —
Zapier either can't do it, or requires their highest-tier plan.

That said — here's where Zapier is the right answer:
If you're building automations for a large corporate client that has a compliance department,
an IT team that won't touch open-source tools, and zero tolerance for technical risk —
Zapier's support, uptime SLAs, and app marketplace are unmatched.
The premium cost buys you something real in those environments.

[TEXTO EN PANTALLA]
"Zapier: Best for corporate teams. Expensive for solo operators."

[BROLL]
Show Zapier's 6000+ integrations page. Show their enterprise features.

---

## SECTION 9 — COMPARISON TABLE + FINAL RECOMMENDATIONS (16:00–18:00)

[VOZ]
Let's bring it all together.

[PANTALLA]
Show the full comparison table. Highlight each row as it's discussed.

[VOZ]
On price: n8n wins if you can self-host. Make wins on cloud value. Zapier is the most expensive.

On ease of use: Zapier is the easiest — full stop. Make is close behind. n8n has a real learning curve.

On power: n8n is the most capable — you can write JavaScript inside your flows.
Make handles complex business logic beautifully. Zapier is the most limited.

Now — here are my profile-based recommendations.

Profile one: You're a developer, technical freelancer, or someone comfortable with APIs and command line.
Use n8n. Self-host it on a cheap VPS. Run unlimited workflows at essentially zero cost.
The setup investment is worth it.

Profile two: You're a freelancer or small agency building automations for clients.
Use Make. It's the platform I personally rely on for most client work.
The balance of power, price, and usability is the best in the market right now.
Link in the description.

Profile three: You're a non-technical founder, or part of a corporate team
where reliability and app coverage matter more than cost.
Use Zapier. The extra spend is justified by the reduced operational risk.

[TEXTO EN PANTALLA]
"Developer → n8n | Freelancer → Make | Corporate / Non-tech → Zapier"

---

## SECTION 10 — AFFILIATE + PRODUCT CTA (18:00–19:00)

[VOZ]
Two things before you leave.

One — if you want to try Make, my affiliate link is in the description.
It costs you nothing extra and helps me keep this channel going.
Same for Zapier — link is there too if that's your direction.

[TEXTO EN PANTALLA]
"Try Make → [LINK_AFILIADO_MAKE]"
"Try Zapier → [LINK_AFILIADO_ZAPIER]"

[VOZ]
Two — I built a pack of ten production-ready Make flows designed for freelancers.
These are automations I actually use in real client projects.
We're talking: automated lead capture and CRM entry, client onboarding sequences,
invoice reminders, social media content queuing, and more.

All ten are pre-built, ready to import into Make with one click,
and come with full setup instructions.

Forty-seven dollars. One-time payment. No subscription.
Link is in the description.

[PANTALLA]
Show a mockup or screenshot of the Make Flows Pack — list of 10 template names.

[TEXTO EN PANTALLA]
"10 Ready-to-Use Make Flows — $47 one-time → [LINK_PRODUCTO_TEMPLATES]"

---

## SECTION 11 — SUBSCRIBE + OUTRO (19:00–19:45)

[VOZ]
If this comparison saved you from making the wrong choice — subscribe.
I do deep-dive automation content every single week.
Real testing, real workflows, no fluff.

Next week — Video number nine — I'm showing you how to build a complete client onboarding system using Make.
From the first contact form to the signed contract to the automated welcome sequence.
Fully automated. Step by step.

That video is going to save you hours every single week.
Subscribe so you're there when it drops.

I'll see you in the next one.

[VISUAL]
End screen: subscribe button, Video #09 thumbnail preview card.
Channel logo in corner.

[TEXTO EN PANTALLA]
"Next: Complete Client Onboarding System in Make → Video #09"

[BROLL]
Short preview clip: Make scenario from upcoming Video #09 (teaser, no full reveal).

---
*End of Script — Video #08 | Automate Your Business*
