---
title: YoloFS — agent-native filesystems (local PDF)
date: 2026-12-02
status: current
canonical: false
last_verified: 2026-12-02
---

# Don't Let AI Agents YOLO Your Files: Information and Control in Agent-Native Filesystems

Shawn (Wanxiang) Zhong, Junxuan Liao, Jing Liu, Mai Zheng, Andrea C. Arpaci-Dusseau, Remzi H. Arpaci-Dusseau. University of Wisconsin–Madison / Microsoft Research / Iowa State University. SOSP 2026 draft / preprint naming: `yolofs-sosp26.pdf`.

## What it is

A systems paper on how coding agents misuse filesystem access (corruption, loss, leakage). From 290 public reports it names two gaps: weak information about filesystem effects, and weak user control. It proposes agent-native filesystems with three primitives: introspect effects, undo mutations, and gate accesses. **YoloFS** is their implementation: stage mutations, snapshot intermediate state, commit only with user control.

## Why it matters for this course

The minimum path requires an access boundary, verification, and provenance. This paper is a concrete research frame for sandboxing agent file writes (Docker, VM, exchange folders, approval gates). Useful next to Hermes Docker / VM notes and the shared-knowledge-base structure example.

## Links

- Original: https://research.cs.wisc.edu/wind/Publications/yolofs-sosp26.pdf
- Local copy: [yolofs-sosp26.pdf](yolofs-sosp26.pdf)

Source type: *institutional PDF*. Checked 2 Dec 2026.
