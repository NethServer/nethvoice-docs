---
title: NethVoice Installation
sidebar_position: 4
---

# NethVoice Installation

NethVoice is a VoIP application that requires a specific installation on NethServer. This guide will walk you through the installation process.

:::tip
If you want a ready-to-use NethVoice installation, please consider:
- our **[NethVoice SaaS](saas.md#nethvoice-as-a-service)** service, which provides a fully managed NethVoice instance in the cloud
- a **[VoiceBox Appliance](voicebox.md)**, a hardware appliance with NethServer and NethVoice pre-installed
:::

## Module Installation {#module-installation}

1. **Access the Software Center** on your NethServer 8 system.
2. **Search for "NethVoice"** in the Software Center search bar.
3. **Click "Install"** next to NethVoice.
4. **Wait for installation** to complete (this may take a few minutes).

For the limits of the **Nethvoice** application, please refer to [NethVoice scalability limits](/docs/administrator-manual/install#nethvoice-limits).

### Call recordings storage {#recordings-storage}

Call recordings can be stored on an additional disk of the node, usually bigger than the default disk. This is available from NethVoice 1.8.8. When the node has an additional disk, the Software Center asks where to store the NethVoice data during the installation. The choice applies to the `spool` volume, which holds:

- call recordings
- voicemail messages
- other PBX files, such as outgoing call files and temporary files

All other NethVoice data, such as databases and configuration, stays on the default disk. The same choice is offered when NethVoice is restored from a backup, or cloned or moved to another node. After the installation, the disk can be changed only from the command line of the node, with NethServer 8 core 3.26.0 or later. The move has two steps. For example, to move the `spool` volume of `nethvoice1` to the disk mounted on `/mnt/disk00`:

1. Copy the data while NethVoice is running. The first copy can take a long time, and you can run the command again to copy only the latest changes:

   ```
   volumectl move-volume spool --for nethvoice1 --target /mnt/disk00 --sync
   ```

2. Complete the move. The command stops all NethVoice services for a short time, copies the latest changes and starts NethVoice again:

   ```
   volumectl move-volume spool --for nethvoice1 --target /mnt/disk00
   ```

Run `volumectl list-base-paths` to list the disks that can be used as target. For all the details, see [Move named volume data to another disk](https://docs.nethserver.org/docs/tutorial/disk_usage#move-volume) in the NethServer 8 documentation.

The **Recordings storage** card on the **Status** page of NethVoice shows the disk that stores the `spool` volume and its free space. The card can show an error:

- *The disk that stores the recordings is not available. Check that it is mounted.*: the additional disk is not mounted. Mount it, then restart NethVoice.
- *The disk that stores the recordings was mounted after NethVoice started. Restart the application.*: NethVoice still writes to the default disk, under the mount point of the additional disk. Restart NethVoice, so that it uses the additional disk.

## First-time setup wizard {#setup-wizard}

Open the NethVoice application from the **Applications** page or the **Application Launcher** (the 9-dot icon in the top-right corner, or press **Ctrl + Shift + A**) in NethServer 8. A first-time configuration wizard will appear and guide you through:
- Configuring an account provider for NethVoice
- Installing and configuring the NethVoice Proxy
- Configuring the NethVoice application

### Account Provider {#user-domains}

The first step of the setup wizard helps you configure the user domain used by NethVoice.

User domains store users and groups in an LDAP database. NethVoice requires a user domain to manage extensions, users, and authentication. 
NethServer 8 supports two types of LDAP account providers:

| Provider | Type | Best For | Features |
|----------|------|----------|----------|
| **OpenLDAP (RFC2307)** | Internal | Unix/Linux clients, simple setup | Lightweight, easy configuration, smaller deployments, multiple instances per node |
| **Active Directory (Samba)** | Internal | Windows clients, SMB file sharing | Domain controller, Windows compatibility, higher complexity, one instance per node |
| **External LDAP** | External | Existing LDAP infrastructure | Connect to existing servers (Active Directory, OpenLDAP, etc.) |


:::info NethVoice Requirement
NethVoice requires at least one configured user domain. Choose **OpenLDAP (RFC2307)** for simpler deployments or **Active Directory** if you need Windows client support.
:::

#### Quick Setup: OpenLDAP (Recommended for NethVoice) {#quick-setup-openldap-recommended-for-nethvoice}

The setup wizard lets you quickly and easily install an OpenLDAP account provider. To configure it, you have to:

- **Enter domain name** (e.g., `nethvoice.local`) - this is a logical name, not DNS-related
- **Set OpenLDAP admin username and password**

For advanced scenarios (external LDAP, Active Directory, DNS setup, password policies, user management), see the [official NethServer 8 User Domains documentation](https://docs.nethserver.org/projects/ns8/en/latest/user_domains.html).

Key topics in the official docs:
- **Active Directory Setup**: Complete domain controller configuration
- **External LDAP Connection**: Binding to existing LDAP servers
- **Password Policies**: Age, strength, and expiration settings
- **User Management Portal**: Self-service password changes
- **LDAP Provider Replicas**: Fault tolerance and redundancy
- **LDAP binding settings**: Connect external application to a local-running LDAP server

### NethVoice Proxy

The next step of the first setup wizard installs and configures the NethVoice Proxy.

NethVoice Proxy is a component that must be installed and configured before deploying NethVoice application instances. Even with a single NethVoice installation, the proxy is essential for proper network traffic management.

The proxy handles all external internet access and manages SIP/RTP traffic routing. It is required for:
- External access from the internet
- Traffic delegation to multiple NethVoice installations on the same node
- Managing SIP and RTP connections for all NethVoice instances
- SSL/TLS termination for internet-facing VoIP traffic

NethVoice Proxy is a standard NethServer 8 application: its settings can be reviewed and changed by accessing it from the **Applications** page or the **Application Launcher** (the 9-dot icon in the top-right corner, or press **Ctrl + Shift + A**).

#### Prerequisites

Before configuring NethVoice Proxy, ensure:

1. **DNS Records Created**: Create a DNS A/AAAA record for the proxy domain (e.g., `proxy.nethserver.org`) pointing to your public IP address
2. **Public IP Address**: Identify the public IPv4 or IPv6 address where the proxy will be accessible from the internet
3. **Network Interface**: Identify which network interface will handle VoIP traffic

The setup wizard detects automatically if there already is a proxy on the installation node of NethVoice and proposes to install it if needed. Then, to configure the NethVoice Proxy:

1. **Configure the Proxy domain** this is the public FQDN where the proxy will be reachable.
   Do not enter NethServer FQDN but use a dedicated one, like `proxy.nethserver.org`.
   This name will be used by external clients to reach your VoIP services, but
   it will not be used directly by final users.
2. **Enable Request Let's Encrypt certificate** checkbox if needed: a Let's Encrypt certificate will be requested for the proxy domain.
3. **Set the Network interface** that will handle VoIP traffic
4. **Configure Public IP address** if different from the interface IP

#### Network interface and client origin {#network-interface}

:::info Single network interface
NethVoice handles SIP and RTP traffic through **a single network interface** on the NethServer 8 node: the one selected in the NethVoice Proxy configuration. Receiving VoIP traffic on multiple interfaces simultaneously is not supported.
:::

Using a single interface does not mean that clients must originate from a single network. Clients can reach NethVoice from different networks and IP addresses, provided their traffic reaches the selected interface:

- **Local network** directly connected to the interface;
- **Other local subnets** (VLANs, sites connected via VPN), routed to the interface by a router or firewall;
- **Remote networks and Internet** (mobile apps, NethLink, remote sites), through port forwarding or 1:1 NAT of the public IP address.

In all cases, clients must use the **configured FQDNs** (proxy, NethVoice, NethVoice CTI) rather than IP addresses.

When the node is behind NAT, the NethVoice Proxy automatically uses the private IP address for clients on the network directly connected to the interface. Other local subnets must be explicitly declared, as described in [Additional local networks](../advanced/nethvoice_proxy.md#local-networks). Alternatively, local clients can reach the public IP address through Hairpin NAT on the firewall.

See the [NethVoice Proxy documentation](../advanced/nethvoice_proxy.md) for more information.

### NethVoice application

:::warning DNS configuration
To set up NethVoice, you need to have two dedicated virtual hosts:

- A **NethVoice base host** for the NethVoice administration interface, eg. `nethvoice.nethserver.org`
- A **NethVoice CTI base host** for the NethVoice CTI web application, eg. `cti.nethserver.org`

Before proceeding with the configuration, ensure that you have created the corresponding DNS records for these FQDNs in your DNS server.

If you plan to use a Let's Encrypt certificate as the default certificate, make sure you have the necessary public DNS records.
:::

In the last step of the setup wizard, you will be prompted to provide the following information:

- **NethVoice base host**: Enter a valid FQDN to access the application administration page; this is where you will manage NethVoice settings, e.g. `nethvoice.nethserver.org`.
- **NethVoice CTI base host**: Enter a valid FQDN for the NethVoice CTI web application, e.g. `cti.nethserver.org`.
- **Request Let's Encrypt certificate**: If enabled, a Let's Encrypt certificate will be requested for both the **NethVoice base host** and the **NethVoice CTI base host**.
- **Timezone**: Select the appropriate timezone for your NethVoice application; this is important for accurate call logging and scheduling.
- **Admin password to access user interface**: Sets the password for the NethVoice administration page.

### Next steps {#next-steps}

At the end of the first-time setup wizard, NethVoice will be accessible on the base host configured, e.g.:
```
https://nethvoice.nethserver.org
```

To access the NethVoice administration interface, use the following credentials:

- User: `admin`
- Password: The password you have chosen in the first-time setup wizard

After completing NethVoice configuration in the administration interface, users can access NethVoice CTI on the base host configured, e.g.:
```
https://cti.nethserver.org
```

## Module Configuration {#module-configuration}

The settings of the NethVoice module can be reviewed and changed by accessing the NethVoice module of NethServer 8. To do this:

- Access the NethServer cluster administration page.
- Open the NethVoice application from the **Applications** page or the **Application Launcher** (the 9-dot icon in the top-right corner, or press **Ctrl + Shift + A**).
- Go to the specific configuration page you want to modify.

On the **Settings** page you can review and change most of the configuration parameters:

- **NethVoice base host**: virtual host for the NethVoice administration interface.
- **NethVoice CTI base host**: virtual host for NethVoice CTI web application.
- **Request Let's Encrypt certificate**: if enabled, a Let's Encrypt certificate will be requested for both the **NethVoice base host** and the **NethVoice CTI base host**.
- **Account provider**: user domain used by NethVoice.
- **Timezone**: timezone for your NethVoice application, this is important for accurate call logging and scheduling.
- **Reports prefix**: telephone prefix number used in reports
- **New admin password for NethVoice**: define a new password for the `admin` user

On the **Integrations** page you can configure speech-to-text and AI services:
- **Deepgram API Key**: required to enable call and voicemail transcription, and to generate announcements and voicemail messages from a text in NethVoice CTI.
- **Call transcription**: enables transcription for calls handled by NethVoice. Users with the required profile permission can open live transcription during a call, and supported completed calls can expose post-call transcription data in CTI History. This feature may consume Deepgram credits quickly on systems with many calls.
- **Voicemail transcription**: converts voicemail audio to text with Deepgram and includes the transcription in voicemail messages when the voicemail flow provides an audio attachment.
- **OpenAI API Key**: required to enable AI-generated call summaries. When an OpenAI API Key is configured, users with the required profile permission can review generated summaries from CTI History and configure summary-ready notifications.
- **Call summary**: enables AI-generated summaries of completed calls. It can only be turned on when an OpenAI API Key is configured and **Call transcription** is enabled, since summaries are built from the post-call transcription data.

AI-generated call summaries use the post-call transcription data and require both a working Deepgram configuration and a configured OpenAI API Key.

In the **Chat** section of the same page you can enable the chat for NethVoice users:
- **Enable chat**: turns on the chat in NethVoice CTI, NethLink and the mobile app.
- **Keep chat messages and attachments for (days)**: older messages and attachments are deleted.
- **Attachments space per user (MB)**: when a user goes over it, their oldest attachments are deleted.
- **Largest attachment (MB)**: size limit of a single file.

See [Chat](../configuration/chat.md) for all the details, including chats with people outside the PBX.

With a Deepgram API Key configured, text-to-speech is also available when adding a recording for Announcements, IVR, or Call Queues: enter the message text, pick a language and voice, preview it, and save it as a system recording.

:::info Transcription and summaries
For user-facing details about live transcription, post-call transcription, summaries, notifications, and History integration, see [Voice Transcription and Call Summary](../../user-manual/nethcti/other.md#voice-transcription) in the User Manual.
:::

On the **Rebranding** page you can customize the NethVoice user interface with the brand identity of your company. To enable this feature, you have to contact Nethesis sales team and have an active Enterprise subscription.

In the **Product name** section, set the name that replaces NethVoice in NethVoice CTI, in the wizard and in NethVoice Reports. The FreePBX admin interface shows the same name. This section has its own **Save** button.

The rest of the rebranding is organized in tabs, one for each interface:

- **CTI**: logos, favicon and background of the NethVoice CTI login page.
- **Admin**: logo, favicon and background of the wizard login page, plus the **FreePBX admin interface** section, where you can set the top-left logo and the favicon of the FreePBX administration GUI.
- **Report**: logo, favicon and background of the NethVoice Reports login page.
- **NethLink**: company name and company URL shown in the *About* window of the NethLink desktop client.
- **Mobile App**: which mobile app opens the QR codes that users generate in NethVoice CTI to log in to the [mobile app](../../user-manual/mobile_app.md). With **Rebranded mobile app** disabled (default), QR codes open the NethVoice app. Enable it only when an app with your brand is available: QR codes then open the app whose Acrobits Cloud ID is the **Product name** in upper case without spaces, for example `ACMEVOICE` for `ACME Voice`. If that app does not exist, users see *Invalid QR Code* when they scan the code. The Cloud ID follows the **Product name**, so changing the name also changes the app that opens the QR codes. On installations that already had a product name other than NethVoice before this option existed, the update enables it to keep the QR codes unchanged. Restoring a backup taken before this option existed does the same. If users scan with the NethVoice app, disable it.

All images must be reachable at a public URL, and SVG is the recommended format. Fields left empty fall back to the default assets. Saving applies the pending changes of all tabs at once.

On the **Hotel** page you can configure the Hotel module; an active subscription is required for this feature.

- **Status**: Activate the Hotel module for managing hotel-specific telephony features.
- **Hotel FIAS server host**: Enter the IP address or hostname of the Hotel FIAS server.
- **Hotel FIAS server port**: Specify the port number for the Hotel FIAS server connection.

See [NethVoice Hotel Module Documentation](/docs/administrator-manual/nethhotel/) for more details.

### Alerts {#alerts}

NethVoice and [NethVoice Proxy](../advanced/nethvoice_proxy.md) have built-in alerts that warn you when something stops working: a stopped service, a trunk that cannot reach its provider, a DNS problem, or an AI key that no longer works. The checks run every 5 minutes.

The alerts are disabled by default. To enable them:

1. Open the NethVoice application and go to the **Settings** page.
2. In the **Alerts** card, turn the switch on and click **Save**.
3. Repeat the same steps in the **Settings** page of the NethVoice Proxy application.

Active alerts are shown in the **Nodes** page of the cluster administration and, if the cluster has a subscription, on [my.nethesis.it](https://my.nethesis.it/).

NethVoice raises these alerts:

| Alert | Severity | When it fires |
|-------|----------|---------------|
| `ServiceDown` | critical | A NethVoice service (for example Asterisk, MariaDB, NethVoice CTI or Janus) has been stopped for 10 minutes, or restarted at least 3 times in 10 minutes. Disabled services and services that were never started are not checked. |
| `NethVoiceTrunkUnreachable` | critical | The same alert raised by NethVoice Proxy, for trunks that bypass the proxy. Trunks normally go through the proxy, so this alert covers only custom setups. It fires when one of these trunks stays in error for 10 minutes: NethVoice cannot register to the provider, the remote side that registers to NethVoice is not registered, or the provider of an IP trunk does not answer. |
| `NethVoiceTrunkNotMonitored` | warning | For 10 minutes, an IP trunk, or a trunk where the remote side registers to NethVoice, has a name with a space (or another character not allowed in a SIP address) and no From User. Calls still work, but NethVoice sends no keep-alive checks to it, so an outage of its provider goes unnoticed. Trunks that register to the provider are not affected. |
| `NethVoiceDnsFailure` | warning | The same DNS problem shows up in 3 checks in a row (15 minutes). Reason `not_resolved`: the NethVoice, NethVoice CTI or proxy name does not exist on the DNS server of the node. Reason `ip_mismatch`: the proxy name points to neither the public nor the private IPv4 address of the proxy, for example after the proxy moved to a new public IP and nobody updated the DNS record. The alert shows the address returned by DNS and the expected ones. Reason `no_answer`: the DNS server of the node does not answer within 5 seconds. |
| `NethVoiceDnsSlow` | warning | In 3 checks in a row (15 minutes), the DNS server of the node takes more than 3 seconds to resolve one of those names. It is never raised together with `NethVoiceDnsFailure` for the same name. |
| `NethVoiceAIKeyInvalid` | critical | With transcription enabled, Deepgram or OpenAI has rejected the API key for 10 minutes. |
| `NethVoiceAICreditExhausted` | critical | An AI provider refused a request because the account has no credit left. The alert clears after the next successful request. |

NethVoice Proxy raises these alerts:

| Alert | Severity | When it fires |
|-------|----------|---------------|
| `ServiceDown` | critical | A proxy service (Kamailio, rtpengine, PostgreSQL or Redis) has been stopped for 10 minutes, or restarted at least 3 times in 10 minutes. |
| `NethVoiceTrunkUnreachable` | critical | For 10 minutes, on a UDP trunk that goes through the proxy, the provider rejects the registration, does not answer the registration, or does not answer the keep-alive checks of an IP trunk. Trunks over TCP or TLS are not checked yet. |

The DNS checks use the DNS server configured on the node, not public DNS servers: make sure it resolves the NethVoice, NethVoice CTI and proxy names. The proxy name can point to either the public or the private IP address of the proxy. This allows split DNS setups, where users inside the office get the private IP and users outside get the public one. If the answer has more than one address, one match is enough. Only IPv4 addresses are checked. If NethVoice cannot find the proxy addresses, it skips the IP check without any warning.

The `NethVoiceTrunkNotMonitored` alert usually shows up on trunks created from the FreePBX page, migrated from NethServer 7 or imported, because trunks created from the NethVoice wizard always have a From User. To fix it, rename the trunk without spaces in the FreePBX interface (**Connectivity -> Trunks**) and apply the configuration. Then update any custom dialplan or custom trunk that dials `PJSIP/...@<old name>`: from then on, call history and reports show the trunk under its new name. Do not fill in From User to work around the alert, because it replaces the caller ID in the From header of every outgoing call. The NethVoice wizard warns you while a new trunk name holds a space, but NethVoice never renames a trunk by itself.
