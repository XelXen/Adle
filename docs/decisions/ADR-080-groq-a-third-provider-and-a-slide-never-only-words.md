# ADR-080 — Groq is a third provider, and a slide is never only words

Date: 2026-12-10. Status: Accepted. Supersedes nothing; it adds to ADR-021, ADR-023,
ADR-039, ADR-068 and ADR-061.

## Context

The owner asked for Groq as a third model provider, its model `qwen/qwen3.8-27b` asked
before NVIDIA NIM's models: they judged it better than Nemotron 3 Ultra and much faster,
because Groq's engine answers at once, and its allowance is smaller. They also said that a
lesson's pictures may not be words alone: **a slide has a drawing.**

## Decision

1. **Groq is a third provider** (`generation/provider.py`, `GROQ`), at
   `https://api.groq.com/openai/v1`, with one model, `qwen/qwen3.8-27b` (shown as "Qwen 3.8
   27B"). Its reference lists `stream_options` and `response_format`, and no pictures.
2. **What it is asked first for** is what the learner waits on: `ask`, `curriculum`,
   `lesson` and `check`. NVIDIA NIM stays first for `film`, `read` and `storyboard`, and
   AIHubMix stays first for `scene` (its model is made for code). A provider that sees no
   pictures is never asked one, by choice or otherwise.
3. **NVIDIA NIM is right behind it.** The providers are offered in the order AIHubMix,
   Groq, NVIDIA NIM, and a plan asks the one meant for the request, then the others. The
   provider kept for the pictures comes after the writers, so a lesson goes to Groq, then
   NVIDIA NIM, then AIHubMix, whatever the order of the list.
4. **Its own allowance** (ADR-068), counted alone: 25 requests a minute, 1,000 a day,
   5,000,000 tokens a day, published by the provider; two requests in flight at once. When
   its day is used up, the request goes on to NVIDIA NIM under "Automatic", and nothing
   moves under one provider chosen.
5. **A slide has a drawing.** `compile_slide` refuses a stage whose elements are only
   words, formulas or a box (`_DRAWN`): a shape, a dot, a set, a grid, a table, a chart,
   an axes, a number line, a vessel, a molecule, a timeline, nodes, code, or an arrow,
   line, brace or outline is drawn on every slide. The rule is written once for the
   learner and for the writer (`lessons/axioms.py`, axiom `picture_carries`) and in the
   format the writer is shown (`generation/prompts.py`). A part whose script holds no
   drawing keeps its figure or its words, and the lesson is never rewritten for it.

## Consequences

- One more key to keep, and one more card in Settings → AI provider, with its own page
  for a key. A key goes only to Groq's address and never elsewhere.
- "Automatic" plans are one provider longer: a request may go Groq → NVIDIA NIM →
  AIHubMix. Who answered is still said, before, during and after.
- The prompt's examples for a language subject gained an arrow, so that the example the
  writer is shown obeys the rule it is taught.
- A model that writes only words on a stage has its slide left out, not drawn: it is a
  picture the learner never sees a false one of.
