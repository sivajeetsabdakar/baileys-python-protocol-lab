# Python Baileys Parity Checklist

This tracks the remaining proof work to move from capability spike to a usable
Baileys-equivalent Python library.

## Proven

- [x] Generate Python WAProto classes from Baileys `WAProto.proto`.
- [x] Encode/decode tokenized WhatsApp binary nodes.
- [x] Cover binary node caveats: nibble/hex packing, AD-JID, FB-JID,
  interop-JID, and zlib-compressed incoming frames.
- [x] Match Baileys crypto primitives: HKDF, MD5, media keys, app-state keys,
  pairing-code PBKDF2, AES-GCM/CTR/CBC, HMAC.
- [x] Match Signal Curve25519/XEdDSA primitives against Node `libsignal`.
- [x] Prove full Signal one-to-one prekey session round-trip.
- [x] Prove Signal group sender-key round-trip.
- [x] Open WhatsApp WebSocket from Python.
- [x] Complete live Noise server hello and certificate verification.
- [x] Send registration `clientFinish` and decode encrypted `pair-device`.
- [x] Generate Baileys-compatible QR ref payload.
- [x] Scan QR, handle `pair-success`, send `pair-device-sign`, and persist auth.
- [x] Reconnect with saved auth until WhatsApp returns `success`.
- [x] Keep saved-auth socket alive for 90 seconds after `success`.
- [x] Upload a proof batch of prekeys after server `encrypt/count`.
- [x] Decrypt one real captured WhatsApp `pkmsg` into a WAProto message.
- [x] Rehydrate Signal state from JSON auth, export a new session after
  `pkmsg`, and decrypt a later normal `msg` from the persisted session.
- [x] Build Baileys-shaped prekey digest, upload, and signed-prekey rotation
  nodes with local next/first-unuploaded ID bookkeeping.
- [x] Exercise live saved-auth prekey digest server response.
- [x] Classify common post-login nodes from a live saved-auth socket:
  `success`, `edge_routing`, `dirty`, `offline_preview`, `offline`,
  `notification`, `receipt`, `message`, `iq result`, and server ping.
- [x] Receive and decrypt live one-to-one chat text messages into WAProto
  `conversation` and `extendedTextMessage` fields.
- [x] Send one live one-to-one text message to the same sender and receive a
  no-error server `ack` for the outbound message id.

## Next Milestones

- [x] Keep saved-auth socket alive after `success`. Current script:
  `scripts/persistent_login_probe.py`.
- [x] Respond to server pings and send client keepalive pings. Current script:
  `scripts/persistent_login_probe.py`.
- [x] Send post-login active/passive state and unified session node. Current
  script: `scripts/persistent_login_probe.py`.
- [x] Implement prekey generation/upload/count handling.
- [x] Implement prekey digest/rotation node construction and local credential
  updates.
- [x] Exercise live prekey digest server response.
- [x] Exercise live signed-prekey rotation server response.
- [x] Handle initial offline preview without crashing.
- [x] Decode enough post-login nodes to classify required handlers. Current
  classifier: `socket_nodes.py`.
- [x] Send one text message to a known JID. Current proof:
  `scripts/send_text_probe.py --to 51213374591183@lid`.
- [x] Send one text message with Baileys-style USync device fanout. Current
  proof: `scripts/send_text_probe.py --to 51213374591183@lid --usync-fanout`.
  The accepted live send used USync devices, encrypt session assertion,
  participants wrapping, DSM copies to own devices, and `device-identity` for
  `pkmsg` recipients. Important caveat found: adding client-side `phash` to the
  outbound message attrs caused `ack error=479`; omitting it matched the
  accepted path.
- [x] Receive and decrypt one live text chat message. Current proof:
  `captures/live_text_attempt.jsonl` replayed through `decrypt_capture_probe.py`
  with `--all --require-text`.
- [x] Persist Signal sessions/prekeys in a reusable auth store.
- [ ] Persist group sender keys against real incoming group traffic.
  Current code path is implemented and offline-tested for sender-key
  distribution persistence plus `skmsg` decrypt. Live proof is blocked because
  `scripts/group_participating_probe.py` returned zero participating groups for
  this account.
- [x] Send and download one media message. Current proof:
  `scripts/send_image_probe.py --to 51213374591183@lid`. The probe fetched
  `media_conn`, encrypted/uploaded a PNG, downloaded/decrypted the uploaded
  encrypted blob back to the original bytes, sent an `imageMessage`, and
  received a no-error server `ack`.
- [x] Implement reconnection, routing info, and retry behavior. Current proof:
  `scripts/reconnect_probe.py --cycles 2 --settle-seconds 12` reconnected
  twice using saved `routing_info` in both the WebSocket `ED` query param and
  Noise intro header, returning `RECONNECT_PROBE_OK cycles=2 routed_cycles=2`.
  Retry receipt node construction, key-bundle extraction, and libsignal session
  injection are covered by offline tests.
- [x] Implement pairing-code flow separately from QR flow. Current proof:
  `scripts/pairing_code_probe.py --code-only-timeout 8` sent the separate
  `link_code_companion_reg` companion-hello request, WhatsApp returned a
  `link_code_pairing_ref`, and the probe exited with
  `PAIRING_CODE_REQUEST_ONLY_OK`. The companion-finish key bundle generation is
  implemented and offline-tested; full live `pair-success` requires entering
  the displayed code on the phone during the probe.
- [x] Package into a Python library API with tests and examples. Current proof:
  editable install succeeds with `python -m pip install -e .`, the package
  exposes `WhatsAppWebClient` plus protocol builders from `baileys_python_test`,
  `examples/pairing_code_request.py` runs, the public API tests pass, and a
  saved-auth login through `WhatsAppWebClient` returned
  `CLIENT_API_LOGIN_SUCCESS`.

## Current Focus

1. Convert the spike package into a production library layout if we decide to
   continue: stronger API boundaries, docs, CI, versioning, and long-running
   socket/message orchestration.
