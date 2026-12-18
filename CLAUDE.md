# Project rules for Claude

## What this is

WordPressAttack is a Python 3 project that documents, for educational purposes only, how a WordPress
site can be attacked, and ships a brute force password list generator. There is no package and no
build step. `README.md` holds the writeup and the disclaimer.

- `WordPressAttackPasswordGenerate.py`: the whole program. `createPasswordList` writes every
  combination of a fixed character set at length 15 to `passwords.txt` using
  `itertools.combinations_with_replacement`.
- `requirements.txt` is empty, the script uses the standard library only.

## Running it

```bash
python WordPressAttackPasswordGenerate.py
```

## Known quirks

- **This is a demonstration, not a tool to point at a real site.** Keep the disclaimer in `README.md`
  intact. The actual brute forcing is explicitly left to the third party WPForce project, this
  repository only generates a word list.
- **The generator is effectively unbounded.** Length 15 over that character set never finishes in
  practice, the point is the method, not a complete run. Do not "optimise" it into something that
  does finish.

## Releasing

1. Make the change.
2. Add an entry at the top of `Changelog.md` in the existing format:
   `* **Version 1.0.2.0 (2026-12-18)** : Short description.`
3. Commit that.
4. Tag the commit with the plain version number, no `v` prefix (`1.0.2`, `1.0.1`, ...). The existing
   tags are lightweight tags, create new ones the same way.
5. Push the commits and the tag.

## Git

- **Never amend a commit.** No `git commit --amend`, not for a typo in the message, not to add a
  forgotten file, not even when the commit is still local. Write a follow-up commit instead. The
  release tags sit on exact commits, so rewriting history moves the ground under a tag. Keep the
  history append-only.

## Writing style

- Commit messages are written **in English only**: short, precise subject line, explanatory body
  when needed.
- Code comments and comments in project or configuration files are **English**, regardless of the
  language used in the conversation.
- **No em dashes or en dashes**, neither in prose, commit messages, code comments nor documentation.
  Use a regular hyphen, comma, colon, parentheses or a separate sentence.
- German texts (documentation, chat replies) always use real umlauts and ß, never ASCII
  transliterations such as `ae`, `oe`, `ue` or `ss`. Identifiers, file names and configuration keys
  stay unchanged where umlauts are technically undesirable.
