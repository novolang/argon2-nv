# argon2-nv

Argon2 is a password hashing function. It won the Password Hashing Competition
in 2015 and is specified in
[RFC 9106](https://www.rfc-editor.org/rfc/rfc9106). This package brings it to
novo-lang, with the working memory supplied by the caller.

## What Argon2 is

A password hash is designed to be slow. Storing a password means storing
something that can be checked against it but cannot be reversed, and the value
of making that check expensive is that an attacker who steals the table has to
pay the same cost for every guess.

Argon2 makes it expensive in memory as well as in time. It fills a large buffer
with pseudorandom blocks, then passes over that buffer repeatedly, each block
mixed from the previous one and from another chosen elsewhere in the buffer.
Custom hardware can parallelise arithmetic cheaply; it cannot make memory cheap.

Three parameters set the cost, and RFC 9106 section 4 says to spend what you
can afford on memory first.

| Parameter | What it is | Effect |
| --- | --- | --- |
| `memory_kib` | Working memory, in kibibytes | What an attacker has to buy. Raise this first. At least `8 * lanes`. |
| `time_cost` | Number of passes over that memory | What every honest login pays. At least 1. |
| `lanes` | How many lanes the memory is split into | Changes the answer. At least 1, at most 2²⁴ − 1. |
| `tag_len` | Length of the output, in bytes | At least 4; 32 unless a protocol says otherwise. |

Argon2 comes in three variants, and a stored hash records which one made it.

- **Argon2d** uses *data-dependent* addressing: the next block is chosen from the
  contents of the last one. It resists a time-memory trade-off best and is
  vulnerable to a side channel, because an attacker who can watch memory access
  patterns learns about the input. RFC 9106 section 4 says to use it only where
  no such attacker exists and the input is not a password — disk encryption from
  a key file, for instance.
- **Argon2i** uses *data-independent* addressing: the access pattern is a
  function of the parameters alone, so watching it says nothing about the
  password. It is safe against a side channel and slightly weaker against a
  trade-off attack.
- **Argon2id** is the hybrid, and the default: Argon2i for the first half of the
  first pass, Argon2d after that. RFC 9106 section 4 recommends it wherever the
  caller has no specific reason to choose one of the other two, and password
  hashing is exactly that case.

A stored hash is normally written in the **PHC string format**, a single text
field holding the variant, the version, the three cost parameters, the salt and
the tag: `$argon2id$v=19$m=65536,t=3,p=4$<salt>$<tag>`. The parameters travel
with the tag because raising the cost for new passwords must not lock out users
whose hashes were made under the old one.

## Install

```
novo pkg add argon2-nv
```

## Example

```novo
use std.bytes
use argon2
use phcstring

// Verifying a login against a row somebody else wrote.  The demand is
// read first and declined if it is unreasonable; only then is the
// memory allocated.
fn check(row: Str, password: Bytes, most_we_will_spend: Int) -> Result<Bool, Argon2Error>
    let want = phcstring.memory_bytes_for(row)!
    if want > most_we_will_spend
        Ok(false)
    else
        phcstring.verify(row, password, bytes.zeros(want))
```

Storing a new password is the other direction: draw a 16-byte salt from
[rand-nv](https://novo-lang.org/packages/rand-nv), call `argon2.hash_into` with
`argon2.rfc9106_low_memory()`, and `phcstring.encode` the result into the
column.

Build and test with:

```
novo pkg build                # type- and effect-check the package
novo test tests --isolate     # RFC 9106 section 5
```

## What the package contains

| Module | Contents |
| --- | --- |
| `argon2` | The function itself: the five size constants, the three enums `Argon2Kind`, `Argon2Version` and `Argon2Error`, the cost value `Argon2Params` with its constructor and two presets, the sizing queries `blocks` and `memory_bytes`, and the two hashing entry points `hash_into` and `hash_keyed_into`. |
| `phcstring` | The PHC string format: `encode`, `decode`, the sizing query `memory_bytes_for`, constant-time `verify` and `verify_keyed`, and `needs_rehash` for deciding whether a stored hash is below current policy. |

No function in this package reads a clock, draws randomness or performs input or
output. The salt is the caller's, and so is the memory.

## How to choose an entry point

**A login handler calls `phcstring.memory_bytes_for`, then
`phcstring.verify`.** The first reads the cost demand out of a stored string
without deriving anything, so the second can be declined before any memory is
allocated.

**A registration handler calls `argon2.hash_into`, then `phcstring.encode`.**
Use `argon2.rfc9106_low_memory()` unless you have measured something better;
`argon2.rfc9106_high_memory()` is the RFC's other named set.

**Call `argon2.hash_keyed_into` when the protocol has a secret key or associated
data.** `hash_into` is that function with both arguments empty.

**Call `phcstring.needs_rehash` after a successful verify** to find out whether
the stored hash was made under weaker parameters than current policy, so the
password can be re-hashed while it is in hand.

## The rules a user needs

1. **The caller supplies the working memory.** `argon2.memory_bytes(params)`
   says how many bytes a parameter set demands. `hash_into` takes that buffer as
   an argument. A buffer smaller than the demand is
   `Argon2MemoryBufferTooSmall(got, want)` and never a hash computed with less.
   Argon2 with less memory is a different function under the same name, and
   nothing about the 32 bytes it returns would say so.
2. **Price an untrusted hash before verifying it.**
   `phcstring.memory_bytes_for` reads the demand out of an encoded string
   without deriving anything. Without that call, `verify` is a
   denial-of-service endpoint whose cost an attacker writes into your database.
   One buffer can then serve many verifications rather than one allocation each.
3. **`lanes` changes the answer; it does not make this implementation faster.**
   Argon2 with `p=4` and Argon2 with `p=1` are different functions, and a stored
   hash must be verified with the `p` it was made with. This package has no
   threads to spread the lanes over, so it computes them one after another. A
   caller choosing parameters for a server should read the RFC's `p=4` as being
   about the function, and choose `t` and `m` for four lanes in sequence.
4. **A tag from version 0x10 does not verify under version 0x13.** The two
   differ in how the compression function mixes the previous block. A stored PHC
   string carries `v=` for this reason, and decoding one is the only place a
   caller should meet the older value.
5. **The salt must be at least 8 bytes**, and 16 is the recommended length.
   Anything shorter is `Argon2SaltTooShort(got, least)`. Draw it from a random
   number generator; this package draws none.
6. **The output buffer must be exactly `tag_len` bytes.** A tag has one length
   and it is in the parameters. Anything else is
   `Argon2TagBufferWrong(got, want)`.
7. **Out-of-range parameters are refused before anything is computed**, with
   `Argon2MemoryTooSmall(got, least)`, `Argon2TimeCostTooSmall(got)`,
   `Argon2LanesOutOfRange(got)`, `Argon2TagTooShort(got, least)` or
   `Argon2ParameterTooLarge(which, got, most)`, which names a `memory_kib`,
   `time_cost` or `tag_len` past 2³² − 1, the width RFC 9106 hashes each into.
   Build a
   parameter set with `argon2.params`, which performs the checks; writing the
   struct by hand skips them at construction, and `hash_into` and `encode` check
   it again.
8. **A malformed PHC string is refused** with `Argon2BadEncoding(at)`, which
   carries the byte offset where reading stopped, `Argon2UnknownVariant`, or
   `Argon2UnknownVersion(got)`. The three variants this package knows are
   `argon2d`, `argon2i` and `argon2id`; the two versions are 16 and 19.

## Timing behaviour

Verification compares the recomputed tag with the stored one using
`digest.ct_eq` from [crypto-nv](https://novo-lang.org/packages/crypto-nv), which
reads both buffers whole and never stops at the first differing byte. That is
the one comparison in this package that must not leak through timing, and taking
it from crypto-nv means there is a single such loop on the registry for a
reviewer to read.

Argon2i and Argon2id are chosen over Argon2d for password hashing precisely
because their memory access pattern does not depend on the password. See "What
Argon2 is".

## What is not included

- **A build for a microcontroller with no heap allocator.** The buffers here are
  `Bytes`, to agree with crypto-nv, and `Bytes` is a heap object: only
  `bytes.copy_region`, `zero_region`, `fill_region` and `linker_symbol` are
  available in code compiled for such a device, and `bytes.len` and
  `bytes.zeros` are not. The *shape* of this interface is the one a device can
  use and the *type* is not. The firmware version is the same signatures over a
  fixed-capacity value type, which is a separate package rather than a flag on
  this one.
- **bcrypt.** It shares nothing with Argon2 but the phrase "password hashing".
  bcrypt is EksBlowfish's key schedule run many times, with no memory parameter
  at all — its cost is one base-2 logarithm of a round count — so `Argon2Params`
  and `memory_bytes` have no counterpart in it. Its encoding is not the PHC
  format: `$2b$12$…` uses bcrypt's own radix-64 alphabet, packs the salt and the
  tag into one field, and truncates the password at 72 bytes, a property with
  security consequences that needs documenting at its own entry point. And there
  is nothing new that should choose bcrypt: a bcrypt package exists to verify
  what is already stored and to migrate it. It belongs in a package of its own
  whose first line says so.
- **A random number generator.** Draw the salt yourself and pass it in.
- **Threads.** See rule 3.

## Related packages

- [crypto-nv](https://novo-lang.org/packages/crypto-nv) supplies `digest.ct_eq`
  for the tag comparison in `verify`.
- [blake2-nv](https://novo-lang.org/packages/blake2-nv) is BLAKE2b and BLAKE2s,
  the second dependency. Argon2 is defined over BLAKE2b: RFC 9106 section 3.2
  uses it for the initial hash H and for the variable-length H′ that fills the
  first blocks.
- [rand-nv](https://novo-lang.org/packages/rand-nv) draws the salt.
- [hkdf-nv](https://novo-lang.org/packages/hkdf-nv) is the other kind of key
  derivation: it turns one already-strong secret into many keys, and is not a
  substitute for a password hash.

## Test vectors

RFC 9106 is the reference.

`tests/argon2_vectors_tests.nv` carries RFC 9106 section 5: all three variants
at the RFC's own m = 32 KiB, t = 3, p = 4, with its key K and associated data X,
so the two arguments almost nobody passes are exercised by the suite that
defines correctness.

A password hash that is subtly wrong is invisible from the outside. It returns
32 bytes, it verifies against itself, and it is not the function anybody else
computes. The vectors are the only thing that can tell.

The fourth vector is the shape an ordinary caller produces, with no key and no
associated data. It is what pins `hash_into` as `hash_keyed_into` with two empty
arguments rather than something slightly different.

`tests/argon2_edge_tests.nv` adds seven vectors from a second implementation,
written from RFC 9106 in Python over `hashlib.blake2b`, which first reproduced
the three RFC vectors. They cover one lane and two, version 0x10, memory that
is not a multiple of four times the lanes, a segment longer than one address
block of 128 words (the Argon2i path that regenerates the block), a tag past 64
bytes (the H′ chain), a key and associated data with one lane, and an empty
password. It also carries every refusal of the PHC reader, with the byte offset
each reports.

`tests/phcstring_tests.nv` carries a string the reference implementation wrote,
which is what measures the base64 spelling: PHC strips the `=` padding and
`bytes.to_base64` does not.

`tests/argon2_memory_tests.nv` covers the sizing queries and the buffer refusal.

## Speed

One thread, the lanes in sequence. The RFC's second recommended set (64 MiB,
three passes, four lanes) is 196608 blocks, which this implementation computes
at about 3.4 microseconds a block in a compiled program: roughly 0.7 seconds on
the machine the suite was written on. Measure on yours before choosing `t` and
`m`.

## Licence

Apache-2.0. See `LICENSE`.
