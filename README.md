# qwen4-actions

Qwen4-35B-A3B (abliterated / uncensored, huihui-ai UD-IQ1_S) served from a GitHub Actions runner via llama.cpp + cloudflared tunnel.

- Workflow: `.github/workflows/qwen4.yml` — run it manually or it re-launches every 6 h (job cap is 6 h).
- The live tunnel URL is written to `connection.json` by the running job.
- API key is in the repo secret `QWEN_KEY`.
