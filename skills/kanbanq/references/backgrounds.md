# Backgrounds

Each project has a board background. Set it with `set_project_background`, or pass one to `create_project`. There are four styles:

- **solid** – one hex colour.
- **gradient-linear** – two to four hex colours and an optional angle.
- **gradient-mesh** – two to four hex colours blended into soft organic shapes.
- **image** – an Unsplash photo.

## Choosing a style

When the user hasn't asked for anything specific, match the project's tone:

- Client, corporate or professional work – a solid colour or a subtle linear gradient in muted tones.
- Personal, creative or hobby projects – an Unsplash photo of the project's subject.
- Technical or engineering projects – a dark solid colour or a two-colour mesh gradient.

## Unsplash photos

- For a vibe such as "something with dogs", pass a search phrase and the top result is applied in one step.
- If the user seems particular, use `search_unsplash_backgrounds` first. Show a few options, then apply the chosen photo's link.
- Only landscape photos are returned. Searches have an hourly limit per user.
- When a photo is applied, tell the user which one it was and credit the photographer.

## What isn't a background

Dark or light mode and the category colour toggle are saved on each device in the app. They are not project settings, so the connector cannot change them.

## Example requests

- "Give the wedding project something with flowers" – `set_project_background` with an image search for flowers.
- "Show me a few beach photos first" – `search_unsplash_backgrounds`, then `set_project_background` with the chosen link.
- "Make it a calm blue gradient" – a linear gradient with two muted blues.
- "Switch the app to dark mode" – not possible through the connector. Tell the user it's a setting in the app.
