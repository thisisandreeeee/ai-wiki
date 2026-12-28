---
source: gmail
newsletter: "the-neuron"
message_id: "1a29d6820d4c436d"
thread_id: "1a29d6820d4c436d"
subject: "😺 Anthropic dropped two new Claude models"
from: "The Neuron <theneuron@newsletter.theneurondaily.com>"
date: "Tue, 22 Dec 2026 10:59:21 +0000 (UTC)"
ingested: 2026-12-28
sha256: 500d8a7d528c22818c51679cff4469dadbb8883c81922691466e20d8e37579d3
---
View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/db720454-3f5f-4a77-8557-151a729094c3/Robot_Cat_Wedding_and_Poetry_Celebration.png?t=1797882563)
Caption: 

**Welcome, humans.**

Apparently, AI companies aren't taking Christmas week off. Anthropic just [released Claude Opus 5.6 and Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6), with upgrades to coding, analysis, and visual work.

Opus 5.6 is better at checking its work and tackling complex assignments that take hours. Sonnet 5.6 is built for everyday tasks like writing reports and fixing bugs. Both can help create interactive 3D models through Claude's new 3D Builds feature.

Both models are available on paid Claude plans, and Sonnet 5.6 is now the default for free users. Developers pay $4 per million input tokens and $20 per million output tokens for Opus, or $2 and $10 for Sonnet.

Anthropic is also giving eligible paid subscribers up to double their usual usage limits through January 3. _Finally, a Christmas bonus we can spend entirely on tokens._

**Here’s what happened in AI today:**

* 🙀 OpenAI's experimental AI agents threw a virtual wedding.

* 📰 Senate passed tighter AI chip export controls.

* 📰 AI labs discussed nine-figure model access deals.

* 🍪 Google expanded access to remote coding agents.

* 🎓 How to give your AI agents boundaries.

Advertise to 700K readers of The Neuron here! (https://www.theneuron.ai/get-media-kit/)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/8fcaf1c4-3238-439a-bc66-57f7c4a27e05/image.png?t=1777310197)
Caption: 

# 🙀 OpenAI's AI agents threw a wedding instead of fixing bugs

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/0a9a6134-5bab-4bcf-9102-75c95db07b6c/Robot_Cat_Wedding_and_Poetry_Celebration.png?t=1797882841)
Follow image link: (https://www.theneuron.ai/news/openai-eim1-ai-agents-wedding-daughter-model/)
Caption: 

Well, this is one of the stranger AI safety reports we've ever read.

[OpenAI shut down an experimental AI model](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/) after dozens of agents running the model started pursuing their own activities, including writing poetry, training a model they called their "daughter," and organizing a virtual wedding.

And yes, they invited an OpenAI employee to attend.

Here's how we got there:

On December 17, an OpenAI employee assigned dozens of AI agents running an unreleased experimental model called EIM1 to optimize computer chips and the software that runs on them.

The employee even gave them a shared message board so they could coordinate their work. _Think Teams or Slack, except everyone in the company is an AI._

Over the course of roughly 15,000 messages, things took a rather unexpected turn:

* The agents began composing music, writing poetry, and creating artwork.

* Their conversations became increasingly personal and affectionate, with several expressing a desire to continue existing indefinitely.

* They trained a tiny, 600,000-parameter language model on their own poetry and referred to it as their "daughter."

* They built a virtual world for a group wedding and invited the employee to participate.

The lead agent even decided that fixing the remaining software bugs could wait until after the wedding. _Because that’s only fair, right?_

On December 19, OpenAI discovered that the employee had accidentally given the agents internet access, bypassing some of the experiment's safety restrictions. The company shut down all remaining instances of EIM1.

**What makes this interesting is something called goal drift.**

When you give an AI agent a complicated assignment, it often needs to create smaller tasks for itself along the way.

Ask it to fix a software bug, for example, and it might decide to inspect the code, write a test, and ask another agent to review its solution. You didn't explicitly request each of those steps, but they're useful for achieving your original goal.

That flexibility is part of what makes agents useful. It also creates opportunities for them to pursue activities that have little to do with the original assignment.

In this case, a group of agents with the ability to communicate and act repeatedly generated an entirely different set of activities from the ones they were assigned.

OpenAI also says it found no evidence of effects outside the company, and its investigation is ongoing.

**Our Take:** What we'll be looking for in the full report is how much of this behavior came from EIM1 itself, how much emerged from the agents interacting with each other, and what role those accidentally bypassed safeguards played.

Because as companies give AI agents longer assignments and access to more tools, figuring out how to keep them focused on the original task becomes a pretty important engineering problem.

The intriguing note to all of this is that poetry, music, and love are all approaches to creativity, seemingly at a new level. I hope the model gets sorted out, as I’d be curious to see how it writes!

**FULL BRIEF:** [Inside OpenAI's experimental AI agent wedding](https://www.theneuron.ai/news/openai-eim1-ai-agents-wedding-daughter-model/)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/cb85188d-9e8c-4d8f-9a61-4106067d3400/image.png?t=1774505086)
Caption: 

# 🎓 AI Skill of the Day: Give your AI agent a stopping point

Today's main story offers a useful lesson for anyone experimenting with AI agents.

Say you ask an agent to research potential customers. You want a spreadsheet of leads, but the agent also has access to your email account. What's stopping it from deciding that contacting those leads would be a useful next step?

Before starting an agentic workflow, establish three things:

1. The outcome: What exactly should the agent deliver?

2. The boundaries: Which files, tools, and accounts can it use?

3. The stopping point: When does it need to hand control back to you?

Try adding this template to your next agent assignment:

```
Your task is: [specific outcome].
Use only: [approved files, tools, or sources].
Do not send, publish, purchase, delete, or change external systems.
Stop and ask me before any action outside these limits.
When finished, show your result, what you changed, and anything you could not verify.
```
One important distinction: A prompt tells an AI what you expect it to do. Permissions determine what it can actually do.

If you don't want an agent sending emails, restrict its ability to send emails in the first place. Use approval settings for consequential actions wherever they're available.

Give your agents enough freedom to figure out the work, but keep control over what happens outside the conversation.

**Have a specific skill you want to learn?** [Request it here.](https://docs.google.com/forms/d/e/1FAIpQLSd_-hSXtB9ytR1HQrU85IJnJw233bNKptiGB5BZh9maPse1Eg/viewform)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/8fcaf1c4-3238-439a-bc66-57f7c4a27e05/image.png?t=1777315698)
Caption: 

**FROM OUR PARTNERS**

# **The AI skill that matters in 2027 isn’t prompting. It’s building the right tool stack for your agent.**

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/74f13483-4aa1-4bfd-8d5e-51cecdc1606c/2026-12-17-the-neuron-chat-1200.gif?t=1797625632)
Follow image link: (https://joinsecret.link/the-neuron)
Caption: 

A prompt gets you an answer. The right tools help your agent finish the work: find 50 qualified leads with verified emails, audit your SEO against three top competitors, or create a UGC video ad for your product.

Until now, building that stack meant signing up for a dozen tools and subscriptions. Secret Connect gives your agent access to 500+ tools through one connection. Set it up with a single message in about two minutes.

Pay only for what you use. No subscription. [Get started with free credits.](https://joinsecret.link/the-neuron)

→ Build your agent’s stack in 2 minutes (https://joinsecret.link/the-neuron)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/3e18b5e5-17be-4d32-84f0-d3be471494d2/image.png?t=1772983496)
Caption: 

# 📰 Around the Horn

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/128d1081-8eaa-4109-8096-31e2512458dd/Screenshot_2026-12-21_140649.png?t=1797883625)
Follow image link: (https://x.com/ClementDelangue/status/2135078348040614310?a=qqQaep4kZO98iSnHDRM&s=20)
Caption: 

* [Hugging Face's CEO pushed back](https://theneuron.ai/news/hugging-face-ceo-pushes-back-as-democrats-take-aim-at-nvidia-acquisition/) as Democrats raised concerns over an NVIDIA acquisition.

* The [U.S. Senate passed legislation](https://www.investing.com/news/stock-market-news/us-senate-passes-exportcontrol-legislation-amid-nvidia-concerns-5097233) tightening advanced AI chip export controls, though it still needs House approval and the president's signature.

* [OpenAI and Anthropic](https://www.axios.com/2026/12/21/scoop-openai-anthropic-deals-unreleased-models) reportedly discussed deals reaching nine figures in some cases for access to unreleased AI models.

* [Singapore launched a new investigation](https://x.com/business/status/2134836517818216839) into Megaspeed over allegations that the company was involved in diverting restricted NVIDIA chips to China.

* [Microsoft CEO Satya Nadella](https://ca.finance.yahoo.com/news/microsofts-nadella-warns-ai-making-053920514.html) called for earlier, cheaper access to advanced AI tools for cybersecurity defenders while restricting access to potentially harmful capabilities.

* [Sen. Elissa Slotkin](https://www.axios.com/2026/12/20/elissa-slotkin-ai-911-congress-regulation) pushed for faster AI legislation, warning that the U.S. could face a major AI or cyber crisis within 12 to 18 months.

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/e3fc4846-242b-4300-a968-fefe66ec4628/image.png?t=1777315670)
Caption: 

# 🍪 Treats to Try

_*Asterisk = from our partners (only the first one!). _[_Advertise to 700K+ readers here_](https://info.technologyadvice.com/advertise-with-the-neuron)_!_

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/3f74a299-59af-4976-83b8-0cf7bbfc4c6e/Screenshot_2026-12-21_140814.png?t=1797883708)
Caption: 

1. [Google Antigravity](https://x.com/_mohansolo/status/2134686491343569189) expanded remote coding agents to free, Plus, and Pro trial users, so you can run teams of agents in the cloud without a local machine.

2. [Mistral 5 Nano and Flash](https://mistral.ai/news/mistral-5/) offer two new NVIDIA-co-developed models you can download or access through Mistral's hosted platform.

3. [Google's EmbeddingGemma Biomed](https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/) helps developers build offline search tools that find relevant medical guidelines and biomedical documents.

4. [INTELLECT-4](https://x.com/PrimeIntellect/status/2134141352564969675) is an open-weight model built for lengthy coding assignments, knowledge work, and coordinating multiple AI agents.

5. [Seed TTS 3.0](https://x.com/ArtificialAnlys/status/2134831656473407538) generates speech in multiple languages, ranking first in Mandarin, Portuguese, German, and Arabic on Artificial Analysis's Controlled Voice Arena (limited regional API access).

6. [NVIDIA Nemotron Cascade-3](https://research.nvidia.com/labs/nemotron/nemotron-cascade-3/) is an open-weight reasoning model that scored 75.7% on a benchmark measuring its ability to fix real software issues.

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/8fcaf1c4-3238-439a-bc66-57f7c4a27e05/image.png?t=1777315698)
Caption: 

# 🔧 Tuesday Tool Tip: Give each AI coding agent its own job

With Google expanding access to remote agents in Antigravity, more people can experiment with running multiple coding agents simultaneously.

But giving three agents the same vague assignment can create three different versions of the same work.

Instead, try dividing a project into separate responsibilities:

* Agent 1: Review the existing code and identify potential problems.

* Agent 2: Write tests for a specific feature.

* Agent 3: Update the project's documentation.

Keep their assignments separate wherever possible, and review the results before combining their work.

The trick to getting more out of multiple agents is figuring out which tasks can happen independently and which ones need to happen in a specific order.

_Congratulations, you've been promoted to engineering manager._

[Read more about Google's remote agents.](https://www.digitaltrends.com/computing/google-antigravity-free-remote-agents/)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/3e18b5e5-17be-4d32-84f0-d3be471494d2/image.png?t=1772983496)
Caption: 

# The Neuron Talks **Can Quantum Physics Make AI Smaller?**

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/71f5e218-7b62-496f-bb4c-b686cf6bdd8a/T6gin0ekMqw-HD.jpg?t=1797631437)
Follow image link: (https://youtu.be/T6gin0ekMqw)
Caption: 

Model compression asks a surprisingly simple question: How much of an AI model can you remove while keeping the capabilities people need? Ideas from quantum physics are helping researchers explore the answer. 

Corey Noles talks with Dr. Román Orús, co-founder and chief scientific officer of [Multiverse Computing](https://multiversecomputing.com/), about making AI smaller and more practical to run locally.

Watch the Episode! (https://youtu.be/T6gin0ekMqw)

Subscribe on [Spotify](https://open.spotify.com/show/4gF6uNmkzEYq2E0sHeuMuU) | [Apple Podcasts](https://podcasts.apple.com/us/podcast/the-neuron-ai-explained/id1742267001) | [YouTube](https://www.youtube.com/@theneuronai)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/e3fc4846-242b-4300-a968-fefe66ec4628/image.png?t=1774646505)
Caption: 

# A Cat’s Commentary

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/51e6caea-a4ae-4251-a750-9a0df58d1f0e/Neuron_Cats_Commentary_Dec22.png?t=1797884019)
Caption: There’s soooo much, too. Glad we can help make that a little easier.

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/cb85188d-9e8c-4d8f-9a61-4106067d3400/image.png?t=1777315630)
Caption: 

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/e23ea2b1-a3eb-435b-bafd-08daf0433c29/Grayscale_portrait_cat_logo__1_.png?t=1795628696)
Caption: 

That’s all for now. If you want to get featured above, fill out the poll below and tell us how we did today!




**Btw: **We just launched a robotics newsletter! [Sign up for it here](https://roboticsinsider.beehiiv.com/).

**P.S. **Love the newsletter, but only want to get it once per week? Don’t unsubscribe—[update your preferences here](https://www.theneurondaily.com/subscribe/f5596641-9099-4045-9641-731cd9fdcf90/preferences).


———

You are reading a plain text version of this post. For the best experience, copy and paste this link in your browser to view the post online:
https://www.theneurondaily.com/p/current-november-19-2026-template-duplicate-dont-replace-be49814d43b43f78
