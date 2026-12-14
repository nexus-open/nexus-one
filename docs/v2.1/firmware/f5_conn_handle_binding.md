# F5+F7 conn-handle binding — interleaving fix (2026-12-14 morning build)

Item 1 (F5 hardware validation), stalest register item (untouched since
2026-11-27). Anatomy figure checked first: COMPLETE on disk, unchanged
since 2026-10-20. Both item-1 bench specs already existed; this shift
audited the compensating control itself for a code-level bypass the
bench specs do not exercise.

## Finding [PROVEN IN SIM — model reproduction, pre-fix]

The host security flags (`hostConnected/hostBonded/hostEncrypted`) were
global, not bound to a connection. Two interleavings broke the F5/F7
invariants in the 1:1 Python model mirroring the sketch:

1. Bonded host A connected; second peer B rejected under F7; B's
   `onDisconnect` (peer identity ignored) cleared A's flags. Firmware
   then believed no host was connected while A still was: a third peer
   was accepted into the F7 slot, A's notifications starved
   (`notifySafe` gate shut), and the heartbeat watchdog would power
   the bay down.
2. Unbonded session A; a foreign `onAuthenticationComplete` set
   bonded+encrypted globally, so the `notifySafe` gate passed for a
   session that never bonded. (Whether the stack delivers that callback
   for a rejected peer is NOT-VERIFIED on hardware; the code had no
   defence if it does.)

Command writes were never exposed: `CmdCallbacks::onWrite` checks the
per-connection `info.isBonded()/isEncrypted()`, not the globals.

## Fix [DESIGNED + logic-tested + compiled; NOT-VERIFIED on hardware]

- `hostConnHandle` recorded in `onConnect`; `onAuthenticationComplete`
  and `onDisconnect` ignore any peer whose handle is not the host's.
- `notifySafe()` now calls `ch->notify(hostConnHandle)` — targeted,
  not broadcast — so telemetry goes only to the bonded host connection
  even if another peer somehow held a CCCD subscription.
  (NimBLE-Arduino 2.5.1 `NimBLECharacteristic::notify(uint16_t)` and
  `NimBLEConnInfo::getConnHandle()`, read in the installed headers.)

## Evidence

- Logic suite 62/62 (new group (i), 6 interleaving cases; was 56/56),
  stdout sha256 05d075e8…; baseline 12/12 unchanged.
- Compiles clean, ESP32-S3, esp32 core 3.3.12, NimBLE-Arduino 2.5.1:
  582,933 B flash (+56 B), 34,404 B RAM
  (`verification/compile_v2_1_conn_handle.txt`).
- Dependent gates refreshed, all PASS: F5 spec 24/24 gates
  (new G0s handle-binding gate; stdout 8061d7cc…), F4 spec 39/39
  (7f29f09f…), merge-readiness audit ALL GATES PASS (29375405…;
  payload now 209 → 530 lines, +367/−46).

## What this does not close

Item 1 stays OPEN. The CCCD subscribe behaviour still must be observed
on hardware (F5 bench spec, C1+C3+C4+C5+C6) and F4 on the rev-2 board.
The bench campaign should add the interleaving as a phase: bonded host
connected, second peer connects and disconnects, host notifications and
F7 slot must be unaffected. No frozen figure changed.
