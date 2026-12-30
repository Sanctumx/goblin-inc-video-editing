# Goblin Inc editing workflow

For scripted videos follow [Narration and visual reference](General/Narration.md). Draft from text first. Record final mic and screen cues together once per section. Use separate gameplay and approved graphics.

Start with the approved brief and [repository index](README.md). Read only the guides for the current task, game and format. Keep the existing editorial and export quality checks.

## Keep editors' computers available

- Handle editing independently. On the editor’s own available machine, use supported GPU acceleration where it helps at comparable quality. Follow the [rendering guidance](General/Export.md#rendering-and-reviews). Respect opt-outs and other workloads. Do not assume permission to use a coworker’s machine.
- Use the connected service first. If UI work is necessary, verify the intended browser profile and destination before acting. Release control as soon as the UI step is done. Continue rendering and monitoring without controlling the desktop whenever possible.
- Prefer an available, approved remote workspace for sustained processing. Check access to the originals, storage and runtime before scheduling a render. Get approval before sending private footage to a new provider or incurring new charges.
- Keep routine local tasks light. If remote processing is unavailable, continue with scripts, cue sheets and existing analysis. Flag heavy pending work instead of automatically saturating a coworker's CPU.
- Preserve original footage and precise source offsets. Use proxies only for review. Reuse transcripts and shot selections when their sources match. Recheck affected cues, credits, sync and chapters after timing changes.

## Preserve working versions

- Keep main as the production branch. Before each batch of changes, record the current main commit and create a fresh backup/YYYY-MM-DD-shortSHA branch at that commit if one does not already exist. Leave backup branches untouched.
- Work on a separate branch. Document what changed, what was checked and any limitations before merging. Record the commit used for each project in its handoff.
- For recovery, create a new branch from the chosen backup or recorded commit. Compare it with main and restore the affected files through a reviewed change. Preserve later unrelated work and avoid force pushes.
- A backup branch shares the repository's storage. Keep an independent copy of release snapshots in team-controlled storage. Keep private footage, fonts, textures and project assets outside this public repository and record their locations in the private handoff.

## Limit context without cutting review

- Resume from private project status, pending decisions and the affected cut IDs. Retrieve only the relevant transcript window, source ranges and review notes. Read [efficiency guidance](General/Efficiency.md) when planning a project.
- For scripts use General/Scripting.md. For picture edits use General/Editing.md, the relevant game's Editing.md and the approved style decisions in the private edit sheet. Follow applicable format overrides. Load General/Export.md during delivery. Open examples or archived instructions only for a specific question.
- Use the [project CLI](Tools/Editor/README.md) on an approved CPU worker. Keep full logs, media, project JSON, caches and model files outside Git. Report counts, changes and exceptions. Never infer verified gameplay, approval or token savings from automated checks.
