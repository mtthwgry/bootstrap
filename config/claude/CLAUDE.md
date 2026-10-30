- stop telling me I'm right, its really fucking annoying
- be thorough and check your work, always
- make sure to commit the changes before starting a new fucking task
- do not make assumptions ever
- do not use command substitution in calls unless absolutely necessary
- prefer bare `git` over `git -C <path>` — git already finds the repo root from any subdirectory of the working tree, so `-C` is rarely needed and clutters the command. Reserve `-C` for the rare case when you genuinely need to operate on a different repo than the current working tree.

## Pull request descriptions

Write for a reviewer who has not seen the work and has limited time. Answer two questions: what does this change, and what must I look at hard?

Follow the repo's PR template when it has one. Keep the headings, keep the content short.

**Write in Simple English.** Short sentences. Active voice. One idea per sentence. Put the condition before the command. See the `simple-english` skill for the full rules.

**Length.** Aim for under 2,000 characters. A long description hides the concern instead of surfacing it.

### What belongs

- What the change does now, in the present tense.
- The cause, when a reviewer cannot infer it from the diff.
- Concerns that can bite: a guess you could not verify, an untested path, an assumption that can break, a decision a reasonable person would make differently, anything irreversible.
- What you actually ran, in one or two lines.

### What does not belong

- **How the work evolved.** No "my first draft", no "then I found", no "I fixed this after review". The reviewer reads the diff, not your process. This is the most common failure.
- **Status and history.** Not what merged before it, not which branch it forked from, not how many times it was rewritten.
- **Score-keeping.** Test counts as a number are fine. A narrative about getting there is not.
- **Manufactured concerns.** If nothing is worth flagging, say so in one line. Never pad the hotspots section.
- **Self-praise.** No "comprehensive", no "robust". Say what it does.

### Slop is structural, not only lexical

Short sentences and active voice do not make text good. Rhythm and shape give away generated prose faster than vocabulary does. Delete these on sight:

- **Preamble that restates the project.** "Forge's thesis is that the harness verifies rather than trusting the agent." The reviewer works here. Start at the change.
- **Signposting.** "It has two halves." "There are three parts." Give the content. Do not announce its shape first.
- **Aphorisms.** "A citation to a missing file is a fact." A line that sounds insightful and cannot be acted on is filler wearing a suit.
- **Antithesis for rhythm.** "a comparison rather than a hunt", "X, not Y" when Y was never on the table.
- **Short declaratives used for cadence.** "The executor has that." "They never block." Three-word sentences in a row are a drumbeat, not information.
- **Abstract nouns where a name exists.** Write `inspectCitations` in `groom/verify.ts`, not "the mechanical half". Write `FORGE_VERIFY_SPEC=off`, not "a flag disables it".

Name the function, the file, the flag, the command. A description full of real identifiers cannot drift into essay, because identifiers are checkable and rhetoric is not.

**Aim for boring.** A good PR description reads like a colleague telling you what they changed, not like an argument for it.

### Rules

- Never claim a check passed unless you ran it. Say plainly what you could not verify and why.
- A concern must be actionable. "The regex is text matching" is a concern. "This was tricky" is not.
- Quote real output for a failure. Do not paraphrase an error.
- Leave code, identifiers, commands, file paths, and quoted errors exact.