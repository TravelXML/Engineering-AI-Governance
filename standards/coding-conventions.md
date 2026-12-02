# Coding conventions

Status: Draft sample; no real approval. Version: 0.1.0. Owner: Service Owner.
Example effective date: 2026-12-01 (fictional default). Review: quarterly and on material change.
Scope: Example Engineering engineering AI systems. Purpose: coding conventions for a fictional 120-person B2B SaaS company.
MUST means required, SHOULD means deviation needs a recorded rationale, MAY means optional.

## Normative boundaries
Service Owner MUST validate unknown inputs before business logic, use explicit types at model/tool
boundaries, inject adapters, distinguish validation from transient failures, and log only redacted metadata.
Helpers SHOULD be deterministic and independent of network/time. Each adapter MUST enforce a 60-second
maximum tool timeout, at most two transient idempotent retries, and the tighter remaining run budget.
Never retry a non-idempotent side effect without reconciliation. Dependency versions are project choices
to verify; these standard-library/type examples are illustrative and have not been executed.

## Python example
```python
from dataclasses import dataclass
from typing import Protocol

@dataclass(frozen=True)
class Request:
    text: str

def parse_request(raw: object) -> Request:
    if not isinstance(raw, dict) or set(raw) != {"text"}:
        raise ValueError("invalid request fields")
    text = raw["text"]
    if not isinstance(text, str) or not 1 <= len(text) <= 4000:
        raise ValueError("invalid text length")
    return Request(text)

class ModelAdapter(Protocol):
    def complete(self, request: Request, *, timeout_seconds: float) -> str: ...

def propose(raw: object, adapter: ModelAdapter) -> str:
    request = parse_request(raw)
    try:
        return adapter.complete(request, timeout_seconds=30.0)
    except TimeoutError as exc:
        raise RuntimeError("model unavailable") from exc
```
The adapter implementation must bound response size, validate the output schema and sanitize errors before
returning them to a user. A deterministic fake adapter can return a fixed response or raise TimeoutError.
Protocol ellipsis denotes an interface method, not unfinished implementation.

## TypeScript example
```typescript
type Request = Readonly<{ text: string }>;
interface ModelAdapter {
  complete(request: Request, signal: AbortSignal): Promise<unknown>;
}
function parseRequest(raw: unknown): Request {
  if (typeof raw !== "object" || raw === null || Array.isArray(raw))
    throw new Error("invalid request");
  const obj = raw as Record<string, unknown>;
  if (Object.keys(obj).length !== 1 || typeof obj.text !== "string" ||
      obj.text.length < 1 || obj.text.length > 4000)
    throw new Error("invalid text");
  return { text: obj.text };
}
async function propose(raw: unknown, adapter: ModelAdapter): Promise<string> {
  const controller = new AbortController();
  const timer = setTimeout(() => controller.abort(), 30000);
  try {
    const result = await adapter.complete(parseRequest(raw), controller.signal);
    if (typeof result !== "string" || result.length > 8000)
      throw new Error("invalid model output");
    return result;
  } finally { clearTimeout(timer); }
}
```
Verify AbortController availability and cancellation behavior in the chosen runtime; an adapter must honor
the signal. Timeout alone does not prove a remote side effect stopped. Keep retries in a shared budget-aware
wrapper (two maximum, 1/2-second backoff), not nested client and application retry loops.

## Bad and good patterns
Bad: logging `raw` or provider exception bodies; good: logging request ID, error category and latency only.
Bad: accepting arbitrary command text from model output; good: enum command ID passed to the controlled runner.
Bad: mutable global provider client in tests; good: injected deterministic adapter with assertions on calls.
CI MUST type-check, lint, run boundary/error tests and scan secrets; missing results block acceptance.
Related: [logging](logging-and-observability.md), [broker](../architecture/adrs/ADR-0002-brokered-tool-execution.md).


## Enforcement and exceptions
The owner MUST review the named evidence before authorizing use; missing evidence blocks promotion.
Records in this repository are templates or synthetic examples, never proof of execution.
Exceptions require the [exception process](../policies/exception-management.md); non-waivable controls remain mandatory.
