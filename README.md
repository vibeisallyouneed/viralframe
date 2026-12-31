# viralframe

**Frame by frame measuring, decoding. No fake replicas.**

**Measurement sets the floor. Source sets the ceiling.**

viralframe is a workflow skill for AI agents (built with Muse) that
reconstructs high-complexity viral edits by measurement — then audits the
result with the same ruler, frame by frame, before it is allowed to ship.

It exists to move the scarce resource back to where it belongs: not hours
spent reverse-engineering transitions, but the creator's taste in choosing
source material and the concept that material is meant to express.

## Not another talking-head pipeline

Most "video editing" skills automate the talking-head format: captions,
jump cuts, silence removal, b-roll inserts. Useful — but that is not where
viral editing gets hard.

viralframe is built for the other kind of video, where **the editing itself
is the effect**: strobe structures, morph transitions, teleport cuts,
typography systems, speed curves, beat-locked flashes. In these edits,
"looks similar" is easy and usually wrong. The complexity lives between
frames — in transition types, content density, luma curves, and switch
counts that the eye feels but cannot reliably count.

So viralframe counts them.

## The idea: automate technique, elevate source

Effects can be measured, reproduced, and audited. Taste cannot be automated
away.

Once the technique is handled, **source becomes the decisive factor**. The
same faithful edit built on weak footage is still weak; built on the right
footage, it becomes a different video entirely. Garbage in, garbage out.
No amount of transition engineering rescues material that should never
have been chosen.

That is the division of labor viralframe is designed around:

- **The agent handles technique** — measuring the reference, reconstructing
  its effect structure, re-cutting against the numbers, and blocking
  delivery when the audit fails.
- **The creator handles judgment** — what to shoot or select, what belongs
  in the frame, what the piece is actually saying.

For independent creators, this changes where the time goes. Instead of
spending days in an effects timeline trying to imitate a reference by eye,
you spend that time producing better source material and sharpening the
concept. The skill makes the edit faithful; your source makes it worth
watching.

## The difference: audit, not imitation

Most "replicate this viral edit" workflows copy the vibe: similar footage,
similar rhythm, close at a glance. viralframe does the opposite.

- **Measured, not eyeballed** — cut points, segment lengths, transition
  types (hard cut / dissolve / morph), morph share, content density
  (distinct contents per second), luma/saturation curves, speed curves, and
  beat positions are counted from the reference file, every frame.
- **Audited, not vibes-checked** — the finished cut is re-measured with the
  same ruler as the reference. Morph share, content density, and switch
  count are compared number to number. A single P0 defect blocks delivery,
  regardless of average score.
- **No fake replicas** — copying the shell (flicker rhythm, color grade)
  while missing the inside (morph transitions, content density) is exactly
  the failure this skill exists to catch.

One real audit makes the point: the reference measured **25.9% morph frames
and 4.1 contents/sec**; the first final measured **0% morph and 2.2/sec**.
It looked right. It measured fake. It didn't ship.

![Frame-by-frame audit chart](assets/audit-chart.svg)

*One real audit, 2,610 frames measured on both sides. The first final copied
the flicker shell and missed the morphing inside — rejected by numbers, not
by taste. v6 was re-cut until the same ruler passed it.*

![Frame-diff and luma curves, reference vs first final](assets/frame-diff-curve.svg)

*Per-frame difference (MAD) and luma, reference (top) vs first final
(bottom), segment bounds A–H. The reference evolves inside its bright
phases; the first final only jumps at phase boundaries.*

## The match board (frame-by-frame breakdown grid)

The match board is where taste stops being a feeling and becomes a decision
you can inspect.

Before any cutting, every segment gets one row: **SAMPLE** (reference frame
+ time range) on the left, **SOURCE** (candidate material, color-graded
preview) on the right, scored strictly on color / scale / content type. Any
mismatch caps the score. Weak source is exposed here — before rendering,
not after days of effects work have been spent dressing it up.

The board is locked in and approved before a single frame is rendered.
No board, no render.

![Match board grid, segments A–H](assets/match-board-grid.svg)

*Real match board from the audit case above (8 segments, A–H; annotation
column cropped for privacy, one face cell blurred). Scores were strict:
most rows landed 4.5–6.0/10, which is exactly why the first final failed
the audit and had to be re-cut with rotating source windows per segment.*

## Proof: reference vs replica, same frames

Talking about complex effects is cheap. Here is what the audit actually
compares — the reference (top) and the replica (bottom) at **identical
frame numbers**, with completely different source material. The content is
new; the effect structure is measured, reproduced, and checked.

![Strobe and morph, reference vs replica at the same frames](assets/effect-strobe-morph.svg)

*Strobe + morph: dark code phase, bright morph phase, dark again — the
phase flips land on the same frames in both. Reference:
[mattiacupelli_](https://www.instagram.com/reel/DfHtML4IP_9/) (IG).
Learning replica, not a repost.*

![Teleport and motion-blur exit, reference vs replica at the same frames](assets/effect-teleport.svg)

*Teleport + motion-blur exit: the subject glitches out in place and the
frame empties on schedule. Reference:
[francesco.mucciardi](https://www.instagram.com/reel/Df5sQxGtczg/) (IG).
Learning replica, not a repost.*

![Typography system, reference vs replica at the same frames](assets/effect-typography.svg)

*Typography system: screen-filling letters sweep past, then collapse to
micro-text at the same frame. Reference:
[esdeekid / KTU STUDIOS](https://www.instagram.com/reel/De-PKtQRq-q/)
(IG). Learning replica, not a repost.*

## Covers from the same workflow

![Cover comparison, four replicas](assets/covers.svg)

*Four finished replicas shipped with one cover system (hero frame + title
band + thumbnail strip; cropped here to the title band and strip).*

## Reference originals

No sample video files are included in this repo — originals belong to their
creators. The cases above were measured from:

- [DfHtML4IP_9](https://www.instagram.com/reel/DfHtML4IP_9/) — mattiacupelli_ (IG), the 43.5s strobe/morph audit case
- [Df5sQxGtczg](https://www.instagram.com/reel/Df5sQxGtczg/) — francesco.mucciardi (IG), 13-segment teleport edit
- [De-PKtQRq-q](https://www.instagram.com/reel/De-PKtQRq-q/) — esdeekid / KTU STUDIOS (IG), graphic/typography edit

## What it does

1. **Measure the reference file frame by frame** — cut points, transition
   types, morph share, content density, luma/saturation curves, beat
   positions, per-segment speed curves, and effect event chains.
2. **Feasibility gate (G0)** — every segment is paired with candidate
   material scored on color / scale / content type; any mismatch caps the
   score at 7. Zero candidates on a key segment means stop and report the
   gap — never fake it with weak source.
3. **Match board lock-in** — one row per segment, SAMPLE left / SOURCE
   right, labeled and scored, approved before cutting. This is the moment
   source judgment is made explicit. No board, no render.
4. **Cut with discipline** — dance/stage footage stays at native speed and
   the music moves to the cuts; changing BGM means re-cutting every beat
   point and reporting peak deviation before/after.
5. **Regress the whole film** — every version is re-measured across all
   frames and audited against the reference numbers. A version that only
   copies the shell does not pass.
6. **Ship + archive** — high-bitrate final at source resolution, -14 LUFS,
   cover frame, full-decode verification, and a process archive that keeps
   the measurement, match board, iterations, and audit trail together.

## Install

```bash
npx skills add vibeisallyouneed/viralframe
```

Or copy `SKILL.md` into your agent's skills directory, or point your agent at
it before a replica task.

## Built with

[Muse](https://muse.ai) (agent), [FFmpeg](https://ffmpeg.org/) and
Python for frame measurement and rendering, [yt-dlp](https://github.com/yt-dlp/yt-dlp)
for source retrieval. No other skill's text is reused; the workflow was
distilled from the case studies above.

## License

Replica footage in the screenshots above is from aespa's official MVs, stages,
and member/official social posts, used here only as a learning case study.
All rights belong to SM Entertainment and the respective creators; no footage
is redistributed in this repo.

MIT. Reference footage/music belong to their creators — credit them, label
learning replicas, and publish via platform music libraries where required.
