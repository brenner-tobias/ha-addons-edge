# Changelog since v7.1.0
- Merge pull request #1145 from homeassistant-apps/docs/ipv6-trusted-proxy

docs: add the IPv6 trusted proxy range 
- Merge branch 'main' into docs/ipv6-trusted-proxy 
- Merge pull request #1149 from homeassistant-apps/renovate/major-app-base-image

⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22 
- ⬆️ Update yq to 4.54.1-r1 for Alpine 3.25

Base image v22 moves to Alpine 3.25, which no longer ships yq-go 4.53.3-r2, breaking the image build. Also point the Renovate repology lookup at alpine_3_25 so the pin tracks the base image's Alpine release.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22 
- Merge branch 'main' into docs/ipv6-trusted-proxy 
- Merge pull request #1146 from homeassistant-apps/fix/s6-user-bundle-warning

fix: migrate the s6 user bundle to the supported directory 
- Merge branch 'main' into fix/s6-user-bundle-warning 
- Merge pull request #1147 from homeassistant-apps/fix/wait-for-dns 
- Merge branch 'main' into fix/wait-for-dns 
- Merge pull request #1141 from homeassistant-apps/docs/remote-tunnel-options 
- Merge branch 'main' into docs/remote-tunnel-options 
- Merge pull request #1140 from homeassistant-apps/refactor/typed-ingress-json 
- Merge branch 'main' into refactor/typed-ingress-json 
- Merge pull request #1139 from homeassistant-apps/refactor/ha-url-detection 
- Merge branch 'main' into refactor/ha-url-detection 
- Merge pull request #1138 from homeassistant-apps/fix/retry-final-backoff

fix: skip backoff after the final Cloudflare API attempt 
- Apply suggestion from @felipecrs

Co-authored-by: Felipe Santos <felipecassiors@gmail.com> 
- Merge branch 'main' into docs/remote-tunnel-options 
- Merge branch 'main' into refactor/typed-ingress-json 
- Merge branch 'main' into refactor/ha-url-detection 
- Merge branch 'main' into fix/retry-final-backoff 
- Merge pull request #1134 from homeassistant-apps/fix/preserve-run-parameters

fix: preserve spaces in cloudflared run parameters 
- Keep DNS wait changes apart from other open PRs

#1138, #1139, #1140 and #1141 edit the lines next to where the DNS wait
call and its test case were added, and #1138 uses an array called
warnings that ShellCheck mixes up with the test counter of the same name.

Wait for DNS first in the remote branch, move the test case to its own
block before the summary, and give its counters distinct names. Every
open PR now merges cleanly with this branch, and the combined tree passes
ShellCheck and the shell tests.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Wait for DNS before connecting to Cloudflare

After a power outage, Home Assistant can start the app before the router
provides DNS. Local mode then failed its Cloudflare API retries and remote
mode failed edge discovery, so the app stopped with an error.

Supervisor's watchdog is off by default, and when enabled it only allows ten
restarts per 30 minutes. Fast failing restarts used up that budget before
the network came back, leaving the tunnel down until someone restarted it.

Wait without a time limit until either region1.v2.argotunnel.com or
api.cloudflare.com resolves, in both modes. Normal starts do not wait, and
the warning repeats every minute while DNS is unavailable.

Refs #1096

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Move s6 user bundle to supported directory

s6-overlay 3.2.3.2 deprecates defining the user bundle under
s6-rc.d. Move the prepare bundle to user-bundles.d to remove the
startup warning and retain compatibility with the upcoming major
s6-overlay release.

Addresses #1073

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Document the IPv6 trusted proxy range

Supervisor 2026.04 enables IPv6 on its docker network for all
installations. The app still reaches Home Assistant over IPv4 when a
service points to homeassistant, but a service that is reached over IPv6
arrives from the app's fd0c:ac1e:2100:: address. Home Assistant rejects
it with 400 Bad Request unless that range is a trusted proxy.

List fd0c:ac1e:2100::/48 next to 172.30.33.0/24 and explain when the
IPv6 entry matters.

Fixes #1128

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Clarify which options apply to remote tunnels

A tunnel token moves routing to Cloudflare, but post_quantum,
run_parameters and log_level still apply. Say so in the setup steps, the
configuration overview, the seven tunnel_token translations and the
remote-mode startup message instead of claiming every other option is
ignored.

Also fix the remote setup link to the HTTP server section, document that
catch_all_service and nginx_proxy_manager are rejected together, drop
loglevel from the list of default launcher arguments, and explain how
log_level differs from Cloudflared's --loglevel.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Drop unreachable catch-all read check

bashio::config always returns success, so the explicit failure branch
could never run. Keep reading the catch-all value into a variable before
the build.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Build local ingress JSON with typed jq arguments

Split building the tunnel config from writing and validating it.
buildCloudflaredConfig passes every configured value to a single jq call
as --arg or --jsonargs data, keeps the route order (Home Assistant,
additional hosts, one catch-all), and keeps an explicit
disableChunkedEncoding false. Build, write, catch-all and additional_hosts
read failures now stop startup with a clear message instead of being
dropped.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Isolate Home Assistant URL detection

Move port and TLS discovery into setHomeAssistantUrl and define how
storage and configuration.yaml interact. HTTP storage is read with one jq
call, so malformed JSON is reported as a parse failure rather than an
unknown version, and storage version 3 (Home Assistant 2026.11+) no longer
warns. Once a storage settings map exists it decides TLS; YAML is parsed
only for values storage cannot provide, and null YAML certificate values
no longer select HTTPS.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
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
