# Changelog since v7.1.0
- Merge pull request #1138 from homeassistant-apps/fix/retry-final-backoff

fix: skip backoff after the final Cloudflare API attempt 
- Merge branch 'main' into fix/retry-final-backoff 
- Merge pull request #1134 from homeassistant-apps/fix/preserve-run-parameters

fix: preserve spaces in cloudflared run parameters 
- Skip backoff after the final retry attempt

Count total attempts in runWithRetry and sleep only when another attempt remains, so exhausted Cloudflare API calls fail 16 seconds sooner. Report the final failure without announcing a retry, and cover exhaustion and transient failures with recorded delays.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Fix ShellCheck note in run parameter tests

Document the config-read mock that readRunParameters calls indirectly, matching the targeted SC2329 directives used by the startup logging tests. Clarify that each run parameter option belongs in its own list item.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Preserve configured Cloudflared run arguments

Read run_parameters once as a JSON list and preserve each value as one argument in the launcher and prepare-time log-level parser. Keep verbose config logging protected, and report config-read or jq failures instead of launching with partial arguments.

Add exact-argv and parser-error regressions, extend real-Bashio logging coverage, and document the one-item/one-argument contract. Follow-up to #1127.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Merge pull request #1132 from homeassistant-apps/fix/redact-startup-logs

fix: keep tunnel credentials out of startup logs 
- Fix ShellCheck notes in startup logging changes

Let ShellCheck follow the shared config helper via its existing source directives, and document intentionally indirect test mocks. Document the matching local ShellCheck command.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Protect configuration reads through real Bashio logging

Limit verbose logging only during configuration reads so Bashio cannot dump API responses or config arguments. Preserve app traces, errors, tunnel arguments, and ingress behavior.

Replace mock-only redaction checks with real-Bashio integration tests for both tunnel modes and read failures. Run them in both architecture images and document the logging boundary.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Redact tunnel credentials from startup logs

Avoid logging the tunnel command, credential file, app route objects, or generated ingress config. Extract user-controlled JSON quietly so trace-level helper logging cannot expose its input. Add synthetic-marker coverage for the token, routes, and credentials.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
