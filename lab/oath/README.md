# Which token IDs count as punctuation?

Run from the workspace root. The [tokenizer](../../affinity/late.blood)
tests these IDs when deciding which document positions to retain.
The [frozen policy](policy.blood) uses printable ASCII punctuation ranges
relative to the first printable non-space byte, 33. The [proof](punctuation.proof)
checks that both programs return normally and agree for all unsigned 64-bit
IDs. Oath translates both comparisons to the same branch tree.
[The arithmetic](ranges.proof) establishes the machine word bound and
normal return on every branch. The [control](digit.blood) incorrectly
extends the first range to include the digit zero (ID 15).

Use [Blood Oath 0.7.4](https://github.com/komplexkonjugat/blood-oath/releases/tag/v0.7.4)
on x86-64 Linux. Check the reviewed pin before generating fresh evidence.
Compare the installed compiler with the embedded compiler and BIR printed
by Oath. The recorded proof covers BIR 32. If they diverge, keep Blood
current and record which translation remains unverified. Keep the source
unchanged until replay finishes. Run in a disposable shell.

```sh
set -e
d=$(mktemp -d /tmp/blood-oath.XXXXXXXX)
echo "$d"
ref=lab/oath/policy.blood
pin=86d0e119cfeca789956247ed161ac81c4c3d0e7042d6f777286c60eb9e60fb2c
blood --version
blood-oath --version
test "$(blood-oath pin "$ref" punctuation --hash-only)" = "$pin"
blood-oath prove . punctuation --oath "$ref" --expect-oath "$pin" --proof lab/oath/punctuation.proof --out "$d/check.ogp"
blood-oath replay . punctuation "$d/check.ogp" --oath "$ref" --expect-oath "$pin"
blood-oath prove lab/oath/digit.blood punctuation --oath "$ref" --expect-oath "$pin" --proof lab/oath/punctuation.proof --counterexample 15 --out "$d/bad.ocv" && exit 3 || test "$?" = 1
blood-oath replay lab/oath/digit.blood punctuation "$d/bad.ocv" --oath "$ref" --expect-oath "$pin" && exit 3 || test "$?" = 1
```

Require two `PROVED` results followed by two `REFUTED` results with exit
1 at ID 15, expected 0 and observed 1. An error or `UNKNOWN` leaves
the check open. Keep the evidence in the temporary directory outside Git.
Review any policy change independently before replacing its pin.
