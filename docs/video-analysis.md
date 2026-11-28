# Video Analysis and Evidence

FramePrime separates **video creation authority**, **final-render structure evidence**, and **semantic analysis**.

That separation is intentional: useful analysis should not become a new failure dependency for video generation.

**Current status, checked 2026-11-23: optional Gemini-based content analysis is OFF in production.** The semantic-analysis sections below describe its design, not an active analysis service. This optional analysis is separate from subtitle authoring and video generation, which have historical production delivery evidence and a separate first-creation-without-purchase confirmation on 2026-11-23. No live Gemini analysis call was executed for this status check.

## Layer 1 — Final-render structure evidence

FramePrime can describe observable structure in the delivered video, including:

- **3s Hook**
- **Opening Static**
- **First Visual Change**
- **Frame Change**
- **Visual Evidence**

The opening can be reviewed using the delivered video.

## Optional semantic analysis — currently unavailable

The optional Gemini-based content-analysis feature is currently off. Its design separates content interpretation from video creation so that optional analysis does not prevent delivery. It is not a current source of new semantic-analysis results.

If a future version enables and verifies the feature, it may support content understanding. It would not guarantee views, followers or engagement.

## Growth relationship

Growth combines:

1. available post-performance KPI evidence,
2. final-render structure evidence,
3. semantic/content analysis only when available; the Gemini path is currently OFF,
4. the user's own historical baseline.

The system keeps these evidence types distinct instead of collapsing them into a single unexplained “AI score.”

## Important distinction

It would be inaccurate to summarize FramePrime as:

> “Gemini decides whether the first three seconds are a good hook.”

A more accurate description is:

> FramePrime separates final-render opening/structure evidence from optional semantic analysis. The Gemini analysis path is currently OFF; its non-blocking design does not imply current execution.
