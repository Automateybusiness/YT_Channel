# Video #08 — Voice Script (English)
# Clean text for ElevenLabs — Adam or Josh | Turbo v2.5 | Speed 0.95x
# Phonetics: n8n = "N-eight-N" | Zapier = "Zay-pier" | Make.com = "Make dot com"
# No stage directions. No markdown. Paragraphs separated by blank lines.

---

I've spent two years — and way too much money — testing N-eight-N, Make dot com, and Zay-pier across real client projects. And I'm tired of the comparison videos that just regurgitate marketing copy.

So today I'm giving you the honest version. The one where I tell you which platform I actually use for which type of work. The one where I say out loud that Zay-pier is overpriced for what it gives you — but also that there are real situations where it's the only right answer.

By the end of this video, you'll know exactly which tool fits your situation. Not some generic answer. Your answer.

Before we get into the tools, let me explain why most comparison videos get this wrong.

They compare features as if every user has the same needs. They don't. A solo freelancer building client automations has completely different priorities than a startup with a five-person ops team. And a developer who can self-host has nothing in common with a non-technical founder who just wants stuff to work without touching a terminal.

So here's how we're doing this. I'll evaluate each platform on four criteria: price, ease of use, raw power, and who it's actually built for. Then I'll demo the exact same automation on all three — so you see the real difference in workflow experience. And finally, I'll give you a clear recommendation based on your profile.

Let me lay out the framework.

On price: N-eight-N is free if you self-host — you pay zero. Their cloud version starts at around nine dollars a month. Make dot com starts at nine dollars a month and gives you ten thousand operations. Zay-pier starts at twenty dollars and gets expensive fast once you scale.

On ease of use: Zay-pier wins for pure simplicity — it's built for people who have never touched automation before. Make dot com has a bit more of a learning curve, but it's still very visual and intuitive. N-eight-N has the steepest learning curve of the three — but if you're comfortable with APIs and logic, it pays off massively.

On raw power: N-eight-N is the most powerful. It's open source, you can run custom JavaScript inside your workflows, connect to literally any API, and build complex branching logic. Make dot com is genuinely powerful for most real business use cases. Zay-pier is the most limited in what you can actually build.

Best for: N-eight-N is for developers and technical power users. Make dot com is for freelancers and small agencies. Zay-pier is for non-technical teams that need reliability above everything else.

Here's the automation I'm going to build on all three platforms. It's a real workflow I use with clients.

Step one: a new lead fills out a form. Step two: that lead gets added to a Google Sheet. Step three: a Slack message goes out to notify the team. Step four: a personalized welcome email is sent via Gmail.

Four steps. Same logic. Three platforms. Let's go.

Let's start with N-eight-N.

N-eight-N is open source. You can download it, run it on your own server, and pay nothing. Or use their cloud version for around nine dollars a month. For serious power users, self-hosting on a five-dollar Hetzner VPS is a real option — you get unlimited workflows, unlimited runs, zero per-task costs.

This is the N-eight-N canvas. Node-based editor — each block is a node, connected by arrows. I'm going to add a Webhook trigger first. This receives data from the form.

Now a Google Sheets node to write the lead into our spreadsheet. Notice I'm mapping the fields manually — name, email, company. This is more work than the other two platforms. But you have total control over exactly what goes where.

Next, Slack. Here's where N-eight-N shows its power. I'm using expressions — double curly braces — to build a dynamic message. I can write "New lead from" — and then pull the name field directly from the webhook data. This expression engine is incredibly flexible once you learn it.

And now Gmail for the personalized welcome email. Same approach — referencing the lead's name and email from the earlier node.

Let's test it. All four nodes turned green. Everything worked.

That took me about twelve minutes, and I know N-eight-N well. For a beginner, expect thirty to forty-five minutes, mostly figuring out expressions and OAuth connections. The documentation is solid, but the tool does assume some technical comfort.

The payoff? This workflow costs me nothing to run. Zero per-task fees. If I want to add a fifth step, a tenth step, a hundred runs per day — the cost stays exactly the same. That's the N-eight-N advantage.

Now let's build the same workflow in Make dot com — formerly known as Integromat.

Make dot com's free plan gives you a thousand operations per month — enough to test and learn. Their first paid tier is nine dollars a month: ten thousand operations, more frequent scenario runs. For most freelancers doing client work, that's more than enough.

The Make dot com canvas has a different feel from N-eight-N. It's more polished out of the box. The modules are circular, the connections are smooth, and the whole interface just feels designed to be used by humans.

I'm adding the first module — Webhooks — to receive the form data. Now Google Sheets. Watch how Make dot com handles field mapping. Instead of writing expressions, I just click the field from the previous step. Name — click. Email — click. Company — click. No curly braces. No syntax to remember. Just select.

This is where Make dot com really shines for non-developers. The data is visual. I can see exactly what's flowing through each connection.

Adding Slack now. And Gmail. And let's run it.

Done. All green. That took about eight minutes. A beginner who's never automated before could probably do this in fifteen to twenty minutes. The interface genuinely guides you.

Here's my honest take on Make dot com: it's the sweet spot for freelancers. It's not as cheap as self-hosted N-eight-N — but it's nowhere near Zay-pier's pricing. And it handles ninety percent of real business automation scenarios without hitting a wall. I use Make dot com for most of my client work. My affiliate link is in the description if you want to try it.

If this video is helping you think through your automation stack, hit like and subscribe. I publish automation and AI tools content every week — no sponsored fluff, just real testing. Stay until the end — I'm going to show you something built specifically for Make dot com users that'll save you hours of setup time.

Alright. Zay-pier. The one everyone's heard of.

Zay-pier launched in 2011. It has over six thousand app integrations — more than any other automation platform on the market. And it is genuinely the easiest automation tool to use. Period. No contest.

But it's also the most expensive once you start doing real work. Their free plan: five Zaps, one hundred tasks per month. First paid plan: twenty dollars a month — and that only gives you 750 tasks. Compare that to Make dot com's ten thousand operations for nine dollars. The math doesn't work out for power users.

I'm adding a Webhook trigger in Zay-pier. Watch how it walks you through every step. At every point it validates your connection, shows you test data, and tells you if something's wrong before you publish. This is genuinely excellent if you've never built an automation before.

The field mapping in Zay-pier is clean — you select your data from a dropdown, and it shows you the actual values from your test record. A beginner immediately understands what's happening. There's no ambiguity.

Adding Slack and Gmail now. Let's test.

Works perfectly. That took about six minutes. Zay-pier is the fastest to set up for simple workflows.

So why don't I recommend it for freelancers and power users? Because the pricing breaks down fast. A single automation running fifty times a day hits Zay-pier's basic plan limit in two weeks. With Make dot com, the same usage runs comfortably for months.

That said — here's where Zay-pier is the right answer. If you're building automations for a large corporate client with a compliance department, an IT team that won't touch open-source tools, and zero tolerance for technical risk — Zay-pier's support, uptime guarantees, and app marketplace are unmatched. The premium cost buys you something real in those environments.

Let's bring it all together.

On price: N-eight-N wins if you can self-host. Make dot com wins on cloud value. Zay-pier is the most expensive.

On ease of use: Zay-pier is the easiest — full stop. Make dot com is close behind. N-eight-N has a real learning curve.

On power: N-eight-N is the most capable — you can write JavaScript inside your flows. Make dot com handles complex business logic beautifully. Zay-pier is the most limited.

Now — my profile-based recommendations.

Profile one: you're a developer, technical freelancer, or someone comfortable with APIs and command line. Use N-eight-N. Self-host it on a cheap VPS. Run unlimited workflows at essentially zero cost. The setup investment is worth it.

Profile two: you're a freelancer or small agency building automations for clients. Use Make dot com. It's the platform I personally rely on for most client work. The balance of power, price, and usability is the best in the market right now. Link in the description.

Profile three: you're a non-technical founder, or part of a corporate team where reliability and app coverage matter more than cost. Use Zay-pier. The extra spend is justified by the reduced operational risk.

Two things before you leave.

One — if you want to try Make dot com, my affiliate link is in the description. It costs you nothing extra and helps me keep this channel going. Same for Zay-pier — link is there too if that's your direction.

Two — I built a pack of ten production-ready Make dot com flows designed for freelancers. These are automations I actually use in real client projects. Automated lead capture and CRM entry, client onboarding sequences, invoice reminders, social media content queuing, and more.

All ten are pre-built, ready to import into Make dot com with one click, and come with full setup instructions. Forty-seven dollars. One-time payment. No subscription. Link is in the description.

If this comparison saved you from making the wrong choice — subscribe. I do deep-dive automation content every single week. Real testing, real workflows, no fluff.

Next week — Video number nine — I'm showing you how to build a complete client onboarding system using Make dot com. From the first contact form to the signed contract to the automated welcome sequence. Fully automated. Step by step.

That video is going to save you hours every single week. Subscribe so you're there when it drops. I'll see you in the next one.
