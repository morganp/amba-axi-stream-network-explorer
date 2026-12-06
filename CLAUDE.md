# AXI-Stream Network Explorer — project rules

## Source of truth

`ProtocolExplorer.dc.html` is the only editable source. Never edit
`public/ProtocolExplorer.html` — it is a compiled bundle.

## Rebuild the distribution bundle after every change

Whenever `ProtocolExplorer.dc.html` (or anything it loads — `support.js`,
`ds-base.js`, the `_ds/` design-kit tree) changes in a way the reader would see,
rebuild the standalone file in the same turn:

    super_inline_html:
      input_path:  ProtocolExplorer.dc.html
      output_path: public/ProtocolExplorer.html

This inlines support.js, ds-base.js, the `_ds/` tree and React into one
self-contained ~2MB HTML file that opens with no external files.

If `super_inline_html` is unavailable, rebuild by hand from the previous bundle:
keep its loader, asset manifest and thumbnail, replace the
`__bundler/template` JSON string with the new source (script `src` values swapped
for the manifest uuids of `support.js` and `ds-base.js`, and `viewBox`, `refX`,
`refY`, `markerWidth`, `markerHeight` rewritten to `sc-camel-view-box`,
`sc-camel-ref-x`, `sc-camel-ref-y`, `sc-camel-marker-width`,
`sc-camel-marker-height`; `</` encoded as `</`). Then open it in a headless
browser and click through L1–L5, Reference and Roadmap to check for console errors.

Keep the filename `public/ProtocolExplorer.html`. Do not rename it to
`index.html`, and do not rename the source away from `ProtocolExplorer.dc.html`.
Only the bundle is committed; the source, `CLAUDE.md`, `support.js`, `ds-base.js`
and `_ds/` are git-ignored on `main`.

The source sets `<title>AXI-Stream Network Explorer</title>` in both the document
head and `<helmet>` — the head title is what the bundle splash shows, the helmet
title what the unpacked page shows. Keep both, or the bundle reverts to "Bundled
Page".

Skip the rebuild only for changes that cannot affect the rendered page (this
file, notes, comments). If in doubt, rebuild.

The bundle needs its thumbnail (the unpack splash and no-JS fallback). Keep it.

## Design system

The AMBA Design Kit is bound at
`_ds/amba-design-kit-f511ca41-9d43-4550-b29b-1bbebecfd890/`. Its adherence core
governs every diagram: one block drawn once, one SVG per sub-circuit, every wire
terminating on a pad or an arrowhead, clocks as real square waves, handshakes with
two arrowheads and single wires with one, and each level adding exactly one idea.

## Colour assignment is permanent

Interface hues (AXI 235, ACE 195, LPI 155, APB 70, Issue L 165, P-Channel 300,
AXI-Stream 255) and channel hues (AW 35, W 90, B 155, AR 235, R 305, AC 195,
CR 330, CD 275) are assigned, not chosen. AXI-Stream uses 255 for its accent and
for the single T-channel. This page's ID tag tints are 122 (ID0) and 357 (ID1),
checked clear of both lists. Re-check both lists before picking any new hue.

## Protocol accuracy

- Naming is Transmitter and Receiver (IHI 0051 issue B), not master and slave.
- A transfer happens on the clock edge where TVALID and TREADY are both high.
  TVALID must not wait for TREADY and must not be withdrawn once asserted.
- TREADY low is the only backpressure. There is no response, no error code and
  no retry.
- TLAST ends a packet. TKEEP/TSTRB mark data, position and null bytes; byte 0 is
  in TDATA[7:0]. With no TKEEP, every byte counts.
- TID names the stream and TDEST the route. The explorer's switch holds a grant until TLAST, but the specification does not require arbitration only at TLAST boundaries: say "this switch", never a general rule.
- Wire colour always means channel, never ID. IDs are badges, ledger rows and
  block state only.

## Claude Code fallback

If `super_inline_html` is unavailable and you are in Claude Code, rebuild with `tools/bundle.py from-dc` (see usage in that file). It is checked against the artifact bundle: the output differs only by the splash thumbnail. The blog copies `public/ProtocolExplorer.html` and renames it to `AXI-Stream-Network-Explorer.html`.
