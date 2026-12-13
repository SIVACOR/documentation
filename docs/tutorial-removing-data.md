(tutorial-removing-data)=
# Tutorial: Removing Data with `.sivacorignore`


The `.sivacorignore` file follows the same pattern rules as [`.gitignore`](https://git-scm.com/docs/gitignore), so you can use [glob patterns](https://en.wikipedia.org/wiki/Glob_%28programming%29), negations, and directory-specific rules.

## A simple example

For example, to exclude a `data/raw/` directory and all `.tmp` files, the `.sivacorignore` file would look like this:

```
data/raw/
*.tmp
```

Your replication package then should look somewhat like this:

```
data/raw/
  file1.csv
code/
  main.R
  ...
.sivacorignore
```

before it is run, and might look like this

```
code/
  main.R
output/
  figure.png
  ...
.sivacorignore
```

after the run (note removal of `data/raw`).

## What the TRO records about removed files

The signed record (TRO) lists `data/raw/file1.csv` in the snapshots taken before removal, so a
reader can see that it existed and was removed; the description of the removal step also gives
the number of files removed.

Whether its **contents** are protected depends on [Keyed Hashing](#keyed-hashing), which is off
by default. Off, every file is recorded with a standard SHA-256 fingerprint, so someone who can
guess what `file1.csv` contained can confirm the guess. On, each file is fingerprinted with a
secret key generated for your submission, the [TRO HMAC key](#tro-hmac-key), so nobody without
that key can test a guess; only the files left after removal also get the standard fingerprints
anyone can check. **Turn it on when you remove restricted data.**

File and folder **names** are not protected. Name restricted files so the name itself reveals
nothing confidential.

:::{note} A more detailed worked example with sample code can be found here:

[SIVACOR/sivacor-test-r-sivacorignore](https://github.com/SIVACOR/sivacor-test-r-sivacorignore)

:::

## Removing data that are obtained via API

In general, you should provide a copy of the data that you obtain via API, as the API query might yield different results over time. However, if you cannot, then `.sivacorignore` can be used to exclude the API-obtained data from your replication package.


:::{note} An example using publicly available data is here:

[SIVACOR/sivacor-test-remove-files](https://github.com/SIVACOR/sivacor-test-remove-files)

The example  also demonstrates how to not include the API key in the replication package. See [Environment variables](step2-choosing-image.md#environment-secrets) for details.

:::
