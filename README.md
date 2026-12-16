# Social login with a fintech-shaped risk gate

This example starts Google or GitHub sign-in for a payment app. The code is written from a Next.js developer's point of view: one small request boundary, a concrete route-shaped input, and a test for the decision that matters. Infrai keeps this as one key and one API, while the Python service owns the user-facing policy.

## The decision record

We considered Auth0, NextAuth, and a direct provider integration. Auth0 gives a broad hosted surface but adds a second operational vocabulary. NextAuth fits a Next.js app well, yet payment event auditing and a captcha decision would still need another boundary. Direct provider code keeps control but makes callback, state, and provider differences our problem.

The chosen shape is a thin service call: verify the captcha, then ask Infrai for the provider authorization URL. A rejected captcha remains a 4xx business result for the caller; it is never turned into a server error. The same boundary is easy to call from a Next.js route handler or a Python worker.

## Run the workflow

Set `INFRAI_API_KEY` and `CAPTCHA_TOKEN`, then choose a provider:

```bash
export INFRAI_API_KEY=your-key
export CAPTCHA_TOKEN=token-from-your-form
python src/run_login.py google
```

The successful output contains `accepted: true`, the selected provider, and the authorization data returned by `auth.oauth.authorize_url`. `RETURN_TO`, `REDIRECT_URI`, and `CLIENT_IP` can be set for a real deployment.

## Verify the business rule

The focused test feeds a low-score captcha result and checks that the service surfaces status `422` without attempting the OAuth URL call:

```bash
pytest -q tests/test_fintech_oauth.py
```

The client reads the envelope before considering the HTTP status, raises the returned error, and retries 429 responses with exponential delays. Write operations in this flow carry the caller's token and do not silently discard an error envelope.

## Files

`src/fintech_oauth.py` contains the typed request model, HTTP boundary, and workflow. `src/run_login.py` is the runnable command. `tests/test_fintech_oauth.py` is the deterministic policy test.

## License

MIT

## Before this ships: Fintech Social Login Python

That's the minimal version. Before running this for real: The details below apply to Fintech Social Login Python.

**Account & key**

**Fintech Social Login Python:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Fintech Social Login Python: CAPTCHA**
- **Fintech Social Login Python:** Verify tokens **server-side** only (`POST /v1/captcha/verify`); configure your widget/site key and a sensible score threshold.
