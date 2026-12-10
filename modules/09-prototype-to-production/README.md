# Module 09: From Prototype to Production

![Module 09: From Prototype to Production](./images/banner.png)

> *Originally published on LinkedIn: [From Prototype to Production](https://www.linkedin.com/pulse/from-prototype-production-nejla-nur-ya%C5%9Far-hhavf/)*

A prototype calls a hosted endpoint a few times a day. A production service is called by users and agents all day and has to meet a budget, a latency target, and data rules. This article from the very last module covers where a model can run, how to serve it with **NVIDIA NIM**, how to get a GPU in minutes with **NVIDIA Brev**, and what a production deployment must answer on sizing, cost, scaling, monitoring, and safe releases.

The thread through all of it is that the API stays the same. Code written against an OpenAI-compatible endpoint keeps working when the model moves.

## 1. What Changes in Production

* **Callers.** Users and agents all day instead of you a few times a day.
* **Traffic.** Bursts and concurrent requests instead of one request at a time.
* **Data.** Private data with rules about where it may go instead of test data.
* **Failures.** Users notice them and someone gets paged. A prototype can simply retry.
* **Cost.** A budget replaces free trials and a few dollars of spend.
* **Change.** Edits must be tested, gated, and reversible.

Because hosted endpoints, NIM, and most serving stacks speak the same OpenAI-compatible API, moving a model is a configuration change. Agent code from earlier work needs no rewrite—though you still have to test after the move.

## 2. Three Ways to Serve a Model

* **Hosted API.** Calls work in minutes and your data goes to the provider. You pay per token. The free endpoints on `build.nvidia.com` are for prototyping and evaluation and carry rate limits.
* **Self-hosted NIM.** An NVIDIA container that runs on your own GPU in your cloud or data center. It takes minutes to an hour to start. Data stays in your environment and you pay for GPU hours.
* **Your own serving stack.** Run **vLLM** or **SGLang** directly and tune everything. This gives maximum control and maximum work.

## 2b. Where the GPUs Come From

From least to most control, there are four places:

* **Hosted inference APIs.** The provider runs the GPUs. Examples are `build.nvidia.com` for prototyping and the partner endpoints listed on each model page. A cloud model service such as **Amazon Bedrock** serves Nemotron models as serverless endpoints.
* **Cloud service providers.** AWS, Azure, Google Cloud, and Oracle Cloud rent GPU virtual machines or managed Kubernetes and ML platforms. Your data and identity may already live there.
* **NVIDIA Cloud Partners.** GPU clouds built on NVIDIA reference architectures. Examples include CoreWeave, Crusoe, Nebius, and Lambda. They range from one GPU to clusters of thousands. **NVIDIA DGX Cloud Lepton** lets you pick GPUs by region across participating partners and run dev pods, batch jobs, and inference endpoints.
* **Your own hardware.** DGX systems in a data center or a **DGX Spark** on your desk. The Spark is a small Blackwell-based box that supports models up to around 200 billion parameters. Because the architecture matches larger systems, you can build on it and scale up later. Up to eight can be chained for local LLM work where private data matters.

Lean toward a cloud service provider when your data, identity, and other services already live there. Lean toward a cloud partner when GPU capacity and scale come first or when you need a regional or sovereign provider.

## 3. Running NIM on a Cloud You Already Use

* **Kubernetes path.** Amazon EKS, Azure Kubernetes Service, Google Kubernetes Engine, and Oracle Kubernetes Engine. Add GPU nodes and the **NVIDIA GPU Operator** and deploy the same Helm chart or **NIM Operator**. The deployment moves easily between clouds.
* **Managed platform path.** Amazon SageMaker AI, Microsoft Foundry, and Google Vertex AI. The platform runs the endpoint, scaling, and access control. There is less to operate, but you are more tied to that cloud.

Two tips apply: check your GPU quota in the region before you start, and on managed platforms check how the **NVIDIA AI Enterprise** license is billed because some include it in the hourly price.

## 4. Hosted Endpoints in Production

A **serverless endpoint** charges per token and hides the GPUs. It suits spiky and low traffic, but has rate limits and latency that depends partly on other customers. A **dedicated endpoint** runs on a GPU reserved for you and bills by the hour, giving predictable latency.

Before committing, check the rate limits, quota, and price at your expected volume. Ask whether prompts are retained or used for training and which region it runs in. Ask what support is offered and when model versions are retired, and plan a fallback.

## 5. Where Fine-Tuning Fits

Fine-tuning and training are bursty workloads: they need several GPUs for hours and then none. A managed fine-tuning API is the least work—SageMaker AI offers serverless fine-tuning for a Nemotron Nano model where you bring the data and evaluation. **NVIDIA NeMo Customizer** is a microservice you run on your own Kubernetes with APIs for LoRA, full supervised fine-tuning, and distillation.

You can also run a training framework yourself on rented GPUs through Brev or a cloud partner, while large runs suit cloud provider or partner clusters. NIM can load LoRA adapters at startup, and a model-free NIM serves fully fine-tuned weights.

## 6. Eight Questions That Decide Where a Model Runs

* **Data.** Can prompts leave your environment at all?
* **Region.** Where must data stay and how close are your users?
* **Capacity.** Is the GPU you want available in the numbers you need?
* **Volume.** Steady high traffic keeps a GPU busy so paying by the hour is cheaper; spiky traffic favors paying per token.
* **Customization.** Fine-tuned weights need an endpoint that can load them.
* **Integration.** Identity, private networking, and where your data lives often point to the cloud you already use.
* **Operations.** Who upgrades, patches, monitors, and takes the support call?
* **Portability.** With the same API and containers everywhere, this is not a one-way door—you can start in one place and move later.

## 7. Inside a NIM

A NIM packages a model with an inference engine and a production-ready API. A request flows through three layers:

1. **NIM proxy:** Exposes the OpenAI-compatible API, health checks, and optional TLS.
2. **NIMLib:** Detects your GPU, picks the best configuration profile, and downloads the matching weights.
3. **Inference engine:** Does the work using **vLLM** or **SGLang** with NVIDIA optimizations.

Since NIM 2.0, each image ships one engine and passes its metrics and parameters through unchanged, so a dashboard built for vLLM or SGLang works as is. The endpoints you will use cover chat completions, the models list, metadata, live and ready checks, and metrics.

If NIM runs vLLM or SGLang inside, why not run them directly? The settings are the same building blocks. What NIM removes is the setup and validation burden of finding an engine version that works with the model and choosing precision, parallelism, and memory settings. It also saves working out which GPUs fit, building health checks, and tracking security patches. You get a tested model and runtime combination, a profile picked for your GPU, and a support matrix with memory estimates and signature verification. The certified offering adds CVE-patched images on a documented schedule. You keep control: you can override the profile, context length, and parallelism, and pass any engine flag through `NIM_PASSTHROUGH_ARGS`.

## 8. Model-Specific and Model-Free NIM

* **Model-specific NIM.** One model per image with curated weights, a validated quantization profile, and tuned runtime settings. This is the best choice for widely used models.
* **Model-free NIM.** One image where you name the model at startup from NGC, Hugging Face, cloud storage, or a local folder. It uses optimized settings if the model matches a built-in recipe and generates a profile otherwise. It suits custom-trained models, brand-new models on day zero, and teams whose security group would rather approve one image than many.

## 9. Profiles and Memory Sizing

A profile is a pre-validated configuration of engine, precision, and GPU count. The name tells you a lot: a profile named `vLLM FP8 TP8 PP2` uses floating-point 8 precision with 8-way tensor parallelism and two pipeline stages. Other precisions include `BF16` and `NVFP4`.

Running the container with the `list-model-profiles` command shows which profiles are compatible and which are low on memory. It can also suggest a fix, such as limiting the context with `max-model-len 4096`. In production, pin the profile with `NIM_MODEL_PROFILE` so a node with a different GPU does not silently change your configuration. The metadata API shows the same information before you pull an image.

Size memory with simple arithmetic: weights take parameters times bytes per parameter. A 30-billion-parameter model needs about 60 GB in `bfloat16`, about 30 GB in `FP8`, and less with `NVFP4`. The remaining memory holds the KV cache and activations, which decides how long a context you can serve and how many requests run at once. A 30B model in `bfloat16` fits on one 80 GB H100 with about 20 GB left for the cache. If memory is too tight, use lower precision, a shorter context, or more GPUs.

## 10. Licensing and Key Settings

* **NIM.** For trying new models quickly. NVIDIA publishes these within 72 hours of a model release after validating on a small set of GPUs. It is free under its license terms with community support.
* **NIM certified, feature branch.** Broad hardware validation and a documented update cadence for teams that want newer capabilities. Enterprise support needs an NVIDIA AI Enterprise subscription.
* **NIM certified, production branch.** A stable baseline with predictable security maintenance. Requires NVIDIA AI Enterprise.

Model pages on `build.nvidia.com` offer a 90-day NVIDIA AI Enterprise evaluation. Read the license terms for your use case. A handful of settings covers most deployments:

* **`NGC_API_KEY`.** Pulls the image and weights. Optional for some public NIMs, but harmless to set.
* **Cache mount.** Mount a local folder at the NIM cache path so restarts skip downloading tens of gigabytes.
* **`NIM_MODEL_PROFILE`.** Pins the profile.
* **`NIM_SERVED_MODEL_NAME`.** Sets the model name the endpoint reports.
* **Max model length.** Caps context to free memory for more concurrent requests.
* **Log level and JSONL logging.** Info level shows the resolved configuration, and JSON lines suit log collectors.
* **`NIM_PASSTHROUGH_ARGS`.** Passes extra engine flags such as tool call parsers or reasoning settings.

## 11. Brev for GPUs in Minutes

**NVIDIA Brev** works like a marketplace across cloud providers. You see GPU types, regions, and live prices in one console. An instance is a virtual machine with NVIDIA drivers, CUDA, Docker, Python, and Jupyter already installed so you skip the setup that usually eats the first hour. Capacity comes from partners such as AWS, Google, Nebius, and Crusoe.

* **Launchables.** Bundle hardware, software, code, and exposed ports into a shareable one-click link. They suit workshops, demos, team onboarding, and reproducing results. Anyone deploying can pick different hardware. Put credentials in launch parameters so each user enters their own and never bake keys into the image.
* **CLI and IDE.** Open an instance straight from a terminal, VS Code, or Cursor. A Brev skill also exists for coding agents such as Codex and Claude Code—an agent can list available GPUs for a model size and budget, create the instance, and run tests.
* **CPU instances.** Cheap isolated sandboxes for agents that call hosted endpoints.
* **Brev Connect.** Brings your own DGX Spark or DGX Station into the same workflow.

## 12. Lifecycle and Billing

A running instance bills by the hour. A stopped instance stops compute charges but still pays for storage. Deleting removes everything. Restarting a stopped instance needs the same GPU type, provider, and region, and popular GPUs can run out of capacity in the meantime.

Workspace folders, Docker images, and cache survive a stop while temporary storage does not. Always back up work to GitHub or copy it to your own machine before stopping or deleting. Forgetting to stop an instance is the classic mistake—in one workshop, a forgotten instance burned through a whole credit quota in a few hours.

## 13. Brev Commands

* `brev login` — Opens a browser to authenticate.
* `brev search` — Finds GPUs such as an H100 and can sort by price or output JSON.
* `brev create` — Provisions an instance with a minimum VRAM. With no options, it picks the cheapest GPU with at least 20 GB, and a dry-run flag previews the choice.
* `brev shell` — Connects over SSH.
* `brev port-forward` — Tunnels a port from the instance to your laptop.
* `brev exec` — Runs a command remotely without opening a shell.
* `brev stop` and `brev delete` — Stop billing for compute and remove everything.

One security point matters here: a NIM container does not check an API key by default, so anyone who can reach port `8000` can use your GPU. Port forwarding is the safe default because it builds an SSH tunnel and the NIM appears only on `localhost`. A Brev tunnel gives a public URL behind a browser sign-in, which suits sharing a web interface with teammates, but scripts cannot use it. Avoid opening the port to the internet for an unauthenticated API. For production, put an authenticating gateway with TLS in front and keep keys in a secret store—writing keys into a shell profile stores them in plain text.

## 14. The Deployment Walkthrough in Six Steps

1. **Create the instance.** Search for an H100 with at least 80 GB of VRAM, create it, and connect with `brev shell`. Run `nvidia-smi` to confirm the GPU. Billing has started.
2. **Start the NIM.** Set the NGC key and a cache folder and run the container using the command from the model's deploy page on `build.nvidia.com`. Use `docker logs` to see the detected GPU, selected profile, and weight download.
3. **Check health.** The live endpoint answers once the process is up, while the ready endpoint succeeds only after the model is fully loaded. Query the models endpoint for the served name—it can differ from the ID on `build.nvidia.com`, so check instead of assuming. The metadata endpoint shows the selected profile.
4. **Connect your client.** Forward port `8000` and point the same OpenAI client at `localhost`. Change only the base URL and use a placeholder key and the served model name. Agent loops, tool calls, and agent toolkit configs built earlier work unchanged.
5. **Measure.** Use **NVIDIA AIPerf**, which the NIM documentation recommends.
6. **Clean up.** Stop the container, stop the instance, and delete it once everything is backed up.

## 15. Benchmarking and Cost

**AIPerf** runs the same benchmark at several concurrency levels, such as `1`, `8`, and `32` requests in flight. It reports four numbers:

* **Time to first token (TTFT):** How long a user waits before text appears.
* **Inter-token latency (ITL):** How smoothly it streams.
* **Output token throughput:** Total tokens per second across everyone.
* **Per-user throughput:** What each person actually experiences.

As concurrency rises, total throughput climbs because the GPU batches requests, but each user waits longer. The right operating point is the highest load that still meets your latency budget.

Four rules make benchmark numbers predict production:

* **Benchmarking and load testing are different.** AIPerf measures model speed. Tools such as k6 or Locust test the whole service including gateway, autoscaling, and network. You need both.
* **Use your real traffic shape.** Agent workloads have long tails. In one trace, the median request produced 399 tokens while the mean was 2,455—a fixed 400-token test would underestimate the work. AIPerf can replay real traces.
* **Record the configuration of every run.**
* **Never compare a synthetic run with a trace replay.**

Cost per token is simple arithmetic: divide the GPU price per hour by tokens per hour. A $4/hour GPU producing 2,000 tokens per second works out to about $0.56 per million output tokens. Use the throughput at your latency budget and not the peak at the highest concurrency, and include idle hours and engineering time.

A busy GPU is cheap per token and an idle one is expensive. Levers include batching and autoscaling to keep it busy, lower precision such as `NVFP4`, and smaller models wherever they are good enough. A system of several models beats one model for everything. Right-size the GPU to the profile and use prefix caching because agents resend the same long system prompt and tools at every step—in one earlier case, a 30B model cut the cost of a daily job roughly tenfold.

## 16. Troubleshooting

* **`401` when pulling the image.** Log in to `nvcr.io` with your NGC key.
* **Out of GPU memory.** The profile does not fit. Shorten the context with max model length, use lower precision, or use a bigger GPU.
* **Not responding yet.** The model may still be loading. Follow `docker logs`.
* **Model not found.** Use the exact name from the models endpoint.
* **Connection refused on the laptop.** The tunnel is missing or the local port is busy. Try another port such as `8009`.
* **A stopped instance will not start.** The GPU has no capacity right now. Wait or recreate it and keep backups.

## 17. Kubernetes with the NIM Operator

A single GPU virtual machine is fine for a pilot. At scale, most teams use Kubernetes. The **NVIDIA NIM Operator** makes NIM a native Kubernetes resource with two custom resources:

* **`NIMCache`:** Downloads weights once to a persistent volume so new pods reuse them instead of each pulling tens of gigabytes.
* **`NIMService`:** Declares the deployment with a pinned image tag, pull and API key secrets, the cache to mount, one GPU per pod, and the service port.

The operator creates the pods, configures health probes, and schedules them onto GPU nodes. Prerequisites are Kubernetes 1.26 or later, the NVIDIA GPU Operator, and a storage provisioner.

## 18. Scaling

CPU and memory metrics do not work well for scaling NIM—scale on the **request queue**. A horizontal pod autoscaler can run between one and four replicas and target an average of about 10 waiting requests per pod using the engine's `num_requests_waiting` metric (the exact metric name is engine specific, so check the docs for yours). Cold starts matter because a new pod loads tens of gigabytes and the operator's default startup probe allows up to 20 minutes. Autoscaling reacts in minutes and not seconds, so keep a warm baseline with `minReplicas` and let the cache speed up new pods.

Models that do not fit on one GPU use profiles with tensor parallelism such as `TP2`, `TP4`, or `TP8` inside a node, and NIM also supports multi-node deployments for very large models. For large fleets, **NVIDIA Dynamo** is an open-source framework for distributed inference. It separates the prefill phase that processes the prompt from the decode phase that generates tokens and runs them on different GPUs, and it routes each request to the GPU that already holds the relevant KV cache. Start simple with one GPU and one NIM, measure, add parallelism, and only adopt Dynamo when the numbers call for it.

## 19. Observability and Reliability

* **Metrics.** The metrics endpoint exposes the engine's native metrics for queue length and time to first token. Existing vLLM dashboards work.
* **Logs.** Request IDs let you follow one failing call from an agent step through the engine.
* **Traces.** NIM forwards W3C trace context headers so traces can follow a request across services when tracing is enabled on the engine.
* **GPU health.** The DCGM exporter reports utilization, memory, and temperature.

Reliability starts in the client: put a timeout on every call and set retries. Keep a backup deployment in another zone. Cap max tokens and agent steps so one request cannot run away. Stream long answers so users see progress, and shed load early with a clear busy response before the queue grows so long that every request times out.

## 20. Security

* Never put API keys in an image—use a secret manager or launch parameters.
* Pin image tags and verify model signatures.
* NIM supports air-gapped deployment for environments with no internet access.
* Run agents inside a sandbox such as **OpenShell**.
* Self-hosting keeps prompts and outputs in your environment, but logs are data too, so protect them.

## 21. Releases

Every change to the model or serving stack is a release and follows five steps:

1. **Pin** the image tag, profile, and prompts so you know exactly what runs.
2. **Gate** with the evaluation suite and quality gate before shipping.
3. **Canary** by sending a small share of traffic to the new version.
4. **Watch** online evaluations and metrics against the old version.
5. **Promote or roll back** by switching tags.

A release is more than a new model—it includes a fine-tune, a new image or engine version, a different profile or precision, and changed prompts, tools, or LoRA adapters. Canaries and online evaluation catch what an offline gate misses before every user sees it.

## 22. The Production Checklist

* **Quality.** An evaluation suite with error bars.
* **Security.** Threat model, least-privilege tools, sandbox, and request rails.
* **Serving.** Profile, cache, health probes, and pinned tags.
* **Performance.** AIPerf results on your own traffic shape.
* **Cost.** Cost per million tokens including idle time.
* **Observability.** Metrics, health probes, and request IDs that connect to traces.
* **Release.** Canaries, online evals, and a one-step rollback.

## 23. Working with Coding Agents

Agents can speed up GPU work. A coding agent connected to Brev can suggest a GPU for a given model size and budget, create the instance, run a benchmark, and push results to GitHub. The human still defines the problem and verifies the output. Models can hallucinate, so look at the benchmark plot yourself—for high-stakes work, review everything. Agents also make good troubleshooters for instance problems.

## The Whole Series in One View

* Models turn tokens into text and sampling controls randomness.
* Calling a model from code means requests, responses, finish reasons, and structured output.
* Prompts are engineered inputs with schemas, validation, and repair loops.
* Production RAG depends on good extraction, chunking, embedding, and reranking.
* Tool calling and MCP connect models to live data and actions.
* An agent is a loop and everything around it is the harness.
* Evals and judges measure systems whose outputs vary.
* Security means designing around the fact that injection will sometimes succeed.
* Serving and scaling turn a working prototype into a service.

## Key Takeaways

* **Prototype on `build.nvidia.com`** and choose production placement by data, region, capacity, and volume.
* **NIM packages a model** with an inference engine and an OpenAI-compatible API. Let it pick the profile and pin it in production.
* **Size memory with simple arithmetic** and leave room for the KV cache.
* **Brev gives ready GPUs in minutes.** Back up your work and stop instances when finished.
* **Moving a model** is a base URL change and not a rewrite.
* **Benchmark your own traffic** and track cost per million tokens.
* **Scale on the request queue** and keep a warm baseline.
* **Observe every call** and release every change through a gate with a canary.
* **Use coding agents as helpers** while you define and verify the work.

---

*And this marks the end of our series. Keep grinding!*

[← Module 08: Securing Agentic Applications](../08-securing-agentic-applications/) | [Back to Curriculum](../../README.md)