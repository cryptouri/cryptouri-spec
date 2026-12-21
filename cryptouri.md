# CryptoURI

A CryptoURI encodes one cryptographic object. The prefix tells a reader
what the object is and which algorithm can use it. For example,
`crypto:pub:key:mlkem768:` introduces an ML-KEM-768 encapsulation key.
Changing `pub` to `sec` would name a different object with a different
length and checksum.

A CryptoURI is self-contained. Reading it requires no network lookup.
Parsing a key neither uses the key nor requests an operation. The same
object can also be written as a dash-separated token for use where a
colon would have special meaning.

The key words "MUST", "MUST NOT", and "MAY" in this document are to be
interpreted as described in BCP 14
([RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) and
[RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)) when, and only
when, they appear in all capitals, as shown here.

## Example

Take the 64 bytes from `00` through `3f` in ascending hexadecimal order
as an ML-KEM-768 seed. This is public test data. Join the two lines of
each example without inserting any whitespace.

```text
crypto:sec:key:mlkem768:qqqsyqcyq5rqwzqfpg9scrgwpugpzysnzs23v9ccryd
pk8qarc0jqgfzyvjz2f389q5j52ev95hz7vp3xgengdfkxuurjw3m8s7nu0canxns4
```

The last colon separates the human-readable part (HRP),
`crypto:sec:key:mlkem768`, from 103 data symbols and six check symbols.
The token form encodes the same seed.

```text
crypto-sec-key-mlkem768-qqqsyqcyq5rqwzqfpg9scrgwpugpzysnzs23v9ccryd
pk8qarc0jqgfzyvjz2f389q5j52ev95hz7vp3xgengdfkxuurjw3m8s7nu0cjle6xd
```

The data symbols are identical. The HRP changed, so the encoder MUST
recompute the checksum. In this example it changes from `anxns4` to
`jle6xd`.

## Syntax

The URI uses the scheme `crypto` and a rootless path under
[RFC 3986](https://www.rfc-editor.org/rfc/rfc3986). It has no authority
or query. The token uses only unreserved characters. Both forms use
lowercase ASCII before any fragment.

The grammar uses ABNF (RFC 5234 and RFC 7405). The rule `fragment`
comes from RFC 3986, Section 3.5. The rule `symbol` lists the alphabet
by ASCII range. The encoding procedure gives the numeric order.

```abnf
crypto-uri = uri-hrp ":" body [ "#" fragment ]
token      = token-hrp "-" body
uri-hrp    = %s"crypto:" uri-kind ":" alg [ "+" alg ] /
             %s"crypto:fingerprint:" target %s":sha256"
token-hrp  = %s"crypto-" token-kind "-" alg [ "_" alg ] /
             %s"crypto-fingerprint-" target %s"-sha256"
uri-kind   = %s"pub:key" / %s"sec:key" / %s"hash" / %s"sig"
token-kind = %s"pub-key" / %s"sec-key" / %s"hash" / %s"sig"
target     = %s"mlkem512" / %s"mlkem768" / %s"mlkem1024" /
             %s"ed25519" / %s"spki"
alg        = 1*(%x61-7A / %x30-39)
body       = *symbol check
check      = 6symbol
symbol     = %x30 / %x32-39 / %x61 / %x63-68 / %x6A-6E /
             %x70-7A
```

The last six symbols of the body are the Bech32m checksum. The preceding
symbols encode one binary payload. Parsers MUST check the original
spelling before any case folding, percent decoding, or form decoding.
In particular, `+` is literal.

A URI fragment is an optional comment. The checksum excludes the `#`
and everything after it. A parser MAY return the comment separately.
If returned, it preserves percent escapes as written. Canonical
serialization omits it. Tokens MUST NOT have a fragment.

## Object types

The HRP determines the meaning and length of the payload.
A decoder MUST reject unsupported combinations and incorrect
lengths. It MUST NOT infer the algorithm from the number of bytes.
The optional suffix introduced by `+` or `_` is permitted only for the
HKDF combinations below. All payloads use raw bytes without ASN.1 or
length prefixes.

### ML-KEM keys

For each algorithm below, the URI HRPs are `crypto:pub:key:` followed by
the algorithm for an encapsulation key and `crypto:sec:key:` followed by
the algorithm for a seed. The lengths in the table are in bytes.

| Algorithm | Parameter set | Public key | Secret seed |
| --- | --- | ---: | ---: |
| `mlkem512` | ML-KEM-512 | 800 | 64 |
| `mlkem768` | ML-KEM-768 | 1184 | 64 |
| `mlkem1024` | ML-KEM-1024 | 1568 | 64 |

The public payload is exactly the encapsulation key `ek` returned by
ML-KEM.KeyGen in [FIPS 203](https://doi.org/10.6028/NIST.FIPS.203),
Section 7.1. Table 3 gives its length. Before encapsulation, apply the
encapsulation key check in Section 7.2. A correct length and checksum
alone cannot establish that the key is valid.

The secret payload is the 32-byte value `d` followed by the 32-byte
value `z`, in the input order of FIPS 203, Algorithm 16. This is the
seed representation described in
[RFC 9935](https://www.rfc-editor.org/rfc/rfc9935), Section 6, with
the surrounding ASN.1 encoding omitted. A library can regenerate
the key pair from these bytes and the named parameter set. An expanded
decapsulation key `dk` is invalid in this field. An encoder with only
an expanded key cannot substitute any 64 bytes of it for the seed.

For example, the ML-KEM-768 seed above and its corresponding public
key both use the label `mlkem768`. Their complete encodings occupy
133 and 1925 characters respectively. The prefix makes this difference
predictable before the decoder reads any secret data.

### Other objects

The following table omits the common `crypto:` prefix. Sizes are in
bytes. All `sec:key` payloads are secret. A digest or signature may
itself authorize an action, so `hash` and `sig` imply no permission
to disclose their contents.

| Type | Size | Binary object |
| --- | ---: | --- |
| `hash:sha256` | 32 | SHA-256 digest |
| `sec:key:aes128gcm` | 16 | AES-128-GCM key |
| `sec:key:aes256gcm` | 32 | AES-256-GCM key |
| `sec:key:chacha20poly1305` | 32 | ChaCha20-Poly1305 key |
| `sec:key:hkdfsha256` | 32 | HKDF-SHA-256 input key material |
| `pub:key:ed25519` | 32 | RFC 8032 public key |
| `sec:key:ed25519` | 32 | RFC 8032 secret seed |
| `sig:ed25519` | 64 | RFC 8032 signature, R followed by S |

An HKDF key MAY specify one intended output algorithm from `aes128gcm`,
`aes256gcm`, `chacha20poly1305`, and `ed25519`. For example,
`hkdfsha256+aes256gcm` still encodes 32 bytes of input key material.
The token form uses `hkdfsha256_aes256gcm`. The consuming protocol
specifies the salt, context, and output length under RFC 5869.
Parsing or serializing a key never runs the KDF.

A `crypto:hash:sha256:` URI carries a digest without identifying its
input. A public key fingerprint also identifies the representation
used to compute the digest.

## Public key fingerprints

A fingerprint has the URI prefix `crypto:fingerprint:<target>:sha256:`
or the token prefix `crypto-fingerprint-<target>-sha256-`. The target
names the public key algorithm for a native fingerprint or the
representation `spki` for an optional SPKI fingerprint.

In both forms, the payload MUST be the 32 bytes of the SHA-256 digest,
in order. Encode those bytes as 52 data symbols followed by six Bech32m
check symbols. The checksum covers the fingerprint's own HRP and data.

### Native fingerprints

The input to SHA-256 MUST be the canonical public key URI, including
its algorithm label and its six Bech32m check symbols. For example, the
fingerprint of an ML-KEM-768 key commits to the literal prefix
`crypto:pub:key:mlkem768:` as well as the encoded key.

1. Start with a public key and its algorithm. For text input, decode
   and validate the original URI or token first, including its checksum.
   Reject any object other than a public key. For a key pair, use the
   public key alone. Never hash a secret key or seed.
2. Encode the key as a lowercase, colon-separated `crypto:pub:key:`
   URI using the Bech32m rules in this specification. Omit the fragment
   and its `#`. When converting a token, recompute the checksum for the
   URI HRP. Replacing the dashes alone leaves the wrong checksum.
3. Hash the exact ASCII bytes from the first `c` through the last check
   symbol. Append no whitespace, line ending, or NUL byte. Use the same
   algorithm label as the public key for the fingerprint target.

The canonical encoding for this calculation is fixed by these rules.
An implementation MAY stream the URI bytes directly into SHA-256.

For the ML-KEM-768 seed in the opening example, the public key URI
occupies 1925 bytes. Its native fingerprint occupies 93 characters.
Join the lines without whitespace.

```text
crypto:fingerprint:mlkem768:sha256:
neuhte72czdghe2ylxvwzpwa0gfxtxxqzyn0rwl5w4jm7jy95s7q925hd7
```

### Optional SPKI fingerprints

Implementations MAY support the target `spki`. Its digest is SHA-256
over the complete DER encoding of one SubjectPublicKeyInfo (SPKI),
including the outer sequence, algorithm identifier, and public key
bit string. This is the SPKI fingerprint described in
[RFC 7469, Section 2.4](https://www.rfc-editor.org/rfc/rfc7469#section-2.4).
The key algorithm need not have a CryptoURI label.

When the SPKI comes from a certificate, hash the exact DER bytes of
the SPKI field alone. Preserve the algorithm parameters and public key
encoding. Exclude the rest of the certificate and any PEM armor.

An encoder given a precomputed SHA-256 SPKI digest MUST use those 32
bytes directly, without hashing them again. Decode any hexadecimal or
Base64 representation to bytes first. Carrying such a digest requires
no ASN.1 parser. The following fingerprint uses the same ML-KEM-768
key with its SPKI encoding from RFC 9935. Join the lines as before.

```text
crypto:fingerprint:spki:sha256:
cglz8hfafpdfy4kd5zf43f9zsmsqkdeakyrkr6kln8m3qeyu5vwqxg646d
```

### Verification

Obtain the expected fingerprint from a trusted source. The verifier
MUST check the fingerprint kind, target, and hash algorithm. For a
native fingerprint, the target MUST match the candidate public key's
algorithm. Recompute the digest from the candidate's canonical public
key URI or DER SPKI, as selected by the expected target. Verification
MUST fail on any mismatch in the 32 digest bytes or any unsupported
target. Never retry with a different representation or accept a
generic `hash` object in place of a fingerprint.

## Encoding

Use the alphabet and polymod operation in [BIP 173](https://bips.dev/173/)
and the Bech32m checksum constant in [BIP 350](https://bips.dev/350/).
CryptoURI uses its own separators and imposes no format-wide length
limit on the HRP, payload, or complete string. A Bitcoin address decoder
that enforces the BIP 173 length limits can reject a valid CryptoURI.

1. Select the HRP for the object and desired form. Exclude the final
   separator. For a token, replace each colon inside the HRP with a dash
   and the HKDF plus sign, if present, with an underscore.
2. Read the payload most significant bit first, preserving byte order.
   Split it into five-bit words. Pad the last word on the right with zero
   bits. For N bytes the number of words is the ceiling of 8N/5.
3. Expand the HRP into the high three bits of each ASCII byte in order,
   one zero word, and the low five bits of each byte in order.
   Append the data words and six zero words. Apply BIP 173 polymod
   and XOR the result with `0x2bc830a3`. The six zeros reserve the
   30 bits that will hold the checksum.
4. Split the 30-bit result into six five-bit words, most significant
   first. Write the HRP and the final separator, followed by the data
   words and the check words. The alphabet below gives the character
   for each word in order, starting at zero. For secrets, use the
   constant-time selection method below or an equivalent method.

```text
qpzry9x8gf2tvdw0s3jn54khce6mua7l
```

For an HRP of H characters and a payload of N bytes, the encoded length
before a fragment is `H + 1 + ceil(8N / 5) + 6`. Each complete group of
five bytes becomes eight symbols. To avoid overflowing an intermediate
product, split N into `5q + r`, where `0 <= r < 5`. The data then takes
`8q + ceil(8r / 5)` symbols. Check all additions and multiplications.
An implementation MAY enforce a local resource budget. Reject an
oversized input without truncating it. Check the expected length for
the type before allocating payload storage.

## Decoding

1. Select the expected form. Identify a supported HRP and its final
   separator. Determine the body extent from the public framing and
   length rules for the type. Validate any trailing URI fragment separately.
   Neither separator nor the fragment marker occurs in the alphabet.
2. Map the body to five-bit words. Apply polymod to the expanded HRP
   followed by the entire body, including the six check words.
   The result MUST equal `0x2bc830a3`.
3. Discard the six check words. Recover whole bytes from the remaining
   bits, most significant first. Reject five or more leftover bits or any
   nonzero leftover bit. Reject an incorrect byte count for the type.
4. Return the type, any fingerprint target or intended derivation
   algorithm, and the bytes. Return the comment separately if requested.

A decoder MUST reject any failed check before returning an object.
Before use, the caller MUST check the kind, algorithm, and any specified
HKDF output algorithm against the intended operation.
Two encodings refer to the same object when their types, algorithms,
fingerprint targets, and binary payloads agree.

## Constant-time implementation

A secret key is exposed to the text codec on its way into and out of
storage. A table lookup indexed by a key byte or a five-bit word can
reveal information through the cache. Branches in the checksum loop
can do the same even when the alphabet conversion is constant-time.

Implementations MUST use constant-time Bech32m encoding and decoding for
secret objects. Protect the payload, the six check symbols, intermediate
words, and checksum state. This includes malformed bodies.

The form, HRP, buffer sizes, and body length are public. So are the
optional comment and its location. For a fixed public layout, secret
values MUST NOT affect control flow, memory addresses, or the operands
of instructions whose latency depends on those operands. A decoder
can reveal the final success or failure.
It MUST NOT reveal the position of the first invalid symbol.

The following Rust examples illustrate one implementation. Other
implementations can meet the same requirements.

### Establish the public layout

Parse the public type from the front. For a fixed-size object, compute
the body end from its byte count. Only at that offset can a URI fragment
begin. For a variable-length secret, obtain the extent from public framing
or examine the entire input using masked selection. Avoid searching
backward through secret text for a delimiter or stopping at the first
unexpected byte. An implementation can reject an unsupported public type,
an impossible public length, or insufficient buffer space immediately.

### Select symbols without secret indices

For two bytes `x` and `y`, their XOR is in the range 0 through 255.
Subtracting one in a 16-bit unsigned register gives 65535 for equality
and at most 254 otherwise. The high byte is therefore an all-ones or
all-zeros mask.

```rust
fn eq_mask(x: u8, y: u8) -> u8 {
    u16::from(x ^ y).wrapping_sub(1).to_be_bytes()[0]
}
```

To encode a five-bit word, visit all 32 entries in public order.
Exactly one mask keeps its character. This works for the data and the
checksum alike.

```rust
const ALPHABET: &[u8; 32] = b"qpzry9x8gf2tvdw0s3jn54khce6mua7l";

fn encode_symbol(word: u8) -> u8 {
    let mut byte = 0;
    for (i, &c) in (0u8..32).zip(ALPHABET) {
        byte |= c & eq_mask(i, word);
    }
    byte
}
```

To decode, compare the input with every character and select its
index. The lowercase alphabet rejects uppercase spellings. A missing
match contributes zero to the checksum calculation and sets the
accumulated error `bad`. The separate match mask distinguishes an
invalid character from `q`, whose index is zero.

```rust
fn decode_symbol(byte: u8, bad: &mut u32) -> u8 {
    let mut word = 0;
    let mut found = 0;
    for (i, &c) in (0u8..32).zip(ALPHABET) {
        let mask = eq_mask(c, byte);
        word |= i & mask;
        found |= mask;
    }
    *bad |= u32::from(!found);
    word
}
```

An optimized implementation can pack eight characters into each of four
64-bit constants. Use masks from the top two bits of the word to select
a constant. Then use the remaining three bits to select halves with
fixed shifts of 32, 16, and 8 bits. Load all candidate constants from
public addresses. A secret index into the packed array would reintroduce
the original problem.

### Update the checksum without secret branches

Start with a 30-bit state of 1. Each BIP 173 polymod step shifts in five
bits. The outgoing five bits select generator polynomials. To apply all
five operations unconditionally, negate each outgoing bit modulo 2^32.
The resulting mask keeps the corresponding generator for a one bit and
contributes zero for a zero bit.

```rust
const GENERATORS: [u32; 5] =
    [0x3b6a57b2, 0x26508e6d, 0x1ea119fa, 0x3d4233dd, 0x2a1462b3];

fn step(state: u32, word: u8) -> u32 {
    let mut top = state >> 25;
    let mut next = ((state & 0x01ff_ffff) << 5) ^ u32::from(word);
    for generator in GENERATORS {
        next ^= generator & (top & 1).wrapping_neg();
        top >>= 1;
    }
    next
}
```

### Regroup and validate the whole body

The public bit count determines when to emit a byte or word. During
encoding, append eight bits at a time and emit five bits while available.
Right-pad the last partial word with zeros. During decoding, append five
bits at a time and emit eight bits when available. At most seven bits
can remain before adding a word, so a 16-bit window suffices.

The following decoder starts with the state after the expanded HRP.
`data` excludes the six check symbols in `check`. The caller has already
validated the public lengths and provided exactly `floor(5D / 8)` bytes
of private scratch storage in `out` for D data symbols. Only data words
produce bytes. All words contribute to the final state.

```rust
fn decode_body(
    mut state: u32,
    data: &[u8],
    check: &[u8; 6],
    out: &mut [u8],
) -> bool {
    let mut bad = 0;
    let mut window = 0u16;
    let mut bits = 0;
    let mut written = 0;

    // Any previous high bits fall outside the next emitted byte.
    for &byte in data {
        let word = decode_symbol(byte, &mut bad);
        state = step(state, word);
        window = (window << 5) | u16::from(word);
        bits += 5;
        if bits >= 8 {
            bits -= 8;
            out[written] = (window >> bits) as u8;
            written += 1;
        }
    }

    // Include every check symbol even if a data symbol was invalid.
    for &byte in check {
        state = step(state, decode_symbol(byte, &mut bad));
    }

    // At most four zero padding bits can complete a data word.
    bad |= u32::from(bits >= 5);
    bad |= u32::from(window & ((1u16 << bits) - 1));
    bad |= state ^ 0x2bc8_30a3;
    bad == 0
}
```

Release the object only on success. Clear temporary secret buffers on
every exit. Check optimized machine code on each supported target.
Compilers can turn selection expressions into branches or indexed loads.
Compare instruction and memory-address traces for equal-length inputs,
including malformed bodies with errors at different offsets. A matching
set of test traces alone cannot establish constant-time behavior.

## Test vector for long inputs

To test the checksum independently of the object types, use 257
lowercase ASCII `x` characters as the HRP and `:` as the separator.
Repeat the sequence of bytes from 0 through 255 in ascending order
32 times. The resulting 8192 bytes occupy 13108 symbols with four
zero padding bits. The Bech32m check symbols are `96r448`. The entire
encoding is 13372 characters long. This synthetic HRP does not name a
CryptoURI type, so only the underlying codec should accept it.

## Security Considerations

A secret URI or token conveys the secret itself. Handle both forms as
key material. Avoid URL handlers, logs, command histories, and diagnostics
that record the input. Minimize copies. The constant-time requirements
above cover both reading and writing secrets. They do not hide length.

The checksum detects transcription errors. Anyone who can change the data
can also recompute it. Authenticate the source before trusting an object.
Do not rely on the error detection bounds for 90-character Bech32 strings
when processing longer encodings. Never use a comment to select a trusted
identity, grant authority, or override an algorithm.
