---
source: gmail
newsletter: "the-neuron"
message_id: "1a2120bf986de8d5"
thread_id: "1a2120bf986de8d5"
subject: "😺 Google's easy exam still trips top AI"
from: "The Neuron <theneuron@newsletter.theneurondaily.com>"
date: "Wed, 25 Nov 2026 09:31:43 +0000 (UTC)"
ingested: 2026-11-30
sha256: b577817961fb443eb6772ef07c9e6589b17232b4fb9e7d40b1e122f2e8f08df2
---
View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/d2b1c0b0-5c69-4e10-bf3c-d21514b3bc85/AI_s_Consistency_Exam.png?t=1795586066)
Caption: 

Welcome, humans.

So apparently Google told every AI agent that wants into your Gmail to use the front door from now on. Google [made its Workspace MCP servers and command-line tool generally available](https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html), and starting February 1, 2027, agents must reach Workspace data through them instead of calling Google's regular APIs directly.

Translation. MCP (Model Context Protocol) is a standard plug that lets an AI agent talk to an app, and these servers cover Gmail, Drive, Docs, Sheets, Slides, Calendar, Chat, and Tasks. Going through that door lets admins see what each agent does, require a human thumbs-up for risky actions, and keep an audit log. Google's post doesn't say how it will enforce the deadline.

_Your inbox finally has a bouncer, and the bouncer keeps receipts._

**Here’s what happened in AI today:**

* 😸 DeepMind launched a test for consistent AI answers

* 📰 Anthropic and OpenAI staff doubt unreleased models are safe

* 📰 OpenAI's GPT-6.2 designed lab-tested protein binders

* 🍪 Claude artifacts now install as desktop apps

* 🧠 GPT-6.2 Astra identified an 1808 sketchbook's artist

... and a [**whole lot more that you can read about here.**](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-november-25-2026/)

Advertise to 700K readers of The Neuron here! (https://www.theneuron.ai/get-media-kit/)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/8fcaf1c4-3238-439a-bc66-57f7c4a27e05/image.png?t=1777310197)
Caption: 

# 😸 DeepMind built an exam that checks if AI gets easy questions right every time

Google DeepMind launched [Humanity's First Exam](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/humanitys-first-exam/), a test of 544 everyday questions for AI models. The name winks at Humanity's Last Exam, a famously brutal benchmark (a standardized test for AI). This one goes the other direction.

Instead of asking whether a model can crack one impossible problem, it asks whether the model gets an easy problem right every time. The test checks each task plus slight variations of it. _Think of the coworker who nails a spreadsheet on Monday and fumbles the same one on Tuesday. Smart, sure. Reliable, no._

Here's a sample. One prompt shows a neon sign and asks for the color of the third letter in each word, separated by semicolons. The correct answer is green; yellow; white; blue; blue. You could do that in seconds. Doing it correctly across every tweaked version is the actual test.

Here's what's in it:

* 544 prompts covering text and images, grouped into sets of four related questions across 20 foundational capabilities

* Tasks like counting objects, naming colors and symbols, tracking positions, basic arithmetic, following strict formatting, and spotting false premises (a trick question built on something untrue)

* A [live leaderboard](https://www.kaggle.com/benchmarks/deepmind/hfe) on Kaggle (a site where data scientists compete and share datasets)

* A three-week Kaggle contest through December 15, where anyone can submit everyday questions that current models still get wrong

DeepMind says frontier models made significant progress on the exam over the last six months, but the scoring is harsh. A model has to get all four versions of a question right, and one slip across 16 tries fails the whole set. Reported launch scores on that strict test put OpenAI's GPT-6.2 Astra first at 90.7%, then GPT-6.2 Sol at 87.5% and Gemini 4 Neon at 85.6%. On a single try, top models reach roughly 95% to 98%. _Easy questions, and the best score is still barely an A-minus._

**Our take:** Simple here means the stuff a kid can do without thinking. Counting the objects in a photo, naming a color, tracking where something moved, adding two numbers, following an exact format, or catching a trick question built on something untrue. Those skills sit inside nearly every everyday request, like asking AI to total a receipt from a photo.

That's why this exam matters for the casual user. They ask quick questions, trust the answer, and rarely double-check. A model that aces expert math but miscounts the items on a shelf will burn them the moment they stop paying attention. DeepMind's technical report reportedly traced 73% of wrong answers to visual perception, so photo questions are the soft spot. The contest through December 15 invites people to submit the everyday questions models still miss.

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/cb85188d-9e8c-4d8f-9a61-4106067d3400/image.png?t=1774505086)
Caption: 

**FROM OUR PARTNERS**

### Wispr Flow Notetaker is now on iPhone

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/96cf583d-1511-4f01-b6ca-a000d6e2aa02/image-1795111152116.png?t=1795111275)
Follow image link: (https://wisprflow.ai/notetaker?utm_source=beehiiv&utm_medium=newsletter&utm_campaign=2026-11-beehiiv&utm_term=ntip_s1_q4&utm_content=YJ4ZPRQDHV&_bhiiv=opp_3fc2760a-342d-423b-bda4-9e3879f5eb95_e9604cee&bhcl_id=3dfab857-d45f-407d-a2f0-b0acc950ed4a_442a72a3-e456-4c93-a138-def08506a93e_7495e2a4-ed2a-4100-a8a9-196611122b0f)
Caption: 

Record in-person conversations and get a clean summary and transcript afterward. [Notetaker](https://wisprflow.ai/notetaker?utm_source=beehiiv&utm_medium=newsletter&utm_campaign=2026-11-beehiiv&utm_term=ntip_s1_q4&utm_content=YJ4ZPRQDHV&_bhiiv=opp_3fc2760a-342d-423b-bda4-9e3879f5eb95_e9604cee&bhcl_id=3dfab857-d45f-407d-a2f0-b0acc950ed4a_442a72a3-e456-4c93-a138-def08506a93e_7495e2a4-ed2a-4100-a8a9-196611122b0f) keeps recording even with your phone locked.

[Get it on iPhone](https://wisprflow.ai/notetaker?utm_source=beehiiv&utm_medium=newsletter&utm_campaign=2026-11-beehiiv&utm_term=ntip_s1_q4&utm_content=YJ4ZPRQDHV&_bhiiv=opp_3fc2760a-342d-423b-bda4-9e3879f5eb95_e9604cee&bhcl_id=3dfab857-d45f-407d-a2f0-b0acc950ed4a_442a72a3-e456-4c93-a138-def08506a93e_7495e2a4-ed2a-4100-a8a9-196611122b0f)





View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/e3fc4846-242b-4300-a968-fefe66ec4628/image.png?t=1774646505)
Caption: 

# 🎓 AI Skill of the Day: Make your own call before the AI does

Ever notice how a polished AI answer turns into your answer by the time you finish reading it? Researchers Hüseyin Hussein Keke, Daniel Eisenhardt, and Christian Meske [tested a fix](https://arxiv.org/abs/2611.09269) in a study of 130 people solving problems. Some people committed to their own answer first and only then saw the AI's input.

That group made better decisions than people who got AI help right away or no AI help at all. They also used the AI's prompts more. The idea is that a mismatch between your answer and the AI's forces a second, slower look. _Disagreement is annoying. Annoying is useful._ It's one experiment, so treat it as a promising nudge and not a law.

Here's our adaptation for a low-stakes decision:

1. Write your answer and one reason in a notes app before you open the chat.

2. Ask the AI for its own recommendation, without sharing yours.

3. Wherever the two differ, paste in yours and ask for the strongest case against it.

```
Here is my call and my reason: [your answer + reason]. Make the strongest case against it, then list the facts I should verify before I decide.
```
**Have a specific skill you want to learn?** [Request it here.](https://docs.google.com/forms/d/e/1FAIpQLSd_-hSXtB9ytR1HQrU85IJnJw233bNKptiGB5BZh9maPse1Eg/viewform)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/8fcaf1c4-3238-439a-bc66-57f7c4a27e05/image.png?t=1777315698)
Caption: 

**FROM OUR PARTNERS**

### Attio is the #1 fastest-growing CRM on Brex and Ramp.

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/6c1ef7f5-3085-4245-aa68-46395f82cfc3/Fastest_Growing_Lander_Nov_26_-_Secondary_CPC.png?t=1793724553)
Follow image link: (https://attio.com/?utm_source=beehiiv&utm_medium=newsletter-sponsorship&utm_campaign=beehiiv-Y26&utm_content=YJ4ZPRQDHV&_bhiiv=opp_23b70704-11d4-4204-9983-582ce1e2ca45_7395cee5&bhcl_id=34e626ad-87fe-4bd1-8a12-95d54bdf90cf_442a72a3-e456-4c93-a138-def08506a93e_7495e2a4-ed2a-4100-a8a9-196611122b0f)
Caption: 

Built for the most ambitious companies in GTM, [Attio](https://attio.com/?utm_source=beehiiv&utm_medium=newsletter-sponsorship&utm_campaign=beehiiv-Y26&utm_content=YJ4ZPRQDHV&_bhiiv=opp_23b70704-11d4-4204-9983-582ce1e2ca45_7395cee5&bhcl_id=34e626ad-87fe-4bd1-8a12-95d54bdf90cf_442a72a3-e456-4c93-a138-def08506a93e_7495e2a4-ed2a-4100-a8a9-196611122b0f) is an end to end revenue platform that allows teams to run multiple plays across different revenue motions and lifecycles.

Teams at the frontier are already building on it: Granola, turbopuffer, Modal, and many many more.

[Start building on Attio.](https://attio.com/?utm_source=beehiiv&utm_medium=newsletter-sponsorship&utm_campaign=beehiiv-Y26&utm_content=YJ4ZPRQDHV&_bhiiv=opp_23b70704-11d4-4204-9983-582ce1e2ca45_7395cee5&bhcl_id=34e626ad-87fe-4bd1-8a12-95d54bdf90cf_442a72a3-e456-4c93-a138-def08506a93e_7495e2a4-ed2a-4100-a8a9-196611122b0f)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/3e18b5e5-17be-4d32-84f0-d3be471494d2/image.png?t=1772983496)
Caption: 

# 📰 Around the Horn

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/8e532c10-78dd-4eb8-8d53-b02d249aa4bc/image.png?t=1795586581)
Follow image link: (https://x.com/Stefan_3D_AI/status/2125143321098264592)
Caption: Stefan 3D AI says $6,528 worth of Claude Fable 5.2 tokens built this entire fantasy RPG in one week. Five races, 16 quests, and six mounts you can glide around on. $6,528 sounds like a lot until you remember a game like this normally takes a studio months and a payroll.

* Axios [reported](https://www.axios.com/2026/11/24/anthropic-openai-unreleased-ai-safety-risks) that more than two dozen sources say many Anthropic and OpenAI staff doubt their strongest unreleased models can ship safely, though nothing is decided.

* OpenAI [reported in a preprint](https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities/) that GPT-6.2 designed protein shapes, and 35 of 322 tested candidates bound their targets in lab tests, though specialized tools helped filter them.

* At least 42 states and D.C. [challenged](https://www.forth.news/lists/ctoag/ChMsaiHq6D4FjgvfU1hPA) Character.AI's bankruptcy auction, which would sell chat histories from more than 21M U.S. accounts, including 2.1M belonging to minors.

* Axios [reported](https://www.axios.com/2026/11/24/the-new-normal-ai-bugs-causing-tech-outages) that security experts expect rushed patching of AI-discovered bugs to raise the risk of service outages.

* Google's Threat Intelligence Group [reported its first sighting](https://www.techrepublic.com/article/news-google-autonomous-ai-cyberattacks/) of attackers using AI to both find and exploit software flaws with no human involved.

* The volunteer Leonida project, which used AI coding tools to port leaked GTA 6 code to PC, [lost its GitHub page](https://decrypt.co/383860/gta-6-pc-ports-nuked-just-days-before-devs-expected-it-to-be-playable) and Discord servers, though the cause is unconfirmed.

Want absolutely EVERYTHING that happened in AI this week? [**Click here!**](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-november-25-2026/)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/e3fc4846-242b-4300-a968-fefe66ec4628/image.png?t=1777315670)
Caption: 

# 🍪 Treats to Try

_*Asterisk = from our partners (only the first one!). _[_Advertise to 700K+ readers here_](https://info.technologyadvice.com/advertise-with-the-neuron)_!_

1. Why Successful AI Pilots Still Struggle to Reach Enterprise Scale. [Read more](https://www.eweek.com/sponsored/why-successful-ai-pilots-still-struggle-to-reach-enterprise-scale/)

2. [Google Workspace's MCP servers and CLI](https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html) are now generally available, so your agents can reach Gmail, Drive, Docs, Sheets, Calendar, and more through one managed connection.

3. [Claude artifacts](https://claude.com/resources/articles/install-as-app) now install as Mac and Windows desktop apps, so a tool you built in chat gets its own icon and window (beta, and Enterprise owners must enable it).

4. [Meta's Muse](https://about.fb.com/news/2026/11/introducing-muse-in-the-uk-a-personal-ai-agent-you-control/) opened to UK adults 18 and over, where it can shop at Currys, book Trainline or easyJet trips, and asks before it buys anything.

5. [Baidu's ERNIE 5.5 Flash Preview](https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview) released downloadable weights under an Apache 2.0 license, so you can run a 1M-token-context model yourself, though Baidu calls it an unfinished checkpoint.

6. [SenseNova U1.6](https://sensetime.com/cn/news/sensenova-u1-6-open-source-20261124-1152) is an open 8B image model that checks its own picture against your prompt and redraws garbled or misspelled text.

7. [Cognition's SWE-2.1](https://www.orcarouter.ai/blog/cognition-swe-2-1-release) is the new default coding model in Devin Desktop, Cloud, and CLI, and Cognition says it scores 50.0% on Terminal-Bench 4.1, up from 24.2%.

8. [Fleetify](https://www.producthunt.com/products/fleetify) is an open-source desktop app that runs several coding agents side by side, each in its own git worktree so their changes never collide.

9. [Almma's PII Guard](https://chromewebstore.google.com/detail/almma%E2%80%99s-pii-guard/cpfhfjdklpkbggehpopogciifckfempn) is a Chrome extension that flags names, emails, and ID numbers in your Claude chat box before you hit send, then swaps in placeholders.

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/8fcaf1c4-3238-439a-bc66-57f7c4a27e05/image.png?t=1777315698)
Caption: 

# 🧠 Midweek Wisdom

* Mark Humphries [showed](https://generativehistory.substack.com/p/gpt-62-astra-solves-a-historical) that GPT-6.2 Astra ruled out both artists he suggested for an 1808 sketchbook and found the real one, but he still ordered the journals to confirm it by handwriting. AI can fix your wrong starting assumption, which is a real gift, but it hands you a lead, not a verdict, so check the proof before you repeat it.

* Fabrizio Dell'Acqua and coauthors [found](https://www.raffaellasadun.com/papers/dellacqua-et-al-2026-cybernetic-teammate.pdf) in a P&G experiment that AI improved ideas but not the choosing, as teams picked their best idea about 37% of the time versus roughly 50% without it. More good options make picking harder, so slow down at the choosing step, because that part is still your job.

* Anthropic's Erik Schluntz and Barry Zhang [wrote](https://www.anthropic.com/research/building-effective-agents) that many tasks need only one well-prompted AI call, because agents trade speed and cost for performance, so add complexity only when it pays off. That applies to anyone's AI setup, not only developers, so try one good prompt before you build a fancy multi-step workflow.

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/3e18b5e5-17be-4d32-84f0-d3be471494d2/image.png?t=1772983496)
Caption: 

# New from The Neuron: AI Explained

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/0820d5ae-9854-4066-8517-059e00d7ea16/ChatGPT_Image_Aug_7__2026__05_43_59_PM.png?t=1786149887)
Caption: 

New episodes air **every week** on Wednesdays: [Spotify](https://open.spotify.com/show/4gF6uNmkzEYq2E0sHeuMuU) | [Apple Podcasts](https://podcasts.apple.com/us/podcast/the-neuron-ai-explained/id1742267001) | [YouTube](https://www.youtube.com/@theneuronai)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/e3fc4846-242b-4300-a968-fefe66ec4628/image.png?t=1774646505)
Caption: 

# A Cat’s Commentary

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/9dec5548-6fb2-4fdf-8bf0-8e459b9c944a/3.png?t=1795586798)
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
https://www.theneurondaily.com/p/deepmind-s-new-ai-exam
