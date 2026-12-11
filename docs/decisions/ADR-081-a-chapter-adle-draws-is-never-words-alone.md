# ADR-081 — A chapter Adle draws is never words alone

Date: 2026-12-10. Status: Accepted. Supersedes ADR-065's fallback in words, and adds to
ADR-080.

## Context

ADR-080 made a lesson's slide always carry a drawing (`compile_slide`). The owner then saw a
made film whose chapter list said "Told in words", and said: "just never let anything be
'told in words' it always needs drawings".

That chapter was the fallback from ADR-065: when no version of a chapter a model wrote would
run, Adle wrote the chapter itself as its title and its points, words alone, and the list in
the app said "Told in words".

## Decision

1. **A chapter Adle writes is drawn.** `film.script.drawn_chapter` (was `plain_chapter`)
   puts a line across the stage under the title, with a dot on it for each of the chapter's
   points, then says each point as its dot is filled and its words come up beside it. Every
   stage has a drawing; the title's stage draws the line and its dots.
2. **A chapter's state says what it is.** `drawn` replaces `in_words` in the film's chapter
   state (`application/films.py`, `api/routes/films.py`, the generated contract). A film
   made before this is read with `in_words` as `drawn`, so nothing it holds is lost.
3. **The app says "Drawn by Adle"** of such a chapter (`renderer/src/lib/films.ts`), and the
   film's note says how many chapters Adle drew: "no version the AI wrote would run".
4. **The drawing comes from what the chapter already has**: its title and its points. Nothing
   is added that the course does not say; the line and its dots are the chapter's own steps,
   in order, and which one is being said.

## Consequences

- A chapter no model could write is still a chapter, not a slide of words.
- The stored state of a film made before 0.2.5 is mapped on reading; nothing is migrated.
- A lesson's part follows ADR-082: when its picture fails, Adle draws it from the part's
  own words, so a part is not left in words either.
