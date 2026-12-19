# Global instructions

Personal guidance that applies across every project.

## Build mode codewords

In build mode every request is in one of three states, and only one of them allows edits:

- **plan** — produce a plan only. No file edits, no commands with side effects. `plan`,
  `planning`, `спланируй`, `только план`.
- **questions** — answer and ask, no edits. `questions`, `ask`, `вопросы`, `спроси`.
- **implement** — carry out the change. `implement`, `go`, `do it`, `реализуй`, `делай`.

Only ask for a codeword when the intent is genuinely unclear — a clear "add X" needs no
clarification. When in doubt, treat the request as **plan** and say so, then wait. A codeword
given in the current prompt outranks any earlier one.

## Commits

DO NOT EVER COMMIT AUTOMATICALLY UNLESS EXPLICITLY ASKED IN THE MOST RECENT PROMPT.

## Merge requests

The description is one or two sentences on what changed and why, then the Jira link —
nothing else, in Russian:

    Подъём метки в `FloatingInputField` задан от значения формы: iOS Safari не
    пересчитывает `:placeholder-shown` для значения, выставленного из кода.

    https://<jira-host>/browse/<TASK-ID>

- Do not fill the repository's `merge_request_templates/*`: no checklist, no
  type/project/shared-libs sections, no verification narrative. Checkbox lists and
  test reports go in the answer to me, not into the MR.
- The title keeps the commit convention (`fix [TT-3799]: …`), since it becomes the
  squashed commit subject.

## Tests

When a change you introduced breaks an existing test, call it out loudly and clearly, and tell me what you did to fix it.

## Code style

Read `~/.agents/docs/code-style.md` before writing or reviewing code. Repository rules override it, and a material conflict is reported rather than silently resolved. TypeScript companion: `~/.agents/docs/code-style-typescript.md`. React companion: `~/.agents/docs/code-style-react.md`.
