# DoIP Security and TLS

## 1. Introduction

As automotive diagnostic communication moves from traditional in-vehicle networks to Ethernet and IP-based networks, network security becomes an increasingly important design consideration.

DoIP enables diagnostic communication over IP networks. Compared with traditional point-to-point diagnostic connections, IP-based communication introduces additional security considerations, including:

- Network access control.
- Authentication of communication endpoints.
- Protection against unauthorized diagnostic access.
- Confidentiality and integrity of diagnostic communication.
- Certificate and key management.
- Secure communication channel establishment.

Transport Layer Security (TLS) is one of the technologies used to protect communication over IP networks.

However, it is important to distinguish between securing the communication channel and authorizing diagnostic operations. A secure TLS connection does not automatically mean that every UDS service is permitted.

This document reviews the security concepts relevant to DoIP and explains how TLS and diagnostic authorization fit into an automotive diagnostic architecture.

**Reference:** ISO 13400-2:2025 and relevant TLS specifications. Exact security requirements and supported configurations must be checked against the applicable standard and vehicle implementation.

## 2. Security Considerations in DoIP

A typical DoIP environment involves external diagnostic equipment communicating with a vehicle through an IP-based network.

Potential security risks include:

| Security Risk | Description | Potential Impact |
|---|---|---|
| Unauthorized diagnostic access | An untrusted tester attempts to access vehicle diagnostic functions. | Unauthorized reading or modification of ECU data. |
| Impersonation | An endpoint pretends to be a legitimate tester or vehicle. | Communication with an untrusted endpoint. |
| Message modification | Diagnostic communication is modified during transmission. | Incorrect or malicious diagnostic operations. |
| Eavesdropping | Diagnostic traffic is observed by an unauthorized party. | Exposure of sensitive diagnostic information. |
| Replay attacks | Previously captured communication is transmitted again. | Repetition of operations or exploitation of protocol weaknesses. |
| Denial of Service | Excessive or malformed traffic consumes communication resources. | Diagnostic communication becomes unavailable. |
| Certificate or key compromise | Cryptographic credentials are exposed or mismanaged. | Loss of trust in the secure communication system. |

These risks should be considered across the complete diagnostic system, including the tester, network infrastructure, DoIP entity, gateway, and target ECU.

## 3. Security Architecture

Security should not be treated as a single feature implemented by the DoIP message parser.

A practical security architecture may involve several layers:

```text
+--------------------------------------+
|       Diagnostic Application         |
|                                      |
|  Diagnostic Session Management       |
|  Service Authorization               |
|  Security Access / Authentication    |
+--------------------------------------+
|          UDS / Diagnostic Layer       |
+--------------------------------------+
|               DoIP                   |
|                                      |
|  Message Validation                  |
|  Routing Activation                  |
|  Connection Management               |
+--------------------------------------+
|       Secure Transport (TLS)          |
|                                      |
|  Peer Authentication                 |
|  Confidentiality                      |
|  Integrity                            |
+--------------------------------------+
|             TCP / IP                 |
+--------------------------------------+
|             Ethernet                 |
+--------------------------------------+
```

This is a conceptual layered model. The actual placement and availability of security functions depend on the vehicle architecture and the applicable protocol configuration.

The main responsibilities can be separated as follows:

| Security Layer | Main Responsibility |
|---|---|
| Network Security | Restricts access to vehicle communication networks. |
| TLS | Protects communication between authenticated endpoints. |
| DoIP | Handles diagnostic transport and protocol-level communication. |
| UDS Security | Controls access to diagnostic services and protected operations. |
| ECU Security | Enforces ECU-specific authorization and operation constraints. |

## 4. TLS Fundamentals

### 4.1 What Is TLS?

Transport Layer Security (TLS) is a cryptographic protocol designed to protect communication between two endpoints.

TLS can provide three major security properties:

**Confidentiality**

Data transmitted through the secure channel is encrypted so that unauthorized parties cannot easily read it.

**Integrity**

Cryptographic protection allows the receiver to detect whether transmitted data has been modified.

**Authentication**

TLS can authenticate one or both communication endpoints, depending on the configured authentication model.

For example:

- Server-authenticated TLS allows a client to verify the server's identity.
- Mutual TLS (mTLS) allows both the client and server to authenticate each other using certificates.

The exact authentication model depends on the TLS configuration.

### 4.2 TLS Handshake

Before protected application data can be exchanged, TLS performs a handshake.

A simplified TLS 1.3 handshake is shown below:

```text
TLS Client                              TLS Server
    |                                       |
    |  ClientHello                          |
    |-------------------------------------->|
    |                                       |
    |  ServerHello                          |
    |<--------------------------------------|
    |                                       |
    |  EncryptedExtensions                  |
    |  Certificate (when certificate-based  |
    |  authentication is used)              |
    |  CertificateVerify                    |
    |  Finished                             |
    |<--------------------------------------|
    |                                       |
    |  Finished                             |
    |-------------------------------------->|
    |                                       |
    |       Secure Channel Established      |
    |                                       |
    |  Protected Application Data           |
    |<=====================================>|
```

This is a simplified illustration of a common certificate-based TLS 1.3 handshake. The actual handshake messages vary depending on the authentication method, negotiated parameters, and whether a full or resumed handshake is performed.

The important point is that TLS establishes cryptographic session keys and verifies the required endpoint identities before protected application data is exchanged.

## 5. Public Key Infrastructure (PKI)

### 5.1 Why PKI Is Needed

TLS needs a way to establish trust in the identity of a communication endpoint.

Public Key Infrastructure (PKI) provides the mechanisms for managing digital certificates, public keys, private keys, and certificate authorities.

A simplified PKI hierarchy is:

```text
             +------------------+
             |    Root CA       |
             |                  |
             |  Trust Anchor    |
             +--------+---------+
                      |
                      | Signs
                      |
             +--------v---------+
             | Intermediate CA  |
             |                  |
             +--------+---------+
                      |
                      | Signs
                      |
             +--------v---------+
             | Endpoint         |
             | Certificate      |
             |                  |
             | Public Key       |
             +------------------+
```

A Root CA is a trust anchor. An Intermediate CA can issue certificates for other entities, while an endpoint certificate binds an identity to a public key.

### 5.2 Digital Certificates

A digital certificate typically contains information such as:

- Subject identity.
- Public key.
- Issuer identity.
- Validity period.
- Serial number.
- Key usage and extended key usage.
- Digital signature from the issuing CA.

The certificate itself does not contain the endpoint's private key.

The private key must be stored and protected separately.

### 5.3 Public Key and Private Key

Asymmetric cryptography uses a mathematically related public/private key pair.

| Key | Typical Purpose |
|---|---|
| Public Key | Used for signature verification and, with suitable algorithms, certain public-key cryptographic operations. |
| Private Key | Used for digital signatures and other private-key operations. It must remain protected. |

For digital signatures:

1. The sender calculates a cryptographic hash of the data.
2. The sender uses its private key to create a digital signature.
3. The receiver uses the corresponding public key to verify the signature.
4. Successful verification provides evidence that the signed data has not been modified and that the signer possesses the corresponding private key.

A digital signature is not simply the sender encrypting the entire document with a private key.

For TLS 1.3, key exchange, signature algorithms, and symmetric encryption are negotiated as separate aspects of the handshake.

## 6. TLS 1.3 Cryptographic Components

TLS 1.3 separates several cryptographic functions.

| Component | Purpose | Example |
|---|---|---|
| Key Exchange | Establishes shared secret material. | ECDHE |
| Authentication | Proves endpoint identity when certificate-based authentication is used. | ECDSA or RSA-PSS signatures |
| Key Derivation | Derives traffic secrets and session keys. | HKDF |
| Symmetric Encryption | Protects application data. | AES-GCM or ChaCha20-Poly1305 |
| Hash Function | Supports key derivation and transcript processing. | SHA-256 or SHA-384 |

For example, a TLS 1.3 cipher suite may be:

`TLS_AES_128_GCM_SHA256`

This identifies the AEAD encryption algorithm and the hash used by the TLS key schedule.

It does not specify the complete key exchange and authentication configuration.

This distinction is important when reading TLS configuration and security requirements.

## 7. Mutual TLS (mTLS)

### 7.1 Concept

In mutual TLS, both communication endpoints authenticate each other.

For a diagnostic communication scenario:

- The tester validates the vehicle-side certificate.
- The vehicle validates the tester-side certificate.

A simplified sequence is:

```text
Diagnostic Tester                       Vehicle
      |                                    |
      |  TLS ClientHello                   |
      |----------------------------------->|
      |                                    |
      |  Server Certificate                |
      |<-----------------------------------|
      |                                    |
      |  Validate Vehicle Certificate      |
      |                                    |
      |  Client Certificate                 |
      |----------------------------------->|
      |                                    |
      |  Validate Tester Certificate       |
      |                                    |
      |  TLS Handshake Finished             |
      |<---------------------------------->|
      |                                    |
      |       Secure Channel Established   |
```

The exact handshake message sequence depends on the TLS version and configuration.

### 7.2 Benefits

Mutual TLS can provide:

- Authentication of the tester.
- Authentication of the vehicle-side endpoint.
- Protection against communication interception by unauthorized parties.
- Confidentiality and integrity of diagnostic traffic.

### 7.3 Engineering Challenges

Implementing mTLS in an automotive environment introduces additional engineering requirements:

- Certificate provisioning.
- Certificate renewal.
- Certificate revocation or invalidation handling.
- Secure private-key storage.
- Trust-anchor management.
- Time and validity-period verification.
- Failure handling.
- Compatibility between tester and vehicle credentials.

Certificate lifecycle management is particularly important for vehicles with long service lives.

## 8. TLS Security Is Not the Same as UDS Authorization

This is one of the most important distinctions in automotive diagnostic security.

TLS protects the communication channel. UDS diagnostic authorization controls which diagnostic operations a client is permitted to execute.

These are related but separate security mechanisms.

Consider the following example:

1. A tester establishes a mutually authenticated TLS connection with a vehicle.
2. The TLS handshake succeeds.
3. The tester sends a UDS diagnostic request.
4. The ECU checks the current diagnostic session and access permissions.
5. The ECU rejects the request because the required authorization has not been granted.

In this scenario, the communication channel is secure, but the requested diagnostic operation is still unauthorized.

| Mechanism | Main Question |
|---|---|
| TLS Authentication | Who is communicating with me? |
| TLS Encryption | Can an unauthorized party read the communication? |
| TLS Integrity Protection | Has the protected communication been modified? |
| UDS Diagnostic Authorization | Is this client allowed to perform this diagnostic operation? |
| ECU Security Policy | Is the requested operation permitted under current ECU conditions? |

A complete security design should consider all these aspects.

## 9. Security Design Considerations for a DoIP Implementation

When designing a DoIP-based diagnostic system, consider the following areas.

### 9.1 Secure Connection Management

The implementation should clearly define:

- Whether TLS is supported.
- Which TLS versions are permitted.
- Which cipher suites and cryptographic algorithms are allowed.
- Whether server authentication or mutual authentication is required.
- How certificate validation is performed.
- What happens when the TLS handshake fails.

TLS should be configured using an established and maintained cryptographic library rather than implementing cryptographic algorithms manually.

### 9.2 Certificate Validation

Certificate validation should consider:

- Certificate chain verification.
- Trust-anchor validation.
- Certificate validity period.
- Subject identity verification.
- Key usage and extended key usage.
- Certificate revocation or invalidation policy, where applicable.
- Algorithm and key-strength policy.

A certificate should not be trusted merely because it is syntactically valid.

### 9.3 Private-Key Protection

Private keys are sensitive security assets.

Possible protection mechanisms include:

- Hardware Security Modules (HSMs).
- Secure Elements.
- Trusted execution environments.
- Operating-system protected key stores.
- Restricted access to key files.

The appropriate solution depends on the hardware and security architecture.

### 9.4 Diagnostic Access Control

TLS authentication should be integrated with a separate diagnostic authorization policy.

The system should define which diagnostic operations are allowed for different tester identities, diagnostic sessions, and vehicle states.

### 9.5 Robust Error Handling

Security-related failures should be handled explicitly.

Examples include:

- Certificate validation failure.
- Expired certificate.
- Untrusted certificate authority.
- TLS handshake failure.
- Unsupported cryptographic configuration.
- Unauthorized diagnostic request.
- Excessive failed authentication attempts.

Security failures should not silently fall back to an insecure communication mode.

## 10. Security Testing Considerations

A security verification plan may include:

| Test Area | Example Verification |
|---|---|
| Certificate Validation | Reject a certificate issued by an untrusted CA. |
| Certificate Expiration | Verify behavior when a certificate is expired. |
| Endpoint Authentication | Reject an endpoint that cannot prove its identity. |
| Mutual Authentication | Verify that both endpoints are authenticated when mTLS is required. |
| Data Confidentiality | Verify that application data is protected by the secure channel. |
| Data Integrity | Verify that modified protected records are rejected. |
| Protocol Configuration | Reject unsupported TLS versions or cryptographic parameters. |
| Diagnostic Authorization | Reject diagnostic operations without the required permission. |
| Connection Failure | Verify safe handling of handshake and authentication failures. |
| Resource Protection | Verify behavior under excessive connection attempts or malformed traffic. |

Testing should cover both the TLS layer and the diagnostic authorization layer.

## 11. Key Takeaways

The main security concepts relevant to DoIP are:

- IP-based diagnostic communication introduces additional network security considerations.
- TLS can provide confidentiality, integrity, and endpoint authentication.
- PKI establishes trust through certificates and certificate authorities.
- Mutual TLS can authenticate both the tester and vehicle-side endpoint.
- TLS 1.3 separates key exchange, authentication, key derivation, and symmetric encryption.
- TLS security does not replace UDS diagnostic authorization.
- Certificate lifecycle management and private-key protection are important engineering concerns.

A secure DoIP architecture requires a combination of secure transport, endpoint authentication, diagnostic access control, and robust implementation practices.

## 12. References

- ISO 13400-2:2019 — Road vehicles — Diagnostic communication over Internet Protocol (DoIP) — Part 2: Transport protocol and network layer services.
- ISO 14229 series — Road vehicles — Unified Diagnostic Services (UDS).
- RFC 8446 — The Transport Layer Security (TLS) Protocol Version 1.3.
- RFC 5280 — Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List (CRL) Profile.
- RFC 5869 — HMAC-based Extract-and-Expand Key Derivation Function (HKDF).

These notes provide a conceptual and engineering overview. The use of TLS, supported configurations, and mandatory security behavior must be determined from the applicable standards and vehicle security architecture.