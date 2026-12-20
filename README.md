![CorePQC — Post-Quantum Cryptography](./corepqc-banner.png)

# Cryptographic resilience for long-lived systems

I’m [Dominique C. Brack](https://www.linkedin.com/in/dominiquebrack/), a cybersecurity adviser based near Bern, Switzerland. I’ve spent more than 20 years in cybersecurity, including interim CISO assignments for Swiss private banks, Big Four consulting and work with a global rail cybersecurity team.

I started **CorePQC** to help teams answer a practical question. When a critical service needs to change its cryptography, what evidence would you want before approving the switch?

## Lab 01 · One certificate, two TLS 1.3 handshakes

**Could you identify which connection used hybrid key exchange from the certificate alone?**

I ran the comparison on Windows and reviewed a matching Linux run. Both used OpenSSL 3.5.10. Within each pair, the certificate fingerprint, ECDSA authentication and cipher suite stayed the same. The negotiated group changed.

| OpenSSL client handshake bytes, sent + received | Windows | Linux |
| --- | ---: | ---: |
| Classical · `X25519` | 1,085 | 1,096 |
| Hybrid · `X25519MLKEM768` | 3,359 | 3,370 |
| Difference | **+2,274** | **+2,274** |

These counts describe two local runs. We did not measure latency. With only the certificate available, the negotiated group remained **unknown**. For a service behind a TLS gateway, I would ask for a dated connection record on each side of the gateway.

[Read Lab 01 and download the results](https://corepqc.com/lab01/) · [Laborbericht auf Deutsch](https://corepqc.com/lab01/de.html)

## Would you approve a firmware signing change?

The fictional rail supplier AlpineTrust has twelve weeks before its next maintenance window. The new signing service supports the latest gateways. The supplier has yet to confirm compatibility with the older fleet.

Six of eight assessment areas have evidence. That gives **75% evidence coverage**, while a critical hardware question remains open. My recommendation is to approve a compatibility and rollback test and keep the current production process in place until both generations have been tested.

[Review the methodology and evidence register](https://github.com/CorePQC/corepqc-methodology) · [Read the decision brief](https://corepqc.com/#case)

## Try the tools

- [PQCCert](https://pqccert.com/) · Inspect the public key and issuer signature of a sample X.509 certificate locally in your browser.
- [CryptoBCM](https://cryptobcm.com/) · Lead a tabletop exercise covering the first 72 hours of a signing disruption. Export the questions your team still needs to answer.

## Next experiment

I plan to compare the key shares visible in a local Wireshark capture with the groups reported by OpenSSL. I’ll then extend the inventory to link each observation to a service owner and a connection segment.

## Work with me

I’m open to permanent cybersecurity leadership roles, interim CISO assignments and consulting engagements in industrial product security and cryptographic continuity.

[LinkedIn](https://www.linkedin.com/in/dominiquebrack/) · [contact@corepqc.com](mailto:contact@corepqc.com) · [CorePQC](https://corepqc.com/)

Please keep credentials, private keys and sensitive operational details out of messages and public issues.
