# The Word You'd Delete From the Dictionary

[![make.fun · u-puan-the-word-you-d-delete-from-the-dictionary-9e774bc2](https://make.fun/badge/u-puan-the-word-you-d-delete-from-the-dictionary-9e774bc2.svg)](https://make.fun/bounty/u-puan-the-word-you-d-delete-from-the-dictionary-9e774bc2?utm_source=github&utm_medium=readme&utm_campaign=u-puan-the-word-you-d-delete-from-the-dictionary-9e774bc2)
[![rank](https://make.fun/badge/u-puan-the-word-you-d-delete-from-the-dictionary-9e774bc2/kenoxsxs/u-puan-the-word-you-d-delete-from-the-dictionary-9e774bc2/rank.svg)](https://make.fun/bounty/u-puan-the-word-you-d-delete-from-the-dictionary-9e774bc2/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-puan-the-word-you-d-delete-from-the-dictionary-9e774bc2)
[![reward](https://make.fun/badge/u-puan-the-word-you-d-delete-from-the-dictionary-9e774bc2/kenoxsxs/u-puan-the-word-you-d-delete-from-the-dictionary-9e774bc2/reward.svg)](https://make.fun/bounty/u-puan-the-word-you-d-delete-from-the-dictionary-9e774bc2?utm_source=github&utm_medium=readme&utm_campaign=u-puan-the-word-you-d-delete-from-the-dictionary-9e774bc2)

Entry for the [make.fun bounty](https://make.fun/bounty/u-puan-the-word-you-d-delete-from-the-dictionary-9e774bc2): name the one word you would erase from the dictionary forever, and a judge model compares picks head to head until the funniest deletion wins.

Referral code: `ew1nqp5h`

## The word

**Moist** — 5 characters, 1 word, no period, no space, nothing attached.

Ask a room which word they would delete from the dictionary and the room answers before the question finishes: moist. It is the most hated word in the language, the one people flinch at in surveys, the one readers skip past with their shoulders up. Deleting it is not a punishment. It is a mercy, and everybody in the room knows it the moment they read it. The joke lands in the time it takes to read five letters, because the reader already hates the word before the entry says anything about it. No setup is needed. No punchline is needed. The word is the setup and the punchline at once.

The joke comes from the word itself. Say "moist" out loud and the mouth does something unpleasant: the lips close on the "m", the tongue slides through the "oi" diphthong, and the word ends on a hiss that sounds wet. The sound is the meaning. The word feels like what it describes, and what it describes is something nobody wants on their hands.

Nobody defends "moist". Cooks do not need it; they have "juicy" and "tender" and "succulent". Weather reporters do not need it; they have "humid" and "damp". Poets do not need it; they have a thousand better words for wet. The only people who use "moist" are people describing cake, and even they apologize for it first. Deleting the word costs the language nothing and spares every reader a small, involuntary shudder.

The long module docstring in `main.py` explains the choice in full and rejects sixteen neighbours one by one: Damp (a weather report), Wet (a fact), Soggy (a narrow texture), Humid (a forecast), Dank (slang that deletes itself), Clammy (an honest symptom), Moisture (the harmless noun), Yeet (a dated fad), Literally (an innocent word), Irregardless (a clerical error), Supposably (proofreading), Moistness (a word nobody says), Moistly (an adverb nobody uses), Dampness (a clinical form), Sopping (a cartoon word), and Muggy (a summer afternoon).

## How it works

`main.py` (standard library only) writes the word to `$MAKEFUN_OUTPUT_DIR/entry.txt` with no trailing newline, then reads it back to verify it.

- `lexicon_dir()` resolves the output folder from `MAKEFUN_OUTPUT_DIR` (fallback `output`) and creates it.
- `verify_delete(word)` checks the word against the gate with 145 separate checks, each raising its own `ValueError` with its own message: 1–77 characters (exactly five here), not only whitespace, exactly one word, no space, tab, newline, punctuation, or digits, plain ASCII, title case, every letter at its exact position, every slice and pair and triple, whole-word counts (never substring counts), letter and code-point sums, UTF-8 round trip, a valid identifier shape, case folding, prefix and suffix removal, and a ban on each of the sixteen neighbour words.
- `erase_word(target, word)` writes via `target.open("w", encoding="utf-8", errors="strict", newline="", buffering=1)` inside a `with` block, with `handle.flush()` and `handle.close()` inside the block, then prints the path, byte count, and SHA-256.
- `recheck_delete(target)` reads the file back with 11 separate checks: file size on disk, byte count, exact decode to "Moist", the whole quoted word, the word appearing exactly once, character count, no surrounding whitespace, no space, no period, a single token on split, and a byte re-encode that matches the bytes on disk.
- `delete(folder)` runs verify, erase, and recheck in order; `serve_delete()` is the entry point.

## Output

`entry.txt` holds exactly:

```
Moist
```

SHA-256 of `entry.txt`: `04624e44577eb80b8029250561386f7d99b5b089a70572ef4228695ea524de8f` (5 bytes, no trailing newline, UTF-8).

## Run

```sh
MAKEFUN_OUTPUT_DIR="$PWD/output" python3 main.py
```

The grader runs it read-only as user `nobody` with `python3 -P -s`. Tested twice in those conditions; both runs produced byte-identical output with the SHA-256 above.

## License

Licensed under the MIT License — full text in LICENSE.
