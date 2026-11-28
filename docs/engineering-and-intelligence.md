# Engineering and Intelligence Ecosystem

## Production processing update — 2026-11-28

The configured completed-output/revision storage limit is 5 GB per file, distinct from the 400 MB input limit. Actual deliveries near 5 GB and at the full 270-minute limit are not yet verified.

On 2026-11-28, operator-run production checks delivered Selected Language Captions (Japanese) and English + Japanese Dual Captions on the same 59:51, 720p input, 883 captions and 28 Credits settled for each.

On the same 59:51 source, Selected Language Captions (Japanese) active processing time, excluding queue/waiting, decreased from 36:18 to 19:13 (about 47%). Receipt-to-delivery was 22:07 for the later selected-language run and 23:10 for the English + Japanese Dual run. These are individual cases.

On the same 59:51 English + Japanese Dual Captions work, operator-run revision checks took about 15:47 for full rendering, 3:46 for one qualifying small caption revision and 1:50 for another (about 88% shorter than the full render). These are individual output-reservation-to-delivery measurements with different edits and positions, not a universal speed guarantee. Other revisions may require full rendering.

The current supported revision workflow keeps the source video and the latest completed output; the previous completed version is retired only after the replacement is successfully delivered. Download an earlier completed version before replacing it if needed. Older coexistence examples describe the behavior at the time.

Context-aware shared terminology normalization, per-video reserved-Credit display during creation, media access renewal during long editing, and dark-mode/price-card/legal-page readability improvements are deployed. Dictionary editing is administrative; the latest dictionary and in-progress Credit display still need a new-generation end-to-end check, and timed media renewal still needs a live elapsed-time check.

These are operator-run production checks, not independent reviews, customer outcomes or aggregate success rates.

## v0.0.4 — Long-form video support and generation acceleration (2026-11-26)

Initial release history (36-minute input guidance at release); the updated acceptance and delivery evidence below reflects the current OS as of 2026-11-28.

- Standard-layout MP4 file inputs are accepted up to 270 minutes and 400 MB (over 36 minutes is an extended-length pilot) for Original Voice, Selected Language Captions and Dual Captions, subject to source and processing requirements. Free translation preview and embedded-caption avoidance remain limited to 2 minutes. Production delivery and 16-Credit settlement were verified for Original Voice and Selected Language Captions (Japanese) on the same 33:24 input. On 2026-11-28, operator-run production checks delivered Selected Language Captions (Japanese) and English + Japanese Dual Captions on the same 59:51, 720p input, 883 captions and 28 Credits settled for each.
- Improved video generation reliability and processing speed.
- In an operator-run production comparison on the same 33:24 Original Voice source with CTA off, end-to-end generation time decreased from about 18:00 to 13:52 (about 23%). The runs produced different cue counts; this is a case-specific measurement, not a guarantee for every input or mode.


## Engineering and quality

FramePrime uses video production and quality checks to improve subtitle presentation, rendering stability and supported revisions. The public product features and scoped verification results describe the available service; they do not disclose the internal development workflow.

## HyperFrames and video rendering

HyperFrames participates in designated FramePrime video-rendering paths; it is not a mandatory dependency for every workflow. The v0.0.3 improvements focused on subtitle visibility, rendering stability and support for different frame rates.

An individual production check on a previously failing source showed approximately 86% lower visual comparison error. Image-CTA delivery, subtitle revision and zero additional revision Credits were confirmed. Generation conditions differed; this is not a service-wide success or speed measure.

## Public verification

See [track record and verification](track-record.md) for dated, scoped results and limitations. The service is evaluated by its current capabilities and delivered results, not by the development tools used to build it.
