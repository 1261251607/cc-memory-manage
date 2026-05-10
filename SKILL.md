---
name: cc_memory_manage
description: >
  Keep Claude Code project-type memory files concise (3-line pointer),
  archive full project details in ~/cc_project/N_ProjectName/project.md.
  Trigger when user creates, updates, or searches project memories;
  when they complain about memory wasting tokens; or when they ask to
  organize / clean up / archive project context.
  ALSO self-trigger after features ship, 4+ substantive exchanges
  accumulate, or user says "remember this" — proactively propose archiving.
---

# cc_memory_manage — Project Memory Manager

## GATE RULE — READ FIRST

**BEFORE you write or edit ANY file under these paths, you MUST invoke this skill:**

- `~/.claude/projects/*/memory/*.md` — project memory files
- `~/cc_project/*/project.md` — project archives
- Any path containing `auto-memory`, `memory/`, or `cc_project/`

**This is not a suggestion.** If you touch memory files without invoking this skill,
you will violate the 3-line-pointer rule and create bloated memory entries.
The skill ensures:
- Memory files stay ≤ 5 lines (pointer only)
- Full details go to `~/cc_project/N_ProjectName/project.md` (numbered, not skipped)

## Purpose

Project-type memories often bloat with raw data, parameter tables, and long
descriptions. This skill keeps Claude Code's memory system lean: memory files
hold only a **3-line pointer**; full details go into a numbered archive
folder outside the memory system, loaded on demand.

## Configuration

The archive root defaults to `$HOME/cc_project/` (i.e. `~/cc_project/`).
To override, set the environment variable:

```bash
export CC_PROJECT_ARCHIVE="/your/custom/path"
```

On Windows `$HOME` resolves to `C:\Users\<You>\`. Forward-slash paths work
everywhere — the skill writes them natively.

## Proactive detection (self-trigger)

You SHOULD invoke this skill without waiting for the user to ask when any of
the following signals fire. Before archiving, ask the user a one-sentence
confirmation ("Archive this to project memory? y/n").

### Signal A — Feature shipped or bug fixed

After a commit or push that completes a feature, fix, or significant refactor,
check whether the change introduced:
- New capabilities or behaviors worth remembering in future sessions
- Non-obvious technical pitfalls discovered and solved
- New files, scripts, or architecture patterns

If yes → propose archiving under the relevant project.

### Signal B — Project-knowledge accumulation

When the same project has been the subject of **4+ substantive exchanges**
(back-and-forth with code changes, not just Q&A) within a single session, the
accumulated context is worth persisting. Review the conversation for:
- Decisions made and their rationale
- Technical constraints or environment-specific quirks discovered
- Files created, deleted, or repurposed

If there is material not already in the archive → propose archiving.

### Signal C — "Remember this" moment

When the user says anything like "记住这个", "别忘了", "remember this",
"note this", "keep this in mind", or refers back to a past session's work
("上次那个", "之前那个"), the referenced knowledge almost certainly
belongs in project memory.

### Project matching (existing vs. new)

Before creating a new archive entry:
1. Check the current working directory and git remote — do they match an
   existing archived project's Location?
2. Search existing `project.md` files in `~/cc_project/` for matching repo
   URLs, directory paths, or project names.
3. If no match → treat as new project (next sequential number).
4. If match found → update the existing archive.

**Fallback:** if the working directory is not a git repo and no existing archive
matches, ask the user for the project name.

## Rules

### 1. Memory pointer format

A project-type memory file must contain **only**:

| Field | Example |
|---|---|
| **Archive** | `~/cc_project/1_DryingKinetics/project.md` |
| **Location** | repo URL, data directory, or key file path |
| **Conclusion** | one sentence — what we learned or current state |

If a field doesn't apply yet, write `TBD`. No raw data, no parameter tables,
no multi-paragraph descriptions in the memory file.

### 2. Archive structure (universal)

```
~/cc_project/
├── 1_ProjectName/
│   └── project.md       ← full details (data, methods, results, specs)
├── 2_AnotherProject/
│   └── project.md
└── ...
```

- Folders are numbered sequentially from 1: `1_XXX`, `2_YYY`, `3_ZZZ`...
- Number prefix gives stable ordering and a short handle ("project #3").
- Each folder contains exactly one `project.md` with the complete record.
- When a project evolves, update the archive — never re-expand the memory file.

### 3. Creating a new project memory

1. List `~/cc_project/` (or `$CC_PROJECT_ARCHIVE`) to find the highest N.
2. Create `N+1_ProjectName/project.md` under that directory.
3. Write full project details into `project.md`.
4. Create the memory file with the 3 pointer fields only.

### 4. Updating an existing project

1. Append or revise the archive `project.md`.
2. If the conclusion changed, update the one-liner in the memory pointer.
3. Keep the memory pointer under ~300 bytes.

### 5. Reading project context

- On first mention of a project in a session, read **only the memory pointer**.
- If the task needs deeper context, read the archive `project.md` on demand.
- Never pre-load all archives — only load the one relevant to the current task.

### 6. Cross-platform notes

- Paths use forward slashes (works on Windows, macOS, Linux).
- On Windows, `~/` maps to `C:\Users\<Username>\`.
- The skill auto-detects the OS and adjusts path separators when creating
  directories; stored paths always use `/`.
