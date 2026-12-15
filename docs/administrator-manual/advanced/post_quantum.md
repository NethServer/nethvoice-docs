---
title: Post-quantum cryptography
sidebar_position: 12
---

# Post-quantum cryptography {#post-quantum-cryptography}

NethVoice encrypts calls and data so that nobody can listen in. Today's
encryption is safe, but a powerful **quantum computer**, which may exist in the
future, could break it. Someone could record encrypted calls today and decrypt
them years later.

**Post-quantum cryptography** is a new kind of encryption that resists quantum
computers. NethVoice already uses it in many places. It uses it only when the
other side (a phone, a browser, a provider) supports it too, so old devices
keep working as before.

:::tip In short

- Keep NethVoice and NethVoice Proxy up to date.
- Use encrypted SIP (SIP over TLS) on phones and trunks where you can.
- Keep phone firmware up to date.

:::

This page covers NethVoice only. For the server itself, see the post-quantum
page of the [NethServer 8 documentation](https://docs.nethserver.org/projects/ns8/).

## What matters now {#what-matters-now}

Encryption does two jobs:

- **It agrees on a secret key** (the *key exchange*), which then locks the
  call or the data. This is the urgent part, because recorded traffic could be
  decrypted later. The post-quantum version is available now: technicians will
  see it as `X25519MLKEM768`. It mixes a classic method and a post-quantum one,
  and stays safe as long as either holds.
- **It checks who is on the other side**, with a *certificate*: the ID card of
  a server. Faking it would need a quantum computer during the call, so
  recorded traffic is not at risk. Post-quantum certificates are not available
  yet.

## What is protected {#status}

| What | Post-quantum protection | What to do |
|---|---|---|
| Web pages: administration, NethVoice CTI, phone setup, browser phones (port 443) | Yes | Nothing |
| Phones, gateways and the mobile app using encrypted SIP (SIP over TLS, [SIPS port](nethvoice_proxy.md#sip-ports) `5061` by default) | Yes, if the device supports it | [Update NethVoice Proxy](#update-proxy) |
| Trunks using encrypted SIP | Yes, if the provider supports it | [Update NethVoice Proxy](#update-proxy) |
| Call audio of phones (SRTP) | Yes, if the phones and, for external calls, the trunk provider support it. The audio key travels inside encrypted SIP | Use encrypted SIP and encrypted audio on phones and trunks |
| Call audio and video in the browser (WebRTC) | Not yet: browsers and NethVoice must first support it | Nothing for now |
| Call recordings downloaded over SFTP | Yes | Nothing |
| Phonebook read by phones (LDAPS) | Yes, if the phone supports it | Nothing |
| Connections to AI services, like OpenAI and xAI | Yes, if the service supports it | Nothing |
| User domain or NethVoice Proxy on another server of the cluster | Yes, if the cluster network (VPN) has its extra key | Add the VPN key, see the NethServer 8 documentation |

## Phones and encrypted SIP {#update-proxy}

All phones reach NethVoice through [NethVoice Proxy](nethvoice_proxy.md). Its
latest release supports post-quantum encryption for phones and trunks that use
encrypted SIP. To get it, update NethVoice Proxy from the **Software Center**.
You do not need to change anything on phones or trunks.

<!-- TODO: name the NethVoice Proxy release with Kamailio 6.0 (nethesis/ns8-nethvoice-proxy#268) before merging -->

A phone uses post-quantum encryption only if its firmware supports it. Many
phones do not support it yet: they keep working with classic encryption, as
before.

Some old phones use an even older method (classic RSA key exchange). The proxy
still accepts it so that these phones keep working. It is weaker: if the
secret key of the proxy certificate is ever stolen, calls recorded from these
phones could be decrypted. Keep phone firmware up to date.

## Check the key exchange {#check-key-exchange}

This check is for technicians. Run the commands from a computer with OpenSSL
3.5 or later. The output must show `X25519MLKEM768`. If it shows nothing, the
server does not use post-quantum encryption.

**Web pages** (port 443): replace `voice.example.com` with the host name of
NethVoice.

```bash
openssl s_client -connect voice.example.com:443 -groups X25519MLKEM768 </dev/null 2>&1 | grep 'Negotiated TLS1.3 group'
```

**Encrypted SIP** (port 5061): replace `proxy.example.com` with the host name
of NethVoice Proxy, and `5061` with its SIPS port, if you changed it.

```bash
openssl s_client -connect proxy.example.com:5061 -groups X25519MLKEM768 </dev/null 2>&1 | grep 'Negotiated TLS1.3 group'
```

## Post-quantum certificates {#post-quantum-certificates}

Post-quantum certificates are not available yet. Let's Encrypt plans them for
2027, and phones and browsers must support them too. Until then, NethServer 8
requests Let's Encrypt certificates with strong classic keys (RSA 4096). If you
upload your own certificate, use an RSA 4096 or ECDSA P-384 key.
