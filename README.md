# Pretty Text v2

Created and directed by **Alfredo Llaquet-Alsina**. Implemented by **ChatGPT**.

Pretty Text v2 is a file format for manuscripts. A UTF-8 text file holds the words and the characters that mark titles, emphasis, links, images, tables, and fixed-width blocks. You can read the entire manuscript in an ordinary text editor. A program that understands the formatting marks can also display the text as formatted prose.

[Read the complete Pretty Text v2 specification](Pretty-Text-Format.txt). To read it offline, open that file on GitHub, choose **Download raw file**, and open the downloaded `Pretty-Text-Format.txt` in your text editor.

## Try a manuscript

Paste these two lines into a new document in an ordinary text editor. Save the document as `Ferry.pretty.txt` using UTF-8 encoding.

~~~text
━ The ferry ━
“Keep ◂one▸ ticket for the ◃piano▹.”
~~~

The bars mark the title. The solid triangles make “one” bold, and the hollow triangles put “piano” in italics. Open the saved manuscript in [Pretty Writer™](https://github.com/AlfredoLlaquet/prettywriterapp/tree/development), for example, and its Writing View displays those styles. Any program can implement the standard.

## Attribution and license

Copyright © 2026 Alfredo Llaquet-Alsina. The specification and its examples are licensed under [Creative Commons Attribution 4.0 International](LICENSE). When sharing an adaptation, credit Alfredo Llaquet-Alsina, include the license link, and identify your changes.

## About the Author

Alfredo Llaquet-Alsina is a BSD enthusiast and a writer. His literary work is freely available at [www.TheCrumbs.org](https://www.thecrumbs.org/).

## Nerd Section

The specification defines line endings, Unicode formatting characters, literal backslashes and reserved characters, links to titles and paragraphs, local and remote image references, and the spacing of tables and fixed-width blocks. Table widths use display columns. Each block boundary occupies exactly 100 Unicode code points and begins with an ordinary space. A body-line count can distinguish a literal boundary in an example from the end of the enclosing block. The worked examples preserve their source characters when copied, including backslashes, inner boundaries, and the leading spaces on language openings. For implementation or interoperability work, use the [complete specification](Pretty-Text-Format.txt).
