### Bridge Alternative

The beta version of the Tailwind API also supports integration to Home Assistant via HomeKit.  Note that you do not have to actually have a HomeKit to use this integration.  You just needed to enable the integration in Home Assistant and Tailwind will be automatically discovered.  To enable this integration and add Tailwind, complete the following steps:

If you have removed or disabled the ```default_config:``` in your ```configuration.yaml``` then add the following line to your configuration.yaml:

```zeroconf:```  
Save and restart Home Assistant.

Once the reboot is complete, go to Integrations (under the Configuration cog wheel on the left menu).  Click 'Add Integration' in the lower right corner.  Scroll to 'HomeKit Controller' and select it (DO NOT select the HomeKit option unless you actually have HomeKit).  When you select the HomeKit Controller, Tailwind should show up under the Devices drop down (it is listed as Garage Door Opener).  Select it and enter the pairing code that you received from Tailwind when requesting the beta firmware.  Optionally select an area and add the device.

That's it!  Home Assistant will add a device called "Garage Door Opener" and a new entity called cover.garage_door_opener (of course, you can rename the entity if desired).  You can now add this entity to Lovelace or begin using it in scripts and automations.

 