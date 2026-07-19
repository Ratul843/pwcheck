# pwcheck — Password Strength Checker CLI

A command-line tool that audits password strength using entropy estimation,
character-composition analysis, pattern detection, and (optionally) live
breach data from Have I Been Pwned.

## Features

- **Entropy estimation** — Shannon entropy based on detected character classes.
- **Composition checks** — length, uppercase/lowercase/digit/symbol variety.
- **Pattern detection** — sequential runs (`abcd`, `1234`), repeated characters
  (`aaaa`), and common keyboard walks (`qwerty`, `zxcvbn`).
- **Common-password matching** — built-in sample list, plus support for a
  custom wordlist / breach file via `-w`.
- **Have I Been Pwned integration** — optional `--check-hibp` flag using the
  [k-anonymity model](https://haveibeenpwned.com/API/v3#PwnedPasswords): only
  the first 5 characters of the password's SHA-1 hash are ever sent over the
  network. The full password and full hash never leave your machine.
- **Batch mode** — check every line of a password file at once.
- **CI-friendly** — exits non-zero if password(s) fall below `--min-score`.

## Usage

```bash
python pwcheck.py                          # interactive, hidden input
python pwcheck.py -p "MyP@ssw0rd"          # check a single password
python pwcheck.py -f passwords.txt         # batch-check a file
python pwcheck.py -p "..." --check-hibp    # cross-check against HIBP breach data
python pwcheck.py -w rockyou.txt -f passwords.txt   # cross-check vs a local wordlist
python pwcheck.py --min-score 4 -p "..."   # require top score to pass (exit 0)
```

Run `python pwcheck.py -h` for the full option list.

## Scoring

Passwords are scored 0–4 (Very Weak → Very Strong) based on length, character
diversity, and estimated entropy. Any of the following forces the score to 0
regardless of entropy:

- Matches a known common password
- Matches an entry in a supplied wordlist
- Found in the Have I Been Pwned breach corpus (when `--check-hibp` is used)

Sequential runs and repeated-character patterns cap the score at 1 even if
entropy would otherwise be high, since these patterns are trivially guessable.

## Methodology notes

- Entropy is estimated assuming a **uniform** draw from the detected
  character pool (`length × log2(pool_size)`). This is a standard
  approximation, not a measure of true randomness — a password built from
  dictionary words will show inflated entropy under this model, which is why
  pattern and common-password checks exist as separate, overriding signals.
- The built-in common-password list is a small illustrative sample (~30
  entries), not a substitute for a real breach corpus. For meaningful local
  auditing, supply a full list (e.g. SecLists' `rockyou.txt`) via `-w`.
- The HIBP check requires network access and queries a third-party API. It's
  optional and off by default.

## Running the tests

```bash
pip install pytest
pytest -v
```

The test suite covers entropy/charset calculations, pattern detection, common
password matching, wordlist loading, end-to-end scoring, and the HIBP lookup
(network calls are mocked — no real requests are made during tests).

## Limitations

- This is an educational/portfolio tool, not a production breach-detection
  system. The built-in common-password list is intentionally small.
- Entropy estimation is a simplification; it does not account for
  dictionary-based cracking speed, targeted guessing, or password reuse
  across services.
