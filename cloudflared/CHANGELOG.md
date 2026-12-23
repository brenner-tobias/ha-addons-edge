# Changelog since v7.1.0
- Merge pull request #1167 from homeassistant-apps/feature/tunnel-token-secrets-env

cloudflared: support Home Assistant secrets for tunnel tokens 
- docs: disambiguate app /config folder and token parameter note

Clarify that /config inside this app is its own app_config folder, not the
Home Assistant configuration directory, and note that the remote tunnel token
is now passed via TUNNEL_TOKEN.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- docs: clarify Home Assistant config path for secrets

Document /homeassistant as the current Home Assistant config directory and retain /config as a compatibility path.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Merge branch 'main' into feature/tunnel-token-secrets-env 
- docs: format tunnel token migration steps

Use ordered-list formatting accepted by the Markdown linter and apply the repository Prettier style.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- feat: support Home Assistant secrets for tunnel tokens

Mask tunnel_token in app configuration, guide existing remote-tunnel users through migration, and fail fast on empty or malformed secret references. Pass the resolved token to cloudflared via TUNNEL_TOKEN instead of command-line arguments.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Merge pull request #1166 from homeassistant-apps/docs/link-license

Link to the license instead of copying it 
- Merge branch 'main' into docs/link-license 
- Merge pull request #1165 from homeassistant-apps/docs/issue-form-redaction

Ask to remove secrets from issue reports 
- Merge branch 'main' into docs/issue-form-redaction 
- Merge pull request #1164 from homeassistant-apps/build/verify-cloudflared-checksum

Verify the cloudflared binary against pinned checksums 
- Merge branch 'main' into build/verify-cloudflared-checksum 
- Merge pull request #1163 from homeassistant-apps/fix/reject-duplicate-hostnames

Reject duplicate route hostnames 
- Merge branch 'main' into fix/reject-duplicate-hostnames 
- Merge pull request #1162 from homeassistant-apps/fix/reconcile-tunnel-create

Recover a tunnel created by a failed create attempt 
- Merge branch 'main' into fix/reconcile-tunnel-create 
- Merge pull request #1161 from homeassistant-apps/fix/proxy-cidr-containment

Accept trusted proxy ranges that contain the app networks 
- docs: link to the license instead of copying it

README.md and DOCS.md each contained a full copy of the MIT license text,
and DOCS.md named a different copyright holder than LICENSE.md. Link to
LICENSE.md instead, so there is a single source.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- docs: ask to remove secrets from issue reports

The bug report form asked for the whole app configuration and the complete
log, but only vaguely mentioned hiding sensitive information. Name the
tunnel_token and Cloudflare login URLs explicitly, so they are not posted
publicly.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- build: verify the cloudflared binary against pinned checksums

The build downloaded the cloudflared release binary without any
integrity check. Pin the SHA256 of the amd64 and aarch64 binaries in the
Dockerfile and verify the download with sha256sum, so a changed or
corrupted release asset fails the build. Unsupported architectures now
fail explicitly.

A Renovate regex manager updates the checksums through the
github-release-attachments datasource in the same automerged pull
request as the version.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- fix: reject duplicate route hostnames

A hostname listed in both external_hostname and additional_hosts, or
twice in additional_hosts, produced duplicate ingress rules. Cloudflared
uses the first matching rule, so the later service was silently ignored.
Fail validation with a clear message instead.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- fix: recover a tunnel created by a failed create attempt

If `cloudflared tunnel create` failed after Cloudflare had created the
tunnel, for example because the response was lost, every retry failed
because the name was taken, and the app exited asking the user to delete
the tunnel. After a failed attempt, fetch the credentials of the existing
tunnel instead, like the startup recovery does.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- fix: accept trusted proxy ranges containing the app networks

The startup check compared trusted_proxies entries with the app networks
as exact strings, so broader ranges such as 172.30.0.0/16 produced a
false "may reject Cloudflared requests" warning. Parse the entries as IP
networks and warn only for app networks that no trusted network
contains. A single network instead of a list is also accepted, like
Home Assistant does.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Merge pull request #1160 from homeassistant-apps/refactor/simplify-startup-scripts 
- Merge branch 'main' into refactor/simplify-startup-scripts 
- Merge pull request #1159 from homeassistant-apps/test/share-shell-helpers

test: share shell test helpers 
- Merge branch 'main' into test/share-shell-helpers 
- Merge pull request #1158 from homeassistant-apps/ci/shellcheck-healthcheck

ci: ShellCheck the health check script 
- Merge branch 'main' into ci/shellcheck-healthcheck 
- Merge pull request #1157 from homeassistant-apps/docs/fix-typos-and-names

docs: fix typos, outdated names and option lists 
- refactor: simplify startup scripts

- Read Home Assistant's .storage/http settings map through one shared
  jq function instead of two copies of the version 1/2/3 logic.
- Find the proxy settings (storage first, then the YAML http: key) and
  compute the missing trusted proxies in one jq call. Warning texts are
  unchanged.
- runWithRetry: every caller passed 4 attempts and a 2s delay, so fix
  them and keep only the description argument.
- checkConnectivity loops over the five endpoints, and createDNS routes
  external_hostname and the additional hosts in one loop. Log texts are
  unchanged.
- Rename _get_tunnel_name to getTunnelName and drop its own
  set -o pipefail.
- Define the generated config path once as CLOUDFLARED_CONFIG_FILE.
- Start a local tunnel with plain "run". The launcher passed
  bashio::config 'tunnel_name', which is the string "null" when the
  option is unset; cloudflared used the tunnel ID from the config
  either way.

New cases cover DNS routing with and without external_hostname, the
connectivity warnings, the YAML fallback when storage has no settings
map, and an http: !include that is not checked.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- test: share shell test helpers

Two suites each had a copy of run_test and assert_eq, and the other two
had their own fail. Move them to cloudflared/tests/test-helpers.sh,
together with make_case_dir, which removes a case's temporary directory
through an EXIT trap instead of manual rm/rmdir, and finish_tests.

test_run_parameters.sh now runs each case through run_test, so every
case reports PASS or FAIL and the suite continues after a failure.
Launch arguments are compared with assert_eq on "${array[*]@Q}" in this
suite and in test_startup_logging.sh.

The suites keep the same cases and case names. test_healthcheck.sh is
now executable like the other suites, and CONTRIBUTING.md describes the
helpers.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- ci: ShellCheck the health check script

The ShellCheck action finds scripts by extension or by a shell shebang.
rootfs/usr/bin/healthcheck has neither: its #!/command/with-contenv
bashio shebang does not match the action's regex, so CI never checked
it. Pass it as an additional file and add it to the local command in
CONTRIBUTING.md.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- docs: fix typos, outdated names and option lists

- Rename "Cloudflare Teams" to "Cloudflare Zero Trust" in DOCS.md and
  the README template, and align the template intro with README.md.
- List the notice log level.
- List run_parameters in schema order, without the zero-width spaces in
  --edge-bind-address, and state the --name=value form the schema
  requires.
- Close an unbalanced parenthesis, fix typos and remove four link
  definitions nothing refers to (markdownlint MD053).

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Merge pull request #1154 from homeassistant-apps/docs/warn-ignored-remote-options

enhancement: list ignored routing options for remote tunnels 
- Merge remote-tracking branch 'origin/main' into docs/warn-ignored-remote-options

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

# Conflicts:
#	cloudflared/rootfs/etc/s6-overlay/s6-rc.d/prepare/run.sh
#	cloudflared/tests/test_config_and_set_vars.sh 
- Merge pull request #1153 from homeassistant-apps/fix/report-cloudflare-login-failures

fix: report Cloudflare login failures clearly 
- Merge remote-tracking branch 'origin/main' into fix/report-cloudflare-login-failures

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>

# Conflicts:
#	cloudflared/tests/test_config_and_set_vars.sh 
- Merge pull request #1152 from homeassistant-apps/fix/recover-missing-tunnel-credentials

fix: recover missing local tunnel credentials 
- Merge branch 'main' into fix/recover-missing-tunnel-credentials

Resolve the conflict in the shell test list by keeping both the
credential recovery test and the proxy configuration tests from main.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Merge pull request #1151 from homeassistant-apps/feat/warn-home-assistant-proxy-config 
- Merge branch 'main' into feat/warn-home-assistant-proxy-config 
- Merge pull request #1144 from homeassistant-apps/ci/deploy-tested-revision 
- Merge branch 'main' into ci/deploy-tested-revision 
- Merge pull request #1143 from homeassistant-apps/ci/read-only-lint

ci: check formatting without writing and remove unused workflow wiring 
- fix: list ignored routing options for remote tunnels

When tunnel_token is configured, report which local routing options are also set so users can find the mismatch and configure those routes in Cloudflare. Do not log configured values.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- fix: report Cloudflare login failures clearly

Stop startup when cloudflared tunnel login fails or does not create its certificate, and explain how to obtain a fresh authorization link.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- fix: recover missing local tunnel credentials

Use cloudflared tunnel token to re-fetch credentials for an existing locally managed tunnel before creating a new one. Keep creation as the fallback when credentials cannot be recovered.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- fix: warn about missing Home Assistant proxy settings

Check Home Assistant's stored HTTP settings first and fall back to configuration.yaml. Warn when reverse proxy support or either Supervisor trusted-proxy range is missing.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Merge branch 'main' into ci/deploy-tested-revision 
- Merge branch 'main' into ci/read-only-lint 
- Merge pull request #1142 from homeassistant-apps/build/cache-dependency-layer

build: reuse the dependency layer when startup scripts change 
- Merge remote-tracking branch 'origin/main' into agents/pr-1142-fd48e044

# Conflicts:
#	cloudflared/Dockerfile 
- Merge branch 'main' into ci/deploy-tested-revision 
- Merge pull request #1148 from homeassistant-apps/docs/watchdog

feat: add a health check so the watchdog restarts a disconnected tunnel 
- Merge branch 'main' into docs/watchdog 
- Merge pull request #1145 from homeassistant-apps/docs/ipv6-trusted-proxy

docs: add the IPv6 trusted proxy range 
- Merge branch 'main' into docs/watchdog 
- Merge branch 'main' into docs/ipv6-trusted-proxy 
- Merge branch 'main' into ci/deploy-tested-revision 
- Merge branch 'main' into ci/read-only-lint 
- Merge branch 'main' into build/cache-dependency-layer 
- Merge pull request #1149 from homeassistant-apps/renovate/major-app-base-image

⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22 
- ⬆️ Update yq to 4.54.1-r1 for Alpine 3.25

Base image v22 moves to Alpine 3.25, which no longer ships yq-go 4.53.3-r2, breaking the image build. Also point the Renovate repology lookup at alpine_3_25 so the pin tracks the base image's Alpine release.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Report health within seconds and clarify the watchdog docs

Check every 5 seconds during the first 30 seconds, so the app reports
healthy right after it starts and the Supervisor's Start button stops
spinning sooner, as the Tailscale app does. The pinned Hadolint 2.4.0
rejects --start-interval, so switch CI to hadolint/hadolint-action v3.5.0
(Hadolint 2.15.1), the maintained successor with the same inputs and the
same info failure threshold.

In the docs, say that the health is reported every 30 seconds, that Home
Assistant restarts the app after 3 unhealthy reports in a row or when it
stops unexpectedly, and that health check restarts cannot reach the
Supervisor's restart limit, which only matters if the app keeps stopping
right after it starts.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Merge branch 'main' into docs/watchdog

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22 
- Mount build script instead of copying it

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Merge branch 'main' into ci/deploy-tested-revision 
- Merge branch 'main' into ci/read-only-lint 
- Merge branch 'main' into build/cache-dependency-layer 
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
- Drop --start-interval from the health check for CI's Hadolint

The pinned Hadolint 2.4.0 in CI rejects the flag. Without it, the first
check runs after one 30 second interval, which is still well within the 120
seconds the Supervisor waits for the first health state.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Add a health check so the Supervisor watchdog can restart a dead tunnel

The app had no Docker health check, so the watchdog could not react to a
tunnel that stays disconnected. cloudflared's /ready endpoint fails during
every short outage and while waiting for the first-time login, so the new
check only reports unhealthy if the tunnel

- was connected once, but has been disconnected for more than 5 minutes
- never connected within 1 hour after the first health check ran

The first health state is reported within seconds after the start, which the
Supervisor waits for. Document the watchdog in DOCS.md and run the new shell
tests in CI.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Document the watchdog toggle and its limits

Users expect the watchdog to bring the tunnel back after an outage, but it
is off by default, Supervisor caps automatic restarts, and it never checks
the tunnel connection. Explain how to enable it, what can still leave the
app stopped, and why the app has no health check.

Refs #1096

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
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
- Publish edge images only from the commit CI tested

A workflow_run deploy builds github.sha, which is the tip of main when
the CI run finished, not the commit that CI tested. When several pushes
land close together, a deploy can publish a commit whose own CI has not
finished, and fork pull requests from a branch named main pass the
branch filter.

Run the information job only for successful push or workflow_dispatch CI
runs on this repository's main branch, and only while the tested
head_sha is still github.sha. Give skipped runs their own concurrency
group so they cannot cancel a pending deploy.

Push both tags with Buildx instead of loading the image and running two
docker push commands. Disable provenance so each tag remains a single
image manifest, as published today.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Make CI lint read-only and drop unused workflow wiring

Run Prettier with --check in dry mode so the lint job reports formatting
problems instead of committing and pushing "Prettified Code!" fixes with
the workflow token.

Lint every tracked JSON file individually, including files under hidden
directories that the globstar pattern skipped, and fail when the file
list cannot be read.

Use the slug from the app information action directly. The override step
read inputs.slug, which neither workflow declares. Also remove the unused
build output and the BUILD_FROM build argument, which had no producer
and no consumer.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
- Install dependencies before copying runtime scripts

Copy only build.sh before running it, then copy the rest of rootfs.
Editing a launcher or s6 script no longer invalidates the layer that
installs yq and downloads cloudflared, while changes to build.sh, the
pinned versions, the architecture or the base image still rebuild it.

Also replace the stale comment that said the script installs caddy.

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
