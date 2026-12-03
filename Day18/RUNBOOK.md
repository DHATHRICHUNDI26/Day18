# Helpdesk API Runbook

## Service

- API: Helpdesk RAG assistant
- Health check: `GET http://127.0.0.1:8000/health`
- Ask endpoint: `POST http://127.0.0.1:8000/ask`
- Local container: `day18-rag`
- API authentication: `X-API-Key` header
- Rate limit: 10 requests per minute per client IP
- Model timeout: 30 seconds
- Observability: Langfuse traces

## Check service health

Check that the container is running:

```powershell
docker ps --filter name=day18-rag
```

Check the health endpoint:

```powershell
Invoke-RestMethod http://127.0.0.1:8000/health
```

Review recent container logs:

```powershell
docker logs --tail 100 day18-rag
```

Open `http://127.0.0.1:8000/docs` to try the API manually. Use the **Authorize** button to provide the API key.

## Alert conditions and first response

These are suggested initial thresholds. Adjust them after observing normal traffic.

| Alert condition | First response |
|---|---|
| API returns HTTP 5xx for more than 5% of requests over 5 minutes | Check container logs and the matching Langfuse traces. Check Gemini availability and credentials. |
| p95 request latency exceeds 10 seconds for 10 minutes | Inspect slow traces. Check retrieval latency, model response time, and retry logs. |
| Gemini 429 or 5xx errors continue after retries | Check Gemini quota and service status. The assistant should attempt the configured fallback model. |
| Assistant returns the temporary-unavailable message repeatedly | Check primary and fallback model names, API key access, and recent provider errors. |
| API returns 429 to a user | Determine whether the per-IP limit was reached. The configured limit is 10 requests per minute. |

## Recovery

1. Check the Langfuse trace for the failed request and identify whether retrieval, the primary model, or the fallback model failed.
2. Check container logs:

   ```powershell
   docker logs --tail 100 day18-rag
   ```

3. Confirm the local `.env` contains `GEMINI_API_KEY` and `API_AUTH_TOKEN`. Keep `.env` out of Git.
4. Restart the local service if needed:

   ```powershell
   docker stop day18-rag
   docker run --rm --name day18-rag -p 8000:8000 --env-file .env day18-rag-api
   ```

5. Verify `GET /health`, then make one authenticated `/ask` request.

## Roll back a prompt or model change

The prompt and primary model setting are in `Day13Lab/rag_v2.py`. The fallback model is configured with `GEMINI_FALLBACK_MODEL`.

1. Find the last known-good commit:

   ```powershell
   git log --oneline -5
   ```

2. Revert the commit that introduced the problem:

   ```powershell
   git revert <bad-commit-id>
   ```

3. Push the rollback to the Day18 remote:

   ```powershell
   git push day18 main
   ```

4. Rebuild and restart the local image:

   ```powershell
   docker build -t day18-rag-api .
   docker stop day18-rag
   docker run --rm --name day18-rag -p 8000:8000 --env-file .env day18-rag-api
   ```

5. Check `/health`, test `/ask`, and inspect the new Langfuse trace.

The GitHub Actions workflow builds an image for verification; it does not publish that image to a container registry. The deployment documented here is local.