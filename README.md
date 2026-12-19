# Using the OpenAI SDK with a Different Base URL

Many model providers expose an API that follows OpenAI's request and response format. In most cases an existing OpenAI SDK client can talk to them after changing three values: the base URL, the API key and the model ID. Below are details worth checking before sending production traffic to a non-OpenAI endpoint.

```js
// Illustrative only. Install the SDK first: npm install openai
import OpenAI from "openai";
// Expected environment variables: OPENAI_BASE_URL, OPENAI_API_KEY, OPENAI_MODEL

const client = new OpenAI({
  baseURL: process.env.OPENAI_BASE_URL,
  apiKey: process.env.OPENAI_API_KEY,
});

const completion = await client.chat.completions.create({
  model: process.env.OPENAI_MODEL,
  messages: [
    { role: "user", content: "List three questions to ask before enabling automatic retries." },
  ],
});

console.log(completion.choices[0].message.content);
```

## Base URL

The SDK's `baseURL` is the common prefix, not the full route. The client appends paths such as `/chat/completions` itself, so pasting a complete REST endpoint into `baseURL` can produce a duplicated path and a 404. Copy the value from the provider's SDK section. A provider may publish a different base URL for the Anthropic SDK; do not reuse one across SDKs without checking.

## Models

Model IDs are assigned by the provider. Pass the exact string from its model list, since names, case and suffixes matter. Models behind one endpoint can differ in context window, price and capabilities. If a request reports an unknown model, check for a typo or an ID not enabled for your account.

## Keys and configuration

Supply `apiKey` explicitly, usually from an environment variable or secrets manager. The SDK sends it as the credential header; plain REST calls typically use `Authorization: Bearer <key>`. Give each provider distinct variable names, such as `PROVIDER_API_KEY` and `PROVIDER_BASE_URL`, so a lingering default cannot send one provider's key to another host. Never commit keys or log the credential header.

## Streaming

Streaming is not guaranteed by basic API compatibility, so confirm support in the provider's documentation first. When available, set `stream: true`, consume chunks to completion and handle an interrupted stream explicitly. Check whether the final chunk includes usage data and how streamed tool calls are represented.

## Errors and retries

Read the status code and error body before retrying. Authentication failures, invalid requests, unknown models and exhausted quota generally need a correction, not another attempt. Rate limits and server errors are more often transient; retry those with exponential backoff and jitter, a fixed attempt limit and a sensible timeout. Log the status, error code and request ID when the provider returns one, but never the API key.

## A concrete example

[Uncensored AI API](https://uncensoredai-api.com/) is one provider that follows this pattern: it offers abliterated DeepSeek, GLM, Kimi and Qwen models through a single OpenAI-compatible API. Its quickstart configures the standard OpenAI SDK by changing `baseURL`, API key and model ID, and its Models & pricing page lists the IDs currently available. The checks above apply equally to any other compatible endpoint.

Disclosure: the author maintains Uncensored AI API.
