# Ant proposals

Design proposals for [Ant](https://github.com/ant-src/spec). A proposal describes a change before it
reaches the specification: the problem, prior art, the proposed API, and the spec sections it
touches. Nothing here is part of the language until it is accepted and written into the spec.

## Process

1. Write `<name>.md` with a summary, motivation, prior art, the proposed API and semantics, the spec
   changes, non-goals and open questions.
2. Review it. Decisions go into the proposal itself, so the file records why the design is what it
   is.
3. Once accepted, the change is written into the spec and implemented, and the proposal is removed:
   the spec is the record from then on, and git history keeps the proposal. A rejected proposal
   stays here with its status set to Declined and a line on why.
4. Work that follows a landed proposal and is not designed yet is listed in `<name>-later.md`. An
   item becomes a proposal of its own when it is taken up.
