*This has been tested with a single MSS310 Smart Plug.

Modify your Mosquitto Addon config in Home Assistant as follows:
```diff
logins: []
anonymous: false
customize:
-  active: false
+  active: true
  folder: mosquitto
- certfile: fullchain.pem
- keyfile: privkey.pem
require_certificate: false
```

Use some method to create a file named `custom.conf` in `/share/mosquitto/` with the following contents:
```nginx
listener 8883
protocol mqtt
cafile /ssl/fullchain.pem
certfile /ssl/fullchain.pem
keyfile /ssl/privkey.pem
require_certificate false
use_username_as_clientid true
```

Save and restart the Addon.

With an unpaired device connect to its AP and perform an info query `meross info` from a terminal, you'll need the Mac Address and the Password from the credentials section.

In Home Assistant, go to Configuration > Users and add a new user. Customise the Display Name and use the device Mac address as the username, and the password from the previous step.

Once the user is added perform the device setup step `meross setup` as usual but using your Home Assistant IP as the `--mqtt` option.

With any luck the device will reboot and you'll see it appear in the logs for the Mosquitto Addon.

