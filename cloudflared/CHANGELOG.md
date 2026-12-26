# Changelog since v7.2.0
- Merge pull request #1168 from homeassistant-apps/feature/tunnel-token-file 
- feat: read the tunnel token from a file in the app config folder

Remotely managed tunnels can now keep their token in /config/tunnel_token
(the app's own app_config folder) instead of the tunnel_token option.
cloudflared reads it with --token-file, so the token is not in the app
options, the Supervisor API, the process environment or Home Assistant's
shared secrets.yaml.

The tunnel_token option still takes precedence, so existing setups are
unchanged, and locally managed tunnels are used when neither is set. A token
file that exists but is unusable stops startup instead of falling back to a
locally managed tunnel. The launcher clears stray TUNNEL_TOKEN and
TUNNEL_TOKEN_FILE variables, which cloudflared would otherwise prefer.

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 
