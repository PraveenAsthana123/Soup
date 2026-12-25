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
| eval/dangerouslySetInnerHTML | True |
| Possible hardcoded secret | False |
| Personal-data columns in migrations | none seen |

## OWASP Top 10 (2021) coverage

All ten categories: NOT TESTED (no DAST/pen test run). Rows above are code heuristics only.

## Secrets

Environment variable names: ANTHROPIC_API_KEY, CI, CUDA_HOME, CUDA_VERSION, HF_ENDPOINT, HF_TOKEN, HUGGINGFACE_HUB_TOKEN, LLAMA_CPP_PATH, LOCAL_RANK, MASTER_ADDR, MASTER_PORT, OPENAI_API_KEY, PYTHONIOENCODING, PYTORCH_CUDA_ALLOC_CONF, RANK, SOUP_ADVISE_HISTORY_PATH, SOUP_AUDIT_LOG_PATH, SOUP_BATCH_CACHE_PATH, SOUP_BRANCHES_DIR, SOUP_DB_PATH, SOUP_DEPLOY_AUTOPILOT_CACHE, SOUP_EDIT_GOVERNOR_DB, SOUP_LAYER_STREAM_CACHE_DIR, SOUP_LOOP_SERVE_ENDPOINT, SOUP_LOOP_TRACE_DIR, SOUP_MCP_RUN_ID, SOUP_NAMESPACE_PIN_DB, SOUP_NO_AUDIT_LOG, SOUP_REGISTRY_DB_PATH, SOUP_SIGNING_KEY, SOUP_SPECTRUM_CACHE_DIR, SOUP_TEST_MULTI_GPU, WORLD_SIZE. Values must never be committed.

## Open security work

- No security headers in next.config
- No auth/session code found
- No middleware route guard found
