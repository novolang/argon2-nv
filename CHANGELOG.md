# Changelog

All notable changes to argon2-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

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
