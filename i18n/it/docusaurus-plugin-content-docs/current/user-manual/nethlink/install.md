---
title: Installazione
sidebar_position: 1
---

# Installazione

![NethLink](/img/nethlink/NethLink_scaricamento.png)

NethLink è disponibile come applicazione desktop indipendente. Per installarlo:

1. Accedere a NethVoice CTI
2. Navigare alla sezione **Impostazioni → Dispositivi**
3. Effettuare il download dell'applicazione nella versione appropriata per il proprio sistema operativo
4. Installare l'applicazione seguendo le istruzioni specifiche del sistema operativo

NethLink è disponibile per il download dal sito ufficiale: [nethserver.github.io/nethlink](https://nethserver.github.io/nethlink/)

## Requisiti di sistema

- **Windows**: Windows 10 o versioni successive
- **macOS**: macOS 13 (Ventura) o versioni successive
- **Linux**: una distribuzione ancora supportata dal produttore, ad esempio una Ubuntu LTS corrente (AppImage). Linux non è ufficialmente supportato.

:::note
macOS 13 è richiesto da NethLink 1.8.0. Su un Mac con un macOS precedente:

- NethLink 1.7 continua a funzionare e non propone le versioni successive: aggiorna macOS per riceverle.
- Un NethLink precedente, o un nuovo download da NethVoice CTI, porta a NethLink 1.8.0, che non si avvia. Installa invece NethLink 1.7.0: scarica il file `.dmg` per il tuo Mac (`arm64` per Apple silicon, `x64` per Intel) dalla [pagina della release 1.7.0 di NethLink](https://github.com/NethServer/nethlink/releases/tag/v1.7.0).
:::

## Passaggi di installazione per sistema operativo

### Windows

1. Scarica l'installer `.exe`
2. Fai doppio clic sull'installer
3. Segui la procedura di installazione
4. Avvia NethLink dal menu Start

### macOS

1. Scarica il file `.dmg`
2. Apri il file `.dmg`
3. Trascina NethLink nella cartella Applicazioni
4. Avvia dalla cartella Applicazioni

### Linux

1. Scarica il file `.AppImage`
2. Rendilo eseguibile: `chmod +x nethlink-*.AppImage`
3. Esegui l'applicazione o integrarla nel menu delle applicazioni

In una sessione Wayland NethLink funziona tramite XWayland.

