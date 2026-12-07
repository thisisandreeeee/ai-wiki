---
source: gmail
newsletter: "the-neuron"
message_id: "1a2364f75f8bf414"
thread_id: "1a2364f75f8bf414"
subject: "😺 How Google turned cells into sentences"
from: "The Neuron <theneuron@newsletter.theneurondaily.com>"
date: "Wed, 02 Dec 2026 10:31:45 +0000 (UTC)"
ingested: 2026-12-07
sha256: 878fda4a9d709a64555f58e804f3c11193cb722013bbc60da966a19c23be6219
---
View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/4ace55fe-85c8-4888-a643-4f8b24d79fee/CellGemma_Predicts_Cell_Reactions.png?t=1796199193)
Caption: 

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/3901bedd-b658-47c5-8f08-db3b8bbe67df/In_partnership_of_fordham.png?t=1795467229)
Follow image link: (https://www.fordham.edu/gabelli-school-of-business/academic-programs-and-admissions/graduate-programs/academic-programs/ms-programs/artificial-intelligence-in-business/?utm_source=neuron&utm_medium=newsletter_ad2627-0144&utm_campaign=FA27_RD-TWO_MS_AIB_prosp&utm_content=mult_M1_na_us-intl&utm_term=industry_topic_12022026)
Caption: 

Welcome, humans.

So apparently the only way to buy Meta's new AI gadget is to ask Meta's AI agent to buy it for you. The [Muse Charm](https://tech.yahoo.com/ai/meta-ai/articles/metas-muse-charm-sale-now-184525049.html), a stopwatch-sized thing with a 2-inch screen, two cameras, and a fingerprint sensor, went on sale Tuesday for $299 in the U.S. You tell Muse (Meta's AI assistant) you want one, it uses the payment card you've connected, and a Charm shows up. A year of Verizon 5G is included, so it has its own cell connection, and Meta's stores get it Thursday, per Bloomberg.

_So the agent is basically selling itself a body._ Meta CTO Andrew Bosworth made the same joke on X, telling people to ask their Muse to buy them a Charm.

Here's the real question. The Charm does what the Muse app already does on your phone, minus the unlocking and the app-opening. So will you really pay $299 and carry a second gadget to save two taps?

**Here’s what happened in AI today:**

* 😺 Google released CellGemma, an open model that predicts cell responses to drugs.

* 📰 Jensen Huang told House lawmakers he made serious personal mistakes.

* 📰 Valve canceled February's Steam Next Fest over a submission surge.

* 🍪 Amazon released Ergo, its first open-weight model.

* 🎓 Test your AI workflow on three tricky examples first.

…and a [**whole lot more that you can read about here.**](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-2-2026/)

Advertise to 700K readers of The Neuron here! (https://www.theneuron.ai/get-media-kit/)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/8fcaf1c4-3238-439a-bc66-57f7c4a27e05/image.png?t=1777310197)
Caption: 

# 😺 Google Released an Open AI Model That Predicts How Cancer Cells React to Drugs

Testing a drug idea on human cells is slow and expensive, so labs only get to try a few. Google DeepMind just released [CellGemma](https://deepmind.google/models/gemma/cellgemma/), a model you can download for free that predicts how cells respond to treatments before anyone picks up a pipette.

Okay, so how do you teach a chatbot to read a cell? You turn the cell into a sentence. Each cell gets written as an ordered list of the genes that are switched on, and CellGemma gives nearly 20,000 human genes their own dedicated "word" (a token) so none gets chopped into pieces. That sentence is paired with context, like a drug's molecular structure, and the model reads it the way a chatbot reads text.

The output is the part I like. CellGemma doesn't just say a cell reacts. It lists the handful of genes that go up or down compared with the average response. _Why average? Because in any experiment most genes do nothing, so a lazy model that guesses "same as always" looks decent._ Google says CellGemma is the only model in its study to beat that baseline on all 32 evaluations, though its page shares no numbers and names no rivals.

Here's what happened:

* DeepMind released it December 1 on Hugging Face, Colab, and Google AI Studio, and secondary reports say the license is Apache 2.0.

* It's built on Gemma 4 E4B, about one-sixth the size of last October's 27B cell model, and runs on a single workstation GPU.

* With University of Pennsylvania researchers, drugs it flagged made resistant [thyroid cancer cells](https://www.testingcatalog.com/google-deepmind-releases-cellgemma-to-predict-cell-responses/) vulnerable to CAR T therapy (engineered immune cells that hunt a target called GPNMB) in lab cell lines.

One caveat: those are cells in dishes, not patients. A good prediction decides which experiments to run first, and the lab still decides what actually works.

**Why this matters:** CellGemma is a triage tool, not a cure, and Google isn't claiming otherwise. It helps researchers choose which experiments to run first, and because it's open and fits on one GPU, small labs can try it too. But the proof so far is thyroid cancer cells in dishes, from a preprint that hasn't been peer reviewed. Even there, one cell line showed limited benefit despite more of the target on its surface. Real candidates face long odds: about 10% of new cancer drugs entering human trials won FDA approval within 10 years, per a [2023 study](https://pubmed.ncbi.nlm.nih.gov/37171887/). _So think faster first draft, not finished manuscript._ Watch whether labs outside Google reproduce its predictions, since a 2025 [Nature Methods study](https://pmc.ncbi.nlm.nih.gov/articles/PMC12328236/) found earlier models of this kind didn't beat simple baselines.

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/cb85188d-9e8c-4d8f-9a61-4106067d3400/image.png?t=1774505086)
Caption: 

**FROM OUR PARTNERS**

# **Gain the AI Advantage in Business and in Your Career**

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/df2d5f6b-efce-4f35-ab06-35338d48299f/MS_AIB_Model-AM1_Neuron_Newletter_800x450.jpg?t=1795467252)
Follow image link: (https://www.fordham.edu/gabelli-school-of-business/academic-programs-and-admissions/graduate-programs/academic-programs/ms-programs/artificial-intelligence-in-business/?utm_source=neuron&utm_medium=newsletter_ad2627-0144&utm_campaign=FA27_RD-TWO_MS_AIB_prosp&utm_content=mult_M1_na_us-intl&utm_term=industry_topic_12022026)
Caption: 

The **MS in Artificial Intelligence in Business (STEM)**, offered by Fordham’s Gabelli School of Business, readies you for the future of business. Choose from three tracks – **Finance Industry**, **Technical**, and **Consulting and Organizational Change Management**. Flexible schedules are available_ _for working professionals at our Lincoln Center, Manhattan campus.

Learn to harness the power of AI to:

* Improve Decision-Making

* Enhance Customer Experience and Service

* Streamline Operational Efficiency

* Increase Product Innovation

* Deepen Competitive Intelligence

* Improve Marketing ROI

**Acquire the knowledge and skills that will set you apart. Seats are Filling.**

Apply Today for Fall 2027 (https://www.fordham.edu/gabelli-school-of-business/academic-programs-and-admissions/graduate-programs/academic-programs/ms-programs/artificial-intelligence-in-business/?utm_source=neuron&utm_medium=newsletter_ad2627-0144&utm_campaign=FA27_RD-TWO_MS_AIB_prosp&utm_content=mult_M1_na_us-intl&utm_term=industry_topic_12022026)

**Round 2 Deadline 1/15 - Generous Scholarships Available**

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/e3fc4846-242b-4300-a968-fefe66ec4628/image.png?t=1774646505)
Caption: 

# 🎓 AI Skill of the Day: Test Your AI Workflow on Three Tricky Examples

Anthropic describes a problem teams building AI agents keep hitting. Spot checks work early on, but once the system changes, a fix in one place can quietly break something somewhere else. Its answer is an [evaluation](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) (an "eval"), which is a repeatable test with a task and a way to judge the result.

You don't need a software team to borrow the idea. Say you use AI to summarize meetings. Pick three old transcripts with different challenges: a straightforward meeting, one with conflicting decisions, and one with no clear owner. Before you run anything, write down what a useful summary must include. Then run all three, grade them yourself, and keep the same three for your next prompt revision. _One good summary is nice. Three tricky ones tell you more._

Ask your assistant to help build the checklist, but don't let it be the only judge. Check its output against the transcripts, especially names, commitments, and deadlines. Here's a starter prompt (our adaptation, not Anthropic's):

```
Here is a meeting transcript. Before you summarize it, list what a useful summary of this meeting must include (decisions, owners, deadlines, open questions). Then write the summary, and flag any name, commitment, or date you are not sure about.
```
The payoff comes the next time a prompt tweak helps one transcript and quietly hurts another.

**Have a specific skill you want to learn?** [Request it here.](https://docs.google.com/forms/d/e/1FAIpQLSd_-hSXtB9ytR1HQrU85IJnJw233bNKptiGB5BZh9maPse1Eg/viewform)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/8fcaf1c4-3238-439a-bc66-57f7c4a27e05/image.png?t=1777315698)
Caption: 

**FROM OUR PARTNERS**

# Your support team knows the answers. Does your AI agent?

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/9b4424ba-e58f-4cda-9afb-86aefb499bd2/neuron-ad-support-judgment-1600x800.jpg?t=1795829083)
Follow image link: (https://botpress.com/?utm_source=theneuron&utm_medium=paid_newsletter&utm_campaign=best-support-team&utm_content=reps-know-answers)
Caption: 

Your help center doesn't know nearly as much as your support reps do. Our AI agent learns from your reps as they work. And by the time a ticket reaches a person, the legwork is done.

Put it to the test (https://botpress.com/?utm_source=theneuron&utm_medium=paid_newsletter&utm_campaign=best-support-team&utm_content=reps-know-answers)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/3e18b5e5-17be-4d32-84f0-d3be471494d2/image.png?t=1772983496)
Caption: 

# 📰 Around the Horn

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/228eec06-4dd2-464b-aa40-05b763e7f6c7/image.png?t=1796200516)
Follow image link: (https://x.com/AskPerplexity/status/2127797225585775103)
Caption: Perplexity Computer now lets you install any web app you build in it as a desktop app, so it opens in its own window with your changes saved (Chrome and Edge for now).

* Nvidia CEO [Jensen Huang](https://www.cbsnews.com/news/nvidia-jensen-huang-alice-huang-congress-hearing/) told House committees he made serious personal mistakes but never shared sensitive information with Alice Huang, who is suspected of ties to Chinese intelligence.

* A [federal judge](https://techcrunch.com/2026/12/01/us-judge-admonishes-lawyer-who-almost-entirely-depended-on-real-time-ai-use-in-court/) admonished a lawyer who typed her questions into an AI and read its answers aloud, then barred AI during oral arguments in her courtroom.

* [Valve](https://thenextweb.com/news/valve-cancels-steam-next-fest-february-2027-review-delays) canceled February's Steam Next Fest after a surge of games and demos jammed its review queue, a surge The Verge ties to AI-generated games.

* [SpaceX](https://techcrunch.com/2026/12/01/spacex-wants-to-power-starmind-data-center-by-skirting-major-source-air-pollution-regulations/) applied for Texas air permits for its Starmind data center, which would run on 4.3 gigawatts of fuel cells under a contested reading of pollution rules.

* [Hugging Face](https://techcrunch.com/2026/12/01/theres-a-lot-of-open-source-robotics-data-all-of-a-sudden/) reported that robotics was the platform's second-most-popular dataset category in 2026, behind only text generation.

* [Nvidia](https://the-decoder.com/nvidia-teams-up-with-ai-labs-and-cybersecurity-firms-to-build-its-next-generation-of-open-ai-models/) announced Nemotron 4, an open model family for long-running coding agents, with the first version due in early 2027.

Want absolutely EVERYTHING that happened in AI this week? [Click here!](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-2-2026/)

### The Neuron on the Road

* [AWS gave agents a business map and a rulebook](https://www.theneuron.ai/news/aws-wants-ai-agents-to-have-rules-they-cant-talk-their-way-around/). AWS Context maps how a company works; Greenlight checks what agents are allowed to do.

* [Amazon’s open-weight coding model gets a Turbo mode](https://www.theneuron.ai/news/amazon-says-its-new-ergo-coding-model-can-hit-2200-tokens-a-second/). AWS says Ergo hits 2,200 output tokens a second in a limited preview.

* [AWS and OpenAI bring GPT-6 Cyber to Bedrock](https://www.theneuron.ai/news/aws-and-openai-bring-gpt-6-cyber-to-bedrock-and-engineers-to-customer-teams/). The deal also puts joint engineering teams inside customers’ AWS environments.

* [NVIDIA wants to speed up the tools agents call](https://www.theneuron.ai/news/nvidia-gtc-dc-ai-agents-speed-safety/). Its GTC D.C. announcements cover faster tool calls, tighter permissions, and a model safety benchmark.

* [NVIDIA’s robots get a second chance](https://www.theneuron.ai/robotics-insider/nvidia-gr00t-2-alpamayo-2-edge-robotics-gtc-dc/). GR00T 2 showed how a separate reasoning agent can help a robot recover when toy assembly goes wrong.

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/e3fc4846-242b-4300-a968-fefe66ec4628/image.png?t=1777315670)
Caption: 

# 🍪 Treats to Try

_*Asterisk = from our partners (only the first one!). _[_Advertise to 700K+ readers here_](https://info.technologyadvice.com/advertise-with-the-neuron)_!_

1. [Amazon's Ergo](https://www.aboutamazon.com/amazon-ergo) is the company's first open-weight model (you can download it and run it yourself), built for coding and long-running business tasks.

2. [CellGemma](https://deepmind.google/models/gemma/cellgemma/) lets researchers download Google's cell-response model and screen thousands of drug ideas on one workstation GPU.

3. [Meta's Muse Charm](https://tech.yahoo.com/ai/meta-ai/articles/metas-muse-charm-sale-now-184525049.html) is a $299 pocket gadget that lets you talk to Muse without unlocking your phone, and you order it by asking Muse.

4. [AWS Greenlight](https://thenextweb.com/news/aws-greenlight-automated-reasoning-ai-agents) checks every action an AI agent wants to take against your company's rules and blocks the ones that break them (preview).

5. [Google Search Console](https://techcrunch.com/2026/12/01/google-expands-its-tools-for-publishers-as-search-traffic-dries-up/) is adding reports that show how many clicks your site gets from Google's AI Search features.

6. [Human+](https://www.producthunt.com/products/human-6) lets you practice sales calls, management talks, and other difficult conversations through AI roleplay.

7. [Draftmux](https://draftmux.raine.dev/) gives your coding agent's draft a live preview so you can revise selected text before it goes to Slack or GitHub.

8. [KCAP](https://www.producthunt.com/products/capacitor-shared-mem-for-coding-agents) gives your coding agents shared memory that lives on your own machine.

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/8fcaf1c4-3238-439a-bc66-57f7c4a27e05/image.png?t=1777315698)
Caption: 

# 📖 Midweek Wisdom

* Your AI off switch is only as safe as whoever holds it. [Will Marshall](https://time.com/article/2026/12/01/the-ai-debate-about-human-sovereignty/) argues in TIME that people are the easiest part of any system to manipulate, so the humans are the weak link.

* Buying everyone an AI doesn't make a smarter company. [Ethan Mollick](https://www.oneusefulthing.org/p/the-organizational-ai-gap) says 10,000 employees with powerful AI is just 10,000 private accounts, and the gains come when teams agree on the AI's role.

* If AI might have moral status, running it around the clock gets awkward. MIT Technology Review's [James O'Donnell](https://www.technologyreview.com/2026/11/23/1149569/a-legendary-philosopher-isnt-buying-anthropics-consciousness-argument/) asks what Anthropic's own investor warning about conscious AI means for its business.

* The AI race may be won on price per finished job, not per token. Fast Company's [Mark Sullivan](https://www.fastcompany.com/91640634/anthropics-ipo-filing-reveals-a-strategy-to-undercut-its-ai-rivals) reads Anthropic's IPO filing as a plan to undercut rivals on compute cost.

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/3e18b5e5-17be-4d32-84f0-d3be471494d2/image.png?t=1772983496)
Caption: 

# New from The Neuron: AI Explained

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/0820d5ae-9854-4066-8517-059e00d7ea16/ChatGPT_Image_Aug_7__2026__05_43_59_PM.png?t=1786149887)
Caption: 

New episodes air **every week** on Wednesdays: [Spotify](https://open.spotify.com/show/4gF6uNmkzEYq2E0sHeuMuU) | [Apple Podcasts](https://podcasts.apple.com/us/podcast/the-neuron-ai-explained/id1742267001) | [YouTube](https://www.youtube.com/@theneuronai)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/e3fc4846-242b-4300-a968-fefe66ec4628/image.png?t=1774646505)
Caption: 

# A Cat’s Commentary

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/76aef96c-241f-4668-8de0-9e0d26519239/1.png?t=1796200732)
Caption: 

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/cb85188d-9e8c-4d8f-9a61-4106067d3400/image.png?t=1777315630)
Caption: 

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/e23ea2b1-a3eb-435b-bafd-08daf0433c29/Grayscale_portrait_cat_logo__1_.png?t=1795628696)
Caption: 

That’s all for now. If you want to get featured above, fill out the poll below and tell us how we did today!




**Btw: **We just launched a robotics newsletter! [Sign up for it here](https://roboticsinsider.beehiiv.com/).

**P.S. **Love the newsletter, but only want to get it once per week? Don’t unsubscribe—[update your preferences here](https://www.theneurondaily.com/subscribe/f5596641-9099-4045-9641-731cd9fdcf90/preferences).


———

You are reading a plain text version of this post. For the best experience, copy and paste this link in your browser to view the post online:
https://www.theneurondaily.com/p/google-s-free-ai-predicts-cell-reactions
