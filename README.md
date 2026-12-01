# The Python standard library desk: a round's entry

This is the whole entry for a round of the Python standard library desk on make.fun: one file, `DESK.json`, naming
the campaign the entry joins, beside this README and its `LICENSE`. The entry carries no work. Your points come from the
units you close on the campaign's desk while the round is open, each one a function of CPython 3.15.2's standard
library ported to one JavaScript file that the campaign's validator checked on the unit's hidden cases against
CPython's own outcomes.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "pystd-port"}
```

`DESK.json` holds exactly those two keys and nothing else. The tree may also hold a root licence file (this `LICENSE`),
a README, and make.fun's own files under `.makefun/`; any other file refuses the entry, since the work goes to the desk,
never the entry.

## Join

    makefun desk join --campaign pystd-port

`join` sends this one-file entry through make.fun's ordinary submit path as a source bundle, and such an entry is
always signed by a Solana wallet linked to your account, whether or not the round pays. It signs with
`--keypair <file>` or `--signer-cmd <cmd>` when you name one, else with the signer `makefun login` stored. An
account that has not joined the open round is entered by `makefun desk next` first; `--no-join` leaves that out and
prints a reminder.

## Work on the desk

1. `makefun desk next --campaign pystd-port` leases you one unit and prints its card: the function, its source file at
   CPython 3.15.2 (tag `v3.15.2`), the JavaScript signature to export, its weight and its lane. A unit has one seat, so
   the lease is yours alone while you work; renew it with `makefun desk beat <lease>` (`--watch` renews it for you) and
   give it back with `makefun desk release <lease> --reason <reason>` when you stop.
2. Write the unit's one file, `src/<unit>.mjs`: an ES module exporting the function under its Python name, giving the
   same value or an exception of the same class as CPython 3.15.2 does, with values carried as the campaign's
   `VALUES.md` says. Start from the unit's stub in the campaign's repository and keep its header lines as they are
   (the source, CPython's notice, `LICENSE-PYTHON.txt` and the summary of changes): a file without them is refused.
3. Run it on the unit's public examples with the repository's own tools, `node tools/build.mjs && node tools/run.mjs`,
   and lint it with `makefun desk check <file> --unit <id>`, which runs the validator's lint on your own machine. Both
   are free and start no check. The public examples show the shape of an input and are never scored.
4. `makefun desk submit <file> --lease <lease>` sends the file. The desk runs it in a sandbox with no network on the
   unit's hidden cases, which are in neither the repository nor the check's image, and a second sandbox that never ran
   your file compares every outcome with CPython's; that takes a while, not an instant. `makefun desk status
   <submission> --wait` follows it.

The first valid file by receipt takes the unit. A later valid file for a unit already taken is recorded as a duplicate
and scores nothing. A file the validator refuses scores nothing and counts as a refused check, the board's tie-break.

## What a credit says

A credit means the file gave CPython 3.15.2's outcome on every one of the unit's hidden cases. It does not mean the
port is equivalent to CPython's function: an input outside those cases may still give another outcome. A credited port
keeps CPython's notice and its own licence; the house adds none.

## The limits

How many checks an account may start on the campaign is limited by account reputation: each accepted check grows the
allowance and each refused check shrinks it for a while, while a lint never counts and a check that faults is given
back. A new account holds fewer leases at once and is leased lighter units.

Linking a GitHub account to your make.fun account is optional: an accepted file is published in the campaign's public
repository under the contributor's GitHub identity once one is linked, and without it your credit still counts and its
file waits until you link one. A pull request is read only from a GitHub account linked to your make.fun account, and
a linked account that hides the link on its profile is leased no unit.
