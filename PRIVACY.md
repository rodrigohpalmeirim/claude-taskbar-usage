# Privacy Policy

Applies to **Claude Taskbar Usage** (`ClaudeTaskbarUsage.exe`), all versions. Last updated: 2026-12-13.

Claude Taskbar Usage is an unofficial, open-source tool. It is not affiliated with Anthropic. It has no server of its own, no analytics, no telemetry and no crash reporting. The developer receives no data from the app.

## Data the app accesses

| Data | Where it comes from | What it is used for |
| --- | --- | --- |
| Claude Code OAuth access token | `%USERPROFILE%\.claude\.credentials.json` (or `CLAUDE_CONFIG_DIR`), written by Claude Code | Authenticating the usage request to Anthropic |
| Usage limits of your Claude account: percentage used and reset time of the 5-hour, weekly and per-model limits | Anthropic's response to that request | Drawing the widget and its tooltip |
| Installed Claude Code version | Running `claude --version` locally | The `User-Agent` header of the usage request |
| Time since your last keyboard or mouse input (a duration only, not what you typed or clicked) | Windows | Polling less often while you are away |

The app does not read your conversations, prompts, files, email address, name or billing details.

## Where data is sent

The app contacts two hosts and no others.

**`api.anthropic.com`** (Anthropic). Every few minutes the app sends a `GET` request to `https://api.anthropic.com/api/oauth/usage` over HTTPS. The request carries the access token in the `Authorization` header and a `claude-code/<version>` `User-Agent`. Its only purpose is to fetch your usage limits. Anthropic is the service that issued the token, and handles the request under [its own privacy policy](https://www.anthropic.com/legal/privacy).

**`api.github.com` and `github.com`** (GitHub). Once a day, and 30 seconds after start, the app asks the GitHub API for the latest release of this repository. If you choose **Update** from the menu, it downloads the new exe and its SHA-256 checksum from that release, verifies the checksum, replaces itself and restarts. These requests carry no account data and no token, only a `ClaudeTaskbarUsage/<version>` `User-Agent`. As with any web request, GitHub sees your IP address, and handles it under [its own privacy statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement). Turn the check off with right-click → **Check for updates daily**, or `"check_updates": false` in the settings file. With the check off, the app never contacts GitHub.

Requests go through the proxy configured in Windows, if there is one.

## Token handling

- The token is read from the credentials file each time a usage request is made and is held in memory only for that request.
- It is sent to `api.anthropic.com` only, over HTTPS.
- It is never written to the log, the settings file, the registry or any other file, and it is never sent to GitHub or anyone else.
- The app never modifies the credentials file. If Anthropic rejects the token as expired, the app runs the locally installed Claude Code CLI (`claude update`, at most every 30 minutes) so that Claude Code renews its own login.

## Data stored on your PC

| Location | Contents | Retention |
| --- | --- | --- |
| `%APPDATA%\ClaudeTaskbarUsage\config.json` | Display and polling settings (which elements are shown, bar width, position, theme, poll intervals, update check on/off). No account data. | Until you delete it |
| `%LOCALAPPDATA%\ClaudeTaskbarUsage\widget.log` | Timestamped events of the current run: start, window creation, connection or HTTP errors (status code only), update checks and installs. No token, no usage figures, no account identifiers. | Cleared each time the app starts (kept once across the restart that follows a self-update) |
| `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`, value `ClaudeTaskbarUsage` | The path of the exe. Written only if you turn on **Start with Windows**. | Until you turn the option off |
| `ClaudeTaskbarUsage.exe.old`, next to the exe | The previous version, left behind by a self-update | Deleted by the new version at its first update check, about 30 seconds after it starts |

Usage figures are kept in memory only and are gone when the app exits.

## Deleting your data

Quit the app, turn off **Start with Windows** (or delete the registry value above), then delete the exe and the two `ClaudeTaskbarUsage` folders listed above. Nothing is stored anywhere else, so there is nothing to delete on a server.

## Sharing

No data is shared with or sold to anyone. The only parties that receive anything are Anthropic and GitHub, exactly as described under [Where data is sent](#where-data-is-sent).

## Changes and contact

Changes to this policy are made in this file, and its [history](https://github.com/rodrigohpalmeirim/claude-taskbar-usage/commits/main/PRIVACY.md) shows every revision. Questions: open an issue at <https://github.com/rodrigohpalmeirim/claude-taskbar-usage/issues>.
