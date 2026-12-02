# sources: where a number may come from, and how data comes down

read this before you start work in celestial, celestial-data or nilgai,
every time, whoever you are. it is short because the rules are few, and
breaking one costs us the trust of everything built on these three.

celestial is the physics. celestial-data fetches and reads the archives.
nilgai runs searches over what they give, and writes up what it finds.
a number in a finding is only as good as the chain under it: the
formula, the paper the formula came from, the file the data came from,
and the record of how that file came down. every link is checked.

## a number comes from a source read where it was published

every physical number or formula in celestial is derived from a primary
source, read on its own page: the paper, the standard, the agency's
published table. read it yourself, and write down the text as printed.

- a measured value or a chosen parameter goes in the ledger,
  research/research-derived-data.yml, by name: its value, unit, what it
  says, its source's key, where in the source, and the printed text.
  code asks research.Value(name); no caller holds the number.
- a source gets an entry in research/sources.yaml: title, by, year,
  where it is published, its licence, the day it was read, and for a
  file its sha256 and size.
- an exact definition, such as a formula's own coefficients or a unit,
  stays a constant beside the formula it defines, with a comment naming
  the source, the equation and the text printed there.
- the source itself goes in cited-sources/, which .game keeps out of
  every release.
- a source not yet read at its page says so: its read begins "not yet",
  and research/testdata/unread.json lists it, so none hides.

example: greenwich mean sidereal time, in sky/sidereal.go, is the iau's
1982 expression, read on 2026-10-31 at its source, aoki and others,
astron. astrophys. 105, 359, equation 14, by eye from the scan. meeus's
equation 12.4 is named only as the form it takes.

## a secondary source may check; it never derives

- sonia keys's go implementation of meeus (mit licence): only her test
  files' transcriptions of meeus's worked examples, kept in
  cited-sources and cited, not copied, as expected values in our tests.
  none of her code, formulas or constants is used. we do not derive
  from her work, so as not to take on her licence, and because a
  transcription is not the book.
- meeus's astronomical algorithms has not been read here. cite its
  equation numbers as the form a formula takes, never as where its
  numbers came from.
- meeus's astronomical formulae for calculators, the 1980 dutch scan in
  cited-sources, is under copyright with no reproduction without the
  publishers' written permission. it re-checks test dates and nothing
  else. never derive from it; its formulas are also older than ours (its
  sidereal time counts from 1900 and is not the iau's 1982).
- where there is a choice, prefer a public-domain primary source: a
  work of the us government (usno, nasa, nist) can be read, derived from
  and kept with no one's licence.
- tests compare against published or independently derived
  expectations. never ask the code for its own answer and call that a
  test.

## data comes down only through an adapter, and every download is recorded

- research data comes down only through a celestial-data adapter's
  fetch. never curl, wget, a browser, a one-off script or a model's web
  tool, not one row, not one header. no adapter for it yet: build one,
  with its tests, then fetch.
- every download is recorded when it is fetched, never after, in a
  FETCHED.md beside it: the exact command, the adapter and its commit,
  the archive's own query or job; why it was fetched; what uses it, the
  code and the findings that cite it; and where it is kept.
- "it is not stored" is not an answer. a file read once and not kept
  cannot be checked; keep it. on 2026-11-08 a review asked for all of
  firang's data, and two pieces could not be handed over: a light curve
  read once and a query file not kept.
- an archive's sign-in session is never copied, shared or committed.

## in nilgai

- a search's data/ is not in git: outputs of runs and fetched products.
  its FETCHED.md records and the search's documents say where each came
  from.
- a findings file marks every line measured, modelled or read, and says
  where a claim is recalled rather than read.
- before you call anything a result, its control has to run. firang's
  seven candidates looked thrown until the same rule, run forward, found
  as many falling in.

## when you are not sure

ask in the room before you derive from something, or before you fetch
something, not after. a number with a broken chain under it is worse
than no number: it will be trusted.
