---
name: write-technical-markdown
description: Write or revise Markdown references for Windows command line arguments of TrackMania, ManiaPlanet, and other game executables documented in this repository. Use for argument syntax and game behavior.
---

# Write command line references

Write for someone launching the game from Windows Command Prompt or a batch file. Put what the argument does first, then the conditions and exceptions. Use plain English, short paragraphs, and natural contractions. Keep exact argument names, casing, values, and paths in inline code.

## Match shared behavior

- Read [ManiaPlanet4.md](../../../ManiaPlanet4.md) as the internal baseline. Compare its relevant sections with evidence from the target executable. A matching argument name doesn't establish matching behavior.
- When the behavior matches, reuse the exact wording and applicable chapter and subsection headings. Keep shared chapters in the same relative order. If only part matches, copy just the matching lines and write the target's differences next to them. For example, reuse the first-occurrence rule verbatim if verified, but describe case sensitivity and bare arguments separately if they differ.
- Omit chapters that don't apply. Don't inherit arguments, defaults, side effects, evidence qualifiers, or source addresses that aren't supported for the target. For a chapter with a broader title than the target supports, keep the applicable subsection or use a narrower title.
- Each reference must stand on its own. Don't link to, name, or send readers to another game reference in the document. Repeat shared details where they're needed, use links to sections within the same document, and cite evidence for the target executable.

## Structure

- Open with **Game name command line arguments** and a short scope note. Name the executable and the build or architecture if known and relevant. State whether the findings come from code, runtime tests, or both.
- Use a linked contents list and a **Quick reference** table when they aid lookup. Group rows by task on broad pages, or list individual arguments for a short inventory. Make every contents and quick-reference link point to a heading that exists in the same file.
- In **Syntax**, show a `bat` example with the target executable and its actual argument syntax. Explain name matching, separators, quoting, repeated and unknown arguments, and how bare paths or URLs are handled where verified. Under **Types**, distinguish presence checks from switches and valued arguments, including what happens with missing, empty, or false values.
- Group the details by task. Use tables for short entries and headings with exact syntax (such as `/file=<path>`) for behavior that needs more room. Use numbered lists when order or priority matters. For path arguments, say what relative paths are resolved against when known.
- Don't include a standalone **Examples** section. Put any command that clarifies usage in **Syntax** or under the relevant argument, using a `bat` fence, placeholders for credentials, and a note if it wasn't run.
- Use **Open questions** for concrete unknowns and **Where this comes from** for target-specific evidence and coverage limits when useful.

## Describe behavior precisely

- Describe observable results: what opens, what is skipped, what gets written or overwritten, whether the game exits, and what the exit code means when known.
- Distinguish what the code directly shows, what was tested, and what's inferred. If a reference needs recurring inline qualifiers, define them once. Use *(inferred)* for an interpretation, *(no reader found)* when a stored value had no reader in the search, and *(not traced)* when the value is read but its downstream effect wasn't followed. Say what was searched rather than turning a negative finding into "unused" or "has no effect."
- Use bold for consequences readers can miss. Put a warning next to the relevant option, not only in a general note. Use GitHub alerts for consequential side effects when the renderer supports them. State what changes and what the reader can do, for example: "**The input file is overwritten.** Use a copy."
- Cite the relevant code, symbol, test, or observation when the evidence matters. Note what the method couldn't cover. Don't claim that findings or example commands were tested unless they were.

Before finishing, check that shared passages match the baseline verbatim, all navigation stays within the document, and the summary, examples, and warnings agree with the target's evidence.
