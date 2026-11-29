
# Kimi Private AI

A private AI chat application powered by your own
self-hosted OpenAI-compatible model server.

## Features

- Responsive chat interface
- Password-protected login
- Streaming AI responses
- Chat history in browser storage
- Self-hosted model integration
- Cloudflare Workers deployment
- Server-side model credentials

## Requirements

- Cloudflare account
- GitHub repository
- Self-hosted model server
- HTTPS model endpoint

## Environment Variables

Configure these in Cloudflare Worker Settings:

### Secrets
- APP_PASSWORD
- AUTH_SECRET
- MODEL_API_KEY (optional)

### Variables
- MODEL_BASE_URL
- MODEL_NAME

Never commit secrets to GitHub.

## Deployment

1. Connect this repository to Cloudflare Workers.
2. Set the environment variables and secrets.
3. Deploy using Wrangler.

## Model Endpoint

MODEL_BASE_URL should point to your
self-hosted OpenAI-compatible /v1 endpoint.

## Security

Keep model credentials server-side.
Never expose private keys in frontend code.

## License

Private project. All rights reserved.
