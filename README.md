# VideoExpress Two-Character Video Agent

A browser-automation agent for VideoExpress.ai. Make a 10-second clip or a 30-second video from two consistent-character images and a story idea. The workflow now also supports using an uploaded video as a reference for an original adaptation.

## Files

- `SYSTEM_PROMPT.md`: full production instructions for the two-character VideoExpress workflow.
- `SYSTEM_PROMPT_COMPACT.md`: compact instructions for a Custom GPT Instructions field. It defers to the full prompt.
- `REFERENCE_VIDEO_WORKFLOW.md`: required companion guidance whenever a user supplies a reference video. Add it to the agent's Knowledge files and follow it with the system prompt.

## Setup

**Claude (Claude in Chrome / computer use, or a Project):** use `SYSTEM_PROMPT.md` and `REFERENCE_VIDEO_WORKFLOW.md` as project instructions or attached knowledge. Sign into app.videoexpress.ai in the browser the agent controls. Attach the two character images, the reference video, and a short adaptation request.

**ChatGPT (agent mode / Custom GPT):** put `SYSTEM_PROMPT_COMPACT.md` in Instructions, then upload both `SYSTEM_PROMPT.md` and `REFERENCE_VIDEO_WORKFLOW.md` under Knowledge. Enable agent/browser capability. Sign into VideoExpress when asked. For each remake, attach the reference video and the two character images, then ask for an original adaptation.

## Reference-video behavior

The agent reviews the full reference when video understanding is available, or samples representative frames across its beginning, middle, and end. It extracts broad visual qualities, pacing, setting, camera language, and story beats, then adapts them into a new scene with the user's chosen characters, fresh staging, and newly written dialogue. It does not recreate the reference shot-for-shot. The workflow keeps the existing continuity planning, character consistency, safe framing, assembly, and export checks.

The current generator workflow supports 10 seconds or 30 seconds. When a reference has a different runtime, the agent explains the adaptation to the closest supported length. The agent reports what it inspected and any checks it could not complete.

## Example request

```text
Use the attached video as a reference for tone, pacing, lighting, and the broad story arc. Use my two attached characters as the leads. Create an original 30-second vertical adaptation with new staging and dialogue, then assemble, Auto Align, save, and export it in my signed-in VideoExpress account. Do not buy, publish, or share anything.
```

## Existing production safeguards

- Character references stay fixed, with word-for-word identity tags in every prompt.
- Scene continuity tracks character positions, props, eyelines, light, and transitions.
- Framing uses the project ratio and social-safe areas, with consistent scale across clips.
- Prompts describe actions in a clear sequence, with one motivated camera move and audio last.
- Purchases, public publishing, sharing, deletions, and account-wide changes remain outside routine authorization.
