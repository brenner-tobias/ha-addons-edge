# Changelog since v7.1.0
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
