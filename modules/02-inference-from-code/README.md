# Module 02: Inference from Code

![Module 02: Inference from Code](./images/banner.png)

> *Originally published on LinkedIn: [From Request to Response: My Notes from the Second Session](https://www.linkedin.com/pulse/from-request-response-my-notes-second-session-nejla-nur-ya%C5%9Far-oktdf/)*

Module 2 of the AI Engineer Bootcamp zoomed in on the layer every AI application depends on and few people look at closely: the inference API. Here is my write-up of what we covered from the HTTP request all the way to validated structured output.

The running example was a FastAPI endpoint that accepts an incident report and returns a classification of it. Each section of the session added one capability on top of that service.

## 1. The Inference API Is Just an HTTP Service

The most useful reframing of the session: calling a model is calling a remote HTTP service, so everything you already know about remote services still applies. That means timeouts, retries, idempotency, rate limiting, untrusted input, and observability.

Main points:

* **Responses can arrive incrementally.** With streaming enabled, you receive a sequence of server-sent events (SSE) with partial output instead of one complete result.
* **Structure is negotiated, not guaranteed.** A JSON schema can be enforced during decoding on some serving stacks, but not on all endpoints. Without enforcement, you may get valid JSON that does not match your schema.
* **Model output is untrusted input.** If a value from the model can reach a dispatcher, an SQL statement, or a shell command, it needs the same validation as a value that came from a user.

## 2. Anatomy of a Chat Completion

The client builds a request body, typically containing the model ID, the messages (the conversation history), and optional parameters such as `temperature`, `max_tokens`, and a streaming flag. It sends this as an HTTPS `POST` to a chat completions (or responses) endpoint. These two schemas have become the industry's common shape, so a compliant endpoint looks similar across providers.

On the server, the pipeline is:

1. Tokenize the messages.
2. Run the model to produce scores over the vocabulary.
3. Let the decoder select one token from those scores, and repeat until a stop condition is met (`max_tokens` reached, or the model decided it was done).
4. Parse the token sequence into the response object and send it back, either complete or as a stream.

Three stages matter for the rest of the module: **decoding** (which decides whether output can be constrained to a schema), **parsing** (which produces `message.content` or `message.tool_calls`), and the **finish reason** (which tells you why generation stopped).

## 3. Getting Access: Hosted Catalog vs. Self-Hosted NIM

Two quick ways to start:

* **The hosted catalog at `build.nvidia.com` (endpoint: `integrate.api.nvidia.com`).** You generate an API key from your profile settings and send it as the authentication header. The key is not a compute allocation: inference runs on NVIDIA's infrastructure, so you need no local GPU, driver, or container.
* **Self-hosted NIM containers.** You download an optimized model configuration as a container and run it on your own local, remote, or cloud hardware. It exposes an OpenAI-compatible API (a `/v1` path on a local port), covering completions and potentially a responses API.

The important part is that the hosted catalog is for prototyping. There is no service level agreement, and rate limits are applied per model and are not published. It is a great place to try the latest open models, but it is not a production environment.

## 4. Not Every Model Is a Chat Model

The request and response shape changes with the modality:

* **Text and vision-language models:** Chat completions, text in and text out, optionally with images in the message content. This is the focus of the rest of the module.
* **Speech models:** Speech recognition and text-to-speech. Audio travels as bytes and chunks, each with its own endpoint and its own notion of streaming. You may need to buffer and concatenate chunks before playback.
* **Embeddings and re-ranking models:** Return vectors and relevance scores instead of generated text. These are the backbone of retrieval and come back in the production RAG module.
* **Image, video, and domain models:** Image generation, OCR, and document parsing, plus domain models for areas like biology, weather, and physics.

Make a habit of reading the model card to see which modalities a model accepts and returns, and then handle pre-processing and post-processing accordingly.

## 5. When the Call Fails: Errors and What to Do About Them

Many failures have nothing to do with the model, and the right fix depends on the error:

* **Bad or expired key (`403` in the session):** Retrying will always fail. Fix or replace the key.
* **Unknown model ID (`404`):** A plain-text body can even make the SDK's JSON parser throw. Retrying will not help. Correct the model ID and confirm the endpoint supports it.
* **Rate limiting (`429`):** This is retryable, with bounded, incremental backoff plus jitter so your token budget has time to recover.
* **Timeouts and `5xx` or gateway errors:** Retry only if repeating the request is safe, and check whether the service itself is down.

Two response headers help with diagnosis on NVIDIA's endpoint: the request ID (useful when contacting support) and an error-source header that distinguishes a gateway rejection from an upstream model error. Exact headers vary by serving layer.

## 6. Client Library Defaults Deserve Attention

With the OpenAI Python SDK, the defaults include a long request timeout (`600` seconds), two maximum retries, and initial and maximum retry delays. These shape the user experience directly, and if you expose your own endpoint, they also govern what your pipeline can absorb. There is a bit of an art to tuning them: a higher timeout makes sense for large contexts or long generations (and for video or audio models), while the right retry count depends on whether you are the API consumer or the one serving it. Defaults differ between client libraries.

## 7. Streaming with Server-Sent Events

Streaming improves perceived latency because the user starts seeing output at the time to first token instead of waiting for the full response. Each chunk carries an ID, an object type, and a delta, and the finish reason stays `null` until generation completes.

* Skip chunks with empty `choices`, then read `delta.content` and append it to a buffer.
* For reasoning models, `delta.reasoning_content` arrives first, and all reasoning chunks precede the first content chunk. Stop sequences are matched against the reasoning text too.
* You can render the buffer live or collect it for parsing and validation before showing anything.

## 8. Cancellation and Billing: Where Money Leaks

This was one of the most practical sections. An abandoned stream keeps generating until the upstream connection closes. The provider has no signal that your client stopped reading other than the connection closing, so if any step in your cancellation chain does not execute, generation continues and is billed for tokens nobody uses.

* In the browser, that means an `AbortController`. On the server, it means awaiting the request, or letting a context manager exit and close the stream.
* A detail from the FastAPI docs: an async task can only be cancelled when it reaches an `await`. A generator with no `await` may keep running after cancellation is requested.
* The usage chunk is sent right before the `[DONE]` marker, so a cancelled stream may never deliver it. Record token counts for cancelled requests by another means, and build observability around interrupted streams.

## 9. Streaming to a Browser

The browser's `EventSource` can only issue `GET` requests with no body or custom headers, so it cannot be used for chat completions, which are `POST` requests. FastAPI has native SSE support (available from version `0.135` in the session's example), with an event source response and server-sent event helpers, plus keep-alive pings and `Cache-Control` and buffering headers so reverse proxies do not hold your tokens back.

## 10. Structured Outputs: Three Layers, None Sufficient Alone

A language model produces a probability distribution over tokens. The JSON structure comes from the components around it, in three layers:

1. **Prompt instruction:** Encourages the format, with no guarantee. The model may add prose before the JSON, wrap it in code fences, or produce malformed JSON.
2. **Constrained decoding:** The serving stack compiles your schema into a grammar and masks the tokens that would violate it, so the output cannot break the schema.
3. **Application validation:** A Pydantic model (types, enumerations, cross-field rules) checks the parsed result.

Enforcement differs by provider. OpenAI and Groq require a `strict` flag, while vLLM and NIM have no `strict` field and enable the grammar when you supply a schema. The difference between JSON mode and a schema is worth remembering: asking for a JSON object gives you valid JSON in most cases, but field types may differ and required fields may be absent. A schema with constrained decoding gives you the declared structure. Parameter names also change across releases (NIM 2.x removed the older extension object, and vLLM `0.12.0` removed the `guided_json` family of parameters), so always follow the docs for your exact serving layer.

## 11. What Constrained Decoding Costs

* **It is CPU-bound.** Mask computation runs on the CPU while the forward pass runs on the GPU. If throughput drops after enabling structured output, suspect CPU saturation before GPU load.
* **Grammar compilation has a cost.** It grows with nesting depth, and a schema that varies between requests is recompiled each time. Cache and reuse stable schemas.

## 12. Valid JSON Can Still Be Wrong

The benchmark cited in the session makes the point well. Across 21 models and 5,000 text records, schema compliance was near perfect, yet the best value accuracy (exact leaf-value match) reached only 83% on text, 67.2% on images, and 23.7% on audio. Conforming to the schema does not mean the content is right.

Four failure modes return `HTTP 200` and parse successfully:

* **Truncation:** Generation stops at `max_tokens` mid-object and the finish reason is `length`. The fix is to continue the request or reduce the context.
* **Refusal:** Structured output APIs expose this as a distinct field rather than free text in the content.
* **Schema-driven fabrication:** Required fields get populated even when the input gives no basis for them. Declare such fields as a union with `null` so the model has an honest alternative.
* **Semantic errors:** The value has the right type and a valid enumeration member, but it is simply wrong. An enumeration forces the model to choose one of its members.

The defense is a deterministic check against the source, such as substring containment between an extracted value and the input text. That runs in application code with no model call. It works for extracted fields, but it cannot verify free-form summaries.

## 13. Tool Calling Uses the Same Path

Structured output and tool calling share the same decoding and parsing path, with a different grammar and a different output field. Structured output lands in `message.content`, while tool calls land in `message.tool_calls`, where the function arguments come back as a JSON string. You have to parse that string and validate it before use.

Server configuration differs by engine. For example, vLLM needs auto tool choice enabled plus a tool-call parser, while SGLang requires the parser and rejects the other flag. How tool calls get produced also varies: some stacks look for special tokens from a fine-tuned model, and with smaller models a custom delimiter parsed in your own code can work better. Dispatch loops, parallel tool calls, and argument authorization come in a later module.

## 14. Streaming Plus Schema Extraction

The same validation applies when you stream: collect the deltas, concatenate them, and validate against your schema at the end. The session's practical checklist was to print deltas as they arrive, record the request ID and status code, confirm whether the model enforces your schema, validate with Pydantic, and then deliberately ask for something the input does not state to confirm your evidence check rejects it.

## 15. From the Q&A: How Do Chat UIs Show Charts and Rich Text?

Rich chat experiences are built by generating, parsing, and rendering incrementally. The model can emit Markdown that a front-end parser renders as formatted text, or call a custom tool (for example, to produce a chart) with a data object that your application turns into a visualization. Which approach works also depends on your serving layer and the model's capability.

## Key Takeaways

* **Treat the inference API like any HTTP service:** timeouts, retries, backoff, observability.
* **Match your error handling to the error:** some are retryable, some are not.
* **Close upstream connections on cancel,** or you pay for tokens nobody reads.
* **Layer your structured output defenses:** prompt, constrained decoding, application validation.
* **Schema-valid does not mean correct.** Validate values against the source.
* **Treat model output as untrusted input,** especially tool arguments.

---

[← Module 01: LLM Internals](../01-llm-internals/) | [Back to Curriculum](../../README.md) | [Next: Module 03 — Prompt Engineering as a Systems Problem →](../03-prompt-engineering-systems/)