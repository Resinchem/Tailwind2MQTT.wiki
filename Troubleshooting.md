## Troubleshooting

This project is in the very early development stages and errors or issues should be expected.  In addition, there will very likely be breaking changes as future development occurs.  However, if you cannot get the bridge to work, here are a few things to check or verify.

#### You must be running the Tailwind beta firmware v9.87 or later
If you have not received the beta firmware from Tailwind, there is no way to make this bridge work, as prior versions of the firmware do not contain an API.
#### Double check your Credentials file
Assure you have entered the proper wifi and MQTT information.  Check your router (or use the serial monitor in the Arduino IDE) to verify the bridge is connecting to your wifi.  You can also use a free utility like [MQTT Explorer](http://mqtt-explorer.com/) to validate an MQTT connection and see the data being sent (or to send test commands).

If you still cannot get the bridge to work, you are encouraged to post an issue or ask in the Discussions area above.  Please try to provide as much information as possible, along with the version of the bridge, your Tailwind firmware version, etc.  Just posting "It doesn't work" isn't very helpful to anyone that might try to assist you.
