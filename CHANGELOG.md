# Changelog

All notable changes to argon2-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.2 — 2026-12-02

### Changed

- Internal: the first block of the hash calls `math.min` in place of the private `least`. No public signature and no answer changed.

This release requires novo 0.26.10 or later.

## 0.1.1 — 2026-11-29

### Changed

- The BLAKE2b round of Argon2 calls `bits.rotate_right` in place of its private `rotr64`, 3 lines.  No signature of the package and no answer changed; the compiled rotation is the same, 0.32 s for 800 million rotations either way.  The package needs novo-lang 0.26.3 or later, the release that carries the `bits` calls.

## 0.1.0 — 2026-11-01

The first implementation: every body is real, `stability = "experimental"`.

### Added

- Argon2d, Argon2i and Argon2id at versions 0x10 and 0x13, with the key K
  and the associated data X, checked against RFC 9106 section 5's three
  vectors and seven more from an independent reference (see the README).
- The PHC string reader and writer, constant-time `verify` and
  `verify_keyed`, and `needs_rehash`.
- `Argon2Error.Argon2ParameterTooLarge(which, got, most)`. RFC 9106 hashes
  `memory_kib`, `time_cost` and `tag_len` into H0 as four bytes each; past
  2^32 - 1 the number would be truncated and a different function computed
  under the same parameters, and the interface had no refusal for it.
- A dependency on blake2-nv ^0.1, for BLAKE2b.
- `tests/argon2_edge_tests.nv` and `tests/coverage.sh`.

### Changed

- **Breaking, signatures.** The buffers a function writes into are now
  `var`: `argon2.hash_into` and `argon2.hash_keyed_into` (`memory`, `out`)
  and `phcstring.verify` and `phcstring.verify_keyed` (`memory`). The
  compiler refuses a write through a parameter that is not `var` (E2036). A
  caller passing a fresh value (`bytes.zeros(n)`) is unaffected; a caller
  passing its own variable writes `var name` at the call. In
  `tests/phcstring_tests.nv` the working buffer is therefore declared `var`
  and passed as `var mem`; no assertion changed.
- `phcstring.decode` reads a line with no `v=` field as version 0x10, which
  is how the original paper's strings are spelled. `encode` always writes
  the field.
- `phcstring.needs_rehash` is true when the stored variant differs from the
  wanted one, as well as when a cost or the tag is lower or the version is
  older.
- The "RED ON PURPOSE" stamps are removed from the suites.
- The enum documentation counted the refusals wrongly (six and four); it now
  says eight and three.

### Known

- The lanes are computed one after another; there are no threads in a
  `core` package. About 3.4 microseconds a block in a compiled program.
- The working memory still holds password-derived data when a call returns;
  wiping it is the caller's.
- No device build: the buffers are `Bytes`.

This release requires novo 0.23.0 or later.

## 0.0.2 — 2026-09-12

### Changed — The README is rewritten in plain technical-writer prose; no signature changed.

## 0.0.1 — 2026-09-10

The **interface**: every signature and every effect row, and no bodies.
`stability = "draft"`, and the release is recorded `implemented = false`.

### Added

- `argon2` — the three variants, the specification version, the cost
  parameters as a checked value, RFC 9106 §4's two recommended presets,
  and hashing into a caller's buffer. `hash_keyed_into` carries the key
  K and the associated data X that §3.1 defines and almost nobody uses.
- **The working memory is the caller's.** `memory_bytes(p)` is the
  bill and `Argon2MemoryBufferTooSmall(got, want)` is the refusal, so
  a hash is never computed with less memory than it names. The README
  argues the decision against the two alternatives under "The layer,
  and the memory".
- `phcstring` — the encoded string in both directions, constant-time
  verification that takes it, and `needs_rehash` for the upgrade path.
- `phcstring.memory_bytes_for` — the demand read out of an untrusted
  encoded hash **without deriving anything**, so a server can decline a
  four-gigabyte verification before it allocates one. This and
  `argon2.memory_bytes` are the package's load-bearing interface.
- `tests/argon2_vectors_tests.nv` — RFC 9106 §5's three vectors with
  the key and the associated data, plus the unkeyed shape an ordinary
  caller produces. Every value recomputed against the reference
  implementation before it was written down.
- `tests/argon2_memory_tests.nv` — the bill, the rounding to a multiple
  of 4 × lanes, and every parameter range §3.1 imposes.
- `tests/phcstring_tests.nv` — a string the reference implementation
  wrote, decoded and re-encoded byte for byte, which is what measures
  the unpadded base64 the format requires and `bytes.to_base64` does
  not emit.

### Known

- **Argon2 is defined over BLAKE2b and there is no BLAKE2b on the
  grid.** crypto-nv 0.1.1 publishes SHA-1, SHA-256, SHA-512, MD5 and
  HMAC over each; its plan row names blake3; there is no blake2 row at
  all. Closing that — in crypto-nv, or as a package of its own — is the
  first implementation task, and it is named here rather than hidden
  behind a `todo()`.
- **No `@tier(embedded)` claim and no embedded probe.** The buffers are
  `Bytes` to agree with crypto-nv, and `Bytes` is not on the embedded
  surface. The shape is the one a device can use; the type is not.
- **Lanes do not run in parallel.** `p` changes the tag, as it must,
  but a `core` package has no threads, so the lanes are computed in
  sequence and `p=4` costs four lanes' time.
- bcrypt is named in the plan's row and is not in this package. The
  README says why it should be a row of its own.
