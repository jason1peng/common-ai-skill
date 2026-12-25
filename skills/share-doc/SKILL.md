---
name: share-doc
description: "Share a generated document (HTML, Markdown, PDF, image) with the user in a way they can actually open, whether they sit at this machine or connect remotely (SSH, phone, tablet, Tailscale). Picks the most private working channel, serves only the shared file, verifies the link, and stops the server afterward. Use when you produce a report, HTML explainer, diagram, or preview the user should open, or when the user says they cannot open a file:// link, are remote, or asks to share or send a doc."
---

# Share Doc

A `file://` link or `open` command only helps a user sitting at this machine. Before handing over a document, pick a channel the user can open, keep it private, and prove the link works.

## 1. Decide whether the user is local or remote

Treat the user as **remote** when any of these hold; otherwise ask once rather than guessing:

- They said so ("I'm remote", "on my phone", "can't open that link").
- The session runs over SSH (`SSH_CONNECTION` or `SSH_TTY` set), or in a remote/mobile agent client.
- An earlier local `open` or `file://` link did not reach them.

Local user: link the file with `file://` (and `open` it if they asked). Stop here.

## 2. Pick the channel (most private first)

| Order | Channel | Use when | Who can open it |
| --- | --- | --- | --- |
| 1 | Tailscale-bound HTTP server | Tailscale is running on this machine (`tailscale ip -4` succeeds; on macOS the CLI may live at `/Applications/Tailscale.app/Contents/MacOS/Tailscale`) | Only devices on the user's tailnet |
| 2 | LAN-bound HTTP server | The user confirms they are on the same local network | Anyone on that network |
| 3 | Content in a place the user already uses | The doc belongs with existing work: PR description or comment, repo file on a pushed branch, or an artifact the client renders | Whoever can see that PR or repo |
| 4 | Public link (gist, paste site, public tunnel such as ngrok or cloudflared) | **Only after the user explicitly approves**, and never for secrets, internal code, or personal data | Anyone with the link; secret gists are unlisted, not private |

Never bind to `0.0.0.0` or open a public tunnel without explicit approval. Never weaken firewall, VPN, or auth settings to make a link work; if no private channel works, say so and offer options 3 or 4.

## 3. Serve only what is shared

1. Copy the document (and any assets it references) into a dedicated directory, e.g. `<scratch>/share/<short-name>/`. Never serve a home, repo, or scratch directory that holds other files.
2. Pick a free port, then start the server bound to the chosen interface only, as a background or daemon process:

   ```bash
   SHARE_DIR=<scratch>/share/<short-name>
   BIND_IP=$(tailscale ip -4 | head -n1)        # or the confirmed LAN IP
   python3 -m http.server 8765 --bind "$BIND_IP" --directory "$SHARE_DIR"
   ```

3. Prefer the tailnet DNS name for the link when available (`tailscale status --json` → `.Self.DNSName`, trailing dot removed); give the IP URL as a fallback.

## 4. Verify before sharing

- `curl -sI http://<host>:<port>/<file>` returns `200` with the expected content type.
- For HTML, keep it self-contained (inline CSS, no local absolute asset paths) and readable on a phone: viewport meta tag, wide tables wrapped in a horizontally scrollable container.
- Never claim a link works without this check.

## 5. Hand it over

Reply with:

- The primary URL and a fallback URL.
- Who can open it (for example, "only devices on your tailnet").
- That the server keeps running until they are done, and an offer to stop it.

## 6. Clean up

When the user is done, or at the end of the task if they did not ask to keep it: stop the server and delete the share directory. Do not leave long-lived servers running unannounced.
