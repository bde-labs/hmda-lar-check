# hmda-lar-check

Catch common format errors in a HMDA LAR file on your own machine before you upload it to the HMDA Platform.

[![Checks](https://github.com/bde-labs/hmda-lar-check/actions/workflows/checks.yml/badge.svg)](https://github.com/bde-labs/hmda-lar-check/actions/workflows/checks.yml) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue) ![Zero Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen) ![MIT License](https://img.shields.io/badge/license-MIT-green)

`hmda-lar-check` reads a pipe-delimited Loan/Application Register file (one transmittal sheet row, then LAR rows). It runs a small set of 2026 FIG edits offline and prints one line for each finding.

> **Use invented data only.** This offline tool is a format pre-check only. The official HMDA Platform remains the authority. It targets the 2026 FIG only.

## Quickstart

```sh
# Run once, without an install
uvx --from git+https://github.com/bde-labs/hmda-lar-check hmda-lar-check LAR.txt

# Or install the command
pipx install git+https://github.com/bde-labs/hmda-lar-check

# Or run from a clone
git clone https://github.com/bde-labs/hmda-lar-check.git && cd hmda-lar-check
python3 -B -m hmda_lar_check samples/clean.txt
bash check   # unit tests plus the sample files
```

### Example output

A clean file:

```console
$ python3 -B -m hmda_lar_check samples/clean.txt
summary: 0 failures, 0 warnings (5 rows)
$ echo $?
0
```

A file with errors:

```console
$ python3 -B -m hmda_lar_check samples/bad.txt
samples/bad.txt: row 1: S304: entry count is 9 but the file has 14 LAR rows
samples/bad.txt: row 3: S306: ULI (field 3) repeats row 2; both have Action Taken 1
samples/bad.txt: row 4: S301: LEI (field 2) differs from the transmittal sheet LEI
samples/bad.txt: row 4: LEI-CHECKDIGIT: LEI (field 2) fails the ISO 17442 check digit
samples/bad.txt: row 5: V600: LEI (field 2) is not 20 alphanumeric characters
samples/bad.txt: row 6: V608: ULI (field 3) fails the check digit
samples/bad.txt: row 7: V609: NULI (field 3) is NA, Exempt or 1111
...
samples/bad.txt: row 12: V619: Action Taken Date is not in calendar year 2026
samples/bad.txt: row 14: V619: Action Taken Date (field 12) is not a real YYYYMMDD date
samples/bad.txt: row 15: field-count: expected 110 fields, found 3
summary: 16 failures, 1 warnings (15 rows)
$ echo $?
1
```

## Usage

```sh
hmda-lar-check [--strict-lei] FILE
# from a clone, without an install:
python3 -B -m hmda_lar_check [--strict-lei] FILE
```

| Option | Effect |
| --- | --- |
| `--strict-lei` | Treat LEI check-digit warnings as failures (exit 1). |

| Exit code | Meaning |
| --- | --- |
| `0` | No failures. Warnings are allowed unless `--strict-lei` is set. |
| `1` | One or more failures, or LEI warnings with `--strict-lei`. |
| `2` | Input or command error (for example: no FILE, two FILEs, an unknown option, an unreadable file, or a file with no rows). |

## Edits

The rule assigned to each edit ID and the de-duplication of LEI-CHECKDIGIT are this tool's own choices.

| Edit ID | What this tool checks |
| --- | --- |
| `S300` | Record identifiers. |
| `field-count` | Row length. |
| `S304` | Entry count. |
| `V600` | LEI form. |
| `S301` | LEI agreement. |
| `LEI-CHECKDIGIT` | The LEI check digit, once for matching LEIs. |
| `V608` | Identifier form and ULI check digit. |
| `V609` | Reserved NULIs. |
| `S306` | Repeated originated ULIs. |
| `V610` | Application dates. |
| `V619` | The calendar year and action dates. |

## Limits

- Use invented data only. Do not put real borrower data in this tool or in issues.
- This is a format pre-check only. The official HMDA Platform remains the authority.
- It targets the 2026 FIG only. Every other FIG edit is out of scope.
- References: the [2026 FIG](https://ffiec.cfpb.gov/documentation/fig/2026/overview) and [Regulation C Appendix C](https://www.ecfr.gov/current/title-12/chapter-X/part-1003/appendix-Appendix%20C%20to%20Part%201003).

## Contributing

- Report bugs and request edits: https://github.com/bde-labs/hmda-lar-check/issues
- Ask questions and share ideas: https://github.com/bde-labs/hmda-lar-check/discussions
