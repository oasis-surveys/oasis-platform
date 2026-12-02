# FAQ

Things people ask. Updated when new ones come in.

## Contents

- [Can I just start with OpenAI and add more providers later?](#can-i-just-start-with-openai-and-add-more-providers-later)
- [Which AI providers does OASIS support? Can I use OpenRouter?](#which-ai-providers-does-oasis-support-can-i-use-openrouter)
- [How do I configure Azure OpenAI?](#how-do-i-configure-azure-openai)
- [Which model IDs work today?](#which-model-ids-work-today)
- [Can I run OASIS entirely with open-source models?](#can-i-run-oasis-entirely-with-open-source-models)
- [Can I run this on our institutional HPC / GPU cluster?](#can-i-run-this-on-our-institutional-hpc--gpu-cluster)
- [What about European cloud providers instead of on-prem?](#what-about-european-cloud-providers-instead-of-on-prem)
- [Can I keep my data in the EU when using OpenAI?](#can-i-keep-my-data-in-the-eu-when-using-openai)
- [Do I need approval from OpenAI to use the EU endpoint?](#do-i-need-approval-from-openai-to-use-the-eu-endpoint)
- [Why no Azure OpenAI Realtime voice-to-voice?](#why-no-azure-openai-realtime-voice-to-voice)
- [What's the difference between "modular" and "voice-to-voice"?](#whats-the-difference-between-modular-and-voice-to-voice)
- [Can I use NVIDIA PersonaPlex for self-hosted voice-to-voice?](#can-i-use-nvidia-personaplex-for-self-hosted-voice-to-voice)
- [Do I need an OpenAI API key?](#do-i-need-an-openai-api-key)
- [What templates ship with OASIS?](#what-templates-ship-with-oasis)
- [Why are new agents active by default? Can I make them draft instead?](#why-are-new-agents-active-by-default-can-i-make-them-draft-instead)
- [Where does my data go?](#where-does-my-data-go)
- [How do I delete interview data?](#how-do-i-delete-interview-data)
- [Can I use this for phone interviews?](#can-i-use-this-for-phone-interviews)
- [How many concurrent interviews can it handle?](#how-many-concurrent-interviews-can-it-handle)
- [What server specs do I need for cloud deployment?](#what-server-specs-do-i-need-for-cloud-deployment)
- [Are API keys hidden from participants?](#are-api-keys-hidden-from-participants)
- [Can I pipe data from Qualtrics into the interview?](#can-i-pipe-data-from-qualtrics-into-the-interview)
- [Can the agent end the interview on its own?](#can-the-agent-end-the-interview-on-its-own)
- [How do I deploy OASIS to a server in one command?](#how-do-i-deploy-oasis-to-a-server-in-one-command)
- [How do I update OASIS? Do I need to rebuild containers?](#how-do-i-update-oasis-do-i-need-to-rebuild-containers)
- [Are database migrations applied automatically?](#are-database-migrations-applied-automatically)
- [What's the deal with the license?](#whats-the-deal-with-the-license)
- [What languages are supported?](#what-languages-are-supported)
- [Something is broken](#something-is-broken)

---

<details>
<summary><strong>Can I just start with OpenAI and add more providers later?</strong></summary>

Yes, that's the recommended path. With only `OPENAI_API_KEY` set in `.env` you get text chat (gpt-4o-mini), voice interviews (Whisper STT + gpt-4o-mini-tts), and voice-to-voice (gpt-realtime). Run `docker compose up -d`, open `http://localhost`, create a study from one of the four templates, and you have a working interview link in under a minute.

Add Deepgram, ElevenLabs, Cartesia, Google, Anthropic, Scaleway, Azure, GCP, or self-hosted endpoints whenever you want to swap in something different. You don't have to commit upfront.

</details>

<details>
<summary><strong>Which AI providers does OASIS support? Can I use OpenRouter?</strong></summary>

OASIS has first-class integrations for the providers below. Each one has a dedicated env var (and a matching field in **Settings** in the dashboard, which overrides `.env` at runtime).

**LLM (text generation):**

| Provider | Env var | Model ID format | Notes |
|---|---|---|---|
| OpenAI | `OPENAI_API_KEY` | `openai/gpt-6.2-sol`, `openai/gpt-6-luna`, `openai/gpt-5.6-luna`, ... | Set `OPENAI_USE_EU=true` to route through `eu.api.openai.com`. |
| Anthropic | `ANTHROPIC_API_KEY` | `anthropic/claude-opus-5-5`, `anthropic/claude-sonnet-5-5`, `anthropic/claude-haiku-5-5` | Text only. No native voice-to-voice. |
| Google AI | `GOOGLE_API_KEY` | `google/gemini-3.8-flash`, `google/gemini-3.5-flash`, `google/gemini-4-hydrogen` | Same key works for Gemini Live voice-to-voice. |
| Scaleway | `SCALEWAY_SECRET_KEY` | `scaleway/qwen3.8-27b`, `scaleway/llama-3.3-70b-instruct`, ... | EU-hosted Generative APIs (Paris). |
| Azure OpenAI | `AZURE_OPENAI_API_KEY` + `AZURE_OPENAI_ENDPOINT` + `AZURE_OPENAI_API_VERSION` | `azure/<your-deployment-name>` | Use your Azure deployment name, not the OpenAI model name. |
| GCP Vertex AI | `GCP_API_KEY` + `GCP_PROJECT_ID` + `GCP_LOCATION` | `gcp/gemini-3.8-flash`, `gcp/gemini-2.5-pro`, ... | Vertex AI's OpenAI-compatible shim. |
| **Anything OpenAI-compatible (incl. OpenRouter)** | `OPENAI_COMPATIBLE_LLM_URL` + `OPENAI_COMPATIBLE_LLM_API_KEY` | `custom/<model>` | See below. |

**STT (speech-to-text):** OpenAI GPT Realtime Whisper / Whisper / GPT-4o Transcribe, Deepgram (`DEEPGRAM_API_KEY`), Scaleway Whisper, Azure OpenAI Whisper, and OpenAI-compatible self-hosted servers. Set `SELF_HOSTED_STT_URL` to show the self-hosted option.

**TTS (text-to-speech):** OpenAI TTS, Azure OpenAI TTS, ElevenLabs (`ELEVENLABS_API_KEY`), Cartesia (`CARTESIA_API_KEY`), and OpenAI-compatible self-hosted servers. Set `SELF_HOSTED_TTS_URL` to show the self-hosted option.

**Voice-to-voice:** OpenAI Realtime (`gpt-realtime-2.1`, `gpt-realtime-2.1-mini`, `gpt-realtime-2`, `gpt-realtime-1.5`), Google Gemini Live (`gemini-3.8-live` and older), and Azure OpenAI Realtime when the Azure deployment is configured. OpenAI shuts down `gpt-realtime` and `gpt-realtime-mini` on January 20, 2027.

**Yes, OpenRouter works.** And so does Groq, Mistral La Plateforme, DeepInfra, Together AI, Fireworks, your own LiteLLM proxy, vLLM, Ollama, anything that speaks the OpenAI Chat Completions protocol. Put the proxy URL and key in the custom LLM settings:

```env
# in .env
OPENAI_COMPATIBLE_LLM_URL=https://openrouter.ai/api/v1
OPENAI_COMPATIBLE_LLM_API_KEY=sk-or-v1-...
```

Then in the dashboard, pick **Custom (OpenAI-compatible)** as the LLM and enter the model ID exactly as the proxy expects:

```
anthropic/claude-sonnet-4.6
openai/gpt-5.5
meta-llama/llama-3.3-70b-instruct
```

The form adds the internal `custom/` route when it saves the agent. If you
import an agent JSON or call the API directly, use the stored form instead,
for example `custom/openai/gpt-5.5`. This is what keeps an
OpenAI-compatible model from being sent to `api.openai.com`.

For example, if an institutional API manager sits in front of Azure and its
working LiteLLM configuration is:

```python
model = "openai/gpt-5-mini"
api_base = "https://your-api-manager.example/api/openai/v1"
```

put `https://your-api-manager.example/api/openai/v1` in
`OPENAI_COMPATIBLE_LLM_URL`, put its key in
`OPENAI_COMPATIBLE_LLM_API_KEY`, and enter `openai/gpt-5-mini` in the
agent's Custom Model Identifier field. Do not rename the Azure entries in
`catalog.py` to `openai/...`; that prefix means the public OpenAI provider
unless the model is routed through the Custom option.

(For OpenRouter, the model ID is whatever OpenRouter calls it, see
[openrouter.ai/models](https://openrouter.ai/models). Same idea for Groq,
Mistral, and an institutional API manager.)

The `custom/` route only covers the **LLM** step. STT and TTS are configured separately through `SELF_HOSTED_STT_URL` and `SELF_HOSTED_TTS_URL`, which accept OpenAI-compatible audio endpoints.

</details>

<details>
<summary><strong>How do I configure Azure OpenAI?</strong></summary>

Azure uses deployment names. The person who manages the Azure resource needs to create the deployments first and give you the resource endpoint, an API key, the API version, and the exact deployment names.

Add them to `.env` on the OASIS server:

```env
AZURE_OPENAI_API_KEY=...
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
AZURE_OPENAI_API_VERSION=2024-08-01-preview

# Comma-separated chat deployments. These appear in the agent form.
AZURE_OPENAI_CHAT_DEPLOYMENTS=chat-prod,chat-small

# Optional modular voice pipeline deployments
AZURE_OPENAI_STT_DEPLOYMENT=whisper-prod
AZURE_OPENAI_TTS_DEPLOYMENT=tts-prod

# Optional voice-to-voice deployment
AZURE_OPENAI_REALTIME_DEPLOYMENT=
AZURE_OPENAI_REALTIME_URL=
```

The names after `AZURE_OPENAI_*_DEPLOYMENT` must be the **deployment names from Azure**, including any custom names. They are not necessarily `gpt-4o`, `whisper-1`, or `tts-1`.

You can also enter these values under **Settings → Custom / Self-Hosted** in the dashboard. After saving the settings, reload the agent form. Azure options only appear when the required values for that capability are present.

For a normal modular voice agent, choose **Azure OpenAI** for STT and TTS. The backend uses the same Azure endpoint and key and sends audio requests to the configured deployments. The participant's browser never receives the Azure key.

OASIS does not try to discover deployments through Azure's management API. That is deliberate, so that the IT team does not need to give OASIS Azure management permissions but only need to provide the inference endpoint, key, and deployment names.

If Azure models do not appear, check the endpoint, key, API version, and deployment spelling first. Then use **Settings → Verify configured providers**. The dry-run check does not contact Azure; the live check does.

</details>

<details>
<summary><strong>Which model IDs work today?</strong></summary>

The agent form loads its model and voice lists from `GET /api/settings/catalog`. It shows configured providers only. Saved unavailable choices remain visible.

Use **Settings → Verify configured providers** or `python scripts/verify_providers.py` to check the configured models. Results include the endpoint, model, and latency, but not credentials.

For "I want to type a model ID directly" workflows, here are the currently supported families (November 2026):

**OpenAI** ([source](https://developers.openai.com/api/docs/models)):
- Frontier text: `openai/gpt-6.2-astra`, `openai/gpt-6.2-sol`, `openai/gpt-6.1-terra`, `openai/gpt-6-luna`, `openai/gpt-5.6-sol`, `openai/gpt-5.6-terra`, `openai/gpt-5.6-luna`, `openai/gpt-5.5`, `openai/gpt-5.5-pro`, `openai/gpt-5.4`, `openai/gpt-5.4-pro`, `openai/gpt-5.4-mini`, `openai/gpt-5.4-nano`. GPT-6 and the Pro models run through the Responses API. OpenAI shuts down GPT-5, GPT-5 Mini, GPT-5 Nano and o3 on December 11, 2026, and GPT-4.1 and GPT-4o on January 14, 2027.
- Realtime (voice-to-voice): `openai/gpt-realtime-2.1`, `openai/gpt-realtime-2.1-mini`, `openai/gpt-realtime-2`, `openai/gpt-realtime-1.5`. `openai/gpt-realtime` and `openai/gpt-realtime-mini` still work until January 20, 2027. Realtime voices are `alloy`, `ash`, `ballad`, `coral`, `echo`, `sage`, `shimmer`, `verse`, `marin` and `cedar`. Note: GPT Realtime 2.x supports a `reasoning_effort` knob that OASIS doesn't expose yet (pipecat upstream has to add it first), so it runs at the default effort.
- STT: `gpt-realtime-whisper` and `gpt-live-transcribe` (streaming), `gpt-transcribe`. `whisper-1`, `gpt-4o-transcribe`, `gpt-4o-mini-transcribe` and `gpt-4o-transcribe-diarize` shut down on February 26, 2027.
- TTS: `gpt-4o-mini-tts`, `tts-1`, `tts-1-hd`. OpenAI shuts these down on January 6, 2027 ([deprecations](https://platform.openai.com/docs/deprecations)), so new agents default to ElevenLabs. Cartesia or a self-hosted server also work. OpenAI's replacement is a Realtime speech-to-speech model, which OASIS already supports as the voice-to-voice pipeline.

**Anthropic** ([source](https://platform.claude.com/docs/en/about-claude/models/overview)):
- Current: `anthropic/claude-fable-5-2`, `anthropic/claude-opus-5-5`, `anthropic/claude-sonnet-5-5`, `anthropic/claude-haiku-5-5`
- Legacy (still works): `anthropic/claude-opus-4-8`, `anthropic/claude-opus-4-7`, `anthropic/claude-sonnet-4-6`, `anthropic/claude-haiku-4-5`. Claude Sonnet 4.5 retires on November 30, 2026.

**Google Gemini** ([source](https://ai.google.dev/gemini-api/docs/models)):
- Text: `google/gemini-3.8-flash`, `google/gemini-3.5-flash`, `google/gemini-3.5-flash-lite`, `google/gemini-3.1-flash-lite`
- Gemini 4: `google/gemini-4-hydrogen`, `google/gemini-4-neon`, `google/gemini-4-carbon`. These think for a long time by default, so replies can take 20 seconds or more. That suits text interviews better than voice. Neon and Carbon need a paid API key.
- Gemini 2.5 Pro and 2.5 Flash are no longer available to new Google AI keys.
- Voice-to-voice (Live API): `google/gemini-3.8-live`, `google/gemini-3.1-flash-live-preview`, `google/gemini-2.5-flash-native-audio-latest`

**Scaleway** ([source](https://www.scaleway.com/en/docs/generative-apis/reference-content/supported-models/)): `scaleway/qwen3.8-27b`, `scaleway/qwen3.6-35b-a3b`, `scaleway/qwen3.5-397b-a17b`, `scaleway/deepseek-v4.1-flash-1017`, `scaleway/glm-5.3`, `scaleway/mistral-medium-3.5-128b` and more. Scaleway sends requests for retired models (Gemma 3, Devstral 2, Voxtral Small, Pixtral) to a replacement model.

**ElevenLabs:** OASIS uses `eleven_flash_v2_5`. ElevenLabs retires its old Default voices (Rachel, Alice, Lily and the rest) on December 31, 2026. Agents that still use one of those names play the replacement voice ElevenLabs suggests. Pick a new voice in the agent form to choose it yourself.

**Cartesia:** OASIS uses `sonic-3.6`.

If a provider releases a new model after this list was written, you can usually just type its ID into the **Custom model** field of the agent form. The prefix routing (`openai/`, `anthropic/`, `google/`, etc.) passes the model name straight through to the provider's SDK.

</details>

<details>
<summary><strong>Can I run OASIS entirely with open-source models?</strong></summary>

For **text interviews**, yes. OASIS uses LiteLLM, so you can point it at Ollama, vLLM, or any OpenAI-API-compatible endpoint. "OpenAI-compatible" just means the server speaks the same HTTP protocol, your data doesn't go to OpenAI.

For **voice interviews** (modular pipeline), mostly yes. The LLM can be any OpenAI-compatible server. STT and TTS support self-hosted providers too, anything that implements `/v1/audio/transcriptions` or `/v1/audio/speech` works (e.g. Speaches/faster-whisper for STT, Kokoro or Piper for TTS).

The gap is **voice-to-voice mode**, which currently needs OpenAI Realtime or Google Gemini Live. These are proprietary streaming audio protocols and there's no open-source equivalent yet.

RAG embeddings (for the knowledge base) can also be self-hosted by pointing `EMBEDDING_API_URL` at any OpenAI-compatible embedding server.

</details>

<details>
<summary><strong>Can I run this on our institutional HPC / GPU cluster?</strong></summary>

Yes, but you'll need your HPC team involved. OASIS itself is just the orchestration layer, it runs in Docker and doesn't need GPUs. What needs GPUs are the model servers (LLM, STT, TTS) that OASIS calls.

HPC setups vary a lot: different job schedulers (SLURM, PBS), network configs, storage mounts, firewall rules. There's no universal setup. Once your HPC team has a model endpoint running and reachable over HTTP, wiring it into OASIS is easy (just set a URL in the config or dashboard).

We don't try to abstract over HPC infrastructure on purpose. Every setup is different, and the people running these clusters know their environment better than we do.

</details>

<details>
<summary><strong>What about European cloud providers instead of on-prem?</strong></summary>

Often the more practical path. Host open-source models on a European provider (Scaleway, Azure EU, GCP EU) and point OASIS at those endpoints. Data stays in European jurisdiction, no GPUs to manage yourself.

OASIS has built-in support for Scaleway and Azure. For others, any OpenAI-compatible endpoint works via LiteLLM or the self-hosted STT/TTS options.

</details>

<details>
<summary><strong>Can I keep my data in the EU when using OpenAI?</strong></summary>

Yes. There's a toggle in **Settings > OpenAI Data Residency** that routes every OpenAI call (chat, Realtime voice-to-voice, Whisper STT, TTS, and embeddings) through `eu.api.openai.com` instead of the default `api.openai.com`. When the toggle is on, customer content (prompts, audio, transcripts) is stored at rest in the EEA region and inference for those endpoints runs in the EEA region too.

You can also set it persistently via `.env`:

```env
OPENAI_USE_EU=true
```

Default is off because it requires extra approval on the OpenAI side (see the next question). Once on, no model code changes, you keep using the same model names like `openai/gpt-4o` and `openai/gpt-realtime`.

OpenAI's full data residency guide: <https://developers.openai.com/api/docs/guides/your-data>

</details>

<details>
<summary><strong>Do I need approval from OpenAI to use the EU endpoint?</strong></summary>

Yes. The EU regional endpoint (`eu.api.openai.com`) requires that the OpenAI **project** your API key belongs to has data residency enabled, plus a Modified Abuse Monitoring or Zero Data Retention amendment in place. Both of those are gated behind a sales conversation with OpenAI, your university or organisation may already have it set up, or might need to request it.

Confirm with whoever manages your OpenAI org before flipping the toggle. If your project isn't approved and you enable it anyway, requests will fail with an error from OpenAI. You won't lose data, but interviews won't work until you either turn it off or get the project approved.

OpenAI also notes a 10% pricing uplift for some models when used through a data residency endpoint. Mention this to your billing person if budgets are tight.

For Realtime voice-to-voice specifically, the EU endpoint supports `gpt-realtime`, `gpt-realtime-1.5`, `gpt-realtime-2`, `gpt-realtime-2.1`, `gpt-realtime-2.1-mini`, and `gpt-realtime-mini`. The older `gpt-4o-realtime-preview` snapshots have been removed from the OpenAI API.

</details>

<details>
<summary><strong>Why no Azure OpenAI Realtime voice-to-voice?</strong></summary>

Azure Realtime can be configured when the Azure resource has a supported Realtime deployment. Set `AZURE_OPENAI_REALTIME_DEPLOYMENT` and OASIS will generate the current `/openai/v1/realtime?model=...` WebSocket URL. If the Azure team gives you a different URL, put the full value in `AZURE_OPENAI_REALTIME_URL`.

Realtime support still depends on the model, region, API contract, and endpoint being available in that Azure resource. We cannot test that handshake without access to the client's deployment, so for a first pilot the modular Azure pipeline (separate STT + LLM + TTS) is the safer option. Leave the Realtime deployment blank if it is not available.

</details>

<details>
<summary><strong>What's the difference between "modular" and "voice-to-voice"?</strong></summary>

**Modular** chains three separate services: STT > LLM > TTS. You can mix and match providers for each step. Most flexible, supports self-hosted for all three.

**Voice-to-voice** sends audio directly to a single multimodal model that does everything (listening, thinking, speaking). Lower latency, more natural feel, but you're locked to the providers that support it (OpenAI Realtime or Gemini Live right now). No self-hosted option for this yet.

</details>

<details>
<summary><strong>Can I use NVIDIA PersonaPlex for self-hosted voice-to-voice?</strong></summary>

Not today. PersonaPlex is open-source (MIT license, weights on HuggingFace), so it's technically viable. But it uses the Moshi WebSocket protocol, which is different from OpenAI Realtime or Gemini Live. Someone would need to write a new Pipecat service to bridge the two. Probably 1-2 weeks of work.

Also: PersonaPlex v1 is English-only, needs ~24GB VRAM, and can drift during long conversations. Promising but not ready for research interviews yet.

</details>

<details>
<summary><strong>Do I need an OpenAI API key?</strong></summary>

Only if you use OpenAI models. If you run everything through Scaleway, Azure, GCP, Google, or self-hosted endpoints, no OpenAI key needed.

The **knowledge base** (RAG) also supports self-hosted embeddings. By default it uses OpenAI's `text-embedding-3-small`, but you can point it at any OpenAI-compatible embedding server by setting `EMBEDDING_API_URL`. One thing to watch out for: the database schema expects 1536-dimensional vectors (what OpenAI outputs). If your model outputs a different dimension, you'll need a DB migration.

</details>

<details>
<summary><strong>What templates ship with OASIS?</strong></summary>

Five research-oriented templates, available under **New Study > From Template**:

- **Semi-Structured Qualitative Interview (Voice)**: open-ended interview that probes for concrete examples and stays neutral. Good default for lived-experience and attitude research. No fixed question order.
- **Structured Topic-Guide Interview (Voice)**: same neutral stance, but with a fixed three-topic guide and probes asked in order. The agent paraphrases each topic naturally and auto-advances after the configured follow-ups. Use when every participant needs to cover the same topics in the same order (comparative qualitative work).
- **Cognitive Interview / Survey Pretest (Voice)**: runs the standard cognitive interviewing protocol (comprehension, recall, judgment, response probes) to test how participants interpret survey items before you field them. Items are read verbatim.
- **Open-Ended Survey Follow-Up (Text Chat)**: text agent designed to be embedded at the end of a Qualtrics, REDCap, or LimeSurvey questionnaire to collect open-ended reasoning behind quantitative answers.
- **Conversational Phone Survey (Voice-to-Voice)**: low-latency phone survey via Twilio + OpenAI Realtime. Useful when you want to reach participants who don't use the web.

All five use OpenAI defaults so they work with just `OPENAI_API_KEY`. Edit the prompt, swap the model, change the language, etc. after creating from the template.

</details>

<details>
<summary><strong>Why are new agents active by default? Can I make them draft instead?</strong></summary>

Active by default because the most common path is "create the agent, copy the share link, send to a participant". Forcing a manual flip from draft to active was a footgun for first-time users who'd send the link and wonder why nothing loaded.

Existing agents keep their current status (the change only affects newly created ones). If you prefer to review the prompt and provider settings before the link goes live, set the status dropdown to **Draft** in the agent form. Draft and Paused agents return 404 on the widget config and reject all interview connections, the gate is still there, it's just not the default anymore.

</details>

<details>
<summary><strong>Where does my data go?</strong></summary>

OASIS stores everything in your own PostgreSQL database. Transcripts, session metadata, participant IDs, all local. Audio recordings, if you turn them on for an agent, go to local disk or your own S3 bucket (see [docs/AUDIO_RECORDING.md](docs/AUDIO_RECORDING.md)).

The only data that leaves your infrastructure is what gets sent to external AI providers (audio/text going to the LLM, STT, or TTS API). If you use fully self-hosted models, nothing leaves your network. If you use cloud APIs, data goes to whichever provider you configured.

For OpenAI specifically, you can route those calls through the EU regional endpoint so customer content stays in the EEA, see [Can I keep my data in the EU when using OpenAI?](#can-i-keep-my-data-in-the-eu-when-using-openai).

</details>

<details>
<summary><strong>How do I delete interview data?</strong></summary>

From the dashboard. Open a session and click Delete, or tick several sessions on the sessions page and click Delete selected. That removes the transcript, engagement metrics and audio recordings for those sessions. It can't be undone, so export first if you need a copy.

A few things to know:

- Live sessions can't be deleted. End them first (Terminate on the session page). Terminate doesn't disconnect the participant, so if they're still on the page, deleting works once they leave.
- If OASIS can't delete a session's recordings, for example because the S3 credentials lack `s3:DeleteObject`, it keeps the whole session and shows an error. You won't end up with a deleted transcript and leftover audio.
- A participant link (`?pid=...`) stays marked as used after its session is deleted, so the participant can't start over. Click Release next to it in the agent's participant identifiers list if you want them to.
- Deleting an agent or a study deletes all its sessions and recordings too.

OASIS doesn't touch copies it doesn't manage: database backups, older object versions in an S3 bucket with versioning on, or files you exported. Your retention policy has to cover those separately.

</details>

<details>
<summary><strong>Can I use this for phone interviews?</strong></summary>

Yes, via Twilio Media Streams (beta). Provision a Twilio phone number, set the credentials in OASIS, participants call in. Same pipeline as browser-based voice interviews.

Incoming calls only for now. No outbound calling yet.

</details>

<details>
<summary><strong>How many concurrent interviews can it handle?</strong></summary>

OASIS itself is lightweight, the backend is async Python (FastAPI + WebSockets) and acts as an orchestration layer, not a compute layer. It forwards audio/text to your self-hosted infrastructure or external AI providers and writes results to Postgres. 

**Text chat:** Straightforward. Each session is one WebSocket plus LLM API calls. OpenAI's Tier 2 rate limits (around 500 RPM for GPT-4o) can handle 300 concurrent text sessions comfortably since each turn is one request and users don't all type at the exact same moment. If you're on Tier 1, request a limit increase before launch.

**Voice interviews:** Harder. Each voice session holds persistent connections to STT, LLM, and TTS services simultaneously. With OpenAI (Whisper + GPT-4o + TTS), you need Tier 3+ rate limits. OpenAI's Realtime voice-to-voice endpoint has its own concurrency limits that vary by account, check your [usage dashboard](https://platform.openai.com/usage). If you hit rate limits, the session fails mid-interview, so budget headroom.

**The OASIS backend itself** is rarely the bottleneck. A single `backend` container on 2 vCPUs / 4 GB RAM can handle several hundred concurrent WebSocket sessions. If you need more, run multiple backend replicas behind a load balancer (you'll need sticky sessions or Redis-backed session state, which OASIS already uses).
</details>

<details>
<summary><strong>What server specs do I need for cloud deployment?</strong></summary>

For hundreds of concurrent users using cloud AI providers (OpenAI, Deepgram, etc.), OASIS is just the orchestrator no GPUs needed. Here's a practical starting point:

| Component | Spec | Notes |
|-----------|------|-------|
| **OASIS (backend + frontend + Caddy)** | 4 vCPU, 8 GB RAM | Single VM is fine. `t3.large` on AWS, `e2-standard-4` on GCP, `Standard_D4s_v3` on Azure, or a Hetzner CPX31 (~€15/mo). |
| **PostgreSQL** | 2 vCPU, 4 GB RAM, 50 GB SSD | Managed DB recommended (RDS, Cloud SQL, Azure Database). Saves you backup and failover headaches. |
| **Redis** | 1 vCPU, 1 GB RAM | Tiny footprint — stores API keys and active session state only. Managed Redis (ElastiCache, Memorystore) or run it on the same VM. |

**Cloud hosting options (all work fine):**

- **AWS:** EC2 instance or ECS Fargate. Use RDS for Postgres, ElastiCache for Redis. Put an ALB in front if you want SSL termination instead of Caddy.
- **GCP:** Compute Engine or Cloud Run (for the stateless frontend). Cloud SQL for Postgres, Memorystore for Redis.
- **Azure:** Container Apps or a VM. Azure Database for PostgreSQL, Azure Cache for Redis.
- **Hetzner / DigitalOcean / OVH:** A single VPS with Docker Compose works. Cheapest option. You manage your own backups.

For any cloud, make sure ports 80/443 are open and you have a domain pointed at the server (Caddy handles TLS automatically with Let's Encrypt). The `docker-compose.yml` ships production-ready — just `docker compose up -d` on your server.

**Cost estimate (cloud AI, 300 users, text chat):** The OASIS infrastructure itself runs for $50–150/month depending on provider (wihtout GPU cost). The dominant cost is the AI API usage. 
If you self-host models (vLLM, faster-whisper, Kokoro), infrastructure cost goes up (GPU VMs) but API cost drops to zero.

</details>

<details>
<summary><strong>Are API keys hidden from participants?</strong></summary>

Yes. API keys never leave the server.

- Keys from `.env` are read by the backend container at startup. Keys set through the **Settings** dashboard are stored in Redis. Both are server-side only.
- The participant-facing interview widget (`/interview/{widget_key}`) loads a public config endpoint that returns the agent's display settings (title, avatar, colors, modality) — no secrets. The interview itself runs over a WebSocket where audio/text flows through the backend to the AI provider. The browser never sees an API key.
- The dashboard shows keys as masked values (e.g. `sk-...7x2f`). Full keys are only sent *to* the server when an admin updates them via PUT.
- If you enable dashboard authentication (set `AUTH_USERNAME` and `AUTH_PASSWORD` in `.env`), only authenticated users can view or change keys. The interview widget routes are always public — that's by design, since participants need to access them without logging in.

Short version: participants interact with OASIS through a WebSocket. The backend makes the AI provider calls. Keys stay on the server.

</details>

<details>
<summary><strong>Can I pipe data from Qualtrics into the interview?</strong></summary>

Partially, with workarounds. OASIS doesn't have a native Qualtrics API integration, but the interview widget is a standard iframe that Qualtrics can embed, and you can pass a participant identifier via URL parameter. Qualtrics intentionally restricts access to in-progress response data from embedded content (for security and data integrity reasons), so piping live answers into an iframe is not straightforward. LimeSurvey is generally more flexible about exposing survey data to external embeds, but the specifics are still use-case dependent and require custom configuration.

**What works today:**

1. **Embed as iframe.** In Qualtrics, add a "Text/Graphic" question with custom HTML:
   ```html
   <iframe src="https://your-oasis-server.com/interview/WIDGET_KEY?pid=${e://Field/ResponseID}" width="100%" height="700" allow="microphone"></iframe>
   ```
   The `pid` parameter links the OASIS session to the Qualtrics response. Use Qualtrics piped text (`${e://Field/...}`) to pass the response ID or any embedded data field as the participant ID.

2. **One agent per condition.** If you have 3 experimental conditions, create 3 agents with different system prompts (each describing the condition context). In Qualtrics, use branch logic to show the iframe with the matching `WIDGET_KEY` for each condition. This is the cleanest approach when conditions are discrete.

3. **Encode condition in the participant ID.** Set participant ID mode to **Predefined** or **Input**, and use a structured ID like `P042_conditionA`. Mention in the system prompt that the participant ID encodes their condition and the agent should parse it. LLMs handle this reliably.

**What doesn't work (yet):**

- There's no `?condition=X&prior_answer=Y` URL parameter that gets injected into the system prompt automatically. The only first-class URL parameter is `pid`.
- OASIS can't call the Qualtrics API mid-interview to pull in earlier survey responses.
- There's no automatic redirect back to Qualtrics when the interview ends (see [Can the agent end the interview on its own?](#can-the-agent-end-the-interview-on-its-own)).

For most experimental designs, the "one agent per condition" approach is simplest and avoids fragile URL parameter parsing. If you need the LLM to reference specific prior answers, put that context in the system prompt or use the knowledge base to upload condition-specific documents.

</details>

<details>
<summary><strong>Can the agent end the interview on its own?</strong></summary>

Not automatically in the current version. Here's how session endings work:

- **Max duration:** If you set a max duration (e.g. 30 minutes), OASIS terminates the session when time runs out. The participant sees "Interview complete. Thank you for your participation. You may close this page now."
- **Structured interview guide:** When the agent finishes all topics, it delivers the configured closing message (e.g. "Thank you for your time"). But this is a *conversational* close — the WebSocket stays open and the participant can keep talking until they click **End Interview** or the max duration expires.
- **Participant clicks End Interview:** The button in the widget closes the session immediately.


Programmatic end-of-interview signaling and redirect URLs are on the roadmap.

</details>

<details>
<summary><strong>How do I deploy OASIS to a server in one command?</strong></summary>

OASIS ships an installer that takes a fresh Ubuntu 24.04 VM (Hetzner Cloud, DigitalOcean, anywhere) and turns it into a working OASIS install in about 8 minutes. Total infra cost on Hetzner: around €5/mo.

```bash
ssh root@your-server-ip
curl -fsSL https://raw.githubusercontent.com/oasis-surveys/oasis-platform/main/scripts/install.sh | bash
```

The script installs Docker, configures UFW + fail2ban + unattended security updates, clones the repo to `/opt/oasis`, prompts for your domain and OpenAI key, generates random secrets, and brings the stack up behind Caddy with auto-Let's Encrypt SSL.

Full step-by-step guide (with the 3 Hetzner Console clicks before the SSH part): [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md).

Updates are a single command too:

```bash
bash /opt/oasis/scripts/update.sh           # pulls latest, rebuilds, restarts
bash /opt/oasis/scripts/update.sh --backup  # same, but dumps Postgres first
```

Postgres and Redis data live in Docker volumes and survive updates.

</details>

<details>
<summary><strong>How do I update OASIS? Do I need to rebuild containers?</strong></summary>

Yes, both `backend` and `frontend` images bake the source code at build time, so any code change needs a rebuild.

**If you used the installer** ([`scripts/install.sh`](scripts/install.sh)) to deploy on a server, just run the companion updater:

```bash
bash /opt/oasis/scripts/update.sh
```

That pulls the latest code, rebuilds the backend and frontend images, restarts the stack, and prunes old build cache. Add `--backup` to dump the Postgres database to `/opt/oasis/backups/` before updating, and `--no-build` if you only changed config and want to skip the rebuild.

**If you cloned manually** (local dev or a custom server), do it by hand:

```bash
git pull
docker compose down
docker compose up -d --build
```

Either way, the Postgres and Redis containers don't need rebuilding, your data persists in the named volumes (`pgdata`, `redisdata`). If you ever want a clean slate, `docker compose down -v` wipes the volumes too. You don't need to manually run database migrations, the backend container does that on startup (see the next question).

API keys you set through the dashboard live in Redis and survive a backend restart. Keys in `.env` are read fresh on every container start.

</details>

<details>
<summary><strong>Are database migrations applied automatically?</strong></summary>

Yes. The backend container's startup command runs `alembic upgrade head` before starting Uvicorn, so any new migrations from a `git pull + docker compose up --build` are applied before the API serves traffic.

If a migration fails, the backend container exits and `docker compose logs backend` will show the Alembic error. Most failures are because the DB has drifted from what Alembic expects (someone ran SQL by hand, or you switched between branches with conflicting migrations). In that case, fix the schema manually or restore from a backup, don't force-skip the migration.

</details>

<details>
<summary><strong>What's the deal with the license?</strong></summary>

OASIS is licensed under the **GNU Affero General Public License v3 (AGPL-3.0)**.

In plain terms: you can use OASIS for anything, including funded research, grant-backed studies, university projects, whatever. No need to ask permission first. NSF grant, Wellcome Trust award, EU Horizon project, doesn't matter. Just use it.

The one thing AGPL requires: if you modify OASIS and deploy it as a network service (i.e. you run a modified version for other people to use over the internet), you need to make your source code available under the same license. This is specifically designed to prevent companies from taking the code, building a paid SaaS on top of it, and not contributing back. If you're running it internally for your own research, this doesn't apply to you.

We previously used a custom non-commercial license (ONCRL) but it created ambiguity around funded academic work, which is exactly the use case we want to support. AGPL fixes that.

If you use OASIS in published research, we'd appreciate a citation. There's a BibTeX entry and Zenodo DOI in the [README](README.md#citation). It's not a legal requirement, just a nice thing to do that helps the project.

One ask: if you cite OASIS, please link to the [main repository](https://github.com/oasis-surveys/oasis-platform) rather than a fork or modified copy. And if you've built something useful on top of it — a new provider integration, a pipeline improvement, a UI feature — consider contributing it back rather than maintaining a separate fork. The project is better when improvements land upstream where everyone benefits. We're happy to review PRs and help get things merged.

Questions? [max.lang@stx.ox.ac.uk](mailto:max.lang@stx.ox.ac.uk)

</details>

<details>
<summary><strong>What languages are supported?</strong></summary>

The language dropdown in the agent form includes twelve common languages (English, Spanish, French, German, Portuguese, Dutch, Italian, Chinese, Japanese, Korean, Arabic, Hindi). If you need a language that isn't in the list — like Finnish (`fi`) — select **Custom (provider code)** and type the provider-specific code directly.

**What the language setting does:** It tells the STT (speech-to-text) provider what language to expect in the audio stream. This improves transcription accuracy. For example, setting `fi` tells Whisper to expect Finnish speech rather than trying to auto-detect. The setting is also passed to some TTS providers. It does **not** control what language the LLM responds in — that's determined by your **system prompt**. If you want the agent to conduct interviews in Finnish, you need to do both: set the language to `fi` *and* write the system prompt in Finnish (or instruct the LLM to respond in Finnish).

For text-only interviews, the language setting has no effect — the LLM's response language is entirely controlled by the system prompt.

**Provider-specific codes:**

- **OpenAI Whisper / GPT-4o Transcribe**: ISO 639-1 codes (`en`, `fi`, `fr`, `de`, …). Finnish is `fi`. See [OpenAI language support](https://platform.openai.com/docs/guides/speech-to-text#supported-languages).
- **Deepgram**: BCP-47 style codes (`en-US`, `pt-BR`, `nl`). See [Deepgram language docs](https://developers.deepgram.com/docs/models-languages-overview).
- **Azure STT/TTS**: full locale codes (`en-US`, `fi-FI`, `zh-CN`). See [Azure language support](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/language-support).
- **OpenAI Realtime / Gemini Live (voice-to-voice)**: language is part of the system prompt context; the code is stored but may not map to a provider-level setting in all V2V pipelines.

The custom code field accepts up to 10 characters. If you're unsure which code your provider needs, check their documentation.

**One code for both STT and TTS:** OASIS uses a single language setting for the whole pipeline. In practice this is fine — the code is mainly used by STT (to know what language to expect in the audio), and most TTS providers auto-detect language from the text content without needing a code at all. If you mix providers that want different code formats (e.g. OpenAI STT expects `fi`, Deepgram expects `fi-FI`), use whatever your STT provider needs since that's where it actually matters.

You don't need to modify any UI labels or source code to use a new language. The language setting is a backend/pipeline parameter — the participant-facing interview widget has no language-specific UI text.

</details>

<details>
<summary><strong>Something is broken</strong></summary>

[Open an issue](https://github.com/oasis-surveys/oasis-platform/issues/new?template=bug_report.yml). OASIS launched in March 2026, rough edges are expected. We're active on issues.

</details>
