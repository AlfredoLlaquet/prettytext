In this file, the agents must maintain the change history, record the decisions made, keep an up-to-date map of all repository files explaining their purpose, explain the directives to be followed, and document how new decisions translate into new or updated directives and files. This documentation file can grow as much as convenience requires. At the same time, information about old decisions, functionalities, or actions that are no longer applicable and whose interest has become only historic may be erased.

# Maintaining Pretty Text v2

The [specification](Pretty-Text-Format.txt) defines an independent manuscript format. A writer can use a plain text editor. [Pretty Writer™](https://github.com/AlfredoLlaquet/prettywriterapp) is one program that interprets the formatting marks. Name the program whenever a direction or test result depends on its particular behavior.

## Contents

- [Repository file map](#repository-file-map)
- [Working rules](#working-rules)
  - [Where to make changes](#where-to-make-changes)
  - [Software project priorities](#software-project-priorities)
  - [How to write and review the documentation](#how-to-write-and-review-the-documentation)
- [Verification](#verification)
  - [Check the documentation](#check-the-documentation)
  - [Check a change to the format](#check-a-change-to-the-format)
  - [Compare the two copies](#compare-the-two-copies)
- [Publication](#publication)
  - [Before an unattended process](#before-an-unattended-process)
  - [Publishing an approved revision](#publishing-an-approved-revision)
- [Decisions and change history](#decisions-and-change-history)

## Repository file map

| File | Purpose |
| --- | --- |
| [README.md](README.md) | Introduces the format, walks a writer through the Moon Ferry example, and explains how to interpret and test the notation. |
| [Pretty-Text-Format.txt](Pretty-Text-Format.txt) | Defines the format. The specification is a UTF-8 manuscript with examples whose exact characters matter. |
| [LICENSE](LICENSE) | Contains the Creative Commons Attribution 4.0 International license for the specification and examples. |
| [AGENTS.md](AGENTS.md) | Directs every agent to read, follow, and update this guide. |
| [BETTER_AGENTS.md](BETTER_AGENTS.md) | Records the decisions behind the format, the files they affect, and how to verify and publish changes. |

## Working rules

### Where to make changes

Only Alfredo Llaquet-Alsina and ChatGPT work on this project. Follow Alfredo’s current instructions. Use one agent unless Alfredo specifies otherwise. Keep changes in the working branch until they have been verified and Alfredo has authorized publication. Before writing to GitHub, verify the owner, repository, branch, and current commit. This repository is `AlfredoLlaquet/prettytext`.

Keep fixes, proposals, issues, and pull requests in Alfredo’s repositories. Check the destination of every issue and the base repository of every pull request. Upstream projects are read-only. You may consult their documentation and fetch source code and tags. Neither agents nor automated workflows may send changes or requests upstream, contact upstream maintainers, or post issues, comments, discussions, or pull requests there.

### Software project priorities

Design any supporting code so a ChatGPT agent can find and change it safely. Give performance, reliability, and robustness priority. Apply the following rules in order.

1. **Use the best approach for the current goal.** Existing files describe previous decisions. Replace an approach when a better one serves Alfredo’s goals. Update any rules that would preserve the old behavior by mistake.
2. **Follow each change through the whole project.** Check the specification, examples, README, and tests together. For a change that affects an editor, trace the consequences for settings, input, display, selection, copying, undo and redo, saving, reopening, export, help, and related commands. Record any work that belongs to a separately maintained application.
3. **Collect decisions before processing.** Ask for necessary choices at the start or read them from settings. Show noncritical warnings and errors as they occur, continue the work, and summarize the problems at the end.
4. **Protect existing work and finish what is possible.** Recover from failures or skip individual items when safe. Keep useful partial results unless doing so could damage critical data. Generated output can be recreated. Protect original manuscripts and their companion files.
5. **Make actions and results visible.** Use everyday language. Show what each action did and report progress even during short automatic operations. Support pause, resume, and cancellation. Reuse earlier calculations where doing so saves time.
6. **Keep related features consistent.** Compare their specifications and behavior. Use the same meaning for a paragraph, cell, or passage wherever it appears. Choose a flexible design that makes the writer’s work easier.

Give each component a clear purpose and make its dependencies easy to find. Minimize how much an agent must learn before making a safe change. Avoid unnecessary complexity, duplication, and division into small parts. Maintain detailed, navigable documentation for people. Test both changed and existing behavior thoroughly through the same controls readers use. These principles support the six priorities above and never override them.

### How to write and review the documentation

Use plain American English everywhere, including examples, comments, messages, and commit descriptions. Name the person or program performing each action, the file involved, and the expected result. Explain technical terms when readers need them. Put warnings before steps that could destroy work.

Keep the prescribed attribution directly below the README title. Follow the introduction with **Contents**, using a nested bulleted list of links that follows the headings in order. Start with what writers can do with a text editor. Link to the Pretty Writer™ repository by its root address. Application downloads and installation instructions belong there. Preserve the prescribed **About the Author** passage verbatim immediately before the final **Nerd Section**. Explain the format, design choices, tests, results, and limits there.

After technical verification, read the whole document separately for clarity. Follow each procedure using only what the reader knows at that point. Check names, headings, tables, examples, and warnings. Resolve contradictions, explain any missing step, and read the revised passages again before publication. When several agents contribute, the coordinator reviews the assembled document.

## Verification

### Check the documentation

- Render each edited document using GitHub Flavored Markdown. Check that each Contents link reaches the intended heading at the correct depth. For a link such as `README.md#share-a-manuscript`, check both the filename and the heading in the destination document.
- Compare the five lines in the README with the first example in the specification. Verify that the formatted quotation preserves the exact wording and punctuation, that “one” is bold, that “piano” is italic, and that the link names the second-level title.
- Review every change against the previous revision. In a terminal at the root of this repository, run `git diff --check` to catch whitespace errors. Compare the file map with the list of tracked files from `git ls-files`. Keep the prescribed opening paragraph of this guide and the instruction in `AGENTS.md` verbatim.
- Record each decision here with the affected paths. Update the rules and file map when the change alters how maintainers work. For a documentation-only revision, check that the specification and license have stayed intact.

### Check a change to the format

Preserve literal tabs, backslashes, empty lines, no-break spaces, figure spaces, and leading and trailing spaces. Measure each block boundary in Unicode code points and each table in display columns. Check the three dividers separately. A complete block within an example must remain visible and copyable, including its two boundaries. Check that each closing line pairs with the most recent unmatched opening line.

For changes to the specification, coordinate with the maintainer of Pretty Writer™. The editor’s repository keeps the expected paragraphs, styles, links, and example text in `tests/regression/pretty-text-reference.json`. Compare the expected results with the approved rules independently of the editor’s output. In Writing View and in **Help → Pretty Text Format Specification**, check every displayed paragraph, follow both publication links, and copy every example separately. Compare the clipboard contents character for character. Check saving, reopening, and export for affected examples. Record which checks ran and which still need an application build.

### Compare the two copies

Keep [Pretty-Text-Format.txt](Pretty-Text-Format.txt) identical to the copy at `docs/Pretty-Text-Format.txt` in the Pretty Writer™ repository. When both checkouts are in the same parent folder, run the following command in a terminal from the root of `prettytext`.

```sh
cmp Pretty-Text-Format.txt ../prettywriterapp/docs/Pretty-Text-Format.txt
```

With identical files, `cmp` prints nothing and exits successfully. If the files differ, identify the first changed character or line ending and check the approved revision before replacing either copy. A match proves that the two files contain the same bytes. It says nothing about how an editor displays them.

## Publication

### Before an unattended process

Evaluate whether a workflow is needed. Changes confined to this repository’s documentation require no build or GitHub Actions run. Before starting GitHub Actions or another unattended process, the coordinator must preserve every participant’s work.

1. Record the current revision, completed checks, unfinished work, unresolved problems, pending tests, and next step in this guide. Keep the record short enough to use after an interruption.
2. Commit and push all current work, including the recovery notes, before launching the process. Keep a documentation checkpoint from triggering a build. Use `[skip ci]` for that checkpoint where applicable.
3. As soon as GitHub assigns a run identifier, record the identifier and link here. For another unattended process, record how to find its results. Keep enough information to resume without repeating an investigation.

### Publishing an approved revision

This repository publishes the specification itself. A change to the README or this guide requires no application release. Keep public links independent of working branches. If a future revision includes separate files for distribution, prepare them from the verified revision, check their contents and SHA-256 checksums, and publish an immutable release where applicable. Verify the published downloads and update the links before promotion.

When Alfredo authorizes promotion, confirm that the published commit is an ancestor of the verified working revision. Fast-forward `main` to that revision without forcing the update. Verify that both branches identify the intended commit. If another commit has appeared, inspect it and preserve the intervening work.

## Decisions and change history

**December 18, 2026.** [Pretty Text v2](Pretty-Text-Format.txt) and the [README](README.md) describe how to mark titles, bold text, and italics and how to pair the opening and closing lines of fixed-width blocks. Of the 26 worked examples, the first 25 match the checksums in the Pretty Writer™ reference data. We checked each row of the final example against the rules for converting v1 manuscripts to v2. For the next Pretty Writer™ update, synchronize the bundled specification and the reference data, then run the checks above in Writing View and Help. Those checks require an updated build.

**December 14, 2026.** The [README](README.md) now uses the five-line manuscript from the specification so readers can compare the saved text, formatted quotation, and link destination directly. Both guides link to the Pretty Writer™ repository without selecting a branch. This guide restores the required opening paragraph and covers independent review, verification, and recovery after an interruption.

Local checks confirmed that the two copies of the specification matched byte for byte and that the specification and license were unchanged. The rendered documents passed checks for the Contents hierarchy, local links, and exact text of the ferry example. These checks did not run the editor.

**December 11, 2026.** Pretty Writer™ 0.7.0 moved the fixed-width block commands to Insert and the manuscript views to Format. The directions in [Pretty-Text-Format.txt](Pretty-Text-Format.txt) changed with those menus. The menu changes left the format, examples, and license intact.

A subsequent amendment required every block opening to begin with an ordinary space and end with a heavy stroke in position 100. A language label starts with a bracket in column three. If the name occupies 95 code points, only the last stroke fits after the closing bracket.

The specification identifies reserved signs by Unicode name.

**December 9, 2026.** Alfredo Llaquet-Alsina published the independent Pretty Text v2 specification and its examples under Creative Commons Attribution 4.0 International. The specification established that a fixed-width block preserves its source characters. The fruit list and two complete inner examples form one outer block. Only the outer boundaries control what readers see and copy.
