# CryptoURI

[Read the specification](cryptouri.md) or inspect the
[Internet-Draft source](draft-arcieri-cryptouri-00.xml).
A CryptoURI carries the bytes of a cryptographic object along with its
type and algorithm. The same object has a URI form and a dash-separated
token form. Both have a Bech32m checksum.

This is a working draft. Start with the [ML-KEM example](cryptouri.md#example),
[public key fingerprints](cryptouri.md#public-key-fingerprints), and the
[constant-time implementation guide](cryptouri.md#constant-time-implementation).
The draft draws on the discussions of [purpose](https://github.com/cryptouri/cryptouri-spec-old/issues/1)
and [namespaces](https://github.com/cryptouri/cryptouri-spec-old/issues/2).
The [Rust implementation at e934b82](https://github.com/cryptouri/cryptouri.rs/tree/e934b820b92124947c4a443908815db254b30bb2)
provides the original object types and framing. It uses Bech32, accepts
free-form text after `#`, and lacks the proposed ML-KEM types. The draft
uses the RFC 3986 grammar for URI fragments.

## Render the Internet-Draft

Edit [cryptouri.md](cryptouri.md) for both GitHub and the Internet-Draft.
[draft.md](draft.md) includes that file and supplies the draft metadata,
references, and IANA considerations. Use
[Mmark 2.2.52](https://github.com/mmarkdown/mmark/releases/tag/v2.2.52)
from the repository root. Rendering works offline.

```sh
mmark draft.md > draft-arcieri-cryptouri-00.xml
```

Include the generated XML in the same change. To check it locally, run
the following command in a shell with `pipefail` enabled.

```sh
mmark draft.md | diff -u draft-arcieri-cryptouri-00.xml -
```

The [Internet-Draft workflow](.github/workflows/draft.yml) rejects
renderer warnings, missing or stale XML, and XML that fails the RFCXML v3
schema. It runs on pull requests and pushes to `main`. Rendering a draft
does not submit it to the IETF.

## Test vectors

All keys here are public test data. Never use them in a deployment.
Each of the 26 records in [vectors.txt](vectors.txt) has three lines,
in order, separated from the next record by a blank line.

1. Payload bytes in hexadecimal.
2. Canonical Bech32m URI.
3. Canonical Bech32m token.

For each ML-KEM parameter set the seed comes first, followed by the
corresponding encapsulation key. Each seed is an ascending sequence of
64 bytes. The following lengths count all characters in either form,
excluding the line ending.

| Parameter set | Seed bytes (hex) | Seed characters | Public key characters |
| --- | --- | ---: | ---: |
| ML-KEM-512 | `40` through `7f` | 133 | 1310 |
| ML-KEM-768 | `00` through `3f` | 133 | 1925 |
| ML-KEM-1024 | `80` through `bf` | 134 | 2540 |

Records 7 through 18 cover the eight other types and the four HKDF
output algorithms. The Ed25519 seed, public key, and signature come from
RFC 8032, Section 7.1, TEST 1. The SHA-256 input is the ASCII string
`abc`.

### Fingerprint vectors

Records 19 through 26 give two fingerprints per public key in the order
below. Each native fingerprint is followed by the optional SPKI fingerprint
for the same key.

To reproduce a native fingerprint, hash the public key URI exactly as
written, excluding its line ending. Decoding the corresponding token or
appending `#example` to the URI and then canonicalizing must give the same
result. For example, the ML-KEM-768 public key is on line 14.

```sh
sed -n '14p' vectors.txt | tr -d '\r\n' | openssl dgst -sha256
```

To reproduce an SPKI fingerprint, concatenate the DER prefix below and
the raw public key, then hash the resulting bytes with SHA-256. Decode
both hexadecimal strings to bytes before concatenating them.

| Algorithm | DER prefix (hex) |
| --- | --- |
| `mlkem512` | `30820332300b06096086480165030404010382032100` |
| `mlkem768` | `308204b2300b0609608648016503040402038204a100` |
| `mlkem1024` | `30820632300b06096086480165030404030382062100` |
| `ed25519` | `302a300506032b6570032100` |

For a verification test, encode the native digest with the SPKI prefix
and recompute the Bech32m checksum. An SPKI implementation can decode
this string but must reject it when checking the key's SPKI.

### Invalid encodings

Reject each line in [invalid.txt](invalid.txt) independently. Line 7
uses the token parser. All other lines use the URI parser.

| Lines | Reason for rejection |
| --- | --- |
| 1-3 | Short seed, seed presented as a public key, or KEM used as a signature |
| 4 | Nonzero padding with a correct checksum |
| 5 | Bech32 checksum |
| 6 | Changed parameter set with the original checksum |
| 7 | Token with a fragment |
| 8-15 | Invalid combination, length, or unknown algorithm with a correct checksum |
| 16-17 | Altered check symbol or uppercase data symbol |
| 18-20 | Missing target, symmetric key target, or unsupported hash algorithm |
| 21-22 | Short native digest or oversized SPKI digest |
| 23 | Native target changed to `spki` without recomputing the checksum |
