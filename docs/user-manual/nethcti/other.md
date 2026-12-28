---
title: Other features
sidebar_position: 3
---

# Other Features

## Presence and Main Device Management {#presence-and-main-device-management}

Click on your NethVoice CTI Avatar to manage your presence status and select your main telephone device.

### Presence Status {#presence-status}

Communicate your telephone status to your colleagues to let them know if you are available or unavailable to receive calls:

![Presence](/img/nethcti/Presence.png)

Your status color will change accordingly:
* **Available (Green)**: You are available to receive calls.
* **Available with Forwarding (Green with Forward Arrow)**: You are available, but calls are being forwarded.
* **Available with Voicemail (Green with Voicemail Icon)**: You are available, but calls go directly to voicemail.
* **Busy (Red)**: You are currently on a call or unavailable.
* **Do Not Disturb (Black)**: You do not want to receive calls.

### Main Device {#main-device}

If you have multiple phones available, you can select which one to use for making calls:

![Main Device](/img/nethcti/Dispositivo_Principale.png)

This allows you to seamlessly switch between different devices.

## Speed Dial and Recent Calls {#speed-dial-and-recent-calls}

### Speed Dial {#speed-dial}

Add contacts to your speed dial menu for quick access:

![Speed Dial](/img/nethcti/Chiamata_Rapida.png)

Simply click on a speed dial entry to call that contact instantly.

### Recent Calls {#recent-calls}

View your recent incoming and outgoing calls:

![Recent Calls](/img/nethcti/Ultime_Chiamate_Destra.png)

You can quickly redial or check call history from this list.

### Voicemail {#voicemail}

You can access all voicemails left for your extension: 

![Voicemail](/img/nethcti/Casella_Vocale.png)

Each voicemail can be played, downloaded, called back, or deleted.

## Operator Panel {#operator-panel}

View the real-time status of your colleagues:

![Operator Panel](/img/nethcti/Pannello_Operatore.png)

From here you can:
- Call your colleagues
- Check their availability
- Filter and organize the display
- See presence information

## Queues Management {#queues-management}

If you use call queues, you can manage them from here:

![Queues](/img/nethcti/Code.png)

### Queue Operations {#queue-operations}

Monitor incoming calls and calls being handled by colleagues:

![Queue Management](/img/nethcti/Code.png)

**Queue Controls:**
- **Join/Leave Queue**: Enter or exit a specific queue with the "Join/Leave" button
- **Pause**: Temporarily avoid receiving calls with the "Pause" button
- **Manage All Queues**: Use a single button to manage all queues simultaneously

![Queue Access](/img/nethcti/Code_accesso.png)

### Missed Calls {#missed-calls}

Verify if you missed any calls and call back your clients:

![Missed Calls](/img/nethcti/Code_Chiamate.png)

### Statistics {#statistics}

Monitor your call statistics within queues:

![Queue Statistics](/img/nethcti/Code_Statistiche.png)

## Address Book {#address-book}

### Viewing Contacts {#viewing-contacts}

View your NethVoice CTI address book:

![Address Book](/img/nethcti/Rubrica_Sinistra.png)

Search for contacts quickly and efficiently.

What you can do in the address book depends on your profile permissions:

- Users with `Access phonebook` can search and view contacts, but cannot create or change CTI contacts.
- Users with `Manage private contacts` can create and manage only their own private CTI contacts.
- Users with `Manage private and shared contacts` can also create and manage public CTI contacts and contacts shared with their available groups.
- Contacts imported from centralized phonebook sources are always available in read-only mode.

### Creating Contacts {#creating-contacts}

Add new contacts using the "Create Contact" function (subject to specific permissions):

![Create Contact](/img/nethcti/crea_contatto.png)

When your profile allows contact sharing, you can choose the visibility of a CTI contact. Depending on the permissions assigned by the administrator, you may be limited to private contacts only, or you may also be allowed to create public contacts and contacts shared with your available groups. If the group-sharing option is not visible, your profile does not include `Manage private and shared contacts` or no groups are available to your user.

You can add:
- Contact first name and last name
- Company and job title
- Phone numbers: extension, work phone, mobile phone, secondary work phone, secondary mobile phone, home phone, other phone, fax
- Email addresses: work, home and other email address
- Address, city, province, postal code and country
- Social profiles: LinkedIn, Instagram, Facebook and website
- Notes

## Call History {#call-history}

Use convenient filters to search for calls from your extension, group, or entire phone system (subject to specific permissions):

![Call History](/img/nethcti/Storico_Chiamate.png)

**Available Filters:**
- Date range
- Call type (incoming/outgoing/missed)
- Contact name
- Duration
- Call status
- Content type, including summary, transcription, and voicemail when available

When AI call insights are enabled by the administrator, History can also show post-call transcription and summary results.
From the call actions menu you can open the available content directly from the selected call.

## Queue Manager {#queue-manager}

Administer configured queues on the phone system (subject to specific permissions):

![Queue Manager](/img/nethcti/Gestore_Code.png)

### Dashboard {#dashboard}

View a summary of all configured queues on the system:

![Queue Manager Dashboard](/img/nethcti/Gestore_Code.png)

See graphs and statistics for all queues.

### Queue Management {#queue-management}

For each queue, view details of managed calls and control agent behavior:

![Queue Management Detail](/img/nethcti/Gestore_Code_Gestione_Code.png)

### Unhandled Clients {#unhandled-clients}

Quickly verify if all calls have been answered:

![Unhandled Clients](/img/nethcti/Gestore_Code_Clienti_non_gestiti.png)

### Real-time Summary {#real-time-summary}

Real-time overview of queue situations:

![Real-time](/img/nethcti/Gestore_Code_In_tempo_Reale.png)

Filter individual queues or operators to verify the day's performance.

### Statistics {#statistics-1}

Summary graphs of queue situations:

![Statistics](/img/nethcti/Gestore_Code_Statistiche.png)

### Monitor {#monitor}

Display the list of queued calls on a monitor:

![Monitor](/img/nethcti/Gestore_Monitor.png)

## Applications {#applications}

![Applications](/img/nethcti/Applicazioni.png)

### Phone Lines and Announcements {#phone-lines-and-announcements}

Find and manage the phone lines of your PBX (subject to specific permissions):

![Phone Lines](/img/nethcti/Linee_telefoniche_e_annunci_gestione_linee.png)

#### Line Details {#line-details}

Click on your phone line to check closures and settings:

![Line Details](/img/nethcti/Dettagli_linea.png)

You can control:
- **When to activate closure**: Manually activate, select specific days, or set automatic start/end periods
- **Play announcement**: Have an announcement played
- **Announcement + Voicemail**: Play announcement and leave voicemail option
- **Forward call**: Forward calls to another number

#### Announcements {#announcements}

Use the Announcements menu to upload or record new announcements. You can also listen to or delete existing announcements (subject to specific permissions):

![Announcements](/img/nethcti/Linee_telefoniche_e_annunci_annunci.png)

#### Generate from text {#generate-from-text}

With the **Text to Speech** permission you can create an announcement or a voicemail message by typing its text instead of recording or uploading an audio file:

1. Choose **Generate from text** from **New announcement** in Announcements, or from **Create message** in **Settings > Voicemail**.
2. Type the text, up to 1,000 characters, then choose the language and the voice.
3. Select **Generate audio** and listen to the preview. Generation can take up to a minute. If you change the text, the language or the voice, select **Generate again** to update the preview.
4. Fill in the remaining fields, such as the announcement name or the message type, and select **Create**. A new voicemail message replaces the custom message of the same type.

When the administrator sets a monthly limit, the characters left this month are shown below the **Voice** field. Every generation uses the characters of its text, also when you select **Generate again**. A generation that fails does not use characters. A text longer than the characters left cannot be generated, and **Generate audio** is disabled when the limit is reached.

Without the **Text to Speech** permission, **Generate from text** is not shown. The option is shown disabled when the Deepgram integration is not configured on the PBX, or when text to speech is not available right now.

### Video Sources {#video-sources}

Watch your door intercoms and IP cameras, live or as pictures, and open doors (subject to specific permissions). See [Video sources](./video_sources.md).

### PBX Report {#pbx-report}

If you have the required permissions, select **PBX Report** to review queues, call records and costs. See the [PBX Report guide](../pbx-report/index.md) to choose a view and interpret the figures.

## Voice Transcription and Call Summary {#voice-transcription}

NethVoice can provide two related AI-assisted call features:

- **Live transcription**: text generated while a call is in progress and shown in Phone Island.
- **Post-call content**: transcription and, when enabled, an AI-generated summary available after the call from **History > Calls**.

### Requirements {#transcription-requirements}

Two separate things are required: a per-user permission to **view** the content, and the features **enabled on the system** by an administrator.

- **Permission to view (per user)**: your user profile must include the **Transcription and Summary** permission. It lets you open live transcription during a call and view post-call transcriptions and summaries from History. Without it the transcription and summary controls are not available, even when the feature is enabled on the system.
- **Enabling transcription and summaries (administrator, NethVoice Integrations page)**: an administrator turns the features on from the NethVoice **Integrations** page. Call transcription requires a valid Deepgram API key; AI-generated summaries additionally require an OpenAI API key with the call summary option enabled.

Generated content is available only for calls with usable audio: very short, silent, or failed calls may not produce a transcript or summary.

AI-generated text can contain mistakes. Review important content before copying, sharing, or saving it.

### Supported calls and limitations {#supported-calls}

All calls are supported for transcription and summary; the only exception is **multi-party conferences**, which are not transcribed or summarized.

:::note Privacy
Your privacy is always preserved: you only see the transcriptions and summaries of conversations you took part in, never those of other users.
:::

### Live transcription during calls {#live-transcription-during-calls}

During an active call:

1. Open the Phone Island side actions.
2. Select **Open transcription** when the action is available.
3. The live transcription panel opens and starts receiving text for the current call.
4. Interim text may change until final segments are confirmed.
5. Close the transcription panel to stop live transcription for that call.

Live transcription is for the active call only. Completed-call content is reviewed later from History.

### Post-call transcription and summary {#after-the-call}

After a supported answered call ends, NethVoice processes the available call audio. Processing can take some time, depending on call length and service availability.

When processing is complete, the call can expose:

- **Transcription**: the full post-call transcript, shown read-only.
- **Summary**: an AI-generated summary. The summary can be edited and saved from the drawer.

To review generated content:

1. Open **History > Calls**.
2. Use the content filter when needed: **Summary**, **Transcription**, or **Voicemail**.
3. Open the call actions menu.
4. Select **View summary** when a summary is available, or **View transcription** when only the transcript is available.

When a summary is available, the summary drawer also lets you expand and review the full transcription.

### Summary notifications {#summary-notifications}

When call summary is enabled for your user, CTI can notify you when a summary becomes ready.

From **Settings > Notifications** you can enable or disable **Call summary notifications**. The preference is shared between the web phone and NethLink.

CTI shows an in-app notification when a summary is ready. If browser notifications are allowed and the CTI page is not focused, CTI can also show a system notification. Opening the notification or the in-app action opens the related summary drawer.

## Settings {#settings}

Customize your NethVoice CTI by accessing Settings:

![Settings](/img/nethcti/Impostazioni.png)

### Available Settings {#available-settings}

- **Devices**: Control your phones and their status
- **Mobile App**: Generate QR code to connect your [smartphone](https://docs.nethvoice.it/it/latest/app_manual.html) (subject to specific permissions)
- **Incoming calls**: Control how your application behaves when receiving external calls. This includes choosing your ringtone, selecting where the sound plays, and configuring optional automatic URL actions triggered by incoming calls.
- **Notifications**: Configure notifications for AI-generated call summaries when the feature is enabled for your user.
- **Customer Card**: Configure how the customer card behaves (subject to specific permissions)
- **Queues**: Decide how to automate your queue access (subject to specific permissions)
- **Profile Picture**: Modify your avatar
- **Theme**: Choose light or dark theme based on your preferences
- **Integrations**: Integrate your Phone Island with external tools
- **Cache**: Clearing browser cache can help resolve some page loading issues

#### Incoming calls {#incoming-calls}
The Incoming Calls settings allow you to configure how the system handles external calls, including ringtone behavior, audio output, and automated URL actions:

1. Ringtone Settings: Choose the sound that plays when an incoming call is received.
2. Ringtone Output Device: Select which audio device will play the ringtone.
3. Parameterized URL: You can configure the system to automatically open a URL whenever an external call comes in. This is useful for CRM lookups, customer information pages, or internal tools.
4. URL Opened on External Incoming Call: The URL is configured by system administrator.
5. Pop-Up Permissions: Your browser must allow pop-ups for this feature to work.
6. URL Opening Trigger: Choose when the configured URL should be opened.

#### Headset call controls {#headset-call-controls}
With a USB headset you can answer, end and mute a call from the buttons of the headset, and put it on hold if the headset has a button for it. A busy button, if the headset has one, rejects an incoming call. The headset also shows the state of the call on its lights, for example when it rings or when the microphone is muted.

1. Go to **Settings > Devices** and click the gear button **Settings** in the row of the **Web phone**: the **Web phone settings** panel opens. The button is available only when the Web phone is the main device and its status is Online.
2. In the **Headset call controls** section, click **Connect headset** and choose your headset in the window of the browser. This is needed only the first time: the browser remembers the headset.
3. The section shows the name of the headset in use. Click **Disconnect headset** to stop using it: the browser forgets it, and to use it again you click **Connect headset**. Use the switch to turn the controls off and on.

The controls work when the main device is the Web phone, and only in browsers based on Chromium, such as Google Chrome and Microsoft Edge: in other browsers, such as Mozilla Firefox and Safari, the section is not shown.

With more than one headset plugged in, the controls follow the audio: only the headset chosen as microphone or speaker is used, and the others stay off. A device without audio, such as a button box or a status light, is always used. If the audio is on a device without call controls, for example Bluetooth earphones or the speakers of the computer, all the headsets you connected are used.

The headset must be connected with a USB cable or with its USB receiver, and must follow the standard for call controls, as most headsets for office use do. A headset connected directly with Bluetooth, without its USB receiver, works for audio but its buttons usually do not control calls.

If the window of the browser lists no device after you click **Connect headset**, the headset is connected only with Bluetooth, or it does not follow the standard: connect it with its USB cable or USB receiver. This is a limit of the Bluetooth connection, not of NethVoice CTI: over Bluetooth the buttons are usually handled by the operating system, which does not pass them to applications.


## Supported Browsers {#supported-browsers}

Currently supported browsers are:
- Google Chrome - Version 121.0.6167.189 and later
- Mozilla Firefox - Version 123.0 and later
- Microsoft Edge - Version 122.0.2365.59 and later
