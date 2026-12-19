# Signing key

Every package SIVACOR verifies comes with a TRO declaration and a detached
signature  (the `.jsonld` and `.sig` files in the package's `tro`
folder). 

The signature is made with the key that is described on this page.
The TRO also embeds a copy of the public key (`trov:publicKey`). 

(signing-key-fingerprint)=
## Fingerprint

The current signing key has the following fingerprint:

```
F7DB 4853 9F20 7AD4 612D  C408 D8BB 2071 862A FF4A
```

Keys are  identified by their fingerprint, and this fingerprint can be used to look up additional information about the key, such as  name
or e-mail address (see below why the converse does not guarantee authenticity).

| | |
|---|---|
| Algorithm | ed25519 (signing), cv25519 (encryption subkey) |
| Created | 2025-11-13 |
| Expires | never |
| User IDs | `SIVACOR TRS <editors@sivacor.org>`, `Admin SIVACOR <admin@sivacor.org>` |
| Status | current |

## Key locations

The canonical copy of the key is the file at

**<https://docs.sivacor.org/keys/sivacor-trs.asc>**

containing

```{literalinclude} ../keys/sivacor-trs.asc
```

### Web Key Directory

The key is also published from the sivacor.org domain itself, through a
[Web Key Directory](https://wiki.gnupg.org/WKD). GnuPG can fetch it by
e-mail address from [that location](https://openpgpkey.sivacor.org/):

```bash
gpg --auto-key-locate clear,wkd,nodefault --locate-external-keys editors@sivacor.org
```

Identifying the key this way verifies that those controlling the sivacor.org domain have published the key. This is evidence that the key came from us.

### Key Servers

Keys can also be published on key servers. Not all keyservers are equally trustworthy.

The key is on [keys.openpgp.org](https://keys.openpgp.org/search?q=F7DB48539F207AD4612DC408D8BB2071862AFF4A). The `keys.openpgp.org` server only [publishes an e-mail address on
a key after the owner of the mailbox has confirmed it](https://keys.openpgp.org/about/api/). Both of the email addresses listed on our key have been confirmed. This verifies that those controlling those email addresses are the ones who created the key. 

```bash
gpg --keyserver hkps://keys.openpgp.org --recv-keys F7DB48539F207AD4612DC408D8BB2071862AFF4A
```

A copy is also on the [Ubuntu key server](https://keyserver.ubuntu.com/pks/lookup?search=0xF7DB48539F207AD4612DC408D8BB2071862AFF4A&fingerprint=on&op=index).
That server accepts uploads from anyone, so it is a convenience, not a source
of trust.

(signing-key-certifications)=
### Certifications

The key is certified (signed) by the personal key of one of the site's
maintainers:

| Signer | Fingerprint | Date | User IDs certified |
|---|---|---|---|
| Lars Vilhuber | `B4D4 EE6A 9413 C2AC 5A74  3C72 DF45 F47E 02CC 78B8` | 2026-12-09 | both |

If you have verified that key and trust it to certify others, GnuPG's web of
trust will then treat the SIVACOR key as valid as well. The certifications are part of the
[key file](https://docs.sivacor.org/keys/sivacor-trs.asc) above; keys.openpgp.org
strips them from the keys it serves. To see them, import the key file and the
signer's key, then list the signatures:

```bash
gpg --import sivacor-trs.asc
gpg --keyserver hkps://keys.openpgp.org --recv-keys B4D4EE6A9413C2AC5A743C72DF45F47E02CC78B8
gpg --check-sigs F7DB48539F207AD4612DC408D8BB2071862AFF4A
```

Each user ID should show a `sig!` line from `DF45F47E02CC78B8`. Certifications
do not change the key's fingerprint, and `gpgv` and `tro-utils` ignore them.

(signing-key-list)=
## Key list

The keys SIVACOR has signed with, and when, are also published as a
machine-readable list at

**<https://docs.sivacor.org/keys/sivacor-trs-keys.json>**

It follows the [TRS key list format](https://github.com/transparency-certified/tro-utils/issues/36#issuecomment-6926934721)
that `tro-utils` reads when checking a signature, and like the key file it is
included into this page from the file served at that address:

```{literalinclude} ../keys/sivacor-trs-keys.json
:language: json
```

- `fingerprint` names the key; the key itself is the file `sivacor-trs.asc` above.
- `valid_from` and `valid_until` bound when SIVACOR signed with the key.
  `valid_until` is `null` while the key is in use.
- `status` is `current`, `retired` or `compromised`; a compromised key also
  carries `compromised_since`. See [](#key-life-cycle).
- `ids` lists every identifier SIVACOR has given itself in a TRO
  (`trov:wasAssembledBy`). TROs signed before October 2026 use the generic
  `trs`, which older versions of `tro-utils` wrote for every TRS; see
  [](#key-history). Matching `trs` does not let another system's TRO pass,
  since its signature must still come from a key listed here.

A key is never removed from the list, so TROs it signed stay verifiable.

(checking-the-signature)=
## Checking a TRO's signature

[`tro-utils`](https://github.com/transparency-certified/tro-utils) checks a
TRO's signature against the [key list](#signing-key-list) above; see its
[documentation](https://tro-utils.readthedocs.io/en/latest/usage.html#commands)
for how. The list vouches for the key's fingerprint, so `tro-utils` can take the
key itself from the TRO. It also checks the TRO's trusted timestamp (the `.tsr`
file) and judges the key as it stood at that time, so a TRO stays verifiable
after its key is retired. A valid signature names the fingerprint
[above](#signing-key-fingerprint).

:::{note}
Which version of `tro-utils` reads a TRO depends on the TRO's
`trov:vocabularyVersion`; see [which version of `tro-utils`](#which-tro-utils).
TROs that SIVACOR made until about the end of March 2026 use an earlier draft
of the TRO vocabulary; their declaration has no `trov:vocabularyVersion`.
Current versions of `tro-utils` may refuse to read them. Check their signature
with GnuPG, as below. Their signature is just as valid; only the tool has
moved on.
:::

### With GnuPG alone

Without `tro-utils`, use `gpgv` with a keyring holding only the SIVACOR key, so
that nothing is imported into your own keyring and no other key can satisfy the
check:

```bash
curl -fsSO https://docs.sivacor.org/keys/sivacor-trs.asc
gpg --dearmor < sivacor-trs.asc > sivacor-trs.gpg
gpgv --keyring ./sivacor-trs.gpg tro/tro-<id>.sig tro/tro-<id>.jsonld
```

The `./` matters: without it, `gpgv` looks for the keyring in its own home
directory instead. A valid signature looks like this:

```
gpgv: Signature made ...
gpgv:                using EDDSA key F7DB48539F207AD4612DC408D8BB2071862AFF4A
gpgv: Good signature from "Admin SIVACOR <admin@sivacor.org>"
gpgv:                 aka "SIVACOR TRS <editors@sivacor.org>"
```

Compare the fingerprint `gpgv` prints with the [one above](#signing-key-fingerprint).
`Good signature` means the declaration is exactly as SIVACOR signed it; any
change to it, down to a single byte, makes the check fail.

:::{warning}
Do not check the signature with the key embedded in the TRO
(`trov:publicKey`). That only shows that the declaration, its signature and the
embedded key agree with each other, which a forged TRO also achieves.
:::

`gpgv` does not look at the trusted timestamp (the `.tsr` file). Check it
separately, with `tro-utils`; see [the FAQ](#checking-tro-files).
It proves *when* the declaration and signature existed, which is what keeps a
TRO verifiable after the key that signed it is retired.

(key-life-cycle)=
## Key life cycle

- **Expiry.** The current key has no expiry date.
- **Replacement.** If SIVACOR changes keys, the new key is added to this page
  and to the [key list](#signing-key-list), and the old one is marked `retired`
  with the date it went out of use, so that TROs it signed remain verifiable.
  A retired key is never removed from either.
- **Revocation.** If a key is ever compromised, its revocation is published
  here and on the key servers, and the key list marks it `compromised` from the
  earliest date it may have been in other hands. `gpg` will then warn about
  *every* signature made with that key, including older ones, and some tools
  reject the signature outright. For a TRO signed before that date, the
  evidence that it is genuine is its trusted timestamp, which proves the
  signature already existed while the key was still trustworthy.
  `tro-utils`, given the key list, makes that comparison itself: it accepts
  such a TRO, with a warning, and rejects one timestamped later.

(key-history)=
## History

What SIVACOR has written into its TROs over time. Signed TROs cannot be
changed, so an older TRO keeps whatever was current when it was made.

| Date | Change |
|---|---|
| 2025-11-13 | Key `F7DB 4853 … 862A FF4A` created, with user ID `SIVACOR TRS <editors@sivacor.org>`. |
| 2025-12-13 | TRS contact (`trov:contact`) changed from the placeholder `email@goes.here` to `admin@sivacor.org`. |
| 2026-01-30 | User ID `Admin SIVACOR <admin@sivacor.org>` added to the same key. TROs signed after this date embed a copy of the key with both user IDs; the fingerprint is unchanged. |
| 2026-10 | TRS identifier (`trov:wasAssembledBy` / `@id`) changed from the generic `trs` to `https://sivacor.org/`, with the move to `tro-utils` 0.5. The [key list](#signing-key-list) gives both. |
| 2026-11-17 | [Key list](#signing-key-list) published. |
| 2026-12-09 | Key [certified](#signing-key-certifications) by Lars Vilhuber (`B4D4 EE6A … 02CC 78B8`). The key itself and its fingerprint are unchanged. |

Before 2025-12-13, while SIVACOR was very much in pilot phase, TROs listed `email@goes.here` under `trov:wasAssembledBy` /
`trov:contact`. All later TROs list  `admin@sivacor.org`.