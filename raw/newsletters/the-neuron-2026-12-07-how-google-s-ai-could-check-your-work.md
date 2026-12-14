---
source: gmail
newsletter: "the-neuron"
message_id: "1a2501d66c67c9fa"
thread_id: "1a2501d66c67c9fa"
subject: "😺 How Google's AI could check your work"
from: "The Neuron <theneuron@newsletter.theneurondaily.com>"
date: "Mon, 07 Dec 2026 10:47:09 +0000 (UTC)"
ingested: 2026-12-14
sha256: be2d302babe4b1f3101e90eaf947bf7969e049d319228476fc8972d37fd69bb4
---
View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/6f067ca7-b632-473b-badc-89688a756e37/DeepMind_s_Mathcode_Revolution.png?t=1796626537)
Caption: 

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/7849285e-9aac-4bce-b850-1e423550fbf6/In_partnership_of_sonar.png?t=1796397171)
Follow image link: (https://www.sonarsource.com/sem/the-state-of-code/developer-survey-report/?utm_source=tech-advice&utm_medium=email&utm_campaign=state-of-code-27&utm_content=the-attack-surface&utm_term=dzone-the-attack-surface)
Caption: 

Welcome, humans.

So apparently the NSA would like to read the AI labs' homework before anyone else does. [Reuters reported](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) that the agency is weighing new rules for AI-powered cryptography work. That could mean security clearances for the people doing it and first access to any significant code-breaking findings, according to two people familiar with the matter. _Group project energy, except the teacher is the NSA and gets to read your paper first._

Quick refresher on why a spy agency cares. Encryption is the math that scrambles your bank login and your texts so only the right person can unscramble them, and breaking it means finding a shortcut through that math. AI models keep getting better at exactly that kind of puzzle. The catch: none of this is official. Reuters couldn't say how the restrictions would work or who they would cover, and nobody has confirmed the earlier reports that the agency asked labs to pause this research.

For what it's worth, the NSA and its partner agencies [said](https://letsdatascience.com/news/nsa-reportedly-asks-openai-and-anthropic-to-pause-cryptograp-b09e1fe0) the AI findings so far don't pose an immediate, widespread threat, and urged a faster move to quantum-resistant encryption (locks built to hold up against future computers). _No panic needed. Maybe just a good week to install your phone updates._

**Here’s what happened in AI today:**

* 😺 DeepMind turned 28,000 math papers into checkable code

* 📰 Hugging Face CEO defended Nvidia's $12.93B deal

* 📰 Study found AI writing in state supreme court opinions

* 🍪 Nibbu puts Claude Code approvals in your Mac's notch

* 🎓 Show AI examples to get the style you want

…and a [**whole lot more that you can read about here.**](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-7-2026/)

Advertise to 700K readers of The Neuron here! (https://www.theneuron.ai/get-media-kit/)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/8fcaf1c4-3238-439a-bc66-57f7c4a27e05/image.png?t=1777310197)
Caption: 

# 😺 DeepMind Had AI Turn 28,000 Math Papers Into Code a Computer Can Check

Google DeepMind quietly put something on GitHub last week with no launch post, and X found it on Saturday. It's called [Formal Papers](https://github.com/google-deepmind/formal-papers): AI-written versions of 27,939 published math and computer science papers, rewritten in a programming language called Lean so a computer can check every step of the reasoning.

Here's why that's a big deal. A math proof is a chain of steps, and normally a few human referees read it and decide whether they believe it. Lean works like a robot with zero common sense. You spell out every definition and step so precisely that it can follow along without guessing, and if it reaches the end, the logic holds. _Basically spellcheck for arguments._

DeepMind pointed its Gemini 4 model at the papers (27,286 entries name it, per [i10X's count](https://i10x.ai/news/deepmind-formal-papers-lean-4-gemini-4-27939-papers-refuted-results)) and had it rewrite each one as Lean code. No file contains a "sorry," which is Lean's version of "trust me, this step works."

Here's what's in the repos:

* 27,939 papers across 42 repositories sorted by publication period, all Apache 2.0 open source.

* 1,109 papers (4.0%) carry a "Refuted Key Results" section: 2.1% of math papers and 5.9% of computer science papers.

* 94% of the papers date from 2020 or later, and 19 of the 42 period repos hold only a README and a license.

That 1,109 number is what went viral, with [LuminaBench's](https://x.com/LuminaBench/status/2129244341763785093) post pitching it as AI catching flawed proofs. Here's where I'd slow down. A "refutation" means Lean proved that the _Lean version_ of a claim is false. Say a paper claims something holds for every positive number, and the AI's version forgets the word "positive." Lean tries zero, watches the claim fail, and "refutes" something the author never wrote. **Lean can verify the logic, but it can't verify that the translation matched the paper.**

DeepMind's README says as much: the flags often reflect omitted conventions, hidden assumptions, or translation mistakes, not errors in the source papers. And 219 of 920 flagged papers with comparable version data (about 24%) already had a newer arXiv version than the one DeepMind formalized. The fair reading of the 1,109 is leads, not findings. _Also, the "every era of math" claim on X is a stretch when the oldest paper in there is from 2004._

**Why this matters:** Every paper in this pile is a brick somebody else builds on. Optimization and control is the biggest math category here (2,327 papers, per i10X), and that's the math under logistics, trading models, and how AI models get trained. A cracked brick can sit unnoticed for years, because finding it meant a busy human reading the right paper closely.

If your job involves checking other people's work, picture an auditor who used to sample invoices and now runs every transaction through automated controls, then chases a short exceptions list. Formal Papers is that, for math: 27,939 papers read, 1,109 on the list. _And like in an audit, a flag isn't a finding until someone looks._ It's also a template for trusting AI output you can't read line by line. A strict checker handles the logic, and a human confirms the AI understood the assignment. Expect that split anywhere AI drafts something you're accountable for.

The number to watch isn't 1,109. It's the share of flags that authors confirm versus the share where they reply "your AI misread my definition." The second tells us how often the translation step breaks.

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/cb85188d-9e8c-4d8f-9a61-4106067d3400/image.png?t=1774505086)
Caption: 

**FROM OUR PARTNERS**

# **AI sped up coding. Can your code reviews keep up?**

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/b14742d2-6b59-4e2c-a8c3-d6aa44885fd6/tech-advice-soc-27.png?t=1796397173)
Follow image link: (https://www.sonarsource.com/sem/the-state-of-code/developer-survey-report/?utm_source=tech-advice&utm_medium=email&utm_campaign=state-of-code-27&utm_content=the-attack-surface&utm_term=dzone-the-attack-surface)
Caption: 

Your coding agent has another change ready. Your team is still reviewing the last one. That gap shows up in Sonar’s 2027 State of Code Developer Survey: 76% of the more than 1,000 developers and engineering managers surveyed said they generate AI-assisted code faster than they can verify it.

The report breaks down how review workloads have shifted and how teams are changing what they check before code ships.

Read the report (https://www.sonarsource.com/sem/the-state-of-code/developer-survey-report/?utm_source=tech-advice&utm_medium=email&utm_campaign=state-of-code-27&utm_content=the-attack-surface&utm_term=dzone-the-attack-surface)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/e3fc4846-242b-4300-a968-fefe66ec4628/image.png?t=1774646505)
Caption: 

# 🎓 AI Skill of the Day: Show the AI What a Good Answer Looks Like

Ever asked an AI to "make this clearer" and gotten something shorter, or friendlier, or weirdly formal? "Clearer" can mean five different things, and the model picked one.

Anthropic's [prompting guide](https://www-cdn.anthropic.com/62df988c101af71291b06843b63d39bbd600bed8.pdf) has a simple fix. Its "before" version just asks the model to rewrite a technical sentence in plain language (the test sentence is about encryption protocols, _because apparently everyone is thinking about locks today_). Its "after" version first shows two sample conversions from jargon to plain English, then asks for the same treatment on the real sentence. The examples reveal the pattern you want, like how simple, how long, and what tone, in a way a description can't.

So next time, hand the AI your favorite finished work as the style guide. Try this with a real email or summary:

```
Use the examples below to learn the level of detail and tone I want. Rewrite the new text for [audience]. Preserve all facts and flag anything unclear instead of filling in gaps.

Example input: [paste original]
Example output: [paste your preferred version]
New text: [paste text]
```
Then check the result against the original before you send it, especially anywhere your example simplified things. The AI will copy that habit, and it may smooth over a detail that mattered.

**Have a specific skill you want to learn?** [Request it here.](https://docs.google.com/forms/d/e/1FAIpQLSd_-hSXtB9ytR1HQrU85IJnJw233bNKptiGB5BZh9maPse1Eg/viewform)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/8fcaf1c4-3238-439a-bc66-57f7c4a27e05/image.png?t=1777315698)
Caption: 

**FROM OUR PARTNERS**

# **Alexa+ Delivers What Other AI Channels Still Promise**

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/7f0d4815-d939-4cb7-ae46-19208be6dd96/Alexa%2B_1900x1080.png?t=1793725728)
Follow image link: (https://fandf.co/3WnI0FJ)
Caption: 

Most AI services require customers to come to them. Alexa+ inverts that model, anticipating need and connecting services to customers at the moment they're ready to act. Relevant, personalized experiences from day one, with built-in payments to complete tasks in conversation. The partners building now are defining what AI-native distribution looks like.

See What's Possible with Alexa+ (https://fandf.co/3WnI0FJ)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/3e18b5e5-17be-4d32-84f0-d3be471494d2/image.png?t=1772983496)
Caption: 

# 📰 Around the Horn

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/782ceef9-4688-49f6-84d1-19342c20dea4/image.png?t=1796633019)
Follow image link: (https://x.com/LuminaBench/status/2129540628623118426)
Caption: That's Lumina's own tally, so keep a salt shaker nearby. But if even half of those 88 hold up, math had a busy year.

* Microsoft CEO [Satya Nadella](https://x.com/satyanadella/status/2129601701812592963) argued that smarter models only pay off when matched to real business outcomes at sustainable cost, calling the alternative "a railroad to nowhere."

* Hugging Face CEO Clem Delangue [told Face the Nation](https://x.com/FaceTheNation/status/2129622815192105429) he still trusts Nvidia with his company and called the scrutiny of its pending $12.93B acquisition a "smear campaign."

* [Taiwan's economy ministry](https://www.investing.com/news/stock-market-news/taiwan-working-with-us-to-investigate-transshipment-of-ai-servers-to-china-5069794) said it is working with US authorities investigating possible illegal shipments of advanced AI servers to China through third countries, Reuters reported.

* A [new study](https://matsprogram.org/research/the-invisible-clerk-are-ai-tools-quietly-shaping-court-opinions) estimated that 3.22% of 2026 state supreme court opinions show signs of AI-assisted writing, the highest of any court level studied.

* [Pangram](https://techcrunch.com/2026/12/06/pangram-ceo-says-we-should-not-pretend-its-ai-detector-is-infallible/) CEO Max Spero said its AI-text detector isn't infallible, naming text that mixes human and AI writing as its weakest spot.

* Vibe-coding startup [Anything](https://techcrunch.com/2026/12/06/vibe-coding-startup-anything-shuts-down-its-ai-app-builder-a-year-after-reaching-100m-valuation/) said it is shutting down its AI app builder, with the editor going dark December 11 and hosted apps going offline January 4.

Want absolutely EVERYTHING that happened in AI this week? [**Click here!**](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-7-2026/)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/e3fc4846-242b-4300-a968-fefe66ec4628/image.png?t=1777315670)
Caption: 

# 🍪 Treats to Try

_*Asterisk = from our partners (only the first one!). _[_Advertise to 700K+ readers here_](https://info.technologyadvice.com/advertise-with-the-neuron)_!_

1. *Analyze seven voice AI infrastructure capabilities, from latency and call transfers to data controls, observability, integrations, and cost. [Read more](https://dzone.com/articles/voice-ai-infrastructure-buyers-guide)

2. [Nibbu](https://nibbu.online/?utm_source=theneuron) shows your Claude Code and Codex permission requests in your Mac's notch, so you can approve or deny a command without switching back to the terminal (needs macOS 26 or later).

3. [Human Required](https://www.producthunt.com/products/human-required?utm_source=theneuron) blocks the sites and Mac apps you pick when a Claude Code or Codex session needs your input, with a one-click jump back to answer (needs macOS 15 or later).

4. [PandaProbe](https://www.pandaprobe.com/?utm_source=theneuron) records every run of your AI agent, scores whether it worked, and turns failures into fixes it tests against your own checks (free plan, then $299/mo).

5. [Opsh](https://opsh.dev/?utm_source=theneuron) turns a task you describe into a plan you review, then runs it over SSH on the Linux servers you choose (open-source).

6. [Toat](https://toat.bot/?utm_source=theneuron) runs your app chores on its own cloud phone, like comparing deals, reordering regulars, or booking a table. Its makers say it asks before spending money (free on iOS and web, US and India only for now).

7. [Notion Notetaker](https://www.notion.com/releases/2026-12-01?utm_source=theneuron) transcribes your meetings in Zoom, Google Meet, or Teams, writes up the summary and action items, and files them next to the related tasks and projects in Notion.

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/8fcaf1c4-3238-439a-bc66-57f7c4a27e05/image.png?t=1777315698)
Caption: 

# 😹 Monday Meme

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/48cbed81-d9dd-45a6-a619-3360164bcfb0/image.png?t=1796633188)
Follow image link: (https://xkcd.com/1838/)
Caption: Just keep…stirring? 🐟️ 

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/3e18b5e5-17be-4d32-84f0-d3be471494d2/image.png?t=1772983496)
Caption: 

# New from The Neuron: AI Explained

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/0820d5ae-9854-4066-8517-059e00d7ea16/ChatGPT_Image_Aug_7__2026__05_43_59_PM.png?t=1786149887)
Caption: 

New episodes air **every week** on Wednesdays: [Spotify](https://open.spotify.com/show/4gF6uNmkzEYq2E0sHeuMuU) | [Apple Podcasts](https://podcasts.apple.com/us/podcast/the-neuron-ai-explained/id1742267001) | [YouTube](https://www.youtube.com/@theneuronai)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/e3fc4846-242b-4300-a968-fefe66ec4628/image.png?t=1774646505)
Caption: 

# A Cat’s Commentary

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/1dd5cf87-d461-45c4-b388-8cf0e00652f7/12_7_Cat_s_Commentary.png?t=1796633280)
Caption: 

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/cb85188d-9e8c-4d8f-9a61-4106067d3400/image.png?t=1777315630)
Caption: 

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/a91e1dde-2674-4f02-9770-8dc0e804d697/image.png?t=1764643057)
Caption: 

That’s all for now. If you want to get featured above, fill out the poll below and tell us how we did today!




**Btw: **We just launched a robotics newsletter! [Sign up for it here](https://roboticsinsider.beehiiv.com/).

**P.S. **Want The Neuron just once a week? Use Email preferences in the footer.


———

You are reading a plain text version of this post. For the best experience, copy and paste this link in your browser to view the post online:
https://www.theneurondaily.com/p/deepmind-turned-28-000-papers-into-code
