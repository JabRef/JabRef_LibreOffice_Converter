# JabRef LibreOffice Converter

A LibreOffice extension that converts JabRef references to plain text code and vice versa
so that you can use your references with Microsoft Word and other word processors.

**Version 3.0.** Requires LibreOffice Writer and a JabRef build using the reference
format described under [Supported citation formats](#supported-citation-formats).

## What it does

- Convert references created by JabRef into portable `\cite[metadata]{key}` text code,
  preserving citation keys, citation types, grouped citations, and page locators.
- Convert that text code back to JabRef references in LibreOffice, ready for JabRef
  to refresh the citations and bibliography in your chosen style.
- Add references using simple `\cite{key}` text while working in another word processor,
  without a live connection between JabRef and LibreOffice.

## How to use

1. Download `JabRefConverter.oxt` and install it through LibreOffice's Extension Manager.
2. Restart LibreOffice.
3. Open a **copy** of your manuscript in LibreOffice Writer.
4. Click the JabRef converter icon in the toolbar.
5. Choose **References to text** or **Text to references**, as described below.

### Convert to text code

1. In a manuscript containing JabRef references, choose **References to text**.
2. Each supported reference becomes a text token, for example:

   ```text
   \cite[NORMAL;opaque-Id_7;-]{Doe2024}
   ```

3. Save a copy in the format needed by your other word processor, such as DOCX.
4. Edit the manuscript in Microsoft Word or another word processor, keeping the
   citation tokens intact. You can also add citations as described below.

### Convert text code back to JabRef references

1. Open the edited manuscript in LibreOffice Writer.
2. Click the converter icon and choose **Text to references**.
3. Refresh the citations and bibliography using JabRef and your chosen citation style.

Restored references initially display their citation keys. JabRef performs the
entry lookup and final formatting.

### Add references without a LibreOffice connection

Write `\cite{Doe2024}` directly in your manuscript, or copy it from JabRef using
**Copy citation key with configured cite command**. The default shortcut is
<kbd>Ctrl</kbd> + <kbd>K</kbd> (<kbd>Cmd</kbd> + <kbd>K</kbd> on macOS); configure the
cite command as `\cite{key1,key2}`. Paste the result into your word processor.

You can cite multiple entries together, for example `\cite{Doe2024,李2025}`, with
no spaces around the comma. When you return to Writer, **Text to references**
creates a normal citation group with a new document-unique ID. Refresh it with JabRef.

## Supported citation formats

JabRef reference names use this format, independently of the citation style:

```text
JABREF_<key>[, JABREF_<key2>...] <TYPE> <uid>
JABREF_Doe2024, JABREF_李2025 IN_TEXT opaque-Id_7
```

Keys are nonempty Unicode text without whitespace or commas. Each key has a
`JABREF_` prefix, and grouped keys are separated by comma plus one ASCII space.
`TYPE` is `NORMAL`, `IN_TEXT`, `EMPTY`, `NOPAR`, `AUTHOR_ONLY`, or `YEAR_ONLY`.
IDs are nonempty and contain ASCII letters, digits, `_`, or `-`. Case and spacing must match exactly.

The converter exports citations with their type, ID, and one page slot per key:

```text
\cite[IN_TEXT;group_8;=pp. 12–14;-]{Doe2024,李2025}
```

- `-` means no page property; `=value` preserves its text; `=` preserves an empty value.
- Group order and repeated keys are preserved, each with its own page slot.
- For manually added citations, metadata is optional: `\cite{key}` creates a `NORMAL`
  citation, and `\cite[AUTHOR_ONLY]{key}` specifies a type. An omitted or empty ID
  requests a fresh ID. Omitted page slots reuse document metadata for a supplied ID.
- Existing IDs are preserved where possible. Pasted citations with duplicate or
  conflicting IDs receive new IDs and keep their own page slots.

Escape literal backslashes, braces, brackets, semicolons, and commas inside tokens
with a backslash: `\\`, `\{`, `\}`, `\[`, `\]`, `\;`, `\,`. Page values also accept
`\n`, `\r`, and `\t`. For example, a key `α{β}\[x];<tag>` and page text
`p. 2; [3], appendix\A` are represented as:

```text
\cite[NORMAL;escaped_1;=p. 2\; \[3\]\, appendix\\A]{α\{β\}\\\[x\]\;<tag>}
```

## Safety

- Keep a backup and test a copy before using the converter in a collaborative workflow.
- Conversion covers body text, table cells, and footnotes, independently of selection.
- Unsupported reference marks and invalid tokens remain intact. After malformed
  `\cite` input, the rest of that paragraph is skipped; correct it and run again.
- Tokens must fit within one Writer paragraph. Overlapping reference ranges and
  incompatible page properties are skipped to protect existing content.
- Text/reference changes form one undo step. Page-metadata changes are not undoable.
- The track-changes setting is restored after conversion; conversions are not recorded
  as tracked changes. If an error stops conversion, review the document before saving,
  as earlier conversions may remain.

## Build and tests

Build the extension and check that its packaged files match the sources with Python 3:

```sh
python tools/build_extension.py
python -m unittest discover -s tests -p test_package.py -v
```

The build replaces `JabRefConverter.oxt`; rerun it after changing packaged files.
Run the converter integration tests with a Python runtime that can `import uno`,
such as LibreOffice's bundled Python on Windows:

```sh
/path/to/libreoffice/python tests/test_converter.py --soffice /path/to/libreoffice/soffice
```

These tests run the shipped Basic code in isolated LibreOffice documents, including
both conversion directions and a DOCX save/reopen cycle. Test Microsoft Word editing
and the final JabRef citation refresh manually with your intended citation style.
