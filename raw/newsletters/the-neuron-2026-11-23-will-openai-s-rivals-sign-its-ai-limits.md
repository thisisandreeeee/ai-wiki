---
source: gmail
newsletter: "the-neuron"
message_id: "1a208081b3cf801a"
thread_id: "1a208081b3cf801a"
subject: "😺 Will OpenAI's rivals sign its AI limits?"
from: "The Neuron <theneuron@newsletter.theneurondaily.com>"
date: "Mon, 23 Nov 2026 10:51:18 +0000 (UTC)"
ingested: 2026-11-30
sha256: b8451ca9bc7c5e6bdbbd4c4355b8843a1f847f1b8163b5cd1e2db2d8e104ced3
---
View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/83702384-603c-4570-8247-41b0de04edee/Ollie_s_AI_Speed_Limit_Command_Center.png?t=1795424620)
Caption: 

**Welcome, humans.**

So apparently _The Binding of Isaac_ had a rough weekend. [The Verge reported Sunday](https://www.theverge.com/games/1039770/binding-of-isaac-ai-music) that developer Nicalis removed AI-generated music after players found Suno metadata in the game’s tracks. Suno generates music with AI; metadata is the hidden label inside a file that can reveal where it came from. _Turns out the receipts were in the audio the whole time._ For anyone shipping creative work: files remember, fans check, and admitting you should’ve disclosed AI gets a lot harder after the backlash.

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/3749f866-807f-436c-88cf-f0cce76ffeae/image.png?t=1795418432)
Follow image link: (https://www.youtube.com/live/3Fn1B6W54Xo)
Caption: 

**MONDAY AI News, Rumors & the Week Ahead LIVE @ 1:15pm CT!**

Did Claude really help crack one of math’s biggest mysteries? [**Join Corey live this afternoon for AI News, Rumors & the Week Ahead**](https://www.youtube.com/live/3Fn1B6W54Xo)[ ](https://www.youtube.com/live/3Fn1B6W54Xo)as we unpack the stunning Riemann Hypothesis breakthrough, Anthropic’s record-shattering IPO and its rocky aftermath, and why Signal is fighting to keep AI agents out of your private conversations.

**Here’s what happened in AI today:**

* 😺 OpenAI's chief scientist proposed shared limits for frontier AI.

* 📰 Palo Alto Networks agreed to buy Applied Compute for $4.5B.

* 📰 OpenRouter removed three providers after data-handling findings.

* 🍪 Gemini's image tools edit photos and make looping GIFs.

* 🎓 How to give your coding agent a complete handoff.

... and a [**whole lot more that you can read about here.**](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-monday-november-23-2026/)

Advertise to 700K readers of The Neuron here! (https://www.theneuron.ai/get-media-kit/)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/8fcaf1c4-3238-439a-bc66-57f7c4a27e05/image.png?t=1777310197)
Caption: 

# OpenAI’s Chief Scientist Wants Every AI Lab to Agree on Shared Speed Limits

Okay, so on Sunday OpenAI's chief scientist, Jakub Pachocki, [published a post](https://openai.com/index/perplexity-and-intelligence/) with a proposal that sounds more like arms control than a blog entry. Frontier AI labs, he says, should agree on "common limits," meaning capability thresholds that nobody crosses until they hit concrete milestones for monitoring and understanding what their models are doing. As a first step, OpenAI is publishing its own internal measurements, even though they reveal competitive information.

The measurement he wants everyone to use is called perplexity (no relation to the search company). The idea is simple. Show a model text it hasn't seen, and score how well it predicts each next token, which is roughly the next word or word fragment. A model that's rarely surprised gets a lower score, and lower is better. OpenAI tracks the log of that number, also called cross-entropy loss. _Think golf: the score goes down as the models get smarter._

Why that number? Pachocki frames modern AI as a giant predictor trained on huge piles of data. Prompting, finetuning, and reinforcement learning then bring out what that predictor can do. He treats the predictor's score, measured at the end of pretraining, as the best indicator of its underlying ability.

Here's the scoreboard OpenAI shared, measured on its own main internal codebase dataset:

* GPT-3.5 scored about 0.99, enough for fluent conversation and the original ChatGPT.

* GPT-4 scored about 0.91, the point where chain-of-thought reasoning (a model working through steps before answering) started to pay off.

* Below 0.8 is where Pachocki says transformative abilities in cybersecurity and mathematics begin to emerge.

* Around 0.76 is when OpenAI's models began producing notable results on open math problems.

* Around 0.68 to 0.7 is the next range, where he expects more transformative abilities but says he doesn't know which.

He also suggests AI-assisted research on pretraining methods could trigger a sudden acceleration, possibly as early as 2027. _2027 starts in about five weeks, for the record._

Pachocki is upfront about the weak spots. Labs use different datasets and training mixes, so comparing across labs is hard. Perplexity doesn't map to any single task people care about. Reasoning is a bigger problem: chain-of-thought greatly boosts capability without lowering perplexity, so a limit built only on this number would miss those gains. He also expects safety tooling to weaken, with alignment audits degrading and models becoming more aware of when they're being tested or trained.

**Why this matters:** The interesting part is who's asking. A lab at the front of the race is proposing shared limits, and putting its own numbers on the table first. It's still a proposal, not an agreement, and the metric has the gaps above. Two things are worth watching: whether other labs publish their own perplexity numbers, and what the "understanding" milestone turns out to be. Pachocki's example is a successor to chain-of-thought monitors, the tools that read a model's reasoning to catch problems. The limits only mean something if labs agree on what counts as reaching it.

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/cb85188d-9e8c-4d8f-9a61-4106067d3400/image.png?t=1774505086)
Caption: 

**FROM OUR PARTNERS**

### State of Product reveals what AI still hasn’t solved

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/2c2599a8-329f-479d-aa4b-ad83566d18ee/Screenshot_2026-10-02_at_4.30.38_PM.png?t=1790983844)
Follow image link: (https://www.atlassian.com/software/jira/product-discovery/resources/state-of-product-2027?utm_source=beehiiv_YJ4ZPRQDHV&utm_medium=newsletters&utm_campaign=P%3Ajpd%7CO%3Appm%7CV%3Abeehiiv%7CG%3Aus%7CL%3Aen%7CF%3Aaware%7CT%3Apropecting%7CZ%3Anewsletter%7CI%3Aimc-jpd-ai%7CA%3Aimage%7CD%3Aalld&utm_content=P%3Ajpd%7CO%3Appm%7CV%3Abeehiiv%7CG%3Aus%7CL%3Aen%7CF%3Aaware%7CT%3Apropecting%7CZ%3Anewsletter%7CI%3Aimc-jpd%7CA%3Aimage%7CD%3Aalld%7CU%3Acombined_image-core-brand-default-secondary-1200x600-sop&_bhiiv=opp_0ebddc53-3c0f-4b0c-9b39-2f626b3780ee_24df746c&bhcl_id=2fc6c8f4-4d11-420d-a78a-34d353718f3d_442a72a3-e456-4c93-a138-def08506a93e_7495e2a4-ed2a-4100-a8a9-196611122b0f)
Caption: 

80% of product professionals say AI helps them ship faster, but customers aren’t seeing value any sooner. [Atlassian’s State of Product 2027](https://www.atlassian.com/software/jira/product-discovery/resources/state-of-product-2027?utm_source=beehiiv_YJ4ZPRQDHV&utm_medium=newsletters&utm_campaign=P%3Ajpd%7CO%3Appm%7CV%3Abeehiiv%7CG%3Aus%7CL%3Aen%7CF%3Aaware%7CT%3Apropecting%7CZ%3Anewsletter%7CI%3Aimc-jpd-ai%7CA%3Aimage%7CD%3Aalld&utm_content=P%3Ajpd%7CO%3Appm%7CV%3Abeehiiv%7CG%3Aus%7CL%3Aen%7CF%3Aaware%7CT%3Apropecting%7CZ%3Anewsletter%7CI%3Aimc-jpd%7CA%3Aimage%7CD%3Aalld%7CU%3Acombined_image-core-brand-default-secondary-1200x600-sop&_bhiiv=opp_0ebddc53-3c0f-4b0c-9b39-2f626b3780ee_24df746c&bhcl_id=2fc6c8f4-4d11-420d-a78a-34d353718f3d_442a72a3-e456-4c93-a138-def08506a93e_7495e2a4-ed2a-4100-a8a9-196611122b0f) explores the gains AI is delivering and the challenges that remain, from decision-making that hasn’t kept pace to gut instinct overriding customer evidence.

[_Read the report_](https://www.atlassian.com/software/jira/product-discovery/resources/state-of-product-2027?utm_source=beehiiv_YJ4ZPRQDHV&utm_medium=newsletters&utm_campaign=P%3Ajpd%7CO%3Appm%7CV%3Abeehiiv%7CG%3Aus%7CL%3Aen%7CF%3Aaware%7CT%3Apropecting%7CZ%3Anewsletter%7CI%3Aimc-jpd-ai%7CA%3Aimage%7CD%3Aalld&utm_content=P%3Ajpd%7CO%3Appm%7CV%3Abeehiiv%7CG%3Aus%7CL%3Aen%7CF%3Aaware%7CT%3Apropecting%7CZ%3Anewsletter%7CI%3Aimc-jpd%7CA%3Aimage%7CD%3Aalld%7CU%3Acombined_image-core-brand-default-secondary-1200x600-sop&_bhiiv=opp_0ebddc53-3c0f-4b0c-9b39-2f626b3780ee_24df746c&bhcl_id=2fc6c8f4-4d11-420d-a78a-34d353718f3d_442a72a3-e456-4c93-a138-def08506a93e_7495e2a4-ed2a-4100-a8a9-196611122b0f)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/e3fc4846-242b-4300-a968-fefe66ec4628/image.png?t=1774646505)
Caption: 

# 🎓 AI Skill of the Day: Give your coding agent a complete handoff

Picture a coding agent that says "done," and a chunk of what it calls done doesn't work. That's roughly what researchers found when they built [SWE-CoWork](https://arxiv.org/abs/2611.20218), a test that treats coding agents like new hires. Each of its 101 assignments starts with a short handoff, and the real requirements are scattered across 26 simulated colleagues and workplace records, some of them conflicting. The agent has to track them down, sort out the conflicts, and build the thing. Private tests then check the result.

Across 11 models, the top two passed about 63% of the key tests (fail-to-pass tests, meaning tests that fail before the change and should pass after). But they fully completed fewer than 8% of assignments. And 31% of the requirements agents reported as finished failed their tests.

Here's the twist. Handing over every requirement upfront lifted test scores by roughly 16 points for two of the models, but full task success didn't budge. _A passing piece of work and a finished assignment are different things._ The authors point to requirement tracking as the hard part, from asking questions through building, checking, and handing off. In one example, a model asked the right colleague first 93% of the time but collected only 64% of the requirements that person held. Questions that got put off were often never followed up.

So a better brief helps, but it isn't the fix. The fix is making the agent hold itself to a checklist. Fair warning: this is a simulated workplace, not your repo, and the paper doesn't test this exact prompt. It's our adaptation of the failure pattern.

1. Put the desired outcome, constraints, and acceptance checks in one place before you delegate.

2. Ask the agent to list requirements and flag anything ambiguous before it changes code.

3. Afterward, make it show how it verified each requirement and name anything unfinished.

```
Before making changes, list the requirements, constraints, and acceptance checks in my brief. Flag anything ambiguous. Afterward, show how you verified each requirement and identify anything unfinished.
```
**Have a specific skill you want to learn?** [Request it here.](https://docs.google.com/forms/d/e/1FAIpQLSd_-hSXtB9ytR1HQrU85IJnJw233bNKptiGB5BZh9maPse1Eg/viewform)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/8fcaf1c4-3238-439a-bc66-57f7c4a27e05/image.png?t=1777315698)
Caption: 

**IN COLLABORATION WITH **

# Is AI Governance Accelerating Innovation or Holding You Back?

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/64ae9e86-d355-46c5-81cc-54c1ca742b8c/Neuron_Secondary_Placement.png?t=1795110472)
Follow image link: (https://xpro.mit.edu/courses/course-v1:PRO+AIGE/?utm_medium=referral&utm_source=neuron&utm_campaign=aigov-r2&utm_content=newsletter-november23-jeffsaviano)
Caption: 

AI is moving faster than oversight. Only 39% of Fortune 100 boards have AI oversight, and companies like Air Canada, Zillow, and Deloitte have already seen what that gap can cost.

Join **Jeff Saviano**, MIT Sloan senior lecturer and author of [_Boundaries of Tolerance_](https://www.jeffreysaviano.com/boundaries-of-tolerance?utm_medium=referral&utm_source=neuron-newsletter&utm_campaign=aigov-r2)[,](https://www.jeffreysaviano.com/boundaries-of-tolerance?utm_medium=referral&utm_source=neuron-newsletter&utm_campaign=aigov-r2) on December 1 for an interactive workshop exploring how organizations can strengthen AI oversight, manage emerging risks, and support responsible innovation. 

Register today (https://xpro.mit.edu/courses/course-v1:PRO+AIGE/?utm_medium=referral&utm_source=neuron&utm_campaign=aigov-r2&utm_content=newsletter-november23-jeffsaviano)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/3e18b5e5-17be-4d32-84f0-d3be471494d2/image.png?t=1772983496)
Caption: 

# 📰 Around the Horn

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/06d4168d-31e3-46dd-ac47-970cc3de2c4c/image.png?t=1795422056)
Follow image link: (https://x.com/emollick/status/2124695652341035179)
Caption: Ethan Mollick says AI isn’t only winning where answers can be checked automatically, and he brought charts to prove it. In areas humans have to judge, like writing, design, and real freelance work, the models keep getting better. _The spicy one:_ the share of freelance-style projects AI finished at a professional standard jumped from 3.75% (Opus 4.5) to 41.25% (Fable 5.2).

* [Palo Alto Networks](https://investors.paloaltonetworks.com/news-releases/news-release-details/palo-alto-networks-acquire-applied-compute-bringing-secure-open) agreed to buy Applied Compute, which helps companies customize and run open-weight models, in a $4.5B all-stock deal expected to close in its fiscal Q3 2027.

* [Amazon](https://www.ft.com/content/dc7749dc-0f40-44a6-80bc-7f747d383616) was nearing a $7.5B purchase of AI video startup Decart, the FT reported, with a deal possible as soon as next week.

* [OpenRouter](https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/) removed three inference providers and stripped 125 endpoints of Zero Data Retention eligibility after researchers found providers weren't upholding data policies, saying its own systems weren't breached.

* [Axios](https://www.axios.com/2026/11/22/behind-the-curtain-ai-2027-the-reckoning) reported that more than 50 AI and security leaders expect increasingly sophisticated and disruptive cyberattacks over the next 18 months.

* [Treasury Secretary Scott Bessent](https://www.ft.com/content/91b7a3a6-8ac5-4327-ad03-6d951f287346) said he won't rule out Jensen Huang returning to Nvidia, though the company has said it has no plans for his return.

* [Lean and Mathlib maintainers](https://the-decoder.com/lean-and-mathlib-community-officially-confirms-levent-alpoges-proof-of-the-riemann-hypothesis-is-correct/) said they have "full confidence" in the Riemann hypothesis proof Anthropic's Levent Alpöge built with Claude, though one final statement-match check was still running.

Want absolutely EVERYTHING that happened in AI this week? [**Click here!**](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-monday-november-23-2026/)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/e3fc4846-242b-4300-a968-fefe66ec4628/image.png?t=1777315670)
Caption: 

# 🍪 Treats to Try

_*Asterisk = from our partners (only the first one!). _[_Advertise to 700K+ readers here_](https://info.technologyadvice.com/advertise-with-the-neuron)_!_

1. [Gemini's image tools](https://support.google.com/gemini/answer/14286560?hl=en-GB&ref_topic=16079905&sjid=6771130285218858581-NC) turn a prompt into a picture, edit an existing image from a plain-English description of the change, or make a looping GIF of about three seconds.

2. [Trix](https://trixapp.ai/) runs coding agents like Claude Code, Codex, and Gemini CLI side by side in one terminal and shows which is working, which needs you, and which is done.

3. [Ulika](https://www.producthunt.com/products/ulika) gives teammates a visual editor for changing copy and images on React, Vite, and Next sites, with changes going live through GitHub and Vercel.

4. [TeaserKit](https://www.producthunt.com/products/teaserkit) lets Claude Code, Codex, or Cursor plan and produce a launch video or explainer from your repo or website.

5. [AAF Gate](https://github.com/buberlo/aaf-gate) puts allow and deny rules, call limits, a kill switch, and an audit log in front of an AI agent's tool calls, starting with Hermes Agent.

6. [Perplexity Monitor API](https://the-decoder.com/perplexitys-new-monitor-api-turns-web-search-from-a-one-off-query-into-a-nonstop-watchdog/) watches the web, or up to 10 pages like a competitor's pricing page, on a schedule and pings your app only when something relevant changes.

7. [Google's grocery Connected Apps](https://www.digitaltrends.com/computing/google-connected-apps-groceries/) put Albertsons, Safeway, Shaw's, and Target inside AI Mode and Gemini, so you build an order and check out by typing @ plus the store name (US only).

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/8fcaf1c4-3238-439a-bc66-57f7c4a27e05/image.png?t=1777315698)
Caption: 

# 😹 Monday Meme

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/5ab98c66-c5d3-418b-9311-b2a213201e43/image.png?t=1795421117)
Caption: Okay, we can’t keep this one to ourselves.

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/3e18b5e5-17be-4d32-84f0-d3be471494d2/image.png?t=1772983496)
Caption: 

# New from The Neuron: AI Explained

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/0820d5ae-9854-4066-8517-059e00d7ea16/ChatGPT_Image_Aug_7__2026__05_43_59_PM.png?t=1786149887)
Caption: 

New episodes air **every week** on Wednesdays: [Spotify](https://open.spotify.com/show/4gF6uNmkzEYq2E0sHeuMuU) | [Apple Podcasts](https://podcasts.apple.com/us/podcast/the-neuron-ai-explained/id1742267001) | [YouTube](https://www.youtube.com/@theneuronai)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/e3fc4846-242b-4300-a968-fefe66ec4628/image.png?t=1774646505)
Caption: 

# A Cat’s Commentary

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/09fe6a37-db04-4caf-967d-af81867ce988/1.png?t=1795425425)
Caption: 

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/cb85188d-9e8c-4d8f-9a61-4106067d3400/image.png?t=1777315630)
Caption: 

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/a91e1dde-2674-4f02-9770-8dc0e804d697/image.png?t=1764643057)
Caption: 

That’s all for now. If you want to get featured above, fill out the poll below and tell us how we did today!




**Btw: **We just launched a robotics newsletter! [Sign up for it here](https://roboticsinsider.beehiiv.com/).

**P.S. **Love the newsletter, but only want to get it once per week? Don’t unsubscribe—[update your preferences here](https://www.theneurondaily.com/subscribe/f5596641-9099-4045-9641-731cd9fdcf90/preferences).


———

You are reading a plain text version of this post. For the best experience, copy and paste this link in your browser to view the post online:
https://www.theneurondaily.com/p/openai-wants-ai-labs-to-agree-on-limits
