---
description: Open a GitHub pull request with a visual, show-me style description
argument-hint: "[base branch, title, or guidance]"
---

Take the current work, commit it on a well-named branch, push it, and open a pull request with the `gh` CLI.

Additional guidance: ${@:-None.}

## Steps

1. **Gather the work.** Find the base branch (from the guidance, or `gh repo view --json defaultBranchRef`). Review uncommitted changes and any commits not yet on the base (`git status`, `git log <base>..HEAD`, `git diff <base>...HEAD`). If it is unclear whether a file belongs in the PR, ask.
2. **Branch.** If you are not already on a branch that fits this work, create one. Name it following the project's conventions (look at `git branch -a`).
3. **Commit.** Aim for review-sized commits: each one a coherent step, not a pile of tiny fixups and not one mega commit. Squash or split unpushed commits if that makes the history clearer. Do not rewrite commits that are already pushed. Write subjects as `<scope>: <summary>` (imperative, <= 72 chars, no trailing period), matching the repo's style.
4. **Push** with `git push -u origin HEAD`.
5. **Open the PR.** Use a title in the same `<scope>: <summary>` form. Write the body following the rules below, save it to a temp file, and run `gh pr create --base <base> --title "<title>" --body-file <file>`. Print the PR URL.

## Description body

Help the reviewer understand the change visually. Skip the preamble and keep prose brief. Start with one or two sentences on what the change does and why. Then pick the smallest views that make the key points clear.

- Show logic or an algorithm as pseudocode:

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```

- Show runtime control flow as a call tree:

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```

- Show UI structure as a component tree, including state and module boundaries that matter:

```tsx
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton> (packages/ui)
```

- Show file responsibility or a broad refactor as a shallow file tree:

```text
src/
├── commands/       # parses user actions
├── sessions/       # owns session state
└── transport/      # sends API requests
```

- Show component interaction, control flow, or data flow with Mermaid (GitHub renders it):

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Daemon
    User->>UI: choose command
    UI->>Daemon: send expanded prompt
    Daemon-->>UI: stream result
```

- Use `diff` when the point is what changes and the surrounding shape already exists. Match the diff shape to the topic.

For a component change:

```diff
 <SessionPage>
   useSessionEvents()
   <SessionToolbar>
+    <RunSkillButton />
   <SessionTimeline>
+    <SkillResultCard />
```

For a file-layout change:

```diff
 src/
 ├── commands/
+│   └── show-me.ts       # expands the slash command
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

For a call-tree or call-stack change:

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
-  navigateToSession
+  navigateToSession
+    subscribeToEvents
```

For a state or control-flow change:

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```

- Show the whole block when most of it is new, when omitted context would hide ownership or order, or when the reviewer needs the full target shape:

```ts
function expandSkill(command: string): string {
  const skillName = command.slice(1)
  return `use the ${skillName} skill`
}
```

### Guidance

Place each visual next to the short text it supports. Keep only the calls, files, props, states, and boundaries a reviewer needs to understand the change. Do not restate the full diff; GitHub already shows it.

You may use one of these or several. You will rarely use all of them. Use your judgement and don't overwhelm the reviewer. End with a short note on how the change was tested, if it was.
