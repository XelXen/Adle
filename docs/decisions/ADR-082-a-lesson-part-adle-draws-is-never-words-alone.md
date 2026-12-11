# ADR-082 — A lesson part Adle draws is never words alone

Date: 2026-12-11. Status: Accepted. Extends ADR-081 from a film's chapter to a lesson's part,
and stands beside ADR-080 and ADR-047.

## Context

ADR-080 made a lesson's slide always carry a drawing. ADR-081 made a film chapter that no
model could write a drawing by Adle. The owner then said of a lesson: "a picture should
always be drawn if previous attempt fails".

That picture was the fallback from ADR-038 and ADR-047: when a picture a model wrote could
not be drawn, or its trial failed twice, the part was turned into an explanation and the
lesson said it was "explained in words".

## Decision

1. **A part that teaches with a picture keeps one.** `generation.slides.own_slide` draws a
   part from the part's own words: its title, and its narration beats as a timeline of up to
   four steps. Fewer than two beats make a circle with the first beat as its name. A part
   with no title and no beat has nothing to draw, and is the only case still said in words.
2. **It is used wherever the model's picture is lost.** In `generation.drafts` when a part
   has no scene, has used the lesson's two scenes, or its figure cannot be drawn; and in
   `application.generation` when a scene never comes, the provider goes away, or the lesson
   cannot take it.
3. **The note says what happened:** "The AI's picture for “X” didn't come, so Adle drew it."
   The part stays a `visualization` with a scene, so `pictures_made` counts it.
4. **The drawing comes from what the part already has.** Nothing is added that the lesson
   does not say: the timeline is the part's own beats, in order.
5. **A lesson that cannot take any scene at all still says its part in words**, with the old
   note, because nothing can be attached to it.

## Consequences

- A part is never words alone while it has a title or a step to draw.
- An `interaction` whose own picture is drawn becomes a `visualization` and says it came out
  as an animation; Adle's picture has no control to operate.
- The picture is drawn by the core's templates and passes the same scene policy and trials
  as any other scene.
