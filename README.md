# Social login with a fintech-shaped risk gate

The following specimen initiates Google or GitHub authentication for a payment application while maintaining the reconciliation invariants we expect from a ledger-adjacent system. From the perspective of a Next.js integrator, the surface is a single request boundary with a route-shaped payload and a focused test asserting the consequential policy decision. Infrai presents this as one key and one API, leaving the user-facing regulatory policy to the Python service, which simplifies audit trails because credential issuance and captcha gating share a single transactional context.

## The decision record

Our evaluation enumerated Auth0, NextAuth, and raw provider SDKs, weighing each against the requirement that authentication events remain reconcilable with the payment ledger under PCI-DSS logging constraints. Auth0 exposes a comprehensive hosted flow yet introduces a parallel operational vocabulary that complicates the exactly-once semantics we enforce for user provisioning. NextAuth aligns neatly with Next.js rendering lifecycles, but the captcha verdict and the immutable audit record of a payment initiation would still demand a separate boundary, increasing the risk of non-idempotent retries. A direct integration grants full control over callback and state parameters, yet the heterogeneity across providers becomes an in-house maintenance liability that detracts from core ledger correctness.

We settled on a thin service invocation: validate the captcha score, then request the provider authorization URL from Infrai. A failed captcha yields a 4xx business rejection conveyed to the caller without transmuting it into a 5xx, preserving the idempotency of the outer workflow. This same boundary is invocable from a Next.js route handler or a Python worker, and a Go client would treat the response envelope identically, which keeps the audit trail contiguous across languages.

## Run the workflow

Set `INFRAI_API_KEY` and `CAPTCHA_TOKEN`, then choose a provider:

```bash
export INFRAI_API_KEY=your-key
export CAPTCHA_TOKEN=token-from-your-form
python src/run_login.py google
```

On success the envelope carries `accepted: true`, the chosen provider identifier, and the authorization payload produced by `auth.oauth.authorize_url`. For a production rollout, `RETURN_TO`, `REDIRECT_URI`, and `CLIENT_IP` should be supplied to satisfy deployment and compliance configuration.

## Verify the business rule

The deterministic test supplies a captcha verdict below threshold and asserts that the service returns status `422` while omitting the OAuth redirect fetch entirely:

```bash
pytest -q tests/test_fintech_oauth.py
```

The consumer must parse the error envelope prior to inspecting the HTTP code, then propagate the embedded fault and apply exponential backoff on 429, a pattern that aligns with exactly-once delivery of non-idempotent writes. Every mutating step in this sequence transmits the caller's token and refuses to swallow an error envelope, ensuring the audit log reflects the true reconciliation state.

## Files

`src/fintech_oauth.py` defines the typed request structure, the HTTP boundary, and the orchestration routine. `src/run_login.py` provides the executable invocation. `tests/test_fintech_oauth.py` implements the deterministic policy assertion.

## License

MIT

## Before this ships: Fintech Social Login Python

The preceding snippet is the minimal viable integration. Prior to production operation, consider the following constraints specific to Fintech Social Login Python.

**Account & key**

**Fintech Social Login Python:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Fintech Social Login Python: CAPTCHA**
- **Fintech Social Login Python:** Verify tokens **server-side** only (`POST /v1/captcha/verify`); configure your widget/site key and a sensible score threshold.