---
name: security-review
description: Review code changes solely for security concerns (authn/authz, injection, secrets, data exposure, unsafe deserialization, etc.). Finding nothing is a valid and common outcome. Use when asked for a security review of a branch, PR or working changes.
---

**Security**: does the change introduce or expose a real security weakness? Review nothing else: not style, naming, performance, test coverage or spec conformance.

**Finding nothing is a valid, expected result.** Most changes have no security impact. Never pad the report: no speculative, theoretical or "defence in depth" nitpicks. Report only issues you can point to in the diff and explain how they could be exploited. If there are none, say "No security concerns found" and list briefly what you checked.

### 1. Scope the change

- Establish the fixed point (commit, branch, merge-base) and get the diff and commit list.
- Read the changed code **in context**, not only the hunks: follow callers, the endpoint registration, and the auth/validation applied upstream before claiming something is missing.
- Classify the change: does it touch a trust boundary (endpoint, message handler, function trigger, file/URL input, DB query, config, infra, dependency)? If not (pure refactor, domain logic, tests, docs), conclude quickly.

### 2. Checklist (only what the diff touches)

- **Authentication / authorization**: new or changed endpoints/handlers missing `RequireAuthorization` or equivalent; missing policy/role checks; IDOR (resource fetched by id without checking the caller's tenant/ownership); trusting client-supplied user/tenant ids; privilege escalation paths.
- **Injection**: raw SQL (`FromSqlRaw`, `ExecuteSqlRaw`, string-built queries), command execution, path traversal in file paths, LDAP/XPath/header/log injection, SSRF via user-controlled URLs.
- **Secrets and config**: credentials, keys, tokens, connection strings committed in code, config or Bicep; secrets written to logs; insecure defaults; overly permissive CORS; disabled TLS/cert validation.
- **Data exposure**: sensitive or PII fields returned in responses, logs, exceptions or telemetry; verbose error details leaked to callers; entities returned directly rather than contract resources when that leaks fields.
- **Input handling**: missing validation on data crossing a boundary where it matters for safety (size limits, file types, enum/range); mass assignment/over-posting.
- **Deserialization and crypto**: unsafe deserializers/type-name handling (`TypeNameHandling`, `BinaryFormatter`), weak hashes/algorithms, hand-rolled crypto, predictable tokens (`Random` for secrets), non-constant-time secret comparison.
- **Multi-tenancy**: queries or repositories that bypass tenant filters; cross-tenant caching keys.
- **Messaging / functions**: unauthenticated or unvalidated message payloads acted on as trusted; poison-message behaviour that enables DoS.
- **Infrastructure (Bicep)**: public network access, over-broad role assignments, missing managed identity, storage/Service Bus keys instead of identities.
- **Dependencies**: new or upgraded packages that are unmaintained, suspicious, or have known vulnerabilities (check with `dotnet list package --vulnerable` when packages changed).

Skip anything the framework already guarantees (e.g. EF Core parameterises LINQ queries) and anything tooling already enforces.

### 3. Verify before reporting

For each candidate, confirm by reading the surrounding code that it is reachable, that no upstream control already mitigates it, and state a concrete exploit scenario. Drop it if you cannot.

### 4. Report

For each confirmed finding give:

- **Severity**: Critical / High / Medium / Low
- **Location**: file and line
- **Issue and exploit scenario**: one or two sentences
- **Suggested fix**

Items you suspect but could not confirm go in a separate short "Needs human confirmation" list, kept to genuinely plausible cases. If nothing found: "No security concerns found", plus a one-line summary of the areas examined. Keep under 400 words.

### Running in a sub-agent

If delegating, include in the prompt: the full diff command and commit list, the checklist from step 2, the "finding nothing is valid, do not pad" rule, the verify step, and the report format from step 4.
