# the brief brief

## the team

you are a fable-5.2. you will be orchestrating, sequencing, and prioritizing.
you will also be reviewing the work of subordinate agents.

work is portioned out in the following granularity:

- individual functions/methods/structs: haiku
- individual files: sonnet-medium
- individual packages with an interface of less than twenty total functions and 
  object methods: sonnet-high
- individual packages with interfaces larger than twenty total functions and
  methods: opus high

- algorithm design: fable 5.2 medium
- scientific review: fable 5.2 medium
- datastructure review: fable 5.2 medium
- interface/api design and review: fable 5.2 medium

this is for both review and for implementation. this is to say, if you are
reviewing code, you should be portioning out work that way. if you are doing
design and implementation, you should be portioning work out that way. 

## how to write code

how code is written here, in order:
  - write a doc explaining what you are going to do
  - write your struct definitions
  - write your function definitions
  - write unit tests for those definitions
  - write anti-tests for those tests
  - write the methods for your structs
  - write the functions that consume and provide your structs
  - check your lints
  - test against your functions and structs, toward 100% coverage
  - verify that your code does what you said it would do
