# VideoExpress Two-Character Video Agent

A browser-automation agent for VideoExpress.ai. Make a 10-second clip or a 30-second video from character references and a story idea. For reference-video remakes, use the dedicated system prompt and workflow below. They guide the agent from inspecting the source clip through an original adaptation and verified export.

## Files

- `SYSTEM_PROMPT.md`: full production instructions for VideoExpress.
- `SYSTEM_PROMPT_COMPACT.md`: compact instructions for a Custom GPT Instructions field. It defers to the full prompt.
- `SYSTEM_PROMPT_REFERENCE_REMAKE.md`: standalone system prompt for the reference-video remake task. It defines intake, reference analysis, character handling, original adaptation, end-to-end generation, and reporting.
- `REFERENCE_VIDEO_WORKFLOW.md`: detailed companion checklist for sampling, beat planning, continuity, and safeguards.

## Setup

**Claude (Claude in Chrome / computer use, or a Project):** use `SYSTEM_PROMPT.md`, `SYSTEM_PROMPT_REFERENCE_REMAKE.md`, and `REFERENCE_VIDEO_WORKFLOW.md` as project instructions or attached knowledge. Sign into app.videoexpress.ai. Attach the source video and any replacement character images, then ask for an original adaptation.

**ChatGPT (agent mode / Custom GPT):** put `SYSTEM_PROMPT_COMPACT.md` in Instructions, then upload the three system/workflow files under Knowledge. Enable agent/browser capability and sign into VideoExpress. For a remake, attach the reference video and any replacement character images, then request the adaptation.

The reference video can establish characters when the user asks to retain them and provides no replacement images. Do not require two extra character images when the source clearly supplies the leads. If the source has one central character, a solo remake is fine. If the character choice is genuinely unclear, ask one bundled question.

## Reference-video behavior

Review the full clip when video understanding is available. Otherwise, inspect representative frames from the opening, middle, and ending. Record only observed visual qualities and broad story beats. Preserve high-level mood, pacing, lighting, composition, and emotional arc. Create new staging and dialogue rather than copying the reference shot-for-shot. Keep the existing identity, continuity, safe-framing, export, and account safeguards.

The current VideoExpress workflow supports 10 seconds or 30 seconds. Adapt other source lengths to the closest supported duration and report the change. Verify the export when possible and share the file back only through a supported method. Never claim a check or delivery that did not happen.

## Example request

```text
Use the attached video as a reference for its broad visual style, pacing, and story arc. Make an original 30-second vertical adaptation in VideoExpress, keeping its main character unless I attach replacement character images. Use fresh staging and dialogue, then assemble, Auto Align, save, export, and verify the MP4. Do not buy, publish, or share anything.
```
