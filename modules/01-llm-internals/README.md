# Module 01: LLM Internals — A Mental Model for AI Engineers

![Module 01: LLM Internals](./images/banner.png)

> *Originally published on LinkedIn: [From text to token to answer: my notes from the first NVIDIA x YTU Startup House bootcamp session](https://www.linkedin.com/pulse/from-text-token-answer-my-notes-first-nvidia-x-ytu-startup-ya%C5%9Far-fhcff/)*

The first session of the AI Engineer Bootcamp run by **NVIDIA** and **YTU Startup House** took place yesterday. Three weeks, nine modules, and a simple promise: you build things on the NVIDIA stack instead of just reading about them.

I'm a junior developer, and I'm writing these posts after every session for one reason: explaining a thing is the fastest way to find out whether I understood it. If it helps you too, even better. Here is what Session 1 covered and the ideas I'm taking with me.

## The Big Picture: A Five-Layer Cake

The kick-off talk framed the AI economy as five layers: **energy, chips, infrastructure, models, and applications**. Governments, utilities, and big investors handle the bottom three. The top two—models and applications—need engineers.

The point that stuck with me: **the cost of trying has collapsed.** What once needed a team and a large cloud budget can now start with one person and a laptop, using open models you can download, run, and fine-tune yourself.

The message to us was simple: *you are already an AI engineer. Pick a problem and build.*

## LLM Internals in Seven Ideas

### 1. An LLM scores the next token, then repeats.
A language model doesn't "write an answer." It scores possible next tokens, picks one, adds it to the text, and does that again and again. Everything else is detail on top of this loop.

### 2. Training and inference are different worlds.
Training adjusts the model's weights. Inference uses fixed weights. When you change temperature or paste a document into a prompt, the model doesn't learn anything new—it just gets different context for this one request.

### 3. Tokens are not words.
`"Caching"` can become two tokens, and a period is a token too. A four-word sentence can cost six tokens. If you budget by word count, your estimates will be off, and the gap can be bigger in languages the tokenizer handles less efficiently. Count tokens, not words.

### 4. The context window is a budget.
System instructions, chat history, retrieved documents, your question, and the answer all share the same limit. With an 8,000-token window and 1,000 reserved for the answer, everything else must fit in 7,000. More history means less room for documents.

### 5. Attention lets each token look at the right earlier tokens.
For each position, the model asks *"what am I looking for"* (**query**), compares it with what other positions offer (**keys**), and blends their information (**values**). A causal mask stops a token from looking at the future. Two things worth separating:

* The **mask** decides who is *allowed* to contribute.
* The **attention weights** decide *how much* each one does.

### 6. Two phases, two kinds of work: prefill and decode.
Reading your prompt (**prefill**) can happen largely in parallel. Writing the answer (**decode**) happens one token at a time. That's why a long prompt with a short answer and a short prompt with a long answer are different workloads even if the token total is the same.

It also explains caching: the model can store the key and value vectors of tokens it already processed (the **KV cache**). If your prompt starts with the same stable text each time, a provider that supports prefix caching can reuse that work.

> **Practical habit:** Put stable instructions and documents first, and the changing part last.

### 7. Fluent is not the same as supported.
This was my favorite part. We looked at a small log: two failed requests (`HTTP 503`) and then a success. Asked *"why did it fail?"*, one answer invented a database corruption and a restart. Another said the log shows two failures and one success, and that the cause isn't recorded. Both followed the "two bullet points" format—only the second was true to the evidence.

A well-formatted answer is not proof of a correct one, and an answer arriving is not permission for your application to act on it. Checking claims against evidence is the application's job, which is exactly what the later modules on structured outputs, RAG, evaluation, and tool calling are for.

## Notes from the Q&A

* **Compressing the KV cache:** There is no universal safe threshold. It depends on the model, hardware, and serving software.
* **Turkish and other non-English languages:** Efficiency depends on the tokenizer, which is trained together with the model. The practical advice was to check benchmarks, measure tokens per word, and test on your own task.
* **Checking whether claims are supported:** Combine retrieval with a reranker and consider an LLM-as-a-judge with a confidence threshold. There is no 100% guarantee, so tune it to your workflow. *(I want to know how to validate the judge itself—that's my question for the evaluation module.)*
* **Slow responses:** No single metric tells you whether the bottleneck is prefill, decode, or memory bandwidth. Look at time to first token (TTFT), time per output token (TPOT), queuing, and network separately.

## Key Takeaways

* **Treat settings like `temperature` and `top-p`** as controls on variation, not on truth.
* **Design prompts** for token budget and cache reuse.
* **Never trust formatting as evidence.** Check claims against sources.
* **Measure before you blame.** Slowness can be the model, the queue, the network, or the cache.

---

[← Back to Curriculum](../../README.md) | [Next: Module 02 — Inference from Code →](../02-inference-from-code/)