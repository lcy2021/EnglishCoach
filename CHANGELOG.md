# Changelog

All notable changes to this project are documented in this file.

## [Unreleased]

### Fixed

- Coach chat no longer leaves an empty owl bubble; `done` replies and trailing SSE frames are applied, and the runtime optimistic placeholder is disabled
- Paragraph explain auto-reveals Chinese after generate (no extra「看讲解」click)
- Hover glossary no longer joins untagged content-word bigrams from ECDICT (e.g. "approach coding")

## [0.1.0] - 2026-11-22

### Added

- Article fetch and paragraph-based reading workspace
- Offline ECDICT hover glossary with multi-word phrase highlight
- Streaming paragraph / full-article explanations
- AI translation drills with word-level grading
- AI-led dialogue practice with tags and coaching
- Mistake book and Leitner-style vocabulary review
- Learning overview (daily goals, weekly stats, token usage)
- LangChain agent tools that control the same workspace as the UI
