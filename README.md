# argon2-nv

**Status: NOT IMPLEMENTED — interface only.**

Every public function below is published with its signature and its
effect row, and every body is `todo()`.  Installing this package works;
calling it panics with `not implemented`.

## What this is

Argon2 — the Password Hashing Competition's winner, RFC 9106 — with
Argon2id as the default and Argon2i and Argon2d nameable, the cost
parameters as a value, hashing to raw bytes and to the PHC string that
goes in a database column, and constant-time verification that takes
that string back.

The one thing that makes it different from every other Argon2 you have
used: **the working memory is the caller's.**  `memory_bytes(params)`
says how many bytes a parameter set demands, `hash_into` takes the
buffer, and `phcstring.memory_bytes_for(row)` reads the demand out of
an encoded hash *without deriving anything* — so a server handed a
stored hash by an untrusted party can decline a four-gigabyte
verification before it allocates one.

## Adding it, and checking it

```bash
novo pkg add argon2-nv        # into your novo.toml
novo pkg build                # type- and effect-check the package
novo test tests --isolate     # RFC 9106 §5, red until the bodies land
```

`novo test` is red today and that is the point of the release: every
assertion below the constants fails with `not implemented:
argon2-nv.<module>.<fn>`.  They turn green one at a time as bodies
land.

## The one example that will work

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
rand-nv, `argon2.hash_into` with `argon2.rfc9106_low_memory()`, and
`phcstring.encode` the result into the column.

## The layer, and the memory

`core`, and the memory is what makes that honest rather than a
technicality.

Argon2 is *defined* by using a lot of memory: that is the whole point
of it, and it is exactly what a `core` package may not help itself to.
Three answers were available, and this package takes the third.

- **Allocate inside, and stay `core` anyway.**  It would pass: the
  effect budget has no `[alloc]` label today, so a package that
  reserved two gigabytes would declare `[]` like any other.  It would
  also be the worst of the three, because a caller handed a PHC string
  by an attacker has no way to find out what it will cost except by
  paying it.
- **Declare `host`.**  Honest about the appetite and wrong about the
  meaning: nothing here touches the machine.  No clock is read, no
  entropy is drawn — the salt is the caller's — nothing is opened.
  Using the effect budget to describe a memory bill would be saying
  something with a vocabulary that does not mean it, and it would put
  password verification out of reach of every `core` consumer.
- **The caller supplies the buffer.**  `memory_bytes(p)` is the bill,
  `hash_into` takes the buffer, and a buffer smaller than the bill is
  `Argon2MemoryBufferTooSmall(got, want)` — never a hash computed with
  less, because Argon2 with less memory is a different function under
  the same name and nothing about the 32 bytes it returns would say so.

What the third answer buys is not tidiness, it is a refusal a caller
can actually make.  A login handler reads the demand, compares it with
its policy, and declines — two lines, no allocation.  It is also what
lets one 64 MiB buffer serve a thousand verifications instead of a
thousand allocations, and what would let a firmware image verify a
passphrase against one static array with no allocator running.

**`tests/embedded_probe.nv` is not here, and its absence is a
statement.**  The buffers are `Bytes`, to agree with crypto-nv, and
`Bytes` is not on the embedded surface: at `@tier(embedded)` only
`bytes.copy_region`, `zero_region`, `fill_region` and `linker_symbol`
are admitted, and `bytes.len` and `bytes.zeros` are not.  So the
*shape* here is the one a device can use and the *type* is not, and a
probe would fail for a reason that has nothing to do with Argon2.  The
firmware version of this package is the same signatures over a
fixed-capacity value type, and that is a second interface rather than a
flag on this one.

**Parallelism is a parameter, not a speedup.**  `lanes` changes the
tag — Argon2 with p=4 and Argon2 with p=1 are different functions, and
a stored hash must be verified with the p it was made with — but it
does not make this implementation faster, because a `core` package has
no threads to spread the lanes over (`[async]` is a host effect).  The
lanes are computed one after another.  A caller choosing parameters for
a server should read the RFC's `p=4` as being about the function and
budget its t and m for four lanes in sequence.

## The load-bearing interface

`argon2.memory_bytes` and `phcstring.memory_bytes_for` — the same
number, asked two ways, and everything else here follows from them
existing at all.

```novo
pub fn memory_bytes(p: Argon2Params) -> Int []
pub fn memory_bytes_for(encoded: Str) -> Result<Int, Argon2Error> []
```

They are two functions rather than one because a caller **should not
have to accept a parameter set in order to price it**.  The first is
for a parameter set you chose; the second is for a row you were handed,
and it answers before anything has been derived, allocated or trusted.
Without the second, `verify` is a denial-of-service endpoint with a
number in it that the attacker writes.

The refusal that goes with them is `Argon2MemoryBufferTooSmall(got,
want)`.  It is the one place in the package where being helpful would
be dangerous: silently hashing in whatever buffer arrived would produce
a tag that verifies against itself and against nothing else in the
world, and a stored table of those is unrecoverable.

## bcrypt is not here, and should not be

The plan's row reads "argon2 / bcrypt".  They belong in two packages,
and the reason is that they share nothing but the phrase "password
hashing":

- bcrypt is EksBlowfish's key schedule run many times.  There is no
  memory parameter at all — its cost is one log2 round count — so
  `Argon2Params`, `memory_bytes` and the whole argument above have no
  counterpart in it, and a shared parameter type would have to become a
  union with half its fields inapplicable.
- Its encoding is not the PHC format.  `$2b$12$…` uses bcrypt's own
  radix-64 alphabet, packs the salt and the tag into one field, and
  truncates the password at 72 bytes — a property with security
  consequences that has to be documented at its own entry point, not in
  a footnote under Argon2's.
- The advice differs.  There is nothing new that should choose bcrypt;
  a bcrypt package exists to verify what is already stored and to
  migrate it.  A package that offered both side by side would be
  offering a choice that has already been made.

So: a `bcrypt-nv` row of its own, `crypto` / `core` / P2, whose README
says "verify and migrate" in its first line.  That is a plan change
this lane records rather than makes.

## The reference implementation

RFC 9106, with the reference implementation at `P-H-C/phc-winner-argon2`
as the second opinion and the source of the test vectors, and
RustCrypto's `argon2` crate as the third.

**Read this before implementing.**  Argon2 is defined over **BLAKE2b**
— RFC 9106 §3.2 uses it for the initial hash H and for the
variable-length H′ that fills the first blocks — and **there is no
BLAKE2b anywhere on the grid.**  crypto-nv 0.1.1 publishes SHA-1,
SHA-256, SHA-512, MD5 and HMAC over each; its plan row names blake3,
not blake2b; and no package on the grid publishes a blake2 of any
kind.  So the primitive this package
needs most does not exist yet, and closing that is the first
implementation task: either a BLAKE2b module inside crypto-nv, which is
where a general-purpose hash with several unrelated consumers belongs,
or a `blake2-nv` row of its own.  It is named here rather than hidden
behind a `todo()` because a lane that discovers it halfway through has
lost a day.

**The test vectors are RFC 9106 §5**, in `tests/argon2_vectors_tests.nv`
now rather than later: all three variants at the RFC's own m=32 KiB,
t=3, p=4, with its key K and associated data X, so the two arguments
almost nobody passes are exercised by the suite that defines
correctness.  Every expected value was recomputed against the reference
implementation before it was written down.  A password hash that is
subtly wrong is invisible from the outside — it returns 32 bytes, it
verifies against itself, and it is not the function anybody else
computes — so the vectors are the only thing that can tell.

The fourth vector is the shape an ordinary caller produces, with no key
and no associated data, and it is what pins `hash_into` as
`hash_keyed_into` with two empty arguments rather than something
slightly different.  `tests/phcstring_tests.nv` carries a string the
reference implementation wrote, which is what measures the base64
spelling: PHC strips the `=` padding and `bytes.to_base64` does not.

## Status

| item | implemented |
| --- | --- |
| the six `ARGON2_*` constants | yes — they are constants |
| `argon2.Argon2Kind`, `.Argon2Version`, `.Argon2Params`, `.Argon2Error` | declared |
| `argon2.kind_name`, `.kind_named` | no |
| `argon2.params`, `.with_version` | no |
| `argon2.rfc9106_high_memory`, `.rfc9106_low_memory` | no |
| `argon2.blocks`, `.memory_bytes` | no |
| `argon2.hash_into`, `.hash_keyed_into` | no |
| `phcstring.Argon2Phc` | declared |
| `phcstring.encode`, `.decode` | no |
| `phcstring.memory_bytes_for` | no |
| `phcstring.verify`, `.verify_keyed`, `.needs_rehash` | no |
| `argon2.Argon2Error.message` | no |
| **BLAKE2b, which all of the above is defined over** | **does not exist on the grid** |

## Licence

Apache-2.0.  See `LICENSE`.
