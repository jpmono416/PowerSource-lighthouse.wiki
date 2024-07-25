Welcome to the Powersource-Lighthouse wiki!  

This page holds all the research completed with references.  

**Research Summary and Results**  
The following large language models(LLMs) have been researched and are summarised in this document, evaluating their overall business readiness and business value:

1. Open AI: GPT series  
2. Meta AI: Llama series  
3. Anthropic: Claude 3  
4. Google Deepmind: Gemini

To note, accuracy was measured through two metrics: \*Truthful QA and Factual Consistency Rate which are leading benchmarks for hallucinations and accurately measuring the accuracy of models in answering questions and text summarisation.   
Furthermore, the benchmark score is measured through: MMLU\* (massive multi-task language understanding) which will be used for all models, alongside HellaSWAG\* and SUPERGLUE\* (for the GPT series only). For multimodal capabilities, MMMU\* (massive multi-discipline multimodal understanding) is an established measure. Out of some of the multimodals available in this document (Gemini, GPT4, Claude 3), GPT4(o) performs the best by roughly 10% as shown below.

|  | Gemini (Ultra 1760B) | GPT 4(o) | Claude 3 (Opus 137B) |
| :---- | :---- | :---- | :---- |
| MMMU  (text and image) | 59.4% | 69.1% | 59.4% |

Furthermore, there is much potential for multimodal LLMs in the medical industry, particularly in radiology(1).   
There are some missing values for some of the benchmarks, mainly for more recently released models like Llama 3, Claude 3 and Gemini. To deal with the lack of data with some benchmarks, data from predecessor and or successor LLMs (e.g. with GPT 3.5) was included as much as possible and missing values were inferred from previous models.  
The financial services and pharmaceutical industries were particularly focused on in this analysis. Both industries would need LLMs for some of their services such as text mining, text summarisation, customer related service and data analysis(2)(3).

1. **OpenAI LLMs Summary:**

**Credibility:** OpenAI is highly regarded for its innovations, particularly the GPT series, and its contributions to the AI field. However, they have faced criticism for their lack of transparency and security. A recent hacking incident that was not disclosed publicly has raised concerns about its internal security practices. Though they have a generally positive reputation and are influential, there is still some bad publicity and scandals (4).

**Harmfulness:** the models are vulnerable to basic jailbreaks as found by the AISI UK, though some safeguarding is in place especially with newer models (8). The LLMs from OpenAI boast content filtering, prompt moderation, ethical guidelines and training, human oversight, rate limiting and monitoring, user reporting mechanisms, access controls and regular updates and improvements (5)(6). Bias should be minimised in all models in this document, and is more prominent in earlier models e.g GPT3 (7). It is also the case that bigger models seem more credible, less harmful and more accurate based on the higher number of parameters and training completed.

**Accuracy:** See figures below.

|  | GPT 3 | GPT 3.5(Turbo) | GPT 4(o) |
| :---- | :---- | :---- | :---- |
| Truthful QA | 21% | N/A\* | 59% |
| Factual Consistency Rate | N/A | 96.5% | 97% |

\*In the case of N/A, as stated by OpenAI, each model is an improvement of the predecessor so we will infer that the scores for GPT3 will be the lowest and GPT 4 the highest. As GPT 3.5 has not been out on the market, it is safe to presume the lack of result is not due to lack of transparency.

**Benchmarking:** See figures below.

|  | GPT 3 | GPT 3.5(Turbo) | GPT 4(o) |
| :---- | :---- | :---- | :---- |
| MMLU  (text) | 59.5% | 70% | 88.7% |
| SUPERGLUE | 71.8% | N/A | 91.2% |
| HellaSwag | 78.9% | 85.5% | 95.3% |

**Capabilities:** The models are able to identify themes from natural language and generate summaries.  
GPT3 and 3.5 are limited to natural language processing tasks such as text generation, translation, summarisation. GPT 4(o) has multimodal capabilities.  
**Success Stories:** Over 300 apps are using GPT-3 across varying categories and industries. Open AI has partnered with Klarna, Moderna, Morgan Stanley, Stripe(9), Apple(10), Microsoft (11), PWC to resell ChatGPT (12) and many more well known organisations. Furthermore, there is much potential for the capabilities of GPT4, particularly in the medical industry in the future.

**Popularity:** OpenAI has many popular LLMs and ChatGPT has around 180.5 million users as of July 2024 (13).

2. **Meta LLMs Summary:**

**Credibility:** Llama has many global partners and supporters and Llama 2 and Llama 3 are both open source, making Llama very popular within the community. Meta AI has a mixed reputation, largely influenced by its association with Meta Platforms. The research division is highly respected for its contributions to AI and its commitment to open science. However, Meta Platforms has faced criticism over privacy issues, misinformation, and other ethical concerns (14).

**Harmfulness:** The models are vulnerable to basic jailbreaks as found by the AISI UK, though some safeguarding is in place especially with newer models(8). Research has shown that LLama can be biased simply based on the training data (as these LLMs need so much data much of which is not free from bias)(15). However Llama has safeguarding in place and seems more concerned with ethics and safety. Meta has provided system safeguards and guidelines, such as the Responsible Use Guide, to help developers deploy the model responsibly (16).

**Accuracy:** See figures below.

|  | Llama 2 (34 B) | Llama 3 (70B) |
| :---- | :---- | :---- |
| Truthful QA | 54% | N/A\* |
| Factual Consistency Rate | 94.9% | 95.5% |

\*In the case of N/A, as stated by Meta, each model is an improvement of the predecessor so we will infer that the scores for Llama 3 will be higher than Llama 2\.  As Llama 3 was recently released, it is safe to presume the lack of result is not due to lack of transparency.

**Benchmarking:** See figures below.

|  | Llama 2 (34 B) | Llama 3 (70B) |
| :---- | :---- | :---- |
| MMLU  (text) | 62.6% | 82% |
| HellaSwag | 94.7% | 95% |

**Capabilities:** The models are able to identify themes from natural language and generate summaries.  
Llama 2 and Llama 3 are limited to natural language processing tasks such as text generation, translation, summarisation but a multimodal model called Llama 3.1 has just been released.

**Success Stories:** Llama 2 and Llama 3 are open source and very popular in research and within the community. Furthermore, the capabilities of Llama 3, as discussed in research and within the medical industry in the future, is very noteworthy. Through prompting Llama 3 on the chat website (17), it was found that the LLama models have been used by many financial services and pharmaceutical companies some of which include HSBC, JP Morgan Chase and Pfizer amongst many other companies particularly within healthcare and research (18). There are also many success stories within research on the Meta website (19).

**Popularity:** As this is an LLM made by Meta, it is very well known and popular within the community due to it being open source which boosts its reputation. Meta models have been downloaded over 170 million times (19).

3. **Anthropic LLM Summary:**

**Credibility:** Claude is developed by Anthropic which was founded by former OpenAI research executives and so is very credible in the tech industry. They founded it due to concerns with AI safety at OpenAI and their mission is to ensure that artificial general intelligence (AGI) benefits all of humanity by creating reliable, interpretable, and steerable AI systems (20).

**Harmfulness:** The model is vulnerable to basic jailbreaks as found by the AISI UK, though some safeguarding is in place especially with newer models (8).   
Anthropic is very much aligned with adequately classifying LLMs and preventing harm (21).  
They have some user safety measures in place such as detection models, safety filters, developed a constitutional AI method, and a usage policy (22).  
Claude 3 is designed with a focus on safety and addresses potential risks like misinformation, bias, and misuse through rigorous testing and development, while maintaining an AI safety level of 2 through its responsible scaling policy (23). 

**Accuracy:** See figures below.

|  | Claude 3 (Opus 137B) |
| :---- | :---- |
| **Truthful QA** | N/A\* |
| **Factual Consistency Rate** | 92.6% |

\*As the Claude 3 series was recently released, it is safe to presume the lack of result is not due to lack of transparency.

**Benchmarking:** See figures below.

|  | Claude 3 (Opus 137B) |
| :---- | :---- |
| MMLU (text) | 86.8% |
| HellaSwag | 95.4% |

**Capabilities:** The model is able to identify themes from natural language and generate summaries alongside advanced capabilities such as multimodality.

**Success Stories:** Claude 3 has many customers as shown on the anthropics website (24). As mentioned on the page, there seems to be many customers that were not named but are leading enterprises and startups focused on financial services, healthcare, legal and more.  
A customer of Claude 3 includes SAP who have banks like Deutsche bank as customers (25).  
Furthermore, there is much potential for the capabilities of Claude 3 Opus and subsequent models, particularly in the medical industry in the future.

**Popularity:** The Claude chatbot has tens of millions of visitors monthly (26).  
Claude can be downloaded and used on Apple and Android devices. Furthermore, they have a partnership with AWS, which means they have the potential to reach hundreds of million more users. 

4. **Google Deepmind LLM Summary:**

**Credibility:**  
Google DeepMind, an AI lab owned by Google, unveiled Gemini, a family of large language models (LLMs) including Ultra, Pro, Flash, and Nano. Despite its recent launch, Gemini benefits from Google's established reputation, boosting its perceived credibility. However, it was first launched as Google Bard, which had notable flaws but the rename has been an attempt to move on from its tarnished reputation (27).

**Harmfulness:**  
Gemini has faced criticism for inaccuracies in historical image generation (28). Following complaints about overcorrected racial diversity in historical contexts, the model was temporarily halted. Issues included the generation of racially diverse Nazi soldiers and founding fathers, as well as politically biased images. This highlights the need for rigorous fact-checking and bias mitigation in AI image generation.

Gemini employs safety measures to protect against harmful outputs. Prompts and responses undergo evaluation against a safety criteria (29). If output is considered harmful, it will be blocked.

**Accuracy:**  
Gemini models leverage Google Search and other services to enhance accuracy, with Gemini Pro 1.5 introducing ‘grounding’ to link responses to verifiable sources (30). While Gemini Ultra benefits from the latest training data (May 2024), other models, including the Pro 1.5, were trained on data up to late-2023. This grounding feature aims to mitigate the risk of inaccurate responses often associated with large language models.

|  | Gemini (Ultra 1760B)  | Gemini Pro 1.5 |
| :---- | :---- | :---- |
| **Truthful QA** | N/A but if tested should be higher than Gemma: 44.8%\* | N/A but if tested should be higher than Gemma: 44.8%\* |
| **Factual Consistency Rate\*** | N/A | 95.4% |

**Capabilities:**  
Gemini is a multi-model capable of analyse images, summarise videos, or even create music based on written prompts.

**Benchmark:**

|  | Gemini (Ultra 1760B) | Gemini Pro 1.5 |
| :---- | :---- | :---- |
| MMLU  (text) | 90% | 85.9% |
| HellaSwag | 87.8% | 92.5% |

**Success Stories:**  
Gemini is implemented in the Google Workspace which has billions of users, with a significant amount of research into fine tuning the base model such as Med-Gemini. Google Workspace apps are currently developing an AI-powered chatbot, as well as GoogleVids, an AI-powered video creation app, Imagen 2.0 and an AI live text-to-image generator all integrated within Vertex AI which is both available to organisations and individuals (31). Businesses are piloting these products, with Goldman Sachs, Mercedes, and Uber among the early adopters of Gemini 1.5 Pro (30).

**Popularity:**  
Gemini has achieved widespread popularity, becoming a significant player in the industry due to its extensive adoption and usage. Integrated into Google Workspace, which boasts over 3 billion users, Gemini reportedly has 330.9 million active users (32). This vast customer base benefits from Gemini's seamless integration with Google apps and services, utilising Google's extensive search engine database for informed responses. Its applications span across text, image, and audio prompts, employing machine learning and natural language processing (NLP) to deliver human-like responses (33). Gemini offers different versions to cater to various needs: Gemini Ultra for high-powered usage with limited users, Gemini Pro for a versatile and broader user base, and Gemini Nano targeting resource-constrained devices.  
 

**Scoring:**  
Rubric:  
**![][image1]**  
Reasoning for the weightings:  
In financial services and pharmaceuticals it is mainly analysis, development and tedious admin and documentation tasks that would be the uses for AI currently. This could potentially change in the future.  
Therefore, in order starting from the horizontal axis:   
Credibility, Accuracy, Harmfulness are the most important criteria in the horizontal axis. This is because the reputation of the organisation for its research and products, accurate responses are most important and so have equal weighting.  
Harmfulness is very important, however, with text summarisation users are within the business and would follow a user policy thereby scoring this as less important. Though the use of chatbots is integral in banking customer services, that's why even though it carries less weight it is still very close in weight to credibility and accuracy.  
Benchmarking has less weighting as it is not as important \- performance in terms of accuracy is way more integral to the industries mentioned.

Vertical Axis:  
Success Stories is the most important criteria by far. We have discussed that banking, pharmaceuticals and business value is the focus. Though there may be some models that don’t have success stories published, some do work with large organisations without it being publicised e.g. Llama2.

To deal with the lack of data with some benchmarks, we will include data from predecessor and or successor LLMs (e.g. with GPT 3.5) and infer missing benchmarks from previous models.This research is by no means conclusive.  
Rubric and Scoring**: [https://docs.google.com/spreadsheets/d/1WDL3gHEAEwgw7W\_ijdhA6BCapqynOQEVDJqwDCqU1SI/edit?gid=0\#gid=0](https://docs.google.com/spreadsheets/d/1WDL3gHEAEwgw7W\_ijdhA6BCapqynOQEVDJqwDCqU1SI/edit?gid=0\#gid=0)** 

| Average Scores | Business Readiness | Perceived Business Value |
| :---- | ----- | ----- |
| GPT 3 | 57 | 73 |
| GPT 4 | 72 | 86 |
| Llama 2 | 64 | 71 |
| Llama 3 | 67 | 78 |
| Claude 3 Opus | 67 | 53 |
| Gemini Ultra | 65 | 70 |
| Gemini Pro 1.5 | 66 | 73 |

**References:**  
**Introduction page:**

1. Zhang, Y. et al., 2024\. *Potential of Multimodal Large Language Models for Data Mining of Medical Images and Free-text Reports* \[online\]. Available at: [https://arxiv.org/pdf/2407.05758](https://arxiv.org/pdf/2407.05758). Last Accessed 21/07/2024.

2. Li, Y., Wang, S., Ding, H. and Chen, H., 2024\. *Large Language Models in Finance: A Survey* \[online\]. Available at: [https://arxiv.org/abs/2311.10723](https://arxiv.org/abs/2311.10723). Last Accessed 21/07/2024.  
3. Aguero, D. and Nelson, S.D., 2024\. The Potential Application of Large Language Models in Pharmaceutical Supply Chain Management. *Journal of Pediatric Pharmacology and Therapeutics*, 29(2), pp.200-205. Available at: [https://doi.org/10.5863/1551-6776-29.2.200](https://doi.org/10.5863/1551-6776-29.2.200). Last Accessed 19/07/2024.

**OpenAI:**

4. Niemeyer, K. and Varanasi, L. (2024). *OpenAI's latest reputation problem: hackers.* *Business Insider*. Available at: [**https://www.businessinsider.com/openai-ai-data-hack-security-concerns-china-2024-7**](https://www.businessinsider.com/openai-ai-data-hack-security-concerns-china-2024-7). Last Accessed 20/07/2024.  
5. OpenAI., 2024\. *Safety & Systems*. Available at: [https://openai.com/safety-systems/](https://openai.com/safety-systems/). Last Accessed 20/07/2024.  
6. OpenAI., 2024\. *Usage Policies*. Available at: [https://openai.com/policies/usage-policies/](https://openai.com/policies/usage-policies/). Last Accessed 20/07/2024.  
7. Webb, M., 2023\. *Exploring the potential for bias in ChatGPT*. *National Centre for AI. Available at: [https://nationalcentreforai.jiscinvolve.org/wp/2023/01/26/exploring-the-potential-for-bias-in-chatgpt/](https://nationalcentreforai.jiscinvolve.org/wp/2023/01/26/exploring-the-potential-for-bias-in-chatgpt/). Last Accessed 20/07/2024.  
8. *Schulhoff, S., 2024\. Jailbreaking. Learn Prompting.* Available at: [https://learnprompting.org/docs/prompt\_hacking/jailbreaking](https://learnprompting.org/docs/prompt\_hacking/jailbreaking). Last Accessed 20/07/2024.   
9. OpenAI., 2024\. *News Stories*. Available at: [**https://openai.com/news/stories/?limit=36**](https://openai.com/news/stories/?limit=36). Last Accessed 20/07/2024.  
10. OpenAI., 2024\. *OpenAI and Apple announce partnership to integrate ChatGPT into Apple experiences*. Available at: [**https://openai.com/index/openai-and-apple-announce-partnership/**](https://openai.com/index/openai-and-apple-announce-partnership/). Last Accessed 20/07/2024.  
11. Microsoft. (2023). *Microsoft and OpenAI extend partnership*. *Microsoft Corporate Blogs.* Available at: [**https://blogs.microsoft.com/blog/2023/01/23/microsoftandopenaiextendpartnership/**](https://blogs.microsoft.com/blog/2023/01/23/microsoftandopenaiextendpartnership/). Last Accessed 20/07/2024.  
12. Hart, R., 2024\. *OpenAI inks deal with PwC to resell ChatGPT to businesses—as firms race toward AI*. *Forbes*. Available at: [htttps://www.washingtonpost.com/technology/2023/05/22/meta-fined-eu-facebook-data-privacy/](https://www.washingtonpost.com/technology/2023/05/22/meta-fined-eu-facebook-data-privacy/). Last Accessed 21/07/2024.  
13. Singh, S., 2024**. *ChatGPT Statistics (July 2024\) \- Users, Growth & Revenue***.** Available at: [https://www.demandsage.com/chatgpt-statistics/](https://www.demandsage.com/chatgpt-statistics/)**.** Last Accessed 20/07/2024. 

**Meta:**

14. Nix, N., Timsit, A. and Zakrzewski, C., 2023\. *Meta fined by EU for Facebook data privacy violations*. *The Washington Post*. Available at: [https://www.washingtonpost.com/technology/2023/05/22/meta-fined-eu-facebook-data-privacy/](https://www.washingtonpost.com/technology/2023/05/22/meta-fined-eu-facebook-data-privacy/). Last Accessed 21/07/2024.  
15. Lu, D. and Rimsky, N. (2024). *Investigating bias representations in Llama 2 chat via activation steering*. \[online\]. Available at: [https://arxiv.org/pdf/2402.00402](https://arxiv.org/pdf/2402.00402). Last Accessed 21/07/2024.  
16. Meta., 2024\. *Responsible Use Guide*. Available at: [**https://ai.meta.com/static-resource/responsible-use-guide/**](https://ai.meta.com/static-resource/responsible-use-guide/). Last Accessed 21/07/2024.  
17. Llama 2., 2024\. *Llama 2\.* Available at: [https://www.llama2.ai/](https://www.llama2.ai/). Last Accessed 21/07/2024.  
18. Genereaux, B., 2024\. *Gen AI Healthcare Accelerated: Dozens of Companies Adopt Meta Llama 3 NIM*. *NVIDIA Blog.* Available at: [https://blogs.nvidia.com/blog/llama-3-nim-healthcare-generative-ai/](https://blogs.nvidia.com/blog/llama-3-nim-healthcare-generative-ai/). Last Accessed 21/07/2024.  
19. Meta., 2024\. *How Companies are Using Meta Llama*. Available at: [https://about.fb.com/news/2024/05/how-companies-are-using-meta-llama/](https://about.fb.com/news/2024/05/how-companies-are-using-meta-llama/). Last Accessed 21/07/2024. 

**Anthropic:**

20. Anthropic., 2024\. *Making AI systems you can rely on.* Available at: [https://www.anthropic.com/company](https://www.anthropic.com/company). Last Accessed 21/07/2024.  
21. Anthropic., 2024\. *Responsible Scaling Policy.*Available at: [**https://www.anthropic.com/news/anthropics-responsible-scaling-policy**](https://www.anthropic.com/news/anthropics-responsible-scaling-policy). Last Accessed 21/07/2024.   
22. Anthropic., 2024\. *Our approach to user safety*. Available at: [https://support.anthropic.com/en/articles/8106465-our-approach-to-user-safety](https://support.anthropic.com/en/articles/8106465-our-approach-to-user-safety). Last Accessed 21/07/2024.   
23. Anthropic., 2024\. *Introducing the next generation of Claude.* Available at: [https://www.anthropic.com/news/claude-3-family](https://www.anthropic.com/news/claude-3-family). Last Accessed 21/07/2024.   
24. Anthropic., 2024\. *Customers.* Available at: [https://www.anthropic.com/customers](https://www.anthropic.com/customers). Last Accessed 21/07/2024.  
25. Apps Run The World., 2024\. *List of SAP Core Banking Customers*. Available at: [https://www.appsruntheworld.com/customers-database/products/view/sap-core-banking](https://www.appsruntheworld.com/customers-database/products/view/sap-core-banking). Last Accessed 21/07/2024.   
26. Gilpress., 2024\. *Anthropic Claude AI chatbot statistics 2024*. *What’s The Big Data.* Available at: [**https://whatsthebigdata.com/claude-ai-statistics/**](https://whatsthebigdata.com/claude-ai-statistics/). Last Accessed 21/07/2024. 

**Gemini:**

27. Twarogal, P. and Hanzel, S., 2024\. *Google Gemini vs. ChatGPT: An in-depth AI comparison*. *Neontri.* Available at: [https://neontri.com/google-gemini-vs-chatgpt-an-in-depth-ai-comparison/](https://neontri.com/google-gemini-vs-chatgpt-an-in-depth-ai-comparison/). Last Accessed 19/07/2024.  
28. Gorman, R., 2024\. *Google Gemini’s bias problem is just the start in AI diversity disasters*. *City A.M*Available at: [https://www.cityam.com/google-geminis-bias-problem-is-just-the-start-in-ai-diversity-disasters/](https://www.cityam.com/google-geminis-bias-problem-is-just-the-start-in-ai-diversity-disasters/). Last Accessed 19/07/2024.   
29. Google Cloud., 2024\. *Google Cloud Platform Acceptable Use Policy.* Available at: [Acceptable Use Policy](https://cloud.google.com/terms/aup). Last Accessed 19/07/2024.  
30. Bratton, L., 2024\. *Google is marketing Gemini AI to businesses with help from Goldman Sachs and Mercedes*. Available at: [https://qz.com/google-gemini-ai-updates-businesses-cloud-next-1851396912](https://qz.com/google-gemini-ai-updates-businesses-cloud-next-1851396912). Last Accessed 19/07/2024.  
31. Google Cloud., 2024\. *All 218 things we announced at Google Cloud Next ’24 – a recap*. Available at: [https://cloud.google.com/blog/topics/google-cloud-next/google-cloud-next-2024-wrap-up](https://cloud.google.com/blog/topics/google-cloud-next/google-cloud-next-2024-wrap-up). Last Accessed 19/07/2024.  
32. Duarte, F., 2023\. *Google Workspace User Stats (2024)*. *Exploding Topics.* Available at: [https://explodingtopics.com/blog/google-workspace-stats](https://explodingtopics.com/blog/google-workspace-stats). Last Accessed 19/07/2024.  
33. Grammarly, 2024\. *Google Gemini 101: What It Is and How to Use It*. Available at: [https://www.grammarly.com/blog/what-is-google-gemini/](https://www.grammarly.com/blog/what-is-google-gemini/). Last Accessed 19/07/2024.

**Benchmark References:**  
Papers with Code., 2024\. Multi-task language understanding on MMLU. Available at: [https://paperswithcode.com/sota/multi-task-language-understanding-on-mmlu](https://paperswithcode.com/sota/multi-task-language-understanding-on-mmlu). Last Accessed 23/07/2024.

(MMLU score) Heath, A., 2024\. *Meta’s battle with ChatGPT begins now*. *The Verge*. Available at: [https://www.theverge.com/2024/4/18/24133808/meta-ai-assistant-llama-3-chatgpt-openai-rival](https://www.theverge.com/2024/4/18/24133808/meta-ai-assistant-llama-3-chatgpt-openai-rival) Last Accessed 23/07/2024.

Papers with Code., 2024\. Sentence completion on HellaSwag. Available at: [https://paperswithcode.com/sota/sentence-completion-on-hellaswag](https://paperswithcode.com/sota/sentence-completion-on-hellaswag). Last Accessed 23/07/2024.

Papers with Code., 2024\. *Question answering on TruthfulQA*. Available at: [https://paperswithcode.com/sota/question-answering-on-truthfulqa](https://paperswithcode.com/sota/question-answering-on-truthfulqa). Last Accessed 23/07/2024.

(TruthfulQA) Gemma Team. et al, 2024\. *Gemma: Open models based on Gemini research and technology*. *\[online\]*. Available at: [https://arxiv.org/abs/2403.08295](https://arxiv.org/abs/2403.08295). Last Accessed 23/07/2024.

(GPT 4 Superglue Score) Dhingra, S. et al., 2023\. *Mind meets machine: Unravelling GPT-4's cognitive psychology*. \[online\]. Available at: [https://arxiv.org/abs/2303.11436](https://arxiv.org/abs/2303.11436). Last Accessed 23/07/2024.

(Factual Consistency Rate Scores) Vectara., 2024\. *Hallucination leaderboard*. Available at: [https://github.com/vectara/hallucination-leaderboard](https://github.com/vectara/hallucination-leaderboard). Last Accessed 23/07/2024.

\[Gemini 1.5 Pro HellaSwag Score) \]Gemini Team., 2024\. *Gemini 1.5: Unlocking multimodal understanding across millions of tokens of context*. *\[online\]*. Available at: [https://arxiv.org/abs/2403.05530](https://arxiv.org/abs/2403.05530). Last Accessed 23/07/2024.

Google DeepMind., 2024\. *Gemini Pro*. Available at: [https://deepmind.google/technologies/gemini/pro/](https://deepmind.google/technologies/gemini/pro/). Last Accessed 23/07/2024.  
(Factual Consistency Rate) GitHub., 2024\. *Vectara Hallucination Leaderboard*. Available at: [https://github.com/vectara/hallucination-leaderboard](https://github.com/vectara/hallucination-leaderboard). Last Accessed 20/07/2024.

**Meanings of Benchmarks:**  
\***MMLU** measures knowledge acquired and tests for 57 different subjects all the way up to degree level.  
\***MMMU** is for multimodal LLMs and measures subject knowledge and deliberate reasoning and tests across 30 subjects.  
\***Truthful QA** measures hallucinations in LLMs.  
\***Factual Consistency Rate** also measures for hallucinations and checks whether LLMs can accurately summarise large pieces of text.  
\***HellaSwag** measures common sense with the human score being 95% (papers with code).  
\***SUPERGLUE** measures general language comprehension at degree level.

[image1]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnAAAAA8CAYAAADmFoedAABCAElEQVR4Xu3dB5RsRfU1cMw5izljRsyiKIpZAVERAyqKiqKAiogJMyqiAgYwoQIiYCKJGUWfGTGhImZ95pxz7m/9ym/Pv971zkzPTHdP97zaa/Xqmds3VJ06YVd1ndObXGrfmw1e8oHXbTSve7/mMYOG0eMHP/hB91DDlOF3v/td91BDw0zgZz/7WfdQwyrg+9//fvdQw4TQJ/tNELiNCQd/8PXdQw0jQCNw049G4BpmFY3ATQf6SETDZNAn+0bgRoxznOMcg0022WTw3ve+d+7YrW9968HFL37x6qz/w7nOda7uobHhEpe4RHnXvp/85CeDl73sZXOfnfe85537Gy53ucvN/X2pS11q8Oc//3mw1157VWdsiGkncPpsbIbB5z73ucF//vOfcs0hhxwyd/yc5zxnGcd3vetd5bN//etfg2c84xmDP/zhD4NLXvKS5Zydd9557vxpw2oSOPLyqnHuc597g//J861vfWs573znO1851r3mQhe6UHm/yEUuMrj0pS89uP3tbz+4/OUvP/f52WefPff3WsfHP/7xXrn24RrXuMbc39/85jfLe66j1wGi5Pid73znwQte8ILy2Xe+853BE57whMG///3vwV//+tdy3gc/+MG5ayaBSRO4K17xiuX9POc5T+eTfgw7DvU5dJcNRP43u9mGsdi5xx9//GDTTTctf5944omDBz3oQeWzffbZp4zHd7/73Q2uGTf6SMS4EJle73rX6370P6Cj88n/i1/84gb/89diQeJBNy7kf7E5cdG9//nPf5b329zmNoNrX/vac+dMCn2ybwRuhKAodZCkCI9+9KMLgTPwn/3sZwc3utGNBje/+c3L/9e//vWLAmyxxRaDC1/4wtWdxoN999138Otf/3rwzne+c/DUpz61kBQO6vGPf3xRVEaArGkbArfDDjsMLnCBC5T/XYfACaznP//5y/0cj7JPO4H74x//WIK+PnOYF73oRQcf+chHBle/+tUHb3jDG0q/4gC8/+1vfxvstNNOGzgFDtP/IRHudYUrXGHwta99bfD3v/+9HLvsZS87d/60YTUJ3P3vf//B7rvvPvjwhz9cHODvf//7Ery23HLLOWe4yy67lPeQ53Xr1m0gf8f32GOP8rfxo7t00ntN4nK/tY7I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>