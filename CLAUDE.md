# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Single-file mobile web app (`index.html`, ~1300 lines) that reads Hacker News discussion comments aloud using the Web Speech API. No build step, no dependencies, no framework. Open `index.html` directly in a browser to run.

Primary target: iOS Safari. Also works in desktop browsers.

## Architecture

Everything lives in `index.html`: `<style>` (~330 lines), `<body>` (~60 lines), `<script>` (~930 lines).

The JS is organized as namespaced singleton objects, not classes:

- **HNApi** - Fetches items/users from HN Firebase API (`hacker-news.firebaseio.com/v0/`). Batches requests 10 at a time.
- **CommentTree** - Builds and holds the comment tree. Owns navigation state (`navState`). Lazy-loads children on demand. `autoAdvanceNext()` does depth-first traversal for continuous playback.
- **TTS** - SpeechSynthesis wrapper with iOS workarounds. Chunks text at ~200-char sentence boundaries. Pause is implemented as cancel + re-speak (iOS `pause()`/`resume()` are broken). Has stall detection (10s timer) and mute switch detection (onend fires <50ms after onstart).
- **CelebrityCache** - Async karma lookup with Map cache. Celebrity = karma >= 50,000.
- **Summarizer** - Direct browser fetch to Anthropic Messages API with `anthropic-dangerous-direct-browser-access` header. BYOK via localStorage.
- **UI** - DOM manipulation. `els` object caches all getElementById references. Two screens toggled via `.active` class.
- **App** - Orchestration. Binds events, coordinates TTS callbacks with navigation, handles play/pause state machine.

## iOS TTS Constraints

These workarounds are load-bearing and must not be simplified away:

1. **Priming**: `speechSynthesis.speak(new SpeechSynthesisUtterance(''))` must happen synchronously in a user click handler before any real speech works.
2. **Chunking**: Long utterances silently stall on iOS. Text is split at sentence boundaries, max ~200 chars per chunk.
3. **Pause = cancel + replay**: `synth.pause()`/`synth.resume()` do nothing on iOS Safari. Instead, `synth.cancel()` the current chunk and re-speak it on resume.
4. **Keep utterance reference**: The `currentUtterance` property prevents GC from collecting the utterance mid-speech.

## Data Flow

1. User pastes URL -> `HNApi.parseStoryId()` extracts item ID
2. Fetch story item, then batch-fetch all top-level comment IDs (`story.kids`)
3. `CommentTree.buildTree()` creates nodes, populates `nodeMap` (Map<id, node>) and `roots[]`
4. Children are lazy-loaded via `loadChildren()` when user navigates into replies
5. `prefetchAhead()` loads children of current + next sibling in background

## localStorage Keys

- `hn-api-key` - Anthropic API key for summarization
- `hn-voice` - Selected voice name
- `hn-rate` - Speech rate (0.7-1.5)

## Conventions

- No inline `onclick` with dynamic string content (XSS risk + quote escaping issues). Store data on objects and reference from handler.
- Dark mode only, OLED-friendly palette defined in CSS `:root` variables.
- All tap targets minimum 44px height for mobile.
- `env(safe-area-inset-*)` used for iPhone notch/home indicator.
