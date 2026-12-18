---
title: Configuration
sidebar_position: 2
---

# Configuration

![Nethlinklogin](/img/nethlink/nethlink_login.png)

NethLink configuration is simple and requires only:

1. Enter the NethVoice CTI domain
2. Enter your user credentials
3. Enter your password

Once configured, the Phone Island of NethVoice CTI will automatically run in NethLink instead of in the browser.

## Audio Configuration {#audio-configuration}

![Nethlinkaudio](/img/nethlink/nethlink_audio_video.png)

To ensure optimal call quality:

1. Select the desired input device (microphone)
2. Select the desired output device (speakers/headphones)
3. Run the audio test to verify the configuration
4. Adjust volume levels as needed


## Headset Call Controls {#headset-call-controls}

With a USB headset you can manage calls from the buttons of the headset, without going back to the screen:

- answer an incoming call and end the current one
- mute and unmute the microphone
- put the call on hold and resume it, if the headset has a button for it
- reject an incoming call, if the headset has a busy button

The headset also shows the state of the call on its lights, for example when it rings or when the microphone is muted.

NethLink finds the headset by itself when you plug it in: there is nothing to choose. The controls work when NethLink is your main device. In the audio and video settings, the **Headset call controls** row shows the name of the headset in use. Turn the switch off and click **Save** if you prefer that the buttons of the headset do not act on calls.

With more than one headset plugged in, the controls follow the audio: only the headset chosen as microphone or speaker is used, and the others stay off. A device without audio, such as a button box or a status light, is always used. If the audio is on a device without call controls, for example Bluetooth earphones or the speakers of the computer, all the connected headsets are used.

:::note
The headset must be connected with a USB cable or with its USB receiver, and must follow the standard for call controls, as most headsets for office use do. A headset connected directly with Bluetooth, without its USB receiver, works for audio but its buttons usually do not control calls.
:::

If the row shows **No headset with call controls found**, the headset is connected only with Bluetooth, or it does not follow the standard: connect it with its USB cable or USB receiver. This is a limit of the Bluetooth connection, not of NethLink: over Bluetooth the buttons are usually handled by the operating system, which does not pass them to applications.

## Incoming Calls {#incoming-calls-configuration}

![Nethlinkaudio](/img/nethlink/nethlink_ringtone.png)

1. Choose the sound that plays when an incoming call is received.
2. Select which audio device will play the ringtone.


## Keyboard Shortcut Configuration {#keyboard-shortcut-configuration}

![Nethlinkshortcut](/img/nethlink/nethlink_scorciatoia.png)

NethLink allows you to customize keyboard shortcuts for common operations:

1. Open the profile menu and click **Settings**
2. Select **Shortcut to call** or **Shortcut for the command bar**
3. Press the desired key combination
4. Save the settings

Currently available shortcuts are:

- Call start (Command bar)
- Answer (Command bar)
- Reject (Command bar)
- Hangup (Command bar)
- Mute/Unmute (Command bar)
- Hold/Unhold (Command bar)
- Phonebook search (Command bar)
- Click to call (Call shortcut)

## Application Settings {#application-settings}

### General Settings {#general-settings}

- Auto-start with operating system
- Show notifications
- Enable system tray integration
- Theme (light/dark mode)

### Notification Settings {#notification-settings}

When call summary is enabled for your user, NethLink shows a **Notifications** settings dialog. From there you can enable or disable operating system notifications for ready call summaries.

This preference is saved on your NethVoice account and is shared with the CTI web phone.

### Change Password {#change-password}

Open the profile menu, click **Settings** → **Change password**, then enter the current password and the new one. The other sessions, NethVoice CTI included, are signed out, while NethLink stays signed in. The password requirements are the same as in [NethVoice CTI](../nethcti/access.md#password).

- From 7 days before the expiration, NethLink shows a system notification once a day: click it to change the password.
- If the password is expired at login, you must choose a new one, then sign in with it.
- After a password change made from NethVoice CTI, NethLink asks to sign in again.

### Privacy Settings {#privacy-settings}

- Call history retention period
- Automatic logout after inactivity
- Password security settings

### Advanced Settings {#advanced-settings}

- Proxy configuration
- SSL certificate verification
- Custom audio codecs
- Debug logging
