# Pretty Text v2

Created and directed by **Alfredo Llaquet-Alsina**. Implemented by **ChatGPT**.

Pretty Text v2 is a file format for manuscripts. A single plain text file holds your words and the marks that tell a program how to display them. Where you write `◂one▸`, a program that understands Pretty Text can show **one** in bold.

The [Pretty Text v2 specification](Pretty-Text-Format.txt) describes how to mark titles, emphasis, links, pictures, tables, and fixed-width blocks. Any program can support the format. You can write and read a manuscript with just a plain text editor.

## Contents

- [Try a manuscript](#try-a-manuscript)
  - [Save the example](#save-the-example)
  - [Check the result](#check-the-result)
- [Share a manuscript](#share-a-manuscript)
- [Read the specification](#read-the-specification)
- [Attribution and license](#attribution-and-license)
- [About the Author](#about-the-author)
- [Nerd Section](#nerd-section)
  - [Lines and characters](#lines-and-characters)
  - [Titles and emphasis](#titles-and-emphasis)
  - [Links to passages](#links-to-passages)
  - [Pictures and text flow](#pictures-and-text-flow)
  - [Table widths and spaces](#table-widths-and-spaces)
  - [Dividers and fixed-width blocks](#dividers-and-fixed-width-blocks)
  - [Test a program that reads Pretty Text](#test-a-program-that-reads-pretty-text)

## Try a manuscript

### Save the example

Copy these five lines into a new document in a plain text editor. Keep the line breaks and the spaces between the horizontal strokes.

```text
━ The Moon Ferry ━
─ The ticket collector ─
“Only ◂one▸ passage left,” said the collector. “The ◃piano▹ goes free.”
─ ─ A receipt for the tide
Read ◖the departure notes◗ (#tit2"A receipt for the tide").
```

Save the document as `Ferry.pretty.txt`. Choose **UTF-8** as the text encoding so the editor preserves the triangles and other symbols. The usual filename ending is `.pretty.txt`.

### Check the result

Reopen `Ferry.pretty.txt` in your text editor. You should see all five lines exactly as you copied them. If a symbol has turned into a question mark, copy the example again and check the encoding before saving.

In the third line, the solid triangles make “one” bold and the hollow triangles put “piano” in italics. A program that displays the formatting shows the collector’s words like this.

> “Only **one** passage left,” said the collector. “The *piano* goes free.”

If you use [Pretty Writer™](https://github.com/AlfredoLlaquet/prettywriterapp), open `Ferry.pretty.txt` and choose **Format → Writing View**. “The Moon Ferry” is the main title. The words “the departure notes” link to the heading “A receipt for the tide.” Choose **Format → Pretty Text** to see how the manuscript stores the link and the emphasis. The triangles are still there.

## Share a manuscript

For the ferry example, send just `Ferry.pretty.txt`. The words, formatting marks, and link destination are all in the manuscript. Pretty Writer™ can keep bookmarks, spelling choices, character names, and recurring terms in separate files. Readers can open the manuscript without those files.

If the manuscript refers to a picture or another document on your computer, include that file too. For example, `● images/Barcelona harbor.jpg ○` tells the program to look for `Barcelona harbor.jpg` in a folder named `images` beside the manuscript. Send the manuscript and the `images` folder together, with the photograph inside the folder.

## Read the specification

Open [Pretty-Text-Format.txt](Pretty-Text-Format.txt) on GitHub. To keep a copy, choose **Download raw file** and open the downloaded `Pretty-Text-Format.txt` in your text editor. In Pretty Writer™, **Help → Pretty Text Format Specification** opens the copy supplied with the editor.

The specification is itself a Pretty Text manuscript. Its 29 worked examples include the five lines above. In a plain text editor, each example begins with a long row of spaced `━` marks and ends with a row of spaced `═` marks. Copy everything between those two lines. Some examples contain another pair of rows. Copy those inner rows too, including the space at the start of each one.

## Attribution and license

Copyright © 2026 Alfredo Llaquet-Alsina. The specification and its examples are licensed under [Creative Commons Attribution 4.0 International](LICENSE). When sharing an adaptation, credit Alfredo Llaquet-Alsina, include the [license link](https://creativecommons.org/licenses/by/4.0/), and identify your changes.

## About the Author

Alfredo Llaquet-Alsina is a BSD enthusiast and a writer. His literary work is freely available at [www.TheCrumbs.org](https://www.thecrumbs.org/).

## Nerd Section

The [full specification](Pretty-Text-Format.txt) gives the rules for reading and writing manuscripts. The examples below explain where a program can change the meaning of a passage by losing as little as a single space.

### Lines and characters

A physical line ends where the writer inserted a line break or where the manuscript ends. A paragraph of ordinary prose occupies one physical line, however many lines it fills on screen. Changing the window width should never change the saved paragraph.

Write new manuscripts in UTF-8 with a line feed at each line break. When reading a manuscript, accept a carriage return alone or followed by a line feed as well. A UTF-8 byte-order mark may appear at the start. The last line may have a line ending. Preserve empty lines, including trailing ones. Outside tables, keep tabs and leading and trailing spaces intact.

### Titles and emphasis

A title starts in the first column of its own line. A main title has a heavy stroke (`━`) at each end. The five levels below it start with one to five light strokes (`─`). Put one ordinary space between strokes and between a stroke and the wording. Only the first of those five levels also ends with a light stroke. That is why the receipt in the ferry example starts with two strokes and ends with a word.

Solid triangles mark **bold** and hollow triangles mark *italics*. Nest the pairs for `◂◃both styles▹▸`. A pair stays within one prose line or one paragraph of a table cell. The double braces around an inline-footnote such as `{{the collector’s note}}` stay visible.

To display a reserved symbol in prose, put a backslash immediately before it. For example, `A\━B` displays as A━B. This rule covers the three horizontal strokes, the four triangles, the two half circles for links, and the two circles for pictures. Other backslashes represent themselves.

### Links to passages

The half circles in `◖the departure notes◗` enclose the words the reader sees. After the closing half circle, put one space and the address in parentheses. The address `#tit2"A receipt for the tide"` identifies a second-level title in the same manuscript. Match the entire title at that level, ignoring capitalization but preserving accents, spaces, and punctuation.

A paragraph address such as `#p"the clock"` matches whole words at the beginning of a paragraph. Ignore capitalization, emphasis marks, line wrapping, and automatic list numbers. If several passages match, the link opens the first. Append `[2]` to select the second.

Suppose `ADoc.pretty.txt` has two second-level headings called “Notes.” The address `otherdocs/ADoc.pretty.txt#tit2"Notes"[2]` selects the second one. Look for the `otherdocs` folder beside the manuscript that contains the link.

### Pictures and text flow

The manuscript gives a picture’s filename or web address. In `● (320x180,>,~) images/Barcelona harbor.jpg ○`, the writer requests a picture 320 pixels wide and 180 pixels high. The `>` puts the picture on the right and the `~` lets the words wrap beside it. With no options, a picture sits on the left on its own displayed line and shrinks proportionally if necessary to fit. Preserve the address even when the picture is unavailable.

### Table widths and spaces

Measure a table in display columns. In the row `│ Name │ Port │`, the words take eight columns. Four spaces and three vertical borders bring the total to 15. A wide character can occupy two columns, while an accent added to the preceding letter can take no extra space.

The spaces beside each cell carry information. A no-break space (U+00A0) in the left padding starts a new paragraph. A figure space (U+2007) there joins the text directly to the fragment above. In the right padding, a figure space preserves a separating space across a line break. Replacing these characters with ordinary spaces can change the wording while leaving the grid looking exactly the same.

### Dividers and fixed-width blocks

A divider fills a line with 100 identical strokes (`─`, `━`, or `═`) and no spaces. A fixed-width block encloses text that a program displays exactly as written, such as a code sample. Each boundary starts with an ordinary space and contains exactly 100 Unicode code points. A code point identifies a character. For example, `━` counts once even though UTF-8 stores it in three bytes.

A plain opening repeats a space and a heavy stroke (`━`) 50 times. A closing repeats a space and a double stroke (`═`) 50 times. For a block labeled `[C++]`, the opening bracket occupies column three. The [specification](Pretty-Text-Format.txt) shows how to fill the remaining positions. When the language name takes all 95 permitted code points, only the final heavy stroke fits after the closing bracket.

An example may itself contain a complete block. Pair each closing line with the most recent unmatched opening. Display and copy everything between the outer boundaries literally, including the inner boundaries. That rule lets the specification demonstrate a block without losing the very marks it explains.

A lone opening or closing line inside an example could change the pairing. In that case, a line such as `@block-lines=1` immediately before the opening tells the reader to take exactly one line as the body. Accept the count only when a valid opening follows and the closing line falls exactly where the count predicts. Otherwise the count line is ordinary text.

### Test a program that reads Pretty Text

Start with the ferry manuscript. Check the three title levels, both kinds of emphasis, and the link destination. Then open the specification and find the fruit list followed by two blocks inside the same example. Copy the entire example from the formatted view and paste it into a plain text editor. Both inner pairs of boundaries, every backslash, and all four blank lines should survive, including the blank line at the end.

To check table handling, copy the grid under “Two paragraphs in one cell” into a new manuscript. When the program displays that manuscript, “next” should begin a new paragraph in the same cell as “first.” In the specification itself, the grid is inside a fixed-width block, so its borders and spaces must remain literal.

An earlier [check in Pretty Writer™](BETTER_AGENTS.md#decisions-and-change-history) covered 323 displayed paragraphs, both links in the publication section, and the exact text copied from all 29 examples in Writing View and Help. Those checks describe one implementation. The [specification](Pretty-Text-Format.txt) defines what every reader should do.
