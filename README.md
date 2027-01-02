# FEELHOSE data

Written every few minutes by the always-on reader behind https://opposite.city/feelhose/.
This branch is replaced each time; it has no history of its own.

- minutes.json: the last 24 hours, one row per minute: [t, posts, level per lens...]
- hours.json: every hour since the reader started: [t, posts, minutes heard, level per lens...]

t is the start of the minute or hour in Unix seconds (UTC). A level is the mean score,
0 to 100 on that study's own scale, of every rated word in English Bluesky posts in that
span, for the lens named at the same place in keys. null means fewer than 20 rated words.
No posts, words, names or accounts are kept.

Lenses: the ousiometer of Dodds and colleagues; NRC VAD Lexicon v2; labMT; Lancaster
Sensorimotor Norms; Brysbaert concreteness; Glasgow Norms; Kuperman age of acquisition;
the extended Moral Foundations Dictionary. NRC data and the ousiometer are for research
and non-commercial use.
