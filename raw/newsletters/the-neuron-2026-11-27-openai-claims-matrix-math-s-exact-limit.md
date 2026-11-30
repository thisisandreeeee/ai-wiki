---
source: gmail
newsletter: "the-neuron"
message_id: "1a21c9074f077d61"
thread_id: "1a21c9074f077d61"
subject: "😺 OpenAI claims matrix math's exact limit"
from: "The Neuron <theneuron@newsletter.theneurondaily.com>"
date: "Fri, 27 Nov 2026 10:32:35 +0000 (UTC)"
ingested: 2026-11-30
sha256: 27f3f03da0a53996d6940a108046555aef76311efbbb41c1d7bfafd7428d5f0e
---
View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/5db20448-5fbf-4efb-9dce-35f45be41f46/Ollie_s_AI_Math_Speed_Limit.png?t=1795747657)
Caption: 

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/2c0bc72a-8b20-4413-ba96-cc8c7bb77918/In_partnership_of_ahrefs.png?t=1795615632)
Follow image link: (https://ahrefs.com/free?utm_source=neuron&utm_medium=newsletter&utm_campaign=partnerships)
Caption: 

Welcome, humans.

Somebody finally built a way to yell at Claude Code without making a sound. Lip Dictation is a prototype plugin that [reads your lips through your Mac's webcam](https://github.com/batanus/lip-dictation). You click record, silently mouth a prompt, click stop, and the text lands in the prompt box. Nothing sends until you hit Enter, which is a relief if you've ever mouthed something rude at a failing build.

It all runs locally. A small lip-reading model does the work on your Mac. It was trained on thousands of hours of video of people talking, and the author says no audio is recorded and no video leaves your machine.

The catch is accuracy. The author reports about 80% on spoken TED talks, and silent mouthing at a laptop camera scores lower. Tech words are a weak spot too, since TED speakers rarely discuss refactoring code. _Your first "deploy to production" may come out as a very different sentence._

**Here’s what happened in AI today:**

* 😸 OpenAI claimed it found the exact speed limit for matrix multiplication.

* 📰 Nvidia reportedly paused server shipments to four Southeast Asian countries.

* 📰 A UK investigation found undisclosed AI use in at least 25 court cases.

* 🍪 DeepL launched Aure v2, a voice translator with half the lag.

* 🎓 Test what an AI revision quietly deleted.

…and a [**whole lot more that you can read about here.**](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-november-27-2026/)

Advertise to 700K readers of The Neuron here! (https://www.theneuron.ai/get-media-kit/)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/8fcaf1c4-3238-439a-bc66-57f7c4a27e05/image.png?t=1777310197)
Caption: 

# 😸 OpenAI Claims It Found the Speed Limit for the Math Behind Every AI Model

OpenAI [posted a preprint](https://github.com/openai/math/blob/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/README.md) on November 24 claiming it pinned down the exact speed limit for multiplying matrices, the giant grids of numbers that AI models run on. If it holds up, a decades-old question in computer science got an answer.

Here's the idea. Multiplying two matrices the school way takes about n³ steps, so doubling the grid size means **eight times the work**. Smarter methods shrink that exponent, and the floor is 2, since you at least have to read every number. The record sat near 2.371 until OpenAI's September paper claimed under 2.258, then an October preprint claimed 2.25 was reachable. _Every layer of ChatGPT, Claude, and Gemini is mostly this math, so this is the nerdiest possible way to move a GPU bill._

The November paper adds the missing half. OpenAI claims **no formal arithmetic circuit**, meaning a recipe built from basic adds and multiplies, can multiply n by n matrices with fewer than roughly n^(9/4)/2 multiplications or divisions. When the best method and the proof that nothing faster exists land on the same number, the answer is exact. That number is 9/4, or 2.25.

[Scott Aaronson](https://scottaaronson.blog/?p=10379), who credits OpenAI's models with the work, called it shocking that the answer is a clean fraction and that AI could prove a lower bound like this at all. Still, "proof" is carrying a lot of weight here. Here's where things stand:

* Outside mathematicians have already [posted their own write-ups](https://arxiv.org/pdf/2610.28627) of the October half, the "2.25 is reachable" part.

* The new lower bound is a 111-page preprint, and [one write-up found](https://dev.to/axrisi/openais-claim-that-the-matrix-multiplication-exponent-is-exactly-94-and-what-has-been-checked-398j) no named expert review as of November 25.

**Why this matters:** Nothing here makes your chatbot faster tomorrow, since the results are about enormous matrices and OpenAI claims no practical speedup. The real story is the pace. AI is producing research-level math faster than experts can check it, and Aaronson expects it could take years to understand the solutions. Even the machine check is narrower than the headline, because the Lean files (code a computer can check line by line) cover only the division-free case. So before you build on any AI result, check what was verified and what was only claimed.

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/cb85188d-9e8c-4d8f-9a61-4106067d3400/image.png?t=1774505086)
Caption: 

**FROM OUR PARTNERS**

# Built a website and wondering why nobody's finding it? 

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/f1da991f-30ec-4846-9d57-b1938f3524bf/600x300.png?t=1795615759)
Follow image link: (https://ahrefs.com/free?utm_source=neuron&utm_medium=newsletter&utm_campaign=partnerships)
Caption: 

Ahrefs can tell you, for free. Ahrefs Free is a standalone account for your own sites: no credit card, no expiry date, no trial countdown. Run a Site Audit to catch 170+ issues, see every keyword you already rank for, and track visits from Google and AI assistants. Everything you need to grow your visibility, at [ahrefs.com/free](http://ahrefs.com/free).

Get Ahrefs Free → (https://ahrefs.com/free?utm_source=neuron&utm_medium=newsletter&utm_campaign=partnerships)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/e3fc4846-242b-4300-a968-fefe66ec4628/image.png?t=1774646505)
Caption: 

# 🎓 AI Skill of the Day: Check What an AI Fix Quietly Deleted

Together AI [taught an open model to translate Lao](https://www.together.ai/blog/distilling-kimi-into-qwen) and learned a lesson worth stealing. The model, Qwen3.8-27B, kept answering Lao requests in Thai. The team trained it on Lao examples, and in one early run its Lao jumped from 6.7 to 43.3 on a translation-quality score while its Thai crashed from 46.7 to 11.7. Fixing one language had wiped out the other.

The fix was mixing in about 1,000 Thai translations from a stronger model, Kimi-K3.1-Pro, alongside the Lao ones. After that, Lao reached 44.3 and Thai held at 47.8, close to the stronger model's 47.5 and 49.9.

You can run the same check on your own work whenever you ask an AI to fix one thing, like a contract clause, a report section, or a prompt you reuse. A revised contract can fix the payment terms and quietly drop the cancellation terms. _The new version can look better and still be worse._ Here's the workflow:

1. Before you ask for any change, write a short must-keep list of the things the output has to keep doing.

2. Ask for the one change, and save the original.

3. Paste both versions plus your list into this prompt:

```
Here are the original and revised versions, plus my must-keep list: [list]. Compare them. Identify what changed, what disappeared, and any must-keep item that is no longer satisfied. Quote the relevant passages and flag anything you cannot verify.
```
4. Check every flagged passage yourself before you use the revision.

_Keep whichever version passes. The rewrite that felt nicer but dropped a clause goes in the bin._

**Have a specific skill you want to learn?** [Request it here.](https://docs.google.com/forms/d/e/1FAIpQLSd_-hSXtB9ytR1HQrU85IJnJw233bNKptiGB5BZh9maPse1Eg/viewform)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/8fcaf1c4-3238-439a-bc66-57f7c4a27e05/image.png?t=1777315698)
Caption: 

**FROM OUR PARTNERS**

### For product teams moving at AI speed.

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/0271c8c2-322a-4678-8419-7b1659869755/Screenshot_2026-09-16_at_8.15.09_PM.png?t=1789614914)
Follow image link: (https://www.atlassian.com/software/jira/product-discovery?utm_source=beehiiv_YJ4ZPRQDHV&utm_medium=newsletters&utm_campaign=P%3Ajpd%7CO%3Appm%7CV%3Abeehiiv%7CG%3Aus%7CL%3Aen%7CF%3Aaware%7CT%3Apropecting%7CZ%3Anewsletter%7CI%3Aimc-jpd-ai%7CA%3Aimage%7CD%3Aalld&utm_content=P%3Ajpd%7CO%3Appm%7CV%3Abeehiiv%7CG%3Aus%7CL%3Aen%7CF%3Aaware%7CT%3Apropecting%7CZ%3Anewsletter%7CI%3Aimc-jpd%7CA%3Aimage%7CD%3Aalld%7CU%3Acombined_image-core-brand-default-secondary-1200x600-na-na-aispeed&_bhiiv=opp_a118d873-8b71-4cba-aefa-09c43ef835bd_eda13fe2&bhcl_id=6f9b572b-f2fa-4d2b-8b8d-565587db5308_442a72a3-e456-4c93-a138-def08506a93e_7495e2a4-ed2a-4100-a8a9-196611122b0f)
Caption: 

AI makes it easier to ship anything, even bad ideas. The hard part is knowing which ideas are worth building.

[Jira Product Discovery](https://www.atlassian.com/software/jira/product-discovery?utm_source=beehiiv_YJ4ZPRQDHV&utm_medium=newsletters&utm_campaign=P%3Ajpd%7CO%3Appm%7CV%3Abeehiiv%7CG%3Aus%7CL%3Aen%7CF%3Aaware%7CT%3Apropecting%7CZ%3Anewsletter%7CI%3Aimc-jpd-ai%7CA%3Aimage%7CD%3Aalld&utm_content=P%3Ajpd%7CO%3Appm%7CV%3Abeehiiv%7CG%3Aus%7CL%3Aen%7CF%3Aaware%7CT%3Apropecting%7CZ%3Anewsletter%7CI%3Aimc-jpd%7CA%3Aimage%7CD%3Aalld%7CU%3Acombined_image-core-brand-default-secondary-1200x600-na-na-aispeed&_bhiiv=opp_a118d873-8b71-4cba-aefa-09c43ef835bd_eda13fe2&bhcl_id=6f9b572b-f2fa-4d2b-8b8d-565587db5308_442a72a3-e456-4c93-a138-def08506a93e_7495e2a4-ed2a-4100-a8a9-196611122b0f) brings your ideas, customer insights, and priorities into one place, so your team can decide what to ship and move forward with confidence.

Capture ideas, prioritize with evidence, and build living roadmaps your team can rally around—all while staying connected to delivery in Jira, so everyone can see what’s being built and why.

Better product decisions in the AI era.

[_Try Jira Product Discovery_](https://www.atlassian.com/software/jira/product-discovery?utm_source=beehiiv_YJ4ZPRQDHV&utm_medium=newsletters&utm_campaign=P%3Ajpd%7CO%3Appm%7CV%3Abeehiiv%7CG%3Aus%7CL%3Aen%7CF%3Aaware%7CT%3Apropecting%7CZ%3Anewsletter%7CI%3Aimc-jpd-ai%7CA%3Aimage%7CD%3Aalld&utm_content=P%3Ajpd%7CO%3Appm%7CV%3Abeehiiv%7CG%3Aus%7CL%3Aen%7CF%3Aaware%7CT%3Apropecting%7CZ%3Anewsletter%7CI%3Aimc-jpd%7CA%3Aimage%7CD%3Aalld%7CU%3Acombined_image-core-brand-default-secondary-1200x600-na-na-aispeed&_bhiiv=opp_a118d873-8b71-4cba-aefa-09c43ef835bd_eda13fe2&bhcl_id=6f9b572b-f2fa-4d2b-8b8d-565587db5308_442a72a3-e456-4c93-a138-def08506a93e_7495e2a4-ed2a-4100-a8a9-196611122b0f)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/3e18b5e5-17be-4d32-84f0-d3be471494d2/image.png?t=1772983496)
Caption: 

# 📰 Around the Horn

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/2d5addc8-23dc-4513-930a-2113faa1fd3f/image.png?t=1795749276)
Follow image link: (https://x.com/theinformation/status/2125975388496994411)
Caption: Cyber could be OpenAI's next coding. Sarah Friar says the $300B+ market estimates undersell it, but The Information says the roadmap is still blurry.

* Nvidia [told partners to halt shipments](https://the-decoder.com/nvidia-halts-server-shipments-to-malaysia-singapore-thailand-and-indonesia-after-tighter-us-export-controls/) of servers to Malaysia, Singapore, Thailand, and Indonesia after tighter US export controls, the Financial Times reported.

* Z.AI [fell behind its GLM-5.5 launch](https://www.livemint.com/technology/us-chip-curbs-distillation-crackdown-threaten-chinese-ai-model-development-sources-say/amp-11795677620277.html), and Moonshot said its gap between major releases could double if it loses overseas computing access, Reuters reported.

* Dragos researcher HD Moore [named MiniMax in a study](https://www.livemint.com/technology/data-from-chinese-ai-firm-minimax-accessed-by-unidentified-parties-researcher-says-11795673767961.html) where private links embedded in AI requests were opened by unidentified parties, Reuters reported.

* The Bureau of Investigative Journalism [found undisclosed AI use](https://www.theguardian.com/technology/2026/nov/26/dozens-of-court-cases-in-england-and-wales-affected-by-undisclosed-ai-use-in-2026) in at least 25 court cases in England and Wales, including invented case law and nonexistent statutes.

* Huawei researchers [scheduled a memory-chip paper](https://news.sbs.co.kr/english/endPagePrintPopup.do?news_id=N1008865098) for a February conference, claiming twice the data pin density of South Korean rivals' high-bandwidth memory, though it's unclear how much has been built, Bloomberg reported.

* Robotera [said 45 humanoid robots](https://ehangzhou.gov.cn/2026-11/26/c_299807.htm) were working on parcel feeding at a China Post facility in Hangzhou, with throughput improving during the pilot.

Want absolutely EVERYTHING that happened in AI this week? [**Click here!**](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-november-27-2026/)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/e3fc4846-242b-4300-a968-fefe66ec4628/image.png?t=1777315670)
Caption: 

# 🍪 Treats to Try

_*Asterisk = from our partners (only the first one!). _[_Advertise to 700K+ readers here_](https://info.technologyadvice.com/advertise-with-the-neuron)_!_

1. [DeepL's Aure v2](https://www.deepl.com/en/press-release/aure-v2) translates your speech straight into another language's speech in one step, with half the delay of the old model (English, German, French, Spanish, Japanese, and Korean, for existing DeepL Voice customers).

2. [Lip Dictation](https://github.com/batanus/lip-dictation) turns silently mouthed words into a Claude Code prompt using a lip-reading model on your Mac, so check the text before sending because it's a prototype that makes mistakes—free to try.

3. [Hub](https://www.producthunt.com/products/hub-20) sends goals from your browser or Telegram to Claude Code and Codex agents and only pings you for decisions (they run without permission prompts, so treat it like a terminal)—free and open source.

4. [QA.tech MCP](https://www.producthunt.com/products/qa-tech) gives coding agents like Claude Code or Cursor a testing sidekick that clicks through your app in a real browser and reports what broke—free options, with a promo code through Dec 9.

5. [Bifura](https://www.producthunt.com/products/bifura) shows you what AI crawlers actually read on your website and lets you test fixes in a sandbox before you publish—free readiness score, no account needed.

6. [Patram 1.5](https://huggingface.co/bharatgenai/Patram1.5-7B) reads document images like scans, forms, tables, and charts directly, with no separate text-extraction step, and the open weights are free under Apache 2.0 (you need a free Hugging Face login).

7. [GigaChat 4](https://www.unite.ai/gigachat-4-debuts-with-1m-token-context-and-two-model-sizes/) gives developers downloadable models in two sizes (708B and 37B parameters) that can read about 1M tokens at once, with the big one free for commercial use under an MIT license.

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/8fcaf1c4-3238-439a-bc66-57f7c4a27e05/image.png?t=1777315698)
Caption: 

# 💡 Intelligent Insights.

* [Statista CEO Marc Berg](https://thenextweb.com/news/marc-berg-statista-ai-crawlers-data-tnw-podcast) told The Next Web's Cristian Dina that Statista put most of its data behind a registration wall to block AI crawlers. Search traffic fell from about 35 million monthly users to about 8 million. His bet is that as AI models get more alike, fresh, traceable, proprietary data is the one thing left worth charging for.

* Historian [Mark Humphries](https://generativehistory.substack.com/p/gpt-62-astra-solves-a-historical) reported that GPT-6.2 Astra identified the creator of an anonymous 1808 sketchbook at Yale's Beinecke Library in about 22 minutes by surfacing an obscure archival diary entry. He expects historians to face a crisis of confidence as AI does research humans can't, though he argues human interpretation is still what produces history.

* [i-SCOOP's Tom Cuylaerts](https://www.i-scoop.eu/benedict-evans-ai-questions/) summarized Benedict Evans' new "AI Questions" deck, which argues that an AI license for every employee spreads the tech without changing how a company works. Spreadsheets and browsers did the same, and real change came later from systems rebuilt around the tool. Today about 45% of US workers use generative AI at work, but fewer than 15% use it daily.

* [Simon Willison](https://simonwillison.net/2026/Nov/24/llm-inflection-points/) argued in a keynote that the past year held three capability jumps. First came reliable coding agents in late 2025, then models that solve problems by sheer persistence this summer, then models that handle 3D and game design this fall. His takeaway is that if you can clearly describe the software you want, a frontier model can now build it.

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/3e18b5e5-17be-4d32-84f0-d3be471494d2/image.png?t=1772983496)
Caption: 

# New from The Neuron: AI Explained

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/0820d5ae-9854-4066-8517-059e00d7ea16/ChatGPT_Image_Aug_7__2026__05_43_59_PM.png?t=1786149887)
Caption: 

New episodes air **every week** on Wednesdays: [Spotify](https://open.spotify.com/show/4gF6uNmkzEYq2E0sHeuMuU) | [Apple Podcasts](https://podcasts.apple.com/us/podcast/the-neuron-ai-explained/id1742267001) | [YouTube](https://www.youtube.com/@theneuronai)

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/e3fc4846-242b-4300-a968-fefe66ec4628/image.png?t=1774646505)
Caption: 

# A Cat’s Commentary

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/d4f01a67-d1ad-4c51-80fe-2ae518345c3a/2.png?t=1795750006)
Caption: We genuinely get this comment like 1-2x a week; thanks Mark! lol

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/cb85188d-9e8c-4d8f-9a61-4106067d3400/image.png?t=1777315630)
Caption: 

View image: (https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/e23ea2b1-a3eb-435b-bafd-08daf0433c29/Grayscale_portrait_cat_logo__1_.png?t=1795628696)
Caption: 

That’s all for now. If you want to get featured above, fill out the poll below and tell us how we did today!




**Btw: **We just launched a robotics newsletter! [Sign up for it here](https://roboticsinsider.beehiiv.com/).

**P.S. **Love the newsletter, but only want to get it once per week? Don’t unsubscribe—[update your preferences here](https://www.theneurondaily.com/subscribe/f5596641-9099-4045-9641-731cd9fdcf90/preferences).


———

You are reading a plain text version of this post. For the best experience, copy and paste this link in your browser to view the post online:
https://www.theneurondaily.com/p/november-27-friday
