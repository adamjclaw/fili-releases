# Fili desktop releases

[Get started with Fili](https://fili-ai.com/setup) · [Latest release](https://github.com/adamjclaw/fili-releases/releases/latest)

Version 1.5.0 supports Macs with Apple silicon. You’ll need Xcode Command Line Tools, system Python 3.8 or later at `/usr/bin/python3`, and an unlocked Keychain.

To upgrade an earlier installation, rerun the signed command at [Setup](https://fili-ai.com/setup). Existing updaters cannot verify this release’s new manifest marker.

## Connect from chat

1. Open Codex, Claude Code or Antigravity on your Mac and paste the prompt below.
2. Sign in with Google if asked. Approve only if the app, device, requested access and code match your chat.
3. Return to chat to finish setup. Restart your app. In Codex, review the Fili hooks in `/hooks`.
4. In a new chat in `~/fili-personal/`, ask your bot to check memory access. After a completed turn, ask it to verify that the turn was saved. Verify capture in Antigravity before relying on it.

> Set up Fili for this app using https://fili-ai.com/setup. Open the authorization page for me and verify the connection. If setup isn't supported here, show me the closest supported option.

## Hosted connections and uploads

For compatible remote MCP clients use `https://fili-ai.com/mcp`. Approve each app separately, then ask it to verify access. Existing tenant links still work. An app that can recall a note may need separate permission to upload a document. Automatic capture depends on the client and workspace.

[Upload to Fili](https://fili-ai.com/upload) takes you through sign-in before you choose a file. Ask your agent to check the receipt after sending anything. A queued receipt means processing is still pending.

## Verify the download

The [installer](https://fili-ai.com/setup#install) downloads `fili-macos-arm64.zip` and checks the Ed25519 signature and file hashes before installing. For manual verification, verify `SHA256SUMS.sig` against `SHA256SUMS` with your trusted Fili release key, then compare the ZIP digest.

The SHA-256 fingerprint of the 32-byte public key `fili-release.pub` is `6ae1b33441b03a4eec55047929f2b16e71ff1deca5278bc925352a695db88f19`.

