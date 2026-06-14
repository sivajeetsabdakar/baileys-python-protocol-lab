# Outbound Send Notes

## Proven

- Direct one-to-one `message` stanzas with a top-level `enc` child work for the
  live LID chat `51213374591183@lid`.
- The server returned a no-error `ack` for direct outbound id
  `3EB072A859DEAF798E00EB`.
- Baileys-style one-to-one participants fanout also works when prepared through
  USync device discovery and encrypt session assertion.
- The accepted USync fanout send used:
  - own DSM recipients `109535255654537@lid` and `109535255654537:2@lid`
  - contact recipients `51213374591183@lid`, `51213374591183:83@lid`,
    `51213374591183:85@lid`, and `51213374591183:87@lid`
  - `device-identity` because several recipients were encrypted as `pkmsg`
- The server returned a no-error `ack` for USync fanout outbound id
  `3EB0FD8B1E3928A13B3264`.

## Rejected Variants

- Participants wrapper with only the recipient device:
  `ack error=479`.
- Participants wrapper with recipient device plus a DSM copy for our own PN
  device:
  `ack error=479`.
- USync-prepared participants wrapper with client-side `phash` on the outbound
  message attrs:
  `ack error=479`.

Baileys labels `479` as `SmaxInvalid`, likely stale session or malformed
addressing. In this spike, the final issue was not Python or Signal crypto; it
was that client `phash` should not be attached to the outbound message attrs for
this path.

## Current Rule

Use direct `enc` for the simple proven live LID one-to-one send path. Use
`--usync-fanout` for Baileys-style participants wrapping. Keep
`--include-phash` as an explicit diagnostic only.

## Next Send Frontiers

- Persist sender keys from real incoming group traffic.
- Observe a real inbound retry receipt or intentionally trigger a controlled
  decrypt-failure retry event.
