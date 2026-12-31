---
name: viralframe
description: "Frame by frame measuring, decoding. No fake replicas. Rebuild high-complexity viral video edits (strobe, morph, teleport, typography, beat-locked cuts) by measuring the reference frame by frame, matching source on a scored match board, and auditing the result with the same ruler before delivery. Use when replicating or editing from a reference video."
---

# viralframe — Measure Every Frame, Audit Every Frame

Frame by frame measuring, decoding. No fake replicas. Replicate or edit from a reference video by
measurement, not vibes: measure the reference frame by frame, cut against
those numbers, then re-measure the result and block delivery when the numbers
don't match.

## Prove each workflow step before you generate

- Work the steps in order and keep the artifact each step produces, such as the frame by frame breakdown, the shot type inventory, the segment match table and the effect, speed, color and sound analysis, since a step with no artifact did not happen however the plan reads.

- Stop before generation when any of those artifacts is missing or was skipped, and finish it first instead of generating and letting the user discover the skipped step in the result.

- Label every board and table so reference and source are unmistakable side by side, in the fixed match board format below.


## Measure the reference frame before you generate

- Collect measured full frame data before you generate, such as tilt direction and angle, camera height, face share at sampled times and background zones.

- Treat a view blocked by a login popup, a cropped frame or a player sidebar as unseen for the hidden part, and say which part you did not see instead of inferring it.

- Do not infer composition from a partially visible frame, and get an unobstructed full frame view before you build.

## Reconcile surveys before you build

- Get a second independent read of the reference before you build when you have only one delegated survey.

- Stop and adjudicate when two surveys disagree on a material fact such as duration, framing, clothing or pose, and do not build from either survey until a third independent read settles which one matches the reference.

- Name the conflict and the settling evidence in the answer when surveys disagreed, so the user can see why the rebuilt version differs from the first.

- Treat a user report of what the user sees as primary evidence when it contradicts a delegated survey, and recheck before you defend the earlier survey.

## Measure the reference file, not frame grabs

- Get the reference video file itself when timing, transitions or sound carry the effect, and measure cut points, segment lengths and their median, transition duration, beat positions and sound layers from the file.

- Use frame grabs for composition only, and label any rhythm, transition or sound claim drawn from grabs as an unverified estimate until the file is measured.

- Ask for the source file or a screen recording when the platform view will not give you the file, and say which measurements stay open without it.

## Inventory the shot types and visual language

- Separate the finished piece inside a tutorial, screen recording or reaction video from the tutorial background, interface and presenter around it, and replicate only the finished piece unless the brief says otherwise.

- Inventory the reference's distinctive shot types, compositions, effects and transitions with their timestamps and rough share of the piece, not only its cut points, segment lengths and rhythm.

- Map every inventoried shot type to a timestamp in your cut before delivery, and treat a missing signature shot type as an unfinished replica to fix or disclose, since matching cut rhythm without the reference's visual language is not a replica.

- Verify the constant and varying attributes separately in the generated shots, so identity, body and height hold while the attributes meant to change actually change, and check generated motion for unnatural looping or jitter before delivery.

## Measure transitions and content density, not just rhythm shell

- Quantify per segment how content changes: hard cut vs cross-dissolve vs morph/warp vs displacement, morph share of frames, pure-inversion share, distinct contents per second, and switch count. One audited case had a sample at 25.9 percent morph and 4.1 distinct contents per second against a first final at 0 percent morph and 2.2 per second, and matching the flicker shell with one clip flashing positive and negative was not a replica.

- Give every segment multiple distinct source windows rotating where the reference changes content, so one clip flashing for a whole segment reads as missing material.

- Score matches on color, scale and content type against measured sample values such as luma, saturation, subject share and content class, cap the segment score at 7 when any one mismatches, and show graded previews rather than raw source frames.

- Verify candidate windows by looking at actual frames, since metadata and timecode alone can point at the wrong window.

## Pass the feasibility gate before the first cut (G0)

- Quantify the reference per segment before selecting material: subject count, subject height share, mean frame difference, spike frame numbers, mean luma, dominant color share, on-screen text and the effect event chain, since every measurement taken after a user complaint fixes only that complaint.

- Build a feasibility matrix pairing every segment with a candidate whose post-crop height share is within about 10 percentage points of the reference and whose native-speed frame difference is within roughly 0.7 to 1.5x, remembering that cropping 9:16 material to full-width 16:9 multiplies height share by about 3.16, so close-up pools cannot cover wide reference shots no matter how large the pool is.

- Treat pool size as no evidence of coverage, since a large pool at the wrong scale covers fewer segments than a few type matched sources.

- Stop and report missing material with options, such as loosening the match standard, supplying new sources or approving generated fill, when a key segment has zero strict candidates or coverage is incomplete, instead of substituting banned, still or wrong scale material.

- Write two lists before cutting and check them every version: what carries over from the reference (scale, rhythm, grade, typography) and what must be replaced (subject identity, clothing, place, on-screen words), plus the banned-source list with zero exceptions, since copying the reference's word, outfit or the user's own footage are the same boundary error.

## Match material segment by segment before generating

- Build a segment match table before generating or cutting, pairing every reference segment with its source clip, shot type, scale, distance, style, effect and motion, and get that table audited or approved before the build when the brief requires review.

- Use a dynamic source for every segment where the reference moves, and treat a still image in a moving segment as a failed match unless the reference itself holds still there.

- Count distinct source clips in the match table, and treat the same two or three clips repeating across segments as missing material to source, not as coverage, unless the reference repeats them.

- Check the second half of the match table to the same standard as the first, since a strong opening with weak, low resolution or undersized subjects later is still an unfinished replica.

- Check that any speed change still lands on the music beat before keeping it.

## Approve a readable match board, then trial the hardest shot

- Use this fixed match-board format every time, no exceptions: one row per segment, left image labeled `SAMPLE` with segment number, reference time range and what the segment is, right image labeled `SOURCE` with source name, source timecode and what the candidate is, an arrow between them, and a caption line under the row stating the correspondence (what matches: scale, composition, style, texture, action) plus a numeric score. A candidate overview sheet, contact sheet or candidate-only grid never substitutes for the match board, because without the sample beside each candidate the user cannot tell which image is which or what maps to what. An overview may only accompany the board as a supplement.

- Show the segment match board enlarged and in parts the user can actually read (split into multiple large images rather than one tall small-text sheet), with reference and candidate side by side plus height-share, frame-difference and speed ratios, and get approval before rendering. A board the user cannot read approves nothing.

- Include a 1 to 2 second native speed preview per segment on the board, because stills cannot show speed ramping or motion intensity.

- When only one segment is being re-sourced, still deliver that segment in the same fixed format (sample left, candidates right, labeled and scored) instead of a candidate-only overview, and state which previously approved segments stay unchanged.

- Trial the hardest 3 to 4 shots first (layered teleport, kaleidoscope, reveal chain, multi-person dark segment, tail) as short proofs before the full render, replaying measured per-frame positions and scaling motion blur with measured speed, since velocity in the reference accelerates and uniform interpolation reads wrong.

- For matting, test green screen chromakey first, then a recurrent matting model, since per frame binary segmentation flickers, and never let a model choice compensate for a wrong source.

## Treat a reference SOP as a toolbox, not a ban list

- Keep every technique the references demonstrate in the toolbox when you turn them into an editing SOP, and record risks such as noise, flash fatigue or weak source material as conditions to check, not as a default off verdict.

- Decide which techniques to enable from the brief, the reference sample and the actual footage together, after you have seen the footage, and present the enable list with the shot selection for confirmation before the full edit.

- Settle a disputed technique with a short A and B sample on the user's own footage instead of arguing from the reference alone.

## Select shots as a multiple choice and pick the best subsegment

- Treat repeated similar shots across places or takes as alternatives to choose among, and keep only the strongest few per motif instead of using every instance.

- Scan each chosen source shot over its full length and cut the best subsegment by action peak, composition and light, not the head of the shot or the first usable seconds.

- Record the source in and out points for each segment so a weak segment can be reselected inside its own shot without re-editing the whole piece.

## Execute the stated change and nothing else

- Restate a screenshot anchored change before you render, naming the current shot, the target shot, and the slot or timestamp that stays unchanged, and label which screenshot is current and which is target when two are sent.

- Keep the change to its stated scope, so removing an effect keeps the same shot, reordering existing mask blocks only reorders those blocks, and replacing a shot fills the same slot at the same position unless the brief moves it.

- Treat a named source pool as a hard boundary and pick only inside it, and when the candidates inside it look weak, show a candidate table from that pool and pick the best inside it instead of substituting material from outside.

- Verify the affected segment against the restatement before a full render, checking its first frame and slot, and compare the delivered segment with the target screenshot before you send it.

## Structure the generation prompt

- Write generation prompts in sections instead of one prose paragraph, covering identity, setting, beats, camera, style, negatives and emphasis:

- Identity lock: state which attributes stay identical in every shot and which vary by shot, such as the same face, body and height with a different outfit per shot, and repeat that split in every segment prompt, not only the first.
- Setting / props: name the few load-bearing elements (mirror, cat, piano) rather than describing everything.
- Storyboard beats: list timed beats, each with its shot scale (close-up / medium shot / wide shot) and one action, and for beat-cut sources, say cuts land on the music beat. For montage or transition pieces, state the macro structure first as an arrow chain (e.g. Locked shot → reveal → close-up → fast switches → hero ending).
- Camera: name micro-moves precisely, such as slow push-in, slight lateral slide, micro arc around the face, breathing float, and ban what the source does not do (constant-speed push, sudden pull-back, slow motion when the source is real-time).
- Style: when the source is phone footage, specify the imperfection layer of sensor noise, motion blur on fast moves, slight exposure drift, compression feel, and ban cinematic polish, over-sharpening and perfect lighting, which read as fake against a phone-shot reference. For close-up portrait work, name motivated light events at specific beats (e.g. Two or three brief camera-flash pops) instead of generic "good lighting".
- Negative block: end every prompt with an explicit avoid list aimed at observed drift modes: face swap or drift, unplanned outfit or shoe color change within a shot, deformed fingers, extra limbs, flicker, lighting jumps, watermark, subtitles, readable text.
- Emphasis recap: in long prompts, restate the three to five non-negotiables at the end, since generators weight the tail.

## Generate and verify by measurement

- Verify a generated replica against the reference by pixel measurement before you deliver it, such as checking face share and head position in the frame, and rebuild when the measurement differs.

- Drive still frames from the measured curve when the generator overshoots a subtle motion after repeated tries, instead of retrying the same motion prompt.

- Say plainly what remains unverified when a measurement could not be checked, and name the check that would settle it.

## Inspect frames before you claim a check

- Inspect frames from every generated segment and every splice yourself before you deliver the replica, including when generation or assembly finished in the background or through a delegated agent.

- Compare person height share, face and expression, garment and shoe color, fabric behavior, lighting and action against the measured reference survey, not only face share and head position.

- Disclose each material difference you find before the user judges the result, and rebuild or label the version as a trial when a difference remains.

- Claim the replica was frame checked only when you personally inspected those frames, and never treat a delegated report or a duration check as your own frame inspection.

- State exactly what was checked and what remains unverified when you did not personally inspect the frames, or hold delivery until you can inspect them.

## Build the sound in layers and choose the music segment

- Analyze the music track structure and choose the segment whose rhythm fits the intended cutting, such as an energetic intro for fast switching, instead of dropping the edit onto an arbitrary middle section.

- Keep the chosen music continuous and adjust the shots to the track, and do not splice the track to fit a shot change unless the brief asks for a splice.

- Treat native sound, ambient beds and added effects as brief decisions rather than defaults, and settle each with a short sample on the actual footage before building it into the full cut.

- Keep added sound effects restrained and bound to cuts and actions, check at normal volume that none lands abrupt or crowded, and compare a sound redo against the previous version before delivery, since a redo that is not clearly audible is not a redo.

## Changing music means re-cutting the beats

- Swapping the audio track alone is not a BGM change. When the track changes, re-align flicker/white-flash/morph switch points to the new track's beats/onsets, and report peak-deviation RMS before/after.

- Measure the original first: if it has no BPM (ambient, irregular energy peaks), say so and list peak times. A regular-BPM track cannot hit irregular peaks, so choose by energy-contour correlation and onset density, not BPM alone. Verify beats per minute by measurement, since a reported tempo can be double the measured one.

- Search the whole discography including intros, bridges, breakdowns and slow tracks for the closest segment, rank candidates numerically, then render the best with beats re-cut.

## Keep dance native, move the music, design the tail

- Keep stage and dance footage at 1.00x with linear time mapping, halve decorative zooms, and shift the music entry point so cuts land on onsets instead of warping the footage to the track.

- Give the tail a large, sharp subject and an ending that echoes the opening effects into a flash to black logo, rather than a leftover segment or a flat color flash.

- Search the supplied sources for the official logo first and say when it is absent. When rebuilding it from a public vector shape, label it as a reconstruction, not the official asset.

- Spell-check every on-screen word against the subject, not the reference, and match the reference typography (size, width share, transparency, outline) with the new word.

## Verify each planned technique is visible or audible

- Map each enabled technique to its timestamp in the cut, then watch and listen to the full edit yourself at normal speed before delivery and confirm each one actually reads, since a technique in the plan or in frame stepping can still be invisible in playback.

- Bind effects and transitions to motion or to the beat, and check the slideshow failure mode where mostly static or slow footage is chopped short with an effect pasted on every cut.

- Match the proportion of long held shots to fast burst sections to the measured reference instead of applying the headline style word to the whole piece.

## Regress the whole film every version

- Re-measure all frames after every change against both the reference and the previous version, with per segment luma, frame difference and dominant color share as curves, spike positions within about 2 frames of the reference, and zero unlisted spikes, because local fixes repeatedly degrade other segments.

- Set numeric acceptance lines before the fix round, such as segment luma inside the reference band, the darkest segment staying darkest, an accent color appearing only in its reference segment, and zero single-frame defects (green-screen leak frames, internal source cuts, cropped heads or legs-only frames) from a per-frame scan, not sampled frames.

- Check loudness across versions of the same piece and keep them within about 1 dB of each other.

- Treat aggregate review scores as trend only. A single failed key segment or any P0 defect blocks delivery regardless of the mean.

## Make review and delivery gates actually block

- Bind delivery to review results: name each reviewer, confirm each actually ran on the current version with a non-empty record, disclose scores and absences, and do not deliver a version known to fail as if done.

- Prefer scripted checks over written rules for anything measurable (banned-source paths, duplicate source windows, reference-only words via OCR, frame counts), because the violated rules were already written down.

- Render with a single writer to a temporary file, verify frame count and full decode with `ffprobe`, then atomically replace, since two processes writing one output can silently truncate it.

- Record first-pass segment pass rate, board approval rate and user-found P0 count per project, so gate thresholds stay measured suggestions instead of hardening from one project.

## Report progress during a long build

- Send a short progress note at each stage change and during any long render, generation or delegated scoring round, naming what is done and what comes next, without waiting for the user to ask.

- Keep sending those notes while a long stage runs unchanged, with its progress or remaining step when known, and name a stalled or failed stage plainly with the route you are taking instead.

- Deliver the render in the same turn it finishes, after probing that the file plays and that its resolution and duration match the request, and never send a half rendered file or a silently downgraded resolution as the requested version.

## Output the final, archive the process, back it up

- Deliver the final film first at source resolution and high bitrate, reporting resolution, bitrate and file size with it, then archive and back up, and never make the user ask whether a high definition final exists.

- When the user asks to output the final, do not re-edit approved visuals: stream-copy the video track, normalize loudness to about -14 LUFS with true peak at or below -1 dBTP, measured before and after, with AAC at 192k or above and faststart, a cover frame with its frame number, and verify frame count plus full decode before delivery. Never overwrite the approved version file.

- After finals ship, archive each project to the project archive the user named with: the reference (link, specs, key frames), frame-by-frame measurements, segment match and effects boards, every lock-in setting image, every iteration sample, and per version its problems, the feedback, and what changed next, ending with the final film, cover, loudness numbers and residual defects. Keep it concise and table-first. The archive exists so a tutorial can be generated later.

- Have independent reviewers retrospectively review the archive draft when the brief asks for it, each checking for missing versions/images and for redundancy, with absences disclosed. Fix every factual error they find before calling the archive done. Keep iteration samples on disk. Never delete them to tidy up.

- Back up all related files to the backup folder the user named, in one project folder (videos, boards, reports, archive files), read back file count and total bytes against the local inventory, and report uploaded/skipped/failed counts with the folder link. Local files stay.

- Label copyright honestly in every archive and final: sample only when it uses third-party footage or music, publish via platform music library or license, and mark reconstructed logos as reconstructions.


## Alternatives for better results

- Ask the user for the original reference file or a clear full frame recording when the only available view is blocked or cropped.

- Present the measured values for the user to confirm before generation when the replica must match the reference closely.

- Edit on a low resolution proxy of the user's footage first and conform the approved cut to the full resolution version, so iteration stays fast without changing the approved timing.
