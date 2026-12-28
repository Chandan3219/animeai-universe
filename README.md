# AnimeAI Universe — Frontend Prototype

This is a responsive mobile/desktop frontend prototype for planning short clips, episodes, movies, and series.

## Run
Open `index.html` in a browser, or deploy the static files to a static host.

## Current functionality
- Project type selection: Short / Episode / Movie / Series
- Duration choices from 15 seconds to 2 hours
- Story prompt, visual style, dialogue language, episode count
- Optional reference image file picker
- Responsive layout

## Important limitation
This is a frontend prototype only. It does not generate videos yet.

## Architecture for real long-form generation
A long anime should be generated as many short scenes, not as one single huge AI generation:
1. Story planner creates a script, scene list, shot descriptions, and episode outline.
2. Character bible stores original character descriptions and reference images.
3. Video worker generates short scene clips using a chosen model/provider.
4. Audio worker creates dialogue, narration, sound effects, and licensed/original music.
5. Renderer stitches clips, adds subtitles, transitions, and exports the final MP4.
6. Queue + storage tracks long jobs and allows resume/retry.

Use a backend (e.g. FastAPI), a job queue, object storage, and FFmpeg. Keep all API keys on the server. A free static host cannot run the AI generation backend. Multi-minute or hour-long output requires substantial compute/storage and is unlikely to be unlimited-free.

Use original characters and stories. Do not copy existing copyrighted characters, voices, logos, or episodes.
