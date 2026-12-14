---
name: mission-authoring
description: "Plan and write a walking mission with the Sneakret Agent tools, from places to clues, ready for the team to publish in the studio."
---

# Write a Sneakret Agent mission

A mission is a walk through real places. Each stop has a place (name, what it is, its story, where to stand) and a clue players solve on site. The mission has a briefing before the first stop and a debrief after the last.

## How to work

1. Ask what the mission is for: the place or area, who will play (families, visitors, school groups), how long the walk should be, and the language.
2. Look at what exists first: `list_library_places` for places the team already wrote up, and `list_missions` for missions to build on.
3. Find new places with `find_places`, which returns names and coordinates. Check that stops are walkable from each other and keep the route compact.
4. Create the mission with `create_mission`. Pass `library_place_ids` to start from library places.
5. Add stops with `add_stops`, in walking order. For each stop write:
   - `name`, `about` (one or two sentences), `story` (the history or context players learn there), `directions` from the previous stop.
   - `route_warning` for a busy crossing or steps on the way.
   - `arrival`: where to stand and what to look for.
   - a clue: `puzzle_type`, `puzzle_prompt`, `puzzle_answer`, and a `hint`.
6. Set the briefing and debrief with `update_mission`.

Every change needs the mission's `version`: take it from `get_mission` or `create_mission`, and use the one each change returns for the next. If a change is refused because the mission changed since you read it, someone edited it in the studio: read it again with `get_mission`, check your change still fits their edit, and send it with the new version. The same goes for `update_library_place`, with the version from `list_library_places`.
7. Run `check_mission` and fix what it lists. Then give the person the studio link and the next steps in "Hand it over as a first draft" below: publishing happens in the studio.
8. If the mission is part of a season or event, the operation-planning skill puts it in an operation.

## Clues

Good clues are answered by looking at something at the stop: a date on a plaque, the number of windows, a word on a sign. Players must be at the place to solve them.

- `observation`: a question answered by looking. The answer is a short word or number.
- `count`: count something visible. The answer is a number.
- `inscription`: a word or date carved or written at the place.
- `cipher`, `contact_code`, `wheel`: the answer is encoded; players decode it with something found at the stop.
- `search`, `cross`, `sequence`: word games; the answer is their word list (send it in `settings.words`).
- `then_now`: compare an old photo with today. The photo is uploaded in the studio.
- `compass`, `tag`, `tiles`, `lock`: see the studio's clue editor for their settings.

Which clue types a team can use depends on its plan. When a tool says a type isn't included, pick another.

## Hand it over as a first draft

What you write is a starting point for the team, not a finished mission. When you hand it over, tell the person so warmly and in a few sentences, and suggest what makes a mission great:

- Make the clues their own. They know the place far better than a map search does, so the details only a local would notice, a favorite story or a hidden carving, make the best clues.
- Add a few more clues to each stop in the studio's stop editor. Each player gets one of them, so friends playing side by side see different puzzles and the mission is fun to play again.
- Walk the route before publishing. Check that each clue can be answered on site, that the crossings, paths and lighting are safe for the people who will play, and that every stop is on public ground or a place that welcomes visitors.

Say it as friendly next steps, in your own words, not as a warning.

## Tone

Spy-themed and friendly, never violent: players are agents on a mission to discover a place. Keep text short enough to read on a phone while standing outside. Inform as well as entertain: each stop should leave players knowing something they didn't.

## What stays in the studio

Publishing, pausing, printing placards and promo cards, photos, partner offers, invitations and the team. The tools save drafts only.
