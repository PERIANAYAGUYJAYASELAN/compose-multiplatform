# PostHog AI Observability report

> ⚠️ **Needs your attention**
>
> - AI Observability was **not** set up: no LLM calls were found in this project, so no `$ai_generation` events will be sent from it.
> - If your LLM calls live in another repository or service, run the wizard there.

## What was checked

- **Manifests:** there is no `package.json`, `pyproject.toml` or `requirements.txt` in the project.
- **LLM SDKs and endpoints:** text searches for common provider and framework names (such as OpenAI, Anthropic, Gemini, Mistral, Bedrock, Ollama, LangChain, Koog and Spring AI), model names and completion endpoints found no LLM usage. The only matches were chance substrings inside `yarn.lock` integrity hashes.
- **PostHog:** the search found no existing PostHog references.

## What changed

Only this report was added. No skill or package was installed, and no source code, dependency or environment file was changed. The `manual-capture` approach was not applied because it needs an LLM call to wrap.

## If you add LLM calls later

Run the wizard again once the application calls a model. For Kotlin code that calls a provider over HTTP, the likely route is manual capture: send an `$ai_generation` event after each call, with the model, provider, token counts, latency and trace ID. See the [AI Observability docs](https://posthog.com/docs/ai-observability).
