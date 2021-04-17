*This has been tested with a single MSS310 Smart Plug.

With an unpaired device connect to its AP and perform an info query `meross info` from a terminal, you'll need the Mac Address and the Password from the credentials section.

In Home Assistant, go to Configuration > Users and add a new user. Customise the Display Name and use the device Mac address as the username, and the password from the previous step.

Once the user is added perform the device setup step `meross setup` as usual but using your Home Assistant IP as the `--mqtt` option.

With any luck the device will reboot and you'll see it appear in the logs for the Mosquitto Addon.

