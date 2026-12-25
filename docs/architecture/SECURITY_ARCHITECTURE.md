# Security architecture

> Derived from this repository by static inspection on 2026-12-24. Heuristic, needs human triage. Nothing here is a certification, audit result or measured value; unknowns say NOT DOCUMENTED / NOT ASSESSED.

## Static findings

| Control | Finding |
|---|---|
| Authentication/session code present | False |
| Route guard middleware | False |
| Role/permission terms in code | True |
| Parameterised SQL seen ($1) | False |
| SQL built from template strings | False |
| Input validation library | True |
| Security headers configured | False |
| eval/dangerouslySetInnerHTML | False |
| Possible hardcoded secret | False |
| Personal-data columns in migrations | none seen |

## OWASP Top 10 (2021) coverage

All ten categories: NOT TESTED (no DAST/pen test run). Rows above are code heuristics only.

## Secrets

Environment variable names: BEAM_JIRA_BOT_PASSWORD, BEAM_JIRA_BOT_USERNAME, BEAM_PYTHON, CLOUDSDK_COMPUTE_REGION, CONTROL_API_SERVICE_DESCRIPTOR, DB_DBNAME, DB_DBPWD, DB_DBUSERNAME, DB_HOST, DB_PORT, EXPANSION_JAR, EXPANSION_PORT, GH_ACCESS_TOKEN, LOAD_TEST_ENABLED, LOGGING_API_SERVICE_DESCRIPTOR, PIPELINE_OPTIONS, RUN_SKIPPED_PY3_TESTS, SEMI_PERSISTENT_DIRECTORY, TEST_TMPDIR, TF_CPP_MIN_LOG_LEVEL, WORKER_ID, WORKSPACE. Values must never be committed.

## Open security work

- No security headers in next.config
- No auth/session code found
- No middleware route guard found
