%%%
title = "CryptoURI: Checksummed Text Encodings for Cryptographic Objects"
abbrev = "CryptoURI"
ipr = "trust200902"
area = "Security"
date = 2026-12-21T00:00:00Z
indexInclude = false

[seriesInfo]
name = "Internet-Draft"
value = "draft-arcieri-cryptouri-00"
status = "informational"
stream = "IETF"

[[author]]
initials = "T."
surname = "Arcieri"
fullname = "Tony Arcieri"
organization = "iqlusion"
[author.address]
email = "tony@iqlusion.io"
%%%

.# Abstract

CryptoURI represents cryptographic objects as self-contained URIs and
dash-separated tokens. A Bech32m checksum covers the kind of object,
the algorithm, and the payload. This document defines encodings for
ML-KEM encapsulation keys and secret seeds, as well as symmetric keys,
key derivation inputs, digests, and Ed25519 objects. It defines public
key fingerprints over canonical URIs, an optional encoding for SPKI
fingerprints, and constant-time handling of secret values.

{mainmatter}

# Conventions and References

This document follows BCP 14 [@!RFC2119] [@!RFC8174]. It uses the URI
syntax of [@!RFC3986] and ABNF as defined by
[@!RFC5234] and [@!RFC7405]. The checksum follows [@!BIP173] and [@!BIP350].
ML-KEM keys follow [@!FIPS203] with the seed order of [@!RFC9935].
HKDF is defined in [@!RFC5869] and Ed25519 in [@!RFC8032].
Fingerprints use SHA-256 [@!FIPS180-4]. The optional SPKI form carries
the digest described in Section 2.4 of [@RFC7469].

{{cryptouri.md}}

# IANA Considerations

This document requests no IANA action. The `crypto` URI scheme is a
proposal for use by applications that agree on this format.

{backmatter}

<reference anchor="FIPS180-4" target="https://doi.org/10.6028/NIST.FIPS.180-4">
  <front>
    <title>Secure Hash Standard</title>
    <author><organization>National Institute of Standards and Technology</organization></author>
    <date year="2015" month="August"/>
  </front>
  <seriesInfo name="FIPS" value="180-4"/>
</reference>

<reference anchor="RFC7469" target="https://www.rfc-editor.org/rfc/rfc7469">
  <front>
    <title>Public Key Pinning Extension for HTTP</title>
    <author initials="C." surname="Evans"/>
    <author initials="C." surname="Palmer"/>
    <author initials="R." surname="Sleevi"/>
    <date year="2015" month="April"/>
  </front>
  <seriesInfo name="RFC" value="7469"/>
</reference>

<reference anchor="RFC2119" target="https://www.rfc-editor.org/rfc/rfc2119">
  <front>
    <title>Key words for use in RFCs to Indicate Requirement Levels</title>
    <author initials="S." surname="Bradner"/>
    <date year="1997" month="March"/>
  </front>
  <seriesInfo name="RFC" value="2119"/>
</reference>

<reference anchor="RFC8174" target="https://www.rfc-editor.org/rfc/rfc8174">
  <front>
    <title>Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words</title>
    <author initials="B." surname="Leiba"/>
    <date year="2017" month="May"/>
  </front>
  <seriesInfo name="RFC" value="8174"/>
</reference>

<reference anchor="RFC3986" target="https://www.rfc-editor.org/rfc/rfc3986">
  <front>
    <title>Uniform Resource Identifier (URI): Generic Syntax</title>
    <author initials="T." surname="Berners-Lee"/>
    <author initials="R." surname="Fielding"/>
    <author initials="L." surname="Masinter"/>
    <date year="2005" month="January"/>
  </front>
  <seriesInfo name="RFC" value="3986"/>
</reference>

<reference anchor="RFC5234" target="https://www.rfc-editor.org/rfc/rfc5234">
  <front>
    <title>Augmented BNF for Syntax Specifications: ABNF</title>
    <author initials="D." surname="Crocker" role="editor"/>
    <author initials="P." surname="Overell"/>
    <date year="2008" month="January"/>
  </front>
  <seriesInfo name="RFC" value="5234"/>
</reference>

<reference anchor="RFC7405" target="https://www.rfc-editor.org/rfc/rfc7405">
  <front>
    <title>Case-Sensitive String Support in ABNF</title>
    <author initials="P." surname="Kyzivat"/>
    <date year="2014" month="December"/>
  </front>
  <seriesInfo name="RFC" value="7405"/>
</reference>

<reference anchor="RFC5869" target="https://www.rfc-editor.org/rfc/rfc5869">
  <front>
    <title>HMAC-based Extract-and-Expand Key Derivation Function (HKDF)</title>
    <author initials="H." surname="Krawczyk"/>
    <author initials="P." surname="Eronen"/>
    <date year="2010" month="May"/>
  </front>
  <seriesInfo name="RFC" value="5869"/>
</reference>

<reference anchor="RFC8032" target="https://www.rfc-editor.org/rfc/rfc8032">
  <front>
    <title>Edwards-Curve Digital Signature Algorithm (EdDSA)</title>
    <author initials="S." surname="Josefsson"/>
    <author initials="I." surname="Liusvaara"/>
    <date year="2017" month="January"/>
  </front>
  <seriesInfo name="RFC" value="8032"/>
</reference>

<reference anchor="BIP173" target="https://bips.dev/173/">
  <front>
    <title>Base32 address format for native v0-16 witness outputs</title>
    <author initials="P." surname="Wuille"/>
    <author initials="G." surname="Maxwell"/>
    <date year="2017"/>
  </front>
  <seriesInfo name="BIP" value="173"/>
</reference>

<reference anchor="BIP350" target="https://bips.dev/350/">
  <front>
    <title>Bech32m format for v1+ witness addresses</title>
    <author initials="P." surname="Wuille"/>
    <date year="2021"/>
  </front>
  <seriesInfo name="BIP" value="350"/>
</reference>

<reference anchor="FIPS203" target="https://doi.org/10.6028/NIST.FIPS.203">
  <front>
    <title>Module-Lattice-Based Key-Encapsulation Mechanism Standard</title>
    <author><organization>National Institute of Standards and Technology</organization></author>
    <date year="2024" month="August"/>
  </front>
  <seriesInfo name="FIPS" value="203"/>
</reference>

<reference anchor="RFC9935" target="https://www.rfc-editor.org/rfc/rfc9935">
  <front>
    <title>Internet X.509 Public Key Infrastructure - Algorithm Identifiers for the Module-Lattice-Based Key-Encapsulation Mechanism (ML-KEM)</title>
    <author initials="S." surname="Turner"/>
    <author initials="P." surname="Kampanakis"/>
    <author initials="J." surname="Massimo"/>
    <author initials="B. E." surname="Westerbaan"/>
    <date year="2026" month="March"/>
  </front>
  <seriesInfo name="RFC" value="9935"/>
</reference>
