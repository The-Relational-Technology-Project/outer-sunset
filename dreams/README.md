# Dreams

What neighbors are wishing for, said out loud. One file per gathering or source, `YYYY-MM-DD-slug.json`, in the [Neighborhood API](https://github.com/The-Relational-Technology-Project/neighborhood-api) Dream shape: `{ "meta": { ... }, "dreams": [ ... ] }`.

Knowy reads these the way it reads proposals: when someone asks "has anyone thought about a gear swap?", it can say who shared that dream, where, and what they were looking for.

A dream is lighter than a proposal. A proposal (`proposals/`) is an open ask a neighbor made through Knowy. A dream is something shared at a gathering or on a tool like SEND IT!, kept here so it isn't lost.

## Care

- A dream belongs to the person who shared it. Use a first name or the handle they chose, or "a neighbor". No surnames, no contact details, nothing about where they live.
- If someone asks for theirs to come out or be changed, do it and say so in the PR.
- When a dream becomes real, set its `status` (`shared`, `gathering`, `in_motion`, `happening`, `resting`) and say what happened in the description.
