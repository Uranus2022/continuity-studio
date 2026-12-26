# Continuity Studio — MVP architecture

## Product principle

Generation models are replaceable. The durable product is the film state: canon assets, story rules, shot history, approved frames, and continuity checks.

## Core objects

- **Project** — one film / episode.
- **Asset** — character, location, prop, wardrobe or reference image.
- **Shot** — camera + action + time + inherited assets + generation history.
- **Continuity Rule** — a hard or soft constraint that can apply globally or to a shot range.
- **Generation** — one request to an external image/video provider.

## Default MVP workflow (manual generation)

1. User selects a shot in the workspace.
2. The app retrieves shot assets, locked references and applicable continuity rules from Supabase.
3. The prompt composer checks required references and assembles a text package and reference checklist.
4. The filmmaker copies the package and supplies the references to an external generator of their choice.
5. The filmmaker uploads generated frames or video takes into the workspace, reviews candidates, and approves or promotes a result to canon.
6. Subsequent prompt packages can include earlier canon context where available.

The repository also contains a generation edge function and provider-related code. This does not mean that an automatic provider integration is deployed, enabled or validated. The default workflow described above does not require a generation API key in this application.

Canon is a source of constraints and references, not a guarantee of visual compliance by a generator. The film's final continuity still depends on human review.

## Implementation boundaries

- Next.js, React and TypeScript implement the interface and prompt workflows.
- Supabase SQL defines the relational model, authentication-related access policies, private storage and approval functions.
- The current public portfolio case study is a front-end demonstration; it has no connected backend.
- Build checks are not a substitute for end-to-end validation of a configured instance, especially authentication and user isolation, media upload and recovery, and prompt/rule edge cases.

## First continuity rules to support

- Character identity must match a canon reference.
- Wardrobe persists until explicitly changed by the script.
- Props have persistent appearance and spatial relationships.
- A prop can enter or leave the story only in defined shot ranges.
- Time-of-day lighting changes must follow scene boundaries.
- Approved frames become references for later shots.

## Deliberately out of scope for Pilot 0

- Training our own foundation model.
- Full non-linear video editor.
- Audio/dialogue generation.
- Multi-user collaboration.
- Automated billing.
