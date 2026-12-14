---
source: gmail
newsletter: "data-science-weekly"
message_id: "1a2622dc2be3e7fe"
thread_id: "1a2622dc2be3e7fe"
subject: "Data Science Weekly - Issue 681"
from: "Data Science Weekly Newsletter <datascienceweekly@substack.com>"
date: "Thu, 10 Dec 2026 22:57:54 +0000"
ingested: 2026-12-14
sha256: 68fcaa7f2277a1ebba5863eefceb8a66ac86be77abe763b849a512e58eda1ad3
---
View this post on the web at https://datascienceweekly.substack.com/p/data-science-weekly-issue-681

Issue #681
Dec 10, 2026
Hello!
Every week, we write this email to share links we think are worth sharing in the Data Science, ML, AI, Data Visualization, and ML/Data Engineering worlds.
Now…let’s dive into this week's interesting links.
Editor's Picks
What’s going on here, with this human? [ https://substack.com/redirect/c4226b21-a1a0-467b-8a20-5855cbaec52c?j=eyJ1IjoiMWxucmoifQ.TOO4JddZ2aOkng20GMCR3ePCcghfMgNuGHoEYV3w1tc ]
My goal in this essay is to help others make better decisions on a potential hire, business partner, or even life partner as quickly and as accurately as possible.  It’s made up of suggested action steps and some of the ruminations that underlie them. At the end I include my own assessment of different personality assessments and some of my go-to interview and reference questions…
Fingerprinting Chess Players by Their Move Timings [ https://substack.com/redirect/c7635d69-8dc8-40cf-bc9d-7fad44363a6c?j=eyJ1IjoiMWxucmoifQ.TOO4JddZ2aOkng20GMCR3ePCcghfMgNuGHoEYV3w1tc ]
There are many ways to fingerprint human behavior, and I was curious to what extent chess moves could betray a person’s identity. While training a small model to learn more about this area of chess research, I was surprised at the amount of signal that comes from the chess clock. And so I took ahold of this “move timings” thread and gave it a good pull.
During my adventures here, I discovered what appear to be three novel facts:
Titled chess players (GM, IM, etc., who are hard to fingerprint in general) can be identified by their move timings alone with a 34.1% chance.
Tilt (playing differently/worse after a loss) is visible in the clock even when moves don’t significantly change.
Inside this chess fingerprint, the order of move timings is significant…
The 10 Levels of Shader Math: An introduction to math for every level of programmer [ https://substack.com/redirect/8939427e-f058-4d56-9a67-b110ddd235c6?j=eyJ1IjoiMWxucmoifQ.TOO4JddZ2aOkng20GMCR3ePCcghfMgNuGHoEYV3w1tc ]
I recently wrote my 10 levels of shader math tweet, and today we will be taking a deeper dive into each one:
Linear - e.g. Multiply color by a brightness scalar
Steps - e.g. Floor coordinates for pixelation
Vectors - e.g. Center and correct aspect ratios
Geometric - e.g. Dot product for lighting
Exponential - e.g. Square distance falloff
Trigonometry - e.g. Revolving light source
Matrix - e.g. Coordinate space transformations
Bitwise - e.g. Bitpacking G-buffers
Derivatives - e.g. Tangent space normal mapping
Integration - e.g. Analytic volumetric fog rendering
This is, of course, my subjective take, since I would have no idea how to organize this objectively, but hopefully you can get a sense of what is generally difficult and how to work your way up to it.
What’s on your mind
This Week’s Poll:
Last Week’s Poll:
.
Data Science Articles & Videos
Let’s Understand Redis Source Code From Scratch- Redis Decode Part 1 [ https://substack.com/redirect/918e6c65-9292-4496-8a2a-b71b9c269a22?j=eyJ1IjoiMWxucmoifQ.TOO4JddZ2aOkng20GMCR3ePCcghfMgNuGHoEYV3w1tc ]
Recently I came across a very interesting repository. This repository was created last year by the creator of Redis, and it contains source code from Redis version v0.1 which was written in 2009. So I spent a few days reading the source code and understanding how it works, and I am here with this post to explain it to you…
Should I refactor my HR pipeline out of Google Sheets into a real database, or am I overthinking it? (20-30 person company) [Reddit] [ https://substack.com/redirect/9862d489-1b93-494e-aaa9-eb63a6fc5cbc?j=eyJ1IjoiMWxucmoifQ.TOO4JddZ2aOkng20GMCR3ePCcghfMgNuGHoEYV3w1tc ]
Right now, everything lives in Google Sheets + Apps Script + Looker Studio. So far I’ve built API ingestion from our HRIS, month-end snapshot logic, unpivoting, and incremental backfills. Now I’m setting up two new sentiment pages for our dashboard fed from a Google Form…For a team of 20-30 people, is sticking with a structured Google Sheets + Apps Script + Looker Studio setup actually the right move, or should I start refactoring everything into a proper database now before adding the LLM summary layer?…
Places, renamed [ https://substack.com/redirect/421aecc4-555a-4be8-a384-f8ef830c4d26?j=eyJ1IjoiMWxucmoifQ.TOO4JddZ2aOkng20GMCR3ePCcghfMgNuGHoEYV3w1tc ]
America's system for naming (and renaming) places and natural features like lakes, mountains, and rivers can be thoughtful and collaborative — but it can also be bypassed with the stroke of a pen…Recently, it’s been a busy time for renaming things. In January 2025, when Trump renamed Denali, he also ordered that the Gulf of Mexico be renamed the “Gulf of America”, and in August 2026, he renamed Lake Ontario to “Lake America” for federal use — though Canada, which shares the lake, has rejected the new name. Could these names just change with the stroke of a Sharpie? On federal maps, yes…
Many cross-validating splits are more useful than expected [ https://substack.com/redirect/b433f1e9-186b-486c-9560-c77b08869cc6?j=eyJ1IjoiMWxucmoifQ.TOO4JddZ2aOkng20GMCR3ePCcghfMgNuGHoEYV3w1tc ]
Machine learning progresses through benchmarks, driving acceptance of new algorithms. But this measure is noisy, and –though many do not realize– the evaluation of algorithm is often a bottleneck. Studying a old tool of machine learning, cross-validation, our NeurIPS paper shows that it can really help [Eve et al, 2026]. Indeed, we find that using many repeated splits buys much more precision than received wisdom predicts, especially for learning algorithms that have some randomness in their fit, such as neural networks…
Death Note [ https://substack.com/redirect/2ceeb678-824f-43dc-b6ec-6ed573ed5680?j=eyJ1IjoiMWxucmoifQ.TOO4JddZ2aOkng20GMCR3ePCcghfMgNuGHoEYV3w1tc ]: L, Anonymity & Eluding Entropy [ https://substack.com/redirect/2ceeb678-824f-43dc-b6ec-6ed573ed5680?j=eyJ1IjoiMWxucmoifQ.TOO4JddZ2aOkng20GMCR3ePCcghfMgNuGHoEYV3w1tc ]
In the manga Death Note, the protagonist Light Yagami is given the supernatural weapon “Death Note” which can kill anyone on demand, and begins using it to reshape the world. The genius detective L attempts to track him down with analysis and trickery, and ultimately succeeds. Death Note is almost a thought-experiment-given the perfect murder weapon, how can you screw up anyway?
I consider the various steps of L’s process from the perspective of computer security, cryptography, and information theory, to quantify Light’s initial anonymity and how L gradually de-anonymizes him…
How Pinterest Scales Safety Measurement Across Thousands of A/B Experiments [ https://substack.com/redirect/9f4a98d5-e1e8-4247-928c-c94814c3d811?j=eyJ1IjoiMWxucmoifQ.TOO4JddZ2aOkng20GMCR3ePCcghfMgNuGHoEYV3w1tc ]
By calibrating once with labels we already produce and reusing that calibration across experiments, Pinterest can measure content prevalence daily across hundreds of experiment arms and global segments without adding labeling cost…
Asymptotic analyses of stochastic gradient descent [ https://substack.com/redirect/d613436a-c113-417a-becb-bffa3e6d30c8?j=eyJ1IjoiMWxucmoifQ.TOO4JddZ2aOkng20GMCR3ePCcghfMgNuGHoEYV3w1tc ]
Recently, while these were a bit looked down upon for quite a while, a lot of focus has come back to asymptotic scaling laws (see earlier blog posts I, II, III, and references therein). Most of them rely on quadratic objective functions, from extremely (too?) simple (additive noise on gradients as done just below in full detail) to less simple (least-mean-squares with potentially multiplicative noise, see [24]), with few results beyond (in recent work, we were able to obtain scaling laws for the cross-entropy loss in a restricted setting inspired by text data [13]). This post aims to describe existing asymptotic analyses for SGD….
Beyond Predictable Answers: Rethinking AI’s Role in Cyber Security Innovation [ https://substack.com/redirect/9ba84879-57e3-4ad1-8b92-a74f1b8196d3?j=eyJ1IjoiMWxucmoifQ.TOO4JddZ2aOkng20GMCR3ePCcghfMgNuGHoEYV3w1tc ]
On their own, large language models (LLMs) struggle to innovate, as they gravitate toward similar and unsurprising solutions. As language models, they also struggle to balance multiple criteria, a task better suited to numerical optimization. However, their capacity for random generation is surprisingly well suited to stochastic optimization algorithms. These algorithms can explore the space of ideas and find sweet spots where solutions are novel, diverse, and offer useful stimulus for human ideation…With this in mind, we’ve developed optimization algorithms in which novel ideas evolve and compete to produce a diverse set of ideas worth discussing further…
Recognizing the people moving R+AI forward [ https://substack.com/redirect/68f38591-48ab-4c15-b4f5-5129163e8c12?j=eyJ1IjoiMWxucmoifQ.TOO4JddZ2aOkng20GMCR3ePCcghfMgNuGHoEYV3w1tc ]
Ten humans deserving thanks for their early, visible, and meaningful contributions…In no particular order and without any specific criteria, I wanted to write this short post to recognize my personal ‘influencers’ in the topic. These are some people who I think were way ahead of the curve and/or generally made useful, visible, and meaningful contributions to bringing LLM tools and workflows to the R language. This also includes writing accessible examples and materials and generally teaching us how to interact with these novel developments. I’ve listed and linked some of the relevant materials that have influenced me in this topic…
To Catch an Uplift: Measuring the Impact of Ads on Netflix [ https://substack.com/redirect/5a097df5-fb2d-4f08-855c-dd66e4f8cf4e?j=eyJ1IjoiMWxucmoifQ.TOO4JddZ2aOkng20GMCR3ePCcghfMgNuGHoEYV3w1tc ]
Measuring ad effectiveness is a long-standing challenge in the industry: state-of-the-art non-experimental methods are unreliable, and geo-based methods are slow to measure. Our advertisers need quick, precise, fine-grained insights into their campaigns’ performance. This post summarizes how Netflix meets that need with a “ghost ads” framework. We will demonstrate how this method works, how we use it to build real-world measurement products, and how scaling this system benefits our advertising partners…
Understanding and Building an AI Agent [ https://substack.com/redirect/3c1f5a8b-5c6b-46ec-abbb-2febc7fcbec4?j=eyJ1IjoiMWxucmoifQ.TOO4JddZ2aOkng20GMCR3ePCcghfMgNuGHoEYV3w1tc ]
When you ask an AI assistant a question about a spreadsheet, it often feels like magic. You ask, “Which region had the highest sales in 2025?” and the AI assistant responds. It all happens so quickly, but there is a lot that might be happening under the hood…In this blog post, I will share what I understood while developing my own Data Analysis Agent. The goal for the agent is: the user asks a question about CSV, and the agent responds in natural language. I will be covering this in two parts
Part 1 (Where I am now) - The foundation, and turning the LLM into an agent loop which uses tools to answer the user’s question and also fixes its own mistakes
Part 2 - Make the agent more autonomous with planning, self-reflection, and reporting its assumptions…
Fantastic ML Discoveries and Where to Find Them [ https://substack.com/redirect/99e02f30-8e0c-4731-9d70-d5ca8904dbdb?j=eyJ1IjoiMWxucmoifQ.TOO4JddZ2aOkng20GMCR3ePCcghfMgNuGHoEYV3w1tc ]
Large language models now make superhuman progress in fields where progress can be verified reliably, settling open problems in mathematics and theoretical computer science. In empirical machine learning, they have made no comparable breakthrough. The gap does not come from a lack of interest, since frontier labs track whether their models can automate AI research. Nor does it come mainly from a lack of capability. It comes from the lack of trustworthy verification of progress in ML. We built FantasticML to supply that verification: an expert-verified benchmark of 48 tasks at the active frontier of ML research, whose questions are among the most significant and active across its subfields in 2026…
The bitter lesson for agent memory [ https://substack.com/redirect/a26d487d-3f21-48ce-a691-bd9cc6a534c0?j=eyJ1IjoiMWxucmoifQ.TOO4JddZ2aOkng20GMCR3ePCcghfMgNuGHoEYV3w1tc ]
Letting an agent query its own event logs achieves SOTA in all major memory benchmarks and scales with intelligence…Allowing an agent to run SQL queries and search over its own event log beats or matches specialised memory systems in all major memory benchmarks and scales with model intelligence…We argue that memory systems lose valuable task-relevant information during compression. In contrast, agentic search over an event log defers compression until query time. We propose a design for memory systems that aims to maximise the epistemic value of searching past events, using a hierarchy of derived views over an immutable event log…
Last Week's Newsletter's 3 Most Clicked Links
Are experienced data scientists becoming some of the biggest beneficiaries of the AI coding revolution? [Reddit] [ https://substack.com/redirect/5808b41d-8235-4ca8-a521-16f0d81bbff1?j=eyJ1IjoiMWxucmoifQ.TOO4JddZ2aOkng20GMCR3ePCcghfMgNuGHoEYV3w1tc ]
How Many Episodes Should You Watch Before Quitting a TV Show? [ https://substack.com/redirect/fbf87f16-335c-4757-b449-95fb88b75729?j=eyJ1IjoiMWxucmoifQ.TOO4JddZ2aOkng20GMCR3ePCcghfMgNuGHoEYV3w1tc ]
Smart People Who Give A Shit Use Tools [ https://substack.com/redirect/ebe11eaa-a2da-4271-9f2e-1a021a858d95?j=eyJ1IjoiMWxucmoifQ.TOO4JddZ2aOkng20GMCR3ePCcghfMgNuGHoEYV3w1tc ]
.
* Based on unique clicks.
** You can find last week's issue #680 here [ https://substack.com/redirect/3e6977a3-36a3-49df-a93e-a447216b0d7d?j=eyJ1IjoiMWxucmoifQ.TOO4JddZ2aOkng20GMCR3ePCcghfMgNuGHoEYV3w1tc ].
Cutting Room Floor
Unreliability or Disagreement? What an Interpercentile Decomposition Can and Cannot Show [ https://substack.com/redirect/6eb98366-ee28-485e-a5b5-3e412bb56a57?j=eyJ1IjoiMWxucmoifQ.TOO4JddZ2aOkng20GMCR3ePCcghfMgNuGHoEYV3w1tc ]
AI Has Come for YouTube’s Yule Log Videos [ https://substack.com/redirect/d9dc29e2-ca41-49a4-8996-9415d16396db?j=eyJ1IjoiMWxucmoifQ.TOO4JddZ2aOkng20GMCR3ePCcghfMgNuGHoEYV3w1tc ]
A prediction-domain adaptive approach to spatial machine learning model evaluation [ https://substack.com/redirect/41c39f5d-7224-49da-967d-20ef7b4d689a?j=eyJ1IjoiMWxucmoifQ.TOO4JddZ2aOkng20GMCR3ePCcghfMgNuGHoEYV3w1tc ]
Recent Marriages Are More Stable [ https://substack.com/redirect/8a4ccc78-9056-48bf-80e4-b45336ea1953?j=eyJ1IjoiMWxucmoifQ.TOO4JddZ2aOkng20GMCR3ePCcghfMgNuGHoEYV3w1tc ]
Are 1 in 200 men descended from Genghis Khan? [ https://substack.com/redirect/d1be2602-15f6-4c4f-9c55-f4cc13679679?j=eyJ1IjoiMWxucmoifQ.TOO4JddZ2aOkng20GMCR3ePCcghfMgNuGHoEYV3w1tc ]
配色事典, dictionary of color combinations [ https://substack.com/redirect/5eab11b4-1fed-4973-bda8-8d2b0847fa14?j=eyJ1IjoiMWxucmoifQ.TOO4JddZ2aOkng20GMCR3ePCcghfMgNuGHoEYV3w1tc ]
.
Thank you for joining us this week! :)
Stay Data Science-y!
All our best,
Hannah & Sebastian
Data Science Weekly Newsletter is a reader-supported publication. To receive new posts and support our work, consider becoming a free or paid subscriber.

Unsubscribe https://substack.com/redirect/2/eyJlIjoiaHR0cHM6Ly9kYXRhc2NpZW5jZXdlZWtseS5zdWJzdGFjay5jb20vYWN0aW9uL2Rpc2FibGVfZW1haWw_dG9rZW49ZXlKMWMyVnlYMmxrSWpveU5qa3dNVGt4TENKd2IzTjBYMmxrSWpveU1qZzNOamd3TmpJc0ltbGhkQ0k2TVRjNU5qazBNelE1TkN3aVpYaHdJam94T0RJNE5EYzVORGswTENKcGMzTWlPaUp3ZFdJdE1qSTJPU0lzSW5OMVlpSTZJbVJwYzJGaWJHVmZaVzFoYVd3aWZRLmNrTmN1THpGalUweFdoZ0gxQ3ZJN1BsVThsVEFFQWQzYUtiWHNxWXFJX0EiLCJwIjoyMjg3NjgwNjIsInMiOjIyNjksImYiOnRydWUsInUiOjI2OTAxOTEsImlhdCI6MTc5Njk0MzQ5NCwiZXhwIjoyMTEyNTE5NDk0LCJpc3MiOiJwdWItMCIsInN1YiI6ImxpbmstcmVkaXJlY3QifQ.RRAc0wzti1OCDECM0lybkdKjHibM4Nn8VpUM4lcH4gg?
