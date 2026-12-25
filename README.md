# ScalarChompReceipt

[配布ZIPをダウンロード](./ScalarChompReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


A local YAML multiline-string audit and selective value-restoration CLI. Investigate changes in configuration messages, report templates, instructions, and other literal text after a formatter or hand edit. A harmless-looking change from literal to folded style can convert a newline into a space. A chomp indicator can remove or retain terminal linefeeds. Changing indentation can preserve or change the actual string. A textual diff does not separate those cases.

ScalarChompReceipt matches block scalars by exact mapping path, compares decoded strings, identifies first differing codepoint and trailing-linefeed-only changes, and records both raw source spans and decoded SHA-256. If desired, it restores the *old decoded string* into the candidate YAML at explicitly selected block paths, while preserving everything outside the selected candidate source spans. No formatter is run on the whole file.

## Usage

Python 3.10+ and PyYAML 6 with its LibYAML C extension available. Tested with 6.0.2 and 6.0.3. The app performs no network requests and requires no paid service. PyYAML is a free dependency; obtain it from the official source if not already present.

Audit only:

~~~sh
python scalar_chomp_receipt.py examples/fold/before.yaml examples/fold/after.yaml > receipt.json
~~~

Selective restoration to a **new** path:

~~~sh
python scalar_chomp_receipt.py examples/selective/before.yaml examples/selective/after.yaml \
  --restore /x --output restored.yaml > receipt.json
~~~

The examples intentionally return 2 for review, even when restoration is ready. The input files are untouched. The new file has the candidate's value at every unselected path, not the old file's values. Repeat --restore to select more paths, for example /group/message, a slash-delimited path of ordinary mapping keys. Select both only if both old values are wanted. No output is written if any selected path lacks a block scalar in either version, or if the entire proposed document cannot be validated. Duplicate selections and an existing output path are refused.

Exit status:
- 0: audit contains no block-scalar findings; a valid requested output may also have been written
- 2: audit contains findings (including presentation-only changes); check restoration.status for ready if requested
- 3: valid inputs, but requested restoration withheld; JSON report, no output file
- 1: malformed/unsupported input, I/O or request error; stderr and no normal report. Argument parsing errors can also return 2 without JSON.

Reports contain the full decoded text of block scalars. Keep them local; do not use secret-bearing documents unless you deliberately intend to store their contents in the local report. The app neither executes nor interprets the text as a command, template, or application instruction.

## Evidence and output

The receipt covers paths that are block scalars in either document. The user can distinguish missing/new path, kind transition, literal/folded change, strip/clip/keep change, explicit indentation indicator change, and raw scalar token change from an actual decoded value change. A presentation_only finding explicitly means equal block string in both documents; it does not mean the rest of the YAML is equal. The raw source span has character and UTF-8 byte start/end (half-open), 1-based header line, header text, content line count, chomp mode, source hash, exact value, value hash, codepoint count, LF count and number of trailing LFs. A first difference is a zero-based codepoint index and one character or null for the exhausted string.

For an explicitly selected changed path, write a literal block with explicit two-space indentation relative to the mapping key, using strip when the restored value has no terminal LF and keep when it has one or more. The candidate's header suffix (spacing and optional comment) and LF/CRLF convention remain. Blank lines that are inside the YAML parser's selected scalar token are considered part of the editable span and may change. All bytes outside these spans, including mapping key order, neighbouring unselected values and their comments, remain the candidate's bytes. Equal selected values produce no splice. Restoration reports selected paths, exact old candidate span coordinates, replacement hash/length, and new file hash.

Before writing, the complete output is parsed by both PyYAML SafeLoader and CSafeLoader. The node graph, map key order, scalar style/tag/value, and reconstructed native typed tree must match the candidate except for the approved selected scalar changes. Any parse/shape/semantic mismatch withholds the whole output. This is a bounded native-consumer check, not a complete semantic claim for all YAML applications.

The included synthetic examples and actual CLI receipts:
- fold: literal vs folded newline-to-space
- chomp: multiple terminal LFs lost
- indent: more-indented content, nested mapping, CRLF candidate
- presentation: equal decoded strings written differently (no-op repair)
- selective: restore one path while retaining a deliberate new value at another
- empty: all-empty keep vs clip
- eof: unterminated final line and Unicode
- withheld: one of two selected paths is no longer a block scalar; no output

## Bounded support

One UTF-8 document, optional ordinary document markers, uniform LF or CRLF, nonempty ordinary block mapping at the root, nested block mappings, ordinary implicit plain keys matching [A-Za-z_][A-Za-z0-9_.-]{0,99} and resolving as strings. A block value's header must be on its key's line. Selected values must be string block scalars on both sides. Other leaves can be ordinary string, finite float, integer, bool, or null. PyYAML's default implicit typing is not guaranteed to match YAML 1.2 Core; the app compares pure/C native tags and values, and refuses unsupported/ambiguous key types. No aliases, anchors, merges, explicit tags, directives, sequences, flow collections, duplicate keys, complex keys, timestamp values, nonfinite numbers, BOM, mixed/other line breaks, or unsupported controls. Limits: 1 MiB per input and candidate, 5,000 nodes, 32 mapping levels, bounded token count. No generic YAML repair, application interpretation, or whole-document old/new semantic comparison. Quote-style/plain scalar changes outside the block scope are not audited; their candidate semantics are checked only when producing an output.

## Difference from existing tools

YAML 1.2.2 specifies block scalar style, indentation indicator and chomping in §8.1.1–8.1.3. PyYAML provides both parser/emitter implementations; its safe loaders reconstruct values, and standard dumps may change formatting. Google yamlfmt issues #136 and #153 document surprising block-scalar presentation changes involving trailing whitespace and folded handling; these are evidence of workflow friction, not a claim that the current formatter necessarily changes decoded values. This tool does not compete as a formatter: it provides a before/after decoded-value receipt, per-path explicit selective restoration and whole-candidate native validation, preserving all bytes outside selected spans. Existing portfolio KeyQuay concerns YAML implicit mapping-key collisions; MergeHarbor concerns merges; this work excludes both. GitHub portfolio YAML keyword search returned those two repositories, with no exact match; broader market novelty or demand is not established.

Primary references:
- [YAML 1.2.2 §8.1](https://yaml.org/spec/1.2.2/#81-block-scalar-styles)
- [PyYAML documentation](https://pyyaml.org/wiki/PyYAMLDocumentation)
- [PyYAML 6.0.3 scanner source](https://github.com/yaml/pyyaml/blob/6.0.3/lib/yaml/scanner.py)
- [yamlfmt #136](https://github.com/google/yamlfmt/issues/136) and [#153](https://github.com/google/yamlfmt/issues/153)

## Verify

~~~sh
python -B tests/fixtures.py
python -B tests/oracle.py
python -B tests/exhaustive.py
python -B tests/guards.py
~~~

The independent oracle uses generated logical line sequences and the specification's folding/chomping rules, not the parser or restoration implementation. For paired documents it constructs known source ranges independently, compares native parsed values, verifies exact byte-splice reconstruction, and checks selected/nonselected native values and full output in both consumers. The exhaustive test enumerates all zero-to-three-line sequences over five classes (empty, plain, more-indented, tab-prefixed, whitespace-only) crossed with both styles, all chomping settings, terminated/unterminated EOF and varying fixed indentation/newline convention. Actual CLI examples and refusal conditions are tested. All fixtures are artificial. Recorded reports are under verification/, for Python 3.12.16/PyYAML 6.0.3 and Python 3.13.5/PyYAML 6.0.2 with C extensions. Other YAML parsers, OS devices, unsupported constructs, downstream application behavior and market demand remain unverified.

MIT license.
