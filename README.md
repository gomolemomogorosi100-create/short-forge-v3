# ShortForge V3

A multi-provider AI video-generation website starter.

## Run locally
1. Install Node.js 20 or newer.
2. In this folder, run `npm start`.
3. Open http://localhost:3000.
4. Copy `.env.example` to `.env` and set credentials in your server environment.

## Important
The frontend supports text, image, and reference-video inputs and sends them as multipart form data.
The backend includes provider routing and an adapter scaffold. Real generation is NOT enabled until you implement each provider's official upload/create-job/status flow in `server/server.js` and configure valid credentials. The sample adapter deliberately does not claim that all provider APIs share one schema.

For providers with asynchronous jobs, adapt the returned job/status handling to the provider's documented polling or webhook mechanism. For image/video inputs, upload file bytes using that provider's documented upload mechanism; the scaffold currently passes input metadata to illustrate the adapter contract and does not upload the media bytes to a third-party model.

Do not commit `.env` or expose API keys in the browser. Use licensed media and obtain permission for reference footage and identifiable people.

## Example provider documentation
- Kling API updates and supported input modes: https://kling.ai/document-api/updates/api
- Google Veo video generation: https://docs.cloud.google.com/gemini/platform/models/video/generate-videos-from-text
- Hugging Face text-to-video inference: https://huggingface.co/docs/inference-providers/guides/text-to-video

These are integration targets, not pre-connected services. Each has its own credentials, upload rules, request schema, supported input modes, pricing and usage terms. Implement and test a separate adapter for each before enabling it in production.
