---
layout: page
title: Context-Aware Violence Detection in Surveillance Video
description: A diagnostic study of when weapon and proximity cues really help.
importance: 3
category: research
permalink: /projects/violence-detection/
---

_August – November 2026 · Paper under review · Code and PDF available on request_

A cascade pipeline for urban surveillance video: person tracking (YOLOv8 + ByteTrack), weapon detection (YOLOv9s) and temporal violence
classification (TriPath3DNet), with a bounded score boost from weapon and proximity cues.

- **Result.** On 290 held-out UCF-Crime videos, recall rose from 0.714 to 0.893 with no extra false alarms.
- **The twist.** An audit showed that the gain was a threshold effect, not a contribution of the contextual cues.
- **Contribution.** Three audit checks for claims that fusing contextual cues improves a detector, and directions toward cues that are genuinely
  discriminative.

**Tools:** PyTorch, YOLOv8/YOLOv9, ByteTrack, Google Colab.
