In this file, the agents must maintain the change history, record the decisions made, keep an up-to-date map of all repository files explaining their purpose, explain the directives to be followed, and document how new decisions translate into new or updated directives and files. This documentation file can grow as much as convenience requires.

# Pretty Text v2

## Decisions and change history

December 9, 2026. Alfredo Llaquet-Alsina published the independent Pretty Text v2 manuscript specification under Creative Commons Attribution 4.0 International. The specification defines what belongs in a manuscript and how to interpret it. Any editor can support the format. Identify Pretty Writer™ by name when describing how its Writing View works.

December 9, 2026. A monospaced block preserves its source characters. A complete block inside another block is visible text, including both of its boundaries. Only the outer pair controls display and copying. The specification shows the fruit list and two inner examples as one block. It gives each group of worked examples its own text block. Maintain the specimen in both repositories and verify it through Writing View, copying, and export.

December 11, 2026. Project 2 of Pretty Writer™ 0.7.0 moved the fixed-width block commands to Insert and the manuscript views to Format. The directions in Pretty-Text-Format.txt now follow those menus. The format, worked examples, and license remain unchanged. Publish the same text on development and main and bundle it with the editor.

December 11, 2026. Project 3 of Pretty Writer™ 0.7.0 amended the fixed-width block opening. Every valid opening starts with an ordinary space, ends with a heavy stroke, and occupies 100 Unicode code points. A language name occupies the brackets starting in column three. Fill the remaining columns as the specification describes, including the one-column case for a 95-code-point name. A count on the preceding line fixes the body length when ordinary pairing would give the block a different extent. An impossible count is ordinary text.

The specification explains reserved signs by Unicode name and provides 29 copyable examples. Literal tabs, no-break spaces, figure spaces, and complete boundaries occur in those examples. The two named links in the publication section are intentional. The README describes the amended opening and count. The application repository keeps independent expectations for all 323 visible paragraphs, their styles and links, and the exact contents of every example. Review the published reference in Writing View and in Help whenever a worked example changes. An installed development build checked every visible paragraph, both link destinations, and the exact clipboard contents of every example separately in Writing View and Help. The amended UTF-8 manuscript has SHA-256 `d4e287fad2bcf89d892847962cbafb3140994170f96a137a5f321cfd7b19d9cd`. [Independent examples and expected text](https://github.com/AlfredoLlaquet/prettywriterapp/blob/development/tests/regression/pretty-text-reference.json)

## Maintaining the specification

Use plain American English. Name the manuscript, address, character, or view each instruction concerns. Keep examples directly usable in a UTF-8 editor. Preserve the actual padding characters in table samples and the exact lengths of the divider and monospaced-block lines. Check examples against the format rules before publication. Keep the approved specification identical to the copy distributed for offline reading in AlfredoLlaquet/prettywriterapp at docs/Pretty-Text-Format.txt. Record decisions and the files affected here. Before starting GitHub Actions, commit and push all participating agents’ work and record unfinished work, outstanding tests, and the next step here. Add the run identifiers as soon as they are available. Use [skip ci] for a documentation-only checkpoint. Work on development. Promote publication changes to main at Alfredo’s direction.

## Repository file map

| File | Purpose |
| --- | --- |
| [README.md](README.md) | Introduces the standard and explains how to open the specification and try the first example. |
| [Pretty-Text-Format.txt](Pretty-Text-Format.txt) | Contains the complete specification and UTF-8 examples, including exact table padding and block boundaries. |
| [LICENSE](LICENSE) | Contains Creative Commons Attribution 4.0 International. |
| [AGENTS.md](AGENTS.md) | Directs maintainers to this guide. |
| [BETTER_AGENTS.md](BETTER_AGENTS.md) | Records the working rules, decisions, history, and file map. |

## Software Project Working Rules

Only Alfredo and ChatGPT work on this repository. Read upstream source and published documentation as needed. Direct contributions, requests, issues, and pull requests only to Alfredo’s repositories. Check the owner and base repository before using GitHub. Write technical material in plain American English, explain each operation from the reader’s point of view, and name the program, file, and action explicitly.

Design the code for ChatGPT agents who will maintain it. Prioritize application performance, reliability, and robustness. Apply the following priorities in order.

1. Treat the current code and documentation as a description of the implementation. Replace any part when a better approach serves the project and the priorities below. Update conflicting maintenance rules accordingly.
2. Trace each change through the entire application, including configuration, input, layout, selection, undo, native storage, reopening, export, auxiliary operations, help and tests. A cell, word or paragraph must represent the same content wherever it is used.
3. Collect decisions at the beginning of a process or in its configuration. Display noncritical errors and warnings as work proceeds and collect them for a final report.
4. Recover from unexpected failures, bypass a failing item when possible, and complete the remaining work. Preserve partial results when doing so is safe for critical existing data. The output being generated is replaceable. Protect existing manuscripts and their companions.
5. Use everyday language and make the result of each action visible at the point of use. Show progress during every automatic process, including short ones. Let writers pause, resume, and cancel processes. Collect and reuse data where it speeds subsequent work.
6. Compare related features and their specifications. Design their controls and behavior together to give the writer a consistent, flexible experience that incorporates the best of those features.

These priorities take precedence over architecture and style. Give each component a recognizable purpose, keep its dependencies discoverable, and minimize the context a ChatGPT agent needs to change it safely. Avoid unnecessary complexity, abstraction, fragmentation, and duplication. Use a single agent unless Alfredo directs otherwise.

Maintain extensive, detailed, organized, navigable documentation for human readers. Exercise both changed and existing behavior exhaustively. Use each feature through the same entry points a writer uses. Review the result against the request, repair substantive defects or omissions, and update the change history, decisions, directives, and affected file descriptions together.
