# Contributing to FreeSynergy

FreeSynergy is a family of programs for working together: contacts, calendar, tasks, files, messages and more.
The programs are built from shared modules, written in Rust. We are at the beginning.
Help is welcome. These rules apply to every pull request, ours and yours.

## The rules

- **No code in program repositories.** A program repository (a bare name such as `fs-<name>`) holds only descriptions, texts, icons, sample data and packaging. Code goes into a module (`fs-module-*`), a library (`fs-lib-*`) or another code repository.
- **Look first.** Use an existing crate or module before writing your own.
- **One module per standard.** A module covers one standard and nothing else.
- **Foreign code stays untouched.** No patched copies and no diverging forks. Wrap it in our code. If something is missing, take it to the upstream project.
- **Name the design pattern** in the header (`Pattern: <name> - <one sentence>`) and in the first doc line of every trait.
- **Logic lives in the object.** Tell an object what you want; do not fetch its data and decide for it. Reuse by extending, not by copying.
- **First the trait.** Write the interface first; every crate extends at least one trait or existing object.
- **A new kind, not a new invention.** Find what your addition is a kind of and build it as that.
- **Objects, not bare values.** A value with a meaning (a name, a state, a verdict) is its own type, not a bare string, number or `bool`.
- **One module trait.** Every module implements the shared module interface or extends another module; a library around a foreign crate or service sits behind our shared interface.
- **No icons in code.** Code and descriptions carry only the freedesktop icon name; the pictures come from an icon set. No icon in a code crate.
- **Variants are objects.** If a set of variants can grow, put them behind one trait instead of a growing `if` or `match` chain.
- **Levels are profiles.** Stages or levels are stored data, not an enum with a branch per level.
- **Rust.** No new Python. Shell scripts only as short helpers.
- **Tests and docs** come with the change.

## What happens to your pull request

Our automated checks catch only plain cases. Every outside pull request is read by a maintainer or an AI reviewer (Claude Opus) before it lands. A green check alone never lands a change.

## Who did what

We show each role as it really was:

- **Author:** you. You stay the git author; your commits are not squashed under another name.
- **Committer:** whoever landed the change.
- **Reviewer:** named in a `Reviewed-by:` line. An AI reviewer is named as AI.
- **Builder:** the CI run that built a release, recorded in its build attestation.
- **Maintainer:** responsible for the repository from then on.
- **Voucher:** if you are not a registered member, a member answers for your change and is named with it.

We are still setting this up: not every repository names its maintainers yet, and the checks do not know these roles yet.

Known gap: the `identity` job currently fails on pull requests from outside, and the main check is then skipped. That is on our side, not a fault in your change.

If something needs to change, we name the rule, the line and what to do instead.

## AI participation

Much of our own code is written with AI help (Claude), and the commits say so. If you used AI, say which in the pull request.
