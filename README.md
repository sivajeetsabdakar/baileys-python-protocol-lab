# baileys-python-test

This is a contained capability spike for checking whether Python can support the
same low-level building blocks Baileys uses.

## Environment

The recommended Conda env is:

```powershell
conda activate baileys
```

It was created with Python 3.12 because crypto, protobuf, websocket, and build
tooling support is more mature than on 3.13.

## Run The Offline Checks

```powershell
conda run -n baileys python scripts/generate_proto.py
conda run -n baileys python scripts/generate_wabinary_tokens.py
conda run -n baileys python scripts/capability_check.py
conda run -n baileys python -m pytest
```

If `conda run` is slow or locks a temp file on Windows, call the environment
Python directly:

```powershell
& C:\Users\sagar\.conda\envs\baileys\python.exe scripts\capability_check.py
```

## Current Milestones

| Milestone | Status | Notes |
| --- | --- | --- |
| Generate Python classes from `WAProto.proto` | Implemented | Uses `grpc_tools.protoc` against the real Baileys proto with a local enum-zero compatibility patch. |
| Binary node encode/decode | Implemented baseline | Raw nodes, token dictionaries, nibble/hex packing, AD-JID encode/decode, FB-JID decode, interop-JID decode, and compressed frame decode are covered by vectors. |
| Noise crypto primitives | Partial | AES-GCM/CTR/CBC, HMAC, SHA-256, HKDF, X25519 are present. |
| Signal Curve25519/XEdDSA primitive compatibility | Implemented | Python vectors match Baileys' `libsignal@6.0.0`; Node verifies Python signatures. |
| Full Signal session protocol | Implemented | Rust-backed `signal-protocol` builds locally; prekey message and reply round-trip passes. |
| Signal group sender-key protocol | Implemented | Sender-key distribution, group encrypt, and group decrypt round-trip passes. |
| App-state key expansion | Implemented | Matches `whatsapp-rust-bridge.expandAppStateKeys` vectors via HKDF info `WhatsApp Mutation Keys`. |
| Media key derivation | Implemented | Matches `whatsapp-rust-bridge.hkdf` for image media keys. |
| Pairing-code PBKDF2 | Implemented | Matches Node/WebCrypto-compatible PBKDF2-SHA256 behavior. |
| Binary frame decompression | Implemented | Handles uncompressed `0x00` and compressed `0x02` zlib-prefixed frames, then decodes tokenized nodes. |
| WebSocket connect skeleton | Implemented | `scripts/live_websocket_probe.py` opens the WA WebSocket with Python. |
| Live Noise server hello | Implemented | `scripts/noise_handshake_probe.py` sends client hello, decrypts server hello, and verifies the WA certificate chain. |
| Live registration bootstrap | Implemented | `scripts/registration_bootstrap_probe.py` sends `clientFinish`, enters encrypted transport, and decodes the first `pair-device` node. |
| QR ref payload generation | Implemented probe | `scripts/qr_ref_probe.py` acknowledges `pair-device` and prints a Baileys-compatible QR payload string without scanning it. |
| Live QR pairing | Implemented | `scripts/live_pair_probe.py` survives server ping, receives `pair-success`, verifies ADV HMAC/signature, sends `pair-device-sign`, and persists auth. |
| Saved-auth login | Implemented | `scripts/login_probe.py` reuses `auth/live_pair_creds.json` and receives WhatsApp `success`. |
| Tokenized binary-node dictionary parity | Implemented baseline | Token tables are generated from Baileys `constants.ts`; known bridge vector matches exactly. |
| Pair using QR/pairing code | Implemented | Live QR scan and post-pairing reconnect have been proven. Pairing-code companion hello is live-proven with `PAIRING_CODE_REQUEST_ONLY_OK`; companion finish/key-bundle generation is offline-tested and waits for manual phone code entry for full live pair-success. |
| Persistent saved-auth socket | Implemented probe | `scripts/persistent_login_probe.py` stays online, sends active/unified-session, replies to pings, sends client pings, handles offline preview, and uploads a small prekey proof batch. |
| Incoming Signal decrypt | Implemented probe | `scripts/decrypt_capture_probe.py` decrypts a captured real `pkmsg` into WAProto; first proven payload was `APP_STATE_SYNC_KEY_SHARE`. Reusable `message_decrypt.py` also handles persisted-session `msg` offline. |
| Signal auth persistence | Implemented baseline | `auth_store.py` hydrates Baileys-style JSON credentials into the native Signal store, exports sessions after decrypt, and removes consumed one-time prekeys. |
| Prekey digest/rotation | Implemented | `prekeys.py` builds Baileys-shaped digest, upload, and signed-prekey rotation nodes with next/first-unuploaded bookkeeping. `prekey_maintenance_probe.py --rotate` proved live signed-prekey rotation and persisted key id `2` after server `result`. |
| Post-login node classification | Implemented baseline | `socket_nodes.py` classifies the common live saved-auth nodes observed so far: success, ping, edge routing, dirty/offline sync, notifications, receipts, messages, and IQ results/errors. |
| Send one text message | Implemented | `send_text_probe.py --to 51213374591183@lid` defaults to the proven live LID 1:1 top-level `enc` path. `send_text_probe.py --to 51213374591183@lid --usync-fanout` also proved Baileys-style USync participants fanout and received a no-error server `ack` for id `3EB0FD8B1E3928A13B3264`. |
| Receive/decrypt one text message | Implemented | `captures/live_text_attempt.jsonl` replayed through `decrypt_capture_probe.py --all --require-text` decrypted real live chat text into WAProto `conversation` and `extendedTextMessage`. |
| Group sender-key receive | Implemented offline, live blocked | `message_decrypt.py` can persist sender-key distribution messages and decrypt `skmsg`; offline vector passes. `group_participating_probe.py` returned zero groups for this live account, so real incoming group proof needs an account with group traffic. |
| Send/download media | Implemented | `send_image_probe.py --to 51213374591183@lid` fetched `media_conn`, encrypted/uploaded a PNG, downloaded/decrypted it back to the original bytes, sent an `imageMessage`, and received no-error ack id `3EB0A43BB8CFCB5223A220`. |
| Reconnect/routing/retry | Implemented baseline | `reconnect_probe.py --cycles 2 --settle-seconds 12` live-proved two saved-auth reconnects with saved routing info in the WebSocket `ED` query param and Noise intro. `retry.py` builds retry receipts, extracts retry key bundles, and injects a replacement Signal session offline. |
| Pairing-code flow | Implemented baseline | `pairing_code.py` matches Baileys' Crockford code, PBKDF2/AES-CTR companion public-key wrapping, companion hello node, HKDF/AES-GCM finish bundle, and ADV secret derivation. `pairing_code_probe.py --code-only-timeout 8` live-proved the server accepts the separate code flow and returns `link_code_pairing_ref`. |
| Library packaging/API | Implemented baseline | `pyproject.toml` now supports editable install with generated package data. `baileys_python_test` exports `WhatsAppWebClient`, message builders, binary nodes, and pairing-code builders. `examples/` contains saved-auth login and pairing-code request examples. |

## Library API

Install the spike package in the Conda env:

```powershell
& C:\Users\sagar\.conda\envs\baileys\python.exe -m pip install -e .
```

Minimal saved-auth login:

```python
import asyncio
from pathlib import Path
from baileys_python_test import WhatsAppWebClient

async def main():
    async with WhatsAppWebClient(Path("auth/live_pair_creds.json")) as client:
        success = await client.wait_for_success(timeout=60)
        print(success.attrs)

asyncio.run(main())
```

The API login path has been live-proven with `CLIENT_API_LOGIN_SUCCESS`.

## Big Early Finding

Python is capable of the required primitives. The main risk is not Python itself;
it is matching Baileys byte-for-byte for Noise certificate verification,
tokenized binary-node dictionaries, and full WhatsApp auth/socket behavior.

## Caveat Checks

```powershell
& C:\Users\sagar\.conda\envs\baileys\python.exe scripts\caveat_check.py
```

This currently includes tokenized binary-node, app-state, media, pairing, zlib,
and group sender-key checks.

## Live Noise Check

```powershell
& C:\Users\sagar\.conda\envs\baileys\python.exe scripts\noise_handshake_probe.py
```

This stops before account registration. It proves the Python Noise transcript can
receive and verify WhatsApp's server hello.

## Live Registration And QR Checks

```powershell
& C:\Users\sagar\.conda\envs\baileys\python.exe scripts\registration_bootstrap_probe.py
& C:\Users\sagar\.conda\envs\baileys\python.exe scripts\qr_ref_probe.py
& C:\Users\sagar\.conda\envs\baileys\python.exe scripts\live_pair_probe.py
& C:\Users\sagar\.conda\envs\baileys\python.exe scripts\login_probe.py
& C:\Users\sagar\.conda\envs\baileys\python.exe scripts\persistent_login_probe.py --duration 90
& C:\Users\sagar\.conda\envs\baileys\python.exe scripts\decrypt_capture_probe.py
& C:\Users\sagar\.conda\envs\baileys\python.exe scripts\prekey_maintenance_probe.py --timeout 60
& C:\Users\sagar\.conda\envs\baileys\python.exe scripts\decrypt_capture_probe.py --capture-path captures\post_login_messages.jsonl --no-persist --all --require-text
& C:\Users\sagar\.conda\envs\baileys\python.exe scripts\send_text_probe.py --to 51213374591183@lid --text "Python Baileys test message" --watch 35
& C:\Users\sagar\.conda\envs\baileys\python.exe scripts\send_text_probe.py --to 51213374591183@lid --text "Python Baileys USync fanout no phash" --usync-fanout --watch 35
& C:\Users\sagar\.conda\envs\baileys\python.exe scripts\group_participating_probe.py --timeout 60
& C:\Users\sagar\.conda\envs\baileys\python.exe scripts\send_image_probe.py --to 51213374591183@lid --caption "Python Baileys image test" --watch 35
& C:\Users\sagar\.conda\envs\baileys\python.exe scripts\reconnect_probe.py --cycles 2 --settle-seconds 12
& C:\Users\sagar\.conda\envs\baileys\python.exe scripts\pairing_code_probe.py --code-only-timeout 8
& C:\Users\sagar\.conda\envs\baileys\python.exe examples\pairing_code_request.py
```

The QR-ref probe intentionally stops after generating the QR payload string. The
live pair probe writes and opens `live_pair_qr.png`, waits for a phone scan, then
handles the `pair-success` signature reply and saves `auth/live_pair_creds.json`.
The login probe reuses that saved auth for the post-pairing reconnect.
The persistent login probe keeps the authenticated socket open long enough to
exercise ping handling and lightweight post-login nodes.
The decrypt probe persists the created Signal session by default after a
successful decrypt; pass `--no-persist` to replay captured messages without
editing `auth/live_pair_creds.json`.
The prekey maintenance probe only sends the read-only digest request by default.
Passing `--rotate` sends signed-prekey rotation and persists the new key only
after WhatsApp returns a result. This has been live-proven with key id `2`.
The all-node decrypt command now proves real user chat text when replayed
against `captures/live_text_attempt.jsonl`. Older captures may still contain
only protocol sync payloads.
The send-text probe defaults to the proven live LID 1:1 top-level `enc` path.
Pass `--usync-fanout` to run Baileys-style device discovery, encrypt session
assertion, participants wrapping, own-device DSM fanout, and `device-identity`
attachment. Do not pass `--include-phash` for normal sends; the live server
accepted the USync participants wrapper without client `phash`, while the same
shape with client `phash` returned `479`.
The group participating probe currently returns zero groups for this account,
so real incoming group sender-key persistence needs a different account state or
fresh group traffic. The image probe proves media upload/download crypto and a
live outbound image message on the saved-auth socket.
The reconnect probe proves Baileys-style routing reuse by sending saved
`routing_info` as both the WebSocket `ED` query parameter and the Noise intro
header. Retry receipts are covered offline because they require a real
decrypt-failure retry event to observe live safely.
The pairing-code probe defaults to a separate `auth/pairing_code_creds.json`
output path. Omit `--code-only-timeout` and enter the printed 8-character code
on the phone to continue into companion finish and `pair-success`.

## Windows Native Build Notes

`signal-protocol` required native build tooling on this machine:

```powershell
.\rustup-init.exe -y --profile minimal --default-toolchain stable --default-host x86_64-pc-windows-msvc
.\vs_BuildTools.exe --wait --quiet --norestart --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended
cmd /c "call ""C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\Common7\Tools\VsDevCmd.bat"" -arch=x64 && set ""PATH=%USERPROFILE%\.cargo\bin;%PATH%"" && C:\Users\sagar\.conda\envs\baileys\python.exe -m pip install signal-protocol"
```
