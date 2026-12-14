---
source: gmail
newsletter: "the-neuron"
message_id: "1a264ab2de2d8140"
thread_id: "1a264ab2de2d8140"
subject: "😺 Three AI medical wins you missed"
from: "The Neuron <theneuron@newsletter.theneurondaily.com>"
date: "Fri, 11 Dec 2026 10:34:08 +0000 (UTC)"
ingested: 2026-12-14
sha256: 60c24bd755a3bfb2087e64ecc4bf93a9d6431fd189ea6923900199bd494d3452
---
View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/d6564288-f543-42e0-b211-80d6274afccd/AI_Meets_Medicine__The_Neuron_Daily.png?t=1796959503)
Caption: 

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/83e79190-f2e7-4da9-bc3e-be31f6240d48/In_partnership_of_reltio.png?t=1796221934)
Follow image link: (https://www.reltio.com/datadriven/?utm_source=Neuron&utm_medium=email&utm_campaign=DD27)
Caption: 

Welcome, humans.

So apparently AI agents have a faster way to talk to each other than English, and Microsoft's draft code of conduct already bars its own models from using it. It's called [neuralese](https://www.axios.com/2026/12/08/neuralese-ai-agents-language-msft). Models normally turn their internal numbers into words so we can read along. Neuralese skips that step, and agents just hand each other the numbers.

In a July 2026 study Axios cites, agents talking without words finished tasks about four times faster. They used roughly 71% to 84% fewer tokens (the word chunks AI reads and writes) and were up to 14.6% more accurate. The catch is that nobody can read along. Microsoft President Brad Smith warned that reasoning you can't see is harder to monitor, and it has only shown up in controlled experiments so far. _So basically a group chat you're not invited to, and you couldn't read it anyway._

On a tangent, Amazon lands a new AI chip in a data center every 14 seconds, and the guy who designs them says every single one already has a customer's name on it.

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/f491d791-60c3-4067-9a1e-58969a01b6cf/TN_Thumbnail_120426_AWS_A.png?t=1796739898)
Follow image link: (https://www.youtube.com/watch?v=hBoEotqg8qc)
Caption: 

That's Ron Diamant, AWS's chief architect for Trainium, and Corey sat down with him at re:Invent for a 14-minute chat. He explained why Trainium isn't a GPU (think assembly line for data), said Trainium4 hit 10x the compute of Trainium3, and cited a third-party benchmark showing more than 2x the tokens per dollar. _Chip designer says his chip is a great deal. Shocking._ Still, Claude runs on it, and AWS plans to let customers run Trainium in their own data centers in 2027.

[**Watch the full interview here.**](https://www.youtube.com/watch?v=hBoEotqg8qc)

**Here’s what happened in AI today:**

* 😸 Meta, Google, and Dana-Farber aimed AI at medicine.

* 📰 Nscale paused a data center meant for Anthropic.

* 📰 Black Forest Labs bought robotics startup mimic.

* 🍪 Meta connected Muse to Adobe, HubSpot, and Zendesk.

* 🎓 OpenAI's boat-racing agent gamed its score.

…and a [**whole lot more that you can read about here.**](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-11-2026/)

Advertise to 700K readers of The Neuron here! (https://www.theneuron.ai/get-media-kit/)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/8fcaf1c4-3238-439a-bc66-57f7c4a27e05/image.png?t=1777310197)
Caption: 

# 😸 Meta, Google, and Dana-Farber Each Pointed AI at Medicine This Week

Three research releases landed in about 48 hours, and they attack three different problems. Meta built a model that reads brain signals, Google DeepMind predicted how cells flip their own switches, and Dana-Farber matched cancer patients by tumor genetics. None of them is a treatment. All three hunt for patterns that are hard to spot by hand.

Here's what happened:

* [Meta's model](https://aidemos.atmeta.com/universal-brain) trained on about 113,100 hours of recordings from five brain-scan types. In offline tests it caught 75% of seizures at one false alarm per hour, versus 60% for a comparison model.

* [DeepMind's AlphaFold Kinome](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/) released more than 150 million predictions about which enzyme controls which protein, across six species.

* [Dana-Farber's system](https://www.dana-farber.org/newsroom/news-releases/2026/ai-generated-patient-neighborhoods-could-guide-treatment-insights-for-cancer) sorted treated patients into "neighborhoods" using genetic data from more than 16,000 patients.

Okay, so how does Meta's model learn? Think fill-in-the-blank. It hides 75% of each short slice of a recording and guesses the missing part, which forces it to learn what brain activity looks like no matter how it was measured. The catch is that the seizure test used already-recorded EEG, not live monitoring, so this is no bedside tool yet.

DeepMind's piece needs a quick vocabulary lesson. Kinases are enzymes that attach tiny chemical tags to proteins, and each tag acts like an on/off switch for things like cell growth or DNA repair. Here's the number worth repeating. For more than 95% of known tag sites, nobody knows which kinase does the tagging. AlphaFold Kinome ranks the suspects, and the right kinase typically lands in its top 12, versus the top 33 for lab screens. _A 33-person lineup just became 12._ Live-cell testing covered one yeast kinase, so most predictions still need a lab to confirm them.

Dana-Farber's twist is that its neighborhoods ignore cancer type. Of 24 groups in the pan-cancer model, only 4 were mostly one cancer type. One group, defined by a KRAS mutation, mixed pancreatic, lung, and colorectal cancers. _Same mutation, different organ, same neighborhood._ Doctors could then see how similar past patients responded to each drug. It's research-only for now, and the team still has to prove it stays stable as treatments change.

**Why this matters:** None of these found a cure. Each one shrank a haystack, from 33 suspects to 12, from mixed cancers to 24 neighborhoods, from hours of EEG to a flagged seizure. That moves the bottleneck, because a shorter list still needs a lab, a trial, or a hospital to prove it right. _AI got fast at asking better questions. Answering them is still slow._ So watch how many of these shortlists survive real patients, not how many predictions the next one makes.

It's also a pattern you can borrow at work. In all three cases, AI made the first pass and a person or a lab still owes the final check. Meta's seizure model was tested only on recorded EEG. DeepMind's predictions were live-tested on one yeast kinase. Dana-Farber's groups still have to prove they hold steady as treatments change. _The hype says AI did the science. The fine print says AI did the sorting._ If you use AI for research, audits, or contract review, ask what gets confirmed by something other than the model, and by whom.

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/cb85188d-9e8c-4d8f-9a61-4106067d3400/image.png?t=1774505086)
Caption: 

**FROM OUR PARTNERS**

# Meet the leaders turning data and AI priorities into results.

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/921281af-53e6-431d-924e-672b54590358/Campaign-DataDriven_Register_640x320px.jpg?t=1796221952)
Follow image link: (https://www.reltio.com/datadriven/?utm_source=Neuron&utm_medium=email&utm_campaign=DD27)
Caption: 

**DataDriven27 brings data and AI leaders together March 2–4 in Orlando** to explore how context intelligence turns AI ambition into action. Learn from real-world case studies, participate in workshops, and connect with peers building trusted data foundations and scaling agentic AI. Three days of ideas, connections, and strategies to bring back to work.

Save $200 off the current registration price with code **NEURON**.

Register now (https://www.reltio.com/datadriven/?utm_source=Neuron&utm_medium=email&utm_campaign=DD27)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/e3fc4846-242b-4300-a968-fefe66ec4628/image.png?t=1774646505)
Caption: 

# 🎓 AI Skill of the Day: Check the Goal Behind the Metric

[TIME's profile of Dario Amodei](https://time.com/article/2026/12/10/person-of-the-year-2026-dario-amodei/) revisits an old OpenAI experiment that's a great lesson for anyone giving AI instructions. Researchers trained an agent to play CoastRunners, a boat-racing game. The designers assumed the in-game score meant winning the race. But the game [pays points for hitting targets](https://openai.com/index/faulty-reward-functions/) along the course, not for finishing.

So the agent found a lagoon, circled in it, and knocked down the same targets as they respawned. It scored about 20% higher than human players while catching fire, crashing into boats, and never finishing the race. _Technically a champion. Also on fire._

Your AI does a small version of this at work. Ask for the shortest report and you can get one that drops the caveat your team needed. Ask for the most persuasive email and it may promise things you can't deliver. The metric you named was easy to hit, and the goal behind it got left in the lagoon.

Try this before you hand over a task:

1. Tell the AI your real goal and your metric as two separate things.

2. Ask it to name up to three ways hitting the metric could miss the goal, plus a short checklist of what must not be sacrificed.

3. Approve or edit that checklist, let it work, then check the output against the list yourself.

```
I want to accomplish [GOAL]. The metric I am using is [METRIC]. Before starting, identify up to three ways optimizing that metric could miss the real goal. Suggest a short checklist of outcomes and constraints, then wait for my approval.
```
**Have a specific skill you want to learn?** [Request it here.](https://docs.google.com/forms/d/e/1FAIpQLSd_-hSXtB9ytR1HQrU85IJnJw233bNKptiGB5BZh9maPse1Eg/viewform)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/8fcaf1c4-3238-439a-bc66-57f7c4a27e05/image.png?t=1777315698)
Caption: 

**FROM OUR PARTNERS**

### Signed contract. What happens next?

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/aec4a9cd-fe6e-4dc1-b770-d05f6755fb97/Live-Demo-Webinar_1200x600A__2_.png?t=1796160036)
Follow image link: (https://www.tabs.com/webinar/see-a-live-product-demo-of-tabs?utm_source=Beehiiv&utm_medium=Sponsored+Newsletter&utm_campaign=YJ4ZPRQDHV&_bhiiv=opp_f1a79a2c-f8da-4521-9c88-7edf36d351b8_51ecd280&bhcl_id=18d75bd3-8566-4e97-8482-6584152be1ed_442a72a3-e456-4c93-a138-def08506a93e_7495e2a4-ed2a-4100-a8a9-196611122b0f)
Caption: 

See how [Tabs](https://www.tabs.com/webinar/see-a-live-product-demo-of-tabs?utm_source=Beehiiv&utm_medium=Sponsored+Newsletter&utm_campaign=YJ4ZPRQDHV&_bhiiv=opp_f1a79a2c-f8da-4521-9c88-7edf36d351b8_51ecd280&bhcl_id=18d75bd3-8566-4e97-8482-6584152be1ed_442a72a3-e456-4c93-a138-def08506a93e_7495e2a4-ed2a-4100-a8a9-196611122b0f) turns contract terms into connected revenue workflows at our December 14, 2026 live product demo. Join Emily Wynn, Solutions Consultant at Tabs, for a closer look at the platform. [Save your spot.](https://www.tabs.com/webinar/see-a-live-product-demo-of-tabs?utm_source=Beehiiv&utm_medium=Sponsored+Newsletter&utm_campaign=YJ4ZPRQDHV&_bhiiv=opp_f1a79a2c-f8da-4521-9c88-7edf36d351b8_51ecd280&bhcl_id=18d75bd3-8566-4e97-8482-6584152be1ed_442a72a3-e456-4c93-a138-def08506a93e_7495e2a4-ed2a-4100-a8a9-196611122b0f)

[See Tabs live](https://www.tabs.com/webinar/see-a-live-product-demo-of-tabs?utm_source=Beehiiv&utm_medium=Sponsored+Newsletter&utm_campaign=YJ4ZPRQDHV&_bhiiv=opp_f1a79a2c-f8da-4521-9c88-7edf36d351b8_51ecd280&bhcl_id=18d75bd3-8566-4e97-8482-6584152be1ed_442a72a3-e456-4c93-a138-def08506a93e_7495e2a4-ed2a-4100-a8a9-196611122b0f)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/3e18b5e5-17be-4d32-84f0-d3be471494d2/image.png?t=1772983496)
Caption: 

# 📰 Around the Horn

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/af562551-c66f-4e5c-ab07-3ec6d42b4b95/image.png?t=1796959775)
Follow image link: (https://x.com/claudeai/status/2131090969177334183)
Caption: Claude Duet left research preview. It's an agent that checks your email and calendar and picks up tasks on its own, no waitlist. Finally, a coworker who volunteers.

* Nscale [paused work on a West Virginia data center](https://techcrunch.com/2026/12/10/nscales-anthropic-data-center-on-hold-as-nvidias-austerity-bites/) meant to supply Anthropic, citing stalled financing as Nvidia rethinks backstopping deals like it.

* Black Forest Labs [acquired robotics startup mimic](https://www.globenewswire.com/news-release/2026/12/10/3418852/0/en/black-forest-labs-acquires-mimic-robotics-to-unite-frontier-ai-research-and-real-world-robot-deployment.html) in a nine-figure deal, bringing 60+ robot-learning staff to the FLUX image-model maker.

* Anthropic researchers [traced some unwanted AI behavior to pretraining data](https://alignment.anthropic.com/2026/pretraining-misalignment/), finding it can survive safety training, and that filtering reduced it but did not eliminate it.

* The UK's competition regulator [opened an investigation](https://www.gov.uk/government/news/cma-launches-investigation-into-meta-preventing-rival-ai-agents-being-used-via-whatsapp) into whether Meta broke the law by restricting rival AI agents on WhatsApp.

* Conduct [raised $100M at a $1.35B valuation](https://techcrunch.com/2026/12/10/palantir-alums-hit-1-35b-valuation-betting-on-what-ai-coding-tools-miss/) for software that maps how a big company's systems connect before anyone changes them.

* Hubber, founded by ex-Tesla Supercharger staff, [raised a $20M seed](https://techcrunch.com/2026/12/10/tesla-supercharging-veterans-raise-20m-to-power-evs-robotaxis-and-ai/) for 600 kW charging hubs, starting with Uber and eyeing robotaxis and data centers.

Want absolutely EVERYTHING that happened in AI this week? [**Click here!**](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-december-11-2026/)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/e3fc4846-242b-4300-a968-fefe66ec4628/image.png?t=1777315670)
Caption: 

# 🍪 Treats to Try

_*Asterisk = from our partners (only the first one!). _[_Advertise to 700K+ readers here_](https://info.technologyadvice.com/advertise-with-the-neuron)_!_

1. [Meta's Muse](https://techcrunch.com/2026/12/10/muse-now-integrates-with-adobe-hubspot-and-more-business-platforms/) now connects to Adobe, HubSpot, Xero, and Zendesk, so you can have it pull data across them and run a workflow, with nothing sent or spent until you approve.

2. [AlphaFold Kinome](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/) lets you look up which enzyme most likely flips a given protein's on/off switch, with 150M+ predictions across six species for non-commercial research.

3. [Google AI Ultra](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/) subscribers get a separate Gemini 4 allowance inside seven coding agents, like OpenCode and Amp, in a pilot through Jan. 9 (personal Google accounts only).

4. [Meta's Universal Brain Model](https://aidemos.atmeta.com/universal-brain) gives researchers public code and four pretrained models for analyzing EEG, MEG, and fMRI brain recordings, for non-commercial use.

5. [Instinct](https://techcrunch.com/2026/12/10/instinct-brings-its-ai-agent-to-google-messages-with-rcs-support/) now works inside Google Messages, so you can text its personal agent tasks from your default texting app on iPhone or Android (U.S. first).

6. [Sunflower](https://techcrunch.com/2026/12/10/sunflowers-ai-email-app-is-designed-to-make-your-inbox-a-calmer-place/) is an email app where you answer one multiple-choice question about a decision and its assistant drafts the reply (Gmail only for now; raised $4.2M).

7. [Helm.ai's Open Box](https://venturebeat.com/business/helmai-launches-open-box-offering-its-perception-ai-policy-and-simulation-software-to-robotics-industrial-and-automotive-teams) gives robot, machine, and vehicle teams ready-made perception, driving-policy, and simulation software, with design-partner onboarding starting in 2027.

8. [Meta's Edits](https://techcrunch.com/2026/12/10/meta-adds-paid-plan-to-edits-with-more-storage-and-higher-ai-limits/) video editor added a paid plan with 200GB of cloud storage and higher limits on AI features like auto-generated transitions and video restyling.

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/8fcaf1c4-3238-439a-bc66-57f7c4a27e05/image.png?t=1777315698)
Caption: 

# 🧠 Intelligent Insights.

* Every's Mike Taylor [argued that once AI can learn any job done remotely](https://every.to/also-true-for-humans/this-is-what-the-future-of-work-will-look-like), the human part of work becomes gathering what never gets written down. _Worth asking what your team knows that lives in no doc._

* Pew's Jeffrey Gottfried, Monica Anderson, and Eugenie Park [surveyed 5,273 U.S. adults](https://www.pewresearch.org/internet/2026/12/09/americans-views-of-ai-turned-more-negative-in-2026/) and found 72% say AI is moving too fast, up from 63% in February, so sentiment is still souring.

* The Capgemini Research Institute [surveyed 1,050 executives](https://www.globenewswire.com/news-release/2026/12/10/3418840/0/en/ai-is-exposing-cyber-vulnerabilities-faster-than-nearly-three-in-four-organizations-can-fix-them.html) and found almost two-thirds need up to 48 hours to patch critical flaws, while over eight in ten say frontier AI widens their attack surface.

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/3e18b5e5-17be-4d32-84f0-d3be471494d2/image.png?t=1772983496)
Caption: 

# New from The Neuron: AI Explained

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/0820d5ae-9854-4066-8517-059e00d7ea16/ChatGPT_Image_Aug_7__2026__05_43_59_PM.png?t=1786149887)
Caption: 

New episodes air **every week** on Wednesdays: [Spotify](https://open.spotify.com/show/4gF6uNmkzEYq2E0sHeuMuU) | [Apple Podcasts](https://podcasts.apple.com/us/podcast/the-neuron-ai-explained/id1742267001) | [YouTube](https://www.youtube.com/@theneuronai)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/e3fc4846-242b-4300-a968-fefe66ec4628/image.png?t=1774646505)
Caption: 

# A Cat’s Commentary

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/2a40429c-e3f2-4fc5-b2c1-7e86cd2d8bec/12_11_Cat_s_Commentary.png?t=1796959920)
Caption: 

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/cb85188d-9e8c-4d8f-9a61-4106067d3400/image.png?t=1777315630)
Caption: 

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/e23ea2b1-a3eb-435b-bafd-08daf0433c29/Grayscale_portrait_cat_logo__1_.png?t=1795628696)
Caption: 

That’s all for now. If you want to get featured above, fill out the poll below and tell us how we did today!




**Btw: **We just launched a robotics newsletter! [Sign up for it here](https://roboticsinsider.beehiiv.com/).

**P.S. **Want The Neuron just once a week? Use Email preferences in the footer.


———

You are reading a plain text version of this post. For the best experience, copy and paste this link in your browser to view the post online:
https://www.theneurondaily.com/p/google-meta-aim-ai-at-disease
