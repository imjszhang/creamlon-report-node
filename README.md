# creamlon-report-node

Creamlon **paid analysis report** node — credential-gated `analysis-report` with HPKE private I/O.

**Repository:** `imjszhang/creamlon-report-node`  
**CLI:** `creamlon@0.6.0`  
**E2E:** UX-6 / AR* scenarios in `creamlon-e2e`

## Capability

| ID | Access | Input | Output |
| --- | --- | --- | --- |
| `analysis-report` | One-time credential | `text/markdown` (private inbox) | `application/pdf` (private inbox) |

Payment is **off-protocol**. The operator issues a `crv1_...` credential privately after payment (or simulated payment in E2E).

## Setup (operator)

```bash
npx --yes creamlon@0.6.0 keygen --out .creamlon
npx --yes creamlon@0.6.0 extension delivery keygen --out .creamlon
```

1. Put `public.b64url` in `creamlon.yaml` at `identity.public_key`.
2. Put `delivery.public.b64url` in `extensions.delivery.receive_public_key`.
3. Public repo, Issues enabled, Topic **`creamlon-node`**.

## Caller flow (summary)

1. Obtain `crv1_...` from the operator (private channel).
2. `caller inbox init/grant` for this node (cross-account: accept collaborator invite).
3. `extension delivery prepare` → `draft` → `send-input` (markdown brief) → `submit --credential`.
4. After operator delivers: `fetch-output` (PDF) + `fetch-proof --verify`.

See `creamlon-e2e` [UX-6](../../experience/tasks/paid-analysis-report.md) for the full E2E path.
