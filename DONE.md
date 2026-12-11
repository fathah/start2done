# DONE — Definition of Done

> Mandatory completion review for every task. Apply each relevant gate; mark genuinely irrelevant gates N/A with a reason. Do not declare success when required checks are failing or unverified. Use evidence, not confidence.

## 1. Requirements and scope

- [ ] All agreed acceptance criteria are satisfied; root cause is addressed rather than hidden.
- [ ] Review the final diff, affected callers, shared functions, contracts, imports, consumers and downstream workflows. No unrelated changes, accidental deletions or unauthorized breaking changes.
- [ ] No temporary hacks, fake data in production paths, debug artifacts, dead code, duplicated business rules or unresolved task-critical TODOs.

## 2. Automated verification

- [ ] Meaningful tests cover changed behavior and regressions. For nontrivial work, verify 5–6 or more distinct relevant real-world scenarios; do not pad test counts.
- [ ] RED → GREEN evidence exists where feasible; exceptions are documented. Tests assert observable behavior and meaningful failures, not merely implementation details.
- [ ] Run relevant unit, integration and end-to-end tests, plus broader regression suites where shared behavior is affected. Exercise real boundaries when available.
- [ ] Run project-supported formatting checks, lint, type checking, compilation/build and applicable CI checks. Do not weaken configuration or skip tests to obtain green output.
- [ ] Record actual commands and results. Inspect coverage of changed critical paths; coverage percentage alone is not proof of correctness. Follow existing coverage requirements.

## 3. Performance and caching

- [ ] Review complexity and memory usage of changed hot paths. No avoidable repeated scans, N+1 queries, unbounded collections, unnecessary network calls or rendering work.
- [ ] Large collections use suitable pagination or streaming, bounded page sizes, deterministic ordering and appropriate query indexes. Verify first/last page, empty page, invalid cursor/offset and duplicate/missing items under the supported consistency model.
- [ ] Expensive repeated operations are cached where beneficial and safe, or the reason not to cache is clear. Verify cache hit/miss, expiry, invalidation after writes, key isolation and stale-data behavior as applicable.
- [ ] Measure representative workloads for performance-sensitive changes; record dataset, environment, latency/throughput or query evidence. Do not claim improvements without measurement. Avoid invented benchmarks.

## 4. UI and user experience

- [ ] Verify relevant states: initial loading, refreshing, empty, no search results, few records, many records, partial data, success, validation errors, server errors, retry, offline and access denied.
- [ ] Verify pagination, filters, sorting and search together; reset or preserve state intentionally. Handle rapid input and stale/out-of-order responses.
- [ ] Check duplicate clicks/submissions, slow requests, cancellation, navigation and recovery without losing user input unnecessarily.
- [ ] Check supported mobile/tablet/desktop sizes, long text, localization, keyboard navigation, focus, labels, contrast and existing design consistency.
- [ ] Visually inspect changed critical UI when tooling permits; report if not performed. Automated tests do not establish visual correctness alone.

## 5. Data integrity and API contracts

- [ ] Validate required, optional, null, empty, malformed, boundary and oversized inputs. Check response schemas, status codes and safe error messages.
- [ ] Verify database constraints, transaction rollback, concurrent updates, duplicate requests and idempotency where relevant.
- [ ] Check migration compatibility with existing records, backfills, indexes, deployment ordering and recovery strategy. Test migrations in a safe environment; do not touch production without authorization.
- [ ] Verify affected consumers and integrations, including backwards compatibility, external failures, timeouts and retry behavior.
- [ ] Check money precision, rounding, currency, timezone and date boundaries where applicable.

## 6. Security and privacy

- [ ] Test authorized and unauthorized access, resource ownership, cross-tenant access and role boundaries. Server-side enforcement exists independently of UI.
- [ ] Review applicable injection, XSS, CSRF, SSRF, file upload, rate limit and abuse risks. Validate external inputs and avoid exposing internal errors.
- [ ] No secrets, personal data or credentials in diffs, logs, client bundles or fixtures. Cache and storage isolation are correct.
- [ ] Review new dependencies, lockfile changes and available security scan results. Report unresolved relevant vulnerabilities and licensing concerns.

## 7. Reliability and deployment readiness

- [ ] External calls have appropriate timeouts, safe bounded retries and failure handling. Resources are released; background jobs and shutdown behavior are safe where affected.
- [ ] Logs and metrics are actionable and privacy-safe. Failures are not swallowed; partial failures are handled intentionally.
- [ ] Configuration, environment variables, documentation and deployment instructions are updated. No hidden local-only dependencies or hardcoded secrets.
- [ ] For risky changes, verify deployment compatibility, rollback/recovery plan and backup requirements. Do not claim deployment or production readiness beyond the evidence available.

## 8. Final review and persistent instructions

- [ ] Re-read START.md and applicable AGENTS.md. Check compliance with architecture, DRY, simplicity, types, naming and existing conventions.
- [ ] Update AGENTS.md only for durable, verified changes to architecture, commands, constraints or engineering decisions; preserve existing valid guidance and links to both standards.
- [ ] Review the diff and working tree; ensure user changes are preserved. No unauthorized commit, push, release or deployment.

## 9. Completion report

Use the following compact format. Every gate must be PASS, FAIL, NOT RUN or N/A (with reason for the last two). Group gates when evidence is shared. Do not mark a gate PASS merely because code was written.

- **Status:** VERIFIED COMPLETE / INCOMPLETE / BLOCKED
- **Implemented:** What changed and why.
- **Verification:** Commands actually run, outcomes, and relevant test scenarios.
- **Quality gates:** Results for applicable sections above, including evidence and exceptions.
- **Performance/security:** Relevant measured results and checks; explicitly state unmeasured or unverified areas.
- **Compatibility and operations:** Contract changes, migrations, configuration, rollout or recovery needs.
- **Remaining risks/blockers:** Failed checks, missing environment/access, assumptions and required user decisions.

If a required gate fails, fix it within authorized scope and repeat verification. If it cannot be fixed or executed, report INCOMPLETE or BLOCKED; do not silently waive it. A user-authorized exception must be documented and must not be represented as a passing check. Keep reports proportional to task complexity.
