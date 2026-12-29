# Answer key

Written from the transcripts of the course videos and lessons from Anthropic Academy's *AI Capabilities and Limitations*. `*` marks an essential point. **Watch for** lists common errors. **Beyond the video** marks places where the video simplifies; accept either version, and mention the difference in the feedback.

From *AI Capabilities and Limitations*, the key covers the four main lessons: Next Token Prediction, Knowledge, Working Memory and Steerability. It does not cover the introduction or the closing module.

## Level 1: basic understanding

### 1. How LLMs work
**Q:** In plain language, what is a large language model and how does it produce text?
- *It is trained on huge amounts of text to predict the next word (token), and it generates text by doing this repeatedly.
- *Training adjusts its internal parameters to reduce the gap between its predictions and the actual text.
- It is a foundation model for text; the video sums it up as data + architecture (a transformer) + training. It can then be fine-tuned on a smaller dataset for a specific task.
- **Watch for:** saying it looks answers up in a database.
- Video: [How Large Language Models Work](https://www.youtube.com/watch?v=5sLYAQS9sWQ)

### 2. AI, machine learning, deep learning and generative AI
**Q:** How do AI, machine learning, deep learning and generative AI relate to each other?
- *They are nested: machine learning is part of AI, and deep learning is part of machine learning.
- *Machine learning finds patterns in data instead of following programmed rules; it predicts and spots outliers.
- Deep learning uses neural networks with many layers, which makes results hard to explain. Generative AI creates new content and builds on foundation models such as LLMs.
- **Watch for:** treating AI and generative AI as the same thing.
- Video: [AI, Machine Learning, Deep Learning and Generative AI Explained](https://www.youtube.com/watch?v=qYNweeDHiyU)

### 3. Context windows
**Q:** What is a context window, and what happens when a conversation becomes longer than it?
- *It is the model's working memory: the maximum number of tokens it can consider at once.
- *Earlier content that no longer fits is unavailable, so the model may guess and hallucinate.
- System prompts, attached documents, code, retrieved text and the model's own replies all take up space. One English word is about 1.5 tokens.
- **Watch for:** confusing it with training data or permanent memory.
- Video: [What is a Context Window?](https://www.youtube.com/watch?v=-QVoIxEpFkM)

### 4. Hallucinations
**Q:** What is a hallucination, and why do language models produce them?
- *Output that departs from facts or from the context, while often sounding plausible.
- *Causes: errors or gaps in training data, the way text is generated, and unclear or contradictory input.
- To reduce them: specific prompts, lower temperature, several examples in the prompt.
- **Watch for:** saying the model lies on purpose, or that hallucinations can be removed completely.
- Video: [Why Large Language Models Hallucinate](https://www.youtube.com/watch?v=cfqtFvWOfg0)

### 5. Probabilistic versus deterministic
**Q:** A company automates refund decisions. How does a business-rules engine differ from an AI agent here?
- *Rules are deterministic: the same input always gives the same output.
- *An agent is probabilistic: it picks from a distribution of likely responses, so the same request can get different decisions.
- Rules suit well-defined, structured, regulated decisions, and the rule is also the explanation. Agents suit messy input that needs judgment.
- A hybrid is common: rules first, then the agent for unclear cases, then guardrails and a human for high stakes.
- **Watch for:** claiming agents have replaced rules.
- Video: [AI Agents vs Business Rules](https://www.youtube.com/watch?v=i1ZmNUbRGD4)

### 6. Synthetic data
**Q:** What is synthetic data, and when would a business use it?
- *Artificially generated data that copies the properties of real data.
- *Useful when real data is scarce, sensitive or expensive, such as financial or medical records.
- It can come perfectly labelled and may reduce bias. Its limit: it misses the variety and surprises of real life.
- **Watch for:** calling it anonymised real data.
- Video: [What is Synthetic Data?](https://www.youtube.com/watch?v=HIusawrGBN4)

### 7. Tool calling
**Q:** What is tool calling, and why does an LLM need it?
- *It connects a model to outside data or functions, such as APIs, databases or code.
- *The model only proposes which tool to call and with what input. The application (or a library) runs it and returns the result, which the model uses in its answer.
- A tool definition has a name, a description and input parameters.
- **Watch for:** saying the model runs the tool itself.
- **Beyond the video:** it says "embedded" tool calling stops hallucinations. It handles execution and retries, but a model can still choose the wrong tool or misread the result.
- Video: [What is Tool Calling?](https://www.youtube.com/watch?v=h8gMhXYAv1k)

## Level 2: explaining how it fits together

### 8. Transformers
**Q:** What made transformers an improvement over earlier language models?
- *Attention: the model weighs how relevant every other part of the input is to each word.
- *They process a sequence in parallel, where recurrent networks work in order, so training is much faster.
- They are pre-trained on unlabelled data and then fine-tuned.
- **Beyond the video:** it describes an encoder and a decoder, as in translation. GPT-style models use only the decoder part.
- Video: [What are Transformers?](https://www.youtube.com/watch?v=ZXiruGOCn9s)

### 9. Embeddings
**Q:** What is an embedding, and why is it useful?
- *A numeric vector that represents meaning; items with similar meanings lie close together.
- *Machine learning needs numbers, and distance between vectors lets it measure similarity.
- Uses: search, classification, recommendations. Older methods give a word one fixed vector; transformers give context-dependent ones ("bank" of a river or for money).
- **Watch for:** saying embeddings match keywords.
- Video: [What are Word Embeddings?](https://www.youtube.com/watch?v=wgfSDrqYMJ4)

### 10. Vector databases
**Q:** How does searching a vector database differ from searching an ordinary SQL database?
- *It stores embeddings and finds the items most similar in meaning, where SQL typically matches exact values in tables.
- *It handles unstructured data such as text, images and audio.
- Benefits: flexibility, scale to billions of vectors, speed. Often used for RAG, recommendations and image search.
- Video: [What is a Vector Database?](https://www.youtube.com/watch?v=t9IDoenf-lo)

### 11. Retrieval-augmented generation
**Q:** What two weaknesses of LLMs does RAG address, and how?
- *Answers without a source, and outdated knowledge.
- *It first retrieves relevant content from a data store, then generates an answer from the instruction, the retrieved content and the question.
- You update the data store instead of retraining. It can cite evidence and say "I don't know".
- Limit: if retrieval is poor, answerable questions go unanswered.
- **Watch for:** saying RAG retrains the model, or guarantees correct answers.
- Video: [What is Retrieval-Augmented Generation?](https://www.youtube.com/watch?v=T-D1OfcDW1M)

### 12. Prompt versus context engineering
**Q:** What is the difference between prompt engineering and context engineering?
- *Prompt engineering is wording the instruction well: roles, examples, chain of thought, constraints.
- *Context engineering is designing everything the model sees: prompts, memory, state, retrieved documents and tools. Prompting is one part of it.
- Example: a travel agent books Paris, Kentucky because it lacked the calendar and the travel policy.
- Video: [Context Engineering vs. Prompt Engineering](https://www.youtube.com/watch?v=vD0E3EUb8-8)

### 13. MCP and APIs
**Q:** What is MCP, and how does it differ from an ordinary API?
- *MCP (Model Context Protocol) is an open standard, introduced by Anthropic in late 2024, for connecting AI applications to data and tools.
- *Every MCP server speaks the same protocol and an agent can discover its capabilities at runtime. Each API has its own design, and a developer must adapt to changes.
- They are layers: many MCP servers wrap an existing API. Analogy: a USB-C port. It offers tools, resources and prompt templates.
- **Watch for:** saying MCP replaces APIs.
- Video: [MCP vs API](https://www.youtube.com/watch?v=7j1t3UZA1TY)

### 14. AI agents
**Q:** What makes a system an AI agent, and when is an agent the wrong choice?
- *An LLM controls the process: it plans, acts with tools, observes the results and adjusts (the ReAct pattern).
- *For narrow, well-defined problems a fixed program is more efficient; agents suit complex and varied tasks.
- Three capabilities: reasoning, acting, memory. An agent is a kind of compound AI system. A human usually stays in the loop.
- **Watch for:** calling every chatbot an agent.
- Video: [What are AI Agents?](https://www.youtube.com/watch?v=F8NKVhkZZWI)

### 15. Agent skills
**Q:** What does an agent skill add that the model does not already have?
- *Procedural knowledge: how to do a specific job step by step.
- *It is a folder with a `SKILL.md` file whose name and description tell the agent when to use it.
- Progressive disclosure: only name and description load at first, then the instructions, then scripts and references if needed.
- MCP gives access to tools, RAG gives facts, fine-tuning changes the weights, skills give know-how. Review skills before installing them, since they can run scripts.
- Video: [What AI Agent Skills Are and How They Work](https://www.youtube.com/watch?v=Lg-meK5IU8Q)

### 16. Memory
**Q:** What are the four types of memory an AI agent can have?
- *Working (the context window), semantic (facts and rules), procedural (skills) and episodic (what happened before and what was learned).
- *Not every agent needs all four: a password-reset agent may need only working and procedural memory.
- Episodic memory is hardest, because the system must decide what to forget.
- Video: [The Four Types of Memory Every AI Agent Needs](https://www.youtube.com/watch?v=BacJ6sEhqMo)

### 17. The AI stack
**Q:** Beyond the model itself, what layers does a complete AI system need?
- *Infrastructure, models, data, orchestration and application (all or most of these).
- *Choices in every layer affect quality, speed, cost and safety.
- Data covers what the model lacks, for example after its knowledge cutoff. Orchestration plans, executes and reviews. Application covers interface and integrations.
- Video: [What Is an AI Stack?](https://www.youtube.com/watch?v=RRKwmeyIc24)

### 18. Benchmarks
**Q:** How do LLM benchmarks work, and why should a business not choose a model on benchmark scores alone?
- *They test models on standard tasks and score them with a metric such as accuracy.
- *They may miss your specific or unusual cases, models can overfit to them, and they stop being useful once models reach the top score.
- Karpathy also warns that a popular leaderboard has become "gamed" and suggests trying several models on your own tasks.
- Video: [What are Large Language Model Benchmarks?](https://www.youtube.com/watch?v=kDY4TodQwbg)

### 29. Next token prediction: where to check
**Q:** You ask an AI tool to write a short market report. Which parts would you check first, and why?
- *The specific details: names, dates, statistics, quotes, citations and URLs. Made-up content concentrates there, and it can sound just as confident as the rest.
- *The reason: the model writes word by word based on what tends to follow what, so it can produce what sounds true without knowing whether it is true.
- It is strongest on familiar patterns, such as summarizing, reformatting and explaining common concepts, and weakest on new or rarely covered topics.
- Features that help: citations, showing uncertainty, limiting the output to allowed formats, and a second step that checks the first. They reduce the problem but do not remove it.
- **Watch for:** trusting a claim because it is precise or sounds confident, or describing the model as a search engine.
- Course: [AI Capabilities and Limitations](https://www.coursera.org/learn/ai-capabilities-and-limitations), module 2 (Next Token Prediction)

### 30. What a model knows and does not know
**Q:** Your manager wants to use an AI tool to answer questions about a local tax rule that changed last month. What would you warn them about, and what would you do instead?
- *The model's knowledge comes from its training data and stops at a knowledge cutoff, so without tools it cannot know about a change after that date. It may present the old rule as current.
- *Give it the information: turn on web search, connect it to documents (RAG or other tools), or paste the current rule into the prompt.
- Its knowledge is also uneven: strong on topics that appeared often and consistently in training, thin on rare, niche, local or contested ones.
- Other typical failures: it inherits bias about what counts as "normal", and it cannot reliably say where its knowledge came from.
- **Watch for:** assuming the model always browses the internet, or that it will always say when its information is out of date.
- Course: [AI Capabilities and Limitations](https://www.coursera.org/learn/ai-capabilities-and-limitations), module 3 (Knowledge)

### 31. Working with a limited memory
**Q:** A colleague corrected an AI assistant yesterday, and today it makes the same mistake in a new chat. Why does that happen, and what should the colleague do?
- *The model does not learn from corrections. It only responds to what is in its context window now, and a new chat starts empty.
- *Give the important context again, or store it where the tool loads it each time: a project, saved instructions, reference documents or a memory feature.
- In long chats or documents, put the most important material first, split long work into parts, and start fresh when needed. Details buried in the middle are easily missed.
- The limit is a cliff, not a slope: things work until the material no longer fits, and content can drop out without a warning.
- **Watch for:** saying the correction retrained the model, or that a larger context window solves the problem completely.
- Course: [AI Capabilities and Limitations](https://www.coursera.org/learn/ai-capabilities-and-limitations), module 4 (Working Memory)

## Level 3: judgment and application

### 19. Pre-training and post-training
**Q:** Karpathy describes a base model as an "internet document simulator". What does he mean, and what turns it into an assistant?
- *After pre-training, the model continues text with the statistics of internet documents; it does not aim to answer questions.
- *Post-training on example conversations made by human labelers turns it into an assistant, so its answers imitate a skilled labeler following company instructions.
- Pre-training takes most of the computation; post-training is much cheaper. Reinforcement learning follows as the third stage.
- **Watch for:** saying the assistant's personality comes from pre-training.
- Video: [Karpathy on LLMs](https://www.youtube.com/watch?v=7xTGNNLPyMI)

### 20. Parameters versus context
**Q:** Why does pasting a document into the prompt usually give better answers about it than relying on what the model learned in training?
- *Knowledge in the parameters is a vague recollection; it is statistical and best for things that appeared often.
- *Text in the context window works like working memory: the model can use it directly.
- That is also why web search and RAG help.
- Limit: very long contexts cost more, and models use information in the middle less well.
- Videos: [Karpathy on LLMs](https://www.youtube.com/watch?v=7xTGNNLPyMI), [What is a Context Window?](https://www.youtube.com/watch?v=-QVoIxEpFkM)

### 21. Uneven abilities
**Q:** How can a model solve olympiad-level maths but fail to count the letters in "strawberry"? What should a business learn from that?
- *Models see tokens, not letters, and they are poor at counting.
- *Abilities are uneven ("Swiss cheese"): excellent in many areas with unpredictable holes. So check the work and stay responsible for it.
- Each token allows only limited computation, so let the model work in steps or use code.
- Video: [Karpathy on LLMs](https://www.youtube.com/watch?v=7xTGNNLPyMI)

### 22. Learning from human feedback
**Q:** What is reinforcement learning from human feedback, and what can go wrong with it?
- *Humans rank answers, a reward model learns to imitate those rankings, and the language model is trained to score well.
- *The reward model is only an imperfect simulation of human judgment, and the model can learn to game it.
- Ranking is easier for people than writing an ideal answer, which is why the method helps.
- Strong link: rewarding what people like can also reward flattery (sycophancy).
- Video: [Karpathy on LLMs](https://www.youtube.com/watch?v=7xTGNNLPyMI)

### 23. Reasoning models
**Q:** When would you pay for a reasoning model instead of a standard LLM?
- *For multi-step problems such as maths, planning or debugging: it works through steps and checks itself before answering.
- *The price is more computation, cost and waiting time, so simple tasks suit a standard or smaller model.
- They are built from a pre-trained LLM with reasoning-focused tuning and reinforcement learning. DeepSeek-R1 is Karpathy's example.
- **Watch for:** saying reasoning models are always better.
- Video: [What Are Large Reasoning Models?](https://www.youtube.com/watch?v=enLbj0igyx4)

### 24. Prompt injection
**Q:** Your company launches a customer chatbot that reads incoming emails. What is prompt injection, and how would you limit the risk?
- *Input that makes the model follow an attacker's instructions, because models do not separate instructions from data cleanly.
- *It can be direct (typed by the user) or indirect (hidden in an email, web page or document). Here the indirect kind matters most.
- *Defences (at least two): least privilege, human approval for important actions, input filtering, curated data, monitoring. No single solution is complete.
- **Beyond the video:** it says the input is used to train the system. In normal use a chat does not change the model's weights; the instructions act through the context window.
- Video: [What Is a Prompt Injection Attack?](https://www.youtube.com/watch?v=jrHRe9lSqqA)

### 25. LLM as a judge
**Q:** You want an LLM to grade thousands of chatbot replies. How would you set it up, and which biases would you check for?
- *Direct assessment with a rubric, or pairwise comparison of two answers.
- *Biases: position, verbosity (longer looks better) and self-enhancement (preferring its own output).
- Check by swapping positions, and by comparing a sample with human judgments.
- Video: [LLM as a Judge](https://www.youtube.com/watch?v=trfUBIDeI1Y)

### 26. Explainable AI
**Q:** A bank's AI blocks a customer's payment. Why does explainability matter, and what would a useful explanation contain?
- *It builds trust, supports regulation, and lets the affected person understand and challenge the decision.
- *A useful explanation gives the main factors, how much each counted, and what would have changed the outcome.
- It also helps find errors and drift, when performance falls because real data differs from training data. Methods named: LIME and DeepLIFT.
- Video: [What is Explainable AI?](https://www.youtube.com/watch?v=jFHPEQi55Ko)

### 27. Agents in business workflows
**Q:** Many agent demos fail in production. What makes an agent work in a real business process, such as invoice handling?
- *Narrow scope, integration with existing systems, clear rules, and a human in the loop for exceptions.
- *The hard part is reliable coordination across systems and handling missing or mismatched data, more than the reasoning.
- The agent handles predictable cases and passes unclear or high-risk ones to people.
- Video: [Building AI Agents for Real-World Problems & Workflows](https://www.youtube.com/watch?v=4Vg2aVtrX8k)

### 32. Steering a model
**Q:** You ask an AI tool to make a report shorter. It does, but the most important finding is gone. What went wrong, and how would you improve the request?
- *The model followed the words of the instruction but missed the intent. It follows instructions by continuing patterns, so there can be a gap between what you meant and what you get.
- *State the goal together with the instruction, for example: "Make this shorter, and keep the reader's attention on the key finding." Repeating the same instruction more forcefully does not help.
- Control is strongest with short, concrete instructions you can check, such as format or length. It is weakest with vague requests, long chains of reasoning and exact calculations.
- In work with several steps, small early errors carry through, so add checkpoints. Code execution, visible reasoning, system prompts and structured outputs also help.
- **Watch for:** blaming only the length of the prompt, or suggesting the same instruction in stronger words.
- Course: [AI Capabilities and Limitations](https://www.coursera.org/learn/ai-capabilities-and-limitations), module 5 (Steerability)

### 28. Choosing the right use case
**Q:** A manager wants generative AI for the company's sales forecast. How would you advise them?
- *Start from the business problem and ask whether generative AI is needed; established forecasting models usually do this for a fraction of the cost.
- *Consider need, capabilities, integration with existing systems, and skills.
- Generative AI could still help around the forecast, for example by explaining it in writing.
- Video: [Select the right AI use case for your business](https://www.youtube.com/watch?v=C1ecR-sIE1A)
