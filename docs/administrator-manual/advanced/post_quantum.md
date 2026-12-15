---
title: Post-quantum cryptography
sidebar_position: 12
---

# Post-quantum cryptography {#post-quantum-cryptography}

A future quantum computer could break the public-key algorithms used today,
like RSA and ECDH. Calls and data recorded today could then be decrypted.
Post-quantum algorithms resist this attack.

NethVoice uses them where the software is ready, and only when the other side
supports them too, so old phones keep working. This page says where NethVoice
uses them, what is missing, and how to check.

For the node, SSH and the cluster VPN, see the post-quantum page of the
[NethServer 8 documentation](https://docs.nethserver.org/projects/ns8/).

## What matters now {#what-matters-now}

- **Key exchange** protects the traffic. It is the urgent part: recorded
  traffic can be decrypted later. The post-quantum key exchange is available
  now. It is a hybrid, `X25519MLKEM768`: it stays safe as long as one of its
  two algorithms holds.
- **Authentication** proves who is on the other side, with certificates. A fake
  needs a quantum computer during the connection, so recorded traffic stays
  safe. Post-quantum (ML-DSA) certificates are not available yet.

## Status in NethVoice {#status}

| Connection | Post-quantum key exchange | What to do |
|---|---|---|
| Web interfaces: administration, NethVoice CTI, phone provisioning, WebRTC signaling on `/ws` (port 443) | Yes | Nothing |
| Phones, gateways and the mobile app on SIP over TLS (proxy [SIPS port](nethvoice_proxy.md#sip-ports), `5061` by default) | Yes, when the device supports it | [Update NethVoice Proxy](#update-proxy) |
| Trunks over TLS | Yes, when the provider supports it | [Update NethVoice Proxy](#update-proxy) |
| Call audio of phones (SRTP) | Only if the trunk provider supports it: SRTP keys travel inside SIP over TLS | Use SIP over TLS and SRTP on phones and trunks |
| Call audio and video in the browser (WebRTC) | No: it needs DTLS 1.3 with ML-KEM in browsers and in NethVoice | Nothing for now |
| Recordings over SFTP | Yes | Nothing |
| Phonebook over LDAPS | Yes, when the phone supports it | Nothing |
| Connections to AI services, like OpenAI and xAI | Yes, when the service supports it | Nothing |
| User domain or NethVoice Proxy on another node | Through the cluster VPN | Add the VPN key, see the NethServer 8 documentation |

## Phones and SIP over TLS {#update-proxy}

All phones reach NethVoice through [NethVoice Proxy](nethvoice_proxy.md). Its
latest release offers the post-quantum key exchange on the SIPS port and uses
it towards trunks over TLS. Update NethVoice Proxy from the **Software
Center**: phones and trunks do not need any change.

<!-- TODO: name the NethVoice Proxy release with Kamailio 6.0 (nethesis/ns8-nethvoice-proxy#268) before merging -->

A phone uses the post-quantum key exchange only if its firmware supports it.
Many phones do not support it yet: they keep using the classic key exchange,
as before.

To keep old phones working, the proxy still accepts the classic RSA key
exchange. It has no forward secrecy: if the private key of the proxy
certificate leaks, the recorded traffic of those phones can be decrypted. Keep
phone firmware up to date.

## Check the key exchange {#check-key-exchange}

From a computer with OpenSSL 3.5 or later, check the proxy and the web
interface. The output must show `X25519MLKEM768`. If it shows nothing, the
server does not support it.

```bash
openssl s_client -connect proxy.example.com:5061 -groups X25519MLKEM768 </dev/null 2>&1 | grep 'Negotiated TLS1.3 group'
openssl s_client -connect voice.example.com:443 -groups X25519MLKEM768 </dev/null 2>&1 | grep 'Negotiated TLS1.3 group'
```

Replace `5061` with the SIPS port of the proxy, if you changed it.

## Post-quantum certificates {#post-quantum-certificates}

Post-quantum (ML-DSA) certificates wait for Let's Encrypt, which plans them for
2027, and for phones and browsers. Until then, NethServer 8 requests Let's
Encrypt certificates with RSA 4096 keys. If you upload a certificate, use an
RSA 4096 or ECDSA P-384 key.
