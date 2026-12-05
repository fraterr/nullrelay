# NULLRELAY

End-to-end encrypted file transfer between two browsers, with no server in between.

**Live:** https://fraterr.github.io/nullrelay/

The whole application is one self-contained `index.html`: no backend, no accounts, no external scripts, no analytics. Files travel directly from one browser to the other over a WebRTC data channel and are never uploaded anywhere.

## How it works

1. **Role.** One person hosts the session, the other joins.
2. **Codes.** The host gets an invite code (or link) and sends it to the guest over any channel: chat, email, anything. The guest pastes it and gets a reply code to send back. These two codes replace the signaling server that WebRTC apps normally depend on.
3. **Verify.** Both screens show the same 12-digit verification code. Compare it over a channel you trust, ideally a voice call. If the digits match, nobody is sitting in the middle. Both sides must confirm before any file can be sent.
4. **Transfer.** Drop files in. The receiver must accept each file before any data is sent.

## Security design

- **No signaling server.** Connection setup is exchanged by hand, so there is no third party that could swap keys during setup.
- **Two layers of encryption.** WebRTC's own DTLS, plus an application layer: ephemeral ECDH (P-256) key agreement, HKDF-SHA-256, and AES-256-GCM with separate keys per direction.
- **Channel binding.** The session keys are derived from both public keys *and* both DTLS certificate fingerprints. An attacker who rewrites the codes in transit ends up with different keys and a different verification code.
- **Commit-reveal handshake.** The host commits to its public key before seeing the guest's, so an attacker cannot search for a key that produces a matching verification code.
- **Tamper and replay detection.** Every encrypted block uses an implicit counter as its nonce. A modified, dropped, reordered, or replayed block fails authentication; the session is closed and the keys are wiped.
- **Forward secrecy.** Keys are generated per session, are non-extractable, and are never stored.
- **No relay.** No TURN server is configured, so data never passes through an intermediary. If a direct connection is impossible, the transfer fails instead of falling back to a relay.
- **Locked-down page.** A strict Content Security Policy allows only the page's own script and stylesheet (pinned by SHA-256 hash) and forbids every network request from page code.

## Limits

No tool can promise total security. Know what this one does not cover:

- **The verification code is the protection against a man in the middle.** If you skip the comparison, or compare it over the same channel an attacker controls, you lose that protection.
- **Your IP address is visible** to the other person, and to the STUN server if you use one. NULLRELAY is not an anonymity tool.
- **A compromised device or browser** (malware, a hostile extension) can read files before they are encrypted.
- **You trust whoever serves the page.** See [Verifying the file](#verifying-the-file) below.
- **Some networks block direct connections.** Strict or symmetric NATs and some corporate firewalls will prevent the two browsers from reaching each other.
- **Exchange the codes promptly.** Until the inviter pastes the reply, routers drop the connection attempts. The page keeps trying for up to 3 minutes after the reply is copied, then gives up.
- **Received files are held in memory** until saved. Files above 1–2 GB may fail, depending on the device.

## Connection modes

| Mode | What it does |
| --- | --- |
| Public STUN (default) | Uses a public STUN server to discover your public address. The server sees your IP, never your files. |
| LAN only | No external server at all. Works when both devices are on the same local network. |
| Custom STUN | Use a STUN server you choose. |

## Running it yourself

There is nothing to build or install.

- Open `index.html` straight from disk, or
- serve the folder with any static web server, for example `python -m http.server`.

A modern browser is required (WebRTC, Web Crypto, and `CompressionStream`): current Chrome, Edge, Firefox, or Safari.

## Verifying the file

When you load the page from a website, you are trusting that host to serve the real file. For the strongest guarantee, download `index.html`, check its fingerprint, and open it from your own disk.

Current SHA-256 of `index.html`:

```
b66e9616f0b8b9caed9b781ae2eae841ed38854e1f6545fa106df12a834a0bb4
```

Check it with `sha256sum index.html` (Linux, Git Bash), `shasum -a 256 index.html` (macOS), or `Get-FileHash index.html` (PowerShell).

## Languages

English by default. French, Italian, Spanish, Russian, and German are available from the selector in the top-right corner.

## Development notes

- The Content Security Policy pins the inline `<script>` and `<style>` by hash. After **any** change to either block, recompute both SHA-256 hashes and update the `<meta http-equiv="Content-Security-Policy">` tag, or the browser will refuse to run the page.
- The hashes depend on the exact bytes, so `.gitattributes` forces LF line endings on checkout. Keep it.
- Update the fingerprint in this README whenever `index.html` changes.

## Status

This is an independent project and has not been audited by a third party. Review the code before relying on it for anything sensitive.

## License

[MIT](LICENSE)
