---
title: Softphone codecs
sidebar_position: 12
---

# Softphone codecs

Softphone devices (web client, NethLink and mobile app) use by default the codec list `opus,g722,ulaw,alaw,h264,vp8`. Opus gives the best audio quality and handles poor networks well, so **the default is the right choice for almost every installation**. Change it only in the case described below.

## When to change it {#when-to-change-it}

When the provider trunk does not support Opus (typically it offers only G.729 or G.711), every external call from or to a softphone is converted (transcoded) to and from Opus by the PBX. Converting to and from Opus costs about three times the processor time per call of G.711. In one test with a G.729 trunk, a call took about 6.5% of a processor core with Opus on the softphone, about 2% with G.711, and about 1% when trunk and softphone both used G.711 a-law and nothing was converted.

This only matters on instances with many concurrent calls, such as call centers, or on heavily loaded nodes, where it can make the audio choppy. In that case you can give the softphones of the instance a lighter codec, usually G.711 (`alaw` in Europe, `ulaw` in North America).

:::note
Changing only the codecs of the trunk does not help: as long as the softphones use Opus, every external call is still converted.
:::

## Set the softphone codecs {#set-the-softphone-codecs}

There is no setting in the user interface. Run the following command on the node of the NethVoice instance (replace `nethvoice1` with the instance name):

```bash
api-cli run module/nethvoice1/set-softphone-codecs --data '{"softphone_codecs": "alaw,h264,vp8"}'
```

Write the codecs separated by commas, without spaces, in lowercase, in order of preference:

- audio: `opus`, `g722`, `ulaw`, `alaw`;
- video: `h264`, `vp8`.

These are the codecs supported by the web client, NethLink and the mobile app. The list must contain at least one audio codec: a list without one, or with any other codec name, is refused. The list can be at most 64 characters long.

:::warning List only one audio codec
Put a single audio codec in the list, followed by the video codecs. When a call starts, Asterisk uses the first codec in the order of the side that starts the call, and softphones always offer Opus first. With a list like `alaw,opus,h264,vp8`, calls started from a softphone still use Opus.
:::

What happens after the command:

- the codec list of the existing softphone devices is changed right away and the configuration is reloaded, without interrupting calls: calls in progress keep their codec until they end, and the next call of each device uses the new list;
- softphone devices created from then on get the new list;
- physical phones are not changed;
- the setting is kept by module updates, backup restores and instance clones. Do not change the codec lists of softphone devices by hand: use the command instead.

## Check the result {#check-the-result}

Open the Asterisk console of the instance (replace `nethvoice1` with the instance name):

```bash
runagent -m nethvoice1 podman exec -it freepbx asterisk -r
```

- `pjsip show endpoint <extension>` shows the codec list of a device in the `allow` field, for example `(alaw|h264|vp8)`.
- During a call, `pjsip show channelstats` shows the codec of each leg of the call.

## Go back to the default {#go-back-to-the-default}

Run the command with an empty value:

```bash
api-cli run module/nethvoice1/set-softphone-codecs --data '{"softphone_codecs": ""}'
```

Softphones get the default list with Opus first again, from their next call.

## What you give up {#what-you-give-up}

With G.711 on the softphones:

- calls between two softphones are narrowband too, with lower audio quality than Opus;
- there is no Opus error correction, so audio is worse on poor networks, such as home or mobile connections;
- each call uses more bandwidth than with Opus;
- calls between a softphone and a physical phone that prefers G.722 are converted between G.722 and G.711.

Video calls keep working, as long as the video codecs stay in the list.
