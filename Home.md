# Introduction
Domotics Pad is able to talk to Indigo using several different techniques, depending upon the operation. However, sometimes Domotics Pad needs to do something that is beyond the scope of the "normal" Indigo communication. In these instances, Domotics Pad relies on an Indigo Plugin to extend Indigo's functionality. Domotics Pad will run without completing these steps, but with reduced functionality.

_**INDIGO 6 IMPORTANT NOTE:**_ This plugin will no longer run under Indigo 6.x! Older versions may but with reduced functionality and no support as the Google changes required (from their end) can at times break functionality in the plugin without changes. The Domotics Pad Android app, of course, will run just find against Indigo 6.x.

# Installation and Configuration
### Obtaining the Plugin
The latest released version of the plugin is available for download in the Releases section of the Plugin Store and this GitHub repository... those versions in beta will be available only on GitHub and will be marked as a Pre-Release.

### Configuring the Plugin
Upon first installation you will be asked to configure the plugin; please see the instructions on the configuration screen for more information. Notably, if you choose not to enter your Indigo credentials, you will need to install the IWS Plugin manually and update with each plugin update.<br />
![](<https://github.com/RogueProeliator/DomoPad-Plugin/blob/master/Documentation/Help/PluginConfigurationScreen.png>)

# Plugin Devices
### Android Remote Client
You are not required to create Indigo devices for each physical Android device that you wish to use Domotics Pad; however, creating devices will allow you some advanced functionality such as sending the device push notifications and alerts. When you create a new device of type Android Remote Client, you will see the following configuration screen:<br />
![Android Remote Client Configuration Screen](<https://github.com/RogueProeliator/DomoPad-Plugin/blob/master/Documentation/Help/AndroidClientDeviceConfigScreen.png>)

You need only click the Save button on this screen! Once you have paired a device (see below), the pairing ID will appear here; if you wish to deauthorize a device from receiving notifications or other (future) features, you need only return and click the Clear Pairing (this allows you to easily clear, rather than delete, the Indigo device should you get a new phone/tablet/etc.)

### Pairing via Domotics Pad
Once you have the Indigo device created, you can now pair the physical Android device. To do so, launch DomoPad on your device and navigate to the Indigo device via the Devices screen. You should see the new device with a status of "Not Paired":<br />
![Domotics Pad Devices Screen](<https://github.com/RogueProeliator/DomoPad-Plugin/blob/master/Documentation/Help/DomoticsPad_DeviceListing_Unpaired.png>)

Single touch on the device to bring up its default action; click the Pair button to complete the process:<br />
![Domotics Pad Pairing Screen](<https://github.com/RogueProeliator/DomoPad-Plugin/blob/master/Documentation/Help/DomoticsPad_DeviceListing_PairAction.png>)

### Video Feed Device
You may define a Video Feed Device which accepts an RTSP URL, such as from an IP Security Camera. Once defined, clicking on this within the Domotics Pad application will pull up the feed for a live view.

# Available Device states
### Android Client
The plugin tracks several states of the client device; most, however, require that the device enable the Indigo Status Updates within the Domotics Pad application.  Please see the settings screen of the application on your mobile device for more information.

- **isPaired** - Tracks whether or not the Indigo device has been paired to a mobile device
- **modelName** - The model name of the paired device
- **batteryLevel** - Battery level (0 - 100) of the mobile device
- **batteryStatus** - The current battery status of the device (Charged / NotCharging)
- **longitude** - The longitude coordinate from the devices GPS; only available if you have opted to send location info within the Domotics Pad mobile device's settings
- **latitude** - The latitude coordinate from the devices GPS; only available if you have opted to send location info within the Domotics Pad mobile device's settings
- **locationFixTime** - The time that the last GPS coordinate was obtained; only available if you have opted to send location info within the Domotics Pad mobile device's settings
