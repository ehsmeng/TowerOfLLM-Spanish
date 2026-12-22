# TowerOfLLM — Spanish

This is an experiment by Marcus Engene to solve his own problem: learning
languages efficiently.

The most common Spanish word forms, taught one at a time in frequency order,
each with short example sentences, English translations, grammar notes and an
audio file. Every sentence uses only words you have already met (an "n+1"
course), so you can read and listen from the first page. The course teaches
the Spanish of Spain.

> **Status: in progress.** The first 250 words have their entries, book
> and audio. The word list ([`json/words.json`](json/words.json)) already
> ranks 5,000 forms in learning order.

- **Book:** `first 250 spanish words.pdf` — the course as one printable PDF,
  with conjugation tables for the 20 most common verbs.
- **Audio:** `audio/` — one mp3 per word: the word, then each example sentence
  in Spanish followed by its English translation.
- **Data:** [`json/`](json) — the same content as structured JSON, for apps,
  flashcard decks or your own tools.

This repo holds only the finished course. The tools that build it live in the
hub repo, [TowerOfLLM](https://github.com/ehsmeng/TowerOfLLM).

## How the course works

- **Each inflected form is its own word.** `soy`, `eres` and `es` (all forms
  of *ser*, "to be") are separate entries, because that is how you meet them
  in real text.
- **Attached pronouns stay attached.** `hacerlo` ("to do it") and `decirte`
  ("to tell you") are words of their own, as they are written. So are the
  contractions `al` (a + el) and `del` (de + el).
- **Spanish of Spain.** The *vosotros* forms are taught (`sois`, `estáis`).
  Forms used only in Latin America, such as `vos` and `tenés`, are left out.
- **Modern spelling.** `solo`, `este` and `ese` have no accent, following the
  Real Academia Española's 2010 rules. Accents that tell two words apart stay:
  `tu` / `tú`, `si` / `sí`, `el` / `él`.
- **Frequency order, lightly adjusted.** Words come in the order of how often
  they appear in Spanish text, with small moves so that useful sentences are
  possible early: `él`, `está` and `no` come first, so entry 3 can already say
  *No está.* No word moves more than 50 places, except `sí` ("yes"), which
  comes early.
- **Known words only.** A sentence in entry N uses only words 1 to N. The rare
  exceptions are marked in the data (`"ahead": true`).
- **Grammar when it first appears.** When a sentence first uses a new grammar
  point, a short note explains it.

## Files

Every word has a five-digit learning-order number and keeps it everywhere.
The files are:

```
first 250 spanish words.pdf   the book
audio/00001 él.mp3            word 1, audio
json/entries/00001 él.json    word 1, text: meanings, sentences, translations, notes
json/timings/00001 él.json    word 1, when each line of its mp3 starts and ends (for apps)
...
json/words.json               the word list in learning order (with frequency data)
json/grammar.json             the grammar notes, each tied to the entry that introduces it
json/verbs.json               the most common verbs, fully conjugated (the book's appendix)
```

- The number sorts the files into learning order, so `00001` is the first word
  to learn.
- An mp3 and its JSON always share the same name.
- Filenames keep accents and ñ and are UTF-8, NFC.
- The JSON field names are documented in the hub's
  [`docs/format.md`](https://github.com/ehsmeng/TowerOfLLM/blob/main/docs/format.md).

## How it is made

The word list is counted by script from Spanish sentences; names are removed.
The sentences, translations and notes were written by an LLM (Claude) and
checked by script against the known-words rule. Mistakes can still slip
through: corrections are welcome as issues on the
[hub repo](https://github.com/ehsmeng/TowerOfLLM/issues).

## Licence and credits

- **Course content** (everything in this repo) is licensed under
  [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/);
  full text in [LICENSE](LICENSE).
  You may share and adapt it, also commercially, as long as you give credit,
  e.g. "TowerOfLLM Spanish course, https://github.com/ehsmeng/TowerOfLLM-Spanish,
  CC BY 4.0".
- **Word frequencies** are derived from Spanish sentences in the
  [Tatoeba](https://tatoeba.org) collection, licensed under
  [CC BY 2.0 FR](https://creativecommons.org/licenses/by/2.0/fr/). Only word
  counts were used.
  The course sentences were written by an LLM (Claude). Some, especially short
  ones, may coincide with sentences that already exist, in Tatoeba or
  elsewhere.
- **Audio** was generated with
  [Chatterbox Multilingual](https://github.com/resemble-ai/chatterbox). The
  synthetic Spanish voice is based on recordings from the
  [Sharvard corpus](https://datashare.ed.ac.uk/handle/10283/574) (Aubanel,
  García Lecumberri and Cooke, 2014), licensed under
  [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).
- **The audio is synthetic.** No person recorded this course: the Spanish
  voice was made by imitating a short reference recording of a real speaker
  (credited above), and the English lines use Chatterbox's built-in voice. No
  speaker endorses this project or is affiliated with it.
- The tools that generate the course are MIT-licensed, in
  [TowerOfLLM](https://github.com/ehsmeng/TowerOfLLM).
