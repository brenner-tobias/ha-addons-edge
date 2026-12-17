# Changelog since v7.0.23
- ⬆️ Update cloudflared to v2026.12.2 (#1136)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update cloudflared to v2026.12.1 (#1135)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Merge pull request #1131 from homeassistant-apps/test/isolate-shell-cases

test: isolate shell cases and make setup failures visible 
- Isolate shell tests and report fixture failures

Run each case with errexit in its own subshell so a failed assertion or setup does not hide later results. Use real jq filters in the Bashio mock and document how to run the fixture suite.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Merge pull request #1127 from martincortina/feat/allow-cloudflared-label

Allow --label in run_parameters 
- Merge branch 'main' into feat/allow-cloudflared-label 
- Merge pull request #1130 from homeassistant-apps/pr_trigger

Use pull_request trigger for PR Labels workflow 
- Fix CI error 
- Merge branch 'main' into feat/allow-cloudflared-label 
- ⬆️ Update cloudflared to v2026.12.0 (#1129)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Allow --label in run_parameters 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.1.1 (#1126)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
