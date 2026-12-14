# Word Frequency Sprint

[![make.fun](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)
[![rank](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/bigmaster959-new/word-freq/rank.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)
[![reward](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/bigmaster959-new/word-freq/reward.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)

Entry for the make.fun "Fastest Top-10 Word Frequency Sprint in Node"
bounty. `main.ts` (plain JavaScript, run as `node main.ts`) reads the one
file in `/input` (or `$MAKEFUN_INPUT_DIR`) and writes the ten most
frequent words to `/output` (or `$MAKEFUN_OUTPUT_DIR`), one
`word count` line each: highest count first, ties in ascending byte
order, a word that begins another coming first.

How it is fast:

- One pass over the raw bytes; no string is allocated per word
  occurrence and there is no regular expression.
- Words are counted in a hand-rolled open-addressing hash table keyed by
  a base-27 packing of the word. For words of up to 6 letters that
  packing is exact, so hash equality proves word equality; longer words
  are verified byte by byte on a hash+length match, so hash collisions
  (including the classic 32-bit hashes) never merge distinct words, and
  words thousands of letters long are handled.
- Words of up to three letters index a direct count array by their
  packed hash, skipping the table entirely.
- The table starts small enough to stay cache-resident and doubles at
  load factor 0.7, rehashing only occupied slots; the top-10 selection
  then scans only the distinct words and rejects most of them with a
  single count comparison against the current 10th entry.

Verified against the kit's public examples (4/4 via `grade-local`) and
against a naive reference implementation on randomized and edge-case
inputs: empty and whitespace-only text, mixed tabs/CR/LF/CRLF runs, no
trailing whitespace, prefix ties at the 10th place, the word
`constructor`, counts past 131,000, and 3,000-letter words sharing a
2,999-letter prefix.
