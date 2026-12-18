(checking-integrity-of-tro)=
# Checking Integrity of Your Replication Package

The `Replicated Package` you download from SIVACOR carries its own proof: the `tro/` folder
inside it holds a signed record (the TRO Declaration) of every file at every step of the run.
With it, you, a data editor, or a future reader can check that

1. the record itself has not been altered since SIVACOR signed it,
2. the published package is exactly what SIVACOR produced — **anyone can do this**, and
3. the package you originally uploaded is the one SIVACOR ran — if you turned on
   [Keyed Hashing](#keyed-hashing), this needs the [TRO HMAC key](#tro-hmac-key), which you
   receive.

These checks are done with [`tro-utils`](https://github.com/transparency-certified/tro-utils).
This page explains what to check and which SIVACOR files to use; for how to run each check, see
the [`tro-utils` documentation](https://tro-utils.readthedocs.io/en/latest/usage.html#commands),
which follows the tool as it changes.

(which-tro-utils)=
## Which version of `tro-utils`

The version to use depends on the TRO, not on today's date. Open the TRO Declaration
(`tro/tro-<ID>.jsonld`, a text file) and look for `trov:vocabularyVersion`:

| `trov:vocabularyVersion` | Use |
|---|---|
| `"0.2"` | `tro-utils` 0.8 or later |
| `"0.1"` | `tro-utils` 0.6 or 0.7: `pip install "tro-utils>=0.6,<0.8"` |
| absent | GnuPG, to check the signature; see [below](#tro-without-vocabulary-version) |

`tro-utils` 0.8 and later refuse to read a `"0.1"` declaration, and say so: it is not a sign that the
TRO is damaged. Versions before 0.6 cannot read the [keyed fingerprints](#tro-hmac-key) some
`"0.1"` TROs contain. If you need to check TROs of both kinds, install each version in its own
virtual environment.

(tro-without-vocabulary-version)=
TROs that SIVACOR made until about the end of March 2026 have no `trov:vocabularyVersion`: they use
an earlier draft of the TRO vocabulary, which current versions of `tro-utils` may not read. Their
signature is just as valid; check it with GnuPG, as described under
[Checking a TRO's signature](#checking-the-signature).

## What is in the package

```
project/                    # your files, as they stood after the run
tro/
  tro-<ID>.jsonld           # the TRO Declaration
  tro-<ID>.sig              # SIVACOR's signature
  tro-<ID>.tsr              # the trusted timestamp
stdout-<ID>                 # the run output log
stderr-<ID>                 # the run error log
```

`<ID>` is your submission's ID. It is the same in every file name, including the key file's,
`tro-<ID>.hmac.key`, which you download separately if your submission used
[Keyed Hashing](#keyed-hashing).

## 1. Has the record been altered?

The trusted timestamp (`.tsr`) shows that the declaration and its signature have not changed
since they were timestamped. The signature (`.sig`) shows that it was SIVACOR that signed them;
see [Checking a TRO's signature](#checking-the-signature) for the key to check it against.

## 2. Is the published package what SIVACOR produced?

The TRO Declaration contains several *arrangements*, each a snapshot of every file at one step
of the run:

| Arrangement | When it was taken |
|---|---|
| `arrangement/0` | before your code ran: the package you uploaded |
| `arrangement/1`, … | after each step of your workflow, one per step |
| the last one | after files listed in [`.sivacorignore`](#tutorial-removing-data) were removed: the published package |

Check the `project/` folder against the **last** arrangement. It must match. The earlier ones
are expected not to: your code created output files, and `.sivacorignore` may have removed
others, so the published folder no longer looks like the earlier snapshots.

No key is needed for this check, whether or not the submission used Keyed Hashing. Every file in
the published package is recorded with a standard SHA-256 fingerprint that anyone can recompute.

(checking-original-upload)=
## 3. Is my upload the package SIVACOR ran?

The first arrangement, `arrangement/0`, records your package exactly as you uploaded it, before
anything ran. Check the archive you uploaded (or its unpacked folder) against it. Without
[Keyed Hashing](#keyed-hashing) that is all: no key is involved. With it, give
`tro-utils` the **TRO HMAC key** file and, as the key's ID, the **submission ID** — the `<ID>` in
the file names. Both are needed; see the `tro-utils` section on
[keyed hashes](https://tro-utils.readthedocs.io/en/latest/usage.html#keyed-hashes-hmac-sha256).

Without the key, files that are still in the published package (your code, for instance) can be
checked anyway. Files that `.sivacorignore` removed cannot: they are recorded only with the keyed
fingerprint, and `tro-utils` reports them as not checked rather than as changed.

(tro-hmac-key)=
## About the TRO HMAC key

### Why there is a key at all

A fingerprint (hash) of a file does not reveal the file. But if a file is small or predictable —
a table of a few hundred incomes, a list of firm identifiers — someone could guess candidate
contents, compute their standard SHA-256 fingerprints, and compare them with the published one.
A match confirms the guess.

Without [Keyed Hashing](#keyed-hashing), which is the default, that is exactly what the TRO
contains: standard SHA-256 fingerprints of every file at every step, removed files included.
With it, SIVACOR generates a fresh random key for the submission and fingerprints every file at
every step with **HMAC-SHA-256**, a fingerprint that can only be computed by someone
who holds the key. Only the final arrangement, taken after `.sivacorignore` has removed the files
you are not allowed to publish, also gets standard SHA-256 fingerprints, so that anyone can check
the published package. A file you removed is therefore never recorded with a fingerprint anyone
can test guesses against.

### What stays public

The key protects file **contents**. It does not hide that a removed file existed: the TRO still
records its **path** (for example, `data/survey.csv`) and its **file type**, and the description of
the removal step records how many files were removed. Do not put confidential information in file
or folder names.

### Keeping and sharing the key

- **It is not inside the `Replicated Package`**, deliberately: that ZIP file is what you publish
  and hand to the journal. The key is a separate download, `tro-<ID>.hmac.key`.
- **Download it before the submission is deleted.** Until then SIVACOR stores the key with your
  submission, where its administrators can read it, as they can your uploaded package. It is
  deleted with the submission, when you start a new run or after 14 days; after that, your copy
  is the only one, and without it nobody can check arrangements that contain removed data.
- **Share it only with people entitled to the restricted data**: a data editor auditing the run in
  a secure environment, or a researcher who obtains the same restricted data and wants to confirm
  they are starting from exactly the inputs you used. Anyone holding both the key and the TRO can
  test guesses about your removed files.
- **Keep the file unmodified.** The key is the 64 characters in the file, with no line break at
  the end. Some editors add one when saving, which changes the key.

A submission that did not turn on Keyed Hashing — including every submission made before
December 2026 — has no key file: every arrangement in its TRO uses standard SHA-256
fingerprints, and all checks work without a key.
