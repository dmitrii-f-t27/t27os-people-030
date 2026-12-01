# Release QA rules

Before publishing a release, pushing or merging externally, or sending an external message, verify explicit owner approval for that action.

1. Check first: before a future fix, save a small failing reproducible check, exact source/binary hash and scope. Split lightweight work; run heavy builds/tests sequentially; retry only the affected checks. Never fabricate an earlier red execution.
2. Preserve working results: change only required `.t27` logic, keep prior binaries/evidence and foreign work, and verify directly affected native paths. Public source distribution is not canonical upstream permission.
3. READ activation: the bridge may consume ACTIVE before the chat driver. Both paths must share authenticated activation exactly once, reset retry without downgrading DELIVERED/READ, and propagate status into persistence. The observed missing reverse READ and targeted recovery probe are separate evidence; the original first-loss cause was not established.
4. Unseen READ: Connection/settings, detached/hidden/minimized views and closed in-call chat must not mark new text read. Synchronize actual eligibility before transport polling and activation/reattach. Candidate11 was identified by retrospective source review; candidate12 exercised real callbacks22/23 and native Back. Do not relabel source review as an old-app runtime red test.
5. State has one owner: QA must read authoritative bridge visibility, never reuse a UI video-associated slot. Candidate12 produced diagnostic34 during video; the explicit collision assertion failed before removal of duplicated state in13. Preserve that red log and verify closed/open in-call chat on the actual new binary.
6. Native selectors: candidate09 crashed on unsupported NSColor resolvedColorWithAppearance:. Check unfamiliar AppKit selectors against actual runtime/SDK before rebuild; use supported native separators and semantic colors.
7. Screenshot fidelity: inspect actual native narrow/wide layouts, long Russian labels, row/avatar separation, icon positioning and preserved Advanced actions. Use genuine route/state evidence. Capture calls only with explicitly labeled synthetic source2 and camera/microphone capture off; never publish real-camera images from private tests.
8. Ephemeral identities: use a fresh isolated QA home per RAM identity. Existing peer-only history filenames do not namespace a replaced local identity; reusing a QA home can collide message sequences. Preserve old homes; do not claim migration or at-rest encryption.
9. File insertion: exercise real NSOpenPanel; validate size before and after UTF-8 reading, preserve the draft on failure, insert without automatic send, and clear the test draft. This is text insertion, not binary file transport.
10. Delivery: pin final source/artifact hashes and clearly label prior-candidate screenshots. Check READ, real duplex counters, own preview, mute/camera controls and End on the changed binary. Keep upstream registry prerequisites and protected keys separate; do not self-merge or tag a GitHub Release.

11. Canonical traceability: inspect every commit against the real upstream base before push; each needs a truthful scoped issue reference. Initial registry PR14315 omitted commit-level references and was superseded by14316 using the exact reviewed tree in one normal `Refs #14151` commit, without force or history rewriting. A PR-body reference does not replace commit references.

# Native People video quality checks

- Record a reproducible failing check before changing a defective path. Label retrospective source comparisons honestly.
- Before publishing a release, pushing or merging externally, or sending an external message, verify explicit owner approval for that action.
- Keep final13 and all earlier approved artifacts intact. Do not self-merge or tag.
- Native telemetry must use a private holder, never controller numeric slots reserved for real controls. The rejected13i probe crashed on People entry because slot2900 held a contact button.
- Reopen People within the same process and start a real camera again: delegate classes must be reused while per-instance state is fresh. Baseline13i2 reproduced cameraState3 and zero outgoing frames after reopen.
- Validate every dynamically resolved codec callback, including decoder close; initialization failure must reclaim partial allocations and retain genuine JPEG fallback.
- Count actual native image assignments and inspect image-representation dimensions; transport serials and own-preview counts do not measure remote presentation FPS. Keep camera images out of evidence.
- Keep frame presentation separate from chrome refresh; clear stopped images once, and never repaint an obsolete startup JPEG over a newer decoded frame.
- Preserve synthetic-source and legacy-peer JPEG, receive-only privacy, camera off/on, End and queue-fenced final disposal.
- Probe pixel-buffer conversion without camera before capture. On Retina, NSImage initWithCGImage:size can make a 2560x1440 representation from1280x720; use an explicit NSBitmapImageRep and verify actual representation pixels. Candidate14 QA69 failed on both; bitmap path14b passed on both (M4 prior fixture, M1 fresh fixture).
- Do not make first own-preview paint depend on an already visible nonempty child image. Prime from active camera and visible parent; verify actual self image count.
- QA snapshots must not fsync on the native media thread. Keep at most one retained immutable snapshot job, ordered completion, latest next snapshot, and test action acknowledgements/End.
- Product UI labels, accessibility, statuses and errors are English; preserve user text and Unicode input tests. Record source-literal red before translation and check final AX and bundle.
- A mounted native People view pauses hidden dashboard/thumbnail feeds, updates host geometry only when changed, and owns native content cursors. Preserve shell events, actual sidebar changes, resize and Back; never early-continue the event loop. Record a source red and native profile before altering these gates.
- Preserve real in-window audio pressure, but prime ALL feedback counters when the report clock starts/advances without video. Audio-only underruns must not be billed to the first video report.
- Poll newest-frame mailboxes on each native tick; a second33ms resampling clock loses jittered30Hz frames. Preserve a non-reproducing initial fixture honestly before the executed phase-jitter red/green.
- Sparse1/30 frame loss must not reset healthy recovery forever. Test sustained loss/audio/lowfps downgrades and failed probes, keep bitrate bounded and recover one rung per dwell without a bitrate jump.
- Respect the existing active-call configuration guard. The attempted QA85 injector was refused by cs_set and was removed; do not claim a physical adverse-network pass. Retain pure adverse/recovery tests and exact live feedback replay as distinct evidence.
- Keep raw diagnostics private; publish only numeric whitelisted relative-time traces, no endpoints, cards, names, paths or camera images.
- For multiple chat messages, wait for exact direction/content/READ status in BOTH reports while the call is still active. A merely positive read counter does not prove every later message is already read; retain impatient-probe failures honestly.
- Stop must clear both bridge and core frame-source selectors. Test source2 -> Stop -> receive-only real H264; a stale core synthetic selector silently disables codec negotiation even when UI reports camera off.
