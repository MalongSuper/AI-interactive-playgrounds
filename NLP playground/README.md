# NLP Playground

An interactive, single-file demonstration of five basic Natural Language Processing steps, for students.

Raw text → Tokenization → Numerical representation → Grammatical analysis → Syntactic structure → Entity recognition

## Run it

Open `nlp_playground.html` in a modern desktop or mobile browser. There is nothing to install, no server and no network access. Nothing you type is stored or sent anywhere.

## Use it

1. Type English text (up to 200 words) or pick an example: **News**, **Simple**, **Grammar**, **Unfamiliar words**.
2. Press **Analyze** (or Ctrl/⌘ + Enter).
3. Move through the five tabs.

| Tab | What you can do | Method |
|---|---|---|
| Tokenization | Follow text → words → subwords → IDs; switch between word and subword IDs | Greedy longest-match, WordPiece style |
| Word Embeddings | Set 2–32 dimensions, regenerate vectors, read the PCA plot, compare two words | Random vectors, PCA (Jacobi eigen-decomposition), cosine similarity |
| POS Tagging | Select a word to see its emissions; inspect the Viterbi trellis and transition table | Hidden Markov Model with Viterbi decoding |
| Dependency Parsing | Arc diagram or tree; select a word for its head and relation | Rules applied to the POS tags |
| Named Entity Recognition | Highlighted text and a table showing which rule found each entity | Regular expressions, dictionaries, context clues |

## Classroom activities

- **Tokenization:** run *Unfamiliar words*. Which words split into meaningful parts, and which fall apart into letters? Why?
- **Embeddings:** press *Regenerate* several times. Why do the neighbors of a word keep changing? Set 2 dimensions: how much variance does PCA keep now?
- **POS:** compare the two uses of "book" in *Grammar*. Which transition probabilities lead to different tags?
- **Dependencies:** write an active sentence, then a passive one. Where does the parser go wrong?
- **NER:** type a name that is not in the dictionary, then add "Dr." before it.

## Code layout

All HTML, CSS and JavaScript are in `nlp_playground.html`. The script is divided into commented sections:

| Section | Main functions |
|---|---|
| 0. Shared lexicons | word lists and helpers |
| 1. Word tokenizer | `tokenize` |
| A. Subwords | `wordPiece`, `renderTokens` |
| B. Embeddings | `jacobiEigen`, `pca2`, `cosine` |
| C. POS | `emissions`, `viterbi` |
| D. Dependencies | `parseSentence`, `arcSVG`, `treeHTML` |
| E. Entities | `nerRules`, `findEntities` |

To extend it, add words to `NOUNS`, `VERBS` or `ADJECTIVES`; subword pieces to `PREFIXES`, `ROOTS` or `SUFFIXES`; and names to `FIRST_NAMES`, `ORGS` or `LOCATIONS`.

## Limitations

These are educational simulations, not production NLP models.

- **English only**, with a small hand-written vocabulary.
- **Subwords are not learned.** Some splits ignore real word structure, and unknown names may split into single letters. Matching ignores case.
- **Embeddings are random**, so similarity and plot positions carry no meaning.
- **HMM probabilities are hand-set**, not estimated from a corpus. The tag set has no tags for numbers, possessives or auxiliaries, so these share other tags.
- **The parser covers common sentence shapes only.** Passives, questions, nested clauses and ambiguous attachments are often wrong.
- **NER misses names** that are absent from its dictionaries and have no context clue, and can mislabel ambiguous words.
